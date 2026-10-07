This page teaches you how system calls work and how to use and implement them in MentOS.

The detailed trust-boundary rules are collected in [[Syscall Boundaries and Security]].
`execve()` has its own pipeline documentation in [[Execve and ELF]].

## What are System Calls?

System calls are the **only way** userspace programs can request services from the kernel. They provide a controlled interface between user mode (ring 3) and kernel mode (ring 0).

**Why do we need them?**

- User programs cannot directly access hardware, memory management, or privileged CPU instructions
- The kernel validates user-controlled pointers, lengths, and flags at the syscall boundary;
  opaque arguments are validated by the subsystem that interprets them
- System calls provide a stable API that programs can rely on

MentOS registers **80** system-call handlers (count them in `syscall_init()`,
`kernel/src/system/syscall.c` — that function is the authoritative list) across these
categories:

- **Process management** - fork, exec, exit, wait, signals
- **File operations** - open, read, write, close, stat
- **Memory management** - brk, mmap, munmap
- **IPC** - semaphores, message queues, shared memory
- **Networking** - (not implemented)

They follow Unix/POSIX conventions and use Linux/i386 numbering, but MentOS is **not** a
POSIX-conformant system: many standard calls have a `__NR_*` number without a handler behind
them, and some implemented ones simplify the standard's semantics. See the note on
`SYSCALL_NUMBER` under *Implementing a New System Call* below.

## How System Calls Work

### The Complete Flow

```text
Userspace Program                  Kernel
-----------------                  ------

1. Call libc wrapper:
   read(fd, buf, 100)
        ↓
2. Wrapper prepares arguments:
   eax = syscall number (3)
   ebx = fd
   ecx = buf
   edx = 100
        ↓
3. Execute INT 0x80          →    4. CPU switches to kernel mode
                                     - Save user context (registers, stack)
                                     - Switch to kernel stack
                                     - Jump to syscall_handler()
                                          ↓
                                  5. Dispatcher reads eax
                                     - Reject eax >= SYSCALL_NUMBER with -ENOSYS
                                     - Look up sys_call_table[eax]
                                     - Call sys_read(ebx, ecx, edx)
                                          ↓
                                  6. sys_read executes:
                                     - Validate file descriptor
                                     - Check permissions
                                     - Copy data to user buffer
                                     - Return byte count in eax
                                          ↓
                                  7. Return to userspace
                                     - Restore user context
                                     - Switch back to user mode
        ↓
8. read() returns eax value
   to program
```

### x86 System Call Convention

**Syscall Invocation:** `INT 0x80`

**Registers:**

- `eax` - Syscall number (e.g., 3 for read, 4 for write)
- `ebx` - First argument
- `ecx` - Second argument
- `edx` - Third argument
- `esi` - Fourth argument
- `edi` - Fifth argument

**Return:**

- `eax` - Return value, or a **negated errno** on failure (`-EINVAL`, `-ENOSYS`, ...). The libc
  wrapper's `__syscall_return` macro turns a negative value into `errno = -value; return -1;`.

**Four exceptions to the register convention.** `fork`, `clone`, `execve` and `sigreturn` do not
receive unpacked registers. The dispatcher hands them the saved interrupt frame `pt_regs_t *f`
as their single argument, because they must read and modify the register state the CPU will
return through — `sys_fork()` for instance sets the *child's* saved EAX to 0. Do not assume
every syscall is a plain C function call with the same dispatch.

### Example: What Happens When You Call `write()`

```c
// Your code
#include <unistd.h>

int main() {
    write(1, "Hello\n", 6);  // Write to stdout
    return 0;
}
```

**Step-by-step execution:**

```c
// 1. Libc wrapper (lib/src/unistd/write.c)
ssize_t write(int fd, const void *buf, size_t nbytes)
{
    long __res;
    __inline_syscall_3(__res, write, fd, buf, nbytes);
    __syscall_return(ssize_t, __res);
}

// 2. Interrupt/ISR dispatch (kernel/src/descriptor_tables/interrupt.c)
//    INT 0x80 → syscall_handler() (installed by kernel/src/system/syscall.c)

// 3. Syscall dispatcher (kernel/src/system/syscall.c)
void syscall_handler(pt_regs_t *f)
{
    switch_fpu();

    if (f->eax >= SYSCALL_NUMBER) {
        f->eax = -ENOSYS;              // note the MINUS: errors are negated errno values
    } else {
        SystemCall5 fun = (SystemCall5)sys_call_table[f->eax];
        unsigned args[5] = {0};

        // These four need the saved register frame itself, not unpacked arguments.
        if ((f->eax == __NR_fork) || (f->eax == __NR_clone) ||
            (f->eax == __NR_execve) || (f->eax == __NR_sigreturn)) {
            args[0] = (uintptr_t)f;
        } else {
            args[0] = f->ebx;
            args[1] = f->ecx;
            args[2] = f->edx;
            args[3] = f->esi;
            args[4] = f->edi;
        }

        f->eax = fun(args[0], args[1], args[2], args[3], args[4]);
    }

    scheduler_reschedule_from_trap(f);                  // trap-boundary reschedule
    unswitch_fpu();
}

// 4. Actual syscall implementation (kernel/src/fs/read_write.c)
ssize_t sys_write(int fd, const void *buf, size_t nbytes)
{
    task_struct *task = scheduler_get_current_process();

    if (fd < 0 || fd >= task->max_fd) {
        return -EMFILE;
    }

    vfs_file_descriptor_t *vfd = &task->fd_list[fd];
    if (vfd->file_struct == NULL) {
        return -ENOSYS;
    }

    if (!bitmask_check(vfd->flags_mask, O_WRONLY | O_RDWR)) {
        return -EROFS;
    }

    int written = vfs_write(vfd->file_struct, buf, vfd->file_struct->f_pos, nbytes);
    if (written > 0) {
        vfd->file_struct->f_pos += written;
    }
    return written;
}
```

