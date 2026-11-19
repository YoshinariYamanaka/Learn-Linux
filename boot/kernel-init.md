# Kernel Initialization: from `start_kernel` to PID 1 and `/etc/fstab`

The part of the Linux boot that every architecture shares. The architecture-specific entry code ends by calling `start_kernel()` in [init/main.c](https://github.com/torvalds/linux/blob/master/init/main.c): on x86_64 see [x86/kernel.md](x86/kernel.md), on arm64 see [arm/kernel.md](arm/kernel.md). From there until the first user-space process runs, the code is common. The last section follows PID 1 a little further, until it has mounted the file systems listed in `/etc/fstab`.

## Sources and scope

- Based on the current mainline kernel source: [init/main.c](https://github.com/torvalds/linux/blob/master/init/main.c), and [arch/x86/kernel/setup.c](https://github.com/torvalds/linux/blob/master/arch/x86/kernel/setup.c) and [arch/arm64/kernel/setup.c](https://github.com/torvalds/linux/blob/master/arch/arm64/kernel/setup.c) for `setup_arch()`.
- `setup_arch()` is the one architecture-specific step. The details given below are the x86 ones; arm64 does the same kind of work from the device tree or ACPI tables.

## Overview

Time runs from top to bottom. Each column is one participant: the boot CPU, which runs everything as PID 0 at first, the first two kernel threads, PID 1 and PID 2, the other CPUs, and the file systems mounted at `/` and below it. An arrow means that one participant starts or changes another, and a box on a column is work that participant does by itself. A box labeled **par** holds work that runs at the same time: each part between its dashed lines runs in parallel with the others, and the line after the box waits until all of them are done. Without such a box, the steps run one after another. The first two steps have no **par** box, because only one CPU runs. In each section below, the same diagram is shown with that step highlighted. [Serial and parallel](README.md#serial-and-parallel) in the README shows the same on a time line.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "actorBkg": "#4F81BD", "actorBorder": "#2f5f99", "actorTextColor": "#ffffff", "actorLineColor": "#94a3b8", "signalColor": "#334155", "signalTextColor": "#1e293b", "noteBkgColor": "#f1f5f9", "noteBorderColor": "#94a3b8", "noteTextColor": "#1e293b", "labelBoxBkgColor": "#ffffff", "labelBoxBorderColor": "#64748b", "labelTextColor": "#1e293b", "loopTextColor": "#1e293b", "activationBkgColor": "#dbeafe", "activationBorderColor": "#3b82f6", "sequenceNumberColor": "#ffffff", "fontSize": "16px"}, "sequence": {"mirrorActors": false, "messageMargin": 28, "noteMargin": 8, "actorMargin": 24, "width": 120, "boxMargin": 6}}}%%
sequenceDiagram
  participant P0 as Boot CPU<br/>PID 0
  participant P1 as PID 1
  participant P2 as PID 2<br/>kthreadd
  participant CPUS as Other CPUs
  participant FS as File system at /
  rect rgb(255, 255, 255)
    Note over P0,FS: 1. start_kernel: one CPU, one task, serial
    Note right of P0: setup_arch: memory<br/>map, page tables
    Note right of P0: memory allocators,<br/>exception handlers
    Note right of P0: scheduler,<br/>interrupts, timers,<br/>console
    P0->>FS: mount nullfs, then<br/>rootfs on it (empty)
    Note over P0,FS: 2. rest_init: still one CPU, the tasks take turns
    P0->>P1: create the kernel<br/>thread kernel_init
    P0->>P2: create kthreadd
    Note right of P0: become the idle task
    Note over P0,FS: 3. kernel_init: parallel from here
    P1->>CPUS: smp_init: start the<br/>other CPUs
    par PID 1, in order
      Note right of P1: do_basic_setup:<br/>built-in drivers<br/>(initcalls in order)
    and background, any CPU
      CPUS->>FS: unpack the initramfs<br/>into rootfs
    and
      Note right of CPUS: async probe,<br/>kworkers, page init
    and
      Note right of P2: create kernel<br/>threads on request
    end
    Note right of P1: wait for all of it,<br/>free the boot-only<br/>memory
    P1->>FS: execute /init from<br/>rootfs
    Note over P1: PID 1 is now a user-<br/>space program
    Note over P0,FS: 4. The root file system: systemd in the initramfs
    par units in parallel
      Note right of P1: udev loads the<br/>drivers of each<br/>device
    and
      Note right of P1: wait for the root=<br/>device
    end
    P1->>FS: mount the real root<br/>at /sysroot
    P1->>FS: switch root: the<br/>real root becomes /
    Note right of P1: execute systemd from<br/>the real root
    Note over P1: PID 1 is systemd
    Note over P0,FS: 5. /etc/fstab: systemd, units in parallel
    Note right of P1: read /etc/fstab,<br/>make one mount unit<br/>per line
    P1->>FS: check the root<br/>(fsck), remount /<br/>with its fstab<br/>options
    par per file system
      P1->>FS: check and mount<br/>/boot
    and
      P1->>FS: check and mount<br/>/home
    and
      P1->>FS: turn on swap
    end
    Note over P1: local-fs.target<br/>reached
  end
```

## 1. `start_kernel`: generic initialization

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "actorBkg": "#4F81BD", "actorBorder": "#2f5f99", "actorTextColor": "#ffffff", "actorLineColor": "#94a3b8", "signalColor": "#334155", "signalTextColor": "#1e293b", "noteBkgColor": "#f1f5f9", "noteBorderColor": "#94a3b8", "noteTextColor": "#1e293b", "labelBoxBkgColor": "#ffffff", "labelBoxBorderColor": "#64748b", "labelTextColor": "#1e293b", "loopTextColor": "#1e293b", "activationBkgColor": "#dbeafe", "activationBorderColor": "#3b82f6", "sequenceNumberColor": "#ffffff", "fontSize": "16px"}, "sequence": {"mirrorActors": false, "messageMargin": 28, "noteMargin": 8, "actorMargin": 24, "width": 120, "boxMargin": 6}}}%%
sequenceDiagram
  participant P0 as Boot CPU<br/>PID 0
  participant P1 as PID 1
  participant P2 as PID 2<br/>kthreadd
  participant CPUS as Other CPUs
  participant FS as File system at /
  rect rgb(255, 255, 255)
  rect rgb(207, 226, 243)
    Note over P0,FS: 1. start_kernel: one CPU, one task, serial
    Note right of P0: setup_arch: memory<br/>map, page tables
    Note right of P0: memory allocators,<br/>exception handlers
    Note right of P0: scheduler,<br/>interrupts, timers,<br/>console
    P0->>FS: mount nullfs, then<br/>rootfs on it (empty)
  end
    Note over P0,FS: 2. rest_init: still one CPU, the tasks take turns
    P0->>P1: create the kernel<br/>thread kernel_init
    P0->>P2: create kthreadd
    Note right of P0: become the idle task
    Note over P0,FS: 3. kernel_init: parallel from here
    P1->>CPUS: smp_init: start the<br/>other CPUs
    par PID 1, in order
      Note right of P1: do_basic_setup:<br/>built-in drivers<br/>(initcalls in order)
    and background, any CPU
      CPUS->>FS: unpack the initramfs<br/>into rootfs
    and
      Note right of CPUS: async probe,<br/>kworkers, page init
    and
      Note right of P2: create kernel<br/>threads on request
    end
    Note right of P1: wait for all of it,<br/>free the boot-only<br/>memory
    P1->>FS: execute /init from<br/>rootfs
    Note over P1: PID 1 is now a user-<br/>space program
    Note over P0,FS: 4. The root file system: systemd in the initramfs
    par units in parallel
      Note right of P1: udev loads the<br/>drivers of each<br/>device
    and
      Note right of P1: wait for the root=<br/>device
    end
    P1->>FS: mount the real root<br/>at /sysroot
    P1->>FS: switch root: the<br/>real root becomes /
    Note right of P1: execute systemd from<br/>the real root
    Note over P1: PID 1 is systemd
    Note over P0,FS: 5. /etc/fstab: systemd, units in parallel
    Note right of P1: read /etc/fstab,<br/>make one mount unit<br/>per line
    P1->>FS: check the root<br/>(fsck), remount /<br/>with its fstab<br/>options
    par per file system
      P1->>FS: check and mount<br/>/boot
    and
      P1->>FS: check and mount<br/>/home
    and
      P1->>FS: turn on swap
    end
    Note over P1: local-fs.target<br/>reached
  end
```

`start_kernel()` in [init/main.c](https://github.com/torvalds/linux/blob/master/init/main.c) is shared by all architectures. It runs on the boot CPU only, with interrupts off for most of the way. In order, the main steps are:

- **Architecture setup**: `setup_arch()` does the x86-specific work: reads the e820 memory map into memblock (the early memory allocator), reserves the initrd, sets up early `ioremap`, parses ACPI and DMI tables, reads the SMP configuration, and builds the final kernel page tables
- **Command line and per-CPU data**: `setup_command_line()`, `parse_early_param()` and `parse_args()` process the kernel command line, printed as `Kernel command line:`. `setup_per_cpu_areas()` allocates each CPU's private data
- **Traps and memory**: `trap_init()` installs the exception handlers. `mm_core_init()` hands memory from memblock to the page allocator and sets up the slab allocator
- **Scheduler and RCU**: `sched_init()` and `rcu_init()`
- **Interrupts and time**: `early_irq_init()`, `tick_init()`, `timers_init()`, `hrtimers_init()`, `softirq_init()`, `timekeeping_init()` and `time_init()`. Then `local_irq_enable()` turns interrupts on
- **Console**: `console_init()` brings up the console, so boot messages can be shown
- **Processes, files and cgroups**: `fork_init()`, `cred_init()`, `vfs_caches_init()`, `signals_init()`, `proc_root_init()`, `cgroup_init()` and others
- **The rest**: `rest_init()`. Code from here on is not freed after boot

## 2. `rest_init`: the first threads

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "actorBkg": "#4F81BD", "actorBorder": "#2f5f99", "actorTextColor": "#ffffff", "actorLineColor": "#94a3b8", "signalColor": "#334155", "signalTextColor": "#1e293b", "noteBkgColor": "#f1f5f9", "noteBorderColor": "#94a3b8", "noteTextColor": "#1e293b", "labelBoxBkgColor": "#ffffff", "labelBoxBorderColor": "#64748b", "labelTextColor": "#1e293b", "loopTextColor": "#1e293b", "activationBkgColor": "#dbeafe", "activationBorderColor": "#3b82f6", "sequenceNumberColor": "#ffffff", "fontSize": "16px"}, "sequence": {"mirrorActors": false, "messageMargin": 28, "noteMargin": 8, "actorMargin": 24, "width": 120, "boxMargin": 6}}}%%
sequenceDiagram
  participant P0 as Boot CPU<br/>PID 0
  participant P1 as PID 1
  participant P2 as PID 2<br/>kthreadd
  participant CPUS as Other CPUs
  participant FS as File system at /
  rect rgb(255, 255, 255)
    Note over P0,FS: 1. start_kernel: one CPU, one task, serial
    Note right of P0: setup_arch: memory<br/>map, page tables
    Note right of P0: memory allocators,<br/>exception handlers
    Note right of P0: scheduler,<br/>interrupts, timers,<br/>console
    P0->>FS: mount nullfs, then<br/>rootfs on it (empty)
  rect rgb(207, 226, 243)
    Note over P0,FS: 2. rest_init: still one CPU, the tasks take turns
    P0->>P1: create the kernel<br/>thread kernel_init
    P0->>P2: create kthreadd
    Note right of P0: become the idle task
  end
    Note over P0,FS: 3. kernel_init: parallel from here
    P1->>CPUS: smp_init: start the<br/>other CPUs
    par PID 1, in order
      Note right of P1: do_basic_setup:<br/>built-in drivers<br/>(initcalls in order)
    and background, any CPU
      CPUS->>FS: unpack the initramfs<br/>into rootfs
    and
      Note right of CPUS: async probe,<br/>kworkers, page init
    and
      Note right of P2: create kernel<br/>threads on request
    end
    Note right of P1: wait for all of it,<br/>free the boot-only<br/>memory
    P1->>FS: execute /init from<br/>rootfs
    Note over P1: PID 1 is now a user-<br/>space program
    Note over P0,FS: 4. The root file system: systemd in the initramfs
    par units in parallel
      Note right of P1: udev loads the<br/>drivers of each<br/>device
    and
      Note right of P1: wait for the root=<br/>device
    end
    P1->>FS: mount the real root<br/>at /sysroot
    P1->>FS: switch root: the<br/>real root becomes /
    Note right of P1: execute systemd from<br/>the real root
    Note over P1: PID 1 is systemd
    Note over P0,FS: 5. /etc/fstab: systemd, units in parallel
    Note right of P1: read /etc/fstab,<br/>make one mount unit<br/>per line
    P1->>FS: check the root<br/>(fsck), remount /<br/>with its fstab<br/>options
    par per file system
      P1->>FS: check and mount<br/>/boot
    and
      P1->>FS: check and mount<br/>/home
    and
      P1->>FS: turn on swap
    end
    Note over P1: local-fs.target<br/>reached
  end
```

- Starts the kernel thread that runs `kernel_init()`. It is created first so that it gets PID 1, and is pinned to the boot CPU for now.
- Starts `kthreadd`, PID 2, the thread that creates all other kernel threads.
- Signals `kernel_init()` that `kthreadd` is ready.
- The boot CPU's own thread becomes the idle task (PID 0) and enters the idle loop (`cpu_startup_entry`).

## 3. `kernel_init`: from kernel to user space

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "actorBkg": "#4F81BD", "actorBorder": "#2f5f99", "actorTextColor": "#ffffff", "actorLineColor": "#94a3b8", "signalColor": "#334155", "signalTextColor": "#1e293b", "noteBkgColor": "#f1f5f9", "noteBorderColor": "#94a3b8", "noteTextColor": "#1e293b", "labelBoxBkgColor": "#ffffff", "labelBoxBorderColor": "#64748b", "labelTextColor": "#1e293b", "loopTextColor": "#1e293b", "activationBkgColor": "#dbeafe", "activationBorderColor": "#3b82f6", "sequenceNumberColor": "#ffffff", "fontSize": "16px"}, "sequence": {"mirrorActors": false, "messageMargin": 28, "noteMargin": 8, "actorMargin": 24, "width": 120, "boxMargin": 6}}}%%
sequenceDiagram
  participant P0 as Boot CPU<br/>PID 0
  participant P1 as PID 1
  participant P2 as PID 2<br/>kthreadd
  participant CPUS as Other CPUs
  participant FS as File system at /
  rect rgb(255, 255, 255)
    Note over P0,FS: 1. start_kernel: one CPU, one task, serial
    Note right of P0: setup_arch: memory<br/>map, page tables
    Note right of P0: memory allocators,<br/>exception handlers
    Note right of P0: scheduler,<br/>interrupts, timers,<br/>console
    P0->>FS: mount nullfs, then<br/>rootfs on it (empty)
    Note over P0,FS: 2. rest_init: still one CPU, the tasks take turns
    P0->>P1: create the kernel<br/>thread kernel_init
    P0->>P2: create kthreadd
    Note right of P0: become the idle task
  rect rgb(207, 226, 243)
    Note over P0,FS: 3. kernel_init: parallel from here
    P1->>CPUS: smp_init: start the<br/>other CPUs
    par PID 1, in order
      Note right of P1: do_basic_setup:<br/>built-in drivers<br/>(initcalls in order)
    and background, any CPU
      CPUS->>FS: unpack the initramfs<br/>into rootfs
    and
      Note right of CPUS: async probe,<br/>kworkers, page init
    and
      Note right of P2: create kernel<br/>threads on request
    end
    Note right of P1: wait for all of it,<br/>free the boot-only<br/>memory
    P1->>FS: execute /init from<br/>rootfs
    Note over P1: PID 1 is now a user-<br/>space program
  end
    Note over P0,FS: 4. The root file system: systemd in the initramfs
    par units in parallel
      Note right of P1: udev loads the<br/>drivers of each<br/>device
    and
      Note right of P1: wait for the root=<br/>device
    end
    P1->>FS: mount the real root<br/>at /sysroot
    P1->>FS: switch root: the<br/>real root becomes /
    Note right of P1: execute systemd from<br/>the real root
    Note over P1: PID 1 is systemd
    Note over P0,FS: 5. /etc/fstab: systemd, units in parallel
    Note right of P1: read /etc/fstab,<br/>make one mount unit<br/>per line
    P1->>FS: check the root<br/>(fsck), remount /<br/>with its fstab<br/>options
    par per file system
      P1->>FS: check and mount<br/>/boot
    and
      P1->>FS: check and mount<br/>/home
    and
      P1->>FS: turn on swap
    end
    Note over P1: local-fs.target<br/>reached
  end
```

`kernel_init()` waits until `kthreadd` is ready, then calls `kernel_init_freeable()`:

- `smp_prepare_cpus()` and `smp_init()` start the other CPUs. Until now only the boot CPU was running
- `sched_init_smp()` lets the scheduler use all CPUs
- `do_basic_setup()` initializes the driver model and runs every built-in initcall (`do_initcalls()`), which is where built-in drivers and subsystems initialize
- waits for the initramfs to be unpacked, and opens `/dev/console` as standard input, output and error for the first process
- if the initramfs has no `/init` (or the `rdinit=` program), `prepare_namespace()` mounts the root file system given by `root=` (see section 4)
  Back in `kernel_init()`:
- waits for the remaining asynchronous init work, then frees the memory used by `__init` code and data. The kernel prints `Freeing unused kernel image (initmem) memory:`
- marks the kernel's read-only data read-only and sets the system state to `SYSTEM_RUNNING`
- runs the first user-space program, in this order:
  1. `/init` in the initramfs, or the program given by `rdinit=`. If it fails, the kernel goes on to the next item
  2. the program given by `init=`, if there is one. If it fails, the kernel panics with `Requested init ... failed`
  3. otherwise, the default set at build time (`CONFIG_DEFAULT_INIT`)
  4. then `/sbin/init`, `/etc/init`, `/bin/init` and `/bin/sh`, until one runs
- if none of them runs, the kernel panics with `No working init found.`
- before each attempt, it prints `Run /init as init process` (or the path it tries). Once one runs, PID 1 is a user-space program, usually systemd

## 4. The root file system

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "actorBkg": "#4F81BD", "actorBorder": "#2f5f99", "actorTextColor": "#ffffff", "actorLineColor": "#94a3b8", "signalColor": "#334155", "signalTextColor": "#1e293b", "noteBkgColor": "#f1f5f9", "noteBorderColor": "#94a3b8", "noteTextColor": "#1e293b", "labelBoxBkgColor": "#ffffff", "labelBoxBorderColor": "#64748b", "labelTextColor": "#1e293b", "loopTextColor": "#1e293b", "activationBkgColor": "#dbeafe", "activationBorderColor": "#3b82f6", "sequenceNumberColor": "#ffffff", "fontSize": "16px"}, "sequence": {"mirrorActors": false, "messageMargin": 28, "noteMargin": 8, "actorMargin": 24, "width": 120, "boxMargin": 6}}}%%
sequenceDiagram
  participant P0 as Boot CPU<br/>PID 0
  participant P1 as PID 1
  participant P2 as PID 2<br/>kthreadd
  participant CPUS as Other CPUs
  participant FS as File system at /
  rect rgb(255, 255, 255)
    Note over P0,FS: 1. start_kernel: one CPU, one task, serial
    Note right of P0: setup_arch: memory<br/>map, page tables
    Note right of P0: memory allocators,<br/>exception handlers
    Note right of P0: scheduler,<br/>interrupts, timers,<br/>console
    P0->>FS: mount nullfs, then<br/>rootfs on it (empty)
    Note over P0,FS: 2. rest_init: still one CPU, the tasks take turns
    P0->>P1: create the kernel<br/>thread kernel_init
    P0->>P2: create kthreadd
    Note right of P0: become the idle task
    Note over P0,FS: 3. kernel_init: parallel from here
    P1->>CPUS: smp_init: start the<br/>other CPUs
    par PID 1, in order
      Note right of P1: do_basic_setup:<br/>built-in drivers<br/>(initcalls in order)
    and background, any CPU
      CPUS->>FS: unpack the initramfs<br/>into rootfs
    and
      Note right of CPUS: async probe,<br/>kworkers, page init
    and
      Note right of P2: create kernel<br/>threads on request
    end
    Note right of P1: wait for all of it,<br/>free the boot-only<br/>memory
    P1->>FS: execute /init from<br/>rootfs
    Note over P1: PID 1 is now a user-<br/>space program
  rect rgb(207, 226, 243)
    Note over P0,FS: 4. The root file system: systemd in the initramfs
    par units in parallel
      Note right of P1: udev loads the<br/>drivers of each<br/>device
    and
      Note right of P1: wait for the root=<br/>device
    end
    P1->>FS: mount the real root<br/>at /sysroot
    P1->>FS: switch root: the<br/>real root becomes /
    Note right of P1: execute systemd from<br/>the real root
    Note over P1: PID 1 is systemd
  end
    Note over P0,FS: 5. /etc/fstab: systemd, units in parallel
    Note right of P1: read /etc/fstab,<br/>make one mount unit<br/>per line
    P1->>FS: check the root<br/>(fsck), remount /<br/>with its fstab<br/>options
    par per file system
      P1->>FS: check and mount<br/>/boot
    and
      P1->>FS: check and mount<br/>/home
    and
      P1->>FS: turn on swap
    end
    Note over P1: local-fs.target<br/>reached
  end
