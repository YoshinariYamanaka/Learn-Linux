# Devices: Questions and Answers

<details>
<summary>What problem does DMA solve?</summary>
Moving data between devices and RAM. Without DMA, the CPU copies every piece itself by reading device registers (programmed I/O), which is slow and keeps the CPU busy. With DMA, the device copies the data to or from RAM on its own, and the CPU is free until the device reports with an interrupt that it is done.

See: [dma-iommu.md](dma-iommu.md), "What DMA is for"

</details>
<details>
<summary>What are virtual, physical and DMA addresses?</summary>
A virtual address is what the kernel and programs use; the CPU's MMU translates it with the page tables. A physical address is the real address in RAM. A DMA address is what a device puts on the bus: without an IOMMU it is the physical address, and with one it is an IOVA (I/O virtual address) that the IOMMU translates.

See: [dma-iommu.md](dma-iommu.md), "Two paths to memory"

</details>
<details>
<summary>What is an IOMMU?</summary>
A memory management unit for devices. It sits between the devices and RAM, usually in the PCIe root complex, and translates each DMA address with I/O page tables set up by the kernel for that device. An access to an address that is not mapped is blocked and reported. Intel calls it VT-d, AMD AMD-Vi, and Arm the SMMU.

See: [dma-iommu.md](dma-iommu.md), "With an IOMMU"

</details>
<details>
<summary>Why do drivers never compute DMA addresses themselves?</summary>
The right address depends on the system the driver runs on: the buffer's physical address, an IOVA from the IOMMU, or the address of a bounce buffer, and on some chips the CPU cache must also be cleaned or invalidated. The DMA API makes these choices, so the same driver works everywhere.

See: [dma-iommu.md](dma-iommu.md), "The DMA API"

</details>
<details>
<summary>Why must the CPU not touch a buffer between map and unmap?</summary>
The device may be reading or writing it at that time, the data may be in a bounce buffer rather than in the real one, and on chips without coherent DMA the CPU cache may hold a different copy. To look at the data in between, a driver calls `dma_sync_single_for_cpu()` and, before giving it back, `dma_sync_single_for_device()`.

See: [dma-iommu.md](dma-iommu.md), "The DMA API"

</details>
<details>
<summary>How can a VM drive a real device safely?</summary>
The host gives the device, often an SR-IOV virtual function, to VFIO. VFIO (or iommufd) sets up the device's IOMMU domain to map the guest's memory, with guest physical addresses as IOVAs. The guest's driver programs the device with guest physical addresses, and the IOMMU turns them into host physical addresses while blocking everything else.

See: [dma-iommu.md](dma-iommu.md), "Giving a device to a VM or to user space"

</details>
<details>
<summary>What does a device need to know to do a DMA transfer?</summary>
Where the buffer is (a DMA address), how long it is, and the direction (whether the device reads it or writes it). The driver usually writes this into a descriptor in memory and then tells the device, by writing to one of its registers (a doorbell), that new descriptors are ready.

See: [dma-iommu.md](dma-iommu.md), "An example: receiving network packets"

</details>
<details>
<summary>What is a descriptor ring?</summary>
A list of descriptors in memory, shared between a driver and its device. Each descriptor holds the address and length of a buffer. The driver fills in entries, the device reads them by DMA, uses the buffers, and marks each entry as done, so neither side has to wait for the other for each buffer. Network cards and NVMe drives work this way.

See: [dma-iommu.md](dma-iommu.md), "An example: receiving network packets"

</details>
<details>
<summary>Why is DMA without an IOMMU a security risk?</summary>
A device that is not translated can read or write any physical memory, including the kernel's and other programs'. A buggy device or driver can corrupt memory, and a malicious device (for example one plugged into an external Thunderbolt port) can steal data. The IOMMU limits each device to its own mappings.

See: [dma-iommu.md](dma-iommu.md), "What this asks of the operating system"

