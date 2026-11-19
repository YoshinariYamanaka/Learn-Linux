# Boot

How a computer goes from power-on to the first user-space process. The hardware and firmware steps, and the kernel's entry code, differ between architectures, so they have one directory each. From `start_kernel()` on, the kernel code is shared.
| Part | x86 | Arm |
| -------------------------------------------------------- | ---------------------------------- | ---------------------------------- |
| Hardware and firmware: from reset until the bootloader | [x86/hardware.md](x86/hardware.md) | [arm/hardware.md](arm/hardware.md) |
| Kernel entry: from the bootloader until `start_kernel()` | [x86/kernel.md](x86/kernel.md) | [arm/kernel.md](arm/kernel.md) |
| Kernel initialization: from `start_kernel()` until PID 1 | [kernel-init.md](kernel-init.md) | [kernel-init.md](kernel-init.md) |

## What lives where

Each program comes from somewhere and is copied into RAM before it runs. The firmware lives in a flash chip on the motherboard. The bootloader, the kernel and the initramfs are files on the disk. The operating system lives on the root partition.
The same picture is shown for each step below, with every arrow of the whole boot. Cylinders are files, on the disk or in memory. Rectangles are programs and data in RAM, and rounded boxes are processes. Each arrow's label says what happens and, where it is not obvious, who does it.
In each step, dark blue and thick arrows mark what happens in that step, light blue what earlier steps did, and a dashed outline what is not in RAM yet. The x86 names are used; Arm differs in the details given in its pages.

### 1. The firmware runs from the flash

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#ffffff", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#cbd5e1", "titleColor": "#334155", "fontSize": "22px"}, "flowchart": {"rankSpacing": 30, "nodeSpacing": 20, "subGraphTitleMargin": {"top": 6, "bottom": 10}}}}%%
flowchart TB
  subgraph MB["Motherboard"]
    CPU["CPU"]
    FW["Firmware<br/>BIOS or UEFI<br/>in the SPI flash"]
  end
  subgraph DISK["Disk"]
    GRUBF[("GRUB<br/>ESP or MBR")]
    CFG[("/boot: grub.cfg")]
    VMLZF[("/boot: vmlinuz")]
    IRDF[("/boot: initramfs")]
    SYSF[("Root partition<br/>systemd, /etc, /usr")]
  end
  subgraph RAM["RAM"]
    GRUBM["GRUB"]
    VMLZM["vmlinuz<br/>setup code,<br/>decompressor,<br/>compressed kernel"]
    KERN["Kernel: vmlinux"]
    IRDM["initramfs<br/>cpio archive"]
    RFS[("rootfs<br/>initramfs files")]
    INIT(["PID 1: /init"])
    OS(["PID 1: systemd<br/>and the OS"])
  end
  CPU == "runs" ==> FW
  FW -- "1. firmware reads" --> GRUBF
  GRUBF -- "2. copies, 3. runs" --> GRUBM
  CFG -- "GRUB reads" --> GRUBM
  VMLZF -- "GRUB copies" --> VMLZM
  IRDF -- "GRUB copies" --> IRDM
  VMLZM -- "decompresses" --> KERN
  IRDM -- "kernel unpacks" --> RFS
  RFS -- "kernel runs" --> INIT
  INIT -- "switch root" --> OS
  SYSF -- "loaded from" --> OS
  classDef now fill:#4F81BD,stroke:#2f5f99,color:#ffffff
  classDef done fill:#4BACC6,stroke:#3a8fa6,color:#ffffff
  classDef idle fill:#ffffff,stroke:#94a3b8,color:#1e293b
  classDef todo fill:#ffffff,stroke:#94a3b8,stroke-dasharray:5 4,color:#64748b
  class CPU,FW now
  class GRUBF,CFG,VMLZF,IRDF,SYSF idle
  class GRUBM,VMLZM,KERN,IRDM,RFS,INIT,OS todo
  linkStyle 0 stroke:#2f5f99,stroke-width:3px
  style MB fill:#f8fafc,stroke:#94a3b8,color:#334155
  style DISK fill:#f8fafc,stroke:#94a3b8,color:#334155
  style RAM fill:#f8fafc,stroke:#94a3b8,color:#334155,stroke:#2f5f99,stroke-width:3px