```

The root file system is the file system mounted at `/`. It holds `/sbin/init`, the libraries, `/etc` and the rest of the system. The kernel does not start with it; it reaches it in steps.

### rootfs: the kernel's first root

- From early boot, the kernel always has a root called rootfs: an in-memory file system. It is tmpfs if `CONFIG_TMPFS` is enabled and the command line has no `root=` (or has `rootfstype=tmpfs`); otherwise it is ramfs. Most distributions pass `root=`, so their rootfs is ramfs.
- In current kernels, the true root of the file system tree is an empty, read-only file system called nullfs, and rootfs is mounted on top of it. This lets the real root file system be swapped in later with `pivot_root()`.
- Most systems put the real root file system over rootfs and never use rootfs again. An empty rootfs takes almost no memory.

### initramfs: the first contents of rootfs

- An initramfs is a compressed cpio archive (cpio is an archive format like tar, but simpler). The kernel unpacks it into rootfs during boot.
- It can be built into the kernel image, or loaded by the bootloader as a separate file. Distributions usually build it with a tool such as dracut or initramfs-tools and ship it as a separate file, such as `/boot/initramfs-<version>.img` or `/boot/initrd.img-<version>`. Files in the separate archive override the built-in one.
- Unpacking runs in the background, as an initcall (`populate_rootfs`). `kernel_init_freeable()` waits for it to finish before it looks for `/init`. For a separate archive the kernel prints `Unpacking initramfs...`, or `Trying to unpack rootfs image as initramfs...` on kernels that still support the old RAM disk (`CONFIG_BLK_DEV_RAM`).
- The older initrd was a file system image (ext2, for example) in a RAM disk block device. initramfs replaced it, but the bootloader and the tools still often use the name initrd for both.

### Two ways to reach the real root

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#ffffff", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#cbd5e1", "titleColor": "#334155"}}}%%
flowchart TB
  U["The initramfs is unpacked into rootfs"]
  Q{"/init, or the rdinit= program, in rootfs?"}
  I1["The kernel runs /init as PID 1"]
  I2["/init loads drivers, waits for the root= device"]
  I3["Mounts the root, at /sysroot with systemd"]
  I4["Switches root to it"]
  I5["systemd from the root partition<br/>takes over PID 1"]
  K1["prepare_namespace: waits for the root= device"]
  K2["Mounts the root at /root<br/>rootfstype=, rootflags=, ro or rw"]
  K3["pivot_root, unmounts rootfs"]
  K4["The kernel runs /sbin/init or init="]
  U --> Q
  Q -- "yes: most distributions" --> I1 --> I2 --> I3 --> I4 --> I5
  Q -- "no" --> K1 --> K2 --> K3 --> K4
  style U fill:#4F81BD,color:#ffffff
  style I1 fill:#4F81BD,color:#ffffff
  style K1 fill:#4F81BD,color:#ffffff
  style K2 fill:#4F81BD,color:#ffffff
  style K3 fill:#4F81BD,color:#ffffff
  style K4 fill:#4F81BD,color:#ffffff
  style I2 fill:#4BACC6,color:#ffffff
  style I3 fill:#4BACC6,color:#ffffff
  style I4 fill:#4BACC6,color:#ffffff
  style I5 fill:#4BACC6,color:#ffffff
  classDef plain fill:#ffffff,stroke:#94a3b8,color:#1e293b
  class Q plain
```

