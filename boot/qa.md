# Boot: Questions and Answers

<details>
<summary>What is the boot, as a chain of stages?</summary>
Firmware, then a bootloader, then the kernel, then the first process, PID 1. Each stage makes more of the machine usable and loads the next one into RAM: the firmware brings up memory and devices and loads the bootloader; the bootloader loads the kernel and the initramfs; the kernel sets itself up and runs `/init` from the initramfs, which ends by running the real init from the root file system, usually systemd. The firmware is a BIOS or UEFI on x86, and TF-A followed by UEFI or U-Boot on Arm.

See: [README.md](README.md)

</details>
<details>
<summary>What works at the moment of reset?</summary>
Almost nothing. One core runs, starting at a fixed address in flash or ROM: the reset vector `0xFFFFFFF0` on x86, the address in `RVBAR` on Arm. DRAM is not initialized yet, the devices are not set up, and the other cores are held. The first working memory is the CPU cache (x86) or on-chip SRAM (Arm).

See: [x86/hardware.md](x86/hardware.md), section 1; [arm/hardware.md](arm/hardware.md)

</details>
<details>
<summary>What are the firmware's three jobs?</summary>
Bring up the hardware (DRAM, then buses, PCI devices and the other cores), describe it for the OS (ACPI and SMBIOS tables, or a device tree, and the memory map), and find and start a bootloader, or the kernel directly.

See: [x86/hardware.md](x86/hardware.md); [arm/kernel.md](arm/kernel.md), sections 1 and 2

</details>
<details>
<summary>What does the bootloader do?</summary>
It finds the kernel file and the initramfs on the disk, copies both into RAM, prepares the kernel command line, fills in the information the kernel expects (the setup header on x86, the device tree address on arm64), and jumps to the kernel. GRUB also shows a menu and reads its configuration from `grub.cfg`.

See: [x86/kernel.md](x86/kernel.md), sections 1 and 2; [arm/kernel.md](arm/kernel.md), section 2

</details>
<details>
<summary>Which part of the kernel's boot depends on the architecture, and which part is shared?</summary>
The entry code, from the bootloader's handover to `start_kernel()`, is specific to each architecture: on x86 the setup code, the switches to protected and long mode, the decompressor and `startup_64`; on arm64 `head.S`, which sets up the exception level and turns the MMU on. From `start_kernel()` in `init/main.c` on, the code is shared; only `setup_arch()`, which it calls, is per architecture.

See: [x86/kernel.md](x86/kernel.md); [arm/kernel.md](arm/kernel.md); [kernel-init.md](kernel-init.md)

</details>
<details>
<summary>What are the two ways to reach the real root?</summary>
If rootfs contains `/init` (most distributions), the kernel runs it as PID 1, and user space loads drivers, mounts the real root (at `/sysroot` with systemd), switches root to it and runs the real init. Otherwise the kernel mounts the root itself in `prepare_namespace()`, using `root=`, `rootfstype=`, `rootflags=` and `ro`/`rw`, and runs `/sbin/init` or `init=`. The second way works only if the root disk's drivers are built into the kernel.

See: [kernel-init.md](kernel-init.md), section 4

</details>
<details>
<summary>Why does the boot run on only one CPU at first?</summary>
The other cores need memory, interrupt controllers and, later, a scheduler before they have anything useful to do. The firmware starts them only to set them up and then holds them; the kernel starts them again in `smp_init()`, after its own core subsystems are running.

See: [README.md](README.md), "Serial and parallel"; [kernel-init.md](kernel-init.md), section 3

</details>
<details>
<summary>Why can't the firmware use DRAM right after power-on?</summary>
DRAM does not work until the memory controller has been configured and trained for the installed memory modules, and that is a job of the firmware itself. Until then, the firmware uses memory inside the chip: the CPU cache on x86 (cache-as-RAM) or on-chip SRAM on Arm.

See: [x86/hardware.md](x86/hardware.md), sections 2 and 3; [arm/hardware.md](arm/hardware.md)

</details>

<details>
<summary>What is cache-as-RAM?</summary>
A mode in which the firmware uses the CPU cache as memory, without letting it write back to DRAM (also called no-eviction mode). It gives the early firmware a stack and a heap, so it can be written in C before DRAM works.

See: [x86/hardware.md](x86/hardware.md), section 2

</details>

<details>
<summary>What is the security processor in an x86 chip?</summary>
A small separate core inside the chip that starts before the x86 cores: the PSP (Platform Security Processor) on AMD and the CSME (Converged Security and Management Engine) on Intel. It verifies the firmware, and on AMD it also initializes DRAM before releasing the x86 cores from reset.

See: [x86/hardware.md](x86/hardware.md), section 0

</details>

<details>
<summary>Where does an x86 CPU fetch its first instruction?</summary>
At `0xFFFFFFF0`, the reset vector, 16 bytes below 4 GB. The chipset maps the top of the 4 GB address space to the flash chip that holds the firmware, and the instruction there jumps to the firmware's entry code. The CPU starts in 16-bit real mode, on one core, the bootstrap processor (BSP).

