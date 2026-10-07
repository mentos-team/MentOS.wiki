This page teaches you how MentOS is organized and why it's designed this way.

**Important:** All file paths and source code references in this document point to the actual MentOS repository structure. You can explore these files in the MentOS source tree starting from the project root directory.

## How to Think About an Operating System

An operating system has three main jobs:

1. **Manage hardware** - Control CPU, memory, disk, keyboard, screen
2. **Isolate programs** - Keep programs from crashing each other
3. **Provide services** - Give programs easy ways to do hard things (like reading files)

To do this, MentOS is split into layers:

```text
┌─────────────────────────────────────────────┐
│  User Programs (ring 3 - restricted)        │  ← What you interact with
│  shell, ls, cat, ps, etc.                   │
├─────────────────────────────────────────────┤
│  C Library                                  │  ← Makes syscalls easy
│  printf, malloc, fork, read, write          │
├─────────────────────────────────────────────┤
│  System Call Interface (INT 0x80)           │  ← The gate between user/kernel
├─────────────────────────────────────────────┤
│  Kernel (ring 0 - full control)             │  ← The actual OS
│  • Processes                                │
│  • Memory management                        │
│  • File systems                             │
│  • Device drivers                           │
└─────────────────────────────────────────────┘
         ↓
┌─────────────────────────────────────────────┐
│  Hardware (CPU, RAM, disk, keyboard)        │
└─────────────────────────────────────────────┘
```

**Key Idea:** User programs can't touch hardware directly. They must ask the kernel through **system calls**.

## The Project Structure (The Big Picture)

```bash
mentos/
├── boot/         # "Turn on the computer"
├── kernel/       # "The operating system brain"
├── lib/          # "Helper functions for everyone"
├── userspace/    # "The programs you run"
└── filesystem/   # "Your files and folders"
```

Let's understand each one.

## 1. boot/ - "Turn On the Computer"

**What it does:** When you power on a computer, the firmware (BIOS/UEFI) loads a *boot loader*. On x86 that loader is what starts in 16-bit real mode and switches the CPU to 32-bit protected mode.

**MentOS does not do that part itself.** MentOS is a **Multiboot** kernel image: an external, Multiboot-compliant loader (GRUB in the shipped ISO) performs the real-mode work and hands control to MentOS with the CPU already in 32-bit protected mode, interrupts in a known state, and a Multiboot information structure available. The code under `boot/` is therefore better called MentOS's **bootstrap code**, not "the boot loader":

1. Validate the state handed over by the Multiboot loader
2. Parse the embedded kernel ELF image and work out its physical/virtual bounds
3. Build bootstrap page tables and enable paging
4. Relocate the kernel's `PT_LOAD` segments to their link-time virtual addresses
5. Jump to the kernel entry point (`kmain()`)

**Why separate from the kernel?** The kernel is linked to run at `0xC0000000` (see `boot/linker/kernel.lds`), but it is *loaded* at a low physical address. Somebody has to set up the mappings that make the kernel's virtual addresses valid before the first kernel instruction runs. That "somebody" is the bootstrap code in `boot/`.

**Files you'll see:**

- `boot/src/boot.S` - The Multiboot header and `boot_entry`. Note the `bits 32` directive at the
  top: this code is **already 32-bit** and never runs in real mode. It disables interrupts, sets
  `esp` to the reserved 4 MiB bootstrap stack, forwards the Multiboot magic/info/`esp` values,
  and calls `boot_main()`.
- `boot/src/boot.c` - `boot_main()`: ELF parsing, bootstrap paging, kernel relocation, handover
- `boot/src/multiboot.c` - Helpers for reading the Multiboot information structure
- `boot/linker/boot.lds` - Link script for the bootstrap image
- `boot/linker/kernel.lds` - Link script for the kernel image (this is where `0xC0000000` comes from)

See also: `kernel/inc/boot/` - Kernel's boot-related header files

**Think of it as:** The key you turn to start your car. It's not the engine (kernel), but it's necessary to start it.

## 2. kernel/ - "The Operating System Brain"

**What it does:** This is the actual OS! It provides:

- **Process management** - Run multiple programs "at the same time" (time-slicing)
- **Memory management** - Give each program its own memory space
- **File systems** - Organize files on disk
- **Device drivers** - Talk to keyboard, screen, disk
- **System calls** - Let programs request services

**Why it's structured this way:**

