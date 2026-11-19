# Kernel Boot on x86_64

How the Linux kernel goes from the bootloader to `start_kernel()` on x86_64. It starts where [hardware.md](hardware.md) ends, when the firmware hands over to the bootloader. What follows `start_kernel()` is the same on every architecture and is described in [../kernel-init.md](../kernel-init.md).

## Sources and scope

- Based on the current mainline kernel source (`arch/x86/boot/` and `arch/x86/kernel/`), the kernel's [Linux/x86 boot protocol](https://docs.kernel.org/arch/x86/boot.html) document, and the GRUB 2 source.
- This page follows the full 16-bit path of a legacy BIOS boot, which goes through every CPU mode. It is the entry the kernel's boot protocol defines first, and GRUB uses it with its `linux16` command.
- GRUB's usual `linux` command on a BIOS system uses the 32-bit boot protocol instead: GRUB fills in `boot_params` itself and enters the kernel in protected mode, so sections 3 and 4 are skipped. Booting through UEFI skips sections 3 to 5 and most of section 6; see the note at the end of section 2.

## Overview

| Stage                       | CPU mode                                               | Code                                    | What it does                                                                                       |
| --------------------------- | ------------------------------------------------------ | --------------------------------------- | -------------------------------------------------------------------------------------------------- |
| 1. Bootloader               | protected mode (32-bit), calling the BIOS in real mode | GRUB 2                                  | Find the kernel, load it, fill in the setup header, jump to it                                     |
| 2. Handover                 | real mode (16-bit)                                     | the Linux/x86 boot protocol             | Define where the kernel is loaded and where it starts                                              |
| 3. Setup code               | real mode (16-bit)                                     | `arch/x86/boot/`                        | Prepare a C environment, collect information from the BIOS                                         |
| 4. Switch to protected mode | real → protected (32-bit)                              | `arch/x86/boot/pm.c`, `pmjump.S`        | Load a minimal GDT and IDT, set `CR0.PE`                                                           |
| 5. Switch to long mode      | protected → long (64-bit)                              | `arch/x86/boot/compressed/head_64.S`    | Build identity page tables, set `EFER.LME`, turn on paging                                         |
| 6. Decompression            | long mode                                              | `arch/x86/boot/compressed/misc.c`       | Pick a load address (KASLR), decompress `vmlinux`, apply relocations                               |
| 7. Kernel entry             | long mode                                              | `arch/x86/kernel/head_64.S`, `head64.c` | Map the kernel at its high virtual address, set up early exception handling, call `start_kernel()` |

### The whole sequence

Time runs from top to bottom. Each column is a piece of code that runs in turn. An arrow is a jump from one piece to the next, a box on a column is work that piece does, and a wide bar starts a step. Step 2 has an **alt** box: only one of its three parts happens, depending on how the kernel is started. This page follows the first one through every step; the others skip ahead. In each section below, the same diagram is shown with that step highlighted.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "actorBkg": "#4F81BD", "actorBorder": "#2f5f99", "actorTextColor": "#ffffff", "actorLineColor": "#94a3b8", "signalColor": "#334155", "signalTextColor": "#1e293b", "noteBkgColor": "#f1f5f9", "noteBorderColor": "#94a3b8", "noteTextColor": "#1e293b", "labelBoxBkgColor": "#ffffff", "labelBoxBorderColor": "#64748b", "labelTextColor": "#1e293b", "loopTextColor": "#1e293b", "activationBkgColor": "#dbeafe", "activationBorderColor": "#3b82f6", "sequenceNumberColor": "#ffffff", "fontSize": "16px"}, "sequence": {"mirrorActors": false, "messageMargin": 28, "noteMargin": 8, "actorMargin": 24, "width": 120, "boxMargin": 6}}}%%
sequenceDiagram
  participant FW as Firmware<br/>BIOS or UEFI
  participant GRUB as GRUB
  participant SETUP as Setup code<br/>arch/x86/boot
  participant DEC as Decompressor<br/>boot/compressed
  participant K as Kernel<br/>vmlinux
  rect rgb(255, 255, 255)
    Note over FW,K: 1. Bootloader: GRUB, 32-bit with BIOS calls
    FW->>GRUB: load from the disk<br/>and jump
    Note right of GRUB: read grub.cfg, show<br/>the menu
    Note right of GRUB: load vmlinuz and the<br/>initramfs, fill in<br/>the setup header
    Note over FW,K: 2. Handover: three ways into the kernel
    alt BIOS, linux16: 16-bit
      GRUB->>SETUP: real mode, jump to<br/>the setup code + 512<br/>bytes
    else BIOS, linux: 32-bit
      GRUB->>DEC: protected mode, jump<br/>to startup_32,<br/>continue at step 5
    else UEFI: EFI stub
      GRUB->>DEC: long mode, the EFI<br/>stub decompresses,<br/>continue at step 7
    end
    Note over FW,K: 3. Setup code: real mode, 16-bit
    Note right of SETUP: stack, .bss, then<br/>main() in C
    Note right of SETUP: ask the BIOS: e820<br/>memory map, disks,<br/>video
    Note over FW,K: 4. Switch to protected mode: 32-bit
    Note right of SETUP: A20 on, interrupts<br/>off, minimal GDT and<br/>IDT, set CR0.PE
    SETUP->>DEC: jump to startup_32<br/>at 0x100000
    Note over FW,K: 5. Switch to long mode: 64-bit
    Note right of DEC: page tables for the<br/>first 4 GB, set<br/>EFER.LME and CR0.PG
    Note right of DEC: jump to startup_64<br/>of the decompressor
    Note over FW,K: 6. Decompression
    Note right of DEC: pick the address<br/>(KASLR)
    Note right of DEC: decompress vmlinux,<br/>apply relocations
    DEC->>K: jump to startup_64<br/>of the kernel
    Note over FW,K: 7. Kernel entry
    Note left of K: map the kernel at<br/>its high virtual<br/>address
    Note left of K: early exception<br/>handlers, copy<br/>boot_params
    Note left of K: x86_64_start_kernel,<br/>then start_kernel
  end
```

Each section also has a second diagram: where that step's code runs and what it works on. The dark box on the left is the running code, with where it is in memory and the state of the CPU. The light boxes are what it reads, writes or jumps to, grouped by where they are: RAM, the CPU's registers, the firmware or the disk.

### CPU modes

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#f8fafc", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#ffffff", "clusterBorder": "#cbd5e1", "titleColor": "#334155"}}}%%
flowchart LR
  RM["Real mode<br/>16-bit, 1 MB<br/>segment:offset"] -- "set CR0.PE" --> PM["Protected mode<br/>32-bit, 4 GB<br/>GDT segments"]
  PM -- "set CR4.PAE, EFER.LME, CR0.PG" --> LM["Long mode<br/>64-bit<br/>paging"]
  EFI["UEFI firmware<br/>and the EFI stub"] -. "enters directly" .-> LM
  style RM fill:#4F81BD,color:#ffffff
  style PM fill:#4F81BD,color:#ffffff
  style LM fill:#4F81BD,color:#ffffff
  classDef plain fill:#ffffff,stroke:#94a3b8,color:#1e293b
  class EFI plain
```

