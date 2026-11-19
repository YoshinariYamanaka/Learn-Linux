# Virtualization: Questions and Answers

<details>
<summary>What does a hypervisor do?</summary>
It runs several guest operating systems on one machine, gives each one virtual CPUs, memory and devices, and keeps them apart. It takes control whenever a guest does something that would affect the real hardware or other guests.

See: [README.md](README.md)

</details>

<details>
<summary>What are the three ways to virtualize a component?</summary>
In software (SW): the hypervisor emulates the hardware, and the guest needs no changes, but it is slow. Para-virtualization (PV): the guest is changed to call the hypervisor directly, with hypercalls or special drivers, which is faster. Hardware-assisted (HW): the CPU or the device itself supports virtualization, and the guest runs unchanged at close to native speed.

See: [README.md](README.md), "Three ways to virtualize a component"

</details>

<details>
<summary>What do "PV" and "HVM" mean for an EC2 instance type?</summary>
They are names for combinations of choices across components, not single techniques. A Xen PV guest para-virtualizes everything. An HVM guest uses hardware virtualization for the CPU and memory, and may still use PV drivers for the network and storage. Each component is chosen separately.

See: [README.md](README.md), "Each component is chosen separately"

</details>

<details>
<summary>What is trap-and-emulate?</summary>
The guest kernel runs with less privilege than it thinks it has. Each privileged instruction it runs causes a trap into the hypervisor, which performs the operation on the guest's behalf and returns. It works only if every sensitive instruction traps.

See: [cpu.md](cpu.md), "The problem"

</details>

<details>
<summary>Why was x86 hard to virtualize?</summary>
Some sensitive instructions do not trap when run outside ring 0; they quietly behave differently. For example, `POPF` silently ignores an attempt to change the interrupt flag, so the hypervisor never learns that the guest wanted interrupts off. Before hardware support, hypervisors had to rewrite such code (binary translation) or change the guest (para-virtualization).

See: [cpu.md](cpu.md), "The problem"

</details>

<details>
<summary>What two address translations does a VM's memory need?</summary>
Guest virtual to guest physical, with the guest kernel's own page tables, and guest physical to host physical, done by the hypervisor with shadow page tables or, in hardware, with EPT or NPT. The guest believes its guest physical addresses are real RAM.

See: [cpu.md](cpu.md), "Memory"

</details>

<details>
<summary>How do para-virtualized devices such as netfront and netback move data?</summary>
The guest driver (the front end) and the backend (in dom0 on Xen, or in QEMU or vhost on KVM) share memory pages laid out as a ring of requests. One side adds requests, the other processes them, and a notification (a Xen event channel or a virtio kick) says there is work. Nothing is emulated, but every request still passes through the backend's CPU.

See: [network.md](network.md), "PV"; [storage.md](storage.md), "PV"

</details>

<details>
<summary>With SR-IOV, why can a VF not read another VM's memory?</summary>
The VF moves data by DMA, and the IOMMU translates its DMA addresses with the page tables of that VM's domain, which map only that VM's memory. Any other access is blocked.

See: [network.md](network.md), "HW: SR-IOV"; [../devices/dma-iommu.md](../devices/dma-iommu.md)

</details>

<details>
<summary>What are KVM and QEMU, and how do they divide the work?</summary>
KVM is a Linux kernel module that uses VT-x or AMD-V to run guests, turning the host Linux into a hypervisor for the CPU and memory. QEMU is an ordinary host process that provides the guest's devices (emulated, virtio, or passed through with VFIO) and runs the vCPUs through KVM. Without KVM, QEMU can also emulate the CPU in software.

See: [README.md](README.md), "Each component is chosen separately"

</details>

<details>
<summary>What is the Nitro system, in one sentence?</summary>
EC2's virtualization platform, in which a small KVM-based hypervisor handles the CPU and memory, and dedicated Nitro cards provide the network, storage and other devices to instances as hardware (ENA and NVMe devices).

See: [README.md](README.md); [network.md](network.md); [storage.md](storage.md)