`scheduler_reschedule_from_trap()` runs after the syscall returns to the common trap boundary. A
syscall that must block (for example `read()` on an empty pipe or `waitpid()` without `WNOHANG`)
does not return to userspace to poll: its kernel implementation queues the task, calls `schedule()`,
and continues at the original call site when woken. See [[Kernel Context Switching]].

## Your First System Call

Let's write a simple program that directly uses a syscall without libc wrappers to understand the raw mechanism.

### Example: Direct Syscall to Write

Create [userspace/bin/syscall_demo.c](../blob/main/userspace/bin/syscall_demo.c):

```c
// Direct syscall demo - bypasses libc wrappers

#include <stddef.h>
#include <system/syscall_types.h>

// Helper function to invoke syscalls
static inline long syscall3(long number, long arg1, long arg2, long arg3)
{
    long result;
    asm volatile(
        "int $0x80"
        : "=a" (result)
        : "a" (number), "b" (arg1), "c" (arg2), "d" (arg3)
        : "memory"
    );
    return result;
}

int main(void)
{
    const char *message = "Hello from direct syscall!\n";
    int length = 27;

    // sys_write(STDOUT, message, length)
    syscall3(__NR_write, 1, (long)message, length);
    return 0;
}
```

**What's happening:**

- `syscall3()` loads the syscall number into `eax`, arguments into `ebx/ecx/edx`,
  and executes `int 0x80`.
- The program uses libc for startup/exit, but bypasses libc wrappers for the write.

### Build and Test

Add `syscall_demo.c` to the `PROGRAM_LIST` in [userspace/bin/CMakeLists.txt](../blob/main/userspace/bin/CMakeLists.txt) and build as usual:

```bash
cd build
make programs
make filesystem
make qemu
```

**Output:**

```
Hello from direct syscall!
```

## Common System Call Patterns

Now let's look at practical examples using libc wrappers (much easier than raw syscalls!).

### Pattern 1: File I/O

Reading and writing files is the most common syscall pattern.

```c
#include <fcntl.h>
#include <unistd.h>
#include <stdio.h>

int main(void)
{
    char buffer[256];
    
    // 1. Open file (syscall: sys_open)
    int fd = open("/etc/motd", O_RDONLY);
    if (fd < 0) {
        perror("open");
        return 1;
    }
    
    // 2. Read data (syscall: sys_read)
    ssize_t bytes = read(fd, buffer, sizeof(buffer) - 1);
    if (bytes < 0) {
        perror("read");
        close(fd);
        return 1;
    }
    
    // 3. Null-terminate and display
    buffer[bytes] = '\0';
    printf("Read %d bytes:\n%s\n", bytes, buffer);
    
    // 4. Close file (syscall: sys_close)
    close(fd);
    
    return 0;
}
```

**Syscalls used:**

- `open()` → `sys_open(pathname, flags, mode)`
- `read()` → `sys_read(fd, buffer, count)`
- `close()` → `sys_close(fd)`

**Key points:**

- Always check return values (negative = error)
- File descriptors are integers (0=stdin, 1=stdout, 2=stderr, 3+ user files)
- Remember to close files to free kernel resources

### Pattern 2: Process Creation

Creating child processes requires `fork()` and understanding parent/child separation.

```c
#include <unistd.h>
#include <sys/wait.h>
#include <stdio.h>

int main(void)
{
    printf("Parent PID: %d\n", getpid());
    
    // 1. Fork creates child process (syscall: sys_fork)
    pid_t pid = fork();
    
    if (pid < 0) {
        // Error
        perror("fork");
        return 1;
        
    } else if (pid == 0) {
        // Child process
        printf("Child PID: %d, Parent PID: %d\n", getpid(), getppid());
        
        // Do child work
        sleep(2);
        printf("Child exiting\n");
        return 42;  // Exit status
        
    } else {
        // Parent process
        printf("Parent created child PID: %d\n", pid);
        
        // Wait for child (syscall: sys_waitpid)
        int status;
        pid_t child = waitpid(pid, &status, 0);
        
        if (WIFEXITED(status)) {
            printf("Child %d exited with status %d\n",
                   child, WEXITSTATUS(status));
        }
    }
    
    return 0;
}
```