## 1. The bootloader

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "actorBkg": "#4F81BD", "actorBorder": "#2f5f99", "actorTextColor": "#ffffff", "actorLineColor": "#94a3b8", "signalColor": "#334155", "signalTextColor": "#1e293b", "noteBkgColor": "#f1f5f9", "noteBorderColor": "#94a3b8", "noteTextColor": "#1e293b", "labelBoxBkgColor": "#ffffff", "labelBoxBorderColor": "#64748b", "labelTextColor": "#1e293b", "loopTextColor": "#1e293b", "activationBkgColor": "#dbeafe", "activationBorderColor": "#3b82f6", "sequenceNumberColor": "#ffffff", "fontSize": "16px"}, "sequence": {"mirrorActors": false, "messageMargin": 28, "noteMargin": 8, "actorMargin": 24, "width": 120, "boxMargin": 6}}}%%
sequenceDiagram
  participant FW as Firmware<br/>BIOS or UEFI
  participant GRUB as GRUB
  participant SETUP as Setup code<br/>arch/x86/boot
  participant DEC as Decompressor<br/>boot/compressed
  participant K as Kernel<br/>vmlinux
  rect rgb(255, 255, 255)
  rect rgb(207, 226, 243)
    Note over FW,K: 1. Bootloader: GRUB, 32-bit with BIOS calls
    FW->>GRUB: load from the disk<br/>and jump
    Note right of GRUB: read grub.cfg, show<br/>the menu
    Note right of GRUB: load vmlinuz and the<br/>initramfs, fill in<br/>the setup header
  end
    Note over FW,K: 2. Handover: three ways into the kernel
    alt BIOS, linux16: 16-bit
      GRUB->>SETUP: real mode, jump to<br/>the setup code + 512<br/>bytes
    else BIOS, linux: 32-bit
      GRUB->>DEC: protected mode, jump<br/>to startup_32,<br/>continue at step 5
    else UEFI: EFI stub
      GRUB->>DEC: long mode, the EFI<br/>stub decompresses,<br/>continue at step 7
    end
    Note over FW,K: 3. Setup code: real mode, 16-bit
    Note right of SETUP: stack, .bss, then<br/>main() in C
    Note right of SETUP: ask the BIOS: e820<br/>memory map, disks,<br/>video
    Note over FW,K: 4. Switch to protected mode: 32-bit
    Note right of SETUP: A20 on, interrupts<br/>off, minimal GDT and<br/>IDT, set CR0.PE
    SETUP->>DEC: jump to startup_32<br/>at 0x100000
    Note over FW,K: 5. Switch to long mode: 64-bit
    Note right of DEC: page tables for the<br/>first 4 GB, set<br/>EFER.LME and CR0.PG
    Note right of DEC: jump to startup_64<br/>of the decompressor
    Note over FW,K: 6. Decompression
    Note right of DEC: pick the address<br/>(KASLR)
    Note right of DEC: decompress vmlinux,<br/>apply relocations
    DEC->>K: jump to startup_64<br/>of the kernel
    Note over FW,K: 7. Kernel entry
    Note left of K: map the kernel at<br/>its high virtual<br/>address
    Note left of K: early exception<br/>handlers, copy<br/>boot_params
    Note left of K: x86_64_start_kernel,<br/>then start_kernel
  end
```

Where this step's code runs, and what it works on:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#ffffff", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#cbd5e1", "titleColor": "#334155", "fontSize": "16px"}, "flowchart": {"rankSpacing": 60, "nodeSpacing": 14, "subGraphTitleMargin": {"top": 4, "bottom": 8}}}}%%
flowchart LR
  C["GRUB<br/>in RAM, low memory<br/>boot CPU, 32-bit,<br/>real mode for BIOS calls"]
  subgraph G0["Firmware: BIOS in flash"]
    direction TB
    R0["BIOS disk service<br/>int 0x13"]
  end
  subgraph G1["Disk"]
    direction TB
    R1["/boot/vmlinuz"]
    R2["/boot/initramfs"]
  end
  subgraph G2["RAM"]
    direction TB
    R3["Setup code<br/>at 0x90000"]
    R4["Protected-mode part<br/>at 0x100000"]
    R5["initramfs<br/>high in RAM"]
  end
  C -- "reads the disk with" --> R0
  C -- "reads" --> R1
  C -- "reads" --> R2
  C -- "copies the setup part to" --> R3
  C -- "copies the rest to" --> R4
  C -- "copies to" --> R5
  classDef code fill:#4F81BD,stroke:#2f5f99,color:#ffffff
  classDef res fill:#4BACC6,stroke:#3a8fa6,color:#ffffff
  class C code
  class R0,R1,R2,R3,R4,R5 res
  style G0 fill:#f8fafc,stroke:#94a3b8,color:#334155
  style G1 fill:#f8fafc,stroke:#94a3b8,color:#334155
  style G2 fill:#f8fafc,stroke:#94a3b8,color:#334155
```

- The firmware loads the boot sector (on an MBR disk, the first 512 bytes) to `0x7C00` and jumps to it. See [hardware.md](hardware.md).
- GRUB 2 (GRand Unified Bootloader) is the bootloader most Linux distributions use. Unlike the firmware, it understands partitions and file systems, so it can read the kernel, the initramfs and its configuration file (`grub.cfg`, usually generated by `grub-mkconfig`) from `/boot`, and show a menu.
- Where GRUB is installed depends on the firmware. With a BIOS, `boot.img` goes in the MBR, and the core image in the gap before the first partition (MBR disks) or in a small BIOS Boot Partition (GPT disks). With UEFI, GRUB is a single EFI application on the ESP, such as `grubx64.efi`, often started through `shim` when Secure Boot is on.
- On a BIOS system, GRUB 2 boots in stages. The boot sector (`boot.img`) loads the first sector of the core image (`diskboot.img`), which loads the rest of the core image. The core image sets up a console, finds its root device, reads its configuration and modules, and shows the menu.
- When an entry is chosen, GRUB loads the kernel and the initramfs and starts the kernel as described next.

