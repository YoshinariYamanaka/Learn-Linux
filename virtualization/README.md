# Virtualization

Based on Brendan Gregg, [AWS EC2 Virtualization 2017: Introducing Nitro](https://www.brendangregg.com/blog/2017-11-29/aws-ec2-virtualization-2017.html).

## Three ways to virtualize a component

| Method                    | Label in Gregg's diagram     | Guest OS                  | Overhead (Gregg's article) |
| ------------------------- | ---------------------------- | ------------------------- | -------------------------- |
| Emulated in software (SW) | VS (Virtualized in software) | Unaware it is virtualized | 2x to 10x slower           |
| Para-virtualization (PV)  | P (Para-virtualization)      | Aware it is virtualized   | 10% to 50%                 |
| Hardware-assisted (HW)    | VH (Virtualized in Hardware) | Unaware it is virtualized | 0.1% to 1.5%               |

## Each component is chosen separately

The three methods are chosen separately for each component: CPU/memory, network, storage, interrupts/timers and boot. "PV" and "HVM" are just names for a combination.
| Generation | CPU/Memory | Network | Storage | Interrupts/timers | Boot |
| ---------------------------------- | ----------------- | ---------- | -------- | ----------------- | ---- |
| Fully emulated (early VMware) | SW | SW | SW | SW | SW |
| Xen PV (m1.small) | PV | PV | PV | PV | PV |
| Xen HVM 3.0 | HW | PV | PV | SW | SW |
| Xen PV-HVM | HW | PV | PV | PV | SW |
| Xen 2013 (c3, enhanced networking) | HW | HW(SR-IOV) | PV | PV | SW |
| Xen 2017 (c4, i3) | HW | HW | HW(NVMe) | PV | SW |
| Nitro (c5, m5) | HW | HW | HW | HW(APICv) | SW |
| Bare metal | No virtualization | | | | |
Reading top to bottom, each component is replaced with HW one at a time, starting from the left (CPU).
The table follows EC2's history on Xen and Nitro. KVM-based systems use other names for the same cells:

- **KVM**: a Linux kernel module that turns the host Linux into the hypervisor. The Nitro hypervisor is built on it.
  - Column: CPU/Memory
  - Method: HW
  - Rows: Xen HVM 3.0 down to Nitro. Never the Xen PV row, because KVM has no PV mode
- **QEMU**: an ordinary process on the host Linux that handles the guest's devices, the job dom0 (a privileged VM) does on Xen.
  - Columns: Network, Storage
  - Method: SW, PV or HW, chosen per device: SW by pretending to be a real device (e1000, IDE), PV through virtio, HW through VFIO
  - Rows: any. Run alone without KVM, it also does the CPU in software (TCG): the Fully emulated row
- **virtio**: a device interface made for VMs (virtio-net, virtio-blk). QEMU or vhost-net is its backend, so it is one of the device types QEMU provides, not an alternative to QEMU.
  - Columns: Network, Storage
  - Method: PV
  - Rows: the same cells as netfront/netback and blkfront/blkback. KVM + QEMU with virtio is the Xen PV-HVM row
- **vhost-net**: the virtio-net backend moved out of QEMU into the host kernel, one hop fewer.
  - Column: Network
  - Method: PV
  - Rows: the same as virtio
- **SR-IOV**: a hardware feature that splits one NIC or storage controller into many VFs.
  - Columns: Network, Storage
  - Method: HW
  - Rows: Network from Xen 2013 down, Storage from Xen 2017 (i3 instance store) down. The Nitro cards use it too
- **VFIO**: the Linux mechanism QEMU uses to give a VF, or a whole device, to one guest. The IOMMU keeps the device inside that guest's memory.
  - Columns: Network, Storage
  - Method: HW
  - Rows: Xen 2013 and Xen 2017, in their KVM version. SR-IOV makes the VFs and VFIO hands one over
- **Firecracker** (AWS Lambda): KVM plus a small program instead of QEMU, offering a minimal set of devices, mostly virtio ([Firecracker](https://github.com/firecracker-microvm/firecracker)).
  - Row: Xen PV-HVM (CPU/Memory HW, Network and Storage PV)
- **Nitro**: a KVM-based hypervisor with no QEMU. The Nitro cards do the device work that dom0 or QEMU would otherwise do.
  - Row: Nitro (every column HW except Boot)

## What SW / PV / HW mean in each column

|                                           | SW (VS)                               | PV (P)                                        | HW (VH)                  |
| ----------------------------------------- | ------------------------------------- | --------------------------------------------- | ------------------------ |
| [CPU](cpu.md)                             | Binary translation                    | Hypercalls                                    | VT-x/AMD-V               |
| [Memory](cpu.md)                          | Shadow page tables                    | `mmu_update` hypercall                        | EPT / NPT                |
| [Network](network.md)                     | Emulated NIC (e1000 and others, QEMU) | netfront/netback, virtio-net                  | SR-IOV (ixgbevf, ENA)    |
| [Storage](storage.md)                     | Emulated disk (IDE and others, QEMU)  | blkfront/blkback, virtio-blk                  | NVMe                     |
| [Interrupts/timers](interrupts-timers.md) | Emulated PIC/IO-APIC, PIT/HPET        | Event channels, PV clock (`xen`, `kvm-clock`) | APICv, posted interrupts |
| [Boot](boot.md)                           | Emulated BIOS/UEFI                    | PV-GRUB (boots the kernel directly, no BIOS)  | None                     |