**Syscalls used:**

- `getpid()` → `sys_getpid()`
- `fork()` → `sys_fork()` - creates child copy
- `getppid()` → `sys_getppid()` - get parent PID
- `waitpid()` → `sys_waitpid(pid, status, options)`

**Output:**

```bash
Parent PID: 5
Parent created child PID: 6
Child PID: 6, Parent PID: 5
Child exiting
Child 6 exited with status 42
```

**Key points:**

- `fork()` returns **twice**: 0 in child, child PID in parent
- Child is **exact copy** with separate memory
- Parent should `waitpid()` to collect child exit status
- Use `WIFEXITED()` and `WEXITSTATUS()` macros for status

### Pattern 3: Program Execution

Combining `fork()` + `execve()` to run other programs.

```c
#include <unistd.h>
#include <sys/wait.h>
#include <stdio.h>

int main(void)
{
    pid_t pid = fork();
    
    if (pid == 0) {
        // Child: execute /bin/ls
        char *argv[] = {"/bin/ls", "-l", "/etc", NULL};
        char *envp[] = {NULL};
        
        // syscall: sys_execve - replaces child with /bin/ls
        execve("/bin/ls", argv, envp);
        
        // Only reached if execve fails
        perror("execve");
        return 1;
        
    } else {
        // Parent: wait for ls to finish
        waitpid(pid, NULL, 0);
        printf("ls finished\n");
    }
    
    return 0;
}
```

**Syscalls used:**

- `fork()` → `sys_fork()`
- `execve()` → `sys_execve(path, argv, envp)` - load new program
- `waitpid()` → `sys_waitpid(pid, NULL, 0)`

**Key points:**

- `execve()` **replaces** the calling process's memory
- Does **not return** on success (new program runs)
- Only returns -1 if it **fails** to load
- Arguments: program path, argv array, environment array

### Pattern 4: Signal Handling

Signals are asynchronous notifications (like SIGINT from Ctrl+C).

```c
#include <signal.h>
#include <unistd.h>
#include <stdio.h>

void signal_handler(int signum)
{
    printf("\nCaught signal %d (SIGINT)\n", signum);
    printf("Cleaning up...\n");
    exit(0);
}

int main(void)
{
    // Install signal handler (syscall: sys_sigaction)
    struct sigaction sa = {0};
    sa.sa_handler = signal_handler;
    sigaction(SIGINT, &sa, NULL);
    
    printf("Running... press Ctrl+C to stop\n");
    
    while (1) {
        printf(".");
        fflush(stdout);
        sleep(1);  // syscall: sys_nanosleep
    }
    
    return 0;
}
```

**Syscalls used:**

- `sigaction()` → `sys_sigaction(signum, act, oldact)` - install handler
- `sleep()` → `sys_nanosleep()` - sleep for seconds
- `exit()` → `sys_exit(status)` - terminate

**Output:**

```bash
Running... press Ctrl+C to stop
.....^C
Caught signal 2 (SIGINT)
Cleaning up...
```

**Key points:**

- Signals interrupt normal program flow
- Handler runs in same process context
- Common signals: SIGINT (2), SIGTERM (15), SIGCHLD (17), SIGKILL (9)
- SIGKILL and SIGSTOP cannot be caught

### Pattern 5: Error Handling

All syscalls return errors consistently.

```c
#include <fcntl.h>
#include <unistd.h>
#include <errno.h>
#include <string.h>
#include <stdio.h>

int main(void)
{
    // Try to open non-existent file
    int fd = open("/non/existent/file", O_RDONLY);
    
    if (fd < 0) {
        // Syscall failed - check errno
        printf("Error code: %d\n", errno);
        printf("Error name: %s\n", strerror(errno));
        
        // Common errors:
        switch (errno) {
        case ENOENT:  // No such file or directory
            printf("File not found\n");
            break;
        case EACCES:  // Permission denied
            printf("Access denied\n");
            break;
        case EMFILE:  // Too many open files
            printf("File descriptor limit reached\n");
            break;
        default:
            printf("Unknown error\n");
        }
        
        return 1;
    }
    
    // Success path
    close(fd);
    return 0;
}
```

**Output:**

```bash
Error code: 2
Error name: No such file or directory
File not found
```

**Key points:**