</details>

<details>
<summary>What is a hypercall?</summary>
A call from a guest kernel into the hypervisor, made on purpose, much as a system call is a call from a program into the kernel. Para-virtualized guests use hypercalls in place of privileged instructions; hardware-virtualized guests still use them for some services.

See: [cpu.md](cpu.md), "PV: hypercalls"

</details>

<details>
<summary>What is virtio?</summary>
A standard family of para-virtualized devices for VMs, such as virtio-net and virtio-blk. The guest driver and the backend (QEMU, or vhost in the host kernel) share rings of buffers in guest memory and notify each other when there is work, without emulating any real hardware.

See: [README.md](README.md); [network.md](network.md)

</details>

<details>
<summary>What is SR-IOV?</summary>
Single Root I/O Virtualization: a PCIe feature that lets one physical device, the physical function (PF), present many lightweight virtual functions (VFs), each a PCI device of its own. Each VM gets a VF and talks to the hardware directly, without going through the hypervisor for each packet or request.

See: [network.md](network.md), "HW: SR-IOV"

</details>

<details>
<summary>What is binary translation?</summary>
The software approach to the CPU: before the guest kernel's code runs, the hypervisor scans it and rewrites the problem instructions into calls to itself, caching the result. Guest user code runs unchanged. Early VMware worked this way, and so does QEMU without KVM (its TCG engine).

See: [cpu.md](cpu.md), "SW: binary translation"

</details>

<details>
<summary>What do VMX root and non-root mode mean?</summary>
The two CPU modes that Intel VT-x adds. The hypervisor runs in root mode and the guest in non-root mode, each with its own rings 0 to 3, so the guest kernel keeps ring 0 unchanged. Events that the hypervisor must see make the CPU leave non-root mode.

See: [cpu.md](cpu.md), "HW: VT-x / AMD-V"

</details>

<details>
<summary>What are a VM exit and a VM entry?</summary>
A VM exit is the CPU switching from the guest to the hypervisor because of an event the hypervisor asked to see, such as certain instructions, I/O accesses or interrupts. The hypervisor handles it and resumes the guest with a VM entry. Exits are expensive, so much of virtualization performance work is about avoiding them.

See: [cpu.md](cpu.md), "HW: VT-x / AMD-V"

</details>

<details>
<summary>What is the VMCS?</summary>
The Virtual Machine Control Structure: a data structure per vCPU that holds the saved guest and host state and the settings that say which events cause a VM exit. AMD's equivalent is the VMCB.

See: [cpu.md](cpu.md), "HW: VT-x / AMD-V"

</details>

<details>
<summary>What are shadow page tables?</summary>
The software way to virtualize memory: the guest's page tables are write-protected, every change traps, and the hypervisor maintains a second set (the shadow tables) that maps guest virtual addresses straight to host physical ones, which the CPU really uses. Page-table-heavy work such as `fork()` becomes expensive.

See: [cpu.md](cpu.md), "SW: binary translation"

</details>

<details>
<summary>What do EPT and NPT do?</summary>
Intel's Extended Page Tables and AMD's Nested Page Tables let the CPU do both translations itself: guest virtual to guest physical with the guest's page tables, then guest physical to host physical with the hypervisor's. The guest edits its own page tables without traps. The cost moves to TLB misses, which may need many more memory reads, because every step of the guest's walk is itself translated.

See: [cpu.md](cpu.md), "Memory"

</details>

<details>
<summary>What is VFIO's role in a KVM system?</summary>
It is the Linux mechanism that takes a PCI device, such as an SR-IOV VF or a whole NVMe drive, away from host drivers and hands it to QEMU for one guest, with the IOMMU set up so the device can reach only that guest's memory.

See: [README.md](README.md); [../devices/dma-iommu.md](../devices/dma-iommu.md)

</details>