After unpacking, `kernel_init()` takes one of two paths, depending on whether rootfs now contains `/init` (or the program named by `rdinit=`). In the diagram, dark blue is work done by the kernel, and light blue is work done in user space by `/init` and systemd. The sequence diagrams above show the left path.
**`/init` exists (most distributions):**

- The kernel runs `/init` from the initramfs as PID 1. From here, user space finds and mounts the real root, not the kernel.
- `/init` loads the drivers needed to reach the root device: the storage controller, and any RAID, LVM, encryption or network storage. It then waits for the device given by `root=` on the command line, often written as `root=UUID=...`.
- With systemd in the initramfs (the usual setup with dracut), the root is mounted at `/sysroot`. `initrd-parse-etc.service` then reads `/sysroot/etc/fstab` and mounts below `/sysroot` the entries that must be there before the switch: a separate `/usr`, and entries with the `x-initrd.mount` option. `initrd-switch-root.service` then switches the root to `/sysroot` and runs the real system's systemd, which keeps PID 1.
- The switch makes the real root file system `/`, frees the initramfs contents, and runs the real init. The kernel documentation's preferred method is `pivot_root()` followed by unmounting the old root. systemd uses `pivot_root()` when it can; the `switch_root` tool from util-linux instead moves the new root onto `/` and changes into it.
  **No `/init` (no initramfs, or one without `/init`):**
