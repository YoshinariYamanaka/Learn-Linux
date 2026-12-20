# Hardware Boot on Arm

## CPU Boot

### Hardware structure

```mermaid
flowchart TB
  subgraph CHIP["CPU chip"]
    direction TB
    CPU0["CPU0"] --- CA0["Cache"]
    CPU1["CPU1"] --- CA1["Cache"]
    CPU2["CPU2"] --- CA2["Cache"]
    GPU["GPU"] --- VMEM["Video memory"]
    CA0 --- CCI["CCI"]
    CA1 --- CCI
    CA2 --- CCI
    GPU --- CCI
    CCI --- MC["Memory controller"]
    CCI --- PX1["PCI-EX"]
    CCI --- PX2["PCI-EX"]
    CCI --- PX3["PCI-EX"]
    CCI --- LOW["Low-speed bus"]
    LOW --- IRQ["Interrupt controller"]
    LOW --- IRAM["Internal RAM"]
    LOW --- IROM["Internal ROM"]
    SCPU["Small CPU"]
    SCPU ~~~ IROM
  end
  MC ---- MEM1["Memory"]
  MC ---- MEM2["Memory"]
  PX1 ---- NVME["NVMe"]
  PX2 ---- NET["Net"]
  PX3 ---- EGPU["External GPU"]
  LOW ---- EROM["External ROM"]
  style CPU0 fill:#4F81BD,color:#ffffff
  style SCPU fill:#4F81BD,color:#ffffff
  style CCI fill:#4F81BD,color:#ffffff
  style LOW fill:#4F81BD,color:#ffffff
  style IRAM fill:#4F81BD,color:#ffffff
  style IROM fill:#4F81BD,color:#ffffff
  style IRQ fill:#4F81BD,color:#ffffff
```

### Boot steps

```mermaid
flowchart LR
  S1["SBL/IBL"] --- S2["BL1"] --- S3["BL2"] --- S4["BL3"] --- S5["Bootloader"] --- S6["OS boot"]
```

| SBL/IBL      | BL1          | BL2          | BL3                 | Bootloader                                                                                                  | OS boot |
| ------------ | ------------ | ------------ | ------------------- | ----------------------------------------------------------------------------------------------------------- | ------- |
| Internal ROM | External ROM | External ROM | External ROM        | Internal ROM                                                                                                |         |
| Internal RAM | Internal RAM | External RAM | External RAM        | External RAM                                                                                                |         |
| Small CPU    | Big CPU      | Big CPU      | Big CPU             | Big CPU                                                                                                     |         |
|              |              |              | Initialize each bus | Enable the cache / Enable multiple CPUs / Initialize each bus / Enable external storage / Enable interrupts |         |

### Notes

- A typical CPU system has the structure shown above.
- The same is basically true of Intel x86 (IA), ARM and MIPS.
- AWS systems naturally differ in the number of cores, the size of memory, the number of GPUs connected and so on, but they can be considered basically the same.

### Block diagram included for reference (BCM5871X Block Diagram)

- **Memory Controllers**: DDR3L / DDR4 with ECC / NAND/Local Bus (x16) / eMMC
- **Connectivity**: SATA3 / SATA3 / 4 Lanes PCIe Gen2 4 x1/2 x2/1 x4 / 4 Lanes PCIe Gen2 4x1, 1 x4 / USB3 / USB3 / USB2
- **CPU Subsystem**: Cortex A57 2 GHz × 4 (each core has 48K (I) / 32K (D) / NEON) / 2 MB L2 Shared Cache w/ ECC
- **System SRAM**: 1 MB SRAM
- **FlexSPARX**: Cortex-R7 700 MHz × 2 (each core has 256K program / 256K (Data)) / Crypto Accelerators / Counter/Policer / Lookup Engine
- **BroadSAFE Security**: Secure Boot / TrustZone / Tamper Protection / Secure Key Storage
- **NIC (25 Gbps)**: vNIC / TCP / FA2 parser
- **Ethernet**: 10G / 10G / 2.5G / 2.5G / RGMII
- **System**: JTAG / LDO / Integrated Switch Reg / Power Ctrl
- **Standard I/O**: SDIO / I²S/TDM / UART / BSC / SPI / GPIO / PWM / WDT

