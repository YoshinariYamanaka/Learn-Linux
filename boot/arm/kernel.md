# Kernel Boot on arm64

How the Linux kernel goes from the firmware to `start_kernel()` on 64-bit Arm (AArch64). The hardware steps that come before are in [hardware.md](hardware.md). What follows `start_kernel()` is the same on every architecture and is described in [../kernel-init.md](../kernel-init.md).

## Sources and scope

- Based on the kernel's [Booting AArch64 Linux](https://docs.kernel.org/arch/arm64/booting.html) document, the [Trusted Firmware-A firmware design](https://tf-a.docs.trustedfirmware.org/en/latest/design/firmware-design.html), [The EFI Boot Stub](https://docs.kernel.org/admin-guide/efi-stub.html), and the current mainline source of `arch/arm64/kernel/head.S`.
- The firmware part follows Trusted Firmware-A (TF-A), the Arm reference implementation. Real SoCs often use their own boot ROM and firmware names, as [hardware.md](hardware.md) does, but the kernel's requirements below are the same for all of them.

## Exception levels

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#f8fafc", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#ffffff", "clusterBorder": "#cbd5e1", "titleColor": "#334155"}}}%%
flowchart TB
  EL3["EL3: secure monitor<br/>TF-A BL1, BL31"]
  EL2["EL2: hypervisor<br/>BL33 (U-Boot or UEFI), then Linux with VHE"]
  EL1["EL1: OS kernel<br/>Linux without VHE; TF-A BL2 at secure EL1"]
  EL0["EL0: applications"]
  EL3 -- "BL31 enters BL33" --> EL2
  EL2 -- "the kernel drops here first; it returns to EL2 for VHE" --> EL1
  EL1 ~~~ EL0
  style EL3 fill:#4F81BD,color:#ffffff
  style EL2 fill:#4F81BD,color:#ffffff
  style EL1 fill:#4F81BD,color:#ffffff
  classDef plain fill:#ffffff,stroke:#94a3b8,color:#1e293b
  class EL0 plain
```

Arm uses exception levels (EL) instead of x86's rings and modes. A higher number means more privilege:

- EL0: applications
- EL1: the OS kernel
- EL2: the hypervisor
- EL3: the secure monitor, firmware that also switches between the secure and non-secure worlds
  The boot starts at the highest level, EL3, and steps down. Linux is entered at EL2 or EL1.

## Overview

| Stage                   | Exception level       | Code                               | What it does                                                                                  |
| ----------------------- | --------------------- | ---------------------------------- | --------------------------------------------------------------------------------------------- |
| 1. Secure firmware      | EL3, secure EL1       | TF-A BL1, BL2, BL31                | Boot from ROM, set up the platform, load the next images, stay resident as the secure monitor |
| 2. Bootloader           | non-secure EL2 or EL1 | TF-A BL33: U-Boot or UEFI firmware | Load the kernel image, the device tree and the initramfs, then jump to the kernel             |
| 3. Handover             | non-secure EL2 or EL1 | the rules in Booting AArch64 Linux | Define the CPU state the kernel expects                                                       |
| 4. `primary_entry`      | EL2 or EL1, MMU off   | `arch/arm64/kernel/head.S`         | Save the boot arguments, build an identity map, set up the exception level and the CPU        |
| 5. `__primary_switch`   | EL1 or EL2, MMU on    | `head.S`, `arch/arm64/kernel/pi/`  | Turn on the MMU, map the kernel at its virtual address (randomized with KASLR)                |
| 6. `__primary_switched` | MMU on                | `head.S`                           | Set up the stack and exception vectors, save the device tree pointer, call `start_kernel()`   |

### The whole sequence

Time runs from top to bottom. Each column is a piece of code that runs in turn. An arrow is a jump from one piece to the next, a box on a column is work that piece does, and a wide bar starts a step. Step 2 has an **alt** box: only one of its two parts happens, depending on the bootloader. The last bar shows what happens later, when the kernel starts the other CPUs. In each section below, the same diagram is shown with that step highlighted.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "actorBkg": "#4F81BD", "actorBorder": "#2f5f99", "actorTextColor": "#ffffff", "actorLineColor": "#94a3b8", "signalColor": "#334155", "signalTextColor": "#1e293b", "noteBkgColor": "#f1f5f9", "noteBorderColor": "#94a3b8", "noteTextColor": "#1e293b", "labelBoxBkgColor": "#ffffff", "labelBoxBorderColor": "#64748b", "labelTextColor": "#1e293b", "loopTextColor": "#1e293b", "activationBkgColor": "#dbeafe", "activationBorderColor": "#3b82f6", "sequenceNumberColor": "#ffffff", "fontSize": "16px"}, "sequence": {"mirrorActors": false, "messageMargin": 28, "noteMargin": 8, "actorMargin": 24, "width": 120, "boxMargin": 6}}}%%
sequenceDiagram
  participant TFA as TF-A<br/>EL3, secure world
  participant BL33 as Bootloader BL33<br/>U-Boot or UEFI
  participant K as Kernel Image<br/>primary CPU
  participant CPUS as Other CPUs
  rect rgb(255, 255, 255)
    Note over TFA,CPUS: 1. Secure firmware: EL3 and secure EL1
    Note right of TFA: BL1 from ROM, BL2<br/>loads BL31 and BL33
    Note right of TFA: BL31 stays resident,<br/>offers PSCI
    TFA->>BL33: enter BL33 at non-<br/>secure EL2
    Note over TFA,CPUS: 2. Bootloader: non-secure EL2
    Note right of BL33: load the Image, the<br/>device tree or ACPI,<br/>the initramfs
    alt U-Boot: booti
      BL33->>K: decompress Image.gz<br/>if needed, jump, x0<br/>= device tree
    else UEFI: EFI stub
      BL33->>K: run as an EFI<br/>application
      Note left of K: EFI stub: /chosen,<br/>kaslr-seed, exit<br/>boot services
    end
    Note over TFA,CPUS: 3. Handover: the state the kernel expects
    Note left of K: x0 = device tree,<br/>MMU off, interrupts<br/>masked
    Note left of CPUS: wait in the firmware<br/>(PSCI) or on a spin<br/>table
    Note over TFA,CPUS: 4. primary_entry: MMU off
    Note left of K: save x0 to x3, build<br/>an identity map
    Note left of K: set up EL2, drop to<br/>EL1, prepare the MMU
    Note over TFA,CPUS: 5. __primary_switch: MMU on
    Note left of K: turn the MMU on with<br/>the identity map
    Note left of K: map the kernel at<br/>its virtual address<br/>(KASLR), jump there
    Note over TFA,CPUS: 6. __primary_switched: into C
    Note left of K: stack, exception<br/>vectors, back to EL2<br/>for VHE
    Note left of K: start_kernel
    Note over TFA,CPUS: Later, in smp_init
    K->>TFA: PSCI CPU_ON, with<br/>the SMC instruction
    TFA->>CPUS: start at<br/>secondary_entry
  end
```