```

- The CPU starts at the reset vector and runs the firmware straight from the SPI flash. The firmware is a legacy BIOS or UEFI.
- The firmware initializes RAM (the thick outline), then the devices, including the disk. See [x86/hardware.md](x86/hardware.md) and [arm/hardware.md](arm/hardware.md).

### 2. The firmware loads GRUB

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#ffffff", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#cbd5e1", "titleColor": "#334155", "fontSize": "22px"}, "flowchart": {"rankSpacing": 30, "nodeSpacing": 20, "subGraphTitleMargin": {"top": 6, "bottom": 10}}}}%%
flowchart TB
  subgraph MB["Motherboard"]
    CPU["CPU"]
    FW["Firmware<br/>BIOS or UEFI<br/>in the SPI flash"]
  end
  subgraph DISK["Disk"]
    GRUBF[("GRUB<br/>ESP or MBR")]
    CFG[("/boot: grub.cfg")]
    VMLZF[("/boot: vmlinuz")]
    IRDF[("/boot: initramfs")]
    SYSF[("Root partition<br/>systemd, /etc, /usr")]
  end
  subgraph RAM["RAM"]
    GRUBM["GRUB"]
    VMLZM["vmlinuz<br/>setup code,<br/>decompressor,<br/>compressed kernel"]
    KERN["Kernel: vmlinux"]
    IRDM["initramfs<br/>cpio archive"]
    RFS[("rootfs<br/>initramfs files")]
    INIT(["PID 1: /init"])
    OS(["PID 1: systemd<br/>and the OS"])
  end
  CPU -- "runs" --> FW
  FW == "1. firmware reads" ==> GRUBF
  GRUBF == "2. copies, 3. runs" ==> GRUBM
  CFG -- "GRUB reads" --> GRUBM
  VMLZF -- "GRUB copies" --> VMLZM
  IRDF -- "GRUB copies" --> IRDM
  VMLZM -- "decompresses" --> KERN
  IRDM -- "kernel unpacks" --> RFS
  RFS -- "kernel runs" --> INIT
  INIT -- "switch root" --> OS
  SYSF -- "loaded from" --> OS
  classDef now fill:#4F81BD,stroke:#2f5f99,color:#ffffff
  classDef done fill:#4BACC6,stroke:#3a8fa6,color:#ffffff
  classDef idle fill:#ffffff,stroke:#94a3b8,color:#1e293b
  classDef todo fill:#ffffff,stroke:#94a3b8,stroke-dasharray:5 4,color:#64748b
  class CPU done
  class FW,GRUBF,GRUBM now
  class CFG,VMLZF,IRDF,SYSF idle
  class VMLZM,KERN,IRDM,RFS,INIT,OS todo
  linkStyle 1 stroke:#2f5f99,stroke-width:3px
  linkStyle 2 stroke:#2f5f99,stroke-width:3px
  style MB fill:#f8fafc,stroke:#94a3b8,color:#334155
  style DISK fill:#f8fafc,stroke:#94a3b8,color:#334155
  style RAM fill:#f8fafc,stroke:#94a3b8,color:#334155
```

"Loading" GRUB means three things, all done by the firmware: (1) it reads GRUB's file from the disk, (2) copies it into RAM, and (3) jumps to it, so the CPU now runs GRUB instead of the firmware.

- **UEFI** has its own drivers for the disk (NVMe, for example) and for the FAT file system of the ESP (EFI system partition). Its boot manager takes the file named in the boot entry, such as `\EFI\<distribution>\grubx64.efi`, often with `shimx64.efi` in front of it, loads it into RAM with the `LoadImage()` boot service and runs it with `StartImage()`.
- **A BIOS** knows nothing about partitions or files. It reads the first 512-byte sector of the disk, the MBR, to address `0x7C00` with `int 0x13`, and jumps to it. That sector holds GRUB's `boot.img`, which reads the rest of GRUB (`core.img`) in the same way, from the gap after the MBR, or from a small BIOS Boot Partition on GPT disks.
- From here on, GRUB reads its own files. It still asks the firmware to read disk sectors (`int 0x13` with a BIOS, the UEFI block I/O protocols with UEFI), but it understands file systems such as ext4 and xfs with its own code.

