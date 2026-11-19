# Interrupts: Questions and Answers

<details>
<summary>What is an interrupt, and why do computers use them?</summary>
A signal that makes the CPU stop what it is doing and run a handler. Without interrupts, the CPU would have to poll each device in a loop to find out whether it has something new, wasting time when nothing has happened. With interrupts, a device signals when data is ready, an I/O has finished, or an error occurred, and the CPU does other work in between.

See: [README.md](README.md), "What an interrupt is"

</details>
<details>
<summary>What is the difference between an interrupt and an exception?</summary>
A (hardware) interrupt is asynchronous: it comes from a device or another CPU, at any moment, unrelated to the current instruction. An exception is synchronous: the CPU raises it because of the instruction it is executing, such as a page fault, a division by zero or an invalid opcode. Both are handled through the same table (the IDT on x86).

See: [README.md](README.md), "The full classification tree"

</details>
<details>
<summary>What is the IDT?</summary>
The Interrupt Descriptor Table of x86: a table of 256 entries, one per vector, each pointing to a handler. Vectors 0 to 31 are fixed by the CPU for exceptions, and vectors 32 to 255 are assigned by the OS to device interrupts, local APIC interrupts and IPIs. The CPU finds the table through the `IDTR` register.

See: [README.md](README.md), "How this relates to the IDT"

</details>
<details>
<summary>Why is interrupt handling split into a top half and a bottom half?</summary>
While the top half (the handler that runs as the interrupt arrives) runs, interrupts are blocked on that CPU, so other events wait. The top half therefore does only the urgent part, such as acknowledging the device and noting what happened, and leaves the rest to a bottom half that runs later with interrupts enabled.

See: [README.md](README.md), "What an interrupt is"

</details>
<details>
<summary>What are softirqs, tasklets and workqueues?</summary>
Three ways to run a bottom half. Softirqs are a fixed set of handlers (such as `NET_RX`, `TIMER` and `BLOCK`) that can run on several CPUs at once and must not sleep. Tasklets are built on softirqs; one tasklet never runs on two CPUs at the same time. Workqueues run work in kernel threads (`kworker/...`), so the work may sleep, for example to wait for I/O.

See: [README.md](README.md), branch (5) of the tree

</details>
<details>
<summary>What is an IPI, and what is it used for?</summary>
An inter-processor interrupt: one CPU interrupting another. Linux uses IPIs to ask another CPU to reschedule (`RES`), to run a function there (`CAL`), and to invalidate its TLB after a page table change (`TLB`, a TLB shootdown).

See: [README.md](README.md), branch (1) of the tree

</details>
<details>
<summary>What is the local timer interrupt for?</summary>
Each CPU's local APIC (on arm64, the architected timer) interrupts its own CPU at times the kernel programs. The kernel uses it to keep time, run expired timers, and let the scheduler preempt a task that has run long enough. It is the `LOC` row of `/proc/interrupts`, usually the largest.

See: [README.md](README.md), "Reading /proc/interrupts"

</details>
<details>
<summary>What do <code>/proc/interrupts</code> and <code>/proc/softirqs</code> show?</summary>
`/proc/interrupts` shows, per CPU, how many times each interrupt arrived: device interrupts with their IRQ numbers, and architecture interrupts by name, such as `LOC` (local timer), `RES`, `CAL` and `TLB` (IPIs) and `NMI`. `/proc/softirqs` shows, per CPU, how many times each kind of softirq ran.

See: [README.md](README.md), "Reading /proc/interrupts from a real machine"

</details>
<details>
<summary>Which events never appear in <code>/proc/interrupts</code>?</summary>
Softirqs, which are counted in `/proc/softirqs` instead. System calls and page faults, which are entries into the kernel but not interrupts that the file counts (page faults are counted in `/proc/vmstat`). SMIs, which firmware handles in SMM without the OS seeing them. And VM exits and hypercalls, which are visible only on the host, for example with `perf kvm`.