## 2. The bootloader hands over to the kernel

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "actorBkg": "#4F81BD", "actorBorder": "#2f5f99", "actorTextColor": "#ffffff", "actorLineColor": "#94a3b8", "signalColor": "#334155", "signalTextColor": "#1e293b", "noteBkgColor": "#f1f5f9", "noteBorderColor": "#94a3b8", "noteTextColor": "#1e293b", "labelBoxBkgColor": "#ffffff", "labelBoxBorderColor": "#64748b", "labelTextColor": "#1e293b", "loopTextColor": "#1e293b", "activationBkgColor": "#dbeafe", "activationBorderColor": "#3b82f6", "sequenceNumberColor": "#ffffff", "fontSize": "16px"}, "sequence": {"mirrorActors": false, "messageMargin": 28, "noteMargin": 8, "actorMargin": 24, "width": 120, "boxMargin": 6}}}%%
sequenceDiagram
  participant FW as Firmware<br/>BIOS or UEFI
  participant GRUB as GRUB
  participant SETUP as Setup code<br/>arch/x86/boot
  participant DEC as Decompressor<br/>boot/compressed
  participant K as Kernel<br/>vmlinux
  rect rgb(255, 255, 255)
    Note over FW,K: 1. Bootloader: GRUB, 32-bit with BIOS calls
    FW->>GRUB: load from the disk<br/>and jump
    Note right of GRUB: read grub.cfg, show<br/>the menu
    Note right of GRUB: load vmlinuz and the<br/>initramfs, fill in<br/>the setup header
  rect rgb(207, 226, 243)
    Note over FW,K: 2. Handover: three ways into the kernel
    alt BIOS, linux16: 16-bit
      GRUB->>SETUP: real mode, jump to<br/>the setup code + 512<br/>bytes
    else BIOS, linux: 32-bit
      GRUB->>DEC: protected mode, jump<br/>to startup_32,<br/>continue at step 5
    else UEFI: EFI stub
      GRUB->>DEC: long mode, the EFI<br/>stub decompresses,<br/>continue at step 7
    end
  end
    Note over FW,K: 3. Setup code: real mode, 16-bit
    Note right of SETUP: stack, .bss, then<br/>main() in C
    Note right of SETUP: ask the BIOS: e820<br/>memory map, disks,<br/>video
    Note over FW,K: 4. Switch to protected mode: 32-bit
    Note right of SETUP: A20 on, interrupts<br/>off, minimal GDT and<br/>IDT, set CR0.PE
    SETUP->>DEC: jump to startup_32<br/>at 0x100000
    Note over FW,K: 5. Switch to long mode: 64-bit
    Note right of DEC: page tables for the<br/>first 4 GB, set<br/>EFER.LME and CR0.PG
    Note right of DEC: jump to startup_64<br/>of the decompressor
    Note over FW,K: 6. Decompression
    Note right of DEC: pick the address<br/>(KASLR)
    Note right of DEC: decompress vmlinux,<br/>apply relocations
    DEC->>K: jump to startup_64<br/>of the kernel
    Note over FW,K: 7. Kernel entry
    Note left of K: map the kernel at<br/>its high virtual<br/>address
    Note left of K: early exception<br/>handlers, copy<br/>boot_params
    Note left of K: x86_64_start_kernel,<br/>then start_kernel
  end
```

Where this step's code runs, and what it works on:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#ffffff", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#cbd5e1", "titleColor": "#334155", "fontSize": "16px"}, "flowchart": {"rankSpacing": 60, "nodeSpacing": 14, "subGraphTitleMargin": {"top": 4, "bottom": 8}}}}%%
flowchart LR
  C["GRUB<br/>in RAM, low memory"]
  subgraph G0["RAM"]
    direction TB
    R0["Setup header<br/>inside the setup code"]
  end
  subgraph G1["Boot CPU registers"]
    direction TB
    R1["cs:ip = setup code + 512 bytes<br/>real mode"]
  end
  C -- "fills in" --> R0
  C -- "sets, then jumps" --> R1
  classDef code fill:#4F81BD,stroke:#2f5f99,color:#ffffff
  classDef res fill:#4BACC6,stroke:#3a8fa6,color:#ffffff
  class C code
  class R0,R1 res
  style G0 fill:#f8fafc,stroke:#94a3b8,color:#334155
  style G1 fill:#f8fafc,stroke:#94a3b8,color:#334155
```

Memory after loading, higher addresses at the top (the layout suggested by the boot protocol):

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#f8fafc", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#ffffff", "clusterBorder": "#cbd5e1", "titleColor": "#334155"}}}%%
flowchart TB
  PK["Protected-mode kernel<br/>from 0x100000, 1 MB"]
  HOLE["I/O memory hole<br/>0xA0000 to 0x100000"]
  RES["Reserved for the BIOS"]
  CMD["Command line<br/>X+0x10000 or below"]
  STK["Stack and heap of the setup code<br/>X+0x8000 to X+0x10000"]
  SET["Kernel setup code and legacy boot sector<br/>from X, usually 0x90000 with GRUB"]
  BL["Bootloader<br/>boot sector entry 0x7C00"]
  LOW["Used by the BIOS and the MBR<br/>0x0 to 0x1000"]
  PK ~~~ HOLE ~~~ RES ~~~ CMD ~~~ STK ~~~ SET ~~~ BL ~~~ LOW
  style PK fill:#4F81BD,color:#ffffff
  style SET fill:#4F81BD,color:#ffffff
  classDef plain fill:#ffffff,stroke:#94a3b8,color:#1e293b
  class HOLE,RES,CMD,STK,BL,LOW plain