---

## Step 1, create the execution environment (SBL/IBL)

```mermaid
flowchart TB
  subgraph CHIP["CPU chip"]
    direction TB
    CPU0["CPU0"] --- CA0["Cache"]
    CPU1["CPU1"] --- CA1["Cache"]
    CPU2["CPU2"] --- CA2["Cache"]
    GPU["GPU"] --- VMEM["Video memory"]
    CA0 --- CCI["CCI"]
    CA1 --- CCI
    CA2 --- CCI
    GPU --- CCI
    CCI --- MC["Memory controller"]
    CCI --- PX1["PCI-EX"]
    CCI --- PX2["PCI-EX"]
    CCI --- PX3["PCI-EX"]
    CCI --- LOW["Low-speed bus"]
    LOW --- IRQ["Interrupt controller"]
    LOW --- IRAM["Internal RAM"]
    LOW --- IROM["Internal ROM"]
    SCPU["Small CPU"]
    SCPU ~~~ IROM
  end
  MC ---- MEM1["Memory"]
  MC ---- MEM2["Memory"]
  PX1 ---- NVME["NVMe"]
  PX2 ---- NET["Net"]
  PX3 ---- EGPU["External GPU"]
  LOW ---- EROM["External ROM"]
  style CPU0 fill:#4F81BD,color:#ffffff
  style SCPU fill:#4BACC6,color:#ffffff
  style CCI fill:#4BACC6,color:#ffffff
  style LOW fill:#4BACC6,color:#ffffff
  style IRAM fill:#4BACC6,color:#ffffff
  style IROM fill:#4BACC6,color:#ffffff
  style IRQ fill:#4BACC6,color:#ffffff
```

```mermaid
flowchart LR
  S1["SBL/IBL"] --- S2["BL1"] --- S3["BL2"] --- S4["BL3"] --- S5["Bootloader"] --- S6["OS boot"]
  style S1 fill:#4BACC6,color:#ffffff
```

- First, the hardware waits for power and clocks to stabilize, and then the hardware reset is released.
- At this point, only the NMI (non-maskable interrupt), the internal ROM and the Small CPU are active.
- The Small CPU runs the program stored in the internal ROM, which initializes the internal RAM and the external ROM and creates an environment where programs can run. The address of the first program is fixed (the interrupt vector), and it holds a jump instruction to the start address of the boot code. External memory cannot be used yet. The internal memory is not initialized at first and cannot be used, so there is no working memory, and this part of the code is written in assembly.
- On a 64-bit Arm core this start address is held in RVBAR (Reset Vector Base Address Register), whose value the chip designer fixes, usually at the boot ROM; small Cortex-M-class cores read it from the first entries of their vector table instead.
- The internal RAM is initialized.

---

## Step 2, initialize CPU0 (BL1)