Each section also has a second diagram: where that step's code runs and what it works on. The dark box on the left is the running code, with where it is in memory and the state of the CPU. The light boxes are what it reads, writes or jumps to, grouped by where they are: RAM, the CPU's registers, the firmware or the disk.

## 1. Secure firmware (TF-A)

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "actorBkg": "#4F81BD", "actorBorder": "#2f5f99", "actorTextColor": "#ffffff", "actorLineColor": "#94a3b8", "signalColor": "#334155", "signalTextColor": "#1e293b", "noteBkgColor": "#f1f5f9", "noteBorderColor": "#94a3b8", "noteTextColor": "#1e293b", "labelBoxBkgColor": "#ffffff", "labelBoxBorderColor": "#64748b", "labelTextColor": "#1e293b", "loopTextColor": "#1e293b", "activationBkgColor": "#dbeafe", "activationBorderColor": "#3b82f6", "sequenceNumberColor": "#ffffff", "fontSize": "16px"}, "sequence": {"mirrorActors": false, "messageMargin": 28, "noteMargin": 8, "actorMargin": 24, "width": 120, "boxMargin": 6}}}%%
sequenceDiagram
  participant TFA as TF-A<br/>EL3, secure world
  participant BL33 as Bootloader BL33<br/>U-Boot or UEFI
  participant K as Kernel Image<br/>primary CPU
  participant CPUS as Other CPUs
  rect rgb(255, 255, 255)
  rect rgb(207, 226, 243)
    Note over TFA,CPUS: 1. Secure firmware: EL3 and secure EL1
    Note right of TFA: BL1 from ROM, BL2<br/>loads BL31 and BL33
    Note right of TFA: BL31 stays resident,<br/>offers PSCI
    TFA->>BL33: enter BL33 at non-<br/>secure EL2
  end
    Note over TFA,CPUS: 2. Bootloader: non-secure EL2
    Note right of BL33: load the Image, the<br/>device tree or ACPI,<br/>the initramfs
    alt U-Boot: booti
      BL33->>K: decompress Image.gz<br/>if needed, jump, x0<br/>= device tree
    else UEFI: EFI stub
      BL33->>K: run as an EFI<br/>application
      Note left of K: EFI stub: /chosen,<br/>kaslr-seed, exit<br/>boot services
    end
    Note over TFA,CPUS: 3. Handover: the state the kernel expects
    Note left of K: x0 = device tree,<br/>MMU off, interrupts<br/>masked
    Note left of CPUS: wait in the firmware<br/>(PSCI) or on a spin<br/>table
    Note over TFA,CPUS: 4. primary_entry: MMU off
    Note left of K: save x0 to x3, build<br/>an identity map
    Note left of K: set up EL2, drop to<br/>EL1, prepare the MMU
    Note over TFA,CPUS: 5. __primary_switch: MMU on
    Note left of K: turn the MMU on with<br/>the identity map
    Note left of K: map the kernel at<br/>its virtual address<br/>(KASLR), jump there
    Note over TFA,CPUS: 6. __primary_switched: into C
    Note left of K: stack, exception<br/>vectors, back to EL2<br/>for VHE
    Note left of K: start_kernel
    Note over TFA,CPUS: Later, in smp_init
    K->>TFA: PSCI CPU_ON, with<br/>the SMC instruction
    TFA->>CPUS: start at<br/>secondary_entry
  end
```

Where this step's code runs, and what it works on:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#ffffff", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#cbd5e1", "titleColor": "#334155", "fontSize": "16px"}, "flowchart": {"rankSpacing": 60, "nodeSpacing": 14, "subGraphTitleMargin": {"top": 4, "bottom": 8}}}}%%
flowchart LR
  C["TF-A: BL1, then BL2<br/>BL1 from the boot ROM,<br/>BL2 in trusted SRAM<br/>primary CPU, EL3"]
  subgraph G0["Flash or disk"]
    direction TB
    R0["Firmware images<br/>BL2, BL31, BL33"]
  end
  subgraph G1["Trusted SRAM"]
    direction TB
    R1["BL31<br/>stays resident"]
  end
  subgraph G2["DRAM"]
    direction TB
    R2["BL33<br/>U-Boot or UEFI"]
  end
  subgraph G3["Primary CPU registers"]
    direction TB
    R3["Exception level<br/>non-secure EL2"]
  end
  C -- "reads" --> R0
  C -- "loads" --> R1
  C -- "loads" --> R2
  C -- "BL31 enters BL33 at" --> R3
  classDef code fill:#4F81BD,stroke:#2f5f99,color:#ffffff
  classDef res fill:#4BACC6,stroke:#3a8fa6,color:#ffffff
  class C code
  class R0,R1,R2,R3 res
  style G0 fill:#f8fafc,stroke:#94a3b8,color:#334155
  style G1 fill:#f8fafc,stroke:#94a3b8,color:#334155
  style G2 fill:#f8fafc,stroke:#94a3b8,color:#334155
  style G3 fill:#f8fafc,stroke:#94a3b8,color:#334155
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#f8fafc", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#ffffff", "clusterBorder": "#cbd5e1", "titleColor": "#334155"}}}%%
flowchart LR
  BL1["BL1<br/>AP Trusted ROM<br/>EL3"] -- "loads into trusted SRAM" --> BL2["BL2<br/>Trusted Boot Firmware<br/>secure EL1"]
  BL2 -- "loads" --> BL31["BL31<br/>EL3 runtime, PSCI<br/>stays resident"]
  BL2 -- "loads" --> BL33["BL33<br/>U-Boot or UEFI<br/>non-secure EL2"]
  BL2 -. "optional" .-> BL32["BL32<br/>secure EL1 payload"]
  BL2 -. "if there is an SCP" .-> SCP["SCP_BL2<br/>System Control Processor firmware"]
  BL31 -- "passes control" --> BL33
  style BL1 fill:#4F81BD,color:#ffffff
  style BL2 fill:#4F81BD,color:#ffffff
  style BL31 fill:#4F81BD,color:#ffffff
  style BL33 fill:#4BACC6,color:#ffffff
  classDef plain fill:#ffffff,stroke:#94a3b8,color:#1e293b
  class BL32,SCP plain
```