### 3. GRUB loads the kernel and the initramfs

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#ffffff", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#cbd5e1", "titleColor": "#334155", "fontSize": "22px"}, "flowchart": {"rankSpacing": 30, "nodeSpacing": 20, "subGraphTitleMargin": {"top": 6, "bottom": 10}}}}%%
flowchart TB
  subgraph MB["Motherboard"]
    CPU["CPU"]
    FW["Firmware<br/>BIOS or UEFI<br/>in the SPI flash"]
  end
  subgraph DISK["Disk"]
    GRUBF[("GRUB<br/>ESP or MBR")]
    CFG[("/boot: grub.cfg")]
    VMLZF[("/boot: vmlinuz")]
    IRDF[("/boot: initramfs")]
    SYSF[("Root partition<br/>systemd, /etc, /usr")]
  end
  subgraph RAM["RAM"]
    GRUBM["GRUB"]
    VMLZM["vmlinuz<br/>setup code,<br/>decompressor,<br/>compressed kernel"]
    KERN["Kernel: vmlinux"]
    IRDM["initramfs<br/>cpio archive"]
    RFS[("rootfs<br/>initramfs files")]
    INIT(["PID 1: /init"])
    OS(["PID 1: systemd<br/>and the OS"])
  end
  CPU -- "runs" --> FW
  FW -- "1. firmware reads" --> GRUBF
  GRUBF -- "2. copies, 3. runs" --> GRUBM
  CFG == "GRUB reads" ==> GRUBM
  VMLZF == "GRUB copies" ==> VMLZM
  IRDF == "GRUB copies" ==> IRDM
  VMLZM -- "decompresses" --> KERN
  IRDM -- "kernel unpacks" --> RFS
  RFS -- "kernel runs" --> INIT
  INIT -- "switch root" --> OS
  SYSF -- "loaded from" --> OS
  classDef now fill:#4F81BD,stroke:#2f5f99,color:#ffffff
  classDef done fill:#4BACC6,stroke:#3a8fa6,color:#ffffff
  classDef idle fill:#ffffff,stroke:#94a3b8,color:#1e293b
  classDef todo fill:#ffffff,stroke:#94a3b8,stroke-dasharray:5 4,color:#64748b
  class CPU,FW,GRUBF done
  class GRUBM,CFG,VMLZF,IRDF,VMLZM,IRDM now
  class SYSF idle
  class KERN,RFS,INIT,OS todo
  linkStyle 3 stroke:#2f5f99,stroke-width:3px
  linkStyle 4 stroke:#2f5f99,stroke-width:3px
  linkStyle 5 stroke:#2f5f99,stroke-width:3px
  style MB fill:#f8fafc,stroke:#94a3b8,color:#334155
  style DISK fill:#f8fafc,stroke:#94a3b8,color:#334155
  style RAM fill:#f8fafc,stroke:#94a3b8,color:#334155
