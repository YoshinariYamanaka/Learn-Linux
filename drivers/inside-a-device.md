# Inside a Device

What a device such as a network card, an SSD or a hard disk is made of, and why it can move data by itself. How the addresses and the data then travel between the CPU, the device and RAM, including the IOMMU on the way, is the next page, [dma-flow.md](dma-flow.md).

## What every device has

A device is not just a box that stores data. It is a small computer of its own, attached to the main one.
![A device: registers, a controller, a DMA engine, an internal buffer and the medium, connected to the CPU and RAM](img/inside-a-device.svg)

- **Registers**: a few places at fixed addresses where the kernel writes commands and reads status. The kernel reaches them with ordinary load and store instructions (memory-mapped I/O). This is the only part of the device the CPU touches directly.
- **A controller**: the part that does the work. In most devices it is a small processor that runs the device's own program, its firmware.
- **A DMA engine**: the part that reads and writes RAM by itself, over the PCIe bus. On PCIe, a device may start its own memory reads and writes; this is called bus mastering, and a driver enables it when it sets the device up (`pci_set_master()`).
- **An internal buffer**: the device's own memory, where data waits between the medium and RAM.
- **The medium**: what the device is for: the network cable, the flash chips of an SSD, or the platters of a hard disk.
- **An interrupt**: the way the device tells the CPU that it has finished.
  The picture leaves out what is between the device and RAM inside the CPU chip; see [dma-flow.md](dma-flow.md).
  RAM is different: it is passive. It answers "read this address" and "write this at this address", and never starts anything itself. That is why, in the diagrams, every arrow from RAM is an answer to a read.
  In the pictures, thin gray arrows carry commands and addresses, thick blue arrows carry data, and dashed orange arrows are interrupts.

## A network card

![Inside a network card: DMA engine, packet buffer, MAC and PHY](img/nic.svg)

- The **PHY** (physical layer) turns bits into electrical or optical signals on the cable, and back.
- The **MAC** (media access control) builds and checks Ethernet frames: it adds and checks the frame's checksum, and drops frames not meant for this card.
- The **packet buffer** holds frames until they are moved to or from RAM.
- The **DMA engine** moves the packets to and from the buffers that the driver gave it, as in [dma-flow.md](dma-flow.md). A modern card has many queues, each with its own buffers and interrupt, so several CPUs can work at once.
- Cards can also take over work from the CPU, such as computing TCP and IP checksums or cutting large blocks of data into packets.

## An SSD (NVMe)

![Inside an NVMe SSD: a controller with the flash translation layer, a DRAM cache and flash chips on several channels](img/ssd.svg)

- The data is kept in **flash chips**, which keep it without power. The controller reaches several chips at the same time over separate channels, which is one reason an SSD is fast.
- Flash can only be written in pages and erased in much larger blocks, and wears out after many writes. The controller's firmware hides this behind a **flash translation layer (FTL)**: the kernel asks for a numbered block of the disk (a logical block address, LBA), and the FTL decides which flash page holds it. It also spreads writes over all chips (wear leveling) and cleans up erased blocks in the background (garbage collection).
- Many SSDs have a DRAM cache for the FTL's tables and for data.
- An NVMe SSD sits directly on PCIe, so its controller does the DMA itself.
  Reading 8 blocks into RAM:
  ![Reading 8 blocks from an NVMe SSD, step by step](img/nvme-read.svg)
- The command contains two kinds of address: where on the disk (blocks 100 to 107) and where in RAM (`0x8000`).
- The command itself is in RAM, in a queue that the driver and the controller share (the submission queue); the doorbell write only says that a new command is there. The answer comes back the same way, in the completion queue.
- An NVMe SSD has many queue pairs, typically one per CPU, each with its own interrupt.

## A hard disk (SATA)

![A SATA host controller and a hard disk with its controller, cache, head and platters](img/hdd.svg)

- The data is kept magnetically on **platters** that spin all the time. A **head** on a moving **arm** reads and writes one track at a time.
- To reach a block, the arm must move to the right track (seek) and wait until the block turns under the head (rotation). That takes milliseconds, against tens of microseconds for flash, which is why random reads are so much slower on a hard disk.
- The disk's own **controller** has firmware and a cache, and turns block numbers into a position on the platters.
- A SATA disk is not on PCIe. It is connected by a cable to a **SATA host controller** (AHCI), which is a PCIe device in the chipset or on a card. The host controller, not the disk, does the DMA to RAM.
  Reading 8 blocks into RAM:
  ![Reading 8 blocks from a SATA hard disk, step by step](img/sata-read.svg)

## Comparison

|                              | Network card                 | NVMe SSD                                      | SATA hard disk                                           |
| ---------------------------- | ---------------------------- | --------------------------------------------- | -------------------------------------------------------- |
| Medium                       | Network cable                | Flash chips                                   | Spinning platters                                        |
| Connected to the computer by | PCIe                         | PCIe                                          | A SATA cable to a host controller on PCIe                |
| Who does the DMA             | The card                     | The SSD's controller                          | The SATA host controller                                 |
| The kernel tells it          | Where the packet buffers are | Which blocks, and where in RAM                | Which blocks, and where in RAM                           |
| Slow part                    | The network                  | Little: flash answers in tens of microseconds | Moving the arm and waiting for the platter: milliseconds |

In a virtual machine, a disk that the hypervisor provides usually appears as one fo these same devices, most often an NVMe or a virtio disk, even when the data is kept on remote storage reached over the network. Linux drives it with the usual driver and cannot tell from the device alone where the data really is.

For example, on AWS: on an EC2 instance built on the Nitro system, an EBS volume appears as an NVMe device. The Nitro card that provides it behaves like an NVMe controller toward the instance, while the data is kept on remote storage reached over the network ([The components of the Nitro System](https://docs.aws.amazon.com/whitepapers/latest/security-design-of-aws-nitro-system/the-components-of-the-nitro-system.html)).

## References

- The Linux kernel, [How To Write Linux PCI Drivers](https://docs.kernel.org/PCI/pci.html) (`pci_set_master()` and bus mastering)
- The Linux kernel source: [drivers/nvme/host/pci.c](https://github.com/torvalds/linux/blob/master/drivers/nvme/host/pci.c) (the NVMe driver), [drivers/ata/ahci.c](https://github.com/torvalds/linux/blob/master/drivers/ata/ahci.c) (the AHCI SATA driver)
- NVM Express, [NVM Express Base Specification](https://nvmexpress.org/specifications/)
- AWS, [Amazon EBS volumes and NVMe](https://docs.aws.amazon.com/ebs/latest/userguide/nvme-ebs-volumes.html)

---

[dma-flow.md](dma-flow.md) | [qa.md](qa.md)