```mermaid
flowchart TB
  subgraph CHIP["CPU chip"]
    direction TB
    CPU0["CPU0 (starts at RVBAR)"] --- CA0["Cache"]
    CPU1["CPU1"] --- CA1["Cache"]
    CPU2["CPU2"] --- CA2["Cache"]
    GPU["GPU"] --- VMEM["Video memory"]
    CA0 --- CCI["CCI"]
    CA1 --- CCI
    CA2 --- CCI
    GPU --- CCI
    CCI --- MC["Memory controller"]
    CCI --- PX1["PCI-EX"]
    CCI --- PX2["PCI-EX"]
    CCI --- PX3["PCI-EX"]
    CCI --- LOW["Low-speed bus"]
    LOW --- IRQ["Interrupt controller"]
    LOW --- IRAM["Internal RAM"]
    LOW --- IROM["Internal ROM"]
    SCPU["Small CPU"]
    SCPU ~~~ IROM
  end
  MC ---- MEM1["Memory"]
  MC ---- MEM2["Memory"]
  PX1 ---- NVME["NVMe"]
  PX2 ---- NET["Net"]
  PX3 ---- EGPU["External GPU"]
  LOW ---- EROM["External ROM"]
  style CPU0 fill:#4BACC6,color:#ffffff
  style SCPU fill:#4BACC6,color:#ffffff
  style CCI fill:#4BACC6,color:#ffffff
  style LOW fill:#4BACC6,color:#ffffff
  style IRAM fill:#4BACC6,color:#ffffff
  style IROM fill:#4BACC6,color:#ffffff
  style IRQ fill:#4BACC6,color:#ffffff
```

```mermaid
flowchart LR
  S1["SBL/IBL"] --- S2["BL1"] --- S3["BL2"] --- S4["BL3"] --- S5["Bootloader"] --- S6["OS boot"]
  style S1 fill:#4BACC6,color:#ffffff
  style S2 fill:#4BACC6,color:#ffffff
```

- In this step, the Small CPU initializes the main CPU0, a big core, and prepares it to run programs. The Small CPU is still the one running. The program runs from the internal ROM.
- SBL/IBL initialized the internal memory, so working memory is now available, though small (a few KB). From here on, programs written in a language such as C can run.
- Initializing CPU0 means setting the CPU's configuration and cleaning up the garbage left over from power-on. Interrupts are disabled at this stage.
- The cache is not initialized either, and since there is no MMU until the OS boots, the memory space is not enabled, so leaving the cache disabled causes no problem. Finally, the Small CPU releases CPU0 from reset, and CPU0 starts at the address in its RVBAR, where BL2 begins.

---

## Step 3, enable the main (external) memory (BL2)

```mermaid
flowchart TB
  subgraph CHIP["CPU chip"]
    direction TB
    CPU0["CPU0"] --- CA0["Cache"]
    CPU1["CPU1"] --- CA1["Cache"]
    CPU2["CPU2"] --- CA2["Cache"]
    GPU["GPU"] --- VMEM["Video memory"]
    CA0 --- CCI["CCI"]
    CA1 --- CCI
    CA2 --- CCI
    GPU --- CCI
    CCI --- MC["Memory controller"]
    CCI --- PX1["PCI-EX"]
    CCI --- PX2["PCI-EX"]
    CCI --- PX3["PCI-EX"]
    CCI --- LOW["Low-speed bus"]
    LOW --- IRQ["Interrupt controller"]
    LOW --- IRAM["Internal RAM"]
    LOW --- IROM["Internal ROM"]
    SCPU["Small CPU"]
    SCPU ~~~ IROM
  end
  MC ---- MEM1["Memory"]
  MC ---- MEM2["Memory"]
  PX1 ---- NVME["NVMe"]
  PX2 ---- NET["Net"]
  PX3 ---- EGPU["External GPU"]
  LOW ---- EROM["External ROM"]
  style CPU0 fill:#4BACC6,color:#ffffff
  style SCPU fill:#4BACC6,color:#ffffff
  style CCI fill:#4BACC6,color:#ffffff
  style LOW fill:#4BACC6,color:#ffffff
  style IRAM fill:#4BACC6,color:#ffffff
  style IROM fill:#4BACC6,color:#ffffff
  style IRQ fill:#4BACC6,color:#ffffff
  style MEM1 fill:#4BACC6,color:#ffffff
  style MEM2 fill:#4BACC6,color:#ffffff
  style MC fill:#4BACC6,color:#ffffff
```

