# MentOS Architecture

Understanding the MentOS project structure.

## Project Overview

MentOS is organized into clear, modular components:

```bash
mentos/
├── boot/              ← Bootloader (first code executed)
├── kernel/            ← Core OS (processes, memory, drivers, syscalls)
├── lib/               ← C library + system call wrappers
├── userspace/         ← User programs and tests
├── filesystem/        ← Root filesystem content (becomes rootfs.img)
├── iso/               ← ISO boot files for GRUB
├── doc/               ← Documentation
├── scripts/           ← Utility scripts
├── CMakeLists.txt     ← Build configuration
└── toolchain-i686-elf.cmake
```

## Component Breakdown

### boot/ - Bootloader

**Purpose**: First code executed after BIOS/GRUB loads MentOS

**Contains**:

- `src/boot.S` - Assembly entry point, CPU setup
- `src/boot.c` - Bootloader logic, kernel loading
- `src/multiboot.c` - Multiboot specification handling
- `linker/boot.lds` - Bootloader linker script
- `linker/kernel.lds` - Kernel linker script

**Output**: `build/mentos/bootloader.bin` (bootloader + embedded kernel)

**Details**: [[Bootloader]]

### kernel/ - Operating System Core

**Purpose**: Core OS functionality (runs in ring 0)

**Key Subsystems**:

- `process/` - Process management, scheduler
- `mem/` - Memory management (paging, buddy, slab)
- `fs/` - File systems (VFS, EXT2, procfs)
- `drivers/` - Hardware drivers (keyboard, ATA, RTC)
- `descriptor_tables/` - GDT, IDT, exception handlers
- `system/` - System calls, signals
- `io/` - Video output, debug utilities
- `ipc/` - Inter-process communication

**Output**: `build/mentos/kernel.bin`

**Details**: [[Kernel]]

### lib/ - C Standard Library

**Purpose**: Provides C standard library functions and POSIX system call wrappers

**Contains**:

- Standard C functions (string, stdio, math, etc.)
- System call wrappers (`fork()`, `exec()`, `read()`, etc.)
- Data structures (lists, hashmaps, trees)
- Kernel utilities

**Used by**: Both kernel and userspace programs

**Details**: [[C Library]]

### userspace/ - User Programs

**Purpose**: User-mode applications and tests (ring 3)

**Structure**:

- `bin/` - Executables (shell, ls, cat, ps, etc.) - 40+ programs
- `tests/` - Test suite - 60+ tests

**Output**: Binaries in `filesystem/bin/` and `filesystem/bin/tests/`

**Details**: [[Userspace Programs]]

### filesystem/ - Root Filesystem

**Purpose**: Content for the EXT2 filesystem image

**Structure**:

```bash
filesystem/
├── bin/           ← Compiled executables (populated during build)
├── dev/           ← Device files (empty, created at runtime)
├── etc/           ← Configuration files (passwd, group, shadow)
├── home/          ← User home directories
├── proc/          ← Process filesystem (empty, mounted at runtime)
├── root/          ← Root user home
└── usr/share/man/ ← Manual pages
```

**Output**: `build/rootfs.img` (32MB EXT2 image)

**Important**: DO NOT put development documentation here - it becomes part of the OS!

### iso/ - Boot Images

**Purpose**: GRUB bootloader configuration for ISO builds

**Contains**:

- `boot/grub/grub.cfg` - GRUB configuration

**Used by**: `make qemu-grub`

## Build Flow

### 1. Compile Bootloader

```bash
boot/src/*.c + boot/src/*.S
         ↓
   bootloader library
```

### 2. Compile Kernel

```bash
kernel/src/** (all subsystems)
         ↓
   kernel.bin (standalone kernel binary)
```

### 3. Combine Bootloader + Kernel

```bash
bootloader library + kernel.bin (as embedded data)
         ↓
Link using boot.lds
         ↓
bootloader.bin (final bootable binary)
```

### 4. Compile C Library

```bash
lib/src/** (stdlib, syscalls, data structures)
         ↓
   libc (static library)
```

### 5. Compile Userspace Programs

```bash
userspace/bin/*.c + libc
         ↓
   Individual executables (shell, cat, ls, etc.)
         ↓
   Placed in filesystem/bin/
```

### 6. Generate Filesystem

```bash
filesystem/* (all content)
         ↓
mke2fs (creates EXT2 image)
         ↓
rootfs.img (32MB EXT2 filesystem)
```

### 7. Boot

```bash
QEMU loads bootloader.bin
         ↓
Bootloader sets up CPU, loads kernel
         ↓
Kernel initializes subsystems
         ↓
Kernel mounts rootfs.img
         ↓
Kernel executes /bin/init
         ↓
Init starts login → shell
```

## Memory Layout

### Physical Memory

```bash
0x00000000 - 0x000FFFFF   Low memory (1MB)
0x00100000 - ...          Extended memory (kernel, programs, heap)
```

### Virtual Memory