- **BL1** (AP Trusted ROM) runs from ROM on the main application processor (AP). It initializes the CPU, enables the interconnect's coherency, sets up the MMU for its own use, and loads BL2 into trusted SRAM. It prints `Booting Trusted Firmware`.
- **BL2** (Trusted Boot Firmware) runs at secure EL1. It sets up the platform's security and storage, and loads the remaining images: BL31, the optional BL32, and BL33. On systems with a System Control Processor (SCP) for power, clocks and reset, BL2 also loads the SCP's firmware (SCP_BL2). This SCP plays the role of the small CPU in [hardware.md](hardware.md).
- **BL31** (EL3 Runtime Software) stays in memory after boot as the secure monitor. Among its services is PSCI (Power State Coordination Interface), which the kernel later calls with the `SMC` instruction to turn CPUs on and off.
- BL31 then passes control to **BL33** in the non-secure world, at EL2 or EL1.
- Which stage initializes DRAM depends on the platform.

## 2. The bootloader (BL33)

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "actorBkg": "#4F81BD", "actorBorder": "#2f5f99", "actorTextColor": "#ffffff", "actorLineColor": "#94a3b8", "signalColor": "#334155", "signalTextColor": "#1e293b", "noteBkgColor": "#f1f5f9", "noteBorderColor": "#94a3b8", "noteTextColor": "#1e293b", "labelBoxBkgColor": "#ffffff", "labelBoxBorderColor": "#64748b", "labelTextColor": "#1e293b", "loopTextColor": "#1e293b", "activationBkgColor": "#dbeafe", "activationBorderColor": "#3b82f6", "sequenceNumberColor": "#ffffff", "fontSize": "16px"}, "sequence": {"mirrorActors": false, "messageMargin": 28, "noteMargin": 8, "actorMargin": 24, "width": 120, "boxMargin": 6}}}%%
sequenceDiagram
  participant TFA as TF-A<br/>EL3, secure world
  participant BL33 as Bootloader BL33<br/>U-Boot or UEFI
  participant K as Kernel Image<br/>primary CPU
  participant CPUS as Other CPUs
  rect rgb(255, 255, 255)
    Note over TFA,CPUS: 1. Secure firmware: EL3 and secure EL1
    Note right of TFA: BL1 from ROM, BL2<br/>loads BL31 and BL33
    Note right of TFA: BL31 stays resident,<br/>offers PSCI
    TFA->>BL33: enter BL33 at non-<br/>secure EL2
  rect rgb(207, 226, 243)
    Note over TFA,CPUS: 2. Bootloader: non-secure EL2
    Note right of BL33: load the Image, the<br/>device tree or ACPI,<br/>the initramfs
    alt U-Boot: booti
      BL33->>K: decompress Image.gz<br/>if needed, jump, x0<br/>= device tree
    else UEFI: EFI stub
      BL33->>K: run as an EFI<br/>application
      Note left of K: EFI stub: /chosen,<br/>kaslr-seed, exit<br/>boot services
    end
  end
    Note over TFA,CPUS: 3. Handover: the state the kernel expects
    Note left of K: x0 = device tree,<br/>MMU off, interrupts<br/>masked
    Note left of CPUS: wait in the firmware<br/>(PSCI) or on a spin<br/>table
    Note over TFA,CPUS: 4. primary_entry: MMU off
    Note left of K: save x0 to x3, build<br/>an identity map
    Note left of K: set up EL2, drop to<br/>EL1, prepare the MMU
    Note over TFA,CPUS: 5. __primary_switch: MMU on
    Note left of K: turn the MMU on with<br/>the identity map
    Note left of K: map the kernel at<br/>its virtual address<br/>(KASLR), jump there
    Note over TFA,CPUS: 6. __primary_switched: into C
    Note left of K: stack, exception<br/>vectors, back to EL2<br/>for VHE
    Note left of K: start_kernel
    Note over TFA,CPUS: Later, in smp_init
    K->>TFA: PSCI CPU_ON, with<br/>the SMC instruction
    TFA->>CPUS: start at<br/>secondary_entry
  end
```

Where this step's code runs, and what it works on:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#ffffff", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#cbd5e1", "titleColor": "#334155", "fontSize": "16px"}, "flowchart": {"rankSpacing": 60, "nodeSpacing": 14, "subGraphTitleMargin": {"top": 4, "bottom": 8}}}}%%
flowchart LR
  C["BL33: U-Boot or UEFI<br/>in DRAM<br/>primary CPU, EL2"]
  subgraph G0["Flash or disk"]
    direction TB
    R0["/boot: Image,<br/>initramfs, device tree"]
  end
  subgraph G1["DRAM"]
    direction TB
    R1["Image<br/>at a 2 MB aligned base"]
    R2["Device tree<br/>or ACPI tables"]
    R3["initramfs"]
  end
  C -- "reads" --> R0
  C -- "loads, decompresses" --> R1
  C -- "loads; the EFI stub<br/>fills in /chosen" --> R2
  C -- "loads" --> R3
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
  BL["BL33<br/>U-Boot or UEFI"] -- "loads" --> IMG["Image<br/>decompressed if it was Image.gz"]
  BL -- "loads" --> DTB["Device tree<br/>or ACPI tables from UEFI"]
  BL -- "loads" --> INITRD["initramfs"]
  BL -. "with UEFI" .-> STUB["EFI stub in the Image<br/>fills /chosen, kaslr-seed"]
  style BL fill:#4F81BD,color:#ffffff
  style IMG fill:#4BACC6,color:#ffffff
  style DTB fill:#4BACC6,color:#ffffff
  style INITRD fill:#4BACC6,color:#ffffff
  classDef plain fill:#ffffff,stroke:#94a3b8,color:#1e293b
  class STUB plain
```