```mermaid
flowchart LR
  S1["SBL/IBL"] --- S2["BL1"] --- S3["BL2"] --- S4["BL3"] --- S5["Bootloader"] --- S6["OS boot"]
  style S1 fill:#4BACC6,color:#ffffff
  style S2 fill:#4BACC6,color:#ffffff
  style S3 fill:#4BACC6,color:#ffffff
```

- From this stage, CPU0, the big core, starts for the first time. This program is also read from the external ROM and executed. Naturally, it is a single task at this stage.
- To make use of CPU0's processing power, the external memory is initialized first. The external memory is DRAM, which loses its contents after a certain time, so BL2 initializes it and enables the refresh function.
- Recent external memory is fast, so the hardware sets the timing automatically, and BL2 also runs the sequence for that. This takes several hundred milliseconds.
- Once the external memory is up, gigabytes of memory become available, and initialization effectively no longer has memory constraints. However, it is bound to the physical memory space rather than virtual memory, so there are limits.

---

## Step 4, enable the external interfaces (BL3)

```mermaid
flowchart TB
  subgraph CHIP["CPU chip"]
    direction TB
    CPU0["CPU0"] --- CA0["Cache"]
    CPU1["CPU1"] --- CA1["Cache"]
    CPU2["CPU2"] --- CA2["Cache"]
    GPU["GPU"] --- VMEM["Video memory"]
    CA0 --- CCI["CCI"]
    CA1 --- CCI
    CA2 --- CCI
    GPU --- CCI
    CCI --- MC["Memory controller"]
    CCI --- PX1["PCI-EX"]
    CCI --- PX2["PCI-EX"]
    CCI --- PX3["PCI-EX"]
    CCI --- LOW["Low-speed bus"]
    LOW --- IRQ["Interrupt controller"]
    LOW --- IRAM["Internal RAM"]
    LOW --- IROM["Internal ROM"]
    SCPU["Small CPU"]
    SCPU ~~~ IROM
  end
  MC ---- MEM1["Memory"]
  MC ---- MEM2["Memory"]
  PX1 ---- NVME["NVMe"]
  PX2 ---- NET["Net"]
  PX3 ---- EGPU["External GPU"]
  LOW ---- EROM["External ROM"]
  style CPU0 fill:#4BACC6,color:#ffffff
  style SCPU fill:#4BACC6,color:#ffffff
  style CCI fill:#4BACC6,color:#ffffff
  style LOW fill:#4BACC6,color:#ffffff
  style IRAM fill:#4BACC6,color:#ffffff
  style IROM fill:#4BACC6,color:#ffffff
  style IRQ fill:#4BACC6,color:#ffffff
  style MEM1 fill:#4BACC6,color:#ffffff
  style MEM2 fill:#4BACC6,color:#ffffff
  style PX1 fill:#4BACC6,color:#ffffff
  style PX2 fill:#4BACC6,color:#ffffff
  style PX3 fill:#4BACC6,color:#ffffff
  style MC fill:#4BACC6,color:#ffffff
```

```mermaid
flowchart LR
  S1["SBL/IBL"] --- S2["BL1"] --- S3["BL2"] --- S4["BL3"] --- S5["Bootloader"] --- S6["OS boot"]
  style S1 fill:#4BACC6,color:#ffffff
  style S2 fill:#4BACC6,color:#ffffff
  style S3 fill:#4BACC6,color:#ffffff
  style S4 fill:#4BACC6,color:#ffffff
```

- In this stage, the external interfaces used by the next stage, the Bootloader, are enabled.
- However, identifying, connecting and initializing the external devices actually attached to the system is not done here.
- The reason is that everything up to this point is the responsibility of the BSP (Board Support Package) provided by the CPU device maker. The code so far is basically provided by the semiconductor maker or the CPU core maker. From the next stage, the Bootloader, the CPU user has to provide it.
- On IA, everything up to this point is called firmware, and the details are generally not provided.

---

## Step 5, Bootloader