See: [x86/hardware.md](x86/hardware.md), section 1

</details>

<details>
<summary>What is the A20 line?</summary>
The 21st address line of x86. The 8086 wrapped addresses above 1 MB back to 0, and some old programs relied on it, so PCs kept the line disabled at reset. Software must enable it before using memory above 1 MB; the kernel's setup code does this before switching to protected mode.

See: [x86/kernel.md](x86/kernel.md), section 4

</details>
<details>
<summary>What do the UEFI phases SEC, PEI, DXE and BDS do?</summary>
SEC (Security) handles reset, sets up temporary memory (cache-as-RAM) and acts as the root of trust. PEI (Pre-EFI Initialization) initializes DRAM. DXE (Driver Execution Environment) initializes PCI and the other devices, starts the other cores and builds the ACPI and SMBIOS tables. BDS (Boot Device Selection) sets up the consoles, picks a boot entry and loads the bootloader.

See: [x86/hardware.md](x86/hardware.md), sections 2 to 5

</details>
<details>
<summary>What is CPU microcode, and when is it loaded?</summary>
A small firmware update for the CPU itself that fixes errata and security problems. The firmware loads one version at power-on, and Linux can load a newer one very early, from a microcode archive placed in front of the initramfs, before most of the kernel runs. Updates from the OS do not persist across a reboot, so they are loaded at every boot.

See: [x86/hardware.md](x86/hardware.md), section 2

</details>
<details>
<summary>How does the firmware tell the OS what hardware there is?</summary>
With tables it leaves in memory. On x86: ACPI tables (CPUs, interrupt controllers, power management, and which devices exist) and SMBIOS tables (the machine model and firmware version). On Arm: a device tree, or ACPI tables on servers. The memory map comes from the firmware too (e820 with a BIOS, the UEFI memory map).

See: [x86/hardware.md](x86/hardware.md), section 4; [arm/kernel.md](arm/kernel.md), section 2

</details>
<details>
<summary>What is ACPI, beyond its tables?</summary>
ACPI (Advanced Configuration and Power Interface) also contains code: the DSDT and SSDT tables hold AML bytecode that the kernel's ACPI interpreter runs to enumerate some devices, change power states, handle the power button and thermal events, and shut the machine down. So the firmware keeps a role while the OS runs.

See: [x86/hardware.md](x86/hardware.md), section 4

</details>
<details>
<summary>What is a device tree, and how is it made?</summary>
A description of hardware that cannot be discovered by probing, such as the devices of an Arm SoC: their addresses, interrupts and clocks. It is written as source (`.dts`), compiled by `dtc` into a binary blob (`.dtb`), and passed to the kernel by the bootloader. A running kernel shows it in `/sys/firmware/devicetree/base` (also `/proc/device-tree`).

See: [arm/kernel.md](arm/kernel.md), sections 2 and 3

</details>

<details>
<summary>How do you see the physical memory map that the firmware reported?</summary>
The kernel prints it at boot (the e820 map on x86, or the UEFI memory map), and `/proc/iomem` shows the current map of physical addresses: which ranges are RAM, which are reserved, and which belong to devices. The kernel reads the map in `setup_arch()` and gives the usable RAM to its memory allocators.

See: [x86/kernel.md](x86/kernel.md), section 3; [kernel-init.md](kernel-init.md), section 1

</details>

<details>
<summary>Does Arm have a BIOS?</summary>
No. The BIOS is tied to x86 (16-bit real mode and software interrupts). On Arm, secure firmware such as Trusted Firmware-A runs first, and then a bootloader: U-Boot on embedded boards, or UEFI firmware on servers. EC2 Graviton instances boot with UEFI.

See: [arm/kernel.md](arm/kernel.md), section 2

</details>

<details>
<summary>What is the difference between a BIOS and UEFI?</summary>
Both are firmware that starts the machine. A legacy BIOS starts the OS in 16-bit real mode, loads only the first sector of a disk, and offers services through software interrupts such as `int 0x13` (disk). UEFI is its modern replacement: a standard interface between firmware, boot applications and the OS. It understands partitions and FAT file systems and runs boot programs as files (EFI applications) from the ESP.

See: [x86/hardware.md](x86/hardware.md), sections 1 and 5

</details>

<details>
<summary>What are the MBR and the ESP?</summary>
The MBR (Master Boot Record) is the first 512-byte sector of a disk: 446 bytes of boot code, a table of four partitions, and the signature `0x55 0xAA`. A BIOS loads it to address `0x7C00` and runs it. The ESP (EFI System Partition) is a FAT partition that holds the EFI applications UEFI firmware can start, such as `grubx64.efi`.

See: [x86/hardware.md](x86/hardware.md), section 5; [README.md](README.md), step 2

</details>

