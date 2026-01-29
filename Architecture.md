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

**What it does:** When you power on a computer, the BIOS loads the first bit of code. That's the bootloader. Its job is simple:

1. Set up the CPU (enable protected mode, configure memory)
2. Load the kernel into RAM
3. Jump to the kernel's start address

**Why separate from kernel?** The CPU starts in a very limited "real mode" (16-bit). The bootloader does the hard work of switching to "protected mode" (32-bit) so the kernel can run normally.

**Files you'll see:**

- `boot/src/boot.S` - Assembly code that runs first (CPU setup)
- `boot/src/boot.c` - C code that loads the kernel
- `boot/linker/boot.lds` - Instructions for where to put code in memory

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
- ...40+ programs total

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

During build, `filesystem/` becomes `rootfs.img` - a 32MB EXT2 filesystem image that MentOS mounts as `/`.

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
│ 1. BIOS loads bootloader.bin                             │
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
│                                              │ /bin/sh │ │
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

- **Kernel (0xC0000000 - 0xFFFFFFFF):** Kernel code and data. All processes map the kernel here (read-only from user mode).
- **User (0x00000000 - 0xBFFFFFFF):** Each process has its OWN view of this space. Process A's memory at 0x10000000 is completely different from Process B's memory at 0x10000000.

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

### 1. Power On → BIOS

```text
Computer powers on
    ↓
BIOS runs (hardware's built-in firmware)
    ↓
BIOS looks for bootable device (hard drive, CD, USB)
    ↓
BIOS loads first 512 bytes of disk (boot sector)
    ↓
BIOS jumps to that code
```

### 2. Bootloader Runs

```text
boot/src/boot.S (assembly) runs:
    ↓
1. Set up minimal stack
2. Set up Global Descriptor Table (GDT)
    • Defines memory segments
3. Switch from 16-bit real mode → 32-bit protected mode
4. Call boot_main() (C code)

boot/src/boot.c runs:
    ↓
5. Parse multiboot info (GRUB passes memory map, modules, etc.)
6. Load kernel binary (it's embedded in bootloader.bin)
7. Jump to kernel entry point (kmain)
```

### 3. Kernel Initializes

```text
kernel/src/kernel.c: kmain() runs:
    ↓
1. Parse multiboot structure
2. Initialize video (VGA text mode)
3. Initialize GDT (Global Descriptor Table)
4. Initialize IDT (Interrupt Descriptor Table)
    • Set up exception handlers (page fault, etc.)
    • Set up interrupt handlers (timer, keyboard)
5. Initialize memory management:
    • Enable paging (virtual memory)
    • Initialize buddy allocator (page allocation)
    • Initialize slab allocator (object allocation)
6. Initialize Virtual File System (VFS)
7. Mount root filesystem (rootfs.img as /)
8. Initialize device drivers:
    • Keyboard
    • ATA disk
    • RTC (real-time clock)
    • Video
9. Initialize scheduler
10. Create init process (PID 1)
    • Load /bin/init as first userspace program
11. Enable interrupts
12. Enter idle loop (kernel waits for interrupts)
```

### 4. Userspace Starts

```text
/bin/init runs (PID 1):
    ↓
1. Mount /proc filesystem
2. Fork and execute /bin/login

/bin/login runs:
    ↓
1. Display login prompt
2. Read username
3. Validate user (check /etc/passwd)
4. Fork and execute /bin/shell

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
Timer interrupt every 10ms:
    ↓
1. Save current process state (registers, stack pointer)
2. Select next process to run
3. Load new process state
4. Switch page directory (memory mappings)
5. Resume execution
```

This happens so fast (100 times per second) that it feels like programs run simultaneously!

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

// Kernel:
syscall_handler() {
    switch (eax) {
    case 4: return sys_write(ebx, ecx, edx);
    }
}
```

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