- Negative return = error (usually -1)
- `errno` global variable contains error code
- Use `perror()` or `strerror()` for human-readable messages
- Common errors:
  - `ENOENT` (2) - File not found
  - `EACCES` (13) - Permission denied
  - `EINVAL` (22) - Invalid argument
  - `ENOSYS` (38) - Function not implemented

## Implementing a New System Call

Want to add a new syscall to MentOS? Here's the complete process.

### Example: Adding `sys_hello()`

Let's add a simple `hello()` syscall that returns a greeting string.

**Step 1: Pick a system-call number** in
[lib/inc/system/syscall_types.h](../blob/main/lib/inc/system/syscall_types.h).

This is the header *both* sides share: the libc wrapper uses `__NR_hello` to load EAX, and the
kernel uses it to index `sys_call_table`. It is **not** `kernel/inc/system/syscall.h` — that
header only declares the `sys_*` prototypes.

The numbers here follow the **Linux/i386** ABI (`__NR_exit` is 1, `__NR_fork` is 2,
`__NR_write` is 4, ...) so that MentOS programs use familiar numbering. MentOS's own additions
are appended past the Linux range — `__NR_waitperiod` is 387, and the System V IPC calls run
from 388 to 398.

```c
// lib/inc/system/syscall_types.h
#define __NR_shmget                 398 ///< System-call number for `shmget`
#define __NR_hello                  399 ///< Our new syscall number

#define SYSCALL_NUMBER              400 ///< Size of the dispatch table (was 399)
```

> **`SYSCALL_NUMBER` is a table bound, not a count.** It is the size of `sys_call_table[]`, and
> the dispatcher rejects anything `>=` it with `-ENOSYS`. Today it is **399** — that does *not*
> mean MentOS implements 399 system calls. `syscall_init()` currently registers **80** handlers.
> Three different things are involved, and confusing them is the single most common mistake on
> this page:
>
> 1. **an ABI number exists** — there is a `__NR_foo` define;
> 2. **the table has room for it** — the number is below `SYSCALL_NUMBER`;
> 3. **a handler is actually registered** — `syscall_init()` assigns `sys_call_table[__NR_foo]`.
>
> All three are needed. `__NR_clone` is a live example of (1) and (2) without (3): it has a
> number, the dispatcher even special-cases it, but no `sys_clone` is registered anywhere.

> **What actually happens if you get this wrong.** The dispatcher checks only the *range*:
>
> ```c
> if (f->eax >= SYSCALL_NUMBER) { f->eax = -ENOSYS; }
> else { SystemCall5 fun = (SystemCall5)sys_call_table[f->eax]; ... fun(...); }
> ```
>
> There is **no NULL check** on the table entry. `sys_call_table` is a global array, so
> unregistered slots are `NULL`, and invoking a number that is in range but unregistered calls
> through a NULL function pointer from ring 0. The file defines a
> `sys_ni_syscall()` returning `-ENOSYS` for exactly this purpose, but nothing installs it. So:
> forgetting step 3 does not give you a clean `ENOSYS` — it crashes the kernel. Register your
> handler.

If your call has a Linux equivalent that already has a `__NR_*` define but no handler, reuse
that number instead of inventing one, and leave `SYSCALL_NUMBER` alone.

**Step 2: Declare and implement the kernel handler.**

Declare it in [kernel/inc/system/syscall.h](../blob/main/kernel/inc/system/syscall.h) alongside
the other `sys_*` prototypes, and implement it in the subsystem it belongs to — filesystem calls
go in `kernel/src/fs/`, process calls in `kernel/src/process/`, and so on. Only genuinely
cross-cutting calls belong in `kernel/src/system/syscall.c` itself.

```c
/// @brief Returns a greeting message to userspace.
/// @param buffer User buffer to write message.
/// @param size   Size of user buffer.
/// @return Number of bytes written, or negative error code.
int sys_hello(char *buffer, size_t size)
{
    const char *message = "Hello from kernel!\n";
    size_t msg_len = strlen(message);

    // Validate the arguments: userspace can pass anything at all.
    if (!buffer || size == 0) {
        return -EINVAL;
    }

    // Don't overflow the user buffer.
    if (msg_len > size) {
        msg_len = size;
    }

    memcpy(buffer, message, msg_len);

    return msg_len;
}
```

> **On user pointers.** Linux kernels copy across the user/kernel boundary with
> `copy_to_user()` / `copy_from_user()`, which fault gracefully on a bad address.
> **MentOS has no such helpers** — a search of the current tree finds no generic
> `copy_to_user`/`copy_from_user`/`access_ok` API. Existing syscalls dereference user pointers
> directly, after checking them for `NULL` and for obviously bad sizes, and rely on the fact
> that the caller's page directory is still installed. Follow whatever the surrounding
> subsystem already does, and do not write code against helper names that do not exist. This is
> a real limitation of MentOS, not a detail this page is glossing over: a malicious or buggy
> user pointer can fault inside the kernel.