</details>
<details>
<summary>Do all systems use an IOMMU?</summary>
No. Most current servers and PCs have one, and Linux uses it when the firmware enables it. But a device can be set to pass-through (no translation), and a virtual machine sees an IOMMU only if the hypervisor offers a virtual one, which many do not. `ls /sys/class/iommu/` shows whether the kernel registered one.

See: [dma-iommu.md](dma-iommu.md), "Does a computer use an IOMMU?"

</details>
<details>
<summary>What is the DMA API?</summary>
The interface that drivers use for DMA, declared in `include/linux/dma-mapping.h`. A driver asks it to allocate DMA memory or to map a buffer, and gets back the DMA address to give the device. The kernel decides behind it whether to use the physical address, an IOMMU mapping or a bounce buffer, and does any cache maintenance.

See: [dma-iommu.md](dma-iommu.md), "The DMA API"

</details>
<details>
<summary>What is the difference between coherent and streaming DMA mappings?</summary>
Coherent memory (`dma_alloc_coherent()`) is allocated for DMA, and the CPU and the device can both use it at any time; it suits long-lived structures such as descriptor rings. A streaming mapping (`dma_map_single()`, `dma_map_sg()`) maps an existing buffer for one transfer; between map and unmap the device owns it.

See: [dma-iommu.md](dma-iommu.md), "The DMA API"

</details>
<details>
<summary>Why does a streaming mapping have a direction?</summary>
`DMA_TO_DEVICE` (the device reads), `DMA_FROM_DEVICE` (the device writes) or `DMA_BIDIRECTIONAL` tells the kernel which way the data moves, so it knows which cache operations and which bounce-buffer copies are needed, and when.

See: [dma-iommu.md](dma-iommu.md), "The DMA API"

</details>
<details>
<summary>What is a DMA mask?</summary>
The number of address bits a device can drive, set by the driver with `dma_set_mask_and_coherent()`. The default is 32 bits; a device that can address all memory declares 64. The kernel makes sure that every DMA address it hands out fits in the mask.

See: [dma-iommu.md](dma-iommu.md), "The DMA API"

</details>
<details>
<summary>Without an IOMMU, what does <code>dma_map_single()</code> return?</summary>
Usually the buffer's physical address, converted to a DMA address (on most systems the same number). This is the dma-direct path in `kernel/dma/direct.c`. Unmapping then has nothing to undo, apart from cache maintenance on chips without coherent DMA.

See: [dma-iommu.md](dma-iommu.md), "Without an IOMMU"

</details>
<details>
<summary>What is a bounce buffer, and when is it used?</summary>
A buffer in memory that the device can reach, used in place of the driver's buffer when the device cannot reach the real one, for example a 32-bit device and a buffer above 4 GB. The kernel's swiotlb copies the data into the bounce buffer at map time and, if the device wrote to it, back to the real buffer at unmap time. Confidential VMs use bounce buffers for all DMA, because devices cannot read their encrypted memory.

See: [dma-iommu.md](dma-iommu.md), "When the device cannot reach the buffer"

</details>
<details>
<summary>What does "cache-coherent DMA" mean?</summary>
The device's memory accesses take part in the CPU caches' coherency protocol, so the device always sees the newest data, even if it is still in a CPU cache, and the CPU sees what the device wrote. x86 and most Arm servers work this way. Where DMA is not coherent, the kernel must clean the cache before the device reads and invalidate it before the CPU reads what the device wrote.

See: [dma-iommu.md](dma-iommu.md), "The DMA API"

</details>
<details>
<summary>How does the IOMMU know which device made an access?</summary>
Every PCIe request carries the requester ID of the device: its bus, device and function numbers, such as `03:00.0`. The IOMMU uses it to look up the device's entry (on Intel, a root table indexed by bus and context tables indexed by device and function), which points to the I/O page tables of the device's domain.

See: [dma-iommu.md](dma-iommu.md), "With an IOMMU"

</details>
<details>
<summary>What is an IOMMU domain?</summary>
One I/O address space: a set of I/O page tables. Every device attached to a domain sees the same IOVAs. The kernel usually gives each device, or each IOMMU group, its own domain, so it reaches only the buffers its own driver mapped.