See: [README.md](README.md), "Reading /proc/interrupts" and "A closer look at the parts of the tree you cannot observe"

</details>
<details>
<summary>What are faults, traps and aborts?</summary>
Three kinds of exception. After a fault, the handler can fix the cause and the same instruction is retried (a page fault). After a trap, execution continues with the next instruction (a breakpoint, `int3`). An abort cannot be recovered from, and the process or the system is stopped (a machine check, a double fault).

See: [README.md](README.md), branch (2) of the tree

</details>
<details>
<summary>What is a page fault, and what are minor and major faults?</summary>
The exception the CPU raises when a memory access cannot be completed with the current page tables: the page is not mapped, or the access is not allowed (for example a write to a read-only page). A minor fault is fixed without disk I/O, for example by mapping a page that is already in RAM. A major fault needs the page to be read from disk, so it is slow. An access outside any valid mapping becomes a segmentation fault (`SIGSEGV`).

See: [README.md](README.md), branch (2) of the tree

</details>
<details>
<summary>What is the difference between maskable interrupts and the NMI?</summary>
The kernel can block maskable interrupts, which are almost all device and timer interrupts (on x86 by clearing the IF flag with `cli`). The NMI (non-maskable interrupt, vector 2 on x86) cannot be blocked. It is used for watchdogs, performance sampling, and reporting severe hardware errors.

See: [README.md](README.md), branch (1) of the tree

</details>
<details>
<summary>Is a system call an interrupt?</summary>
It depends on the architecture and the instruction. On x86-64, the normal `syscall` instruction does not go through the IDT at all: it jumps to the address in the `MSR_LSTAR` register, so it is not an interrupt. The old 32-bit `int 0x80` path is a real software interrupt (vector 128). On arm64, `svc` raises a synchronous exception. A vDSO call, such as `gettimeofday()`, does not even enter the kernel.

See: [README.md](README.md), "Two consequences worth stating outright"

</details>
<details>
<summary>What is an IRQ number?</summary>
The number Linux gives each interrupt source, such as a device's interrupt line or one of its MSI-X vectors. It is the first column of `/proc/interrupts` and the name of the directory in `/proc/irq/`. It is Linux's own numbering, separate from the CPU's vector numbers.

See: [README.md](README.md), "IRQ (Interrupt Request)"

</details>
<details>
<summary>What is the difference between pin-based interrupts and MSI/MSI-X?</summary>
A pin-based interrupt is a signal on a wire, routed through an interrupt controller (the IO-APIC on x86) and often shared between devices. With MSI (Message Signaled Interrupts), the device signals an interrupt by writing a small message to a special memory address. MSI-X lets one device have many vectors, typically one per queue, so each queue's interrupts can go to a different CPU. Modern PCIe devices such as NVMe drives and network cards use MSI-X.

See: [README.md](README.md), branch (1) of the tree and "Reading /proc/interrupts"

</details>
<details>
<summary>What is IRQ affinity?</summary>
The set of CPUs allowed to handle an interrupt, in `/proc/irq/<n>/smp_affinity` as a CPU bitmask. Spreading the interrupts of a multi-queue device over several CPUs keeps one CPU from being overloaded. The `irqbalance` daemon adjusts affinities automatically on many systems.

See: [README.md](README.md), "IRQ (Interrupt Request)"

</details>
<details>
<summary>What is the difference between a context switch and a mode switch?</summary>
A context switch saves one task's registers and state and loads another's, so a different task runs on the CPU. A mode switch moves the same task between user mode and kernel mode, as in a system call or an interrupt, and is not a context switch by itself. `/proc/<pid>/status` counts voluntary context switches (the task gave up the CPU, for example to wait) and nonvoluntary ones (the scheduler took the CPU away).

See: [README.md](README.md), "Context switch"

</details>
<details>
<summary>What is an SMI, and why can't Linux see it?</summary>
A System Management Interrupt sends the CPU into System Management Mode (SMM), where firmware handles power, thermal and hardware-error events. The CPU enters SMM transparently, without using the IDT, so Linux gets no handler call and no counter; it only notices the time that went missing.

