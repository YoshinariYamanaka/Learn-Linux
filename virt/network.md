# Network

The Network column of the [generation table in README.md](README.md#each-component-is-chosen-separately), row by row, with what Xen/EC2 and KVM use for each cell.
| Generation | Network | On Xen / EC2 | On KVM |
| -------------------------------- | ------- | ---------------------------------------------- | ------------------------------------------------------ |
| Fully emulated (early VMware) | SW | emulated NIC (QEMU in dom0, used only at boot) | emulated e1000 (QEMU) |
| Xen PV, Xen HVM 3.0, Xen PV-HVM | PV | netfront in the guest, netback in dom0 | virtio-net in the guest, QEMU or vhost-net on the host |
| Xen 2013 (c3), Xen 2017 (c4, i3) | HW | SR-IOV VF (ixgbevf, then ENA) | an SR-IOV VF, handed to the guest by QEMU through VFIO |
| Nitro (c5, m5) | HW | ENA from the Nitro card (SR-IOV) | Nitro is KVM-based, with no QEMU |
Each cell is explained below, from SW to HW.

## SW: an emulated NIC

![Emulated NIC](img/net-sw.svg)

- The guest uses an ordinary driver for a real NIC model, such as the Intel e1000. It cannot tell that the NIC is fake.
- Every time the driver touches the NIC's registers, the access traps into the hypervisor, and a device model such as QEMU does what the real card would do. Sending one packet takes several traps. The device model runs on the host side: as a process in dom0 on Xen, as a host process on KVM.
- Any guest OS works, but the CPU cost per packet is high.

## PV: netfront and netback (Xen), virtio-net (KVM)

![netfront and netback](img/net-pv.svg)

- The guest runs netfront, a driver made for Xen. Its partner, netback, runs in dom0, the privileged VM that owns the real NIC driver.
- They share memory pages, granted through Xen's grant tables and laid out as a ring of requests. A notification (event channel) tells the other side there is work. Packet data never passes through Xen itself.
- There is no emulation, but every packet still goes through dom0's CPU, so dom0 limits packets per second.
- Under Xen HVM and PV-HVM the CPU is HW but the network is still PV: the guest loads the same netfront driver. An HVM guest can also get an emulated NIC with the same MAC address, used until the PV driver loads (for example during OS installation).
- KVM's equivalent is virtio-net. The idea is the same (a shared ring and notifications), but the backend runs on the host in QEMU or in the host kernel (vhost-net), the role dom0 plays on Xen. It needs no grant tables, because the host can already read all of the guest's memory.

## HW: SR-IOV (enhanced networking), and VFIO on KVM

![SR-IOV](img/net-hw.svg)

- SR-IOV (Single Root I/O Virtualization) lets one physical NIC, the physical function (PF), present many lightweight virtual NICs, the virtual functions (VFs). Each VM gets a VF as its own PCI device.
- The guest driver hands packets to its VF, and the VF moves them to and from guest memory by DMA. The IOMMU (Intel VT-d) translates guest physical addresses to host physical ones, so a VF can reach only its own VM's memory.
- The hypervisor, and dom0 on Xen, only set the VF up. Packets do not pass through them.
- On KVM, SR-IOV and VFIO work together: SR-IOV makes the VFs in the NIC, and QEMU gives one of them to a guest through VFIO, the Linux mechanism for handing a PCI device to a VM.
- EC2 calls this enhanced networking. c3 (2013) used Intel 82599 VFs with the ixgbevf driver, up to 10 Gbps. ENA (Elastic Network Adapter) followed: up to 25 Gbps at first (Gregg), and up to 100 Gbps in the AWS enhanced networking documentation.
- On Nitro, the Nitro Card for VPC provides the ENA devices as SR-IOV virtual functions and handles the VPC's software-defined networking, including encryption of VPC traffic between supported instances (AWS Nitro System whitepaper).
- The VF signals the guest with MSI-X interrupts. Delivering them without a VM exit needs posted interrupts: see [interrupts-timers.md](interrupts-timers.md).

## Observing it from a Linux guest

| Command                             | PV (netfront)                                        | HW (ixgbevf / ENA)                                                                                                                       |
| ----------------------------------- | ---------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `ethtool -i eth0` (or `ens5`)       | `driver: vif`                                        | `driver: ixgbevf` or `driver: ena`                                                                                                       |
| `lspci`                             | No NIC listed: netfront sits on the Xen bus, not PCI | `Intel ... 82599 Virtual Function` or `Amazon.com, Inc. Elastic Network Adapter (ENA)`                                                   |
| `ls /sys/bus/xen/devices/`          | `vif-0`                                              | No `vif` entry. The directory does not exist on Nitro                                                                                    |
| `ip link`                           | Usually `eth0`                                       | `eth0` on Xen, `ens5` (or similar) on Nitro                                                                                              |
| `grep ens5 /proc/interrupts`        | -                                                    | One interrupt per queue (`ens5-Tx-Rx-0`, ...) plus `ena-mgmnt`                                                                           |
| `ethtool -S ens5 \| grep allowance` | -                                                    | ENA counters such as `bw_in_allowance_exceeded` and `pps_allowance_exceeded`: packets queued or dropped because the instance hit a limit |

## References

- Xen Project, [Xen networking](https://wiki.xenproject.org/wiki/Xen_Networking) and the netif protocol header (`xen/include/public/io/netif.h`)
- PCI-SIG, Single Root I/O Virtualization and Sharing Specification
- AWS, [Enhanced networking on Amazon EC2 instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/enhanced-networking.html)
- AWS, [Monitor network performance for ENA settings](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-network-performance-ena.html)
- AWS, [The components of the Nitro System](https://docs.aws.amazon.com/whitepapers/latest/security-design-of-aws-nitro-system/the-components-of-the-nitro-system.html) (The Security Design of the AWS Nitro System whitepaper)
- Brendan Gregg, [AWS EC2 Virtualization 2017: Introducing Nitro](https://www.brendangregg.com/blog/2017-11-29/aws-ec2-virtualization-2017.html)
- Amer Ather, [2 Million Packets Per Second on a Public Cloud Instance](http://techblog.cloudperf.net/2016/05/2-million-packets-per-second-on-public.html)

---

← [cpu.md](cpu.md) | → [storage.md](storage.md)