- Arm has no BIOS: the BIOS is tied to x86 (16-bit real mode and software interrupts). UEFI, which is not tied to an architecture, is used on Arm too, but here it runs after TF-A as BL33, not as the first firmware after reset as on x86. EC2 Graviton instances, for example, boot with UEFI.
- BL33 is the non-secure firmware: usually U-Boot on embedded boards, or UEFI firmware (for example EDK II) on servers. It loads three things into DRAM:
  - the kernel `Image`. The plain `Image` cannot decompress itself, so if the file is `Image.gz`, the bootloader decompresses it (GRUB and U-Boot's `booti` can). A kernel built with `CONFIG_EFI_ZBOOT` is instead `vmlinuz.efi`: an EFI application that carries the compressed `Image` and decompresses it when UEFI firmware or GRUB runs it. In `/boot`, the kernel's install script names a compressed image (`Image.gz` or `vmlinuz.efi`) `vmlinuz-<version>` and an uncompressed one `vmlinux-<version>`
  - the device tree blob (DTB), which describes the hardware. On servers, UEFI firmware usually describes it with ACPI tables instead
  - the initramfs
- **U-Boot** (Das U-Boot) is an open-source bootloader widely used on embedded Arm boards. It initializes the storage, the network and the console, loads files from storage or over the network, and starts the kernel with `booti <kernel> <initrd>:<size> <dtb>`, decompressing a compressed `Image` if it is configured to. It can also offer a UEFI interface itself and start GRUB or the kernel's EFI stub with `bootefi`.
- With UEFI, the `Image` is also a valid PE/COFF executable with the EFI stub linked in, so the firmware or GRUB can run it as an EFI application. (With `CONFIG_EFI_ZBOOT`, the `vmlinuz.efi` wrapper is the PE/COFF file: it decompresses the `Image` and then starts the stub inside it.) The stub:
  - creates or updates the device tree's `/chosen` node with the command line, the UEFI system table and the UEFI memory map
  - puts a random `kaslr-seed` in `/chosen`, taken from the firmware's random number service
  - may move the kernel to a random physical address
  - exits UEFI boot services and jumps to the kernel's normal entry point

## 3. The handover

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "actorBkg": "#4F81BD", "actorBorder": "#2f5f99", "actorTextColor": "#ffffff", "actorLineColor": "#94a3b8", "signalColor": "#334155", "signalTextColor": "#1e293b", "noteBkgColor": "#f1f5f9", "noteBorderColor": "#94a3b8", "noteTextColor": "#1e293b", "labelBoxBkgColor": "#ffffff", "labelBoxBorderColor": "#64748b", "labelTextColor": "#1e293b", "loopTextColor": "#1e293b", "activationBkgColor": "#dbeafe", "activationBorderColor": "#3b82f6", "sequenceNumberColor": "#ffffff", "fontSize": "16px"}, "sequence": {"mirrorActors": false, "messageMargin": 28, "noteMargin": 8, "actorMargin": 24, "width": 120, "boxMargin": 6}}}%%
sequenceDiagram
  participant TFA as TF-A<br/>EL3, secure world
  participant BL33 as Bootloader BL33<br/>U-Boot or UEFI
  participant K as Kernel Image<br/>primary CPU
  participant CPUS as Other CPUs
  rect rgb(255, 255, 255)
    Note over TFA,CPUS: 1. Secure firmware: EL3 and secure EL1
    Note right of TFA: BL1 from ROM, BL2<br/>loads BL31 and BL33
    Note right of TFA: BL31 stays resident,<br/>offers PSCI
    TFA->>BL33: enter BL33 at non-<br/>secure EL2
    Note over TFA,CPUS: 2. Bootloader: non-secure EL2
    Note right of BL33: load the Image, the<br/>device tree or ACPI,<br/>the initramfs
    alt U-Boot: booti
      BL33->>K: decompress Image.gz<br/>if needed, jump, x0<br/>= device tree
    else UEFI: EFI stub
      BL33->>K: run as an EFI<br/>application
      Note left of K: EFI stub: /chosen,<br/>kaslr-seed, exit<br/>boot services
    end
  rect rgb(207, 226, 243)
    Note over TFA,CPUS: 3. Handover: the state the kernel expects
    Note left of K: x0 = device tree,<br/>MMU off, interrupts<br/>masked
    Note left of CPUS: wait in the firmware<br/>(PSCI) or on a spin<br/>table
  end
    Note over TFA,CPUS: 4. primary_entry: MMU off
    Note left of K: save x0 to x3, build<br/>an identity map
    Note left of K: set up EL2, drop to<br/>EL1, prepare the MMU
    Note over TFA,CPUS: 5. __primary_switch: MMU on
    Note left of K: turn the MMU on with<br/>the identity map
    Note left of K: map the kernel at<br/>its virtual address<br/>(KASLR), jump there
    Note over TFA,CPUS: 6. __primary_switched: into C
    Note left of K: stack, exception<br/>vectors, back to EL2<br/>for VHE
    Note left of K: start_kernel
    Note over TFA,CPUS: Later, in smp_init
    K->>TFA: PSCI CPU_ON, with<br/>the SMC instruction
    TFA->>CPUS: start at<br/>secondary_entry
  end
