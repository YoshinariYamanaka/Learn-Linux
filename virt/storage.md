# Storage

The Storage column of the [generation table in README.md](README.md#each-component-is-chosen-separately), row by row, with what Xen/EC2 and KVM use for each cell.
| Generation | Storage | On Xen / EC2 | On KVM |
| ----------------------------------------- | ------- | ---------------------------------------------------- | -------------------------------------------------------------- |
| Fully emulated (early VMware) | SW | emulated IDE disk (QEMU in dom0, used only at boot) | emulated IDE disk (QEMU) |
| Xen PV, Xen HVM 3.0, Xen PV-HVM, Xen 2013 | PV | blkfront in the guest, blkback in dom0 | virtio-blk in the guest, QEMU on the host |
| Xen 2017 (c4, i3) | HW | NVMe (i3 instance store: SR-IOV) | an NVMe device or VF, handed to the guest by QEMU through VFIO |
| Nitro (c5, m5) | HW | NVMe from the Nitro card, for EBS and instance store | Nitro is KVM-based, with no QEMU |
The pattern is the same as in [network.md](network.md). The differences are the device type and what sits behind it.

## SW: an emulated disk controller

![Emulated disk controller](img/stor-sw.svg)

- The guest uses an ordinary driver for a real disk controller model, such as IDE. It cannot tell that the disk is fake.
- Every time the driver touches the controller's registers, the access traps into the hypervisor, and a device model such as QEMU does what the real controller would do. One disk request takes several traps. As with the NIC, the device model runs in dom0 on Xen and as a host process on KVM.
- On Xen HVM, the emulated disk is still used at boot, because the BIOS and the boot loader only know real hardware. Once the Linux kernel loads blkfront, it unplugs the emulated disk and switches to PV.

## PV: blkfront and blkback (Xen), virtio-blk (KVM)

![blkfront and blkback](img/stor-pv.svg)

- The guest runs blkfront, a driver made for Xen. Its partner, blkback, runs in dom0, which owns the real disk driver.
- Requests go through a shared ring, just as with netfront and netback. The data pages are granted to dom0, so blkback can read or write them without copying through Xen. An event channel tells the other side there is work.
- The guest sees the disks as `/dev/xvda`, `/dev/xvdb`, and so on. On EC2, a device you attach as `/dev/sdf` usually appears as `/dev/xvdf`, and Amazon Linux adds a `/dev/sdf` symlink.
- Every request still goes through dom0's CPU.
- KVM's equivalent is virtio-blk, with disks named `/dev/vda`. As with virtio-net, its backend runs on the host in QEMU instead of in dom0.

## HW: NVMe, and VFIO on KVM

![NVMe](img/stor-hw.svg)

- The guest uses the standard Linux `nvme` driver. It puts commands in submission queues in its own memory, and the controller moves the data by DMA. The IOMMU limits each controller to its own VM's memory, as with SR-IOV NICs.
- The hypervisor, and dom0 on Xen, only set the device up. Requests do not pass through them. On KVM, QEMU can hand an NVMe device to the guest the same way through VFIO.
- Gregg dates the change to c4 (2015) for EBS and to i3 (2017) for instance storage, where the local SSDs appeared as NVMe through SR-IOV.
- On Nitro, every volume is an NVMe device, and AWS documents that EBS uses SR-IOV to provide these attachments. The Nitro Card for EBS presents a remote EBS volume as an NVMe device, and the Nitro Card for Local NVMe Storage provides instance store volumes (AWS Nitro System whitepaper).
- Each NVMe queue has its own MSI-X interrupt. See [interrupts-timers.md](interrupts-timers.md).

## Observing it from a Linux guest

| Command                                           | PV (blkfront)          | HW (NVMe on Nitro)                                                                                                                                                                             |
| ------------------------------------------------- | ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `lsblk`                                           | `xvda`, `xvdf`, ...    | `nvme0n1`, `nvme1n1`, ... The numbering follows discovery order, not the attach name                                                                                                           |
| `cat /sys/block/nvme0n1/device/model`             | -                      | `Amazon Elastic Block Store` or `Amazon EC2 NVMe Instance Storage`                                                                                                                             |
| `lsblk -o +SERIAL`                                | -                      | For EBS, the serial number is the volume ID without the dash (`vol0123...`)                                                                                                                    |
| `sudo nvme id-ctrl -V /dev/nvme0n1`               | -                      | Also shows `mn : Amazon Elastic Block Store` and, in the vendor-specific data, the attach name (`sda`, `/dev/sdf`)                                                                             |
| `sudo ebsnvme-id /dev/nvme0n1` (Amazon Linux)     | -                      | The volume ID and the attach name. Amazon Linux also links `/dev/sdf` to the right `nvme` device                                                                                               |
| `grep nvme /proc/interrupts`                      | -                      | `nvme0q0` (admin queue) and `nvme0q1`, `nvme0q2`, ... (one per I/O queue)                                                                                                                      |
| `cat /sys/module/nvme_core/parameters/io_timeout` | -                      | The NVMe I/O timeout. Default 30 seconds; AWS recommends the highest possible value (4294967295 on current kernels) so a slow EBS volume does not fail I/O early. Amazon Linux already sets it |
| `ls /sys/bus/xen/devices/`                        | `vbd-51712` and others | The directory does not exist on Nitro                                                                                                                                                          |

## References

- Xen Project, the blkif protocol header (`xen/include/public/io/blkif.h`)
- NVM Express Base Specification
- AWS, [Amazon EBS volumes and NVMe](https://docs.aws.amazon.com/ebs/latest/userguide/nvme-ebs-volumes.html), [Map Amazon EBS volumes to NVMe device names](https://docs.aws.amazon.com/ebs/latest/userguide/identify-nvme-ebs-device.html) and [NVMe I/O operation timeout](https://docs.aws.amazon.com/ebs/latest/userguide/timeout-nvme-ebs-volumes.html)
- AWS, [Device names on Linux instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/device_naming.html)
- AWS, [The components of the Nitro System](https://docs.aws.amazon.com/whitepapers/latest/security-design-of-aws-nitro-system/the-components-of-the-nitro-system.html) (The Security Design of the AWS Nitro System whitepaper)
- Brendan Gregg, [AWS EC2 Virtualization 2017: Introducing Nitro](https://www.brendangregg.com/blog/2017-11-29/aws-ec2-virtualization-2017.html)
- Amer Ather, [3 Million Storage IOPS on AWS Cloud Instance](http://techblog.cloudperf.net/2017/04/3-million-storage-iops-on-aws-cloud.html)

---

← [network.md](network.md) | → [interrupts-timers.md](interrupts-timers.md)