```

- The contract between the bootloader and the kernel is the [Linux/x86 boot protocol](https://docs.kernel.org/arch/x86/boot.html). The bootloader loads the kernel image, fills in fields of the kernel's **setup header**, and jumps to the kernel.
- The kernel file in `/boot` is usually named `vmlinuz-<version>`: it is the `bzImage` built by the kernel, under the name that the kernel's install script gives it. The uncompressed kernel inside it is `vmlinux`.
- The kernel image (`bzImage`) starts with a legacy boot sector and real-mode setup code, followed by the compressed protected-mode kernel. The protected-mode part goes to `0x100000` (1 MB). With `linux16`, GRUB 2 puts the setup code as high as it can below 640 KB, but never above `0x90000`, so on most machines it lands at `0x90000`.
- In the 16-bit protocol, execution starts 512 bytes into the setup code. GRUB does this by setting `cs` to the setup segment plus `0x20` (`0x9020` when the setup code is at `0x90000`) and `ip` to `0`.
- Kernels built with `CONFIG_EFI_STUB` also start with the bytes `MZ`, so the same file is a valid PE/COFF executable that UEFI firmware can run directly. On UEFI systems, the EFI stub does the bootloader's job, and in current kernels it also decompresses the kernel itself, choosing the KASLR address through the UEFI memory allocator. It then jumps straight to the kernel entry point (section 7), skipping sections 3 to 5 and the decompressor's own entry code. GRUB booting in UEFI mode also enters through the EFI stub. See [The EFI Boot Stub](https://docs.kernel.org/admin-guide/efi-stub.html).
- With GRUB's usual `linux` command on a BIOS system, GRUB uses the 32-bit protocol: it fills in `boot_params`, including the e820 memory map, and jumps to the 32-bit entry point at `code32_start` with `esi` pointing to `boot_params`. The setup code in sections 3 and 4 does not run.

## 3. The setup code in real mode

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "actorBkg": "#4F81BD", "actorBorder": "#2f5f99", "actorTextColor": "#ffffff", "actorLineColor": "#94a3b8", "signalColor": "#334155", "signalTextColor": "#1e293b", "noteBkgColor": "#f1f5f9", "noteBorderColor": "#94a3b8", "noteTextColor": "#1e293b", "labelBoxBkgColor": "#ffffff", "labelBoxBorderColor": "#64748b", "labelTextColor": "#1e293b", "loopTextColor": "#1e293b", "activationBkgColor": "#dbeafe", "activationBorderColor": "#3b82f6", "sequenceNumberColor": "#ffffff", "fontSize": "16px"}, "sequence": {"mirrorActors": false, "messageMargin": 28, "noteMargin": 8, "actorMargin": 24, "width": 120, "boxMargin": 6}}}%%
sequenceDiagram
  participant FW as Firmware<br/>BIOS or UEFI
  participant GRUB as GRUB
  participant SETUP as Setup code<br/>arch/x86/boot
  participant DEC as Decompressor<br/>boot/compressed
  participant K as Kernel<br/>vmlinux
  rect rgb(255, 255, 255)
    Note over FW,K: 1. Bootloader: GRUB, 32-bit with BIOS calls
    FW->>GRUB: load from the disk<br/>and jump
    Note right of GRUB: read grub.cfg, show<br/>the menu
    Note right of GRUB: load vmlinuz and the<br/>initramfs, fill in<br/>the setup header
    Note over FW,K: 2. Handover: three ways into the kernel
    alt BIOS, linux16: 16-bit
      GRUB->>SETUP: real mode, jump to<br/>the setup code + 512<br/>bytes
    else BIOS, linux: 32-bit
      GRUB->>DEC: protected mode, jump<br/>to startup_32,<br/>continue at step 5
    else UEFI: EFI stub
      GRUB->>DEC: long mode, the EFI<br/>stub decompresses,<br/>continue at step 7
    end
  rect rgb(207, 226, 243)
    Note over FW,K: 3. Setup code: real mode, 16-bit
    Note right of SETUP: stack, .bss, then<br/>main() in C
    Note right of SETUP: ask the BIOS: e820<br/>memory map, disks,<br/>video
  end
    Note over FW,K: 4. Switch to protected mode: 32-bit
    Note right of SETUP: A20 on, interrupts<br/>off, minimal GDT and<br/>IDT, set CR0.PE
    SETUP->>DEC: jump to startup_32<br/>at 0x100000
    Note over FW,K: 5. Switch to long mode: 64-bit
    Note right of DEC: page tables for the<br/>first 4 GB, set<br/>EFER.LME and CR0.PG
    Note right of DEC: jump to startup_64<br/>of the decompressor
    Note over FW,K: 6. Decompression
    Note right of DEC: pick the address<br/>(KASLR)
    Note right of DEC: decompress vmlinux,<br/>apply relocations
    DEC->>K: jump to startup_64<br/>of the kernel
    Note over FW,K: 7. Kernel entry
    Note left of K: map the kernel at<br/>its high virtual<br/>address
    Note left of K: early exception<br/>handlers, copy<br/>boot_params
    Note left of K: x86_64_start_kernel,<br/>then start_kernel
  end
```

Where this step's code runs, and what it works on:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#ffffff", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#cbd5e1", "titleColor": "#334155", "fontSize": "16px"}, "flowchart": {"rankSpacing": 60, "nodeSpacing": 14, "subGraphTitleMargin": {"top": 4, "bottom": 8}}}}%%
flowchart LR
  C["Setup code<br/>in RAM at 0x90000<br/>boot CPU, real mode"]
  subgraph G0["Boot CPU registers"]
    direction TB
    R0["Segment registers,<br/>stack pointer"]
  end
  subgraph G1["RAM"]
    direction TB
    R1[".bss and heap<br/>above the setup code"]
    R3["boot_params<br/>in the setup code"]
  end
  subgraph G2["Firmware: BIOS in flash"]
    direction TB
    R2["BIOS services<br/>int 0x15 e820, int 0x10 video, disks"]
  end
  C -- "sets" --> R0
  C -- "zeroes, uses" --> R1
  C -- "calls" --> R2
  C -- "writes the results to" --> R3
  classDef code fill:#4F81BD,stroke:#2f5f99,color:#ffffff
  classDef res fill:#4BACC6,stroke:#3a8fa6,color:#ffffff
  class C code
  class R0,R1,R2,R3 res
  style G0 fill:#f8fafc,stroke:#94a3b8,color:#334155
  style G1 fill:#f8fafc,stroke:#94a3b8,color:#334155
  style G2 fill:#f8fafc,stroke:#94a3b8,color:#334155