```

Where this step's code runs, and what it works on:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#ffffff", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#cbd5e1", "titleColor": "#334155", "fontSize": "16px"}, "flowchart": {"rankSpacing": 60, "nodeSpacing": 14, "subGraphTitleMargin": {"top": 4, "bottom": 8}}}}%%
flowchart LR
  C["BL33: U-Boot or UEFI<br/>in DRAM<br/>primary CPU, EL2"]
  subgraph G0["Primary CPU registers"]
    direction TB
    R0["x0 = device tree address<br/>x1 to x3 = 0"]
    R1["MMU off, data cache cleaned,<br/>interrupts masked"]
  end
  subgraph G1["Other CPUs"]
    direction TB
    R2["Held by the firmware<br/>or on a spin table"]
  end
  subgraph G2["DRAM"]
    direction TB
    R3["Image entry point"]
  end
  C -- "sets" --> R0
  C -- "sets" --> R1
  C -- "leaves" --> R2
  C -- "jumps to" --> R3
  classDef code fill:#4F81BD,stroke:#2f5f99,color:#ffffff
  classDef res fill:#4BACC6,stroke:#3a8fa6,color:#ffffff
  class C code
  class R0,R1,R2,R3 res
  style G0 fill:#f8fafc,stroke:#94a3b8,color:#334155
  style G1 fill:#f8fafc,stroke:#94a3b8,color:#334155
  style G2 fill:#f8fafc,stroke:#94a3b8,color:#334155
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#f8fafc", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#ffffff", "clusterBorder": "#cbd5e1", "titleColor": "#334155"}}}%%
flowchart LR
  BL["Bootloader<br/>primary CPU"] -- "x0 = device tree address<br/>x1 to x3 = 0<br/>MMU off, interrupts masked<br/>EL2 or EL1" --> K["Kernel Image<br/>at a 2 MB aligned base"]
  SEC["Secondary CPUs"] -. "wait outside the kernel<br/>spin-table or PSCI" .-> FW["Firmware"]
  style BL fill:#4F81BD,color:#ffffff
  style SEC fill:#4F81BD,color:#ffffff
  style K fill:#4BACC6,color:#ffffff
  classDef plain fill:#ffffff,stroke:#94a3b8,color:#1e293b
  class FW plain
```

[Booting AArch64 Linux](https://docs.kernel.org/arch/arm64/booting.html) defines what the bootloader must do before it jumps to the kernel:

- initialize all RAM the kernel will use
- place the `Image` at a 2 MB aligned base address. The 64-byte header at the start of the image gives its size and flags, and contains the magic number `ARM\x64`
- quiesce all devices that can do DMA, so they do not write into memory the kernel is about to use
- set registers: `x0` holds the physical address of the device tree; `x1` to `x3` are zero
- mask all interrupts, and enter in the non-secure state, at EL2 (recommended, so the kernel can use virtualization) or EL1
- turn the MMU off. The instruction cache may be on, but the kernel image must be cleaned from the data cache to memory
- program the architected timer frequency (`CNTFRQ`)
- start only the primary CPU in the kernel. The other CPUs wait outside the kernel, either spinning on an address given in the device tree (spin-table) or held by the firmware until the kernel asks for them through PSCI

## 4. `primary_entry`: MMU off

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "actorBkg": "#4F81BD", "actorBorder": "#2f5f99", "actorTextColor": "#ffffff", "actorLineColor": "#94a3b8", "signalColor": "#334155", "signalTextColor": "#1e293b", "noteBkgColor": "#f1f5f9", "noteBorderColor": "#94a3b8", "noteTextColor": "#1e293b", "labelBoxBkgColor": "#ffffff", "labelBoxBorderColor": "#64748b", "labelTextColor": "#1e293b", "loopTextColor": "#1e293b", "activationBkgColor": "#dbeafe", "activationBorderColor": "#3b82f6", "sequenceNumberColor": "#ffffff", "fontSize": "16px"}, "sequence": {"mirrorActors": false, "messageMargin": 28, "noteMargin": 8, "actorMargin": 24, "width": 120, "boxMargin": 6}}}%%
sequenceDiagram
  participant TFA as TF-A<br/>EL3, secure world
  participant BL33 as Bootloader BL33<br/>U-Boot or UEFI
  participant K as Kernel Image<br/>primary CPU
  participant CPUS as Other CPUs
  rect rgb(255, 255, 255)
    Note over TFA,CPUS: 1. Secure firmware: EL3 and secure EL1
    Note right of TFA: BL1 from ROM, BL2<br/>loads BL31 and BL33
    Note right of TFA: BL31 stays resident,<br/>offers PSCI
    TFA->>BL33: enter BL33 at non-<br/>secure EL2
    Note over TFA,CPUS: 2. Bootloader: non-secure EL2
    Note right of BL33: load the Image, the<br/>device tree or ACPI,<br/>the initramfs
    alt U-Boot: booti
      BL33->>K: decompress Image.gz<br/>if needed, jump, x0<br/>= device tree
    else UEFI: EFI stub
      BL33->>K: run as an EFI<br/>application
      Note left of K: EFI stub: /chosen,<br/>kaslr-seed, exit<br/>boot services
    end
    Note over TFA,CPUS: 3. Handover: the state the kernel expects
    Note left of K: x0 = device tree,<br/>MMU off, interrupts<br/>masked
    Note left of CPUS: wait in the firmware<br/>(PSCI) or on a spin<br/>table
  rect rgb(207, 226, 243)
    Note over TFA,CPUS: 4. primary_entry: MMU off
    Note left of K: save x0 to x3, build<br/>an identity map
    Note left of K: set up EL2, drop to<br/>EL1, prepare the MMU
  end
    Note over TFA,CPUS: 5. __primary_switch: MMU on
    Note left of K: turn the MMU on with<br/>the identity map
    Note left of K: map the kernel at<br/>its virtual address<br/>(KASLR), jump there
    Note over TFA,CPUS: 6. __primary_switched: into C
    Note left of K: stack, exception<br/>vectors, back to EL2<br/>for VHE
    Note left of K: start_kernel
    Note over TFA,CPUS: Later, in smp_init
    K->>TFA: PSCI CPU_ON, with<br/>the SMC instruction
    TFA->>CPUS: start at<br/>secondary_entry
  end
