# DMA with and without an IOMMU

How the kernel and a device, such as a network card, exchange a packet: sending (the device reads memory) and receiving (the device writes memory), first without an IOMMU and then with one.
Read [inside-a-device.md](inside-a-device.md) first: it explains what a device is made of and why it can move data by itself.

## Addresses and data

Two different things travel between the parts, and the diagrams draw them differently:

- **An address** says _where_: which place in RAM to read or write. It is small, one number. In the examples, the buffer is at the real (physical) address `0x8000`.
- **Data** is _what_ is read or written: the packet itself, often hundreds or thousands of bytes.
  In the pictures, thin gray arrows carry addresses and commands, thick blue arrows carry data, and dashed orange arrows are interrupts. In the step-by-step pictures, time runs from top to bottom, and each label also starts with "address:" or "data:".
  The kernel gives the device only an address, with a short write to one of the device's registers (memory-mapped I/O). It never copies the packet into the device. The device then uses the address to move the data to or from RAM by itself (DMA).

## Inside the CPU chip

The pictures below also show three parts of the CPU chip besides its cores:

- the **memory controller**, through which every read and write of RAM goes, from the cores and from devices alike
- the **PCIe root complex**, where the PCIe links to the devices end, and where a device's reads and writes enter the chip
- the **IOMMU**, if the system has one. It is not a separate device or card: it is part of the root complex, so every address a device uses for DMA passes it on the way to the memory controller

## Without an IOMMU

The kernel gives the device the real address, `0x8000`, and the device uses it as it is. Nothing checks which address the device uses.
![The CPU chip, RAM and a network card, without an IOMMU](img/dma-no-iommu.svg)

### Sending: the device reads memory

![Sending without an IOMMU, step by step](img/dma-send-no-iommu.svg)

### Receiving: the device writes memory

![Receiving without an IOMMU, step by step](img/dma-recv-no-iommu.svg)

## With an IOMMU

The kernel gives the device a made-up address, `0x1000`, and first tells the IOMMU that `0x1000` means `0x8000`. Every address the device uses goes through the IOMMU, which changes `0x1000` into `0x8000`. The IOMMU changes only the address; the data passes unchanged. An address that was not registered is blocked, so the device can reach only the buffers it was given.
![The CPU chip with an IOMMU in its PCIe root complex, RAM and a network card](img/dma-iommu.svg)

### Sending: the device reads memory

![Sending with an IOMMU, step by step](img/dma-send-iommu.svg)

### Receiving: the device writes memory

![Receiving with an IOMMU, step by step](img/dma-recv-iommu.svg)

## Simplified here

- "Tell the IOMMU" means that the kernel writes an entry into the IOMMU's page tables, which are in RAM. The IOMMU reads them when the device uses `0x1000`.
- A network card is told about many buffers at once, through a list in memory (a descriptor ring) that it also reads by DMA, instead of one register write per buffer.
- The addresses are examples. Real ones are larger, and a buffer usually covers at least one page (4 KB).

---

[inside-a-device.md](inside-a-device.md) | [qa.md](qa.md)