See: [dma-iommu.md](dma-iommu.md), "With an IOMMU"

</details>

<details>
<summary>What is an IOMMU group, and why does it exist?</summary>
The smallest set of devices that the IOMMU can isolate from the rest, for example the functions of one card that can talk to each other directly, or devices behind a PCIe bridge without isolation support. All devices in a group share a domain, and a group is the unit that can be given to a VM or to user space. The groups are listed in `/sys/kernel/iommu_groups/`.

See: [dma-iommu.md](dma-iommu.md), "IOMMU groups"

</details>
<details>
<summary>What is the IOTLB, and why must it be invalidated?</summary>
The IOMMU's cache of recent translations, like the CPU's TLB. When the kernel removes a mapping, it must also invalidate the IOTLB, or the device could keep using the old translation. Doing this at every unmap (strict) is safest; batching invalidations (lazy) is faster, but leaves a short window in which a device can still reach unmapped memory.

See: [dma-iommu.md](dma-iommu.md), "The default domain type"

</details>
<details>
<summary>What are the DMA, DMA-FQ and identity domain types?</summary>
The types of default domain a group can have, shown in `/sys/kernel/iommu_groups/<n>/type`. `DMA` translates every access and invalidates the IOTLB at every unmap. `DMA-FQ` translates too, but invalidates in batches through a flush queue. `identity` does not translate: DMA addresses are physical addresses, as without an IOMMU, which is fastest and gives no protection. `iommu.passthrough=1` and `iommu.strict=` choose between them at boot.

See: [dma-iommu.md](dma-iommu.md), "The default domain type"

</details>
<details>
<summary>What happens when a device accesses an address that is not mapped?</summary>
The IOMMU blocks the access and records a fault with the device's requester ID and the address, and the kernel prints it (lines starting with `DMAR:` on Intel, `AMD-Vi:` on AMD). Such faults usually point to a driver bug, or to a device or firmware that uses memory it was not given.

See: [dma-iommu.md](dma-iommu.md), "With an IOMMU"

</details>
<details>
<summary>Which function decides between dma-direct and the IOMMU?</summary>
The DMA API's entry points in `kernel/dma/mapping.c`, such as `dma_map_phys()`, which `dma_map_single()` and `dma_map_page()` end in. It checks whether the device uses the IOMMU (`use_dma_iommu(dev)`) and calls either `dma_direct_map_phys()` in `kernel/dma/direct.c` or `iommu_dma_map_phys()` in `drivers/iommu/dma-iommu.c`.

See: [dma-iommu.md](dma-iommu.md), "The code path of one mapping"

</details>
<details>
<summary>What does <code>iommu_dma_map_phys()</code> do?</summary>
It allocates an IOVA range from the domain's allocator (`drivers/iommu/iova.c`), then calls `iommu_map()` in `drivers/iommu/iommu.c`, which asks the hardware driver to write I/O page table entries from that IOVA to the buffer's physical address. It returns the IOVA as the DMA address.

See: [dma-iommu.md](dma-iommu.md), "The code path of one mapping"

</details>
<details>
<summary>Where are the IOMMU hardware drivers, and how does the kernel find the IOMMUs?</summary>
In `drivers/iommu/`: `intel/` for VT-d, `amd/` for AMD-Vi, `arm/arm-smmu-v3/` for the Arm SMMUv3. The firmware describes the IOMMUs in ACPI tables, DMAR on Intel (parsed in `intel/dmar.c`), IVRS on AMD (`amd/init.c`) and IORT on Arm servers, or in a device tree.

See: [dma-iommu.md](dma-iommu.md), "Setup at boot"

</details>
<details>
<summary>Where are swiotlb and VFIO implemented, and what is <code>drivers/dma/</code>?</summary>
swiotlb is in `kernel/dma/swiotlb.c`. VFIO is in `drivers/vfio/`, and iommufd in `drivers/iommu/iommufd/`. `drivers/dma/` is something else: drivers for DMA engines, separate hardware that copies memory on behalf of the CPU, not the DMA API.

