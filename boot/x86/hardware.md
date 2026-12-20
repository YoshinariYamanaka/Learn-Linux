# Hardware Boot on x86

How an x86 PC or server goes from power-on to the bootloader. The Arm counterpart is [../arm/hardware.md](../arm/hardware.md). The kernel's part starts in [kernel.md](kernel.md).

## Sources and scope

- The reset state and the multiprocessor startup come from the Intel® 64 and IA-32 Architectures Software Developer's Manual.
- The firmware phases follow the UEFI Platform Initialization (PI) architecture, as described in the [EDK II documentation](https://tianocore-docs.github.io/edk2-BuildSpecification/release-1.28/2_design_discussion/23_boot_sequence.html). The [coreboot documentation](https://doc.coreboot.org/getting_started/architecture.html) is used where it explains a step more concretely.
- The exact work in each phase depends on the vendor, and much firmware is closed source. This page describes the common shape.

## Overview

| Step                  | Runs on                                               | Working memory          | What it does                                                                            |
| --------------------- | ----------------------------------------------------- | ----------------------- | --------------------------------------------------------------------------------------- |
| 0. Security processor | a separate core: AMD's PSP on the CPU die, Intel's CSME in the PCH | its own memory          | Starts before the x86 cores. On recent AMD CPUs it also initializes DRAM                |
| 1. Reset vector       | the bootstrap processor (BSP), real mode              | none                    | Jump from `0xFFFFFFF0` into the firmware in flash                                       |
| 2. SEC                | BSP                                                   | CPU cache used as RAM   | Create temporary memory, load microcode, switch to protected mode                       |
| 3. PEI                | BSP                                                   | cache-as-RAM, then DRAM | Initialize DRAM and describe it for the next phase                                      |
| 4. DXE                | BSP, then all cores                                   | DRAM                    | Initialize PCI and on-chip devices, start the other cores, build ACPI and SMBIOS tables |
| 5. BDS                | BSP                                                   | DRAM                    | Initialize consoles, pick a boot device, load the bootloader                            |

### Hardware structure

```mermaid
flowchart TB
  subgraph PKG["CPU package"]
    direction TB
    BSP["Core 0 (BSP)"] --- C0["Cache"]
    AP1["Core 1 (AP)"] --- C1["Cache"]
    AP2["Core 2 (AP)"] --- C2["Cache"]
    C0 --- UNC["Interconnect<br/>Intel: ring or mesh<br/>AMD: Infinity Fabric"]
    C1 --- UNC
    C2 --- UNC
    UNC --- IMC["Memory controller"]
    UNC --- RC["PCIe root complex"]
    UNC --- APIC["Interrupt controllers (APIC)"]
  end
  IMC --- MEM1["DRAM"]
  IMC --- MEM2["DRAM"]
  RC --- NVME["NVMe"]
  RC --- NET["Net"]
  RC --- GPU["GPU"]
  subgraph PLAT["Intel: PCH chip / AMD: in the package"]
    direction TB
    SP["Security processor<br/>Intel CSME / AMD PSP"]
    PCH["I/O controllers and SPI<br/>Intel PCH / AMD FCH"]
  end
  UNC --- PCH
  SP --- PCH
  PCH --- SPI["SPI flash (firmware)"]
  style BSP fill:#4F81BD,color:#ffffff
  style SP fill:#4F81BD,color:#ffffff
  style UNC fill:#4F81BD,color:#ffffff
  style PCH fill:#4F81BD,color:#ffffff
  style SPI fill:#4F81BD,color:#ffffff
  style PLAT fill:#ffffff,stroke:#94a3b8,stroke-dasharray:5 4,color:#334155
```

### Boot steps

```mermaid
flowchart LR
  S0["Security processor"] --- S1["Reset vector"] --- S2["SEC"] --- S3["PEI"] --- S4["DXE"] --- S5["BDS"] --- S6["Bootloader"]
```

## 0. Before the x86 cores: the security processor

```mermaid
flowchart TB
  subgraph PKG["CPU package"]
    direction TB
    BSP["Core 0 (BSP)"] --- C0["Cache"]
    AP1["Core 1 (AP)"] --- C1["Cache"]
    AP2["Core 2 (AP)"] --- C2["Cache"]
    C0 --- UNC["Interconnect<br/>Intel: ring or mesh<br/>AMD: Infinity Fabric"]
    C1 --- UNC
    C2 --- UNC
    UNC --- IMC["Memory controller"]
    UNC --- RC["PCIe root complex"]
    UNC --- APIC["Interrupt controllers (APIC)"]
  end
  IMC --- MEM1["DRAM"]
  IMC --- MEM2["DRAM"]
  RC --- NVME["NVMe"]
  RC --- NET["Net"]
  RC --- GPU["GPU"]
  subgraph PLAT["Intel: PCH chip / AMD: in the package"]
    direction TB
    SP["Security processor<br/>Intel CSME / AMD PSP"]
    PCH["I/O controllers and SPI<br/>Intel PCH / AMD FCH"]
  end
  UNC --- PCH
  SP --- PCH
  PCH --- SPI["SPI flash (firmware)"]
  style BSP fill:#4F81BD,color:#ffffff
  style SP fill:#4BACC6,color:#ffffff
  style UNC fill:#4BACC6,color:#ffffff
  style PCH fill:#4BACC6,color:#ffffff
  style SPI fill:#4BACC6,color:#ffffff
  style PLAT fill:#ffffff,stroke:#94a3b8,stroke-dasharray:5 4,color:#334155
```

```mermaid
flowchart LR
  S0["Security processor"] --- S1["Reset vector"] --- S2["SEC"] --- S3["PEI"] --- S4["DXE"] --- S5["BDS"] --- S6["Bootloader"]
  style S0 fill:#4BACC6,color:#ffffff
```

- Modern x86 systems contain a small separate processor that starts first: the PSP (Platform Security Processor, an Arm core) on AMD, on the CPU's own die, and the CSME (Converged Security and Management Engine) on Intel, in the PCH (Platform Controller Hub), the chipset beside the CPU ([coreboot: PSP integration](https://github.com/coreboot/coreboot/blob/master/Documentation/soc/amd/psp_integration.md); [Intel CSME Security White Paper](https://www.intel.com/content/dam/www/public/us/en/security-advisory/documents/intel-csme-security-white-paper.pdf)). The I/O controllers that sit in Intel's PCH, including the one for the SPI flash, are on AMD the FCH, a southbridge inside the CPU package ([AMD Family 17h in coreboot](https://doc.coreboot.org/soc/amd/family17h.html)). That is why the diagram draws them in one dashed box, whose place differs between the two. It plays the role of the small CPU in [../arm/hardware.md](../arm/hardware.md).
- On AMD CPUs since the Zen generation (family 17h), the PSP runs its boot ROM, verifies and runs firmware from flash, initializes DRAM, decompresses the x86 firmware into DRAM, and only then releases the x86 cores from reset. These systems have DRAM before the first x86 instruction runs, so they do not need cache-as-RAM. See [AMD Family 17h in coreboot](https://doc.coreboot.org/soc/amd/family17h.html).
- On other systems, DRAM is still off when the x86 cores start, and the steps below bring it up.

## 1. Power-on and the reset vector

```mermaid
flowchart TB
  subgraph PKG["CPU package"]
    direction TB
    BSP["Core 0 (BSP)"] --- C0["Cache"]
    AP1["Core 1 (AP)"] --- C1["Cache"]
    AP2["Core 2 (AP)"] --- C2["Cache"]
    C0 --- UNC["Interconnect<br/>Intel: ring or mesh<br/>AMD: Infinity Fabric"]
    C1 --- UNC
    C2 --- UNC
    UNC --- IMC["Memory controller"]
    UNC --- RC["PCIe root complex"]
    UNC --- APIC["Interrupt controllers (APIC)"]
  end
  IMC --- MEM1["DRAM"]
  IMC --- MEM2["DRAM"]
  RC --- NVME["NVMe"]
  RC --- NET["Net"]
  RC --- GPU["GPU"]
  subgraph PLAT["Intel: PCH chip / AMD: in the package"]
    direction TB
    SP["Security processor<br/>Intel CSME / AMD PSP"]
    PCH["I/O controllers and SPI<br/>Intel PCH / AMD FCH"]
  end
  UNC --- PCH
  SP --- PCH
  PCH --- SPI["SPI flash (firmware)"]
  style SP fill:#4BACC6,color:#ffffff
  style UNC fill:#4BACC6,color:#ffffff
  style PCH fill:#4BACC6,color:#ffffff
  style SPI fill:#4BACC6,color:#ffffff
  style BSP fill:#4BACC6,color:#ffffff
  style PLAT fill:#ffffff,stroke:#94a3b8,stroke-dasharray:5 4,color:#334155
```

```mermaid
flowchart LR
  S0["Security processor"] --- S1["Reset vector"] --- S2["SEC"] --- S3["PEI"] --- S4["DXE"] --- S5["BDS"] --- S6["Bootloader"]
  style S0 fill:#4BACC6,color:#ffffff
  style S1 fill:#4BACC6,color:#ffffff
```

- When the power supply is stable, it signals "power good" and the chip releases the CPU from reset.
- One core becomes the bootstrap processor (BSP) and runs the firmware. The other cores, the application processors (APs), wait until the BSP starts them later.
- The BSP starts in real mode, the 16-bit mode inherited from the 8086. Normally real mode reaches only the first 1 MB, but at reset the hidden base of the `cs` register is `0xFFFF0000` and `ip` is `0xFFF0`, so the first instruction is fetched from `0xFFFFFFF0`, the reset vector, 16 bytes below 4 GB.
- The chipset maps the top of the 4 GB address space to the SPI flash that holds the firmware. The instruction at the reset vector is a jump to the firmware's entry code.
- On AMD since Zen, the firmware is already in DRAM, put there by the PSP (section 0): the PSP points the reset vector into DRAM before it releases the core, which then behaves as if it had started at `0xFFFFFFF0` ([AMD Family 17h in coreboot](https://doc.coreboot.org/soc/amd/family17h.html), "Picasso Reset Vector and First Instructions").

## 2. SEC: temporary memory

```mermaid
flowchart TB
  subgraph PKG["CPU package"]
    direction TB
    BSP["Core 0 (BSP)"] --- C0["Cache"]
    AP1["Core 1 (AP)"] --- C1["Cache"]
    AP2["Core 2 (AP)"] --- C2["Cache"]
    C0 --- UNC["Interconnect<br/>Intel: ring or mesh<br/>AMD: Infinity Fabric"]
    C1 --- UNC
    C2 --- UNC
    UNC --- IMC["Memory controller"]
    UNC --- RC["PCIe root complex"]
    UNC --- APIC["Interrupt controllers (APIC)"]
  end
  IMC --- MEM1["DRAM"]
  IMC --- MEM2["DRAM"]
  RC --- NVME["NVMe"]
  RC --- NET["Net"]
  RC --- GPU["GPU"]
  subgraph PLAT["Intel: PCH chip / AMD: in the package"]
    direction TB
    SP["Security processor<br/>Intel CSME / AMD PSP"]
    PCH["I/O controllers and SPI<br/>Intel PCH / AMD FCH"]
  end
  UNC --- PCH
  SP --- PCH
  PCH --- SPI["SPI flash (firmware)"]
  style SP fill:#4BACC6,color:#ffffff
  style UNC fill:#4BACC6,color:#ffffff
  style PCH fill:#4BACC6,color:#ffffff
  style SPI fill:#4BACC6,color:#ffffff
  style BSP fill:#4BACC6,color:#ffffff
  style C0 fill:#4BACC6,color:#ffffff
  style PLAT fill:#ffffff,stroke:#94a3b8,stroke-dasharray:5 4,color:#334155
```

```mermaid
flowchart LR
  S0["Security processor"] --- S1["Reset vector"] --- S2["SEC"] --- S3["PEI"] --- S4["DXE"] --- S5["BDS"] --- S6["Bootloader"]
  style S0 fill:#4BACC6,color:#ffffff
  style S1 fill:#4BACC6,color:#ffffff
  style S2 fill:#4BACC6,color:#ffffff
```

- The Security (SEC) phase handles every restart, creates temporary memory, acts as the root of trust, and hands information to the next phase. It is written partly in assembly.
- With no DRAM yet, the firmware uses the CPU cache as memory, called cache-as-RAM (CAR) or no-eviction mode. It is turned on with vendor-specific settings, and gives C code a stack and a heap.
- The same early code loads CPU microcode updates, sets up a timer, and switches from 16-bit real mode to 32-bit protected mode.
- On Intel platforms that use Intel's Firmware Support Package (FSP), the part called FSP-T sets up this temporary memory.

## 3. PEI: memory initialization

```mermaid
flowchart TB
  subgraph PKG["CPU package"]
    direction TB
    BSP["Core 0 (BSP)"] --- C0["Cache"]
    AP1["Core 1 (AP)"] --- C1["Cache"]
    AP2["Core 2 (AP)"] --- C2["Cache"]
    C0 --- UNC["Interconnect<br/>Intel: ring or mesh<br/>AMD: Infinity Fabric"]
    C1 --- UNC
    C2 --- UNC
    UNC --- IMC["Memory controller"]
    UNC --- RC["PCIe root complex"]
    UNC --- APIC["Interrupt controllers (APIC)"]
  end
  IMC --- MEM1["DRAM"]
  IMC --- MEM2["DRAM"]
  RC --- NVME["NVMe"]
  RC --- NET["Net"]
  RC --- GPU["GPU"]
  subgraph PLAT["Intel: PCH chip / AMD: in the package"]
    direction TB
    SP["Security processor<br/>Intel CSME / AMD PSP"]
    PCH["I/O controllers and SPI<br/>Intel PCH / AMD FCH"]
  end
  UNC --- PCH
  SP --- PCH
  PCH --- SPI["SPI flash (firmware)"]
  style SP fill:#4BACC6,color:#ffffff
  style UNC fill:#4BACC6,color:#ffffff
  style PCH fill:#4BACC6,color:#ffffff
  style SPI fill:#4BACC6,color:#ffffff
  style BSP fill:#4BACC6,color:#ffffff
  style C0 fill:#4BACC6,color:#ffffff
  style IMC fill:#4BACC6,color:#ffffff
  style MEM1 fill:#4BACC6,color:#ffffff
  style MEM2 fill:#4BACC6,color:#ffffff
  style PLAT fill:#ffffff,stroke:#94a3b8,stroke-dasharray:5 4,color:#334155
```

```mermaid
flowchart LR
  S0["Security processor"] --- S1["Reset vector"] --- S2["SEC"] --- S3["PEI"] --- S4["DXE"] --- S5["BDS"] --- S6["Bootloader"]
  style S0 fill:#4BACC6,color:#ffffff
  style S1 fill:#4BACC6,color:#ffffff
  style S2 fill:#4BACC6,color:#ffffff
  style S3 fill:#4BACC6,color:#ffffff
```

- The Pre-EFI Initialization (PEI) phase still runs from cache-as-RAM. Its modules (PEIMs) initialize permanent memory, that is, DRAM, including the timing training that DRAM needs.
- It records the memory map and the location of the rest of the firmware in data structures called Hand-Off Blocks (HOBs), and passes them to the next phase.
- On Intel FSP platforms, FSP-M does the memory initialization. In coreboot, this work is done by the stage called romstage.
- Once DRAM works, cache-as-RAM is torn down and the firmware runs from DRAM.

## 4. DXE: device initialization

```mermaid
flowchart TB
  subgraph PKG["CPU package"]
    direction TB
    BSP["Core 0 (BSP)"] --- C0["Cache"]
    AP1["Core 1 (AP)"] --- C1["Cache"]
    AP2["Core 2 (AP)"] --- C2["Cache"]
    C0 --- UNC["Interconnect<br/>Intel: ring or mesh<br/>AMD: Infinity Fabric"]
    C1 --- UNC
    C2 --- UNC
    UNC --- IMC["Memory controller"]
    UNC --- RC["PCIe root complex"]
    UNC --- APIC["Interrupt controllers (APIC)"]
  end
  IMC --- MEM1["DRAM"]
  IMC --- MEM2["DRAM"]
  RC --- NVME["NVMe"]
  RC --- NET["Net"]
  RC --- GPU["GPU"]
  subgraph PLAT["Intel: PCH chip / AMD: in the package"]
    direction TB
    SP["Security processor<br/>Intel CSME / AMD PSP"]
    PCH["I/O controllers and SPI<br/>Intel PCH / AMD FCH"]
  end
  UNC --- PCH
  SP --- PCH
  PCH --- SPI["SPI flash (firmware)"]
  style SP fill:#4BACC6,color:#ffffff
  style UNC fill:#4BACC6,color:#ffffff
  style PCH fill:#4BACC6,color:#ffffff
  style SPI fill:#4BACC6,color:#ffffff
  style BSP fill:#4BACC6,color:#ffffff
  style C0 fill:#4BACC6,color:#ffffff
  style IMC fill:#4BACC6,color:#ffffff
  style MEM1 fill:#4BACC6,color:#ffffff
  style MEM2 fill:#4BACC6,color:#ffffff
  style RC fill:#4BACC6,color:#ffffff
  style NVME fill:#4BACC6,color:#ffffff
  style NET fill:#4BACC6,color:#ffffff
  style GPU fill:#4BACC6,color:#ffffff
  style APIC fill:#4BACC6,color:#ffffff
  style AP1 fill:#4BACC6,color:#ffffff
  style AP2 fill:#4BACC6,color:#ffffff
  style C1 fill:#4BACC6,color:#ffffff
  style C2 fill:#4BACC6,color:#ffffff
  style PLAT fill:#ffffff,stroke:#94a3b8,stroke-dasharray:5 4,color:#334155
```

```mermaid
flowchart LR
  S0["Security processor"] --- S1["Reset vector"] --- S2["SEC"] --- S3["PEI"] --- S4["DXE"] --- S5["BDS"] --- S6["Bootloader"]
  style S0 fill:#4BACC6,color:#ffffff
  style S1 fill:#4BACC6,color:#ffffff
  style S2 fill:#4BACC6,color:#ffffff
  style S3 fill:#4BACC6,color:#ffffff
  style S4 fill:#4BACC6,color:#ffffff
```

- The Driver Execution Environment (DXE) phase loads and runs firmware drivers.
- It enumerates PCI devices, initializes on-chip devices and, optionally, graphics, and sets up System Management Mode (SMM).
- It starts the other cores (APs) when needed, through the MP Services protocol. The BSP wakes them with inter-processor interrupts (INIT, then Startup IPIs).
- It builds the tables that tell the OS about the hardware: ACPI tables and SMBIOS tables.
- It locks down what must not change after boot, such as write protection of the flash and security registers.
- On Intel FSP platforms, FSP-S does the silicon part of this. In coreboot, this is the stage called ramstage.

## 5. BDS: choosing what to boot

```mermaid
flowchart TB
  subgraph PKG["CPU package"]
    direction TB
    BSP["Core 0 (BSP)"] --- C0["Cache"]
    AP1["Core 1 (AP)"] --- C1["Cache"]
    AP2["Core 2 (AP)"] --- C2["Cache"]
    C0 --- UNC["Interconnect<br/>Intel: ring or mesh<br/>AMD: Infinity Fabric"]
    C1 --- UNC
    C2 --- UNC
    UNC --- IMC["Memory controller"]
    UNC --- RC["PCIe root complex"]
    UNC --- APIC["Interrupt controllers (APIC)"]
  end
  IMC --- MEM1["DRAM"]
  IMC --- MEM2["DRAM"]
  RC --- NVME["NVMe"]
  RC --- NET["Net"]
  RC --- GPU["GPU"]
  subgraph PLAT["Intel: PCH chip / AMD: in the package"]
    direction TB
    SP["Security processor<br/>Intel CSME / AMD PSP"]
    PCH["I/O controllers and SPI<br/>Intel PCH / AMD FCH"]
  end
  UNC --- PCH
  SP --- PCH
  PCH --- SPI["SPI flash (firmware)"]
  style SP fill:#4BACC6,color:#ffffff
  style UNC fill:#4BACC6,color:#ffffff
  style PCH fill:#4BACC6,color:#ffffff
  style SPI fill:#4BACC6,color:#ffffff
  style BSP fill:#4BACC6,color:#ffffff
  style C0 fill:#4BACC6,color:#ffffff
  style IMC fill:#4BACC6,color:#ffffff
  style MEM1 fill:#4BACC6,color:#ffffff
  style MEM2 fill:#4BACC6,color:#ffffff
  style RC fill:#4BACC6,color:#ffffff
  style NVME fill:#4BACC6,color:#ffffff
  style NET fill:#4BACC6,color:#ffffff
  style GPU fill:#4BACC6,color:#ffffff
  style APIC fill:#4BACC6,color:#ffffff
  style AP1 fill:#4BACC6,color:#ffffff
  style AP2 fill:#4BACC6,color:#ffffff
  style C1 fill:#4BACC6,color:#ffffff
  style C2 fill:#4BACC6,color:#ffffff
  style PLAT fill:#ffffff,stroke:#94a3b8,stroke-dasharray:5 4,color:#334155
```

```mermaid
flowchart LR
  S0["Security processor"] --- S1["Reset vector"] --- S2["SEC"] --- S3["PEI"] --- S4["DXE"] --- S5["BDS"] --- S6["Bootloader"]
  style S0 fill:#4BACC6,color:#ffffff
  style S1 fill:#4BACC6,color:#ffffff
  style S2 fill:#4BACC6,color:#ffffff
  style S3 fill:#4BACC6,color:#ffffff
  style S4 fill:#4BACC6,color:#ffffff
  style S5 fill:#4BACC6,color:#ffffff
```

- The Boot Device Selection (BDS) phase initializes the consoles, loads any remaining drivers, and tries the configured boot options in order.
- **UEFI boot**: the firmware loads an EFI application from the EFI System Partition (ESP), such as GRUB, systemd-boot, or the kernel itself through its EFI stub. The firmware keeps providing UEFI runtime services after the OS starts.
- **Legacy BIOS boot** (or UEFI's compatibility mode, CSM): the firmware reads the first 512-byte sector of the boot disk to `0x7C00` and jumps to it in real mode. It also answers BIOS calls such as `int 0x15`, function `0xE820`, which reports the memory map.
- The next step, the bootloader loading the kernel, is in [kernel.md](kernel.md).

## How this compares with Arm

| [../arm/hardware.md](../arm/hardware.md)                | x86                                                             |
| ------------------------------------------------------- | --------------------------------------------------------------- |
| Small CPU starts first                                  | AMD PSP or Intel CSME starts first                              |
| Internal RAM (on-chip SRAM) as the first working memory | CPU cache used as RAM (cache-as-RAM), or DRAM already up on AMD |
| BL2: DRAM initialization                                | PEI (FSP-M, coreboot romstage); done by the PSP on recent AMD   |
| BL3 and Bootloader: buses, devices, other cores         | DXE (FSP-S, coreboot ramstage)                                  |
| Bootloader loads the OS                                 | BDS loads a bootloader or the kernel's EFI stub                 |

In a virtual machine, the hypervisor provides virtual firmware, and the guest's boot starts from it. See the Boot column of the [virtualization table](../../virt/README.md).

## Observing it on a running system

| Command                                              | What it shows                                                                                            |
| ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ls /sys/firmware/efi`                               | Exists only when the system booted through UEFI                                                          |
| `sudo dmidecode -t bios`                             | The firmware vendor, version and date, from the SMBIOS tables                                            |
| `efibootmgr -v`                                      | The UEFI boot options and their order (UEFI systems only)                                                |
| `dmesg \| grep -i 'DMI:'`                            | The machine and firmware the kernel found in SMBIOS                                                      |
| `dmesg \| grep -A5 'BIOS-provided physical RAM map'` | The memory map the firmware reported                                                                     |
| `systemd-analyze`                                    | Time spent in the firmware and the bootloader, when the bootloader reports it (for example systemd-boot) |

## References

- Intel, [Intel® 64 and IA-32 Architectures Software Developer's Manuals](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) (processor reset state and multiprocessor initialization)
- TianoCore, [EDK II Build Specification, 2.3 Boot Sequence](https://tianocore-docs.github.io/edk2-BuildSpecification/release-1.28/2_design_discussion/23_boot_sequence.html)
- UEFI Forum, [UEFI and PI Specifications](https://uefi.org/specifications)
- coreboot, [coreboot architecture](https://doc.coreboot.org/getting_started/architecture.html) and [AMD Family 17h in coreboot](https://doc.coreboot.org/soc/amd/family17h.html)
- Intel, [Firmware Support Package External Architecture Specification v2.0](https://cdrdv2-public.intel.com/334423/fsp-architecture-spec-v2.pdf)

---

[../README.md](../README.md) | → [kernel.md](kernel.md)
