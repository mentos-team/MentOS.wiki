Learn how to add new programs and features to MentOS.

## Adding a New Program

### 1. Create the Source File

Create a new `.c` file in `userspace/bin/` (or `userspace/tests/` for tests):

```bash
cd userspace/bin
```

Create `hello.c`:

```c
#include <stdio.h>
#include <stdlib.h>

int main(int argc, char *argv[])
{
    printf("Hello from MentOS!\n");
    
    if (argc > 1) {
        printf("Arguments:\n");
        for (int i = 1; i < argc; i++) {
            printf("  argv[%d] = %s\n", i, argv[i]);
        }
    }
    
    return 0;
}
```

### 2. Add to CMakeLists.txt

Edit `userspace/bin/CMakeLists.txt` and add your program to the list:

```cmake
# Add the executables (manually).
set(PROGRAM_LIST
    cat.c
    chmod.c
    # ... existing programs ...
    hello.c        ← Add your program here
)
```

For tests, edit `userspace/tests/CMakeLists.txt` instead.

### 3. Build

```bash
cd build
make
make filesystem
```

### 4. Test

```bash
make qemu
# At shell prompt:
hello
hello arg1 arg2
```

## Adding a System Call

System calls allow userspace programs to request kernel services.

### 1. Define Syscall Number

Edit `lib/inc/system/syscall_types.h`:

```c
#define __NR_fork       2
#define __NR_read       3
// ... existing syscalls ...
#define __NR_shmget                 398  // last existing number
#define __NR_myfunction             399  ← Add new syscall number here
#define SYSCALL_NUMBER              400  ← and bump the table size (was 399)
```

**Do not pick an arbitrary small number.** The numbers in this header follow the Linux/i386 ABI,
and most low numbers are already taken (`100` is `__NR_fstatfs`, for instance) — reusing one
would silently shadow an existing call. MentOS's own additions are appended past the Linux
range: `__NR_waitperiod` is 387, and the System V IPC calls run 388–398.

`SYSCALL_NUMBER` is the **size of the dispatch table**, not a count of implemented syscalls; the
dispatcher rejects any number `>=` it with `-ENOSYS`. Bump it only when your new number reaches
it. See [[System Calls]].

### 2. Implement in Kernel

Put the implementation in the subsystem it belongs to — filesystem calls in `kernel/src/fs/`,
process calls in `kernel/src/process/`, memory calls in `kernel/src/mem/`. Only genuinely
cross-cutting calls belong in `kernel/src/system/`. Declare the prototype in
`kernel/inc/system/syscall.h` next to the other `sys_*` declarations.

```c
// Per-file logging setup, before any other include.
#include "sys/kernel_levels.h"
#define __DEBUG_HEADER__ "[MYFUN]"
#define __DEBUG_LEVEL__  LOGLEVEL_NOTICE
#include "io/debug.h"

#include "errno.h"
#include "process/scheduler.h"

long sys_myfunction(int arg1, int arg2)
{
    pr_debug("sys_myfunction called with %d, %d\n", arg1, arg2);

    // Access current process
    task_struct *task = scheduler_get_current_process();

    // Validate everything that came from userspace: MentOS has no
    // copy_from_user()/copy_to_user() helpers, so nothing does it for you.
    if (arg2 == 0) {
        return -EINVAL;   // errors are NEGATED errno values
    }

    return arg1 + arg2;
}
```

### 3. Register in Dispatcher

Edit `kernel/src/system/syscall.c`:

```c
long sys_myfunction(int arg1, int arg2); // Declare

// In syscall_init():
sys_call_table[__NR_myfunction] = (SystemCall)sys_myfunction;
```

### 4. Create Userspace Wrapper

Create `lib/src/unistd/myfunction.c`:

```c
#include "errno.h"
#include "system/syscall_types.h"
#include "unistd.h"

int myfunction(int arg1, int arg2)
{
    long __res;
    __inline_syscall_2(__res, myfunction, arg1, arg2);
    __syscall_return(int, __res);
}
```

### 5. Add Header Declaration

Edit `lib/inc/unistd.h` (or appropriate header):

```c
int myfunction(int arg1, int arg2);
```

### 6. Test

Create test program `userspace/tests/t_myfunction.c`:

```c
#include <stdio.h>
#include <unistd.h>

int main(void)
{
    int result = myfunction(10, 20);
    printf("myfunction(10, 20) = %d\n", result);
    return 0;
}
```

Build and test:

```bash
make
make filesystem
make qemu
# At shell:
/bin/tests/t_myfunction
```

## Adding a Device Driver

### 1. Create Driver Source

Create `kernel/src/drivers/mydevice.c`:

```c
#include <io/port_io.h>
#include <system/printk.h>

#define MYDEVICE_PORT 0x3F8  // Example I/O port

void mydevice_init(void)
{
    pr_info("Initializing mydevice driver\n");
    
    // Initialize hardware
    outportb(MYDEVICE_PORT, 0x00);
}

int mydevice_read(void)
{
    return inportb(MYDEVICE_PORT);
}

void mydevice_write(uint8_t data)
{
    outportb(MYDEVICE_PORT, data);
}
```

### 2. Add Header

Create `kernel/inc/drivers/mydevice.h`:

```c
#pragma once

void mydevice_init(void);
int mydevice_read(void);
void mydevice_write(uint8_t data);
```

### 3. Initialize Driver

Edit `kernel/src/kernel.c` in `kmain()`:

```c
#include <drivers/mydevice.h>

void kmain(/* ... */)
{
    // ... existing initialization ...
    
    mydevice_init();  ← Initialize your driver
    
    // ... rest of kernel init ...
}
```

### 4. Use Driver (Optional Syscall)

Create syscalls to interact with the device from userspace (follow "Adding a System Call" steps).

## Modifying the Scheduler

See [[Scheduling]] for details on scheduler algorithms.

### Changing Algorithm

```bash
cd build
cmake .. -DSCHEDULER_TYPE=SCHEDULER_CFS
make
```

### Adding Custom Scheduler

A scheduling policy in MentOS is **one function**, not a new module. All policies live in
`kernel/src/process/scheduler_algorithm.c`, and everything else — context saving, page-directory
switching, TSS updates — is policy-independent and already handled by `scheduler_reschedule_from_trap()`.
Voluntary blocking uses the separate `schedule()` entry point and the same policy-independent
context-switch mechanism; read [[Kernel Context Switching]] before
changing wait queues or syscall blocking paths.

1. Add a `__scheduler_custom()` function in
   `kernel/src/process/scheduler_algorithm.c`, guarded like the existing ones:

   ```c
   static inline task_struct *__scheduler_custom(runqueue_t *runqueue, bool_t skip_periodic)
   {
   #ifdef SCHEDULER_CUSTOM
       /* pick and return a TASK_RUNNING entry from runqueue->queue */
   #else
       return __scheduler_rr(runqueue, skip_periodic);
   #endif
   }
   ```

2. Add a branch for it in the `#if defined(SCHEDULER_RR) / #elif ...` chain in
   `scheduler_pick_next_task()`, same file.
3. Append `SCHEDULER_CUSTOM` to `SCHEDULER_TYPES` in `kernel/CMakeLists.txt`.

No new source file and no other CMake change is needed. See [[Scheduling]] — and note that the
five non-RR policies shipped with MentOS are deliberately incomplete student exercises, so
`__scheduler_priority()` and friends are good templates to read.

## Adding File System Support

### 1. Implement VFS Operations

Create `kernel/src/fs/myfs.c`:

```c
#include <fs/vfs.h>
#include <fs/vfs_types.h>

static vfs_file_t *myfs_mount_callback(const char *path, const char *device);

static file_system_type_t myfs_file_system_type = {
    .name  = "myfs",
    .fs_flags = 0,
    .mount = myfs_mount_callback,
};

int myfs_init(void)
{
    return vfs_register_filesystem(&myfs_file_system_type);
}
```

### 2. Implement Functions

```c
static vfs_file_t *myfs_open(const char *path, int flags, mode_t mode)
{
    // Open file logic
}

static int myfs_read(vfs_file_t *file, char *buf, off_t offset, size_t nbyte)
{
    // Read logic
}

// ... etc
```

### 3. Register Filesystem

In `kernel/src/kernel.c`:

```c
myfs_init();
```

## Testing Your Changes

MentOS has **two** test suites, and a kernel change usually deserves attention in both. See
[[Unit Testing]] for the full picture.

### Userspace tests

Create the test in `userspace/tests/`:

```c
// t_myfeature.c
#include <stdio.h>
#include <assert.h>

int main(void)
{
    int result = myfunction(5, 10);
    assert(result == 15);

    printf("Test passed!\n");
    return 0;
}
```

Then register it in **two** places — building it is not enough for it to run:

1. add `t_myfeature.c` to `TEST_LIST` in `userspace/tests/CMakeLists.txt`;
2. add `"t_myfeature"` to `all_tests[]` in `userspace/bin/runtests.c`.

### Kernel tests

If your change is below the syscall boundary (allocators, paging, VFS internals, scheduler
data structures), add a suite under `kernel/src/tests/unit/`, expose a single
`void test_myfeature(void)` aggregator, and register it in the `test_functions[]` table in
`kernel/src/tests/runner.c`. Build with `-DENABLE_KERNEL_TESTS=ON`.

### Running everything

```bash
make qemu-test          # userspace suite; results in build/test.log
```

```bash
cmake .. -DENABLE_KERNEL_TESTS=ON && make && make qemu    # kernel suite, during boot
```

### Manual Testing

```bash
make qemu
# Manually test features
```

## Debugging Tips

### 1. Use the `pr_*` macros in the kernel

```c
pr_debug("Value = %d\n", value);
pr_info("Function called\n");
pr_err("Error occurred: %d\n", errno);
```

See the *Kernel Logging* section of [[Debugging]].

### 2. Use printf in Userspace

```c
printf("Debug: x=%d, y=%d\n", x, y);
```

### 3. Use GDB

```bash
make qemu-gdb
# In another terminal (from build/):
gdb --quiet --command=gdb.run
```

### 4. Check Logs

Kernel messages appear in terminal running `make qemu`.

## Code Style

Follow the C coding guidelines from `.github/copilot-instructions.md`:

- **Functions/variables**: `snake_case`
- **Types/structs**: `CamelCase` or `snake_case_t`
- **Constants**: `UPPER_CASE`
- **Initialization**: Always initialize variables
- **Error handling**: Use return codes or errno
- **Comments**: Document non-obvious code

Example:

```c
// Good
int calculate_sum(int a, int b)
{
    int result = a + b;  // Initialize variables
    return result;
}

// Bad
int CalculateSum(int a, int b)
{
    int result;  // Uninitialized
    result = a + b;
    return result;
}
```

## Common Patterns

### Getting Current Process

```c
#include <process/scheduler.h>

task_struct *current = scheduler_get_current_process();
pid_t pid = current->pid;
```

### Allocating Memory in Kernel

```c
#include "mem/alloc/slab.h"

void *ptr = kmalloc(size);   // a macro over pr_kmalloc(), so allocations can be traced
if (!ptr) {
    return -ENOMEM;
}
// Use ptr
kfree(ptr);
```

Build with `-DENABLE_KMEM_TRACE=ON` to have every `kmalloc`/`kfree` logged with its call site.

### Copying Data Between Kernel/User Space

**MentOS has no `copy_to_user()` / `copy_from_user()`.** If you have seen those in Linux
documentation or in a generic OS tutorial, do not reach for them here — they do not exist in
this tree, and there is no `access_ok()` either. A syscall handler runs with the calling
process's page directory still installed, so existing handlers simply dereference user pointers
after checking them for `NULL` and for implausible sizes. Do the same, and be aware that a bad
user pointer will fault *inside the kernel*.

For copying between two *different* address spaces (which is a different problem — it is what
`fork()` does), there is:

```c
#include "mem/mm/vmem.h"

// Copy between address spaces (src/dst are mm_struct_t* + virtual addrs)
vmem_memcpy(dst_mm, dst_vaddr, src_mm, src_vaddr, size);
```

### File Operations

```c
#include <fs/vfs.h>

// Open file
vfs_file_t *file = vfs_open("/path/to/file", O_RDONLY, 0);

// Read
char buf[256];
ssize_t bytes = vfs_read(file, buf, 0, sizeof(buf));

// Close
vfs_close(file);
```

## Build System Tips

### Rebuild After Changes

```bash
# Kernel change
make kernel.bin
make bootloader.bin

# Userspace program
make programs
make filesystem

# Library change
make libc
make programs
make filesystem

# CMake config change
cd build
cmake ..
make
```

### Parallel Builds

```bash
make -j$(nproc)
```

### Clean Build

```bash
make clean
# or
rm -rf build && mkdir build && cd build && cmake .. && make
```

## Next Steps

- [[Kernel]] - Understand kernel internals
- [[System Calls]] - Syscall interface details
- [[Debugging]] - Advanced debugging techniques
- [[Contributing]] - Submit your changes

---

**Previous**: [[Running MentOS]] | **Next**: [[Debugging]] →