```bash
kernel/
├── inc/          # Header files (declarations)
└── src/          # Implementation files
    ├── process/      # How to run multiple programs
    ├── mem/          # How to manage RAM
    ├── fs/           # How to read/write files
    ├── drivers/      # Device drivers (ATA, RTC, keyboard, mouse)
    ├── devices/      # Device-related helpers (FPU, tty, etc.)
    ├── hardware/     # Low-level hardware (timers, PIC, IRQ)
    ├── io/           # Procfs and device I/O helpers
    ├── system/       # System calls (the API for userspace)
    ├── sys/          # System services (POSIX-like primitives)
    ├── ipc/          # Inter-process communication (semaphores, message queues, shared memory)
    └── ...
```

Each folder solves one problem:

- **process/** → `kernel/src/process/` - "How do I run 10 programs with only 1 CPU?"
- **mem/** → `kernel/src/mem/` - "How do I give each program its own memory without them interfering?"
- **fs/** → `kernel/src/fs/` - "How do I organize files on a spinning disk?"
- **drivers/** → `kernel/src/drivers/` - "How do I talk to the keyboard, screen, and disk?"
- **devices/** → `kernel/src/devices/` - "How do I manage device-specific helpers (FPU, tty)?"
- **hardware/** → `kernel/src/hardware/` - "How do I handle timers, IRQs, and CPU setup?"
- **ipc/** → `kernel/src/ipc/` - "How do processes communicate and synchronize?"
- **system/** → `kernel/src/system/` - "How do I handle system calls from userspace?"

**Think of it as:** The brain has different regions (vision, hearing, movement). The kernel has different subsystems (processes, memory, files).

**Key files to explore:**

- `kernel/src/kernel.c` - The `kmain()` function (kernel starts here)
- `kernel/src/process/scheduler.c` - How the CPU is shared between programs
- `kernel/src/mem/paging.c` - How each program gets "virtual" memory
- `kernel/src/fs/vfs.c` - How files work (Virtual File System)

For deep details, see [[Kernel]].

## 3. lib/ - "Helper Functions for Everyone"

**What it does:** When you write `printf("Hello")` or `malloc(100)`, where does that code come from? The **C library** (libc).

MentOS includes its own mini-libc that provides:

- **Standard functions** - `printf`, `strlen`, `memcpy`, etc.
- **System call wrappers** - `fork()`, `read()`, `write()` (these call the kernel)
- **Data structures** - Lists, hash tables (used by kernel too)

**Why we need it:** The kernel and userspace programs both need common functions. Instead of writing `strlen()` twice, we share one library.

```bash
lib/
├── inc/          # Headers (string.h, stdlib.h, unistd.h, sys/ipc.h, etc.)
│   ├── sys/          # System-related headers (ipc.h, sem.h, msg.h, shm.h, types.h)
│   ├── bits/         # Low-level type definitions
│   └── ...
└── src/
    ├── string/       # String functions (strlen, strcpy, etc.) → lib/src/string/
    ├── stdio/        # Printf, file I/O → lib/src/stdio/
    ├── stdlib/       # malloc, free, qsort → lib/src/stdlib/
    ├── unistd/       # System call wrappers (fork, exec, read, write) → lib/src/unistd/
    ├── sys/          # System-level functions (IPC syscalls, time, etc.) → lib/src/sys/
    └── ...
```

**Key files to explore:**

- `lib/inc/unistd.h` - System call declarations
- `lib/inc/sys/ipc.h` - IPC-related header file
- `lib/src/unistd/` - Implementation of fork(), exec(), read(), write(), etc.
- `lib/src/sys/` - IPC system call wrappers

**Think of it as:** The toolbox that both the kernel and programs use. Instead of reinventing `strlen()` everywhere, just include `<string.h>`.

For details, see [[C Library]].

## 4. userspace/ - "The Programs You Run"

**What it does:** This folder contains the actual programs users run:

- `shell` - Command-line interface → `userspace/bin/shell.c`
- `ls` - List files → `userspace/bin/ls.c`
- `cat` - Display file contents → `userspace/bin/cat.c`
- `ps` - Show running processes → `userspace/bin/ps.c`
- ...39 programs in total, all listed in `userspace/bin/CMakeLists.txt`

**Why separate from kernel?** These programs run in **ring 3** (user mode) with restrictions:

- Can't access hardware directly
- Can't read other program's memory
- Must use system calls to do anything "privileged"

```bash
userspace/
├── bin/          # Programs (shell, ls, cat, ps, etc.) → userspace/bin/
├── tests/        # Test programs (for checking if OS works) → userspace/tests/
│   ├── t_msgget.c    # IPC message queue test
│   ├── t_shmget.c    # IPC shared memory test
│   ├── t_semget.c    # IPC semaphore test
│   └── ...
└── CMakeLists.txt
```

**How they're different from kernel code:**

| Kernel | Userspace Programs |
|--------|-------------------|
| Runs in ring 0 (full access) | Runs in ring 3 (restricted) |
| Can crash the whole system | Can only crash themselves |
| Directly accesses hardware | Must use system calls |
| Never exits | Can exit/terminate |

**Think of it as:** Apps on your phone. They can't directly control the battery or screen - they ask the OS (Android/iOS).

For how to write programs, see [[Userspace Programs]].

## 5. filesystem/ - "Your Files and Folders"

**What it does:** When MentOS boots, it needs a disk with files on it. This folder contains the **template** for that disk:

```bash
filesystem/          # → filesystem/ (root filesystem template)
├── bin/             # Executables (copied from userspace/ during build)
├── dev/             # Device files (created at runtime)
├── etc/             # Configuration files (passwd, group, shadow)
├── home/            # User home directories
├── proc/            # Process info (created at runtime)
└── root/            # Root user's home directory
```

**Filesystem backend:**

- **Built-on:** EXT2 filesystem (see `kernel/src/fs/ext2.c`)
- **VFS layer:** `kernel/src/fs/vfs.c` - Virtual File System abstraction
- **Drivers:** `kernel/src/fs/` - Contains ext2, procfs, pipe drivers

During build, `filesystem/` becomes `rootfs.img` - a 32 MiB EXT2 filesystem image built with `mke2fs -b 4096` (see the `filesystem` target in the top-level `CMakeLists.txt`). The kernel mounts it as `/` through the ATA device `/dev/hda`.

**Important:** Don't put development docs here! Anything in this folder ends up inside the OS's disk image.

**Think of it as:** The starting files on a fresh Windows/Linux installation. You're pre-loading the OS with basic files.

## How Everything Connects (The Build Process)

When you run `make`, here's what happens:

```text
Step 1: Compile the kernel
   kernel/src/** → kernel.bin

Step 2: Compile the bootloader  
   boot/src/** → bootloader (links kernel.bin inside it)
   
Step 3: Compile the C library
   lib/src/** → libc (static library)

Step 4: Compile userspace programs
   userspace/bin/*.c + libc → executables
   
Step 5: Create filesystem image
   filesystem/ + compiled programs → rootfs.img (EXT2 disk image)
   
Step 6: Boot!
   QEMU loads bootloader.bin
   Bootloader loads kernel
   Kernel mounts rootfs.img
   Kernel runs /bin/init
   Init starts login and shell
```

**Visual diagram:**

```text
┌──────────────────────────────────────────────────────────┐
│ 1. GRUB (Multiboot loader) loads bootloader.bin          │
│    ┌──────────────┐                                      │
│    │ Bootloader   │──────────┐                           │
│    │ + embedded   │          │                           │
│    │   kernel.bin │          ↓                           │
│    └──────────────┘    2. Bootloader starts kernel       │
│                        ┌──────────────┐                  │
│                        │    Kernel    │                  │
│                        │  (kernel.c)  │                  │
│                        └───────┬──────┘                  │
│                                │                          │
│                                ↓                          │
│                        3. Kernel mounts disk              │
│                        ┌──────────────┐                  │
│                        │  rootfs.img  │                  │
│                        │  (EXT2 disk) │                  │
│                        └───────┬──────┘                  │
│                                │                          │
│                                ↓                          │
│                        4. Kernel runs /bin/init           │
│                        ┌──────────────┐                  │
│                        │ /bin/init    │──┐               │
│                        └──────────────┘  │               │
│                                          ↓               │
│                                   5. Init starts login   │
│                                   ┌──────────────┐       │
│                                   │ /bin/login   │──┐    │
│                                   └──────────────┘  │    │
│                                                     ↓    │
│                                              6. Shell    │
│                                              ┌─────────┐ │
│                                              │/bin/shell│ │
│                                              └─────────┘ │
└──────────────────────────────────────────────────────────┘
```

## Memory Layout (How RAM is Organized)

When MentOS runs, RAM is split:

```text
Physical Memory (what the hardware sees):
┌──────────────────────────────────────────┐
│ 0xFFFFFFFF  Top of RAM (varies)          │
│       ↑                                  │
│       │  Free RAM (for programs, heap)  │
│       │                                  │
│ 0x00100000  Kernel loaded here           │
│ 0x00000000  Reserved (BIOS, hardware)    │
└──────────────────────────────────────────┘

Virtual Memory (what programs see):
┌──────────────────────────────────────────┐
│ 0xFFFFFFFF  Kernel space (ring 0 only)   │
│       ↓     Shared by all processes      │
│ 0xC0000000  ← Kernel starts here         │
├──────────────────────────────────────────┤
│ 0xBFFFFFFF  User space (ring 3)          │
│       ↑     Stack (grows down)           │
│      ...    (gap)                        │
│       ↓     Heap (grows up)              │
│       │     .bss (uninitialized data)    │
│       │     .data (initialized data)     │
│       │     .text (program code)         │
│ 0x00000000  NULL pointer (invalid)       │
└──────────────────────────────────────────┘
```

**Why this split?**

- **Kernel (0xC0000000 - 0xFFFFFFFF):** Kernel code and data. Every process's page directory
  contains the same kernel mappings, so the kernel is reachable no matter which process was
  interrupted — but those pages have the page-table `user` bit clear, so ring 3 cannot read them
  at all (not "read-only": *no* access). Touching them from user mode raises a page fault.
- **User (0x00000000 - 0xBFFFFFFF):** Each process has its OWN view of this space. Process A's memory at 0x10000000 is completely different from Process B's memory at 0x10000000.

In the source this boundary is `PROCAREA_END_ADDR` (`0xC0000000`) in `kernel/inc/mem/paging.h`,
and it matches the memory regions declared in `boot/linker/kernel.lds`. The 3 GiB/1 GiB split is
a **MentOS design choice on 32-bit x86** (Linux made the same one), not something the hardware or
general OS theory requires.

This is called **virtual memory** - each process thinks it has the whole address space to itself!

## How Programs Run (The System Call Boundary)

This is the **most important concept** in OS design:

```text
User Program wants to read a file:
┌────────────────────────────────────────────────┐
│ User Mode (ring 3 - restricted)                │
│                                                │
│  int fd = open("/file.txt", O_RDONLY);         │
│  read(fd, buffer, 100);                        │
│         ↓                                      │
│  Libc wraps into syscall:                      │
│    eax = 3 (syscall number for read)           │
│    ebx = fd                                    │
│    ecx = buffer                                │
│    edx = 100                                   │
│    INT 0x80  ← CROSSES THE BOUNDARY            │
└────────────────────────────────────────────────┘
                   ↓
         CPU switches to ring 0
                   ↓
┌────────────────────────────────────────────────┐
│ Kernel Mode (ring 0 - full control)            │
│                                                │
│  syscall_handler() receives interrupt          │
│    → Calls sys_read(fd, buffer, 100)           │
│    → Validates fd is valid                     │
│    → Validates buffer is in userspace          │
│    → Reads from disk/cache                     │
│    → Copies data to user buffer                │
│    → Returns byte count in eax                 │
│                   ↓                            │
│         CPU switches back to ring 3            │
└────────────────────────────────────────────────┘
                   ↓
┌────────────────────────────────────────────────┐
│ User Mode (ring 3)                             │
│                                                │
│  read() returns eax (byte count) to program    │
└────────────────────────────────────────────────┘
```

**Key rules:**

1. User programs CANNOT directly access hardware
2. User programs CANNOT read other program's memory
3. User programs MUST use system calls for privileged operations

This protects the system from crashes and malicious code!

## What Happens When You Boot MentOS?

Let's walk through the complete startup sequence:

### 1. Power On → Firmware → GRUB

```text
Computer powers on
    ↓
BIOS/UEFI runs (hardware's built-in firmware)
    ↓
Firmware looks for a bootable device (hard drive, CD/ISO, USB)
    ↓
Firmware starts GRUB (or another Multiboot-compliant loader)
    ↓
GRUB does the 16-bit real mode → 32-bit protected mode work,
loads bootloader.bin (which has kernel.bin embedded), and jumps
to its Multiboot entry point with:
    • EAX = 0x2BADB002 (MULTIBOOT_BOOTLOADER_MAGIC)
    • EBX = pointer to the Multiboot information structure
```

Everything above happens **before** any MentOS code runs. MentOS advertises itself to
GRUB through the Multiboot header at the top of `boot/src/boot.S`
(magic `0x1BADB002`, flags requesting 4 KiB module alignment and a memory map).

### 2. MentOS Bootstrap Runs (already in 32-bit protected mode)

```text
boot/src/boot.S : boot_entry (bits 32 - no real mode here)
    ↓
1. cli                        (disable interrupts)
2. mov esp, stack_top         (4 MiB bootstrap stack reserved in .bss)
3. push esp / push ebx / push eax   (forward Multiboot state)
4. call boot_main()           (C code)

boot/src/boot.c : boot_main()
    ↓
5. Parse the embedded kernel ELF header (kernel.bin is linked into
   bootloader.bin as the `kernel_bin` blob)
6. Walk the PT_LOAD program headers to find the kernel's lowest and
   highest virtual address
7. Read the Multiboot info to find where the loaded modules end, and
   derive the kernel's physical placement from that
8. Fill in boot_info_t (kernel/lowmem/highmem bounds, stack base).
   Note lowmem_phy_end is capped at 896 MiB - a MentOS implementation
   limit, not an x86 rule
9. __setup_boot_paging(): build a page directory that maps low memory
   BOTH identity-mapped (so the bootstrap keeps running) AND at the
   kernel's virtual base (0xC0000000)
10. Load CR3 with that directory, then set CR0.PG → paging is now ON
11. __relocate_kernel_image(): copy each PT_LOAD segment's filesz bytes
    to its virtual address and zero-fill the (memsz - filesz) remainder
    - this is what makes .bss start out as zeroes
12. boot_kernel(): switch to the kernel stack and call the kernel entry
    point (kmain) with a pointer to boot_info_t
```

**Read this carefully:** paging is already enabled, and the GDT/IDT are *not* yet
MentOS's own — the kernel installs those itself in step 3 below.

### 3. Kernel Initializes

This is the order in `kernel/src/kernel.c:kmain()`. It is worth reading alongside the
source, because a few steps are not where a textbook would put them — in particular
**paging is initialized fairly late**, since the bootstrap mappings from step 2 are
already good enough to get this far.

```text
kernel/src/kernel.c: kmain(boot_info_t *) runs:
    ↓
 1. Copy boot_info and check the Multiboot magic (0x2BADB002)
 2. resource_register_init()   - resource registry
 3. video_init()               - VGA text mode output
 4. Initialize modules from the Multiboot info
 5. pmmngr_init()              - physical memory manager (buddy allocator, zones)
 6. kmem_cache_init()          - slab allocator
 7. init_gdt()                 - GDT + TSS descriptor  (see below)
 8. init_idt()                 - IDT, including vector 128 for int 0x80
 9. syscall_init()             - fill the syscall table, install the int 0x80 handler
10. pic8259_init_irq()         - PIC / IRQ routing
11. relocate_modules()
12. paging_init()              - the kernel's own paging subsystem (replacing the
                                 bootstrap page directory built in boot.c)
13. vmem_init()                - virtual memory mapping helpers
14. timer_install() / rtc_initialize()
15. vfs_init()                 - Virtual File System
16. ata_initialize()           - ATA disk driver
17. ext2_initialize()          - EXT2 filesystem driver
18. vfs_mount("ext2", "/", "/dev/hda")   - mount the root filesystem
19. fhs_initialize()           - create the standard FHS directories
20. mem_devs_initialize()      - memory devices
21. procfs_module_init() + mount procfs at /proc
    • then procv (/proc/video), procs, procipc
22. sem_init() / msq_init() / shm_init()  - System V IPC
23. ps2_initialize() / keyboard_initialize()
24. scheduler_initialize()
25. init_tasking()
26. scheduler feedback (optional, ENABLE_SCHEDULER_FEEDBACK) + procfb
27. Create the first userspace process:
    • /bin/runtests if GRUB passed the "runtests" command line
    • /bin/init otherwise
28. fpu_install()
29. signals_init()
30. Switch to init's page directory and jump into user mode
```

Two things students regularly get wrong here:

- **Paging is not enabled at step 12.** It was enabled by the bootstrap code before
  `kmain()` ever ran. Step 12 replaces the bootstrap's coarse mappings with the kernel's
  managed page directory and its allocator-backed page tables.
- **The GDT at step 7 is MentOS's GDT.** GRUB installed a GDT of its own to get into
  protected mode; MentOS discards it and installs its own flat descriptors.

### 4. Userspace Starts

```text
/bin/init runs (PID 1):
    ↓
1. Fork and execute /bin/login, then wait for it
   (/proc was already mounted by the kernel, not by init)

/bin/login runs:
    ↓
1. Display login prompt
2. Read username
3. Validate user (check /etc/passwd)
4. exec the user's login shell from /etc/passwd (/bin/shell)

/bin/shell runs:
    ↓
1. Display prompt ("user@mentos:~$ ")
2. Read commands
3. Execute programs (fork + exec)
4. Handle pipes, redirection, job control
```

Now you're using MentOS!

## Key Concepts to Understand

### 1. Ring 0 vs Ring 3

The x86 CPU has "privilege levels" (rings):

- **Ring 0** (kernel mode) - Full access to everything
- **Ring 3** (user mode) - Limited access, must use syscalls

This is a **hardware feature** - the CPU enforces it. If a ring 3 program tries to access hardware directly, the CPU triggers a "general protection fault" and the kernel kills the program.

### 2. Virtual Memory

Each process has its own "view" of memory:

```text
Process A sees:             Process B sees:
0x00000000: Its code        0x00000000: Its code
0x10000000: Its heap        0x10000000: Its heap
0xBFFFFFFF: Its stack       0xBFFFFFFF: Its stack
```

Even though they "see" the same addresses, the CPU's **paging hardware** translates them to different physical RAM locations. This prevents programs from interfering with each other.

### 3. Context Switching

The CPU can only run one program at a time. The **scheduler** creates the illusion of multitasking:

```text
On every timer interrupt (MentOS programs the PIT at TICKS_PER_SECOND = 1193 Hz,
see kernel/inc/hardware/timer.h):
    ↓
1. Save current process state (registers, stack pointer)
2. Select next process to run   ← this is the scheduling *policy*
3. Load new process state       ← this is the context switch *mechanism*
4. Switch page directory (memory mappings)
5. Resume execution
```

Steps 2 and 3 are separate ideas and are worth keeping separate in your head: swapping the
scheduling algorithm changes step 2 only. See [[Scheduling]].

Also note that the timer tick is not the *only* place this happens. In MentOS,
`scheduler_reschedule_from_trap()` is called at the end of the timer IRQ handler, at the end of the
`int 0x80` syscall handler, from the generic exception path, from the page-fault handler, and from
signal delivery. A blocking syscall additionally calls `schedule()` and resumes its own kernel call
chain on its private kernel stack; it does not poll from userspace. See
[[Kernel Context Switching]].

### 4. System Calls

The bridge between userspace and kernel:

```c
// Userspace:
write(1, "Hello\n", 6);

// Becomes:
eax = 4         // syscall number for write
ebx = 1         // file descriptor (stdout)
ecx = "Hello\n" // buffer
edx = 6         // count
INT 0x80        // trigger interrupt → kernel mode

// Kernel (kernel/src/system/syscall.c):
syscall_handler(pt_regs_t *f) {
    // Dispatch through a table, not a switch:
    //   sys_call_table[__NR_write] was set to sys_write by syscall_init()
    f->eax = sys_call_table[f->eax](f->ebx, f->ecx, f->edx, f->esi, f->edi);
}
```

A handful of system calls (`fork`, `clone`, `execve`, `sigreturn`) are dispatched differently:
they need the saved register frame itself, so the handler passes `pt_regs_t *f` as the single
argument instead of unpacking registers. See [[System Calls]].

## Where to Start Exploring

**New to OS development?** Follow this path:

1. **Read the bootloader** - `boot/src/boot.S` and `boot/src/boot.c`
   - See how the CPU transitions from BIOS to kernel
2. **Read kernel init** - `kernel/src/kernel.c: kmain()`
   - See how the kernel sets up all subsystems
3. **Read a simple syscall** - `kernel/src/fs/read_write.c: sys_read()`
   - See how kernel serves userspace requests
4. **Read a simple program** - `userspace/bin/cat.c`
   - See how programs use syscalls

**Want to add a feature?**

- New userspace program → see [[Userspace Programs]]
- New system call → see [[System Calls]]
- New scheduler → see [[Scheduling]]
- Filesystem changes → see [[File Systems]]

## Further Reading

- [[Bootloader]] - How boot/src/ works in detail
- [[Kernel]] - Deep dive into kernel subsystems
- [[System Calls]] - How to use and add syscalls
- [[Userspace Programs]] - How to write programs
- [[Building MentOS]] - How the build system works

---

**Previous**: [[Home]] | **Next**: [[Bootloader]]