```

The entry point is `start_of_setup` in `arch/x86/boot/header.S`. Before any C code can run, it:

- makes the `ds` and `es` segment registers equal and clears the direction flag
- sets up a valid stack (with GRUB, at `0x9000:0x9000`, growing down)
- checks a signature (`0x5A5AAA55`) to confirm the setup code was loaded correctly
- zeroes the `.bss` section, which can extend beyond what the bootloader loaded
- jumps to `main()` in `arch/x86/boot/main.c`
  `main()` then gathers what the kernel will need later, mostly by calling BIOS services:
- copies the setup header into the `boot_params` structure, which is passed along to the real kernel
- initializes an early serial console if `earlyprintk` is on the command line
- initializes a small heap after `.bss`
- checks that the CPU is new enough for this kernel
- asks the BIOS for the memory map with `int 0x15`, function `0xE820`. The kernel prints this map at boot as `BIOS-provided physical RAM map:`
- initializes the keyboard and queries the BIOS for Intel SpeedStep, APM and EDD (disk) information
- sets the video mode (the `vga=` option)

## 4. Switch to protected mode

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "actorBkg": "#4F81BD", "actorBorder": "#2f5f99", "actorTextColor": "#ffffff", "actorLineColor": "#94a3b8", "signalColor": "#334155", "signalTextColor": "#1e293b", "noteBkgColor": "#f1f5f9", "noteBorderColor": "#94a3b8", "noteTextColor": "#1e293b", "labelBoxBkgColor": "#ffffff", "labelBoxBorderColor": "#64748b", "labelTextColor": "#1e293b", "loopTextColor": "#1e293b", "activationBkgColor": "#dbeafe", "activationBorderColor": "#3b82f6", "sequenceNumberColor": "#ffffff", "fontSize": "16px"}, "sequence": {"mirrorActors": false, "messageMargin": 28, "noteMargin": 8, "actorMargin": 24, "width": 120, "boxMargin": 6}}}%%
sequenceDiagram
  participant FW as Firmware<br/>BIOS or UEFI
  participant GRUB as GRUB
  participant SETUP as Setup code<br/>arch/x86/boot
  participant DEC as Decompressor<br/>boot/compressed
  participant K as Kernel<br/>vmlinux
  rect rgb(255, 255, 255)
    Note over FW,K: 1. Bootloader: GRUB, 32-bit with BIOS calls
    FW->>GRUB: load from the disk<br/>and jump
    Note right of GRUB: read grub.cfg, show<br/>the menu
    Note right of GRUB: load vmlinuz and the<br/>initramfs, fill in<br/>the setup header
    Note over FW,K: 2. Handover: three ways into the kernel
    alt BIOS, linux16: 16-bit
      GRUB->>SETUP: real mode, jump to<br/>the setup code + 512<br/>bytes
    else BIOS, linux: 32-bit
      GRUB->>DEC: protected mode, jump<br/>to startup_32,<br/>continue at step 5
    else UEFI: EFI stub
      GRUB->>DEC: long mode, the EFI<br/>stub decompresses,<br/>continue at step 7
    end
    Note over FW,K: 3. Setup code: real mode, 16-bit
    Note right of SETUP: stack, .bss, then<br/>main() in C
    Note right of SETUP: ask the BIOS: e820<br/>memory map, disks,<br/>video
  rect rgb(207, 226, 243)
    Note over FW,K: 4. Switch to protected mode: 32-bit
    Note right of SETUP: A20 on, interrupts<br/>off, minimal GDT and<br/>IDT, set CR0.PE
    SETUP->>DEC: jump to startup_32<br/>at 0x100000
  end
    Note over FW,K: 5. Switch to long mode: 64-bit
    Note right of DEC: page tables for the<br/>first 4 GB, set<br/>EFER.LME and CR0.PG
    Note right of DEC: jump to startup_64<br/>of the decompressor
    Note over FW,K: 6. Decompression
    Note right of DEC: pick the address<br/>(KASLR)
    Note right of DEC: decompress vmlinux,<br/>apply relocations
    DEC->>K: jump to startup_64<br/>of the kernel
    Note over FW,K: 7. Kernel entry
    Note left of K: map the kernel at<br/>its high virtual<br/>address
    Note left of K: early exception<br/>handlers, copy<br/>boot_params
    Note left of K: x86_64_start_kernel,<br/>then start_kernel
  end
```

Where this step's code runs, and what it works on:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#ffffff", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#cbd5e1", "titleColor": "#334155", "fontSize": "16px"}, "flowchart": {"rankSpacing": 60, "nodeSpacing": 14, "subGraphTitleMargin": {"top": 4, "bottom": 8}}}}%%
flowchart LR
  C["Setup code<br/>in RAM at 0x90000<br/>boot CPU, real mode"]
  subgraph G0["Boot CPU registers"]
    direction TB
    R0["Interrupts and NMI,<br/>PIC masks"]
    R2["GDTR, IDTR"]
    R3["CR0.PE<br/>protected mode"]
  end
  subgraph G1["Chipset"]
    direction TB
    R1["A20 gate"]
  end
  subgraph G2["RAM"]
    direction TB
    R4["startup_32<br/>at 0x100000"]
  end
  C -- "turns off" --> R0
  C -- "turns on" --> R1
  C -- "loads" --> R2
  C -- "sets" --> R3
  C -- "jumps to" --> R4
  classDef code fill:#4F81BD,stroke:#2f5f99,color:#ffffff
  classDef res fill:#4BACC6,stroke:#3a8fa6,color:#ffffff
  class C code
  class R0,R1,R2,R3,R4 res
  style G0 fill:#f8fafc,stroke:#94a3b8,color:#334155
  style G1 fill:#f8fafc,stroke:#94a3b8,color:#334155
  style G2 fill:#f8fafc,stroke:#94a3b8,color:#334155
```

`go_to_protected_mode()` in `arch/x86/boot/pm.c` makes the switch safe:

- disables interrupts and the NMI
- enables the A20 line, so that addresses above 1 MB stop wrapping around
- resets the math coprocessor and masks all interrupts on the PICs
- loads an empty IDT. With interrupts off, no handlers are needed yet
- loads a GDT with flat 4 GB code and data segments, plus a task state segment
- `protected_mode_jump` in `pmjump.S` sets the `PE` bit in `CR0`, reloads the segment registers, and jumps to the 32-bit entry point at `0x100000` (`code32_start` in the setup header)

## 5. Switch to long mode

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "actorBkg": "#4F81BD", "actorBorder": "#2f5f99", "actorTextColor": "#ffffff", "actorLineColor": "#94a3b8", "signalColor": "#334155", "signalTextColor": "#1e293b", "noteBkgColor": "#f1f5f9", "noteBorderColor": "#94a3b8", "noteTextColor": "#1e293b", "labelBoxBkgColor": "#ffffff", "labelBoxBorderColor": "#64748b", "labelTextColor": "#1e293b", "loopTextColor": "#1e293b", "activationBkgColor": "#dbeafe", "activationBorderColor": "#3b82f6", "sequenceNumberColor": "#ffffff", "fontSize": "16px"}, "sequence": {"mirrorActors": false, "messageMargin": 28, "noteMargin": 8, "actorMargin": 24, "width": 120, "boxMargin": 6}}}%%
sequenceDiagram
  participant FW as Firmware<br/>BIOS or UEFI
  participant GRUB as GRUB
  participant SETUP as Setup code<br/>arch/x86/boot
  participant DEC as Decompressor<br/>boot/compressed
  participant K as Kernel<br/>vmlinux
  rect rgb(255, 255, 255)
    Note over FW,K: 1. Bootloader: GRUB, 32-bit with BIOS calls
    FW->>GRUB: load from the disk<br/>and jump
    Note right of GRUB: read grub.cfg, show<br/>the menu
    Note right of GRUB: load vmlinuz and the<br/>initramfs, fill in<br/>the setup header
    Note over FW,K: 2. Handover: three ways into the kernel
    alt BIOS, linux16: 16-bit
      GRUB->>SETUP: real mode, jump to<br/>the setup code + 512<br/>bytes
    else BIOS, linux: 32-bit
      GRUB->>DEC: protected mode, jump<br/>to startup_32,<br/>continue at step 5
    else UEFI: EFI stub
      GRUB->>DEC: long mode, the EFI<br/>stub decompresses,<br/>continue at step 7
    end
    Note over FW,K: 3. Setup code: real mode, 16-bit
    Note right of SETUP: stack, .bss, then<br/>main() in C
    Note right of SETUP: ask the BIOS: e820<br/>memory map, disks,<br/>video
    Note over FW,K: 4. Switch to protected mode: 32-bit
    Note right of SETUP: A20 on, interrupts<br/>off, minimal GDT and<br/>IDT, set CR0.PE
    SETUP->>DEC: jump to startup_32<br/>at 0x100000
  rect rgb(207, 226, 243)
    Note over FW,K: 5. Switch to long mode: 64-bit
    Note right of DEC: page tables for the<br/>first 4 GB, set<br/>EFER.LME and CR0.PG
    Note right of DEC: jump to startup_64<br/>of the decompressor
  end
    Note over FW,K: 6. Decompression
    Note right of DEC: pick the address<br/>(KASLR)
    Note right of DEC: decompress vmlinux,<br/>apply relocations
    DEC->>K: jump to startup_64<br/>of the kernel
    Note over FW,K: 7. Kernel entry
    Note left of K: map the kernel at<br/>its high virtual<br/>address
    Note left of K: early exception<br/>handlers, copy<br/>boot_params
    Note left of K: x86_64_start_kernel,<br/>then start_kernel
  end
```