**Step 3: Register the handler** in `syscall_init()`, in
[kernel/src/system/syscall.c](../blob/main/kernel/src/system/syscall.c).

`sys_call_table` is a plain global array (so it starts out all-`NULL`), and `syscall_init()`
fills in one entry per implemented call:

```c
void syscall_init(void)
{
    sys_call_table[__NR_exit]   = (SystemCall)sys_exit;
    sys_call_table[__NR_fork]   = (SystemCall)sys_fork;
    sys_call_table[__NR_read]   = (SystemCall)sys_read;
    // ... 75 more ...
    sys_call_table[__NR_hello]  = (SystemCall)sys_hello;   // <- add yours here

    isr_install_handler(SYSTEM_CALL, &syscall_handler, "syscall_handler");
}
```

There is no designated-initializer table to edit; if you skip this step your syscall number is
in range but its table slot stays `NULL`.

**Step 4: Add libc wrapper** in [lib/inc/unistd.h](../blob/main/lib/inc/unistd.h):

```c
/// Get greeting from kernel
/// @param buffer Buffer to store message
/// @param size Size of buffer
/// @return Number of bytes written, or -1 on error
int hello(char *buffer, size_t size);
```

And in [lib/src/unistd/hello.c](../blob/main/lib/src/unistd/hello.c). MentOS writes wrappers
out explicitly, using the `__inline_syscall_N` / `__syscall_return` macro pair from
`lib/inc/system/syscall_types.h` (the old `_syscallN(...)` one-liner form appears only in
commented-out form in the sources):

```c
#include "errno.h"
#include "system/syscall_types.h"
#include "unistd.h"

// _syscall2(int, hello, char *, buffer, size_t, size)
int hello(char *buffer, size_t size)
{
    long __res;
    __inline_syscall_2(__res, hello, buffer, size);
    __syscall_return(int, __res);
}
```

`__inline_syscall_2` puts `__NR_hello` in EAX and the two arguments in EBX and ECX, then
executes `int $0x80`:

```c
#define __inline_syscall_2(res, name, arg1, arg2)                        \
    __asm__ __volatile__("push %%ebx; movl %2,%%ebx; int $0x80; pop %%ebx" \
                         : "=a"(res)                                     \
                         : "0"(__NR_##name), "ri"(arg1), "c"(arg2)       \
                         : "memory");
```

`__syscall_return` then applies the Unix error convention: a negative return is turned into
`errno = -ret; return -1;`, which is why kernel handlers return `-EINVAL` rather than `EINVAL`.

You must also add the new source file so it gets built — `lib/CMakeLists.txt` globs the sources
under `lib/src/`, so simply creating the file in the right directory is enough.

**Step 5: Test it!** Create [userspace/bin/hello_test.c](../blob/main/userspace/bin/hello_test.c):

```c
#include <unistd.h>
#include <stdio.h>

int main(void)
{
    char buffer[64];
    
    int bytes = hello(buffer, sizeof(buffer));
    if (bytes < 0) {
        perror("hello");
        return 1;
    }
    
    printf("Kernel says: %.*s", bytes, buffer);
    return 0;
}
```

**Build and test:**

Add `hello_test.c` to `PROGRAM_LIST` in `userspace/bin/CMakeLists.txt`, then:

```bash
cd build
cmake ..
make
make qemu
# In MentOS:
/bin/hello_test
```

**Output:**

```bash
Kernel says: Hello from kernel!
```

### Key Implementation Points

1. **Syscall Numbers:** live in `lib/inc/system/syscall_types.h`, follow the Linux/i386 ABI,
   and must be unique. Only bump `SYSCALL_NUMBER` if your number is at or above it.
2. **Registration:** a number is not enough — `syscall_init()` must assign
   `sys_call_table[__NR_yours]`, otherwise the slot stays `NULL`.
3. **Kernel Function:** must validate every user-controlled parameter (userspace can pass
   garbage!). Pointer direction matters: readable input buffers, writable output buffers,
   bounded strings, and address-valued arguments need different checks. Opaque `ioctl`/`fcntl`
   payloads remain the responsibility of their handler.
4. **Return Values:** positive/zero = success, negative = **negated errno** (`-EINVAL`, not
   `EINVAL`); `__syscall_return` in the wrapper converts that to `-1` plus `errno`.
5. **Memory Safety:** MentOS has **no** `copy_from_user()` / `copy_to_user()` helpers. Check
   pointers and sizes explicitly and follow the conventions of the subsystem you are editing.
6. **Libc Wrapper:** write it out with `__inline_syscall_N` + `__syscall_return`.
7. **Documentation:** add Doxygen comments in the header files.
8. **Tests:** add a userspace test under `userspace/tests/` and list it in
   `userspace/tests/CMakeLists.txt`. See [[Unit Testing]].

### Safety Checks to Always Include