```

- GRUB reads `grub.cfg`, then copies two files from `/boot` into RAM: the kernel file `vmlinuz` and the initramfs. See [x86/kernel.md](x86/kernel.md), sections 1 and 2.

### 4. vmlinuz decompresses the kernel

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#ffffff", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#cbd5e1", "titleColor": "#334155", "fontSize": "22px"}, "flowchart": {"rankSpacing": 30, "nodeSpacing": 20, "subGraphTitleMargin": {"top": 6, "bottom": 10}}}}%%
flowchart TB
  subgraph MB["Motherboard"]
    CPU["CPU"]
    FW["Firmware<br/>BIOS or UEFI<br/>in the SPI flash"]
  end
  subgraph DISK["Disk"]
    GRUBF[("GRUB<br/>ESP or MBR")]
    CFG[("/boot: grub.cfg")]
    VMLZF[("/boot: vmlinuz")]
    IRDF[("/boot: initramfs")]
    SYSF[("Root partition<br/>systemd, /etc, /usr")]
  end
  subgraph RAM["RAM"]
    GRUBM["GRUB"]
    VMLZM["vmlinuz<br/>setup code,<br/>decompressor,<br/>compressed kernel"]
    KERN["Kernel: vmlinux"]
    IRDM["initramfs<br/>cpio archive"]
    RFS[("rootfs<br/>initramfs files")]
    INIT(["PID 1: /init"])
    OS(["PID 1: systemd<br/>and the OS"])
  end
  CPU -- "runs" --> FW
  FW -- "1. firmware reads" --> GRUBF
  GRUBF -- "2. copies, 3. runs" --> GRUBM
  CFG -- "GRUB reads" --> GRUBM
  VMLZF -- "GRUB copies" --> VMLZM
  IRDF -- "GRUB copies" --> IRDM
  VMLZM == "decompresses" ==> KERN
  IRDM -- "kernel unpacks" --> RFS
  RFS -- "kernel runs" --> INIT
  INIT -- "switch root" --> OS
  SYSF -- "loaded from" --> OS
  classDef now fill:#4F81BD,stroke:#2f5f99,color:#ffffff
  classDef done fill:#4BACC6,stroke:#3a8fa6,color:#ffffff
  classDef idle fill:#ffffff,stroke:#94a3b8,color:#1e293b
  classDef todo fill:#ffffff,stroke:#94a3b8,stroke-dasharray:5 4,color:#64748b
  class CPU,FW,GRUBF,CFG,VMLZF,IRDF,GRUBM,IRDM done
  class VMLZM,KERN now
  class SYSF idle
  class RFS,INIT,OS todo
  linkStyle 6 stroke:#2f5f99,stroke-width:3px
  style MB fill:#f8fafc,stroke:#94a3b8,color:#334155
  style DISK fill:#f8fafc,stroke:#94a3b8,color:#334155
  style RAM fill:#f8fafc,stroke:#94a3b8,color:#334155
```

- On x86, `vmlinuz` is more than the kernel: it holds the setup code, the decompressor and the compressed kernel. The compressor runs first and produces the real kernel, **vmlinux**. Which entry code runs before it depends on how the kernel was started with; with UEFI, the kernel's EFI stub does the decompression itself. See [x86/kernel.md](x86/kernel.md). section 2 to 7.
- On arm64, the plain kernel `Image` cannot decompress itself:the bootloader decompresses `Image.gz`, or, in a kernel built with `CONFIG_EFI_ZBOOT`, an EFI wrapper does it. See [arm/kernel.md](arm/kernel.md).
- The kernel then initializes itself, as described in [kernel-init.md](kernel-init.md).

### 5. The kernel unpacks the initramfs and runs /init

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#ffffff", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#cbd5e1", "titleColor": "#334155", "fontSize": "22px"}, "flowchart": {"rankSpacing": 30, "nodeSpacing": 20, "subGraphTitleMargin": {"top": 6, "bottom": 10}}}}%%
flowchart TB
  subgraph MB["Motherboard"]
    CPU["CPU"]
    FW["Firmware<br/>BIOS or UEFI<br/>in the SPI flash"]
  end
  subgraph DISK["Disk"]
    GRUBF[("GRUB<br/>ESP or MBR")]
    CFG[("/boot: grub.cfg")]
    VMLZF[("/boot: vmlinuz")]
    IRDF[("/boot: initramfs")]
    SYSF[("Root partition<br/>systemd, /etc, /usr")]
  end
  subgraph RAM["RAM"]
    GRUBM["GRUB"]
    VMLZM["vmlinuz<br/>setup code,<br/>decompressor,<br/>compressed kernel"]
    KERN["Kernel: vmlinux"]
    IRDM["initramfs<br/>cpio archive"]
    RFS[("rootfs<br/>initramfs files")]
    INIT(["PID 1: /init"])
    OS(["PID 1: systemd<br/>and the OS"])
  end
  CPU -- "runs" --> FW
  FW -- "1. firmware reads" --> GRUBF
  GRUBF -- "2. copies, 3. runs" --> GRUBM
  CFG -- "GRUB reads" --> GRUBM
  VMLZF -- "GRUB copies" --> VMLZM
  IRDF -- "GRUB copies" --> IRDM
  VMLZM -- "decompresses" --> KERN
  IRDM == "kernel unpacks" ==> RFS
  RFS == "kernel runs" ==> INIT
  INIT -- "switch root" --> OS
  SYSF -- "loaded from" --> OS
  classDef now fill:#4F81BD,stroke:#2f5f99,color:#ffffff
  classDef done fill:#4BACC6,stroke:#3a8fa6,color:#ffffff
  classDef idle fill:#ffffff,stroke:#94a3b8,color:#1e293b
  classDef todo fill:#ffffff,stroke:#94a3b8,stroke-dasharray:5 4,color:#64748b
  class CPU,FW,GRUBF,CFG,VMLZF,IRDF,GRUBM,VMLZM done
  class KERN,IRDM,RFS,INIT now
  class SYSF idle
  class OS todo
  linkStyle 7 stroke:#2f5f99,stroke-width:3px
  linkStyle 8 stroke:#2f5f99,stroke-width:3px
  style MB fill:#f8fafc,stroke:#94a3b8,color:#334155
  style DISK fill:#f8fafc,stroke:#94a3b8,color:#334155
  style RAM fill:#f8fafc,stroke:#94a3b8,color:#334155