<details>
<summary>What is the difference between an MBR and a GPT partition table?</summary>
An MBR holds four primary partitions, described in the disk's first sector with 32-bit sector numbers, so it reaches 2 TiB with 512-byte sectors. GPT (GUID Partition Table), part of the UEFI specification, holds many partitions with 64-bit sector numbers and keeps a backup copy at the end of the disk. UEFI boots from GPT disks with an ESP; a BIOS boots from MBR disks, or from GPT disks through a protective MBR and a small BIOS boot partition for GRUB.

See: [x86/hardware.md](x86/hardware.md), section 5; [x86/kernel.md](x86/kernel.md), section 1

</details>

<details>
<summary>What is the difference between <code>/boot</code> and <code>/boot/efi</code>?</summary>
`/boot/efi` is where the ESP, a FAT partition that the UEFI firmware can read, is mounted; it holds the EFI applications such as shim and GRUB. `/boot` holds the kernels and initramfs images, which GRUB reads, and is often a separate partition with a file system that GRUB understands, or simply a directory on the root file system.

See: [x86/hardware.md](x86/hardware.md), section 5

</details>

<details>
<summary>How does UEFI know what to boot?</summary>
From boot entries in its non-volatile variables (NVRAM): each `Boot####` variable names a device and a file, such as `\EFI\<distribution>\shimx64.efi`, and `BootOrder` lists the entries to try in order. If none works, it falls back to the default path `\EFI\BOOT\BOOTX64.EFI` (`BOOTAA64.EFI` on arm64) on each disk's ESP. On Linux, `efibootmgr` lists and changes the entries.

See: [x86/hardware.md](x86/hardware.md), section 5

</details>

<details>
<summary>What are UEFI boot services and runtime services?</summary>
Boot services (memory allocation, device access, loading images) are available only until the OS calls `ExitBootServices()`; after that, the OS owns the hardware. Runtime services stay available to the OS while it runs: reading and writing UEFI variables, the time, and resetting the system. Linux calls them through `efi` code in `drivers/firmware/efi/`.