Where this step's code runs, and what it works on:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#ffffff", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#cbd5e1", "titleColor": "#334155", "fontSize": "16px"}, "flowchart": {"rankSpacing": 60, "nodeSpacing": 14, "subGraphTitleMargin": {"top": 4, "bottom": 8}}}}%%
flowchart LR
  C["Decompressor, startup_32<br/>in RAM at 0x100000<br/>boot CPU, protected mode"]
  subgraph G0["RAM"]
    direction TB
    R0["Page tables<br/>identity map of 4 GB"]
    R2["startup_64<br/>of the decompressor"]
  end
  subgraph G1["Boot CPU registers"]
    direction TB
    R1["CR4.PAE, CR3,<br/>EFER.LME, CR0.PG<br/>long mode"]
  end
  C -- "builds" --> R0
  C -- "sets" --> R1
  C -- "jumps to" --> R2
  classDef code fill:#4F81BD,stroke:#2f5f99,color:#ffffff
  classDef res fill:#4BACC6,stroke:#3a8fa6,color:#ffffff
  class C code
  class R0,R1,R2 res
  style G0 fill:#f8fafc,stroke:#94a3b8,color:#334155
  style G1 fill:#f8fafc,stroke:#94a3b8,color:#334155
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#f8fafc", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#ffffff", "clusterBorder": "#cbd5e1", "titleColor": "#334155"}}}%%
flowchart LR
  CR3["CR3"] --> PML4["PML4<br/>1 table, entry 0 used"]
  PML4 --> PDPT["PDPT<br/>1 table, entries 0 to 3 used"]
  PDPT --> PD0["PD 0<br/>512 x 2 MB<br/>0 to 1 GB"]
  PDPT --> PD1["PD 1<br/>1 to 2 GB"]
  PDPT --> PD2["PD 2<br/>2 to 3 GB"]
  PDPT --> PD3["PD 3<br/>3 to 4 GB"]
  style CR3 fill:#4F81BD,color:#ffffff
  style PML4 fill:#4F81BD,color:#ffffff
  style PDPT fill:#4F81BD,color:#ffffff
  style PD0 fill:#4BACC6,color:#ffffff
  style PD1 fill:#4BACC6,color:#ffffff
  style PD2 fill:#4BACC6,color:#ffffff
  style PD3 fill:#4BACC6,color:#ffffff
```

The 32-bit entry point is `startup_32` in `arch/x86/boot/compressed/head_64.S`. The directory is named `compressed` because this code belongs to the decompressor that wraps the compressed kernel.

- The code was linked to run at address 0, so it first finds where it really is, with a `call` and a look at the return address.
- It loads a new GDT that adds a 64-bit code segment, and checks with `verify_cpu` that the CPU supports long mode.
- It computes where the kernel will be decompressed. The output buffer starts at the load address, or at `LOAD_PHYSICAL_ADDR` (16 MB by default) if that is higher. The compressed image is moved to the end of this buffer, so decompressing from the start never overwrites data that has not been read yet.
- It enables PAE in `CR4` and builds page tables that identity-map the first 4 GB with 2 MB pages: one top-level table, one third-level table and four page directories.
- It loads `CR3`, sets the `LME` bit in the `EFER` MSR, and sets `PG` in `CR0`. With PAE and LME already on, turning on paging also turns on long mode. A far return (`lret`) jumps to `startup_64`.

## 6. Decompression

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "actorBkg": "#4F81BD", "actorBorder": "#2f5f99", "actorTextColor": "#ffffff", "actorLineColor": "#94a3b8", "signalColor": "#334155", "signalTextColor": "#1e293b", "noteBkgColor": "#f1f5f9", "noteBorderColor": "#94a3b8", "noteTextColor": "#1e293b", "labelBoxBkgColor": "#ffffff", "labelBoxBorderColor": "#64748b", "labelTextColor": "#1e293b", "loopTextColor": "#1e293b", "activationBkgColor": "#dbeafe", "activationBorderColor": "#3b82f6", "sequenceNumberColor": "#ffffff", "fontSize": "16px"}, "sequence": {"mirrorActors": false, "messageMargin": 28, "noteMargin": 8, "actorMargin": 24, "width": 120, "boxMargin": 6}}}%%
sequenceDiagram
  participant FW as Firmware<br/>BIOS or UEFI
  participant GRUB as GRUB
  participant SETUP as Setup code<br/>arch/x86/boot
  participant DEC as Decompressor<br/>boot/compressed
  participant K as Kernel<br/>vmlinux
  rect rgb(255, 255, 255)
    Note over FW,K: 1. Bootloader: GRUB, 32-bit with BIOS calls
    FW->>GRUB: load from the disk<br/>and jump
    Note right of GRUB: read grub.cfg, show<br/>the menu
    Note right of GRUB: load vmlinuz and the<br/>initramfs, fill in<br/>the setup header
    Note over FW,K: 2. Handover: three ways into the kernel
    alt BIOS, linux16: 16-bit
      GRUB->>SETUP: real mode, jump to<br/>the setup code + 512<br/>bytes
    else BIOS, linux: 32-bit
      GRUB->>DEC: protected mode, jump<br/>to startup_32,<br/>continue at step 5
    else UEFI: EFI stub
      GRUB->>DEC: long mode, the EFI<br/>stub decompresses,<br/>continue at step 7
    end
    Note over FW,K: 3. Setup code: real mode, 16-bit
    Note right of SETUP: stack, .bss, then<br/>main() in C
    Note right of SETUP: ask the BIOS: e820<br/>memory map, disks,<br/>video
    Note over FW,K: 4. Switch to protected mode: 32-bit
    Note right of SETUP: A20 on, interrupts<br/>off, minimal GDT and<br/>IDT, set CR0.PE
    SETUP->>DEC: jump to startup_32<br/>at 0x100000
    Note over FW,K: 5. Switch to long mode: 64-bit
    Note right of DEC: page tables for the<br/>first 4 GB, set<br/>EFER.LME and CR0.PG
    Note right of DEC: jump to startup_64<br/>of the decompressor
  rect rgb(207, 226, 243)
    Note over FW,K: 6. Decompression
    Note right of DEC: pick the address<br/>(KASLR)
    Note right of DEC: decompress vmlinux,<br/>apply relocations
    DEC->>K: jump to startup_64<br/>of the kernel
  end
    Note over FW,K: 7. Kernel entry
    Note left of K: map the kernel at<br/>its high virtual<br/>address
    Note left of K: early exception<br/>handlers, copy<br/>boot_params
    Note left of K: x86_64_start_kernel,<br/>then start_kernel
  end
```