```c
int sys_example(void *user_ptr, size_t size, int flags)
{
    // 1. Validate pointers
    if (!user_ptr) {
        return -EINVAL;
    }
    
    // 2. Check size limits
    if (size > MAX_SIZE) {
        return -EINVAL;
    }
    
    // 3. Verify flags
    if (flags & ~VALID_FLAGS_MASK) {
        return -EINVAL;
    }
    
    // 4. Check permissions (example: must be superuser)
    task_struct *task = scheduler_get_current_process();
    if (task->uid != 0) {
        return -EPERM;
    }
    
    // 5. Safely access user memory
    char kernel_buf[256];
    if (size > sizeof(kernel_buf)) {
        return -ENOMEM;
    }
    
    // MentOS has no copy_from_user(); the caller's page directory is still
    // installed, so a plain copy works — but nothing catches a bad pointer.
    memcpy(kernel_buf, user_ptr, size);
    
    // Do work...
    
    return 0;  // Success
}
```

## System Call Quick Reference

Here's a categorized reference. **The numbers below are the values registered in
`syscall_init()`; they are taken from `lib/inc/system/syscall_types.h`, which is the
authoritative source.** Note that MentOS uses the *32-bit* Linux variants for the credential
calls (`__NR_getuid` is 199, not the legacy 24 — which the header calls `__NR_getuid16`), and
the plain rather than the `new`-prefixed variants for `stat`/`uname`.

### Process Management

| Syscall | Number | Description | Returns |
|---------|--------|-------------|---------|
| `fork()` | 2 | Create child process | 0 in child, PID in parent, -1 on error |
| `execve(path, argv, envp)` | 11 | Execute program | Does not return on success |
| `exit(status)` | 1 | Terminate process | Does not return |
| `waitpid(pid, status, options)` | 7 | Wait for child | Child PID or -1 |
| `getpid()` | 20 | Get process ID | PID |
| `getppid()` | 64 | Get parent PID | Parent PID |
| `getpgid(pid)` | 132 | Get process group | PGID or -1 |
| `setpgid(pid, pgid)` | 57 | Set process group | 0 or -1 |
| `getsid(pid)` | 147 | Get session ID | SID or -1 |
| `setsid()` | 66 | Create new session | SID or -1 |
| `nice(increment)` | 34 | Change priority | New nice value or -1 |

### User/Group Identity

| Syscall | Number | Description | Returns |
|---------|--------|-------------|---------|
| `getuid()` | 199 | Get real user ID | UID |
| `geteuid()` | 201 | Get effective user ID | EUID |
| `setuid(uid)` | 213 | Set user ID | 0 or -1 |
| `setreuid(ruid, euid)` | 203 | Set real/effective UID | 0 or -1 |
| `getgid()` | 200 | Get real group ID | GID |
| `getegid()` | 202 | Get effective group ID | EGID |
| `setgid(gid)` | 214 | Set group ID | 0 or -1 |
| `setregid(rgid, egid)` | 204 | Set real/effective GID | 0 or -1 |

### File Operations

| Syscall | Number | Description | Returns |
|---------|--------|-------------|---------|
| `open(path, flags, mode)` | 5 | Open/create file | FD or -1 |
| `close(fd)` | 6 | Close file | 0 or -1 |
| `read(fd, buf, count)` | 3 | Read from file | Bytes read, 0 on EOF, -1 on error |
| `write(fd, buf, count)` | 4 | Write to file | Bytes written or -1 |
| `lseek(fd, offset, whence)` | 19 | Seek in file | New offset or -1 |
| `creat(path, mode)` | 8 | Create file | FD or -1 |
| `unlink(path)` | 10 | Delete file | 0 or -1 |
| `stat(path, statbuf)` | 18 | Get file status | 0 or -1 |
| `fstat(fd, statbuf)` | 28 | Get file status by FD | 0 or -1 |
| `readlink(path, buf, size)` | 85 | Read symlink | Bytes read or -1 |
| `symlink(target, linkpath)` | 83 | Create symlink | 0 or -1 |
| `chmod(path, mode)` | 15 | Change permissions | 0 or -1 |
| `chown(path, owner, group)` | 212 | Change ownership | 0 or -1 |

### Directory Operations

| Syscall | Number | Description | Returns |
|---------|--------|-------------|---------|
| `mkdir(path, mode)` | 39 | Create directory | 0 or -1 |
| `rmdir(path)` | 40 | Remove directory | 0 or -1 |
| `chdir(path)` | 12 | Change working directory | 0 or -1 |
| `getcwd(buf, size)` | 183 | Get working directory | Buffer pointer or NULL |

### Memory Management

| Syscall | Number | Description | Returns |
|---------|--------|-------------|---------|
| `brk(addr)` | 45 | Set program break | 0 or -1 |
| `sbrk(increment)` | - | Adjust program break | New break or -1 |

### Time