```

- The initramfs is an archive of a small file system. The kernel unpacks it into **rootfs**, an in-memory file system that the kernel mounts as `/` early in its initialization.
- The kernel runs `/init` from it as the first process, PID 1. See [kernel-init.md](kernel-init.md), section 4.

### 6. systemd from the root partition takes over

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#ffffff", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#cbd5e1", "titleColor": "#334155", "fontSize": "22px"}, "flowchart": {"rankSpacing": 30, "nodeSpacing": 20, "subGraphTitleMargin": {"top": 6, "bottom": 10}}}}%%
flowchart TB
  subgraph MB["Motherboard"]
    CPU["CPU"]
    FW["Firmware<br/>BIOS or UEFI<br/>in the SPI flash"]
  end
  subgraph DISK["Disk"]
    GRUBF[("GRUB<br/>ESP or MBR")]
    CFG[("/boot: grub.cfg")]
    VMLZF[("/boot: vmlinuz")]
    IRDF[("/boot: initramfs")]
    SYSF[("Root partition<br/>systemd, /etc, /usr")]
  end
  subgraph RAM["RAM"]
    GRUBM["GRUB"]
    VMLZM["vmlinuz<br/>setup code,<br/>decompressor,<br/>compressed kernel"]
    KERN["Kernel: vmlinux"]
    IRDM["initramfs<br/>cpio archive"]
    RFS[("rootfs<br/>initramfs files")]
    INIT(["PID 1: /init"])
    OS(["PID 1: systemd<br/>and the OS"])
  end
  CPU -- "runs" --> FW
  FW -- "1. firmware reads" --> GRUBF
  GRUBF -- "2. copies, 3. runs" --> GRUBM
  CFG -- "GRUB reads" --> GRUBM
  VMLZF -- "GRUB copies" --> VMLZM
  IRDF -- "GRUB copies" --> IRDM
  VMLZM -- "decompresses" --> KERN
  IRDM -- "kernel unpacks" --> RFS
  RFS -- "kernel runs" --> INIT
  INIT == "switch root" ==> OS
  SYSF == "loaded from" ==> OS
  classDef now fill:#4F81BD,stroke:#2f5f99,color:#ffffff
  classDef done fill:#4BACC6,stroke:#3a8fa6,color:#ffffff
  classDef idle fill:#ffffff,stroke:#94a3b8,color:#1e293b
  classDef todo fill:#ffffff,stroke:#94a3b8,stroke-dasharray:5 4,color:#64748b
  class CPU,FW,GRUBF,CFG,VMLZF,IRDF,GRUBM,VMLZM,KERN,IRDM,RFS done
  class INIT,SYSF,OS now
  linkStyle 9 stroke:#2f5f99,stroke-width:3px
  linkStyle 10 stroke:#2f5f99,stroke-width:3px
  style MB fill:#f8fafc,stroke:#94a3b8,color:#334155
  style DISK fill:#f8fafc,stroke:#94a3b8,color:#334155
  style RAM fill:#f8fafc,stroke:#94a3b8,color:#334155
```