```

Where this step's code runs, and what it works on:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#ffffff", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#cbd5e1", "titleColor": "#334155", "fontSize": "16px"}, "flowchart": {"rankSpacing": 60, "nodeSpacing": 14, "subGraphTitleMargin": {"top": 4, "bottom": 8}}}}%%
flowchart LR
  C["Kernel: primary_entry<br/>Image in DRAM<br/>MMU off, EL2 or EL1"]
  subgraph G0["DRAM"]
    direction TB
    R0["Boot arguments x0 to x3"]
    R1["Identity map<br/>page tables in the Image"]
  end
  subgraph G1["Primary CPU registers"]
    direction TB
    R2["EL2 configuration<br/>then EL1"]
    R3["Memory attributes,<br/>translation control"]
  end
  C -- "saves" --> R0
  C -- "builds" --> R1
  C -- "sets up, drops to" --> R2
  C -- "prepares" --> R3
  classDef code fill:#4F81BD,stroke:#2f5f99,color:#ffffff
  classDef res fill:#4BACC6,stroke:#3a8fa6,color:#ffffff
  class C code
  class R0,R1,R2,R3 res
  style G0 fill:#f8fafc,stroke:#94a3b8,color:#334155
  style G1 fill:#f8fafc,stroke:#94a3b8,color:#334155
```

The kernel's first instruction branches to `primary_entry` in `arch/arm64/kernel/head.S`:

- `record_mmu_state` records whether the MMU and data cache were on at entry, and sets the CPU's byte order. A bootloader must enter with the MMU off, but the kernel's own EFI stub can jump in with it still on
- `preserve_boot_args` saves `x0` to `x3`, so the device tree address is kept
- `__pi_create_init_idmap` builds an identity map, in which virtual address equals physical address. The code needs it to keep running at the moment the MMU turns on
- `init_kernel_el` configures the exception level. Entered at EL2, the kernel sets up EL2, installs a small hypervisor stub, and drops to EL1 for now. If the CPU supports VHE (Virtualization Host Extensions), `finalise_el2` (section 6) later moves the kernel back to EL2
- `__cpu_setup` configures the CPU for the MMU: memory attributes, translation control and the other settings needed before paging is turned on

## 5. `__primary_switch`: MMU on

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "actorBkg": "#4F81BD", "actorBorder": "#2f5f99", "actorTextColor": "#ffffff", "actorLineColor": "#94a3b8", "signalColor": "#334155", "signalTextColor": "#1e293b", "noteBkgColor": "#f1f5f9", "noteBorderColor": "#94a3b8", "noteTextColor": "#1e293b", "labelBoxBkgColor": "#ffffff", "labelBoxBorderColor": "#64748b", "labelTextColor": "#1e293b", "loopTextColor": "#1e293b", "activationBkgColor": "#dbeafe", "activationBorderColor": "#3b82f6", "sequenceNumberColor": "#ffffff", "fontSize": "16px"}, "sequence": {"mirrorActors": false, "messageMargin": 28, "noteMargin": 8, "actorMargin": 24, "width": 120, "boxMargin": 6}}}%%
sequenceDiagram
  participant TFA as TF-A<br/>EL3, secure world
  participant BL33 as Bootloader BL33<br/>U-Boot or UEFI
  participant K as Kernel Image<br/>primary CPU
  participant CPUS as Other CPUs
  rect rgb(255, 255, 255)
    Note over TFA,CPUS: 1. Secure firmware: EL3 and secure EL1
    Note right of TFA: BL1 from ROM, BL2<br/>loads BL31 and BL33
    Note right of TFA: BL31 stays resident,<br/>offers PSCI
    TFA->>BL33: enter BL33 at non-<br/>secure EL2
    Note over TFA,CPUS: 2. Bootloader: non-secure EL2
    Note right of BL33: load the Image, the<br/>device tree or ACPI,<br/>the initramfs
    alt U-Boot: booti
      BL33->>K: decompress Image.gz<br/>if needed, jump, x0<br/>= device tree
    else UEFI: EFI stub
      BL33->>K: run as an EFI<br/>application
      Note left of K: EFI stub: /chosen,<br/>kaslr-seed, exit<br/>boot services
    end
    Note over TFA,CPUS: 3. Handover: the state the kernel expects
    Note left of K: x0 = device tree,<br/>MMU off, interrupts<br/>masked
    Note left of CPUS: wait in the firmware<br/>(PSCI) or on a spin<br/>table
    Note over TFA,CPUS: 4. primary_entry: MMU off
    Note left of K: save x0 to x3, build<br/>an identity map
    Note left of K: set up EL2, drop to<br/>EL1, prepare the MMU
  rect rgb(207, 226, 243)
    Note over TFA,CPUS: 5. __primary_switch: MMU on
    Note left of K: turn the MMU on with<br/>the identity map
    Note left of K: map the kernel at<br/>its virtual address<br/>(KASLR), jump there
  end
    Note over TFA,CPUS: 6. __primary_switched: into C
    Note left of K: stack, exception<br/>vectors, back to EL2<br/>for VHE
    Note left of K: start_kernel
    Note over TFA,CPUS: Later, in smp_init
    K->>TFA: PSCI CPU_ON, with<br/>the SMC instruction
    TFA->>CPUS: start at<br/>secondary_entry
  end
```

Where this step's code runs, and what it works on:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#ffffff", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#cbd5e1", "titleColor": "#334155", "fontSize": "16px"}, "flowchart": {"rankSpacing": 60, "nodeSpacing": 14, "subGraphTitleMargin": {"top": 4, "bottom": 8}}}}%%
flowchart LR
  C["Kernel: __primary_switch<br/>Image in DRAM<br/>the MMU turns on here"]
  subgraph G0["Primary CPU registers"]
    direction TB
    R0["TTBR0 = identity map<br/>SCTLR.M = 1: MMU on"]
    R2["TTBR1 = kernel page tables"]
  end
  subgraph G1["DRAM"]
    direction TB
    R1["Kernel page tables<br/>upper half, KASLR offset"]
    R3["Kernel at its<br/>virtual address"]
  end
  C -- "sets" --> R0
  C -- "builds" --> R1
  C -- "sets" --> R2
  C -- "jumps to" --> R3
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
  A["MMU off<br/>physical addresses"] -- "__pi_create_init_idmap" --> B["Identity map built<br/>virtual = physical"]
  B -- "__enable_mmu" --> C["MMU on<br/>runs on the identity map"]
  C -- "__pi_early_map_kernel" --> D["Kernel mapped at its<br/>virtual address, plus KASLR"]
  D -- "jump" --> E["Runs at the kernel's<br/>virtual address"]
  style A fill:#4F81BD,color:#ffffff
  style B fill:#4F81BD,color:#ffffff
  style C fill:#4F81BD,color:#ffffff
  style D fill:#4BACC6,color:#ffffff
  style E fill:#4BACC6,color:#ffffff
```

