# Devices and Drivers

What happens to the devices between the moment GRUB has loaded the kernel and the initramfs into RAM and the moment the system is fully up: how the kernel finds each device, attaches a driver, names it, and how udev finishes the job in user space. It follows [inside-a-device.md](inside-a-device.md) and [dma-flow.md](dma-flow.md), which explain what a device is and how it moves data, and runs alongside [kernel-init.md](../boot/kernel-init.md), which follows the same boot from the kernel's side.

## 1. From GRUB to a running system

GRUB has put the kernel and the initramfs archive in RAM and jumped to the kernel. From there, the devices become usable in three stages. The three pictures are the same picture at each stage; the example machine has two NVMe disks, disk A with the root file system and disk B with data, and a network card; their drivers, `nvme` and `ixgbe`, are both modules. In the pictures, red marks a name the kernel gives in probe order, which can change at each boot, and green marks what is read from the disk, which stays the same.

### 1.1 Stage 1: the kernel alone

![Stage 1, the kernel alone: driver_init() sets up the device model and devtmpfs (1); the PCI core scans the buses and reads each device's IDs from its configuration space (2); each device enters the device model and /sys (3); the driver core finds no built-in driver for them, since nvme and ixgbe are modules (4); uevents are sent, but no process listens yet (5). Nothing runs in user space yet, and the disks have no names; only the UUIDs that mkfs wrote on them are there](img/devices-boot-1.svg)
There is no user space yet. The disks have no names yet either. Each file system's UUID is already there, in the superblock that `mkfs` wrote at a fixed place in its partition; nothing on the disk records which device name goes with which UUID, and udev builds that mapping in `/dev` at every boot.

- **1. The kernel sets up its device model.** `driver_init()` creates the structures that every bus and driver plugs into, and devtmpfs, which will hold the device files.
- **2. The PCI core scans the buses.** At `subsys_initcall` time, the kernel walks the PCI buses that the firmware describes and reads each device's configuration space. Every PCI device has this small area, which the kernel can read before any driver knows the device: the vendor ID (`144d` is Samsung, `8086` Intel), the device ID, the class (`0108` is an NVMe controller, `0200` an Ethernet controller), and the BARs, which say where its registers are. In a VM, the hypervisor presents devices of the same kind, and the guest's kernel finds them the same way. `lspci -nn` shows what was found, with the address `bus:device.function`, the class and the IDs:
  ```
  $ lspci -nn
  03:00.0 Ethernet controller [0200]: Intel Corporation 82599ES 10-Gigabit ... [8086:10fb]
  04:00.0 Non-Volatile memory controller [0108]: Samsung Electronics ... [144d:a808]
  ```
- **3. Each device enters the device model.** A `struct pci_dev` is made and added with `device_add()`, which also creates its directory in `/sys`. `/sys` is sysfs, an in-memory view of the kernel's device model: the same device appears under `/sys/devices/` (the hardware tree), `/sys/bus/pci/devices/` and `/sys/class/block/`.
- **4. The driver core looks for a driver.** Every driver built into the kernel registers at its `module_init()` and is compared with the devices' IDs. A built-in disk driver would probe here, and its disk would get its kernel name and its file in `/dev`. In the example, `nvme` and `ixgbe` are modules, so nothing matches yet. A driver is either built into the kernel image or built as a module, a `.ko` file in `/lib/modules/$(uname -r)/` that is loaded later; distribution kernels build most drivers as modules, so that one kernel runs on any hardware and loads only what it needs.
- **5. Uevents are sent, but lost.** Each new device sends a uevent to user space, but no process listens yet.
<details>
<summary>Stage 1 in the source</summary>

1. `kernel_init()` → `kernel_init_freeable()` → `do_basic_setup()` ([init/main.c](https://github.com/torvalds/linux/blob/master/init/main.c)) calls `driver_init()` ([drivers/base/init.c](https://github.com/torvalds/linux/blob/master/drivers/base/init.c)) before any initcall: `devtmpfs_init()`, then `devices_init()`, `buses_init()` and `classes_init()`, which create `/sys/devices`, `/sys/bus` and `/sys/class` inside the kernel, and the platform bus.
2. On ACPI systems, most x86 and Arm servers, `acpi_init()` ([drivers/acpi/bus.c](https://github.com/torvalds/linux/blob/master/drivers/acpi/bus.c), a `subsys_initcall`) → `acpi_scan_init()` finds the PCI root bridges in the ACPI tables, and `acpi_pci_root_add()` ([drivers/acpi/pci_root.c](https://github.com/torvalds/linux/blob/master/drivers/acpi/pci_root.c)) scans each one: `pci_acpi_scan_root()` → `acpi_pci_root_create()` → `pci_scan_child_bus()` → `pci_scan_slot()` → `pci_scan_device()` ([drivers/pci/probe.c](https://github.com/torvalds/linux/blob/master/drivers/pci/probe.c)), which reads the vendor ID (`pci_bus_read_dev_vendor_id()`); an empty slot reads as all ones. `pci_setup_device()` reads the rest of the header: the device ID, the class and the BARs. Without ACPI, `pci_subsys_init()` ([arch/x86/pci/legacy.c](https://github.com/torvalds/linux/blob/master/arch/x86/pci/legacy.c)) does the scan the old way.
3. `pci_device_add()` → `device_add()` ([drivers/base/core.c](https://github.com/torvalds/linux/blob/master/drivers/base/core.c)) adds the `struct pci_dev` to the device model and creates `/sys/bus/pci/devices/0000:03:00.0`. `acpi_pci_root_add()` then calls `pci_bus_add_devices()` → `pci_bus_add_device()` ([drivers/pci/bus.c](https://github.com/torvalds/linux/blob/master/drivers/pci/bus.c)) for each device.
4. Two paths lead to the same match. From the device: `pci_bus_add_device()` → `device_initial_probe()` → `__device_attach()` → `__device_attach_driver()` ([drivers/base/dd.c](https://github.com/torvalds/linux/blob/master/drivers/base/dd.c)) tries each registered driver. From the driver: a built-in driver's `module_init()` runs as a `device_initcall` and calls `pci_register_driver()` → `__pci_register_driver()` ([drivers/pci/pci-driver.c](https://github.com/torvalds/linux/blob/master/drivers/pci/pci-driver.c)) → `driver_register()` → `bus_add_driver()` → `driver_attach()` → `__driver_attach()`. Both end in `pci_bus_match()`, which compares the IDs with the driver's `id_table`.
5. `device_add()` → `kobject_uevent(&dev->kobj, KOBJ_ADD)` → `kobject_uevent_env()` → `kobject_uevent_net_broadcast()` ([lib/kobject_uevent.c](https://github.com/torvalds/linux/blob/master/lib/kobject_uevent.c)) sends the uevent on the `NETLINK_KOBJECT_UEVENT` socket: the action, the sysfs path and properties. For a PCI device, `pci_uevent()` ([drivers/pci/pci-driver.c](https://github.com/torvalds/linux/blob/master/drivers/pci/pci-driver.c)) adds `MODALIAS=pci:v00008086d000010FB...`, built from the IDs. With no socket open, nobody receives it.
</details>

### 1.2 Stage 2: the initramfs

![Stage 2, the initramfs: /init (systemd) starts systemd-udevd (1); udevadm trigger writes "add" into each device's uevent file (2), and the kernel sends the uevents again (3); udev runs modprobe nvme from the initramfs (4); the driver core matches the new driver with both disks (5), and the two probes run in parallel, each writing its disk's registers and taking the next free number, nvme0n1 or nvme1n1 (6); udev reads each superblock's UUID and makes /dev/disk/by-uuid/7d3e… → nvme0n1p1 (7); root=UUID=7d3e… is mounted on /sysroot and /init switches to it (8)](img/devices-boot-2.svg)
The kernel runs `/init` from the initramfs, usually systemd.

- **1. systemd starts udevd.** `/init`, PID 1, starts `systemd-udevd` from the initramfs.
- **2. udevadm trigger replays the boot.** `systemd-udev-trigger.service` runs `udevadm trigger --type=all --action=add`, which writes `add` into every device's `uevent` file in `/sys`.
- **3. The kernel sends the uevents again.** Each write makes the kernel send that device's uevent once more (`kobject_synth_uevent()`), now with udevd listening.
- **4. udev loads the disk's driver.** For a device that no driver took, udev runs `modprobe` with the device's modalias. The `nvme` module is in the initramfs, so it is loaded. This is done in user space because the modules and the rules are files. The root disk's driver must be built in or in the initramfs: if it is missing, for example after the storage controller or the VM type changed, stage 2 waits for a root disk that never appears, until the initramfs is rebuilt with it (`dracut --add-drivers ...` or `update-initramfs`). A module listed as `blacklist <module>` in `/etc/modprobe.d/` is not loaded this way.
- **5. The driver core matches.** Loading the module registers the `nvme` driver, and the driver core matches it with both NVMe disks.
- **6. The driver probes, and the disks get their names.** `nvme`'s `probe()` runs for each disk, in parallel. It writes the disk's registers and registers the disk under the next free number: `nvme0n1`, its partitions such as `nvme0n1p1`, and their files in `/dev`. New uevents announce them. Many drivers also send the device a firmware file at this point, read from `/lib/firmware/` with `request_firmware()`; without it, the device does not work. Which disk gets `nvme0n1` depends on which probe gets there first, so **the names can swap at the next boot** (red in the picture).
- **7. udev makes the stable links.** For each partition, udev reads the file system's superblock on the disk, where `mkfs` wrote a UUID once, and makes a link named after it that points to the kernel's name: `/dev/disk/by-uuid/7d3e… → ../../nvme0n1p1`. The link's name comes from the disk, so **it is the same at every boot**, and only its target changes (green in the picture). udev makes links of this kind in `/dev/disk/`:
  - `by-uuid/`: the file system's UUID, from its superblock
  - `by-partuuid/` and `by-partlabel/`: the partition's ID and name in a GPT partition table
  - `by-id/`: the disk's model and serial number
  - `by-path/`: where the disk is connected, such as its PCI address
- **8. The root file system is mounted and /init switches to it.** The root file system is the one on the disk that `root=UUID=...` on the kernel command line names, here `UUID=7d3e…`. It is mounted on `/sysroot` through that link, and `/init` makes it `/` in place of the initramfs.

<details>
<summary>Stage 2 in the source</summary>

1. `kernel_init()` → `run_init_process(ramdisk_execute_command)` ([init/main.c](https://github.com/torvalds/linux/blob/master/init/main.c)), which is `/init` unless `rdinit=` says otherwise. systemd starts `systemd-udevd.service`.

2. `udevadm trigger` ([src/udev/udevadm-trigger.c](https://github.com/systemd/systemd/blob/main/src/udev/udevadm-trigger.c)) calls `sd_device_trigger_with_args()` ([src/libsystemd/sd-device/sd-device.c](https://github.com/systemd/systemd/blob/main/src/libsystemd/sd-device/sd-device.c)) for every device, which writes `add` to its `uevent` attribute.
3. In the kernel, the write reaches `uevent_store()` ([drivers/base/core.c](https://github.com/torvalds/linux/blob/master/drivers/base/core.c)) → `kobject_synth_uevent()` ([lib/kobject_uevent.c](https://github.com/torvalds/linux/blob/master/lib/kobject_uevent.c)) → `kobject_uevent_env()`, which sends the uevent as in stage 1, step 5.

4. The rule `ENV{MODALIAS}=="?*", RUN{builtin}+="kmod load"` in `80-drivers.rules` runs `builtin_kmod()` ([src/udev/udev-builtin-kmod.c](https://github.com/systemd/systemd/blob/main/src/udev/udev-builtin-kmod.c)) → `module_load_and_warn()` → libkmod's `kmod_module_probe_insert_module()`, which looks the modalias up in `modules.alias` and calls the `finit_module()` system call. The aliases come from each driver's `MODULE_DEVICE_TABLE(pci, ...)`, which copies its `id_table` into the module file, and `depmod` collects them. In the kernel, `load_module()` → `do_init_module()` → `do_one_initcall(mod->init)` ([kernel/module/main.c](https://github.com/torvalds/linux/blob/master/kernel/module/main.c)) runs the module's `module_init()` function.
5. That function calls `pci_register_driver()`, and the driver path of stage 1, step 4 runs: `driver_attach()` → `__driver_attach()` → `pci_bus_match()`.

6. `driver_probe_device()` → `really_probe()` ([drivers/base/dd.c](https://github.com/torvalds/linux/blob/master/drivers/base/dd.c)) → `pci_device_probe()` → `local_pci_probe()` ([drivers/pci/pci-driver.c](https://github.com/torvalds/linux/blob/master/drivers/pci/pci-driver.c)) → the driver's `probe()`, which enables the device, maps its BAR so it can write the registers, sets the DMA mask and allocates its interrupts. From then on only this driver touches the device. The NVMe driver sets `probe_type = PROBE_PREFER_ASYNCHRONOUS` ([drivers/nvme/host/pci.c](https://github.com/torvalds/linux/blob/master/drivers/nvme/host/pci.c)), so its disks are probed in parallel. How a disk driver names its disk depends on the driver: most take the lowest free number with `ida_alloc()` and build the name from it (`nvme%dn%d` in `nvme_alloc_ns()`, [drivers/nvme/host/core.c](https://github.com/torvalds/linux/blob/master/drivers/nvme/host/core.c); `sda`, `vda` in other drivers). From `device_add_disk()` ([block/genhd.c](https://github.com/torvalds/linux/blob/master/block/genhd.c)) on, the path is the same for every disk:
   - `add_disk_fwnode()` → `__add_disk()` → `device_add()` → `devtmpfs_create_node()` makes `/dev/nvme0n1`.
   - `add_disk_final()` → `disk_scan_partitions()` → ... → `bdev_disk_changed()` → `blk_add_partitions()` ([block/partitions/core.c](https://github.com/torvalds/linux/blob/master/block/partitions/core.c)) → `check_partition()` reads the partition table. For GPT, `efi_partition()` ([block/partitions/efi.c](https://github.com/torvalds/linux/blob/master/block/partitions/efi.c)) copies each entry's unique GUID into the partition's UUID, the PARTUUID.
   - `add_partition()` names each partition with `dev_set_name(pdev, "%sp%d", ...)` when the disk's name ends in a digit (`nvme0n1p1`), or `"%s%d"` otherwise (`sda1`), and `device_add()` makes its file in `/dev`. Nothing on the disk is used for the name.
   - `disk_uevent(disk, KOBJ_ADD)` announces the disk and its partitions only after all of them exist; `part_uevent()` adds `PARTNAME=` and `PARTUUID=` to each partition's uevent.

7. `udev_event_execute_rules()` ([src/udev/udev-event.c](https://github.com/systemd/systemd/blob/main/src/udev/udev-event.c)) applies `60-persistent-storage.rules`:
   - `by-id` and `by-path` links come from the device itself (its serial number, where it is connected), in ways that depend on its type.
   - `IMPORT{builtin}="blkid"` runs `builtin_blkid()` ([src/udev/udev-builtin-blkid.c](https://github.com/systemd/systemd/blob/main/src/udev/udev-builtin-blkid.c)) → libblkid's `blkid_do_safeprobe()`, which tries each file system's probe on the partition. For XFS, `probe_xfs()` ([libblkid/src/superblocks/xfs.c](https://github.com/util-linux/util-linux/blob/master/libblkid/src/superblocks/xfs.c)) finds the magic `XFSB` at the start of the partition and reads `sb_uuid` at byte 32 (`struct xfs_dsb` in [fs/xfs/libxfs/xfs_format.h](https://github.com/torvalds/linux/blob/master/fs/xfs/libxfs/xfs_format.h)), the UUID that `mkfs.xfs` wrote. An ext4 superblock is at byte 1024, with the UUID in `s_uuid` ([fs/ext4/ext4.h](https://github.com/torvalds/linux/blob/master/fs/ext4/ext4.h)). `builtin_blkid()` sets it as the property `ID_FS_UUID`, and the GPT entry's ID as `ID_PART_ENTRY_UUID`.
   - `SYMLINK+="disk/by-uuid/$env{ID_FS_UUID_ENC}"` and the like name the links; `udev_node_update()` → `link_update()` → `node_create_symlink()` ([src/udev/udev-node.c](https://github.com/systemd/systemd/blob/main/src/udev/udev-node.c)) creates them as relative symbolic links, and udev records them in its database in `/run/udev/data/`. Both are in RAM, so the mapping is built again at every boot.

8. `systemd-fstab-generator` turns `root=` into `sysroot.mount`. After it is mounted, `initrd-switch-root.service` runs `systemctl --no-block switch-root` (to `/sysroot` by default), and `switch_root()` ([src/shared/switch-root.c](https://github.com/systemd/systemd/blob/main/src/shared/switch-root.c)) moves `/dev`, `/proc`, `/sys` and `/run` into it and makes it `/` with `pivot_root()`, or `MS_MOVE` where that is not possible.
</details>

### 1.3 Stage 3: the root file system, and hotplug

![Stage 3, the root file system: systemd from the disk starts systemd-udevd again, with all rules (1); udevadm trigger replays the uevents again (2, 3); udev loads ixgbe from /lib/modules (4); the driver core matches it (5) and ixgbe's probe writes the card's registers and registers eth0 (6); udev renames eth0 to enp3s0 and makes the by-uuid links again (7); /etc/fstab is mounted through them (8). A device added later goes through steps 3 to 7 the same way](img/devices-boot-3.svg)
systemd starts again from the disk, now with the full set of modules in `/lib/modules/` and udev rules.

- **1. systemd starts udevd again.** The `systemd-udevd` on the root file system starts, with all the rules from the disk.
- **2. udevadm trigger replays again.** The same `udevadm trigger` runs once more.
- **3. The kernel sends the uevents again.** Every device's uevent is sent once more, so devices that no driver in the initramfs covered get a second chance.
- **4. udev loads the remaining drivers.** It runs `modprobe` from `/lib/modules/`: here `ixgbe`, and on other machines network, sound or USB drivers.
- **5. The driver core matches.** The `ixgbe` driver registers and matches the network card.
- **6. The driver probes.** `ixgbe`'s `probe()` writes the card's registers and registers the interface `eth0`.
- **7. udev names the interface.** Its rules rename `eth0` to a name built from where the card is, such as `enp3s0` for PCI bus 3, slot 0 ([systemd.net-naming-scheme(7)](https://www.freedesktop.org/software/systemd/man/latest/systemd.net-naming-scheme.html)). They also make the disks' by-uuid links again, from the same superblocks.
- **8. /etc/fstab is mounted.** systemd mounts the other file systems through the same `/dev/disk/by-uuid/...` links.
<details>
<summary>Stage 3 in the source</summary>

1. systemd re-executes itself from the new root, and `systemd-udevd.service` starts from `/usr/lib/systemd/`, with the rules in `/usr/lib/udev/rules.d/` and `/etc/udev/rules.d/`.
2. and 3. The same as in stage 2.
3. The same `kmod load` rule, now with `/lib/modules/$(uname -r)/modules.alias` of the full system.
4. and 6. The same driver path; a network driver's `probe()` ends in `register_netdev()` ([net/core/dev.c](https://github.com/torvalds/linux/blob/master/net/core/dev.c)), which gives the first free `eth%d` name.
5. `80-net-setup-link.rules` runs `IMPORT{builtin}="net_setup_link"`, which picks a name by the naming scheme and sets `NAME=`. `rename_netif()` ([src/udev/udev-event.c](https://github.com/systemd/systemd/blob/main/src/udev/udev-event.c)) sends it over rtnetlink (`rtnl_set_link_name()`); in the kernel, `do_setlink()` → `netif_change_name()` ([net/core/rtnetlink.c](https://github.com/torvalds/linux/blob/master/net/core/rtnetlink.c)) renames the interface.
6. `systemd-fstab-generator` makes a `.mount` unit for each line of `/etc/fstab`, with `UUID=`, `PARTUUID=` and `LABEL=` turned into `/dev/disk/by-uuid/...` and the like by `fstab_node_to_udev_node()` ([src/shared/fstab-util.c](https://github.com/systemd/systemd/blob/main/src/shared/fstab-util.c)); see [kernel-init.md](../boot/kernel-init.md), section 5.
</details>

After that, a device added while the system runs (hotplug) goes through steps 3 to 7 the same way, with udev already running; for PCIe, the slot reports the change to the kernel. When a device is removed, its driver's `remove()` runs and udev removes its device files and links. For example, on AWS: attaching an EBS volume to a running EC2 instance hot-adds an NVMe device, and attaching an elastic network interface hot-adds a network device.

## 2. How every device is found

The pictures above show the PCI devices. Devices on other buses, such as USB, SATA or SCSI, are not found by the PCI core. Each bus is searched by the code that knows how to ask it, and usually that code is the driver of the bus's controller, which is itself a PCI device. So the devices are found as a tree, level by level, each level in the stage where the driver of the level above it runs.
![How every device is found. The ACPI tables or the device tree list the PCI host bridge and the devices that cannot be found by asking, such as a UART. From the host bridge the PCI core scans, through bridges too, and finds two NVMe controllers (144d:a808), an Ethernet controller (8086:10fb) and a USB controller (xHCI, class 0c03). Each one's driver then finds what is behind it: nvme asks the controller for its namespaces and names them nvme0n1 and nvme1n1; ixgbe has no bus behind the card and registers eth0; xhci_hcd's root hub finds a flash drive on port 1, which usb-storage and the SCSI disk driver make sda. The UART's driver, 8250, registers ttyS0](img/device-discovery.svg)

- **1. The firmware tables list what cannot be found by asking (stage 1).** The ACPI tables (on most x86 and Arm servers) or the device tree (on most embedded Arm boards) say where the PCI host bridges are, and list devices such as a serial port or the built-in parts of an SoC. The kernel reads them and adds those devices directly (`acpi_bus_scan()` in [drivers/acpi/scan.c](https://github.com/torvalds/linux/blob/master/drivers/acpi/scan.c), `of_platform_populate()` in [drivers/of/platform.c](https://github.com/torvalds/linux/blob/master/drivers/of/platform.c)).
- **2. The PCI core scans from each host bridge (stage 1, step 2).** It reads every bus, device and function, and when it finds a PCI bridge it scans the bus behind it too (`pci_scan_bridge()` in [drivers/pci/probe.c](https://github.com/torvalds/linux/blob/master/drivers/pci/probe.c)), so it walks the whole PCI tree. It finds only PCI devices; the UART is not one of them.
- **3. A driver is matched with each device (steps 4 and 5).** This happens in the stage in which the driver becomes available: stage 1 for a built-in driver such as the serial driver `8250`, stage 2 for `nvme` from the initramfs, stage 3 for `ixgbe` and, in the example, `xhci_hcd` from `/lib/modules/`.
- **4. In its `probe()`, the driver finds the devices on its own bus and names what it registers (step 6).** It asks the hardware in that bus's own way and adds each device it finds with `device_add()`. Each new device then goes through steps 3 to 6 again: a uevent, udev loads its driver by the modalias (`usb:`, `scsi:`, `virtio:`), and that driver probes it.
  - `nvme` asks the controller for its namespaces with the Identify command (`nvme_scan_ns_list()` in [drivers/nvme/host/core.c](https://github.com/torvalds/linux/blob/master/drivers/nvme/host/core.c)); each becomes a disk such as `nvme0n1`.
  - `xhci_hcd` registers the USB root hub. The hub driver checks each port and reads the descriptors of a device it finds (`hub_event()` → `usb_new_device()` in [drivers/usb/core/hub.c](https://github.com/torvalds/linux/blob/master/drivers/usb/core/hub.c)). A flash drive is taken by `usb-storage`, which adds a SCSI host; `scsi_scan_host()` ([drivers/scsi/scsi_scan.c](https://github.com/torvalds/linux/blob/master/drivers/scsi/scsi_scan.c)) finds the disk, and the SCSI disk driver `sd` names it `sda`. That is three levels, each found by the driver of the level above.
  - A SATA controller (`ahci`) and a SCSI or SAS adapter scan their ports and LUNs the same way. In a VM, `virtio_pci` adds virtio devices, which `virtio_blk` (`vda`) and `virtio_net` take.
  - A network card has no bus behind it: `ixgbe` only registers `eth0`, and `8250` registers `ttyS0`.

## References

- The Linux kernel, [The Linux Kernel Device Model](https://docs.kernel.org/driver-api/driver-model/overview.html)
- The Linux kernel, [How To Write Linux PCI Drivers](https://docs.kernel.org/PCI/pci.html) and [Linux Firmware API](https://docs.kernel.org/driver-api/firmware/request_firmware.html)
- [udev(7)](https://man7.org/linux/man-pages/man7/udev.7.html), [modprobe(8)](https://man7.org/linux/man-pages/man8/modprobe.8.html), [modprobe.d(5)](https://man7.org/linux/man-pages/man5/modprobe.d.5.html), [lspci(8)](https://man7.org/linux/man-pages/man8/lspci.8.html)
- systemd, [systemd.net-naming-scheme(7)](https://www.freedesktop.org/software/systemd/man/latest/systemd.net-naming-scheme.html)
- The Linux kernel source: [drivers/base/](https://github.com/torvalds/linux/tree/master/drivers/base) (the driver core), [drivers/pci/](https://github.com/torvalds/linux/tree/master/drivers/pci), [lib/kobject_uevent.c](https://github.com/torvalds/linux/blob/master/lib/kobject_uevent.c)

---

← [dma-flow.md](dma-flow.md) | [qa.md](qa.md)
