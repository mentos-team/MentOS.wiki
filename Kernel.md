# Kernel Architecture

This page covers the MentOS kernel architecture, core components, and internal structures.

## Overview

The MentOS kernel is organized in a modular architecture with clear separation of concerns:

- **Process Management** - Task scheduling, context switching, process lifecycle
- **Memory Management** - Paging, physical allocators (buddy system, slab), virtual memory
- **File System** - Virtual File System (VFS) layer, EXT2 filesystem support
- **I/O Management** - Device drivers, interrupt handling, device control
- **IPC** - Inter-Process Communication (semaphores, message queues, shared memory)
- **Hardware Interface** - Boot sequences, CPU descriptor tables, interrupts

## Directory Structure

```bash
kernel/
├── inc/                      # Header files
│   ├── boot.h                # Boot information structures
│   ├── crypt/                # Cryptographic functions
│   ├── descriptor_tables/    # GDT, IDT, TSS definitions
│   ├── devices/              # Device-specific code
│   ├── drivers/              # Device driver headers (keyboard, ATA, RTC, video)
│   ├── elf/                  # ELF binary format support
│   ├── fs/                   # File system headers (VFS, EXT2, procfs)
│   ├── hardware/             # Hardware abstraction (CPU, PIC, keyboard)
│   ├── io/                   # I/O and debug functions
│   ├── ipc/                  # Inter-Process Communication
│   ├── kernel/               # Core kernel types
│   ├── klib/                 # Kernel library (lists, hash maps, spinlocks)
│   ├── mem/                  # Memory management (paging, allocators)
│   ├── process/              # Process management (scheduler, process)
│   ├── resource_tracing.h    # Resource leak detection
│   ├── stack.S               # Startup assembly
│   ├── system/               # System calls, panic, signals
│   └── tests/                # Kernel test headers
├── src/
│   ├── kernel.c              # Main kernel initialization
│   ├── multiboot.c           # Multiboot compliance
│   ├── resource_tracing.c    # Resource tracking implementation
│   ├── stack.S               # x86 assembly startup code
│   ├── crypt/                # Cryptographic implementations
│   ├── descriptor_tables/    # GDT/IDT/TSS initialization
│   ├── devices/              # Device abstractions
│   ├── drivers/              # Device drivers
│   ├── elf/                  # ELF loader implementation
│   ├── fs/                   # File system implementations
│   ├── hardware/             # Hardware interface
│   ├── io/                   # Debugging and I/O
│   ├── ipc/                  # IPC implementations
│   ├── kernel/               # Core kernel functionality
│   ├── klib/                 # Kernel library implementations
│   ├── mem/                  # Memory management implementations
│   ├── process/              # Process management implementations
│   ├── system/               # System calls, exception handling
│   └── tests/                # Kernel self-tests
└── CMakeLists.txt            # Kernel build configuration
```

## Core Components

### Process Management

Located in `kernel/inc/process/` and `kernel/src/process/`

**Key Files:**

- `process.h/process.c` - Process structure (task_struct), lifecycle
- `scheduler.h/scheduler.c` - Scheduler implementation
- `wait.h/wait.c` - Wait queues for synchronization

**task_struct** - The process control block containing:

- PID, parent PID, process group, session ID
- CPU context (registers, stack pointers)
- Memory management (page directory, memory maps)
- File descriptors and open files
- Signal handlers and pending signals
- Scheduler parameters (priority, vruntime)
- IPC resources (semaphores, message queues)
- Resource usage tracking

**Scheduler Options (selectable at build time):**

- Round-Robin (RR) - Default, fair time-slicing
- Priority-based - Static priority scheduling
- Completely Fair Scheduler (CFS) - Linux-inspired virtual runtime
- Earliest Deadline First (EDF) - Deadline-based
- Rate Monotonic (RM) - Real-time periodic tasks
- Augmented EDF (AEDF) - Extended deadline scheduling

### Memory Management

Located in `kernel/inc/mem/` and `kernel/src/mem/`

**Paging System** (`paging.h/paging.c`):

- Two-level paging (page directory + page tables)
- 4KB page size
- Separate page directory cache for efficient allocation
- Page table entries with access control (present, R/W, user/supervisor, COW)

**Physical Memory Allocators:**

- **Buddy System** - Powers high-level allocation
- **Slab Allocator** - Object caching for efficient allocation of common sizes
- **Zone Allocator** - Memory zone management (DMA, normal, high)
- **Cache Allocator** - Generic cache for frequently allocated objects

**Virtual Memory:**