- `__enable_mmu` turns the MMU on, using the identity map.
- `__pi_early_map_kernel` maps the kernel at its virtual address in the upper half of the address space and applies relocations.
- **KASLR**: the random offset comes from the `kaslr-seed` in the device tree's `/chosen` node. If there is none, the CPU's `RNDR` random number instruction is used if available. `nokaslr` on the command line turns it off.
- It then jumps to the kernel at its virtual address.

## 6. `__primary_switched`: into C

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "actorBkg": "#4F81BD", "actorBorder": "#2f5f99", "actorTextColor": "#ffffff", "actorLineColor": "#94a3b8", "signalColor": "#334155", "signalTextColor": "#1e293b", "noteBkgColor": "#f1f5f9", "noteBorderColor": "#94a3b8", "noteTextColor": "#1e293b", "labelBoxBkgColor": "#ffffff", "labelBoxBorderColor": "#64748b", "labelTextColor": "#1e293b", "loopTextColor": "#1e293b", "activationBkgColor": "#dbeafe", "activationBorderColor": "#3b82f6", "sequenceNumberColor": "#ffffff", "fontSize": "16px"}, "sequence": {"mirrorActors": false, "messageMargin": 28, "noteMargin": 8, "actorMargin": 24, "width": 120, "boxMargin": 6}}}%%
sequenceDiagram
  participant TFA as TF-A<br/>EL3, secure world
  participant BL33 as Bootloader BL33<br/>U-Boot or UEFI
  participant K as Kernel Image<br/>primary CPU
  participant CPUS as Other CPUs
  rect rgb(255, 255, 255)
    Note over TFA,CPUS: 1. Secure firmware: EL3 and secure EL1
    Note right of TFA: BL1 from ROM, BL2<br/>loads BL31 and BL33
    Note right of TFA: BL31 stays resident,<br/>offers PSCI
    TFA->>BL33: enter BL33 at non-<br/>secure EL2
    Note over TFA,CPUS: 2. Bootloader: non-secure EL2
    Note right of BL33: load the Image, the<br/>device tree or ACPI,<br/>the initramfs
    alt U-Boot: booti
      BL33->>K: decompress Image.gz<br/>if needed, jump, x0<br/>= device tree
    else UEFI: EFI stub
      BL33->>K: run as an EFI<br/>application
      Note left of K: EFI stub: /chosen,<br/>kaslr-seed, exit<br/>boot services
    end
    Note over TFA,CPUS: 3. Handover: the state the kernel expects
    Note left of K: x0 = device tree,<br/>MMU off, interrupts<br/>masked
    Note left of CPUS: wait in the firmware<br/>(PSCI) or on a spin<br/>table
    Note over TFA,CPUS: 4. primary_entry: MMU off
    Note left of K: save x0 to x3, build<br/>an identity map
    Note left of K: set up EL2, drop to<br/>EL1, prepare the MMU
    Note over TFA,CPUS: 5. __primary_switch: MMU on
    Note left of K: turn the MMU on with<br/>the identity map
    Note left of K: map the kernel at<br/>its virtual address<br/>(KASLR), jump there
  rect rgb(207, 226, 243)
    Note over TFA,CPUS: 6. __primary_switched: into C
    Note left of K: stack, exception<br/>vectors, back to EL2<br/>for VHE
    Note left of K: start_kernel
  end
    Note over TFA,CPUS: Later, in smp_init
    K->>TFA: PSCI CPU_ON, with<br/>the SMC instruction
    TFA->>CPUS: start at<br/>secondary_entry
  end
```

Where this step's code runs, and what it works on:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#ffffff", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#cbd5e1", "titleColor": "#334155", "fontSize": "16px"}, "flowchart": {"rankSpacing": 60, "nodeSpacing": 14, "subGraphTitleMargin": {"top": 4, "bottom": 8}}}}%%
flowchart LR
  C["Kernel: __primary_switched<br/>Image, at its virtual address<br/>MMU on"]
  subgraph G0["Primary CPU registers"]
    direction TB
    R0["Stack pointer: init task<br/>VBAR_EL1: exception vectors"]
    R2["EL2 again for VHE"]
  end
  subgraph G1["DRAM"]
    direction TB
    R1["Device tree address<br/>kept for setup_arch"]
    R3["start_kernel"]
  end
  C -- "sets" --> R0
  C -- "saves" --> R1
  C -- "may return to" --> R2
  C -- "calls" --> R3
  classDef code fill:#4F81BD,stroke:#2f5f99,color:#ffffff
  classDef res fill:#4BACC6,stroke:#3a8fa6,color:#ffffff
  class C code
  class R0,R1,R2,R3 res
  style G0 fill:#f8fafc,stroke:#94a3b8,color:#334155
  style G1 fill:#f8fafc,stroke:#94a3b8,color:#334155
```

- sets the stack to the init task's stack. This task becomes the idle task later
- loads `VBAR_EL1` with the address of the kernel's exception vector table
- saves the device tree pointer for `setup_arch()`
- runs `kasan_early_init` when KASAN is enabled, and `finalise_el2`, which prefers VHE when possible
- calls `start_kernel()`. From here, see [../kernel-init.md](../kernel-init.md). On arm64, `setup_arch()` reads the device tree or the ACPI tables, sets up the final page tables (`paging_init()`), finds PSCI, and lists the CPUs