- The kernel mounts the root itself, in `prepare_namespace()` in [init/do_mounts.c](https://github.com/torvalds/linux/blob/master/init/do_mounts.c):
  1. waits `rootdelay=` seconds if given, and for the devices that are still being probed
  2. reads the device named by `root=`, and waits for it to appear if `rootwait` is given
  3. mounts it at `/root`, with the file system type from `rootfstype=` (otherwise it tries each known type), the options from `rootflags=`, and read-only with `ro` or read-write with `rw`. The kernel prints `VFS: Mounted root (ext4 filesystem) readonly on device 259:1.` or similar
  4. mounts devtmpfs on `/dev` of the new root, so device files exist, if the kernel is built with `CONFIG_DEVTMPFS_MOUNT`
  5. makes the new root `/` with `pivot_root()`, unmounts rootfs, and prints `VFS: Pivoted into new rootfs`
- `kernel_init()` then runs `/sbin/init` (or `init=`) from the real root file system.
- Because the kernel cannot load modules from a disk it has not mounted yet, this path only works if the drivers for the root device and its file system are built into the kernel.

### Kernel command line options for the root file system

| Option        | Meaning                                                                                                                      |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `root=`       | The root device, for example `/dev/nvme0n1p1`, `UUID=...` or `PARTUUID=...`                                                  |
| `rootfstype=` | The file system type of the root device, for example `ext4` or `xfs`                                                         |
| `rootflags=`  | Mount options for the root file system                                                                                       |
| `ro` / `rw`   | Mount the root read-only or read-write. Many distributions mount it `ro` first and remount it `rw` after a file system check |
| `rootwait`    | Wait as long as needed for the root device to appear, for example for slow USB or network devices                            |
| `rootdelay=`  | Wait this many seconds before mounting the root                                                                              |
| `rdinit=`     | The program to run from the initramfs instead of `/init`                                                                     |
| `init=`       | The program to run from the real root file system instead of `/sbin/init`                                                    |

## 5. `/etc/fstab`: the other file systems

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "actorBkg": "#4F81BD", "actorBorder": "#2f5f99", "actorTextColor": "#ffffff", "actorLineColor": "#94a3b8", "signalColor": "#334155", "signalTextColor": "#1e293b", "noteBkgColor": "#f1f5f9", "noteBorderColor": "#94a3b8", "noteTextColor": "#1e293b", "labelBoxBkgColor": "#ffffff", "labelBoxBorderColor": "#64748b", "labelTextColor": "#1e293b", "loopTextColor": "#1e293b", "activationBkgColor": "#dbeafe", "activationBorderColor": "#3b82f6", "sequenceNumberColor": "#ffffff", "fontSize": "16px"}, "sequence": {"mirrorActors": false, "messageMargin": 28, "noteMargin": 8, "actorMargin": 24, "width": 120, "boxMargin": 6}}}%%
sequenceDiagram
  participant P0 as Boot CPU<br/>PID 0
  participant P1 as PID 1
  participant P2 as PID 2<br/>kthreadd
  participant CPUS as Other CPUs
  participant FS as File system at /
  rect rgb(255, 255, 255)
    Note over P0,FS: 1. start_kernel: one CPU, one task, serial
    Note right of P0: setup_arch: memory<br/>map, page tables
    Note right of P0: memory allocators,<br/>exception handlers
    Note right of P0: scheduler,<br/>interrupts, timers,<br/>console
    P0->>FS: mount nullfs, then<br/>rootfs on it (empty)
    Note over P0,FS: 2. rest_init: still one CPU, the tasks take turns
    P0->>P1: create the kernel<br/>thread kernel_init
    P0->>P2: create kthreadd
    Note right of P0: become the idle task
    Note over P0,FS: 3. kernel_init: parallel from here
    P1->>CPUS: smp_init: start the<br/>other CPUs
    par PID 1, in order
      Note right of P1: do_basic_setup:<br/>built-in drivers<br/>(initcalls in order)
    and background, any CPU
      CPUS->>FS: unpack the initramfs<br/>into rootfs
    and
      Note right of CPUS: async probe,<br/>kworkers, page init
    and
      Note right of P2: create kernel<br/>threads on request
    end
    Note right of P1: wait for all of it,<br/>free the boot-only<br/>memory
    P1->>FS: execute /init from<br/>rootfs
    Note over P1: PID 1 is now a user-<br/>space program
    Note over P0,FS: 4. The root file system: systemd in the initramfs
    par units in parallel
      Note right of P1: udev loads the<br/>drivers of each<br/>device
    and
      Note right of P1: wait for the root=<br/>device
    end
    P1->>FS: mount the real root<br/>at /sysroot
    P1->>FS: switch root: the<br/>real root becomes /
    Note right of P1: execute systemd from<br/>the real root
    Note over P1: PID 1 is systemd
  rect rgb(207, 226, 243)
    Note over P0,FS: 5. /etc/fstab: systemd, units in parallel
    Note right of P1: read /etc/fstab,<br/>make one mount unit<br/>per line
    P1->>FS: check the root<br/>(fsck), remount /<br/>with its fstab<br/>options
    par per file system
      P1->>FS: check and mount<br/>/boot
    and
      P1->>FS: check and mount<br/>/home
    and
      P1->>FS: turn on swap
    end
    Note over P1: local-fs.target<br/>reached
  end
  end