| Syscall | Number | Description | Returns |
|---------|--------|-------------|---------|
| `time(tloc)` | 13 | Get current time | Seconds since epoch |
| `nanosleep(req, rem)` | 162 | Sleep for duration | 0 or -1 |

### Signals

| Syscall | Number | Description | Returns |
|---------|--------|-------------|---------|
| `signal(signum, handler)` | 48 | Install signal handler (old) | Previous handler or SIG_ERR |
| `sigaction(signum, act, oldact)` | 67 | Install signal handler | 0 or -1 |
| `kill(pid, sig)` | 37 | Send signal to process | 0 or -1 |
| `sigreturn()` | 119 | Return from signal handler | Does not return |
| `alarm(seconds)` | 27 | Set alarm timer | Remaining seconds |

### IPC - Semaphores

| Syscall | Number | Description | Returns |
|---------|--------|-------------|---------|
| `semget(key, nsems, flags)` | 393 | Get semaphore set | ID or -1 |
| `semop(semid, ops, nops)` | 394 | Semaphore operations | 0 or -1 |
| `semctl(semid, semnum, cmd, ...)` | 392 | Semaphore control | Varies or -1 |

### IPC - Message Queues

| Syscall | Number | Description | Returns |
|---------|--------|-------------|---------|
| `msgget(key, flags)` | 389 | Get message queue | ID or -1 |
| `msgsnd(msqid, msgp, size, flags)` | 391 | Send message | 0 or -1 |
| `msgrcv(msqid, msgp, size, type, flags)` | 390 | Receive message | Bytes received or -1 |
| `msgctl(msqid, cmd, buf)` | 388 | Message queue control | 0 or -1 |

### IPC - Shared Memory

| Syscall | Number | Description | Returns |
|---------|--------|-------------|---------|
| `shmget(key, size, flags)` | 398 | Get shared memory segment | ID or -1 |
| `shmat(shmid, addr, flags)` | 395 | Attach shared memory | Address or -1 |
| `shmdt(addr)` | 397 | Detach shared memory | 0 or -1 |
| `shmctl(shmid, cmd, buf)` | 396 | Shared memory control | 0 or -1 |

### System Information

| Syscall | Number | Description | Returns |
|---------|--------|-------------|---------|
| `uname(buf)` | 109 | Get system information | 0 or -1 |
| `reboot(magic, magic2, cmd, arg)` | 88 | Reboot system | Does not return or -1 |

## Common Error Codes

| Code | Value | Name | Description |
|------|-------|------|-------------|
| `EPERM` | 1 | Operation not permitted | Insufficient privileges |
| `ENOENT` | 2 | No such file or directory | File/path not found |
| `ESRCH` | 3 | No such process | Invalid PID |
| `EINTR` | 4 | Interrupted system call | Signal received during syscall |
| `EIO` | 5 | I/O error | Hardware error |
| `ENXIO` | 6 | No such device | Device not found |
| `E2BIG` | 7 | Argument list too long | |
| `EBADF` | 9 | Bad file descriptor | Invalid FD or FD not open |
| `ECHILD` | 10 | No child processes | No children to wait for |
| `EAGAIN` | 11 | Try again | Resource temporarily unavailable |
| `ENOMEM` | 12 | Out of memory | Cannot allocate memory |
| `EACCES` | 13 | Permission denied | File permission error |
| `EFAULT` | 14 | Bad address | Invalid pointer |
| `EBUSY` | 16 | Device or resource busy | |
| `EEXIST` | 17 | File exists | File already exists (O_CREAT | O_EXCL) |
| `ENOTDIR` | 20 | Not a directory | Path component is not a directory |
| `EISDIR` | 21 | Is a directory | Cannot write to directory |
| `EINVAL` | 22 | Invalid argument | Bad parameter value |
| `ENFILE` | 23 | Too many open files in system | System limit |
| `EMFILE` | 24 | Too many open files | Process limit |
| `ENOSPC` | 28 | No space left on device | Disk full |
| `ESPIPE` | 29 | Illegal seek | Cannot seek on pipe/socket |
| `ENOSYS` | 38 | Function not implemented | Syscall not supported |

## Hands-On Exercises

### Exercise 1: Write a Raw Syscall Program

**Goal:** Call read/write without using libc wrapper functions.

**Steps:**

1. Create `userspace/bin/raw_syscall.c`:

```c
// Minimal program that writes without libc.
// Note: there is no <sys/syscall.h> in MentOS; the numbers live in
// <system/syscall_types.h>, or you can hard-code them as below.

void _start(void) {
    // Write "Hello\n" to stdout (fd=1)
    const char *msg = "Hello from raw syscall!\n";
    int len = 24;
    
    // Manually call sys_write (syscall 4)
    // eax=4, ebx=1 (fd), ecx=msg, edx=len
    long ret;
    asm volatile(
        "int $0x80"
        : "=a"(ret)
        : "a"(4), "b"(1), "c"(msg), "d"(len)
    );
    
    // Exit via syscall 1
    asm volatile(
        "int $0x80"
        : /* no output */
        : "a"(1), "b"(0)
    );
    
    while(1);  // Unreachable, but required
}
```