See: [README.md](README.md), "A closer look at the parts of the tree you cannot observe"

</details>
<details>
<summary>What happens, step by step, when a device raises an interrupt on x86?</summary>
The device signals (by a wire to the IO-APIC, or by an MSI write). The interrupt is delivered to a CPU's local APIC with a vector number. Between instructions, the CPU saves the interrupted state, switches to the kernel stack if needed, and jumps to the IDT entry for that vector. The kernel's entry code finds the IRQ for that vector and calls the driver's handler. At the end, the kernel acknowledges the interrupt (end of interrupt, EOI), runs pending softirqs, and returns to the interrupted code, or switches to another task if a reschedule is needed.

See: [README.md](README.md), "How this relates to the IDT"

</details>
<details>
<summary>How does arm64 handle interrupts differently from x86?</summary>
arm64 has no IDT. The exception vector table, located by `VBAR_EL1`, has 16 entries: 4 kinds (synchronous, IRQ, FIQ, SError) for each of 4 sources. All device interrupts enter through the single IRQ entry, and the kernel asks the GIC (Generic Interrupt Controller) which interrupt it is. The GIC numbers interrupts by INTID: SGIs (0 to 15) for IPIs, PPIs (16 to 31) per core, such as the timer, SPIs (32 to 1019) for devices, and LPIs (8192 and up) for MSIs.

See: [README.md](README.md), "The same idea on ARM64 (Graviton)"

</details>
<details>
<summary>What is NAPI?</summary>
The way Linux network drivers receive packets under load. At the first receive interrupt, the driver turns off further interrupts from that queue and schedules a poll. The `NET_RX` softirq then pulls a batch of packets from the queue, and the driver turns interrupts back on only when the queue is empty. This avoids one interrupt per packet at high packet rates.

See: [README.md](README.md), "Scaling the network"

</details>
<details>
<summary>What are RSS, RPS and RFS?</summary>
Ways to spread network receive work over several CPUs. RSS (Receive-Side Scaling) is done by the NIC: it hashes each packet's flow and puts it in one of several receive queues, each with its own interrupt and CPU. RPS (Receive Packet Steering) does the same in software after the packet arrives, for NICs with too few queues. RFS (Receive Flow Steering) extends RPS by sending a flow's packets to the CPU where the application reading them runs.

See: [README.md](README.md), "Scaling the network"

</details>
<details>
<summary>What does the kernel do while interrupts are disabled, and why disable them at all?</summary>
It runs short critical sections that an interrupt handler must not interrupt, such as updating data that the handler also uses. While interrupts are off on a CPU, arriving interrupts wait (they are not lost, but they are delayed), so these sections must be short. Long interrupt-off periods show up as latency.

See: [README.md](README.md), "What an interrupt is"

</details>

<details>
<summary>What is <code>ksoftirqd</code>?</summary>
A kernel thread per CPU (`ksoftirqd/N`) that runs softirqs when there are too many to finish at the end of an interrupt. Handing them to a thread lets the scheduler balance softirq work against user tasks, instead of letting softirqs starve them.

See: [README.md](README.md), branch (5) of the tree

</details>
<details>
<summary>What is interrupt remapping?</summary>
A function of the IOMMU: since an MSI is a memory write, the IOMMU checks each one against a table that the kernel controls and turns it into the interrupt the kernel allowed. A device, or a VM that owns a device, therefore cannot send arbitrary interrupts.

See: [../devices/dma-iommu.md](../devices/dma-iommu.md), "With an IOMMU"

</details>
<details>
<summary>Where is the x86 IDT set up, and where is the low-level entry code?</summary>
The IDT is built in `arch/x86/kernel/idt.c`. The assembly entry code for interrupts, exceptions and system calls is in `arch/x86/entry/`, for example `entry_64.S`, which contains `entry_SYSCALL_64`, the target of `syscall`.