<details>
<summary>How does a guest's disk look different under PV and under NVMe?</summary>
Under Xen PV drivers, the guest sees `/dev/xvda`, `/dev/xvdb`, and so on (blkfront), and under virtio-blk `/dev/vda`. With hardware NVMe, as on Nitro, it uses the standard `nvme` driver and sees `/dev/nvme0n1` and so on.

See: [storage.md](storage.md)

</details>

<details>
<summary>What are posted interrupts?</summary>
A hardware feature (part of APICv on Intel) that delivers an interrupt, for example from an SR-IOV VF, straight to a running vCPU, without a VM exit to the hypervisor.

See: [README.md](README.md), "What SW / PV / HW mean in each column"; [../interrupts/README.md](../interrupts/README.md)

</details>

<details>
<summary>Where is KVM in the Linux source?</summary>
The architecture-independent part, including the `/dev/kvm` interface, is in `virt/kvm/` (`kvm_main.c`). The x86 part is in `arch/x86/kvm/`, with `vmx/` for Intel VT-x and `svm/` for AMD-V. The arm64 part is in `arch/arm64/kvm/`.

See: [cpu.md](cpu.md)

</details>

<details>
<summary>Where are virtio and the virtio drivers?</summary>
The virtio core and its rings are in `drivers/virtio/` (`virtio_ring.c`). The guest drivers are with their device classes, such as `drivers/net/virtio_net.c` and `drivers/block/virtio_blk.c`. The vhost backends that run in the host kernel are in `drivers/vhost/`.

See: [network.md](network.md); [storage.md](storage.md)

</details>

<details>
<summary>Where are the Xen front-end drivers?</summary>
In the guest kernel, netfront is `drivers/net/xen-netfront.c` and blkfront is `drivers/block/xen-blkfront.c`. Their back ends for dom0 are `drivers/net/xen-netback/` and `drivers/block/xen-blkback/`.

See: [network.md](network.md); [storage.md](storage.md)

</details>

<details>
<summary>What is the difference between a type 1 and a type 2 hypervisor?</summary>
A type 1 hypervisor runs directly on the hardware (Xen, the Nitro hypervisor). A type 2 hypervisor runs as part of a host OS (VirtualBox, QEMU without KVM). KVM blurs the line: it is a module of the Linux kernel, which runs on the hardware, so it is usually counted as type 1.

See: [README.md](README.md)

</details>

<details>
<summary>What is the difference between a VM and a container?</summary>
A VM runs its own kernel on virtual hardware provided by a hypervisor. A container is a group of ordinary processes on the host's kernel, isolated with namespaces (their own view of PIDs, mounts, network and so on) and limited with cgroups. Containers start faster and share the kernel; VMs isolate more strongly, because a guest kernel bug does not affect the host's kernel.