Where this step's code runs, and what it works on:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#ffffff", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#cbd5e1", "titleColor": "#334155", "fontSize": "16px"}, "flowchart": {"rankSpacing": 60, "nodeSpacing": 14, "subGraphTitleMargin": {"top": 4, "bottom": 8}}}}%%
flowchart LR
  C["Decompressor, startup_64<br/>moved to the end of the<br/>output buffer, long mode"]
  subgraph G0["Boot CPU registers"]
    direction TB
    R0["RDRAND or<br/>time stamp counter"]
  end
  subgraph G1["RAM"]
    direction TB
    R1["boot_params<br/>memory map"]
    R2["Compressed kernel<br/>end of the buffer"]
    R3["vmlinux<br/>start of the buffer:<br/>16 MB or the KASLR address"]
  end
  C -- "takes a random value from" --> R0
  C -- "picks a KASLR address from" --> R1
  C -- "reads" --> R2
  C -- "writes" --> R3
  classDef code fill:#4F81BD,stroke:#2f5f99,color:#ffffff
  classDef res fill:#4BACC6,stroke:#3a8fa6,color:#ffffff
  class C code
  class R0,R1,R2,R3 res
  style G0 fill:#f8fafc,stroke:#94a3b8,color:#334155
  style G1 fill:#f8fafc,stroke:#94a3b8,color:#334155
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#f8fafc", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#ffffff", "clusterBorder": "#cbd5e1", "titleColor": "#334155"}}}%%
flowchart LR
  subgraph BUF["Output buffer: from the load address, at least LOAD_PHYSICAL_ADDR, 16 MB"]
    direction LR
    OUT["Decompressed vmlinux<br/>written from the start"]
    IN["Compressed vmlinux and decompressor<br/>moved to the end"]
  end
  IN -- "read, decompress" --> OUT
  style IN fill:#4F81BD,color:#ffffff
  style OUT fill:#4BACC6,color:#ffffff
  style BUF fill:#f8fafc,stroke:#cbd5e1,color:#334155
```

`startup_64` in the same file runs the last steps before decompression:

- clears the segment registers, recomputes the relocation address, and reloads the GDT and a first IDT
- copies the compressed kernel and the decompressor to the end of the output buffer, backward, and jumps to the moved copy
- zeroes `.bss` and loads an IDT with a page fault handler, which maps memory on demand, and an NMI handler
- adds identity mappings for the kernel image, the boot parameters and the command line
  `extract_kernel()` in `arch/x86/boot/compressed/misc.c` then:
- sets up a heap for the decompressor
- calls `choose_random_location()` to pick where the kernel goes (KASLR, below)
- prints `Decompressing Linux...` when the kernel is built with `CONFIG_X86_VERBOSE_BOOTUP`
- decompresses the kernel with the algorithm chosen at build time (gzip, bzip2, LZMA, XZ, LZO, LZ4 or Zstandard)
- `parse_elf()` loads each `PT_LOAD` segment of the decompressed `vmlinux` ELF file to its place
- `handle_relocations()` adjusts addresses if the kernel was placed somewhere other than where it was linked
- jumps to the real kernel entry point, `startup_64` in `arch/x86/kernel/head_64.S`

### Kernel address space layout randomization (KASLR)

- With `CONFIG_RANDOMIZE_BASE`, the kernel picks a random physical address and, separately, a random virtual address. `nokaslr` on the command line turns this off.
- `mem_avoid_init()` first lists regions that must not be overwritten: the initrd, the command line, the boot parameters, the decompressor and the compressed image.
- To choose a physical address, it scans the memory regions from the EFI memory map, or from the e820 map as a fallback, collects every aligned slot where the kernel fits, and picks one at random. The randomness comes from `RDRAND`, the time stamp counter or the i8254 timer, whichever is available.

## 7. Kernel entry

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "actorBkg": "#4F81BD", "actorBorder": "#2f5f99", "actorTextColor": "#ffffff", "actorLineColor": "#94a3b8", "signalColor": "#334155", "signalTextColor": "#1e293b", "noteBkgColor": "#f1f5f9", "noteBorderColor": "#94a3b8", "noteTextColor": "#1e293b", "labelBoxBkgColor": "#ffffff", "labelBoxBorderColor": "#64748b", "labelTextColor": "#1e293b", "loopTextColor": "#1e293b", "activationBkgColor": "#dbeafe", "activationBorderColor": "#3b82f6", "sequenceNumberColor": "#ffffff", "fontSize": "16px"}, "sequence": {"mirrorActors": false, "messageMargin": 28, "noteMargin": 8, "actorMargin": 24, "width": 120, "boxMargin": 6}}}%%
sequenceDiagram
  participant FW as Firmware<br/>BIOS or UEFI
  participant GRUB as GRUB
  participant SETUP as Setup code<br/>arch/x86/boot
  participant DEC as Decompressor<br/>boot/compressed
  participant K as Kernel<br/>vmlinux
  rect rgb(255, 255, 255)
    Note over FW,K: 1. Bootloader: GRUB, 32-bit with BIOS calls
    FW->>GRUB: load from the disk<br/>and jump
    Note right of GRUB: read grub.cfg, show<br/>the menu
    Note right of GRUB: load vmlinuz and the<br/>initramfs, fill in<br/>the setup header
    Note over FW,K: 2. Handover: three ways into the kernel
    alt BIOS, linux16: 16-bit
      GRUB->>SETUP: real mode, jump to<br/>the setup code + 512<br/>bytes
    else BIOS, linux: 32-bit
      GRUB->>DEC: protected mode, jump<br/>to startup_32,<br/>continue at step 5
    else UEFI: EFI stub
      GRUB->>DEC: long mode, the EFI<br/>stub decompresses,<br/>continue at step 7
    end
    Note over FW,K: 3. Setup code: real mode, 16-bit
    Note right of SETUP: stack, .bss, then<br/>main() in C
    Note right of SETUP: ask the BIOS: e820<br/>memory map, disks,<br/>video
    Note over FW,K: 4. Switch to protected mode: 32-bit
    Note right of SETUP: A20 on, interrupts<br/>off, minimal GDT and<br/>IDT, set CR0.PE
    SETUP->>DEC: jump to startup_32<br/>at 0x100000
    Note over FW,K: 5. Switch to long mode: 64-bit
    Note right of DEC: page tables for the<br/>first 4 GB, set<br/>EFER.LME and CR0.PG
    Note right of DEC: jump to startup_64<br/>of the decompressor
    Note over FW,K: 6. Decompression
    Note right of DEC: pick the address<br/>(KASLR)
    Note right of DEC: decompress vmlinux,<br/>apply relocations
    DEC->>K: jump to startup_64<br/>of the kernel
  rect rgb(207, 226, 243)
    Note over FW,K: 7. Kernel entry
    Note left of K: map the kernel at<br/>its high virtual<br/>address
    Note left of K: early exception<br/>handlers, copy<br/>boot_params
    Note left of K: x86_64_start_kernel,<br/>then start_kernel
  end
  end
```