```mermaid
flowchart TB
  subgraph CHIP["CPU chip"]
    direction TB
    CPU0["CPU0"] --- CA0["Cache"]
    CPU1["CPU1"] --- CA1["Cache"]
    CPU2["CPU2"] --- CA2["Cache"]
    GPU["GPU"] --- VMEM["Video memory"]
    CA0 --- CCI["CCI"]
    CA1 --- CCI
    CA2 --- CCI
    GPU --- CCI
    CCI --- MC["Memory controller"]
    CCI --- PX1["PCI-EX"]
    CCI --- PX2["PCI-EX"]
    CCI --- PX3["PCI-EX"]
    CCI --- LOW["Low-speed bus"]
    LOW --- IRQ["Interrupt controller"]
    LOW --- IRAM["Internal RAM"]
    LOW --- IROM["Internal ROM"]
    SCPU["Small CPU"]
    SCPU ~~~ IROM
  end
  MC ---- MEM1["Memory"]
  MC ---- MEM2["Memory"]
  PX1 ---- NVME["NVMe"]
  PX2 ---- NET["Net"]
  PX3 ---- EGPU["External GPU"]
  LOW ---- EROM["External ROM"]
  style CPU0 fill:#4BACC6,color:#ffffff
  style CPU1 fill:#4BACC6,color:#ffffff
  style CPU2 fill:#4BACC6,color:#ffffff
  style CA0 fill:#4BACC6,color:#ffffff
  style CA1 fill:#4BACC6,color:#ffffff
  style CA2 fill:#4BACC6,color:#ffffff
  style SCPU fill:#4BACC6,color:#ffffff
  style CCI fill:#4BACC6,color:#ffffff
  style LOW fill:#4BACC6,color:#ffffff
  style IRAM fill:#4BACC6,color:#ffffff
  style IROM fill:#4BACC6,color:#ffffff
  style IRQ fill:#4BACC6,color:#ffffff
  style GPU fill:#4BACC6,color:#ffffff
  style VMEM fill:#4BACC6,color:#ffffff
  style MEM1 fill:#4BACC6,color:#ffffff
  style MEM2 fill:#4BACC6,color:#ffffff
  style PX1 fill:#4BACC6,color:#ffffff
  style PX2 fill:#4BACC6,color:#ffffff
  style PX3 fill:#4BACC6,color:#ffffff
  style NVME fill:#4BACC6,color:#ffffff
  style NET fill:#4BACC6,color:#ffffff
  style EGPU fill:#4BACC6,color:#ffffff
  style EROM fill:#4BACC6,color:#ffffff
  style MC fill:#4BACC6,color:#ffffff
```

```mermaid
flowchart LR
  S1["SBL/IBL"] --- S2["BL1"] --- S3["BL2"] --- S4["BL3"] --- S5["Bootloader (U-Boot / UEFI)"] --- S6["OS boot"]
  style S1 fill:#4BACC6,color:#ffffff
  style S2 fill:#4BACC6,color:#ffffff
  style S3 fill:#4BACC6,color:#ffffff
  style S4 fill:#4BACC6,color:#ffffff
  style S5 fill:#4BACC6,color:#ffffff
```

- At this stage, the initialization of the device hardware set up through BL3 is finished, and initialization of the external equipment begins. On IA, this part is called the BIOS. On Arm boards it is typically U-Boot, an open-source bootloader, or UEFI firmware such as EDK II. All the functions of the hardware are fully enabled here.
- First, the devices attached to the external interfaces, such as NVMe and network devices, are connected. This includes automatic timing adjustment and takes a few seconds. After initialization, the attached devices are identified and initialized so they can be used.
- From here, the interrupt functions other than the NMI are also initialized, to prepare for the OS to start.
- The GPU connection and the multi-CPU setup are also done at this stage, but since it still basically runs as a single task and no program dispatcher is running, they are basically held in the idle state.
- The cache is also often enabled at this stage. (Some CPUs do it as early as BL2, though.)