See: the kernel documentation, [The EFI Boot Stub](https://docs.kernel.org/admin-guide/efi-stub.html)

</details>
<details>
<summary>Where can Linux read UEFI variables such as the boot entries?</summary>
In `/sys/firmware/efi/efivars/`, one file per variable, through the efivarfs file system. The directory `/sys/firmware/efi` exists only when the system booted through UEFI. `efibootmgr` uses these files to list and change `Boot####` and `BootOrder`.

See: [x86/kernel.md](x86/kernel.md), "Observing it on a running system"

</details>

<details>
<summary>What is Secure Boot, and what is shim for?</summary>
With Secure Boot on, UEFI firmware runs only EFI applications signed with a key it trusts, and each stage checks the signature of the next: the firmware checks the bootloader, the bootloader checks the kernel, and the kernel can require signed modules. Most firmware trusts Microsoft's key, so distributions ship `shim`, a small first stage signed by Microsoft that carries the distribution's own key and then checks GRUB and the kernel with it.

See: [x86/kernel.md](x86/kernel.md), section 1; the kernel documentation, [Kernel module signing facility](https://docs.kernel.org/admin-guide/module-signing.html)

</details>

<details>
<summary>What is measured boot, and how does it differ from Secure Boot?</summary>
Secure Boot enforces: a stage that is not signed with a trusted key does not run. Measured boot only records: each stage hashes the next one into the PCRs of a TPM (Trusted Platform Module) before running it. The PCR values can later prove what booted (remote attestation) or unlock a disk only if the boot was unchanged.

See: the kernel documentation, [Trusted Platform Module documentation](https://docs.kernel.org/security/tpm/index.html)

</details>

<details>
<summary>What is a unified kernel image (UKI)?</summary>
A single EFI application that contains the kernel, the initramfs and the command line, with a small EFI stub (systemd-stub) in front. Firmware or a boot manager runs it directly, and Secure Boot can then sign all three parts together, including the command line.

See: [x86/kernel.md](x86/kernel.md), section 2

</details>

<details>
<summary>What is PXE boot?</summary>
Booting over the network: the firmware gets an address and the name of a boot file by DHCP, downloads the file (a bootloader) by TFTP or HTTP, and runs it; the bootloader then downloads the kernel and the initramfs the same way. It is used to install or run machines that have no local OS.

See: [x86/hardware.md](x86/hardware.md), section 5

</details>

<details>
<summary>How does a VM boot differently from a physical machine?</summary>
The hypervisor provides virtual firmware, a BIOS or UEFI, and the hardware bring-up is done for the guest, so the guest's boot effectively starts when that firmware loads the bootloader. EC2 instances boot with legacy BIOS or UEFI depending on the AMI and the instance type, and Graviton instances always use UEFI.

See: [README.md](README.md), "Virtual machines"; AWS, [Amazon EC2 boot modes](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ami-boot.html)

</details>

<details>
<summary>What are vmlinuz and vmlinux?</summary>
`vmlinux` is the kernel itself, as the build produces it: an uncompressed ELF file. `vmlinuz` is the name of the kernel file in `/boot`. On x86 it is a bzImage: real-mode setup code, a decompressor and a compressed `vmlinux`. On arm64 it is usually a compressed `Image`.

See: [x86/kernel.md](x86/kernel.md), section 2; [arm/kernel.md](arm/kernel.md), section 2

</details>
<details>
<summary>What is the initramfs, and why do most systems need one?</summary>
It is a compressed cpio archive of a small file system, which the bootloader loads next to the kernel and the kernel unpacks into memory. Distribution kernels build most drivers as modules, so the drivers needed to reach the root disk (the storage controller, LVM, encryption, network storage) are not in the kernel. The initramfs carries them, plus a `/init` program that loads them and mounts the real root.

See: [kernel-init.md](kernel-init.md), section 4

</details>
<details>
<summary>What is the kernel command line, and where can you read it?</summary>
A string of options the bootloader passes to the kernel, such as `root=UUID=...`, `ro`, `console=ttyS0` or `init=`. The kernel reads it early in `start_kernel()`. On a running system it is in `/proc/cmdline`.

See: [kernel-init.md](kernel-init.md), sections 1 and 4

</details>
<details>
<summary>What are PID 0, PID 1 and PID 2?</summary>
PID 0 is the boot task (`init_task`): it runs `start_kernel()` and then becomes the boot CPU's idle task. PID 1 starts as the kernel thread `kernel_init` and then becomes the first user-space program (`/init`, later systemd). PID 2 is `kthreadd`, which creates all other kernel threads.

See: [kernel-init.md](kernel-init.md), section 2

</details>
<details>
<summary>What happens if PID 1 cannot start, or exits?</summary>
If no init program can be run, the kernel panics with "No working init found." If PID 1 exits later, the kernel also panics ("Attempted to kill init!"), because PID 1 is the parent that adopts orphaned processes and the system cannot run without it.

See: [kernel-init.md](kernel-init.md), section 3

</details>
<details>
<summary>Does the kernel read <code>/etc/fstab</code>?</summary>
No. The kernel mounts only the root file system, from `root=` on the command line (or leaves that to `/init`). The other file systems in `/etc/fstab` are mounted later by PID 1, for example by systemd through `systemd-fstab-generator`.

See: [kernel-init.md](kernel-init.md), section 5

</details>
<details>

<summary>What changes between real mode, protected mode and long mode?</summary>
Real mode is the 16-bit mode of the 8086: segment:offset addresses, about 1 MB reachable, no protection. Protected mode (32-bit) adds segment descriptors from the GDT and privilege levels; it is entered by setting `CR0.PE`. Long mode (64-bit) needs paging: the code turns on PAE in `CR4`, sets `EFER.LME`, loads page tables into `CR3` and sets `CR0.PG`.

See: [x86/kernel.md](x86/kernel.md), sections 3 to 5

</details>
<details>
<summary>What is a boot protocol?</summary>
The contract between a bootloader and the kernel: where the kernel must be loaded, where execution starts, and what the CPU state and registers must be. On x86 it is the Linux/x86 boot protocol, with the setup header and `boot_params`. On arm64 it is "Booting AArch64 Linux": the image at a 2 MB aligned address, `x0` holding the device tree address, the MMU off, interrupts masked, and only the primary CPU running.

See: [x86/kernel.md](x86/kernel.md), section 2; [arm/kernel.md](arm/kernel.md), section 3

</details>
<details>
<summary>What is the EFI stub?</summary>
Code linked into the kernel image that makes the image a valid EFI application (a PE/COFF executable). UEFI firmware, or GRUB in UEFI mode, can then run the kernel file directly. The stub gathers what the kernel needs from the firmware (the memory map, the command line), exits UEFI boot services and enters the kernel.

See: [x86/kernel.md](x86/kernel.md), section 2; [arm/kernel.md](arm/kernel.md), section 2

</details>
<details>
<summary>What is KASLR, and how do you turn it off?</summary>
Kernel address space layout randomization: the kernel is placed at a random physical address and mapped at a random virtual offset at each boot, so an attacker cannot know where kernel code and data are. `nokaslr` on the command line turns it off.

See: [x86/kernel.md](x86/kernel.md), section 6; [arm/kernel.md](arm/kernel.md), section 5

</details>
<details>
<summary>Why does the kernel need an identity map when it turns on paging or the MMU?</summary>
The instruction that turns translation on is fetched from a physical address, and the next instruction is fetched through the new page tables. If the page tables did not map that code at the same address (virtual address equal to physical address), the CPU would lose its place. The kernel jumps to its real virtual address afterwards and drops the identity mapping.

See: [x86/kernel.md](x86/kernel.md), section 7; [arm/kernel.md](arm/kernel.md), sections 4 and 5

</details>
<details>
<summary>What are Arm exception levels, and which one runs Linux?</summary>
EL0 runs applications, EL1 the OS kernel, EL2 a hypervisor, and EL3 the secure monitor (firmware such as TF-A BL31). The boot starts at EL3 and steps down. Linux is entered at EL2 or EL1; a kernel that supports VHE can run itself at EL2 to host VMs efficiently.

See: [arm/kernel.md](arm/kernel.md), "Exception levels"

</details>
<details>
<summary>How are the other CPU cores started?</summary>
On x86, the boot CPU sends each other core an INIT interrupt and then startup interrupts (SIPI) with the address of the code to run. On arm64, the kernel asks the firmware with a PSCI `CPU_ON` call (an `SMC` instruction to EL3), or releases a core waiting on a spin table. Each core then sets up its own mode and MMU and joins the scheduler.

See: [x86/hardware.md](x86/hardware.md), section 4; [arm/kernel.md](arm/kernel.md), "The other CPUs"

</details>
<details>
<summary>What are the main jobs of <code>start_kernel()</code>?</summary>
On the boot CPU only: architecture setup (`setup_arch()`: the memory map, ACPI or device tree, the final page tables), the command line, the exception handlers, the memory allocators, the scheduler, interrupts and timers (and then turning interrupts on), the console, and the process, file system and cgroup basics. It ends by calling `rest_init()`.

See: [kernel-init.md](kernel-init.md), section 1

</details>
<details>
<summary>What does <code>kernel_init()</code> do before it runs user space?</summary>
It starts the other CPUs (`smp_init()`), runs every built-in driver's and subsystem's initialization (the initcalls), waits for the initramfs to be unpacked, opens `/dev/console`, mounts the root itself if the initramfs has no `/init`, frees the memory used only during boot, and then runs the first user-space program.

See: [kernel-init.md](kernel-init.md), section 3

</details>
<details>
<summary>What is the difference between rootfs and the real root file system?</summary>
rootfs is an in-memory file system (ramfs or tmpfs) that the kernel always mounts as `/` early in boot; the initramfs is unpacked into it. The real root file system is the one on disk (ext4, xfs, ...) named by `root=`. The boot switches from the first to the second.

See: [kernel-init.md](kernel-init.md), section 4

</details>
<details>
<summary>Why is the root often mounted read-only first?</summary>
So that it can be checked with fsck before anything writes to it. After the check, the root is remounted read-write according to `/etc/fstab` (with systemd, by `systemd-remount-fs.service`).

See: [kernel-init.md](kernel-init.md), sections 4 and 5

</details>
<details>
<summary>Where does the boot stop being serial?</summary>
In `kernel_init()`, after `smp_init()` has started the other CPUs: from then on, kernel threads and background work run on several CPUs at once, while PID 1 still runs the initcalls in order. User space is mostly parallel: systemd starts every unit whose dependencies are met at the same time.

See: [README.md](README.md), "Serial and parallel"; [kernel-init.md](kernel-init.md)

</details>
<details>
<summary>Where does the x86 kernel's code start, and in which order does it run?</summary>
With the 16-bit boot protocol: `arch/x86/boot/header.S` (`start_of_setup`) and `arch/x86/boot/main.c` (`main()`, real mode), then `pm.c` and `pmjump.S` (to protected mode), then `arch/x86/boot/compressed/head_64.S` (`startup_32`, to long mode, then `startup_64`) and `misc.c` (`extract_kernel()`), then `arch/x86/kernel/head_64.S` (`startup_64` of the kernel proper), `head64.c` (`x86_64_start_kernel()`), and `start_kernel()`.

See: [x86/kernel.md](x86/kernel.md)

</details>
<details>
<summary>Where does the arm64 kernel's code start?</summary>
In `arch/arm64/kernel/head.S`: `primary_entry` (MMU off: save the boot arguments, build the identity map, set up the exception level and the CPU), `__primary_switch` (turn the MMU on, map the kernel at its virtual address), and `__primary_switched` (stack, exception vectors, then `start_kernel()`).

See: [arm/kernel.md](arm/kernel.md), sections 4 to 6

</details>
<details>
<summary>Where are <code>start_kernel()</code>, <code>rest_init()</code> and <code>kernel_init()</code>?</summary>
All in `init/main.c`, together with `kernel_init_freeable()` and the code that tries the init programs. `setup_arch()` is in each architecture's `arch/*/kernel/setup.c`.

See: [kernel-init.md](kernel-init.md)

</details>
<details>
<summary>What are initcalls, and in what order do they run?</summary>
Functions that built-in code registers to run at boot, with macros from `include/linux/init.h`. They run in levels: early, then core, postcore, arch, subsys, fs, rootfs, device and late. Within a level, they run in link order. A built-in driver's `module_init()` becomes a device-level initcall.

See: [kernel-init.md](kernel-init.md), section 3

</details>
<details>
<summary>What does <code>__init</code> mean on a kernel function?</summary>
It puts the function in a special section that is needed only during boot. `kernel_init()` frees that whole section before it runs user space, so boot-only code does not use memory afterwards. `__initdata` does the same for data.

See: [kernel-init.md](kernel-init.md), section 3

</details>
<details>
<summary>Where are the initramfs unpacked and the root mounted?</summary>
The initramfs is unpacked by `populate_rootfs()` in `init/initramfs.c`, which runs as an initcall. The kernel mounts the root itself in `prepare_namespace()` in `init/do_mounts.c`.

See: [kernel-init.md](kernel-init.md), section 4

</details>

<details>
<summary>In which order does the kernel try programs for PID 1?</summary>
First `/init` in the initramfs (or `rdinit=`). Then the program given by `init=`, and if that fails, it panics. Without `init=`, it tries the build-time default (`CONFIG_DEFAULT_INIT`), then `/sbin/init`, `/etc/init`, `/bin/init` and `/bin/sh`. The code is `kernel_init()` in `init/main.c`.

See: [kernel-init.md](kernel-init.md), section 3

</details>

<details>
<summary>Where does GRUB's menu come from, and how do you change the kernel command line for good?</summary>
From `grub.cfg` on the boot partition, which is generated by `grub-mkconfig` (`grub2-mkconfig` on some distributions) from `/etc/default/grub` and the scripts in `/etc/grub.d/`. To add a kernel option permanently, edit `GRUB_CMDLINE_LINUX` in `/etc/default/grub` and regenerate `grub.cfg`; editing `grub.cfg` directly is lost at the next regeneration. Some distributions also provide `grubby`. For one boot, press `e` in the GRUB menu and edit the `linux` line.

See: [x86/kernel.md](x86/kernel.md), section 1

</details>
<details>
<summary>When must the initramfs be rebuilt?</summary>
When something it carries changes: a new kernel (each kernel has its own initramfs, with modules of the same version), a driver needed for the root device, the configuration of LVM, RAID or disk encryption, or files copied into it such as `/etc/fstab` entries the initramfs uses. Package managers rebuild it when they install a kernel; by hand, use `dracut -f` or `update-initramfs -u`.

See: [kernel-init.md](kernel-init.md), section 4; [dracut(8)](https://man7.org/linux/man-pages/man8/dracut.8.html)

</details>
<details>
<summary>What is a kernel module, and where do modules live?</summary>
A piece of the kernel, such as a driver or a file system, built as a separate file (`.ko`) that can be loaded into the running kernel and removed again, instead of being built in. Modules for a kernel version live in `/lib/modules/<version>/`; `modprobe` loads a module together with the modules it depends on, and `lsmod` lists the loaded ones. A module only works with the kernel it was built for.

See: [kernel-init.md](kernel-init.md), section 4

</details>
<details>
<summary>What files about the kernel are in <code>/boot</code>?</summary>
For each installed kernel version: the kernel image (`vmlinuz-<version>`), its initramfs (`initramfs-<version>.img` or `initrd.img-<version>`), and usually the build configuration (`config-<version>`) and the symbol table (`System.map-<version>`). `uname -r` prints the version of the running kernel, so `/boot/config-$(uname -r)` shows how it was built.

See: [README.md](README.md), "What lives where"

</details>
<details>
<summary>Why should <code>/etc/fstab</code> and <code>root=</code> refer to disks by UUID?</summary>
Device names such as `/dev/nvme0n1` or `/dev/sda` are assigned in the order devices are found, which can change between boots, for example when a volume is added. A file system's UUID (or a partition's PARTUUID or LABEL) stays the same, so `root=UUID=...` and `UUID=...` lines in `/etc/fstab` always find the right file system. `blkid` shows them.

See: [kernel-init.md](kernel-init.md), sections 4 and 5

</details>
<details>
<summary>What is a serial console, and why does it matter on servers and VMs?</summary>
A console on a serial port, such as `ttyS0` on x86 or `ttyAMA0` or `ttyS0` on Arm servers, selected with `console=` on the kernel command line. It shows the kernel's messages from early boot, before any network or graphical console exists, so it is the place to see why a machine does not boot. On EC2, the instance console output and the EC2 serial console show it.

See: the kernel documentation, [Linux Serial Console](https://docs.kernel.org/admin-guide/serial-console.html)

</details>
<details>
<summary>Where do the kernel's boot messages go, and how do you read them?</summary>
The kernel writes its messages (with `printk()`) into a ring buffer in memory, and copies them to the consoles. `dmesg` reads the ring buffer, and on systemd systems `journalctl -k -b` shows the kernel messages of the current boot. Each message has a log level, from 0 (emergency) to 7 (debug); `loglevel=` and `quiet` on the command line choose which ones reach the console.

See: the kernel documentation, [Message logging with printk](https://docs.kernel.org/core-api/printk-basics.html)

</details>
<details>
<summary>What is a kernel panic, and what happens after one?</summary>
A fatal error from which the kernel cannot continue, such as no working init or a crash in an interrupt handler. The kernel prints the reason and a stack trace on the console and stops. With `panic=N` on the command line it reboots after N seconds, and with kdump configured it boots a second kernel to save a memory dump.

See: [kernel-init.md](kernel-init.md), section 3; the kernel documentation, [Documentation for Kdump](https://docs.kernel.org/admin-guide/kdump/kdump.html)

</details>
<details>
<summary>What are kexec and kdump?</summary>
kexec loads a new kernel from the running one and jumps to it, without going back through the firmware and the bootloader. kdump uses it for crash dumps: a second kernel is loaded in advance into memory reserved with `crashkernel=`, and when the first kernel panics, the second one boots and saves the first one's memory (`/proc/vmcore`) to disk for analysis.

See: the kernel documentation, [Documentation for Kdump](https://docs.kernel.org/admin-guide/kdump/kdump.html)

</details>
<details>
<summary>What are systemd targets, and which one is reached at the end of a normal boot?</summary>
Units that group other units into a state of the system, like the old runlevels. A server normally boots to `multi-user.target`, a desktop to `graphical.target`; `default.target` points to one of them. `rescue.target` gives a single-user root shell with the local file systems mounted, and `emergency.target` a shell with only the root mounted, read-only. `systemd.unit=` on the kernel command line chooses one for a single boot.

See: systemd, [bootup(7)](https://man7.org/linux/man-pages/man7/bootup.7.html) and [systemd.special(7)](https://man7.org/linux/man-pages/man7/systemd.special.7.html)

</details>
<details>
<summary>How do you find what makes a boot slow?</summary>
`systemd-analyze` shows how long the firmware, the bootloader, the kernel (with the initramfs) and user space took. `systemd-analyze blame` lists the units by the time they took, and `systemd-analyze critical-chain` shows the chain of units that the end of the boot waited for, which is what to fix first.

See: systemd, [systemd-analyze(1)](https://man7.org/linux/man-pages/man1/systemd-analyze.1.html)

</details>
<details>
<summary>What can you do when the root file system cannot be mounted?</summary>
The initramfs usually stops in an emergency shell after a timeout. From there, check that the disk and its partitions are visible (`ls /dev`, `blkid`), compare them with `root=` in `/proc/cmdline`, and check whether the needed drivers are in the initramfs. Common causes are a wrong UUID in `root=` or `/etc/fstab`, a missing storage driver in the initramfs, and a damaged file system. With dracut, `rd.break` on the command line stops in the initramfs on purpose, before the switch to the real root.

See: [kernel-init.md](kernel-init.md), section 4

</details>

<details>
<summary>Why is the kernel compressed?</summary>
A compressed kernel is smaller on disk and faster to read from slow storage, and decompressing in memory is fast. On x86 the bzImage carries its own decompressor; on arm64 the bootloader decompresses a compressed `Image`, unless the kernel is built as a self-decompressing EFI application.

See: [x86/kernel.md](x86/kernel.md), section 6; [arm/kernel.md](arm/kernel.md), section 2

</details>

<details>
<summary>What is the kernel's high virtual address on x86_64, and why is the kernel mapped there?</summary>
The kernel image is linked to run at `0xffffffff81000000`, in the top 2 GB of the address space. Keeping the kernel in the upper half leaves the lower half to user programs, and every process's page tables map the kernel at the same place, so a system call or an interrupt can enter the kernel without loading a different address space. (With page table isolation, the Meltdown mitigation, user mode sees only a small part of the kernel, and entering the kernel does switch page tables.)
See: [x86/kernel.md](x86/kernel.md), section 7
</details>
<details>
<summary>What is the setup header, and who writes it?</summary>
A structure near the start of the x86 kernel image, defined by the boot protocol. The kernel build fills in fields such as the protocol version and where the protected-mode code expects to run, and the bootloader reads those fields and writes others, such as where it put the initramfs and the command line and the kind of loader it is. The kernel copies it into `boot_params`.

See: [x86/kernel.md](x86/kernel.md), section 2

</details>

<details>
<summary>What is the difference between an initrd and an initramfs?</summary>
An initrd is an image of a file system (for example ext2) that the kernel puts in a RAM disk, a block device in memory, and mounts. An initramfs is a cpio archive that the kernel unpacks into rootfs, an in-memory file system, so no block device or file system driver is needed. Modern systems use an initramfs, though tools and boot options still call it initrd.

See: [kernel-init.md](kernel-init.md), section 4; the kernel documentation, [Using the initial RAM disk (initrd)](https://docs.kernel.org/admin-guide/initrd.html)

</details>
<details>
<summary>What does <code>bzImage</code> mean?</summary>
"Big zImage": a compressed kernel image whose protected-mode part is loaded at 1 MB and above, instead of below 640 KB as the older zImage was, so it can be large. The "bz" does not mean bzip2; the compression can be gzip, XZ, Zstandard or others.

See: [x86/kernel.md](x86/kernel.md), section 2

</details>

<details>
<summary>What does <code>init=/bin/sh</code> do, and when is it used?</summary>
It makes a shell the first program, instead of systemd. Nothing else starts: no services, no other file systems, and often a read-only root. It is a last resort for repairs, such as resetting a forgotten root password; `mount -o remount,rw /` makes the root writable first.

See: [kernel-init.md](kernel-init.md), section 3

</details>
<details>
<summary>How are options passed to modules, and how does the kernel find a module's dependencies?</summary>
A built-in module's parameter is given on the kernel command line as `module.parameter=value`; a loadable one's is given to `modprobe`, or set in `/etc/modprobe.d/`. `depmod` records which modules depend on which in `/lib/modules/<version>/modules.dep`, and `modprobe` uses it to load the dependencies first.

See: the kernel documentation, [The kernel's command-line parameters](https://docs.kernel.org/admin-guide/kernel-parameters.html)

</details>
<details>
<summary>What is <code>earlycon</code>, and why is it needed?</summary>
An early console that the kernel sets up before its normal console drivers are running, writing straight to a UART at a known address. Without it, messages from the first part of the boot cannot be seen, which is often where a kernel that does not boot gets stuck.

See: the kernel documentation, [The kernel's command-line parameters](https://docs.kernel.org/admin-guide/kernel-parameters.html)

</details>
<details>
<summary>What does the idle task do?</summary>
It runs on a CPU when no other task is ready (one per CPU, PID 0). It puts the CPU into a low-power state, chosen by the cpuidle governor from the states the CPU or firmware offers, until an interrupt arrives. Its code is in `kernel/sched/idle.c`.

See: [kernel-init.md](kernel-init.md), section 2

</details>
<details>
<summary>Why is PID 1 special to the rest of the system?</summary>
It is the parent of all user processes, directly or not. When a process's parent exits, the process is given to PID 1 (or to a subreaper), which must collect its exit status, or it stays a zombie. The kernel does not let PID 1 be killed by signals it has not asked for, and the system panics if it exits.

See: [kernel-init.md](kernel-init.md), section 3

</details>
<details>
<summary>What happens when the system shuts down or reboots?</summary>
systemd stops the services in reverse dependency order, unmounts the file systems (or remounts them read-only), and calls the `reboot()` system call. The kernel shuts down the devices and then resets or powers off the machine: through ACPI or UEFI runtime services on x86, or PSCI `SYSTEM_RESET` and `SYSTEM_OFF` on arm64. The code is in `kernel/reboot.c`.

See: the kernel source, `kernel/reboot.c`; systemd, [bootup(7)](https://man7.org/linux/man-pages/man7/bootup.7.html)

</details>
<details>
<summary>What is the difference between a cold boot and a warm reboot?</summary>
A cold boot starts from power-off, so the firmware runs every step, including memory training. A warm reboot resets the CPU with the power on, and the firmware may skip some steps. kexec goes further and skips the firmware entirely by starting the new kernel from the old one.

See: [x86/hardware.md](x86/hardware.md); the kernel documentation, [Documentation for Kdump](https://docs.kernel.org/admin-guide/kdump/kdump.html)

</details>
<details>
<summary>What are <code>__setup()</code> and <code>early_param()</code>?</summary>
Macros in `include/linux/init.h` with which built-in code registers a handler for a kernel command-line option. `early_param()` handlers run very early, from `parse_early_param()` in `start_kernel()`, for options that must take effect before most of the kernel is set up; `__setup()` handlers run later, when the command line is parsed fully.

See: [kernel-init.md](kernel-init.md), section 1; the kernel source, `include/linux/init.h`

</details>
<details>
<summary>Where does the kernel's linker script put the <code>__init</code> sections?</summary>
`include/asm-generic/vmlinux.lds.h` defines the sections for all architectures, and each architecture's `vmlinux.lds.S` (such as `arch/x86/kernel/vmlinux.lds.S`) places them. The boot-only code and data are grouped between the symbols `__init_begin` and `__init_end`, which is the range the kernel frees after boot.

See: [kernel-init.md](kernel-init.md), section 3

</details>
<details>
<summary>What are <code>System.map</code> and <code>/proc/kallsyms</code>?</summary>
Tables of the kernel's symbols and their addresses. `System.map` is written at build time; `/proc/kallsyms` shows the running kernel's symbols, including loaded modules, at their real addresses after KASLR (shown only to privileged users). Crash and trace tools use them to turn addresses into function names.

See: [x86/kernel.md](x86/kernel.md), section 6

</details>
<details>
<summary>Where is the EFI stub in the source?</summary>
In `drivers/firmware/efi/libstub/`: the code shared by the architectures (such as `efi-stub.c` and `fdt.c`) and the architecture parts, such as `x86-stub.c`.

See: [x86/kernel.md](x86/kernel.md), section 2; [arm/kernel.md](arm/kernel.md), section 2

## </details>

[README.md](README.md) | [../README.md](../README.md)