```

This step is not part of the kernel's boot anymore: it is work that PID 1 does in user space. It is here because it finishes the file system tree that the earlier steps started.
The kernel never reads `/etc/fstab`. It mounts only the root (or leaves that to `/init`), from `root=` on the command line. The other file systems, such as `/boot`, `/boot/efi`, `/home`, swap and network file systems, are mounted by PID 1 after the switch to the real root, from the list in `/etc/fstab`.
Each line of `/etc/fstab` describes one file system in six fields:

```
UUID=1234-ABCD  /boot/efi  vfat  defaults,umask=0077  0  2
```

- the device: a path, or `UUID=`, `LABEL=`, `PARTUUID=`
- the mount point
- the file system type
- the mount options, for example `defaults`, `ro`, `noatime`, and `noauto` to skip it at boot or `nofail` to boot on even if it fails
- the dump field, read only by the old `dump` backup tool, and usually `0`
- the check order (passno): `1` for the root, `2` for the others to check, `0` for no check

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#ffffff", "primaryBorderColor": "#94a3b8", "primaryTextColor": "#1e293b", "textColor": "#1e293b", "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#cbd5e1", "titleColor": "#334155"}}}%%
flowchart TB
  F[("/etc/fstab<br/>on the real root")]
  G["systemd-fstab-generator<br/>runs when systemd starts"]
  subgraph U["Units, one per line"]
    direction LR
    R["-.mount: /<br/>systemd-remount-fs applies its options"]
    B["boot.mount"]
    H["home.mount"]
    S["dev-nvme0n1p3.swap"]
  end
  C["systemd-fsck@ and systemd-fsck-root<br/>for lines with passno > 0"]
  L(["local-fs.target and swap.target<br/>all local file systems and swap ready"])
  F --> G --> U
  C -- "before mounting" --> U
  U --> L
  classDef file fill:#4BACC6,stroke:#3a8fa6,color:#ffffff
  classDef prog fill:#4F81BD,stroke:#2f5f99,color:#ffffff
  classDef unit fill:#ffffff,stroke:#94a3b8,color:#1e293b
  class F file
  class G,C prog
  class R,B,H,S,L unit
  style U fill:#f8fafc,stroke:#cbd5e1,color:#334155
```