---

## Step 6, OS boot

```mermaid
flowchart TB
  subgraph CHIP["CPU chip"]
    direction TB
    CPU0["CPU0"] --- CA0["Cache"]
    CPU1["CPU1"] --- CA1["Cache"]
    CPU2["CPU2"] --- CA2["Cache"]
    GPU["GPU"] --- VMEM["Video memory"]
    CA0 --- CCI["CCI"]
    CA1 --- CCI
    CA2 --- CCI
    GPU --- CCI
    CCI --- MC["Memory controller"]
    CCI --- PX1["PCI-EX"]
    CCI --- PX2["PCI-EX"]
    CCI --- PX3["PCI-EX"]
    CCI --- LOW["Low-speed bus"]
    LOW --- IRQ["Interrupt controller"]
    LOW --- IRAM["Internal RAM"]
    LOW --- IROM["Internal ROM"]
    SCPU["Small CPU"]
    SCPU ~~~ IROM
  end
  MC ---- MEM1["Memory"]
  MC ---- MEM2["Memory"]
  PX1 ---- NVME["NVMe"]
  PX2 ---- NET["Net"]
  PX3 ---- EGPU["External GPU"]
  LOW ---- EROM["External ROM"]
  style CPU0 fill:#4BACC6,color:#ffffff
  style CPU1 fill:#4BACC6,color:#ffffff
  style CPU2 fill:#4BACC6,color:#ffffff
  style CA0 fill:#4BACC6,color:#ffffff
  style CA1 fill:#4BACC6,color:#ffffff
  style CA2 fill:#4BACC6,color:#ffffff
  style SCPU fill:#4BACC6,color:#ffffff
  style CCI fill:#4BACC6,color:#ffffff
  style LOW fill:#4BACC6,color:#ffffff
  style IRAM fill:#4BACC6,color:#ffffff
  style IROM fill:#4BACC6,color:#ffffff
  style IRQ fill:#4BACC6,color:#ffffff
  style GPU fill:#4BACC6,color:#ffffff
  style VMEM fill:#4BACC6,color:#ffffff
  style MEM1 fill:#4BACC6,color:#ffffff
  style MEM2 fill:#4BACC6,color:#ffffff
  style PX1 fill:#4BACC6,color:#ffffff
  style PX2 fill:#4BACC6,color:#ffffff
  style PX3 fill:#4BACC6,color:#ffffff
  style NVME fill:#4BACC6,color:#ffffff
  style NET fill:#4BACC6,color:#ffffff
  style EGPU fill:#4BACC6,color:#ffffff
  style EROM fill:#4BACC6,color:#ffffff
  style MC fill:#4BACC6,color:#ffffff
```

```mermaid
flowchart LR
  S1["SBL/IBL"] --- S2["BL1"] --- S3["BL2"] --- S4["BL3"] --- S5["Bootloader"] --- S6["OS boot"]
  style S1 fill:#4BACC6,color:#ffffff
  style S2 fill:#4BACC6,color:#ffffff
  style S3 fill:#4BACC6,color:#ffffff
  style S4 fill:#4BACC6,color:#ffffff
  style S5 fill:#4BACC6,color:#ffffff
```

- From OS boot onward, programs stored on external devices are loaded and run.
- The multiple CPUs and the GPU that were stopped in Step 5 are enabled after the initial setup of multitasking is complete.
  Multitasking cannot run without an interrupt function that uses a timer, so it is enabled at this stage.
- Also, the MMU is enabled, which frees programs from the limits of the physical memory size.
  In practice, paging is enabled, and together with task management, data in physical memory that is no longer used is stored on external storage such as NVMe or HDD, which removes the apparent limit on the memory space. However, if a task tries to process data larger than the real memory, paging happens within the task as well. Writing to and reading from external storage is overwhelmingly slower than memory, so execution slows down.