1. Compile with `-nostdlib` and `-nostartfiles` (the userspace CMake rules already pass
   `-e_start`; see `userspace/bin/CMakeLists.txt`)
2. Run in MentOS and verify output
3. **Bonus:** Try reading from stdin (fd=0) using syscall 3

### Exercise 2: Implement a Simple Fork/Wait Program

**Goal:** Create a child process, monitor its execution, and reap it.

**Program:**

```c
#include <unistd.h>
#include <stdio.h>
#include <sys/wait.h>

int main() {
    pid_t pid = fork();
    
    if (pid == 0) {
        // Child process
        printf("[Child] I am child PID %d\n", getpid());
        sleep(2);
        printf("[Child] Exiting\n");
        exit(0);
    } else if (pid > 0) {
        // Parent process
        printf("[Parent] Created child PID %d\n", pid);
        int status;
        pid_t waited = wait(&status);
        printf("[Parent] Child %d exited with status %d\n", waited, status);
    } else {
        printf("Fork failed!\n");
    }
    
    return 0;
}
```

**Test:**

1. Compile and add to MentOS
2. Run it - observe parent/child messages
3. There is no `strace` in MentOS — use the GDB approach in Exercise 4, or add
   `pr_debug()` calls in the kernel handler
4. **Bonus:** Implement `waitpid()` with PID polling

### Exercise 3: Create a Semaphore and IPC Test

**Goal:** Use semaphore syscalls to synchronize processes.

**Implementation:**

```c
#include <sys/sem.h>
#include <sys/ipc.h>
#include <unistd.h>
#include <stdio.h>
#include <stdlib.h>

int main() {
    // Create semaphore set with key 12345
    int semid = semget(12345, 1, IPC_CREAT | 0666);
    if (semid < 0) {
        perror("semget");
        exit(1);
    }
    
    printf("Created semaphore set: %d\n", semid);
    
    // Initialize semaphore to 1
    union semun {
        int val;
        struct semid_ds *buf;
        ushort *array;
    } arg;
    arg.val = 1;
    semctl(semid, 0, SETVAL, arg);
    
    // Try semaphore operations (wait, signal)
    struct sembuf ops[1];
    ops[0].sem_num = 0;
    ops[0].sem_op = -1;   // Wait (decrement)
    ops[0].sem_flg = 0;
    
    printf("Waiting on semaphore...\n");
    semop(semid, ops, 1);
    printf("Got semaphore!\n");
    
    // Signal (increment)
    ops[0].sem_op = 1;
    semop(semid, ops, 1);
    printf("Released semaphore\n");
    
    return 0;
}
```

**Test:**

1. Compile and run
2. Try in two terminals to see synchronization
3. **Bonus:** Implement producer/consumer with semaphores

### Exercise 4: Trace Syscalls Your Program Makes

**Goal:** See all syscalls a program makes.

**Approach:**

Use MentOS syscall debugging (if available):

```bash
# Enable syscall tracing
make qemu-gdb

# In GDB:
(gdb) b sys_read
(gdb) b sys_write
(gdb) c

# Run your program, hit breakpoints
```

Or write to kernel log:

```c
// In kernel code
pr_debug("syscall fork called\n");
```

**Advanced:** Implement a user-space syscall tracer that logs all calls!

## Further Reading

- [[Kernel]] - Kernel architecture and components
- [[C Library]] - Standard library implementation
- [[IPC]] - Inter-process communication mechanisms
- [[File Systems]] - VFS and filesystem details
- [[Userspace Programs]] - Writing userspace programs

## See Also

**Key Source Files:**

- [kernel/inc/system/syscall.h](../blob/main/kernel/inc/system/syscall.h) - Syscall declarations
- [kernel/src/system/syscall.c](../blob/main/kernel/src/system/syscall.c) - Syscall dispatcher and table
- [kernel/src/process/](../blob/main/kernel/src/process/) - Process management syscalls
- [kernel/src/fs/](../blob/main/kernel/src/fs/) - Filesystem syscalls
- [kernel/src/ipc/](../blob/main/kernel/src/ipc/) - IPC syscalls
- [lib/inc/](../blob/main/lib/inc/) - POSIX API headers
- [lib/src/](../blob/main/lib/src/) - Syscall wrappers

**External References:**

- [Linux syscall table](https://filippo.io/linux-syscall-table/)
- [POSIX.1-2017 specification](https://pubs.opengroup.org/onlinepubs/9699919799/)
- [The Linux Programming Interface](http://man7.org/tlpi/) - Michael Kerrisk's book