- **Kernel space**: 0xC0000000 - 0xFFFFFFFF (1GB, ring 0)
- **User space**: 0x00000000 - 0xBFFFFFFF (3GB, ring 3)

### Process Address Space

```bash
0xFFFFFFFF
    ↑
    Kernel (shared across all processes)
0xC0000000
    ↑
    Stack (grows down)
    ...
    Heap (grows up)
    ↑
    .bss (uninitialized data)
    .data (initialized data)
    .text (code)
0x00000000
```

## Key Data Structures

### Processes

```c
// kernel/inc/process/process.h
struct task_struct {
    pid_t pid;                    // Process ID
    struct mm_struct *mm;         // Memory descriptor
    struct task_struct *parent;   // Parent process
    struct list_head children;    // Child processes
    uint32_t state;               // Process state
    uint32_t priority;            // Scheduling priority
    // ... many more fields
};
```

### File Descriptor

```c
// kernel/inc/fs/vfs.h
struct file {
    struct vfs_file_t *vfs_file;  // VFS file
    int flags;                     // O_RDONLY, O_WRONLY, etc.
    off_t f_pos;                   // Current file position
    // ...
};
```

### Memory Mapping

```c
// kernel/inc/mem/mm.h
struct mm_struct {
    struct page_directory_t *pgd; // Page directory
    struct vm_area_struct *mmap;  // Memory mappings
    unsigned long start_code;      // Code segment start
    unsigned long end_code;        // Code segment end
    unsigned long start_data;      // Data segment start
    // ...
};
```

## Initialization Sequence

### Boot Phase

1. **BIOS/GRUB** loads `bootloader.bin` at physical address
2. **bootloader** (`boot/src/boot.S`):
   - Sets up GDT (Global Descriptor Table)
   - Enables protected mode
   - Calls `boot_main()`
3. **boot_main()** (`boot/src/boot.c`):
   - Parses multiboot information
   - Loads embedded kernel binary
   - Jumps to kernel entry point

### Kernel Phase

1. **kmain()** (`kernel/src/kernel.c`):
   - Initializes GDT, IDT
   - Sets up memory management (paging, buddy system)
   - Initializes VFS
   - Mounts root filesystem
   - Loads device drivers
   - Starts scheduler
   - Creates init process (PID 1)
   - Enters idle loop

### Userspace Phase

1. **/bin/init** (`userspace/bin/init.c`):
   - Mounts `/proc` filesystem
   - Starts login process
2. **/bin/login** (`userspace/bin/login.c`):
   - Prompts for username
   - Validates user (checks `/etc/passwd`)
   - Executes shell
3. **/bin/shell** (`userspace/bin/shell.c`):
   - Reads commands
   - Executes programs
   - Handles pipes, job control

## System Call Flow

```bash
Userspace program
    ↓
    calls fork() (from libc)
    ↓
    libc wrapper: _syscall0(SYS_fork)
    ↓
    INT 0x80 (switch to kernel mode)
    ↓
    kernel/src/system/syscall.c: syscall_handler()
    ↓
    dispatches to sys_fork()
    ↓
    kernel/src/process/fork.c: sys_fork()
    ↓
    creates new process
    ↓
    returns to userspace (new PID in eax)
    ↓
    libc returns result to caller
```

See [[System Calls]] for details.

## Design Principles

### 1. Linux Compatibility

MentOS follows Linux design patterns:

- Similar data structures (`task_struct`, `mm_struct`, `vfs_file_t`)
- VFS (Virtual Filesystem) abstraction
- POSIX-like system call interface
- Buddy system + slab allocation

### 2. Educational Focus

- Well-documented code
- Clear separation of components
- Simple enough to understand
- Realistic enough to be meaningful

### 3. Modular Design

- Each subsystem is self-contained
- Clean interfaces between components
- Easy to extend or replace components

### 4. Build System

- CMake-based configuration
- Configurable options (scheduler, keymap, etc.)
- Fast incremental builds
- Cross-compilation support

## File Organization

### Header Files

- `kernel/inc/` - All kernel headers
- `lib/inc/` - Library headers (used by kernel and userspace)
- `userspace/` - Program-specific headers (usually inline in .c files)

### Source Files

- `kernel/src/` - Kernel implementation
- `lib/src/` - Library implementation
- `userspace/bin/` - User programs
- `userspace/tests/` - Test programs

### Build Artifacts

```bash
build/
├── mentos/
│   ├── bootloader.bin
│   └── kernel.bin
├── libc/           ← Compiled library objects
├── programs/       ← Compiled programs
└── rootfs.img      ← Filesystem image
```

## Further Reading

- [[Bootloader]] - Boot process details
- [[Kernel]] - Kernel internals
- [[Memory Management]] - Paging, allocation
- [[Process Management]] - Scheduler, processes
- [[File Systems]] - VFS, EXT2
- [[System Calls]] - Syscall interface

---

**Previous**: [[Home]] | **Next**: [[Bootloader]] →