See: [dma-iommu.md](dma-iommu.md), "Where it is in the source"

</details>
<details>
<summary>How does the CPU talk to a device's registers?</summary>
Through memory-mapped I/O (MMIO): the device's registers appear at physical addresses, and the CPU reads and writes them with ordinary load and store instructions, which go to the device instead of RAM. x86 also has a separate I/O port space (`in` and `out` instructions), used mostly by legacy devices. Drivers map MMIO regions with `ioremap()` and access them with `readl()` and `writel()`.

See: the kernel documentation, [How To Write Linux PCI Drivers](https://docs.kernel.org/PCI/pci.html)

</details>
<details>
<summary>What is PCI configuration space, and what are BARs?</summary>
Every PCI device has a small configuration space that the OS reads to identify it (vendor ID, device ID, class) and to configure it. Its BARs (Base Address Registers) say how much MMIO or I/O space the device needs; the firmware or the kernel assigns addresses, and the driver then maps those regions to reach the device's registers.

See: the kernel documentation, [How To Write Linux PCI Drivers](https://docs.kernel.org/PCI/pci.html)

</details>
<details>
<summary>What does <code>lspci</code> show, and what is a bus:device.function address?</summary>
`lspci` lists the PCI devices the kernel found, each with its address in the form `bus:device.function` (with a domain in front, such as `0000:03:00.0`), its class and name; `lspci -nn` adds the vendor and device IDs, and `lspci -k` the driver in use. One physical card can have several functions, such as two ports of a network card.

See: [lspci(8)](https://man7.org/linux/man-pages/man8/lspci.8.html)

</details>
<details>
<summary>How does the kernel find PCI devices?</summary>
At boot, it enumerates the PCI buses: it reads the configuration space of every possible device address, starting from the root bus described by the firmware, and follows bridges to the buses behind them. For each device found, it creates a `struct pci_dev` and a directory in `/sys/bus/pci/devices/`. The code is in `drivers/pci/probe.c`.

See: the kernel documentation, [How To Write Linux PCI Drivers](https://docs.kernel.org/PCI/pci.html)

</details>
<details>
<summary>How does a driver get attached to a device?</summary>
Each driver lists the devices it supports (for PCI, a table of vendor and device IDs). When a device appears, the kernel's driver core matches it against the registered drivers of its bus and calls the matching driver's `probe()` function, which sets the device up. If the driver is a module that is not loaded yet, udev loads it, using the device's `modalias`.

See: the kernel documentation, [The Linux Kernel Device Model](https://docs.kernel.org/driver-api/driver-model/overview.html)

</details>
<details>
<summary>What is sysfs?</summary>
A virtual file system mounted at `/sys` that shows the kernel's device model: buses (`/sys/bus`), devices (`/sys/devices`), classes such as network and block devices (`/sys/class`), and their attributes as files. Tools such as udev, `lspci` and `ip` read it.

See: the kernel documentation, [The Linux Kernel Device Model](https://docs.kernel.org/driver-api/driver-model/overview.html)

</details>
<details>
<summary>What does udev do?</summary>
udev (`systemd-udevd`) receives events from the kernel when devices are added or removed. It loads drivers, creates and names device nodes in `/dev`, adds symbolic links such as `/dev/disk/by-uuid/...`, and runs rules, for example to give a network interface a stable name.

See: [udev(7)](https://man7.org/linux/man-pages/man7/udev.7.html)

</details>
<details>
<summary>What are character and block devices, and what are major and minor numbers?</summary>
Device files in `/dev` through which programs reach drivers. A character device is read and written as a stream of bytes (a terminal, `/dev/null`); a block device holds data in blocks at addresses and goes through the block layer and the page cache (a disk). Each device file has a major number, which picks the driver, and a minor number, which picks the device of that driver; `ls -l /dev` shows them.

See: the kernel documentation, [Linux allocated devices](https://docs.kernel.org/admin-guide/devices.html)

</details>
<details>
<summary>How does an NVMe drive use DMA and interrupts?</summary>
The driver puts commands into submission queues in RAM, each command with the DMA addresses of its data, and rings a doorbell register. The drive fetches the commands by DMA, moves the data by DMA, writes completion entries into completion queues in RAM, and raises an MSI-X interrupt. There is usually one queue pair per CPU, each with its own interrupt.

See: [dma-iommu.md](dma-iommu.md), "An example: receiving network packets"; the kernel source, `drivers/nvme/host/pci.c`

</details>
<details>
<summary>What is a scatter-gather list?</summary>
A list of memory pieces that together form one buffer, each with its address and length. Data in memory is often not physically contiguous, such as the pages of a file, so drivers map the whole list at once with `dma_map_sg()`, and the device transfers to or from all pieces in one operation. An IOMMU may merge the pieces into one contiguous IOVA range.

See: [dma-iommu.md](dma-iommu.md), "The DMA API"

</details>
<details>
<summary>Why does a device need physically contiguous memory, and how does the kernel provide it?</summary>
Without an IOMMU, a device sees physical addresses, so a buffer larger than a page must be physically contiguous unless the device supports scatter-gather. The page allocator provides contiguous blocks up to a limit, and CMA (the contiguous memory allocator) reserves an area at boot from which large contiguous buffers can be taken later. With an IOMMU, scattered pages can be made contiguous in IOVA space instead.

See: [dma-iommu.md](dma-iommu.md), "The DMA API"

</details>
<details>
<summary>Why is a 32-bit DMA mask a problem on modern machines?</summary>
Such a device can only reach the first 4 GB of physical memory. Buffers above that need bounce buffers, which cost a copy for every transfer, or memory allocated from the low zones (`ZONE_DMA32`), which is limited. Drivers for devices that can do more declare a 64-bit mask.

See: [dma-iommu.md](dma-iommu.md), "When the device cannot reach the buffer"

</details>
<details>
<summary>What is <code>dma_mapping_error()</code> for?</summary>
A mapping can fail, for example when the IOMMU's address space or the swiotlb pool is exhausted. The DMA address returned by `dma_map_single()` must be checked with `dma_mapping_error()` before it is given to the device; using a failed mapping would send the device to a wrong address.

See: [dma-iommu.md](dma-iommu.md), "The DMA API"

</details>
<details>
<summary>What is pass-through, and when is it used?</summary>
A device with an identity IOMMU domain: its DMA is not translated, and DMA addresses are physical addresses. It avoids the cost of building I/O page tables and invalidating the IOTLB, at the cost of protection. It is chosen with `iommu.passthrough=1` (or `iommu=pt`) for all devices, or per group through sysfs.

See: [dma-iommu.md](dma-iommu.md), "The default domain type"

</details>
<details>
<summary>Why must a device's driver be unbound before the device is given to VFIO?</summary>
A device can have only one driver, and the device's IOMMU domain must belong to the new owner. Unbinding the host driver stops the host from using the device; binding `vfio-pci` then lets VFIO take the device's group and set up its domain for the VM or the user-space driver. All devices of the IOMMU group must be released this way.

See: [dma-iommu.md](dma-iommu.md), "Giving a device to a VM or to user space"; the kernel documentation, [VFIO](https://docs.kernel.org/driver-api/vfio.html)

</details>

<details>
<summary>What is an SR-IOV virtual function, as seen by the host?</summary>
A lightweight PCI function that a physical device (the physical function, PF) creates on request, for example by writing a number to `/sys/bus/pci/devices/<PF>/sriov_numvfs`. Each VF has its own requester ID, so the IOMMU can give it its own domain, and its own BARs and MSI-X vectors, so it can be handed to one VM.

See: [../virtualization/network.md](../virtualization/network.md); [dma-iommu.md](dma-iommu.md)

</details>
<details>
<summary>Where is the driver core, and where are the PCI and NVMe drivers?</summary>
The driver core, which matches devices with drivers and calls `probe()`, is in `drivers/base/` (`dd.c`). PCI enumeration and support are in `drivers/pci/`, and the NVMe PCI driver in `drivers/nvme/host/pci.c`.

See: the kernel documentation, [The Linux Kernel Device Model](https://docs.kernel.org/driver-api/driver-model/overview.html)

</details>
<details>
<summary>How does a PCI device get MSI-X interrupts?</summary>
The driver asks with `pci_alloc_irq_vectors()`. The kernel programs the device's MSI-X table with an address and data for each vector, and each vector becomes a Linux IRQ that the driver registers a handler for. With an IOMMU that does interrupt remapping, the MSI address and data point into the remapping table instead of directly at a CPU.

See: the kernel documentation, [The MSI Driver Guide HOWTO](https://docs.kernel.org/PCI/msi-howto.html)

</details>

<details>
<summary>What is a device driver?</summary>
The part of the kernel that knows how to operate one kind of device: it sets the device up, gives it work through its registers and memory, handles its interrupts, and offers it to the rest of the kernel through a standard interface, such as a network interface or a block device. Programs never talk to the hardware directly; they use the interface.

See: the kernel documentation, [The Linux Kernel Device Model](https://docs.kernel.org/driver-api/driver-model/overview.html)

</details>
<details>
<summary>What is a bus, and how do PCI devices and platform devices differ?</summary>
A bus is the way devices are connected and found. PCI devices can be discovered: the kernel reads their IDs from configuration space. Platform devices, such as the parts of an Arm SoC, cannot be discovered; the firmware describes them in the device tree or ACPI tables, and the kernel creates them from that description.

See: the kernel documentation, [The Linux Kernel Device Model](https://docs.kernel.org/driver-api/driver-model/overview.html)

</details>
<details>
<summary>How does PCI Express differ from PCI?</summary>
PCI was a shared parallel bus. PCI Express uses point-to-point serial links of one or more lanes, carrying packets (transaction layer packets) between devices and the root complex, through switches. Software sees the same model as before: configuration space, BARs, and memory reads and writes.

See: the kernel documentation, [How To Write Linux PCI Drivers](https://docs.kernel.org/PCI/pci.html)

</details>
<details>
<summary>What are a root complex, a switch and an endpoint?</summary>
The root complex connects the CPU and memory to the PCIe fabric and starts the hierarchy; the IOMMU usually sits there. Switches fan one link out into several. Endpoints are the devices themselves, such as NICs and NVMe drives. `lspci -t` shows the tree.

See: [lspci(8)](https://man7.org/linux/man-pages/man8/lspci.8.html)

</details>
<details>
<summary>What is device firmware, and how does a driver load it?</summary>
Many devices run their own code, which the driver must send them at start-up. The driver calls `request_firmware()`, which reads the file from `/lib/firmware/` (or from the initramfs or the kernel image) and hands it to the driver. Missing firmware is a common reason a device does not work.

See: the kernel documentation, [Linux Firmware API](https://docs.kernel.org/driver-api/firmware/request_firmware.html)

</details>
<details>
<summary>Why is there no <code>/dev</code> file for a network card?</summary>
Network devices are not reached through a device file. The kernel registers them as network interfaces (`struct net_device`), with names such as `eth0` or `ens5`, and programs use them through sockets; tools such as `ip` configure them through netlink. They appear in `/sys/class/net/`.

See: the kernel documentation, [Linux allocated devices](https://docs.kernel.org/admin-guide/devices.html)

</details>
<details>
<summary>How do network interfaces get names such as <code>ens5</code>?</summary>
The kernel names them `eth0`, `eth1` and so on in the order the drivers find them, which can change. udev then renames them with predictable names built from where the device is, such as `ens5` (slot 5) or `enp3s0` (bus 3, slot 0). `ethtool -i <interface>` shows the driver and the PCI address behind a name.

See: [udev(7)](https://man7.org/linux/man-pages/man7/udev.7.html)

</details>
<details>
<summary>What is <code>ioctl()</code>?</summary>
A system call for device-specific operations that do not fit `read()` and `write()`, such as setting a terminal's speed or asking a disk for its size. The program passes a request number and an argument, and the driver interprets them. Newer interfaces often use sysfs or netlink instead.

See: [ioctl(2)](https://man7.org/linux/man-pages/man2/ioctl.2.html)

</details>
<details>
<summary>What is the difference between a kernel driver and a user-space driver?</summary>
A kernel driver runs in the kernel and offers the device through standard interfaces to all programs. A user-space driver, such as DPDK for NICs or SPDK for NVMe, maps the device's registers into one program with VFIO (or UIO) and drives it from there, avoiding system calls and interrupts for the lowest latency; the device is then unavailable to the rest of the system.

See: the kernel documentation, [VFIO](https://docs.kernel.org/driver-api/vfio.html)

</details>
<details>
<summary>What is blk-mq?</summary>
The multi-queue block layer: each CPU puts its I/O requests into its own software queue, and these are mapped to the device's hardware queues, so CPUs do not compete for one lock. It matches devices such as NVMe, which have one queue pair per CPU. The code is in `block/blk-mq.c`.

See: the kernel documentation, [Multi-Queue Block IO Queueing Mechanism (blk-mq)](https://docs.kernel.org/block/blk-mq.html)

</details>
<details>
<summary>What does <code>modinfo</code> show, and what are module aliases?</summary>
`modinfo <module>` shows a module's file, description, parameters, the firmware files it needs, and its aliases. The aliases are patterns of device IDs, such as `pci:v00001D0Fd0000EC20...`, that say which devices the module drives; udev matches a new device's `modalias` against them to load the right module.

See: the kernel documentation, [The Linux Kernel Device Model](https://docs.kernel.org/driver-api/driver-model/overview.html)

</details>
<details>
<summary>What is a uevent?</summary>
A message the kernel sends to user space when a device is added, removed or changed, with the device's path and attributes such as `MODALIAS`. udev listens for uevents and acts on them. The kernel side is in `lib/kobject_uevent.c`; `udevadm monitor` shows them as they happen.

See: [udev(7)](https://man7.org/linux/man-pages/man7/udev.7.html)

</details>
<details>
<summary>How is a PCI driver written, in outline?</summary>
It fills in a `struct pci_driver` with a table of the device IDs it supports and `probe()` and `remove()` functions, and registers it (for example with `module_pci_driver()`). In `probe()` it enables the device, maps its BARs, sets the DMA mask, allocates interrupts and registers the device with its subsystem, such as the network stack.

See: the kernel documentation, [How To Write Linux PCI Drivers](https://docs.kernel.org/PCI/pci.html)

</details>
<details>
<summary>What is device hotplug?</summary>
Adding or removing a device while the system runs. The bus driver detects the change (for PCIe, through hotplug events from the slot), creates or removes the device in the kernel, the matching driver's `probe()` or `remove()` runs, and a uevent tells udev. EBS volumes attached to a running EC2 instance are hot-added NVMe devices.

See: the kernel documentation, [The Linux Kernel Device Model](https://docs.kernel.org/driver-api/driver-model/overview.html)

</details>
<details>
<summary>Where are <code>request_firmware()</code>, the block layer and <code>struct pci_driver</code> in the source?</summary>
The firmware loader is in `drivers/base/firmware_loader/`, the block layer in `block/` (`blk-mq.c`), and `struct pci_driver` with the PCI driver API in `include/linux/pci.h`. Drivers are grouped by class under `drivers/`, such as `drivers/net/`, `drivers/nvme/` and `drivers/gpu/`.

See: the kernel documentation, [How To Write Linux PCI Drivers](https://docs.kernel.org/PCI/pci.html)

</details>

---

[dma-iommu.md](dma-iommu.md) | [../README.md](../README.md)