See: [namespaces(7)](https://man7.org/linux/man-pages/man7/namespaces.7.html), [cgroups(7)](https://man7.org/linux/man-pages/man7/cgroups.7.html)

</details>

<details>
<summary>What is a vCPU, from the host's point of view?</summary>
With KVM, each vCPU is a thread of the QEMU (or other VMM) process. The thread enters guest mode with the `KVM_RUN` ioctl, runs guest code until a VM exit that KVM cannot handle itself, and returns to user space to handle it. The host scheduler schedules vCPU threads like any other threads.

See: the kernel documentation, [The Definitive KVM API Documentation](https://docs.kernel.org/virt/kvm/api.html)

</details>

<details>
<summary>What is steal time?</summary>
Time during which a vCPU was ready to run, but the host was running something else on the physical CPU. A guest sees it as `st` in `top` or `%steal` in `mpstat`. High steal time means the guest is waiting for CPU it does not get, for example on a host with more vCPUs than physical CPUs.

See: [cpu.md](cpu.md)

</details>

<details>
<summary>How can you tell from inside Linux that it runs in a VM?</summary>
`systemd-detect-virt` prints the hypervisor (such as `kvm`, `xen` or `amazon`) or `none`. `lscpu` shows a "Hypervisor vendor" line, because the CPU reports a hypervisor through CPUID, and `dmidecode` shows the virtual machine's firmware and system names.

See: [systemd-detect-virt(1)](https://man7.org/linux/man-pages/man1/systemd-detect-virt.1.html)

</details>

<details>
<summary>What are dom0 and domU on Xen?</summary>
dom0 is the privileged first VM that Xen starts. It runs the real device drivers and the PV backends (netback, blkback) and manages the other VMs. domU is any other, unprivileged guest; its PV front-end drivers talk to dom0's backends.

See: [network.md](network.md), "PV"

</details>

<details>
<summary>What are VPID and ASID?</summary>
Tags that Intel (VPID) and AMD (ASID) CPUs attach to TLB entries, so translations of different VMs and of the host can stay in the TLB together. Without them, every switch between guest and host would have to flush the TLB.

See: [cpu.md](cpu.md), "HW: VT-x / AMD-V"

</details>

<details>
<summary>What is an EPT violation?</summary>
A VM exit that happens when the guest accesses guest physical memory that the EPT does not map, or maps without the needed permission. The hypervisor handles it, for example by allocating host memory for that page the first time it is touched, or by emulating a device whose registers are at that address (MMIO emulation).

See: [cpu.md](cpu.md), "Memory"

</details>

<details>
<summary>Why does emulating a device cost so much?</summary>
Every access the guest driver makes to the emulated device's registers causes a VM exit, a switch into the hypervisor, often to a user-space device model, and back. A real driver touches registers several times per packet or request, so the switches add up. PV and hardware devices avoid most of them.

See: [network.md](network.md), "SW: an emulated NIC"

</details>

<details>
<summary>What is a virtqueue?</summary>
The ring structure in guest memory that a virtio driver and its backend share. Descriptors point to buffers; the driver puts available buffers in one ring, and the device returns used ones in another, with a notification in each direction when needed. Many requests can be in flight with one notification.

See: the kernel documentation, [Virtio on Linux](https://docs.kernel.org/driver-api/virtio/virtio.html)

</details>

<details>
<summary>What is vhost?</summary>
A virtio backend inside the host kernel instead of in QEMU (for example vhost-net), so packets move between the virtqueues and the host's network stack without a round trip through user space.

See: [README.md](README.md), "Each component is chosen separately"

</details>

<details>
<summary>What is ENA?</summary>
The Elastic Network Adapter: the network device of current EC2 instances, presented to the guest as a PCI device (an SR-IOV virtual function) with the `ena` driver. It has several queues, each with its own MSI-X interrupt, which RSS spreads over the vCPUs.

See: [network.md](network.md), "HW: SR-IOV"; [../interrupts/README.md](../interrupts/README.md)

</details>

<details>
<summary>How do EBS volumes appear in a Nitro-based instance?</summary>
As NVMe devices: the guest uses the standard `nvme` driver, and each volume is a namespace such as `/dev/nvme1n1`. The device names follow discovery order, so file systems should be mounted by UUID; the NVMe device's serial number holds the volume ID.

See: [storage.md](storage.md), "HW: NVMe"; AWS, [Amazon EBS volumes and NVMe](https://docs.aws.amazon.com/ebs/latest/userguide/nvme-ebs-volumes.html)

</details>

<details>
<summary>How does a guest keep accurate time?</summary>
It needs a clock that advances correctly even when its vCPUs are not running. Guests use a para-virtualized clock (`kvm-clock`, or the `xen` clocksource) or the CPU's TSC when it is stable and the hypervisor makes it consistent. The guest's current clocksource is in `/sys/devices/system/clocksource/clocksource0/current_clocksource`.

See: [README.md](README.md), "What SW / PV / HW mean in each column"; [../interrupts/qa.md](../interrupts/qa.md)

</details>

<details>
<summary>How are interrupts delivered to a guest without hardware support?</summary>
The hypervisor emulates the interrupt controller (the PIC, IO-APIC and local APIC). To deliver an interrupt, it injects it into the vCPU at the next VM entry, and every access of the guest to the emulated APIC, such as an EOI, causes a VM exit. APICv and posted interrupts move most of this into the CPU.

See: [README.md](README.md), "What SW / PV / HW mean in each column"

</details>

<details>
<summary>What is nested virtualization?</summary>
Running a hypervisor inside a VM, so that the VM itself runs VMs. The outer hypervisor emulates VT-x or AMD-V for the inner one, which costs extra VM exits.

See: [cpu.md](cpu.md), "HW: VT-x / AMD-V"

</details>

<details>
<summary>What is the difference between a virtualized instance and a bare metal instance on EC2?</summary>
A virtualized instance runs as a guest on the Nitro hypervisor. A bare metal instance gives the OS the physical server directly, without a hypervisor, while the Nitro cards still provide networking and storage; it can run its own hypervisor.

See: [README.md](README.md), "Each component is chosen separately"

</details>

<details>
<summary>Where is the KVM code that handles VM exits on Intel?</summary>
In `arch/x86/kvm/vmx/vmx.c`: after each exit, `vmx_handle_exit()` looks at the exit reason and calls the handler for it, such as the handlers for I/O instructions, EPT violations or interrupt windows. Exits that KVM cannot handle in the kernel are passed to user space (QEMU) through the `KVM_RUN` ioctl's return.

See: [cpu.md](cpu.md); the kernel documentation, [The Definitive KVM API Documentation](https://docs.kernel.org/virt/kvm/api.html)

</details>

<details>
<summary>What is the difference between a hypervisor and a VMM?</summary>
The words overlap. Often the hypervisor is the part that controls the CPU and memory (KVM, in the host kernel), and the VMM (virtual machine monitor) is the user-space program that creates the VM and provides its devices (QEMU, Firecracker). On Xen, the hypervisor is Xen itself, and dom0 plays much of the VMM's role.

See: [README.md](README.md)

</details>
<details>
<summary>What CPU does a guest see?</summary>
A virtual CPU whose features the hypervisor chooses: the guest reads them with `cpuid`, and the hypervisor answers with the host's features minus the ones it hides or cannot virtualize. Hiding features makes a VM movable between hosts with different CPUs; `lscpu` in the guest shows what it got.

See: [cpu.md](cpu.md)

</details>
<details>
<summary>How does KVM give a VM its memory?</summary>
The VMM allocates ordinary host memory with `mmap()` and registers ranges of it with KVM as memory slots (`KVM_SET_USER_MEMORY_REGION`), each with the guest physical address where it appears. KVM builds the EPT or NPT entries lazily, when the guest first touches a page, so guest memory is host memory of the VMM process.

See: the kernel documentation, [The Definitive KVM API Documentation](https://docs.kernel.org/virt/kvm/api.html)

</details>
<details>
<summary>What are the main calls of the <code>/dev/kvm</code> interface?</summary>
The VMM opens `/dev/kvm`, creates a VM with `KVM_CREATE_VM`, adds memory with `KVM_SET_USER_MEMORY_REGION`, creates vCPUs with `KVM_CREATE_VCPU`, sets their registers, and runs each one with `KVM_RUN` in its own thread. `KVM_RUN` returns when the guest needs something KVM leaves to user space, such as an I/O access to an emulated device.

See: the kernel documentation, [The Definitive KVM API Documentation](https://docs.kernel.org/virt/kvm/api.html)

</details>
<details>
<summary>What are ioeventfd and irqfd?</summary>
Shortcuts that keep device notifications out of the VMM's main loop. With ioeventfd, a guest's write to a given address (such as a virtio notification register) signals an eventfd inside KVM, without returning from `KVM_RUN`. With irqfd, signaling an eventfd injects an interrupt into the guest. vhost uses both, so packets flow without QEMU. The code is in `virt/kvm/eventfd.c`.

See: the kernel documentation, [The Definitive KVM API Documentation](https://docs.kernel.org/virt/kvm/api.html)

</details>
<details>
<summary>What happens when a guest has nothing to do?</summary>
Its idle loop runs `hlt` (on arm64, `wfi`), which causes a VM exit. KVM then puts the vCPU thread to sleep until an interrupt for it arrives, so the physical CPU can run something else. Halt polling first spins for a short time, because an interrupt often arrives soon and waking a sleeping thread is slow.

See: the kernel documentation, [The KVM halt polling system](https://docs.kernel.org/virt/kvm/halt-polling.html)

</details>
<details>
<summary>What is live migration?</summary>
Moving a running VM to another host. The VMM copies the guest's memory while it runs, then copies again the pages the guest changed meanwhile (dirty pages, tracked by the hypervisor), until the rest is small; it then pauses the VM, copies the last pages and the device and CPU state, and resumes it on the new host. Devices passed through to the VM make this much harder.

See: the kernel documentation, [The Definitive KVM API Documentation](https://docs.kernel.org/virt/kvm/api.html)

</details>
<details>
<summary>What is memory ballooning?</summary>
A way for the host to take memory back from a guest. A balloon driver in the guest (virtio-balloon, `drivers/virtio/virtio_balloon.c`) allocates guest memory on request and tells the host which pages it holds, and the host can then free them. The guest sees less free memory; nothing is taken without its kernel knowing.

See: the kernel documentation, [Virtio on Linux](https://docs.kernel.org/driver-api/virtio/virtio.html)

</details>
<details>
<summary>What is KSM?</summary>
Kernel Samepage Merging: the host scans memory for pages with the same contents, for example the same OS in several VMs, and keeps one copy, shared copy-on-write. It saves memory at the cost of CPU time, and the code is in `mm/ksm.c`.

See: the kernel documentation, [Kernel Samepage Merging](https://docs.kernel.org/admin-guide/mm/ksm.html)

</details>
<details>
<summary>Why do huge pages help VMs?</summary>
With EPT or NPT, a TLB miss walks two sets of page tables, so misses cost much more than on bare metal. Backing guest memory with huge pages on the host, and using them in the guest too, means fewer TLB entries cover the same memory and the walks are shorter.

See: [cpu.md](cpu.md), "Memory"

</details>
<details>
<summary>What are para-virtualized spinlocks and TLB flushes?</summary>
Guest kernel features that tell the hypervisor what is going on, because a vCPU may not be running. A vCPU waiting for a lock held by a preempted vCPU can ask the hypervisor to yield instead of spinning, and a TLB flush on other vCPUs can be marked for them instead of interrupting vCPUs that are not running. The KVM guest code is in `arch/x86/kernel/kvm.c`.

See: [cpu.md](cpu.md)

</details>
<details>
<summary>What is a Xen grant?</summary>
Permission given by one domain to another to access one of its memory pages. A front-end driver grants the back end access to the pages holding its requests and data, through the grant table, so dom0 can read or write them without having access to all of the guest's memory.

See: [network.md](network.md), "PV"

</details>
<details>
<summary>What is a confidential VM?</summary>
A VM whose memory is encrypted with a key the host does not have (AMD SEV, Intel TDX, Arm CCA), so the hypervisor cannot read or change it. Devices cannot do DMA into encrypted memory either, so I/O goes through bounce buffers in shared memory, and the guest checks what it gets from the host.

See: [cpu.md](cpu.md)

</details>
<details>
<summary>What is vCPU pinning?</summary>
Binding each vCPU thread to a fixed physical CPU on the host. The vCPU then keeps its caches warm and does not compete with other threads for its CPU, which lowers jitter and steal time. It is part of how dedicated instance types give predictable performance.

See: [cpu.md](cpu.md)

</details>
<details>
<summary>Where are KVM's MMU and its virtual local APIC?</summary>
In `arch/x86/kvm/`: `mmu/` builds the EPT or NPT tables and, without them, shadow page tables (`mmu.c`), and `lapic.c` emulates the local APIC when APICv cannot do it in hardware.

See: [cpu.md](cpu.md)

</details>

---

[README.md](README.md) | [../README.md](../README.md)