With systemd:

- **systemd-fstab-generator** runs early, when systemd starts, and turns each line into a unit: a `.mount` unit named after the mount point (`/home` becomes `home.mount`, `/` becomes `-.mount`), or a `.swap` unit, which belongs to `swap.target`. Network file systems (`_netdev`, or types such as `nfs`) go to `remote-fs.target` instead.
- **systemd-fsck-root.service** checks the root, unless the initramfs already did, and **systemd-fsck@.service** checks the other file systems whose passno is greater than zero. fsck itself decides whether a full check is needed.
- **systemd-remount-fs.service** applies the options in `/etc/fstab` to the root, which was mounted earlier with the options from the command line. This is how a root mounted `ro` at boot becomes read-write, if its `/etc/fstab` line says `rw` or `defaults`.
- The mount units then mount their file systems. When all local ones are mounted, `local-fs.target` is reached, and the boot goes on to `sysinit.target` and the services.
- If a mount without `nofail` fails, systemd goes to `emergency.target`, which gives a root shell on the console. A wrong UUID in `/etc/fstab` is a common cause.
  Without systemd, the init scripts mount the same list, usually with `mount -a`, after checking the file systems with `fsck -A`.

## Observing it on a running system

| Command                                                     | What it shows                                                                          |
| ----------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `dmesg \| grep -i 'Kernel command line'`                    | The command line after the bootloader and bootconfig, printed during `start_kernel()`  |
| `dmesg \| grep -E 'Freeing unused kernel\|as init process'` | The end of the kernel's initialization and the start of PID 1                          |
| `cat /proc/cmdline`                                         | The command line the kernel booted with                                                |
| `ps -o pid,comm -p 1,2`                                     | PID 1 (`systemd` or `init`) and PID 2 (`kthreadd`)                                     |
| `findmnt /`                                                 | The device, file system type and options of the real root file system                  |
| `dmesg \| grep -E 'initramfs\|VFS: '`                       | Unpacking of the initramfs, and the root mount when the kernel mounted the root itself |
| `lsinitrd` (dracut) or `lsinitramfs` (Debian, Ubuntu)       | The files inside the initramfs, including `/init`                                      |
| `journalctl -b \| grep -i 'switch root'`                    | The switch from the initramfs to the real root, on systemd systems                     |
| `cat /etc/fstab` and `findmnt --fstab`                      | The file systems to mount at boot                                                      |
| `systemctl list-units --type=mount,swap`                    | The mount and swap units made from `/etc/fstab`                                        |
| `systemctl status systemd-remount-fs systemd-fsck-root`     | Whether the root was checked and remounted with its fstab options                      |