See: [README.md](README.md)

</details>
<details>
<summary>How does a driver register an interrupt handler?</summary>
With `request_irq(irq, handler, flags, name, dev)`, or `request_threaded_irq()`, which adds a second function that runs in a kernel thread (a threaded IRQ, one more kind of bottom half). Both are in `kernel/irq/manage.c` and declared in `include/linux/interrupt.h`. The handler returns `IRQ_HANDLED` if the interrupt was for its device.

See: [README.md](README.md)

</details>
<details>
<summary>Where are the generic interrupt layer, softirqs and workqueues?</summary>
The generic IRQ layer, which turns an incoming interrupt into calls to the handlers of an IRQ, is in `kernel/irq/`. Softirqs, tasklets and `ksoftirqd` are in `kernel/softirq.c`. Workqueues are in `kernel/workqueue.c`.

See: [README.md](README.md)

</details>
<details>
<summary>Where are the arm64 exception vectors and the GIC driver?</summary>
The vector table and the entry code are in `arch/arm64/kernel/entry.S`. Interrupt controller drivers are in `drivers/irqchip/`; the GICv3 driver is `irq-gic-v3.c`.

See: [README.md](README.md), "The same idea on ARM64 (Graviton)"

</details>
<details>
<summary>What do the PIC, the IO-APIC and the local APIC do?</summary>
They deliver interrupts on x86. The 8259 PIC is the original, single-CPU interrupt controller, still emulated for compatibility. The IO-APIC takes interrupt lines from devices and routes each one, as a vector, to a chosen CPU. Each CPU has a local APIC that receives interrupts (from the IO-APIC, MSIs and other CPUs), has its own timer, and sends IPIs. x2APIC is the newer mode of the local APIC, programmed through MSRs.

See: [README.md](README.md), branch (1) of the tree

</details>
<details>
<summary>What is the difference between edge-triggered and level-triggered interrupts?</summary>
An edge-triggered interrupt is signaled by a change of the line, so one event gives one interrupt, and an event can be lost if it is not noticed. A level-triggered interrupt stays asserted until the device is serviced, so the interrupt repeats until the handler clears its cause; this suits lines shared by several devices. MSIs behave like edge-triggered interrupts.