- Virtual address space: 0x00000000 - 0xBFFFFFFF for user processes
- Kernel space: 0xC0000000 - 0xFFFFFFFF
- Memory mapping support (mmap/munmap)
- Copy-on-Write (COW) for efficient fork()

**Key Data Structures:**

```c
typedef struct page_directory {
    page_dir_entry_t entries[MAX_PAGE_DIR_ENTRIES];  // 1024 entries
} page_directory_t;

typedef struct page_table {
    page_table_entry_t pages[MAX_PAGE_TABLE_ENTRIES];  // 1024 entries
} page_table_t;

typedef struct vm_area {
    unsigned long vm_start;      // Region start address
    unsigned long vm_end;        // Region end address
    int vm_flags;                // Access flags (R/W/X)
    vfs_file_t *vm_file;         // Associated file
} vm_area_t;
```

### File System

Located in `kernel/inc/fs/` and `kernel/src/fs/`

**Virtual File System (VFS):**

- Abstraction layer supporting multiple filesystem types
- Superblock-based mounting
- File operations through file descriptor table

**Supported Filesystems:**

- **EXT2** - Primary persistent filesystem
- **ProcFS** - Virtual filesystem for /proc with process information
- **Pipes** - Named and unnamed pipes for IPC

**Key Operations:**

- Open/close files
- Read/write operations
- Directory listing (getdents)
- File metadata (stat, fstat)
- Name resolution (namei)
- File control (fcntl, ioctl)

**Key Data Structures:**

```c
typedef struct vfs_file {
    vfs_inode_t *ino;           // Associated inode
    vfs_dentry_t *dentry;       // Directory entry
    unsigned long f_pos;        // Current position
    int f_flags;                // Open flags
    mode_t f_mode;              // Permissions
} vfs_file_t;

typedef struct super_block {
    vfs_file_t *root;           // Root directory
    file_system_type_t *s_type; // Filesystem type
    void *s_fs_info;            // Filesystem-specific data
} super_block_t;
```

### Interrupt and Exception Handling

Located in `kernel/inc/descriptor_tables/` and `kernel/src/descriptor_tables/`

**Hardware Components:**

- **GDT** (Global Descriptor Table) - CPU privilege levels, memory segments
- **IDT** (Interrupt Descriptor Table) - Interrupt and exception handlers
- **TSS** (Task State Segment) - CPU context for privilege level switches

**Interrupt Types:**

- Hardware interrupts (IRQ 0-15) - Timer, keyboard, ATA disk
- Software exceptions (0-19) - Faults, traps, aborts
- System calls (INT 0x80) - User-to-kernel transitions

**Interrupt Handler Pattern:**

```c
// Assembly entry point
.extern isr_handler
.extern irq_handler

// Register handler
interrupt_handler_install(vector, handler_func, flags)
```

### Device Drivers

Located in `kernel/src/drivers/`

**Implemented Drivers:**

- **Keyboard** - PS/2 keyboard input handling
- **ATA** - IDE/ATA disk driver for reading sectors
- **RTC** (Real-Time Clock) - System time and calendar
- **Video** - VGA text mode display (80x25 console)

**Driver Interface:**

```c
typedef struct device_driver {
    const char *name;
    int (*probe)(void);         // Detect hardware
    int (*init)(void);          // Initialize
    void (*interrupt)(void);    // Handle interrupt
} device_driver_t;
```

### I/O and Debugging

Located in `kernel/inc/io/` and `kernel/src/io/`

**Kernel Logging:**

- 8 log levels (0=EMERGENCY to 7=DEBUG)
- Per-file log level control
- Debug macros: `pr_err()`, `pr_warn()`, `pr_notice()`, `pr_debug()`

**Available Log Levels:**

```c
#define LOGLEVEL_EMERGENCY  0  // System unusable
#define LOGLEVEL_ALERT      1  // Immediate action required
#define LOGLEVEL_CRITICAL   2  // Critical conditions
#define LOGLEVEL_ERROR      3  // Error conditions
#define LOGLEVEL_WARNING    4  // Warning conditions
#define LOGLEVEL_NOTICE     5  // Normal but significant
#define LOGLEVEL_INFO       6  // Informational
#define LOGLEVEL_DEBUG      7  // Debug information
```

**Debug Functions:**

- `dbg_print_*()` - Print various data structures
- `panic()` - Kernel panic with message

### System Calls

Located in `kernel/inc/system/` and `kernel/src/system/`

Over 60 system calls implemented across categories:

- **Process Management** - fork, exec, exit, wait, getpid, setpgid, signals
- **File Operations** - open, close, read, write, lseek, stat, chmod
- **Memory** - brk, mmap, munmap
- **IPC** - semget, semop, msgget, msgsnd, msgrcv, shmget, shmat
- **Filesystem** - mkdir, rmdir, unlink, symlink, readlink
- **Timing** - time, sleep, timer operations
- **User/Group** - getuid, setuid, getgid, setgid
- **Misc** - ioctl, fcntl, uname, reboot

See [System Calls](System-Calls.md) page for complete reference.

## Initialization Sequence

```text
1. Boot Assembly (stack.S)
   ├─ Set up minimal stack
   └─ Jump to kernel_main()

2. kernel_main() (kernel.c)
   ├─ Parse multiboot info
   ├─ Initialize GDT
   ├─ Initialize IDT
   ├─ Enable paging
   ├─ Initialize memory allocators
   ├─ Initialize VFS
   ├─ Initialize scheduler
   ├─ Initialize devices
   ├─ Load initial programs
   └─ Enable interrupts

3. Scheduler takes over
   └─ Execute init process
```

## Context Switching

The scheduler performs context switching through:

1. **Store Context** - Save current process registers to task_struct
2. **Select Next** - Choose next process based on scheduling algorithm
3. **Restore Context** - Load new process registers from its task_struct
4. **Switch CR3** - Load new page directory for memory mapping

```c
void scheduler_store_context(pt_regs_t *f, task_struct *process) {
    // Save CPU state from interrupt frame to task
    process->thread.esp0 = f->esp;
    process->thread.ss0 = f->ss;
    // ... save other registers
}

void scheduler_run(pt_regs_t *f) {
    // Store current process context
    scheduler_store_context(f, current);
    
    // Select next process
    current = select_next_process();
    
    // Switch memory context
    paging_switch_page_directory(current->mm->pgdir);
    
    // Restore registers from interrupt frame
    f->esp = current->thread.esp0;
    f->eip = current->thread.eip;
    // ... restore other registers
}
```

## Exception Handling

The kernel handles CPU exceptions like page faults, general protection faults, etc.

### Example: Page Fault Handler

```c
void page_fault_handler(pt_regs_t *regs) {
    unsigned long addr;
    asm("mov %%cr2, %0" : "=r" (addr));
    
    // Check if fault address is in a valid vm_area
    vm_area_t *vma = find_vma(current, addr);
    if (!vma) {
        // Invalid access - send SIGSEGV signal
        send_sig(SIGSEGV, current);
    } else {
        // Allocate page on demand
        allocate_page_on_fault(vma, addr);
    }
}
```

## Process Lifecycle

```text
1. Process Creation (fork)
   ├─ Allocate new task_struct
   ├─ Copy parent's memory (with COW)
   ├─ Copy file descriptors
   ├─ Copy signal handlers
   └─ Add to scheduler runqueue

2. Process Execution (exec)
   ├─ Load ELF binary
   ├─ Clear old memory maps
   ├─ Set up new address space
   └─ Jump to entry point

3. Process Termination (exit)
   ├─ Close file descriptors
   ├─ Free memory
   ├─ Notify parent (SIGCHLD)
   ├─ Reparent children to init
   └─ Remove from scheduler
```

## Key Design Patterns

**Spinlocks** - For kernel data structure synchronization:

```c
spinlock_t lock;
spin_lock(&lock);
// Critical section
spin_unlock(&lock);
```

**Memory Caches** - For efficient object allocation:

```c
kmem_cache_t *cache = kmem_cache_create("name", size, ...);
void *obj = kmem_cache_alloc(cache);
kmem_cache_free(cache, obj);
```

**Lists** - For kernel collections:

```c
typedef struct list_head {
    struct list_head *prev, *next;
} list_head_t;
// Useful for process queues, file descriptors, etc.
```

## Build Configuration

The kernel supports several CMake options to customize behavior:

```bash
cmake .. -DCONFIG_SCHEDULER=CFS          # Scheduler algorithm
cmake .. -DKEYBOARD_LAYOUT=IT            # Keyboard layout
cmake .. -DENABLE_KERNEL_LOGGING=ON      # Debug logging
cmake .. -DENABLE_TRACE_MALLOC=ON        # Memory tracing
```

See [Building MentOS](Building-MentOS.md) for complete build options.

## Further Reading

- [Architecture](Architecture.md) - Overall project structure
- [System Calls](System-Calls.md) - Complete syscall reference
- [IPC](IPC.md) - Inter-Process Communication details
- [Filesystem](Filesystem.md) - Virtual filesystem and storage
- [Debugging](Debugging.md) - Kernel debugging techniques