- `/init` finds the root partition, mounts it and switches `/` to it.
- **systemd** from the root partition then takes over PID 1. It mounts the other file systems listed in `/etc/fstab`, such as `/boot` and `/home`, and starts the rest of the OS. See [kernel-init.md](kernel-init.md), section 5.

## The whole path

| Phase                    | Who runs                                                                  | What gets set up                                                  | x86                                              | Arm                                           |
| ------------------------ | ------------------------------------------------------------------------- | ----------------------------------------------------------------- | ------------------------------------------------ | --------------------------------------------- |
| 1. Bring up the chip     | a small security or control processor, then the firmware on one main core | the first working memory, then DRAM                               | cache-as-RAM, PEI; DRAM by the PSP on recent AMD | internal SRAM, then DRAM                      |
| 2. Bring up the devices  | the firmware                                                              | buses, PCI devices, interrupts, tables that describe the hardware | DXE: ACPI and SMBIOS tables                      | BL3 and Bootloader steps; device tree or ACPI |
| 3. Load the kernel       | the bootloader, or the kernel's EFI stub                                  | the kernel image, the initramfs, the boot parameters, in DRAM     | GRUB 2, BIOS or UEFI                             | U-Boot or UEFI firmware                       |
| 4. Kernel entry          | the kernel's entry code                                                   | CPU mode, early page tables, the kernel's address (KASLR)         | real → protected → long mode, then decompression | exception level setup, MMU on                 |
| 5. Kernel initialization | the kernel, on the boot CPU only                                          | memory management, the scheduler, interrupts, timers, the console | `start_kernel()`                                 | `start_kernel()`                              |
| 6. First process         | the kernel, then all CPUs                                                 | the other CPUs, the drivers, the root file system, then PID 1     | `kernel_init()`                                  | `kernel_init()`                               |

After phase 6, PID 1 (usually systemd) starts the rest of user space. That part is not covered here.

## Hardware initialization in brief

- At reset, almost nothing works: there is no usable memory, and only one small core and a boot ROM, or one main core and the flash, are active.
- Each step makes more hardware usable, so the next step can do more. The first working memory (on-chip SRAM on Arm, the CPU cache on x86) gives a stack, so code can be written in C. DRAM gives gigabytes of memory. The buses and devices come next.
- Everything runs as a single task on one core. The other cores are set up but held, because there is no scheduler yet.
- The firmware describes the hardware for the OS: ACPI and SMBIOS tables on x86, a device tree or ACPI tables on Arm.
- The last firmware step loads a bootloader, or the kernel directly, from storage and jumps to it.

## Linux kernel initialization in brief

- The bootloader loads the kernel image and tells the kernel what it loaded: the setup header and `boot_params` on x86, the device tree address in register `x0` on arm64.
- The entry code puts the CPU in the state the kernel needs. On x86 with a legacy BIOS this means going from 16-bit real mode to 64-bit long mode and decompressing the kernel; booted through UEFI, the kernel enters in 64-bit mode already. On arm64 it means configuring the exception level and turning the MMU on.
- The kernel maps itself at its high virtual address, at a random offset with KASLR, and calls `start_kernel()`.
- `start_kernel()` initializes the core subsystems on the boot CPU: memory management, the scheduler, interrupts, timers and the console.
- `rest_init()` starts PID 1 and PID 2 (`kthreadd`), and the boot CPU becomes the idle task.
- PID 1 starts the other CPUs, initializes the drivers, mounts the root file system, frees the memory used only during boot, and runs `/init` from the initramfs or `/sbin/init`.

## Virtual machines

In a virtual machine, the hypervisor provides virtual firmware, so phases 1 and 2 are mostly done for the guest, and the guest's boot effectively starts with the firmware's last step. See the Boot column of the [virtualization table](../virtualization/README.md).