See: the kernel documentation, [Linux generic IRQ handling](https://docs.kernel.org/core-api/genericirq.html)

</details>
<details>
<summary>What is a shared interrupt, and what must its handlers do?</summary>
One interrupt line used by several devices. Each driver registers with `IRQF_SHARED`, and when the interrupt arrives, the kernel calls every handler on the line. Each handler checks its own device and returns `IRQ_HANDLED` if the interrupt was its device's, or `IRQ_NONE` if not. MSI-X largely removes the need for sharing.

See: the kernel documentation, [Linux generic IRQ handling](https://docs.kernel.org/core-api/genericirq.html)

</details>
<details>
<summary>What is EOI?</summary>
End of interrupt: the message the kernel sends the interrupt controller (the local APIC on x86, the GIC on Arm) to say that it has handled an interrupt, so the controller can deliver the next one of the same or lower priority.

See: [README.md](README.md)

</details>
<details>
<summary>What may and may not code do in interrupt context?</summary>
Interrupt context, the top half and softirqs, runs on behalf of no process, so it must not sleep: no waiting for I/O, no mutexes, no memory allocation that may wait (it uses `GFP_ATOMIC`). It may take spinlocks and must finish quickly. Work that needs to sleep goes to a workqueue or a threaded IRQ handler.

See: [README.md](README.md), branch (5) of the tree

</details>
<details>
<summary>Do hardware interrupt handlers nest in Linux?</summary>
No. Linux runs a hardware interrupt handler with interrupts disabled on that CPU, so another interrupt waits until it returns. Only exceptions such as the NMI or a machine check can arrive in the middle. This is one more reason top halves must be short.

See: the kernel documentation, [Linux generic IRQ handling](https://docs.kernel.org/core-api/genericirq.html)

</details>
<details>
<summary>When do softirqs run?</summary>
When a hardware interrupt handler returns (at interrupt exit), when kernel code re-enables bottom halves (`local_bh_enable()`), and in the per-CPU `ksoftirqd` threads when there is too much softirq work to do at those points. A softirq raised on a CPU runs on that same CPU.

See: [README.md](README.md), branch (5) of the tree

</details>
<details>
<summary>What is a threaded IRQ?</summary>
An interrupt whose main handler runs in a kernel thread (`irq/<n>-<name>`). The top half only checks the device and wakes the thread, and the thread does the work with interrupts enabled and may sleep. Drivers request one with `request_threaded_irq()`, and real-time kernels run almost all handlers this way.

See: the kernel documentation, [Linux generic IRQ handling](https://docs.kernel.org/core-api/genericirq.html)

</details>
<details>
<summary>What is the timer tick, and what are HZ and jiffies?</summary>
The tick is a periodic timer interrupt that the kernel uses for timekeeping, timers and scheduling. `HZ` is its rate, set when the kernel is built (commonly 100 to 1000 per second), and `jiffies` is a counter of ticks since boot that older kernel code uses to measure time.

See: the kernel documentation, [NO_HZ: Reducing Scheduling-Clock Ticks](https://docs.kernel.org/timers/no_hz.html)

</details>
<details>

<summary>What does a tickless (NO_HZ) kernel do?</summary>
It stops the periodic tick on idle CPUs and programs the timer only for the next event, so idle CPUs are not woken up for nothing and can stay in deep sleep states. With `nohz_full`, the tick is also reduced on CPUs that run a single task, to avoid disturbing latency-sensitive work.

See: the kernel documentation, [NO_HZ: Reducing Scheduling-Clock Ticks](https://docs.kernel.org/timers/no_hz.html)

</details>

<details>
<summary>What are high-resolution timers?</summary>
Timers that fire at precise times instead of at the next tick, implemented by programming the CPU's timer hardware for each next expiry (`hrtimer`). The scheduler, `nanosleep()` and POSIX timers use them.

See: the kernel documentation, [hrtimers](https://docs.kernel.org/timers/hrtimers.html)

</details>
<details>
<summary>What is the difference between a clocksource and a clock event device?</summary>
A clocksource is a counter the kernel reads to tell the time, such as the TSC on x86 or `kvm-clock` in a KVM guest. A clock event device is a timer that raises an interrupt at a programmed time, such as the local APIC timer. The current clocksource is in `/sys/devices/system/clocksource/clocksource0/current_clocksource`.

See: the kernel documentation, [Clock sources, Clock events, sched_clock() and delay timers](https://docs.kernel.org/timers/timekeeping.html)

</details>
<details>
<summary>What are soft lockups and hard lockups?</summary>
Watchdog reports of a CPU that stopped making progress. A soft lockup is a CPU that ran kernel code for a long time (by default over about 20 seconds) without letting other tasks run. A hard lockup is a CPU that did not even take timer interrupts, detected with NMIs (the NMI watchdog). Both print a stack trace that shows where the CPU was stuck.

See: the kernel documentation, [Softlockup detector and hardlockup detector](https://docs.kernel.org/admin-guide/lockup-watchdogs.html)

</details>
<details>
<summary>How is a page fault handled, in outline?</summary>
The CPU raises the page-fault exception with the faulting address (in `CR2` on x86). The kernel finds the memory area of the process that contains the address. If the access is allowed, it brings the page in: it allocates a page, reads it from a file or swap, or copies it for copy-on-write, and updates the page table, and the instruction is retried. If not, the process gets `SIGSEGV`.

See: [README.md](README.md), branch (2) of the tree

</details>
<details>
<summary>Which signal does a process get for which exception?</summary>
An invalid memory access gives `SIGSEGV`, an access to a mapped file past its end or a misaligned access on some architectures `SIGBUS`, a division by zero `SIGFPE`, an invalid instruction `SIGILL`, and a breakpoint or single-step `SIGTRAP`. The kernel turns the exception into the signal and delivers it when the process returns to user mode.

See: [README.md](README.md), branch (2) of the tree; [signal(7)](https://man7.org/linux/man-pages/man7/signal.7.html)

</details>
<details>
<summary>What is the vDSO?</summary>
A small shared library that the kernel maps into every process. It lets programs call some functions, such as `clock_gettime()` and `gettimeofday()`, without entering the kernel: the code reads time data that the kernel keeps updated in a shared page.

See: [README.md](README.md), branch (7) of the tree; [vdso(7)](https://man7.org/linux/man-pages/man7/vdso.7.html)

</details>
<details>
<summary>What is a machine check, and how do you find out about one?</summary>
An exception (vector 18 on x86) or an interrupt that the CPU raises for a hardware error, such as an uncorrectable memory or cache error. Uncorrectable errors usually kill the affected process or panic the kernel; corrected errors are only counted and reported. They show up in the kernel log and through `rasdaemon` or `mcelog`.

See: [README.md](README.md), branch (2) of the tree

</details>
<details>
<summary>What are the <code>hi</code> and <code>si</code> times in <code>top</code>?</summary>
The share of CPU time spent in hardware interrupt handlers (`hi`) and in softirqs (`si`). A high `si` on one CPU often means network receive work is concentrated there, for example because the NIC has too few queues or RSS is not spreading the traffic; `mpstat -P ALL` shows the same per CPU as `%irq` and `%soft`.

See: [README.md](README.md), "Scaling the network"

</details>
<details>
<summary>What is interrupt coalescing?</summary>
Letting a device wait a short time, or for several events, before raising one interrupt for all of them. It cuts the number of interrupts at high packet or I/O rates at the cost of some latency. For network cards it is set with `ethtool -C`.

See: [README.md](README.md), "Scaling the network"

</details>
<details>
<summary>What are managed interrupts?</summary>
Interrupts of multi-queue devices, such as NVMe, whose CPU affinity the kernel sets itself, spreading one queue's interrupt per CPU or group of CPUs. Their affinity cannot be changed through `/proc/irq/<n>/smp_affinity`, and they are shut down when all their CPUs go offline.

See: [README.md](README.md), "IRQ (Interrupt Request)"

</details>
<details>
<summary>What happens, in the kernel, when a program calls <code>read()</code> on x86-64?</summary>
The C library puts the system call number in `rax` and the arguments in other registers and runs `syscall`. The CPU jumps to `entry_SYSCALL_64`, which saves the user registers and calls `do_syscall_64()`, which looks the number up in the system call table and calls the kernel's `read` implementation. On return, the kernel delivers pending signals and may reschedule, then returns to user mode with `sysret` or `iret`.

See: [README.md](README.md), "How this relates to the IDT"; [syscall(2)](https://man7.org/linux/man-pages/man2/syscall.2.html)

</details>
<details>
<summary>Where is the x86 page fault handler?</summary>
`exc_page_fault()` in `arch/x86/mm/fault.c` is the entry; it calls `handle_mm_fault()` in `mm/memory.c`, the architecture-independent code that resolves the fault.

See: [README.md](README.md)

</details>
<details>

<summary>Where is the timer and timekeeping code?</summary>
In `kernel/time/`: `tick-sched.c` for the tick and NO_HZ, `hrtimer.c` for high-resolution timers, `timer.c` for the timer wheel, and `clocksource.c` for clocksources. The x86 local APIC and IO-APIC code is in `arch/x86/kernel/apic/`, and the KVM guest clock in `arch/x86/kernel/kvmclock.c`.

See: the kernel documentation, [Clock sources, Clock events, sched_clock() and delay timers](https://docs.kernel.org/timers/timekeeping.html)

</details>

<details>
<summary>When is polling better than interrupts?</summary>
When events come so fast that the cost of taking an interrupt for each one is larger than the cost of checking. Network drivers switch to polling under load (NAPI), and very low-latency systems poll devices all the time from a dedicated CPU (busy polling, DPDK). With few events, interrupts are better, because the CPU can sleep or do other work.

See: [README.md](README.md), "What an interrupt is"

</details>
<details>
<summary>What do <code>local_irq_save()</code> and <code>spin_lock_irqsave()</code> do?</summary>
`local_irq_save()` disables interrupts on the current CPU and remembers whether they were on, so `local_irq_restore()` can put them back as they were. `spin_lock_irqsave()` does this and takes a spinlock. It is used for data shared with an interrupt handler: without disabling interrupts, the handler could interrupt the lock holder on the same CPU and spin forever on the lock.

See: the kernel documentation, [Unreliable Guide To Locking](https://docs.kernel.org/kernel-hacking/locking.html)

</details>
<details>
<summary>How does a timer interrupt lead to a different task running?</summary>
At each tick, the scheduler checks whether the running task has used its share; if another task should run, it marks the current task as needing a reschedule. When the interrupt returns, the kernel sees the mark and calls `schedule()`, which switches to the other task. The interrupted task continues later from where it was interrupted.

See: [README.md](README.md), "Context switch"

</details>
<details>
<summary>What is kernel preemption?</summary>
Switching tasks while a task is running kernel code, not only when it returns to user mode or blocks. A preemptible kernel can preempt a task anywhere except where preemption is explicitly disabled, such as while a spinlock is held. This cuts latency, at some cost in throughput.

See: [README.md](README.md), "Context switch"

</details>
<details>
<summary>Which stack does an interrupt handler run on?</summary>
On x86_64, an interrupt from user mode first switches to the task's kernel stack (from `RSP0` in the TSS), and the kernel then switches to a separate per-CPU interrupt stack for the handler. A few exceptions that can happen at any time, such as the NMI, double fault, machine check and debug exceptions, always get their own stacks through the IST (Interrupt Stack Table).

See: the kernel documentation, [Kernel Stacks](https://docs.kernel.org/arch/x86/kernel-stacks.html)

</details>
<details>
<summary>What does the TSS still do on x86_64?</summary>
Hardware task switching is gone, but each CPU still has a Task State Segment. It holds the kernel stack pointer the CPU loads when an interrupt or exception arrives from user mode (`RSP0`), the IST stack pointers, and the I/O permission bitmap.

See: the kernel documentation, [Kernel Stacks](https://docs.kernel.org/arch/x86/kernel-stacks.html)

</details>
<details>
<summary>What does <code>iret</code> do?</summary>
It returns from an interrupt or exception on x86: it pops the instruction pointer, the code segment, the flags (including the interrupt flag) and, when returning to another privilege level, the stack pointer, which the CPU pushed when the interrupt arrived. The interrupted code continues as if nothing happened.

See: [README.md](README.md), "How this relates to the IDT"

</details>
<details>
<summary>What is a spurious interrupt?</summary>
An interrupt that arrives with no device that claims it, for example because a device lowered its line just before the CPU accepted it. The local APIC has a vector for them (`SPU` in `/proc/interrupts`). A line that keeps firing with no handler returning `IRQ_HANDLED` is eventually disabled by the kernel ("nobody cared").

See: [README.md](README.md), branch (1) of the tree

</details>
<details>
<summary>How does <code>copy_from_user()</code> survive a bad user address?</summary>
The kernel instructions that touch user memory are listed in an exception table. If one of them causes a page fault that cannot be fixed, the fault handler finds the instruction in the table and jumps to its fixup code instead of crashing, and the function returns an error, which becomes `-EFAULT` for the system call. The x86 code is in `arch/x86/mm/extable.c`.

See: [README.md](README.md), branch (2) of the tree

</details>
<details>
<summary>What is the difference between an oops and a panic?</summary>
An oops is the kernel's report of an error in kernel code, such as a bad pointer: it prints the registers and a stack trace and kills the task that was running, and the system may keep going in a damaged state. A panic stops the system. With `panic_on_oops=1`, every oops becomes a panic.

See: the kernel documentation, [Bug hunting](https://docs.kernel.org/admin-guide/bug-hunting.html)

</details>
<details>
<summary>How does <code>perf</code> sample where the CPU spends its time?</summary>
It programs a hardware performance counter, such as the cycle counter, to overflow after a set number of events. The overflow raises a performance monitoring interrupt (often an NMI on x86, so it can sample even code that runs with interrupts off), and the handler records the instruction pointer and, optionally, the stack.

See: [README.md](README.md), branch (1) of the tree

</details>
<details>
<summary>What is the magic SysRq key?</summary>
A key combination (Alt+SysRq+letter, or writing a letter to `/proc/sysrq-trigger`) that the kernel handles itself, even when user space is stuck: for example to sync disks, show the tasks, trigger a crash dump or reboot. On VMs and over serial consoles, it is sent as a break sequence.

See: the kernel documentation, [Linux Magic System Request Key Hacks](https://docs.kernel.org/admin-guide/sysrq.html)

</details>
<details>
<summary>What is in <code>ESR_EL1</code> on arm64?</summary>
The Exception Syndrome Register: when a synchronous exception arrives at EL1, its EC (exception class) field says what kind it is, such as a system call (`svc`), a data abort (a page fault on data) or an instruction abort, and the other fields give details. For aborts, `FAR_EL1` holds the faulting address.

See: [README.md](README.md), "The same idea on ARM64 (Graviton)"

</details>
<details>
<summary>What are the GIC's distributor, redistributors and ITS?</summary>
The distributor routes shared device interrupts (SPIs) to CPUs. Each CPU has a redistributor, which handles its private interrupts (SGIs and PPIs) and LPIs. The ITS (Interrupt Translation Service) turns an MSI write from a device into an LPI for a chosen CPU.

See: [README.md](README.md), "The same idea on ARM64 (Graviton)"

</details>
<details>
<summary>What happens to a CPU's interrupts when the CPU is taken offline?</summary>
Before the CPU stops, the kernel moves the interrupts it was handling to other online CPUs (managed interrupts of multi-queue devices are shut down instead), moves its tasks and timers away, and the CPU parks in firmware or in an idle loop. `echo 0 > /sys/devices/system/cpu/cpuN/online` does this.

See: [README.md](README.md), "IRQ (Interrupt Request)"

</details>
<details>
<summary>What are flow handlers in the generic IRQ layer?</summary>
Functions that handle the controller side of an interrupt according to its type, before and after the driver's handler runs: `handle_edge_irq()`, `handle_level_irq()` (which masks the line until the handler is done) and `handle_fasteoi_irq()` (which sends an EOI at the end), among others. They are in `kernel/irq/chip.c`.

See: the kernel documentation, [Linux generic IRQ handling](https://docs.kernel.org/core-api/genericirq.html)

</details>
<details>
<summary>What is <code>struct irq_desc</code>?</summary>
The kernel's descriptor of one IRQ: its flow handler, its interrupt controller (`struct irq_chip`), the list of driver handlers (`struct irqaction`), its affinity and its statistics. The descriptors are managed in `kernel/irq/irqdesc.c`, and `/proc/interrupts` is printed from them.

See: the kernel documentation, [Linux generic IRQ handling](https://docs.kernel.org/core-api/genericirq.html)

</details>
<details>
<summary>Where is the arm64 C code for exceptions and interrupts?</summary>
`arch/arm64/kernel/entry-common.c` is called from the vector table in `entry.S` and decides, from the exception class, which handler runs; `arch/arm64/kernel/traps.c` handles undefined instructions and other traps, and `arch/arm64/mm/fault.c` handles aborts (page faults).

See: [README.md](README.md), "The same idea on ARM64 (Graviton)"

</details>

---

[README.md](README.md) | [../README.md](../README.md)
