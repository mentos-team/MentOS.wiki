# Development Guide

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
set(PROGRAMS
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

Edit `kernel/inc/system/syscall_types.h`:

```c
#define __NR_fork       2
#define __NR_read       3
// ... existing syscalls ...
#define __NR_myfunction 100  ← Add new syscall number
```

### 2. Implement in Kernel

Create `kernel/src/system/my_function.c`:

```c
#include <process/process.h>
#include <system/syscall.h>

long sys_myfunction(int arg1, int arg2)
{
    // Your kernel code here
    printk("sys_myfunction called with %d, %d\n", arg1, arg2);
    
    // Access current process
    task_struct *task = get_current_process();
    
    // Return value
    return arg1 + arg2;
}
```

### 3. Register in Dispatcher

Edit `kernel/src/system/syscall.c`:

```c
long sys_myfunction(int arg1, int arg2); // Declare

// In syscall_handler():
switch (syscall_number) {
    case __NR_fork:
        return sys_fork(f);
    // ... existing cases ...
    case __NR_myfunction:
        return sys_myfunction(arg0, arg1);  ← Add handler
    default:
        return -ENOSYS;
}
```

### 4. Create Userspace Wrapper

Create `lib/src/unistd/myfunction.c`:

```c
#include <unistd.h>
#include <sys/syscall.h>

int myfunction(int arg1, int arg2)
{
    return _syscall2(__NR_myfunction, arg1, arg2);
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
#include <klib/printk.h>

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

1. Create `kernel/src/process/sched_custom.c`
2. Implement scheduler interface:

   ```c
   void scheduler_custom_init(void);
   task_struct *scheduler_custom_pick_next(void);
   void scheduler_custom_enqueue(task_struct *task);
   ```

3. Register in `kernel/CMakeLists.txt`
4. Add CMake option in root `CMakeLists.txt`

## Adding File System Support

### 1. Implement VFS Operations

Create `kernel/src/fs/myfs.c`:

```c
#include <fs/vfs.h>

static vfs_file_operations_t myfs_file_ops = {
    .open_f    = myfs_open,
    .close_f   = myfs_close,
    .read_f    = myfs_read,
    .write_f   = myfs_write,
};

static vfs_sys_operations_t myfs_sys_ops = {
    .mount_f   = myfs_mount,
    .umount_f  = myfs_umount,
};

int myfs_init(void)
{
    // Register filesystem
    return vfs_register_filesystem("myfs", &myfs_sys_ops);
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

### Unit Tests

Create tests in `userspace/tests/`:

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

### Integration Tests

Run full test suite:

```bash
make qemu-test
```

### Manual Testing

```bash
make qemu
# Manually test features
```

## Debugging Tips

### 1. Use printk in Kernel

```c
pr_debug("Value = %d\n", value);
pr_info("Function called\n");
pr_err("Error occurred: %d\n", errno);
```

See [[Debugging#Kernel Logging]].

### 2. Use printf in Userspace

```c
printf("Debug: x=%d, y=%d\n", x, y);
```

### 3. Use GDB

```bash
make qemu-gdb
# In another terminal:
gdb
(gdb) break sys_myfunction
(gdb) continue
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
#include <process/process.h>

task_struct *current = get_current_process();
pid_t pid = current->pid;
```

### Allocating Memory in Kernel

```c
#include <mem/kmem.h>

void *ptr = kmalloc(size);
// Use ptr
kfree(ptr);
```

### Copying Data Between Kernel/User Space

```c
#include <mem/vmem.h>

// User to kernel
copy_from_user(kernel_buf, user_ptr, size);

// Kernel to user
copy_to_user(user_ptr, kernel_buf, size);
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