## The other CPUs

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "actorBkg": "#4F81BD", "actorBorder": "#2f5f99", "actorTextColor": "#ffffff", "actorLineColor": "#94a3b8", "signalColor": "#334155", "signalTextColor": "#1e293b", "noteBkgColor": "#f1f5f9", "noteBorderColor": "#94a3b8", "noteTextColor": "#1e293b", "labelBoxBkgColor": "#ffffff", "labelBoxBorderColor": "#64748b", "labelTextColor": "#1e293b", "loopTextColor": "#1e293b", "activationBkgColor": "#dbeafe", "activationBorderColor": "#3b82f6", "sequenceNumberColor": "#ffffff", "fontSize": "16px"}, "sequence": {"mirrorActors": false, "messageMargin": 28, "noteMargin": 8, "actorMargin": 24, "width": 120, "boxMargin": 6}}}%%
sequenceDiagram
  participant TFA as TF-A<br/>EL3, secure world
  participant BL33 as Bootloader BL33<br/>U-Boot or UEFI
  participant K as Kernel Image<br/>primary CPU
  participant CPUS as Other CPUs
  rect rgb(255, 255, 255)
    Note over TFA,CPUS: 1. Secure firmware: EL3 and secure EL1
    Note right of TFA: BL1 from ROM, BL2<br/>loads BL31 and BL33
    Note right of TFA: BL31 stays resident,<br/>offers PSCI
    TFA->>BL33: enter BL33 at non-<br/>secure EL2
    Note over TFA,CPUS: 2. Bootloader: non-secure EL2
    Note right of BL33: load the Image, the<br/>device tree or ACPI,<br/>the initramfs
    alt U-Boot: booti
      BL33->>K: decompress Image.gz<br/>if needed, jump, x0<br/>= device tree
    else UEFI: EFI stub
      BL33->>K: run as an EFI<br/>application
      Note left of K: EFI stub: /chosen,<br/>kaslr-seed, exit<br/>boot services
    end
    Note over TFA,CPUS: 3. Handover: the state the kernel expects
    Note left of K: x0 = device tree,<br/>MMU off, interrupts<br/>masked
    Note left of CPUS: wait in the firmware<br/>(PSCI) or on a spin<br/>table
    Note over TFA,CPUS: 4. primary_entry: MMU off
    Note left of K: save x0 to x3, build<br/>an identity map
    Note left of K: set up EL2, drop to<br/>EL1, prepare the MMU
    Note over TFA,CPUS: 5. __primary_switch: MMU on
    Note left of K: turn the MMU on with<br/>the identity map
    Note left of K: map the kernel at<br/>its virtual address<br/>(KASLR), jump there
    Note over TFA,CPUS: 6. __primary_switched: into C
    Note left of K: stack, exception<br/>vectors, back to EL2<br/>for VHE
    Note left of K: start_kernel
  rect rgb(207, 226, 243)
    Note over TFA,CPUS: Later, in smp_init
    K->>TFA: PSCI CPU_ON, with<br/>the SMC instruction
    TFA->>CPUS: start at<br/>secondary_entry
  end
  end
```

Where this step's code runs, and what it works on:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#ffffff", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#cbd5e1", "titleColor": "#334155", "fontSize": "16px"}, "flowchart": {"rankSpacing": 60, "nodeSpacing": 14, "subGraphTitleMargin": {"top": 4, "bottom": 8}}}}%%
flowchart LR
  C["Kernel: smp_init<br/>on the primary CPU<br/>MMU on"]
  subgraph G0["Trusted SRAM"]
    direction TB
    R0["BL31: PSCI<br/>at EL3"]
  end
  subgraph G1["Other CPUs"]
    direction TB
    R1["Next CPU<br/>starts at secondary_entry"]
  end
  C -- "SMC: CPU_ON" --> R0
  C -- "BL31 releases" --> R1
  classDef code fill:#4F81BD,stroke:#2f5f99,color:#ffffff
  classDef res fill:#4BACC6,stroke:#3a8fa6,color:#ffffff
  class C code
  class R0,R1 res
  style G0 fill:#f8fafc,stroke:#94a3b8,color:#334155
  style G1 fill:#f8fafc,stroke:#94a3b8,color:#334155
```

- During `smp_init()` (see [../kernel-init.md](../kernel-init.md)), the kernel starts each secondary CPU with the method the device tree or ACPI gives: a PSCI `CPU_ON` call to the firmware, or a write to the spin-table release address.
- Each secondary CPU enters at `secondary_entry` in `head.S`, sets up its exception level and MMU the same way, and continues in `secondary_start_kernel()`.

## Observing it on a running system

| Command                                             | What it shows                                                      |
| --------------------------------------------------- | ------------------------------------------------------------------ |
| `dmesg \| grep -i 'Booted secondary\|CPU features'` | Secondary CPUs coming up, and the CPU features the kernel detected |
| `dmesg \| grep -i 'CPU: All CPU(s) started at'`     | The exception level the CPUs were started at (EL1 or EL2)          |
| `dmesg \| grep -i psci`                             | The PSCI version and functions reported by the firmware            |
| `ls /sys/firmware/devicetree/base`                  | The device tree, when the system booted with one                   |
| `ls /sys/firmware/acpi/tables`                      | The ACPI tables, when the system booted with ACPI                  |
| `ls /sys/firmware/efi`                              | Exists only when the system booted through UEFI                    |

## References

- The Linux kernel, [Booting AArch64 Linux](https://docs.kernel.org/arch/arm64/booting.html)
- The Linux kernel, [The EFI Boot Stub](https://docs.kernel.org/admin-guide/efi-stub.html)
- Trusted Firmware-A, [Firmware Design](https://tf-a.docs.trustedfirmware.org/en/latest/design/firmware-design.html)
- AWS, [Instance launch behavior with Amazon EC2 boot modes](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ami-boot.html) (Graviton instance types boot with UEFI by default)
- Arm, [Power State Coordination Interface (PSCI)](https://developer.arm.com/documentation/den0022/latest/)
- The Linux kernel source: [arch/arm64/kernel/head.S](https://github.com/torvalds/linux/blob/master/arch/arm64/kernel/head.S), [arch/arm64/kernel/pi/kaslr_early.c](https://github.com/torvalds/linux/blob/master/arch/arm64/kernel/pi/kaslr_early.c), [drivers/firmware/efi/libstub/fdt.c](https://github.com/torvalds/linux/blob/master/drivers/firmware/efi/libstub/fdt.c)

---

← [hardware.md](hardware.md) | → [../kernel-init.md](../kernel-init.md) | [../README.md](../README.md)