Where this step's code runs, and what it works on:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#ffffff", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#cbd5e1", "titleColor": "#334155", "fontSize": "16px"}, "flowchart": {"rankSpacing": 60, "nodeSpacing": 14, "subGraphTitleMargin": {"top": 4, "bottom": 8}}}}%%
flowchart LR
  C["Kernel, startup_64<br/>vmlinux in RAM<br/>boot CPU, long mode"]
  subgraph G0["RAM"]
    direction TB
    R0["Early page tables<br/>in vmlinux"]
    R3["boot_params<br/>copy inside the kernel"]
  end
  subgraph G1["Boot CPU registers"]
    direction TB
    R1["CR3"]
    R2["IDTR<br/>early exception handlers"]
  end
  C -- "builds" --> R0
  C -- "switches to them" --> R1
  C -- "loads" --> R2
  C -- "copies to" --> R3
  classDef code fill:#4F81BD,stroke:#2f5f99,color:#ffffff
  classDef res fill:#4BACC6,stroke:#3a8fa6,color:#ffffff
  class C code
  class R0,R1,R2,R3 res
  style G0 fill:#f8fafc,stroke:#94a3b8,color:#334155
  style G1 fill:#f8fafc,stroke:#94a3b8,color:#334155
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#f8fafc", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#ffffff", "clusterBorder": "#cbd5e1", "titleColor": "#334155"}}}%%
flowchart LR
  subgraph VIRT["Virtual addresses"]
    direction TB
    VH["0xffffffff81000000, plus the KASLR offset<br/>kernel high mapping"]
    VI["Same as the physical load address<br/>temporary identity mapping"]
  end
  subgraph PHYS["Physical memory"]
    PK["Kernel image<br/>at its load address"]
  end
  VH --> PK
  VI -. "removed in x86_64_start_kernel" .-> PK
  style VH fill:#4F81BD,color:#ffffff
  style PK fill:#4BACC6,color:#ffffff
  classDef plain fill:#ffffff,stroke:#94a3b8,color:#1e293b
  class VI plain
  style VIRT fill:#f8fafc,stroke:#cbd5e1,color:#334155
  style PHYS fill:#f8fafc,stroke:#cbd5e1,color:#334155
```

The real kernel starts at `startup_64` in `arch/x86/kernel/head_64.S`:

- saves the pointer to `boot_params`, sets the stack to the init task's stack (this task becomes the idle task later), and clears the `gs` base through an MSR
- loads the kernel's GDT, with kernel and user code and data segments, and reloads `cs`
- `__startup_64` (in `arch/x86/boot/startup/map_kernel.c`) builds page tables that map the kernel at its link-time virtual address, `0xffffffff81000000`. If KASLR moved the kernel, the entries are adjusted by the load offset. It also adds a temporary identity mapping, so the code does not lose its own mapping at the moment `CR3` changes
- switches `CR3` to the new tables, flushes the TLB including global pages, and calls `x86_64_start_kernel()`
  `x86_64_start_kernel()` in `arch/x86/kernel/head64.c` is the first C code of the kernel proper:
- removes the identity mapping from the early page tables, since the kernel now runs at its high address
- zeroes `.bss` and clears the final top-level page table
- sets up early exception handlers, including an early page fault handler (`idt_setup_early_handler`)
- copies `boot_params` and the command line into the kernel's own memory
- calls `x86_64_start_reservations()`, which calls `start_kernel()`

## Observing it on a running system

| Command                                        | What it shows                                                                                |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `dmesg \| head`                                | `Linux version`, `Command line:` and the `BIOS-provided physical RAM map` from the e820 call |
| `ls /sys/firmware/efi`                         | Exists only when the system booted through UEFI                                              |
| `grep RANDOMIZE_BASE /boot/config-$(uname -r)` | Whether KASLR is built into the running kernel                                               |
| `grep -c nokaslr /proc/cmdline`                | Non-zero if KASLR was turned off at boot                                                     |

## References

- The Linux kernel, [The Linux/x86 Boot Protocol](https://docs.kernel.org/arch/x86/boot.html)
- The Linux kernel, [The EFI Boot Stub](https://docs.kernel.org/admin-guide/efi-stub.html)
- The Linux kernel, [Complete virtual memory map with 4-level page tables](https://docs.kernel.org/arch/x86/x86_64/mm.html)
- The Linux kernel source: [arch/x86/boot/](https://github.com/torvalds/linux/tree/master/arch/x86/boot) (setup code and decompressor), [arch/x86/kernel/head_64.S](https://github.com/torvalds/linux/blob/master/arch/x86/kernel/head_64.S), [arch/x86/kernel/head64.c](https://github.com/torvalds/linux/blob/master/arch/x86/kernel/head64.c), [arch/x86/boot/startup/map_kernel.c](https://github.com/torvalds/linux/blob/master/arch/x86/boot/startup/map_kernel.c), [drivers/firmware/efi/libstub/x86-stub.c](https://github.com/torvalds/linux/blob/master/drivers/firmware/efi/libstub/x86-stub.c) (the EFI stub)
- GNU GRUB, [GRUB Manual: Images](https://www.gnu.org/software/grub/manual/grub/grub.html#Images) and its i386 Linux loader (`grub-core/loader/i386/pc/linux.c` in the GRUB source)
- Intel, [Intel® 64 and IA-32 Architectures Software Developer's Manuals](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) (real, protected and long mode, paging)

---

← [hardware.md](hardware.md) | → [../kernel-init.md](../kernel-init.md) | [../README.md](../README.md)