## References

- The Linux kernel source: [init/main.c](https://github.com/torvalds/linux/blob/master/init/main.c), [arch/x86/kernel/setup.c](https://github.com/torvalds/linux/blob/master/arch/x86/kernel/setup.c), [arch/arm64/kernel/setup.c](https://github.com/torvalds/linux/blob/master/arch/arm64/kernel/setup.c)
- The Linux kernel, [Explaining the "No working init found." boot hang message](https://docs.kernel.org/admin-guide/init.html)
- The Linux kernel, [Ramfs, rootfs and initramfs](https://docs.kernel.org/filesystems/ramfs-rootfs-initramfs.html)
- The Linux kernel source: [init/do_mounts.c](https://github.com/torvalds/linux/blob/master/init/do_mounts.c) (mounting the root), [init/initramfs.c](https://github.com/torvalds/linux/blob/master/init/initramfs.c) (unpacking the initramfs)
- systemd, [bootup(7)](https://www.freedesktop.org/software/systemd/man/latest/bootup.html) (the boot in the initrd and the switch to the real root)
- [fstab(5)](https://man7.org/linux/man-pages/man5/fstab.5.html)
- systemd, [systemd-fstab-generator(8)](https://www.freedesktop.org/software/systemd/man/latest/systemd-fstab-generator.html), [systemd.mount(5)](https://www.freedesktop.org/software/systemd/man/latest/systemd.mount.html), [systemd-fsck@.service(8)](https://www.freedesktop.org/software/systemd/man/latest/systemd-fsck@.service.html), [systemd-remount-fs.service(8)](https://www.freedesktop.org/software/systemd/man/latest/systemd-remount-fs.service.html)

---

[x86/kernel.md](x86/kernel.md) | [arm/kernel.md](arm/kernel.md) | [README.md](README.md)
