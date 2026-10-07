This page teaches you about the C Library - the bridge between your programs and the kernel.

**Important:** All source code references point to `lib/inc/` for headers and `lib/src/` for implementations in the MentOS repository.

## What is libc?

**libc** is the C Standard Library - a collection of functions that:

1. **Wrap system calls** - Make kernel services easy to use (`fork()`, `read()`, `write()`)
2. **Provide utilities** - Common functions every program needs (`strlen()`, `malloc()`, `printf()`)
3. **Handle initialization** - Set up your program before `main()` runs
4. **Handle termination** - Clean up after `main()` returns

**Key insight:** libc is NOT part of the kernel. It's a **separate library** that every userspace program is linked with.

**How complete is it?** MentOS ships a substantial, project-provided C library: enough to build
and run the 39 programs in `userspace/bin/` and the 89 test programs in `userspace/tests/`. It
is **not** a conformant implementation of ISO C or POSIX, and this page should not be read as an
API guarantee. Concretely, things you would find in a hosted libc and will *not* find here
include `FILE *` streams (MentOS stdio works on integer file descriptors), locales, wide
characters, and threads. When in doubt, check `lib/inc/` — if the header does not declare it,
it does not exist.

## Why is libc Separate from the Kernel?

Think about this design decision:

**Option 1 (Wrong): Put everything in the kernel**

```text
Kernel: 10MB (includes strlen, malloc, printf, fork, etc.)
Program 1: Linked with whole kernel
Program 2: Linked with whole kernel
Program 3: Linked with whole kernel
→ Total waste: 30MB+ of RAM (multiple copies of libc!)
```

**Option 2 (Better): Separate libc and kernel**

MentOS keeps libc separate from the kernel and **statically links** it into each userspace program:

```text
Kernel: small and focused (process/memory/files/IPC)
libc: user-mode library (strings, memory, I/O, formatting)
Program 1: statically linked with libc
Program 2: statically linked with libc
Program 3: statically linked with libc
```

**Benefits of separation:**

- ✅ Smaller kernel (fewer bugs, easier to test)
- ✅ Clear boundary between kernel and userspace
- ✅ Reusable userspace code (libc functions shared across programs)
- ✅ Standard interface (POSIX-like compatibility)

## The Structure of libc

```text
Your Program
    ↓
libc Functions (lib/src/)
    ├─ String functions (strlen, strcpy, strcat)
    ├─ Memory (malloc, free, realloc)
    ├─ I/O (printf, read, write)
    ├─ Time (time, sleep, clock)
    ├─ System call wrappers
    │   ├─ fork() → sys_fork
    │   ├─ exec() → sys_execve
    │   ├─ read() → sys_read
    │   └─ write() → sys_write
    └─ Startup (crt0.S, libc_start.c)
        ↓
    Kernel System Calls
        ↓
    Hardware
```

## Two Types of Functions

### Type 1: Library Functions (No Syscall)

These run entirely in userspace - they **don't call the kernel**:

```c
// lib/src/string.c
size_t strlen(const char *s)
{
    size_t len = 0;
    while (s[len] != '\0') len++;
    return len;
}

// lib/src/stdlib.c
void *malloc(size_t size)
{
    // Allocate from heap using brk()
    // (brk() is a syscall, but malloc wraps it)
}

// lib/src/stdio.c
int sprintf(char *buf, const char *fmt, ...)
{
    // Format string into buffer
    // No syscall needed!
}
```

**These are fast** - they're just C code running in your program.

### Type 2: System Call Wrappers (Syscall)

These are **thin wrappers** that:

1. Take userspace arguments
2. Call the kernel via INT 0x80
3. Return the result

```c
// lib/src/unistd/fork.c
pid_t fork(void)
{
    long __res;
    __inline_syscall_0(__res, fork);
    __syscall_return(pid_t, __res);
}

// lib/src/sys/ipc.c
long semget(key_t key, int nsems, int semflg)
{
    long __res;
    __inline_syscall_3(__res, semget, key, nsems, semflg);
    __syscall_return(long, __res);
}

// lib/src/unistd/read.c
ssize_t read(int fd, void *buf, size_t nbytes)
{
    long __res;
    __inline_syscall_3(__res, read, fd, buf, nbytes);
    __syscall_return(ssize_t, __res);
}
```

**These are slower** - they cross from user to kernel mode.

## Program Startup: How Your Program Gets Running

When you run a program, here's what happens:

```text
1. Kernel loads ELF binary
   ↓
2. Kernel jumps to _start (in crt0.S)
   ↓
3. _start (lib/src/crt0.S, assembly):
   - mov ebp, 0        (x86 ABI: mark the end of the frame-pointer chain)
   - push main         (pass the address of main as the first argument)
   - call __libc_start_main
   ↓
4. __libc_start_main (lib/src/libc_start.c):
   - assert that main/argv/envp are non-NULL
   - environ = envp
   - return main(argc, argv, envp)
   ↓
5. main()'s return value comes back in EAX
   ↓
6. _start moves EAX into EBX, puts 1 (__NR_exit) in EAX,
   and executes int 0x80 — so the program never "returns"
   anywhere; it exits through the kernel.
```

Note what `_start` does **not** do: `crt0.S` pushes only `main` and relies on argc/argv/envp
already sitting on the stack exactly where the kernel's ELF loader left them. There is no
constructor/destructor machinery (`.init_array`, `atexit` handlers) and no dynamic-loader
bootstrap, because MentOS links everything statically.

**Key source files:**

- `lib/src/crt0.S` - Assembly entry point (`_start`)
- `lib/src/libc_start.c` - `__libc_start_main` initialization before `main()`

## Memory Management: malloc and free

One of the most important jobs of libc is **dynamic memory allocation**.

### How malloc Works

```c
#include <stdlib.h>

char *data = malloc(1024);  // Request 1KB from libc
```

**Behind the scenes:**

```text
Heap layout:
┌──────────────────────────────┐
│ Allocated (256 bytes)        │  ← malloc returned this
├──────────────────────────────┤
│ Free space                   │
├──────────────────────────────┤
│ Allocated (512 bytes)        │
├──────────────────────────────┤
│ Free space                   │
└──────────────────────────────┘

malloc() strategies:
1. Track which blocks are allocated/free
2. Find first/best free block
3. Split larger block if needed
4. Return pointer to new block
```

**Implementation in MentOS:**

- `lib/src/stdlib.c` - Main malloc/free implementation
- Uses **brk() syscall** to expand heap when needed
- Keeps internal list of allocated blocks

### The brk() Syscall

```c
void *brk(void *addr);  // Move heap end to addr

// Example:
// Initially: heap end = 0x08048000
brk(0x08049000);        // Expand heap by 1 page (4096 bytes)
// Now: heap end = 0x08049000
```

This is a **syscall** because only the kernel can change memory mappings!

## String Functions

Basic string utilities (no syscalls needed):

```c
#include <string.h>

size_t strlen(const char *s);          // String length
char *strcpy(char *dst, const char *src);  // Copy string
char *strcat(char *dst, const char *src);  // Concatenate
int strcmp(const char *s1, const char *s2);  // Compare
```

**Implementation:** `lib/src/string.c`

**Why these matter:**

- Used by EVERY program
- Must be fast (called millions of times)
- MentOS implements them efficiently in C

## Standard I/O: printf, read, write

### printf - Formatted Output

```c
#include <stdio.h>

printf("Hello %s, you are %d years old\n", name, age);
```

**How printf works:**

```text
printf(format, args)
  ↓
1. Parse format string
2. Convert arguments to strings
3. Build output buffer
4. Call write() syscall with buffer
  ↓
write(1, buffer, length)  // fd=1 is stdout
  ↓
Kernel outputs to screen
```

**Key functions:**

- `printf()` - Print to stdout
- `fprintf()` - Print to FILE*
- `sprintf()` - Print to buffer (no syscall!)
- `vsprintf()` - Printf with varargs

**Implementation:** `lib/src/stdio.c`, `lib/src/vsprintf.c`

### read/write - Low-Level I/O

```c
#include <unistd.h>

char buffer[256];
ssize_t n = read(0, buffer, 256);   // Read from stdin
write(1, buffer, n);                // Write to stdout
```

**These ARE syscalls:**

- `read()` - Calls sys_read (kernel reads from file)
- `write()` - Calls sys_write (kernel writes to file)

**Implementation:** `lib/src/unistd/read.c`, `lib/src/unistd/write.c`

## Process Management: fork, exec, exit

### fork() - Create Child Process

```c
pid_t pid = fork();

if (pid == 0) {
    // Child process
    printf("I'm the child!\n");
} else if (pid > 0) {
    // Parent process
    printf("I created child %d\n", pid);
}
```

**This IS a syscall:**

- `fork()` wrapper calls `sys_fork`
- Kernel duplicates process

**Implementation:** `lib/src/unistd/fork.c`

### exec() - Replace Process Image

```c
execve("/bin/cat", argv, envp);
// After this, your program is replaced with cat
// (This line doesn't print - we're now running cat!)
```

**This IS a syscall:**

- `execve()` wrapper calls `sys_execve`
- Kernel loads new program

**Implementation:** `lib/src/unistd/execve.c` and related

### exit() - Terminate Process

```c
exit(0);  // Exit with code 0
```

**This IS a syscall:**

- `exit()` wrapper calls `sys_exit`
- Kernel cleans up process

**Implementation:** `lib/src/unistd/exit.c`

## System Call Integration

Every syscall in MentOS has:

1. **Kernel declaration** - `kernel/inc/system/syscall.h`

   ```c
   pid_t sys_fork(pt_regs_t *f);
   ssize_t sys_read(int fd, void *buf, size_t count);
   ```

2. **libc wrapper** - `lib/src/unistd/<function>.c`

   ```c
   pid_t fork(void)
   {
       long __res;
       __inline_syscall_0(__res, fork);
       __syscall_return(pid_t, __res);
   }
   ```

3. **User calls wrapper** - Your program

   ```c
   pid_t pid = fork();  // Calls the wrapper!
   ```

**Key insight:** libc provides the **familiar POSIX interface** that hides the syscall machinery.

## Using libc Functions in Your Programs

### Include Headers

```c
#include <string.h>     // String functions
#include <stdio.h>      // I/O functions
#include <stdlib.h>     // Memory, exit, etc.
#include <unistd.h>     // fork, exec, read, write, sleep
#include <sys/ipc.h>    // IPC (semget, msgget, shmget)
#include <sys/sem.h>    // Semaphore functions
#include <sys/msg.h>    // Message queue functions
```

### Link with libc

MentOS programs are built via CMake and automatically linked against the in-tree `libc` target.

`lib/CMakeLists.txt` collects the sources with a recursive glob over `lib/src/*.c` and
`lib/src/*.S`, builds them into a single static library target named `libc`, and exports
`lib/inc` as a public include directory:

```cmake
file(GLOB_RECURSE LIBC_SOURCES
    "${CMAKE_CURRENT_SOURCE_DIR}/src/*.c"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/*.S")
add_library(libc ${LIBC_SOURCES})
target_include_directories(libc PUBLIC inc)
```

The practical consequence: **adding a new libc source file needs no CMake edit** — dropping the
file under `lib/src/` is enough (re-run `cmake ..` so the glob is re-evaluated).

Each program in `userspace/bin/CMakeLists.txt` then does
`target_link_libraries(${TARGET_NAME} libc)` and links with `-melf_i386`, producing a **static**
32-bit ELF executable. If you build manually, link against the produced `libc` static library
and use the same cross-compiler flags as the rest of the build.

## Directory Structure Reference

```bash
lib/
├── inc/                          # Headers students #include
│   ├── string.h, stdio.h, stdlib.h
│   ├── unistd.h                  # POSIX API
│   ├── sys/ipc.h, sys/sem.h      # IPC headers
│   └── ...
├── src/
│   ├── crt0.S                    # Entry point ← Kernel jumps here
│   ├── libc_start.c              # Initialization
│   ├── string.c                  # strlen, strcpy, etc.
│   ├── stdio.c, vsprintf.c       # printf internals
│   ├── stdlib.c                  # malloc, free, exit
│   ├── unistd/
│   │   ├── fork.c                # fork() wrapper → sys_fork
│   │   ├── execve.c              # exec() wrapper → sys_execve
│   │   ├── read.c                # read() wrapper → sys_read
│   │   ├── write.c               # write() wrapper → sys_write
│   │   └── ...
│   ├── sys/
│   │   ├── ipc.c                 # semget, msgget, shmget wrappers
│   │   └── ...
│   └── ...
└── CMakeLists.txt                # Build configuration
```

## Key Takeaways

1. **libc ≠ kernel** - It's a separate library providing POSIX interface
2. **Two types of functions:**
   - Library functions (strlen, malloc, printf) - fast, no syscall
   - Syscall wrappers (fork, read, write) - slower, cross to kernel
3. **Separation is intentional** - Smaller kernel, shared code, easier updates
4. **Your program links with libc** - Every program gets these functions
5. **MentOS libc is POSIX-*styled*, not POSIX-conformant** - it follows POSIX names and
   conventions so the code looks familiar, but it implements only what the in-tree programs and
   tests need. Check `lib/inc/` before assuming a function exists.
6. **Everything is statically linked** - there is no dynamic loader, no `.so`, and no `LD_*`
   environment variables in MentOS

## Further Reading

- [[System Calls]] - How libc wrappers call the kernel
- [[Userspace Programs]] - How to use libc in your programs
- [[Architecture]] - Overall libc location in the stack
- [POSIX Specification](https://pubs.opengroup.org/onlinepubs/9699919799/) - Full API reference

**Standard I/O (fd-based)**

MentOS stdio operates on integer file descriptors (no `FILE *` streams).

**Basic I/O:**

```c
int putchar(int c);                // Write single character
void puts(const char *str);        // Write string with newline
int getchar(void);                 // Read single character
char *gets(char *str);             // Read string (unsafe)
int fgetc(int fd);                 // Read one char from fd
char *fgets(char *buf, int n, int fd);
int fflush(int fd);                // Flush (no-op for unbuffered I/O)
```

**Formatted output/input:**

```c
int printf(const char *fmt, ...);
int sprintf(char *buf, const char *fmt, ...);
int snprintf(char *buf, size_t size, const char *fmt, ...);
int fprintf(int fd, const char *fmt, ...);
int vfprintf(int fd, const char *fmt, va_list args);
int scanf(const char *fmt, ...);
int sscanf(const char *str, const char *fmt, ...);
int fscanf(int fd, const char *fmt, ...);
int vsprintf(char *buf, const char *fmt, va_list ap);
int vsnprintf(char *buf, size_t size, const char *fmt, va_list ap);
```

### Standard Library (stdlib.h / stdlib.c)

**Memory Allocation:**

```c
void *malloc(size_t size);           // Allocate memory
void *calloc(size_t nmem, size_t sz);// Allocate and zero
void *realloc(void *ptr, size_t sz); // Resize allocation
void free(void *ptr);                // Deallocate memory
```

**String Conversion:**

```c
int atoi(const char *str);           // String to integer
long atol(const char *str);          // String to long
long strtol(const char *s, char **ep, int base);
double atof(const char *str);        // String to double
char *itoa(int n, char *buf, int base);
```

**Random Numbers:**

```c
int rand(void);                      // Random number
void srand(unsigned int seed);       // Seed RNG
```

**Program Control:**

```c
void exit(int status);               // Exit program
void abort(void);                    // Abort program
char *getenv(const char *name);      // Get environment variable
int setenv(const char *name, const char *value, int overwrite);
```

**Sorting and Searching:**

```c
void qsort(void *base, size_t nmem, size_t size,
           int (*cmp)(const void *, const void *));
void *bsearch(const void *key, const void *base,
              size_t nmem, size_t size,
              int (*cmp)(const void *, const void *));
```

### String Functions (string.h / string.c)

**String Manipulation:**

```c
char *strcpy(char *dst, const char *src);     // Copy string
char *strncpy(char *dst, const char *src, size_t n);
char *strcat(char *dst, const char *src);     // Concatenate
char *strncat(char *dst, const char *src, size_t n);
```

**String Examination:**

```c
size_t strlen(const char *str);               // String length
int strcmp(const char *s1, const char *s2);   // Compare strings
int strncmp(const char *s1, const char *s2, size_t n);
int strcasecmp(const char *s1, const char *s2);
char *strchr(const char *str, int c);         // Find character
char *strrchr(const char *str, int c);        // Find last character
char *strstr(const char *haystack, const char *needle);
size_t strspn(const char *str, const char *accept);
```

**Memory Functions:**

```c
void *memcpy(void *dst, const void *src, size_t n);
void *memmove(void *dst, const void *src, size_t n);
void *memset(void *ptr, int val, size_t n);
int memcmp(const void *s1, const void *s2, size_t n);
void *memchr(const void *ptr, int val, size_t n);
```

**Utility Functions:**

```c
char *strtok(char *str, const char *delim);   // Tokenize string
char *strdup(const char *str);                // Duplicate string
char *strerror(int errnum);                   // Error message
```

### Character Type (ctype.h / ctype.c)

```c
int isalpha(int c);    // Alphabetic character
int isdigit(int c);    // Decimal digit
int isalnum(int c);    // Alphanumeric
int isspace(int c);    // Whitespace
int isupper(int c);    // Uppercase letter
int islower(int c);    // Lowercase letter
int isgraph(int c);    // Printable except space
int isprint(int c);    // Printable character
int iscntrl(int c);    // Control character
int isxdigit(int c);   // Hexadecimal digit

int toupper(int c);    // Convert to uppercase
int tolower(int c);    // Convert to lowercase
```

### Mathematics (math.h / math.c)

**Implemented (selected):**

```c
double round(double x);
double floor(double x);
double ceil(double x);
double fabs(double x);
float  fabsf(float x);
double sqrt(double x);
float  sqrtf(float x);
double pow(double base, double exponent);
double exp(double x);
double ln(double x);
double log10(double x);
double logx(double x, double y);
double modf(double x, double *intpart);
int isinf(double x);
int isnan(double x);
```

### Time Functions (time.h / time.c)

```c
time_t time(time_t *timer);                    // Current time
struct tm *localtime(const time_t *timer);     // Local time structure
char *ctime(const time_t *timer);              // Time string
char *asctime(const struct tm *timeptr);       // ASCII time string
```

### POSIX API Wrappers (unistd.h / unistd/)

These are wrapper functions that call kernel system calls:

**Process Control:**

```c
pid_t fork(void);                              // Create child process
int execve(const char *path, char *const argv[], 
           char *const envp[]);                // Execute program
void exit(int status);                         // Exit process
int getpid(void);                              // Get process ID
int getppid(void);                             // Get parent PID
```

**User/Group:**

```c
uid_t getuid(void);                            // Get user ID
gid_t getgid(void);                            // Get group ID
int setuid(uid_t uid);                         // Set user ID
int setgid(gid_t gid);                         // Set group ID
```

**File Operations:**

```c
ssize_t read(int fd, void *buf, size_t n);    // Read from file
ssize_t write(int fd, const void *buf, size_t n); // Write to file
off_t lseek(int fd, off_t offset, int whence);// Seek in file
int close(int fd);                             // Close file
int unlink(const char *path);                  // Delete file
```

**Directory Operations:**

```c
int chdir(const char *path);                   // Change directory
char *getcwd(char *buf, size_t size);         // Get current directory
int mkdir(const char *path, mode_t mode);     // Create directory
int rmdir(const char *path);                   // Remove directory
```

**Signal Handling:**

```c
typedef void (*sighandler_t)(int);
sighandler_t signal(int signum, sighandler_t handler);
int sigaction(int signum, const struct sigaction *act,
              struct sigaction *oldact);
int kill(pid_t pid, int sig);                 // Send signal
```

**Timing:**

```c
unsigned int sleep(unsigned int seconds);     // Sleep
int usleep(unsigned long microseconds);       // Sleep microseconds
```

### User and Group Databases (pwd.h / pwd.c, grp.h / grp.c)

**Password Database:**

```c
struct passwd {
    char *pw_name;          // Username
    char *pw_passwd;        // Password (if available)
    uid_t pw_uid;           // User ID
    gid_t pw_gid;           // Group ID
    char *pw_dir;           // Home directory
    char *pw_shell;         // Login shell
};

struct passwd *getpwuid(uid_t uid);
struct passwd *getpwnam(const char *name);
```

**Group Database:**

```c
struct group {
    char *gr_name;          // Group name
    char *gr_passwd;        // Group password
    gid_t gr_gid;           // Group ID
    char **gr_mem;          // Member usernames
};

struct group *getgrgid(gid_t gid);
struct group *getgrnam(const char *name);
```

### Error Handling (errno.h / err.h)

```c
extern int errno;           // Last error number
char *strerror(int errnum); // Error message

void perror(const char *prefix);  // Print error message
void err(int status, const char *fmt, ...);
void warn(const char *fmt, ...);
```

## Runtime Startup (crt0.S)

The C runtime startup file (`lib/src/crt0.S`) is deliberately tiny. It is NASM syntax, and it is
short enough to quote in full:

```asm
extern main
extern __libc_start_main
global _start

section .text
_start:                     ; _start is the entry point known to the linker
    mov ebp, 0              ; Set ebp to 0 as x86 programs require
    push main               ; Push the pointer to `main` to the stack.
    call __libc_start_main  ; Call the libc initialization function.
    mov ebx, eax            ; Move `main` return value to ebx.
    mov eax, 1              ; Call the `exit` function by using `int 80`
    int 0x80
```

What it does:

1. **Entry point** - `_start` is where the kernel's ELF loader transfers control
2. **Frame pointer** - zeroing EBP terminates the frame-pointer chain, as the x86 ABI requires
3. **Argument passing** - only `main`'s address is pushed; argc/argv/envp are already on the
   stack where the kernel placed them, so `__libc_start_main` receives all four arguments
4. **Call `__libc_start_main`** - which sets `environ` and calls `main`
5. **Exit** - `main`'s return value (EAX) becomes the argument to `__NR_exit` (1), invoked
   directly with `int 0x80`. The program never returns to anything

Note what is absent: there is no `.data` initialization step (the ELF loader already placed
`.data` and zeroed `.bss`), no C++ constructor pass, and no dynamic-linker hand-off.

## System Call Integration

The libc provides wrapper functions around kernel system calls:

```c
// Example: syscall wrapper for read()
#include <unistd.h>
#include <system/syscall_types.h>

ssize_t read(int fd, void *buf, size_t nbytes)
{
    long __res;
    __inline_syscall_3(__res, read, fd, buf, nbytes);
    __syscall_return(ssize_t, __res);
}
```

Key syscall wrappers in `lib/src/unistd/`:

- `read.c` / `write.c` - File I/O
- `fork.c` / `execve.c` - Process control
- `open.c` / `close.c` / `ioctl.c` - File control
- Signal management
- Memory management (brk, mmap)
- And many more...

## Data Structures

**Lists** (`list.h / list.c`):

```c
typedef struct list_node {
    void *data;
    struct list_node *next;
} list_node_t;

typedef struct list {
    list_node_t *head;
    size_t count;
} list_t;
```

**Hash Maps** (`hashmap.h / hashmap.c`):

```c
typedef struct hashmap hashmap_t;

hashmap_t *hashmap_create(size_t capacity);
int hashmap_put(hashmap_t *map, const char *key, void *val);
void *hashmap_get(hashmap_t *map, const char *key);
int hashmap_remove(hashmap_t *map, const char *key);
```

**Ring Buffers** (`ring_buffer.h`):

```c
typedef struct ring_buffer ring_buffer_t;

ring_buffer_t *rbuf_create(size_t capacity);
int rbuf_enqueue(ring_buffer_t *buf, void *item);
void *rbuf_dequeue(ring_buffer_t *buf);
```

## Building and Linking

The library is compiled into `libc.a` static library:

```bash
# Build libc
cd build
make libc

# Link with programs
gcc -c program.c -o program.o
gcc program.o -L../libc -lc -o program
```

## Initialization Order

When a program starts:

1. **Kernel loads program** - Loads the ELF binary at its configured text address
2. **Jump to _start** - Initial x86 entry point
3. **_start setup** - Initialize registers and stack
4. **Call libc_start** - Library initialization
5. **Call main** - User program entry
6. **Call exit** - Program termination
7. **Control back to kernel** - Cleanup process

## Hands-On Exercises

**Note:** For each example program below, add the source file to `userspace/bin/CMakeLists.txt`, then rebuild:

```bash
make programs
make filesystem
```

### Exercise 1: Write a String Manipulation Program

**Goal:** Use libc string functions to work with strings.

**Program:**

```c
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

int main() {
    // String creation and manipulation
    char str1[50] = "Hello";
    char str2[50] = "World";
    char result[100];
    
    // Use libc string functions
    printf("str1: %s (length: %lu)\n", str1, strlen(str1));
    printf("str2: %s (length: %lu)\n", str2, strlen(str2));
    
    // Concatenation
    strcpy(result, str1);
    strcat(result, " ");
    strcat(result, str2);
    printf("Combined: %s\n", result);
    
    // Comparison
    if (strcmp(str1, str2) < 0) {
        printf("%s comes before %s alphabetically\n", str1, str2);
    }
    
    // Substring search
    char text[] = "The quick brown fox";
    char *found = strstr(text, "brown");
    if (found) {
        printf("Found 'brown' at position %ld\n", found - text);
    }
    
    return 0;
}
```

**Steps:**

1. Create `userspace/bin/string_test.c` with above code
2. Add to [userspace/bin/CMakeLists.txt](../blob/main/userspace/bin/CMakeLists.txt)
3. Build: `make programs && make filesystem`
4. Run in MentOS: `/bin/string_test`
5. **Bonus:** Implement your own `strlen()` function and compare performance!

### Exercise 2: Dynamic Memory Allocation

**Goal:** Use malloc/free to allocate and deallocate memory.

**Program:**

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main() {
    // Allocate array of integers
    int *numbers = malloc(10 * sizeof(int));
    if (!numbers) {
        printf("malloc failed!\n");
        return 1;
    }
    
    // Fill array
    for (int i = 0; i < 10; i++) {
        numbers[i] = i * 10;
    }
    
    // Print array
    printf("Array: ");
    for (int i = 0; i < 10; i++) {
        printf("%d ", numbers[i]);
    }
    printf("\n");
    
    // Reallocate to larger size
    int *resized = realloc(numbers, 20 * sizeof(int));
    if (!resized) {
        printf("realloc failed!\n");
        free(numbers);
        return 1;
    }
    
    // Fill new space
    for (int i = 10; i < 20; i++) {
        resized[i] = i * 10;
    }
    
    printf("Resized array size: 20\n");
    
    // Free memory
    free(resized);
    
    return 0;
}
```

**Key Points:**

- Always check malloc() return value
- `sizeof(type)` ensures correct allocation
- Use realloc() to grow arrays
- Always free() allocated memory

**Test:**

1. Create and compile
2. Run: `/bin/malloc_test`
3. **Challenge:** Implement your own malloc() tracker to log all allocations/frees

### Exercise 3: Format Strings with printf

**Goal:** Master printf formatting for various data types.

**Program:**

```c
#include <stdio.h>

int main() {
    // Integer formats
    int num = 42;
    printf("Decimal: %d\n", num);
    printf("Hex: 0x%x\n", num);
    printf("Octal: %o\n", num);
    printf("Binary: (use %d with bit operations)\n");
    
    // String formats
    char str[] = "MentOS";
    printf("String: %s\n", str);
    printf("String (5 chars): %.5s\n", str);
    printf("String (padded): |%10s|\n", str);
    printf("String (left): |%-10s|\n", str);
    
    // Floating point (if math lib available)
    // float pi = 3.14159;
    // printf("Float: %f\n", pi);
    
    // Character
    char c = 'A';
    printf("Char: %c, ASCII: %d\n", c, c);
    
    // Pointers
    int *ptr = &num;
    printf("Pointer: %p\n", (void *)ptr);
    
    return 0;
}
```

**Explore:**

- `-` for left alignment
- Number before decimal for width
- Number after decimal for precision
- Study `lib/src/vsprintf.c` to understand how printf works internally

### Exercise 4: Process Lifecycle

**Goal:** Use fork/exec/wait to understand process creation.

**Program:**

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main() {
    printf("[Parent] PID %d starting\n", getpid());
    
    pid_t pid = fork();
    
    if (pid == 0) {
        // Child process
        printf("[Child] PID %d: I'm the child!\n", getpid());
        printf("[Child] PID %d: My parent is %d\n", getpid(), getppid());
        
        // Replace with new program
        char *argv[] = {"sleep", "2", NULL};
        execve("/bin/sleep", argv, NULL);
        
        printf("[Child] This line won't print\n");
    } else if (pid > 0) {
        // Parent process
        printf("[Parent] Created child PID %d\n", pid);
        printf("[Parent] Waiting for child...\n");
        
        int status;
        waitpid(pid, &status, 0);
        
        printf("[Parent] Child exited with status: %d\n", WEXITSTATUS(status));
    } else {
        perror("fork");
    }
    
    return 0;
}
```

**Steps:**

1. Create program and compile
2. Run: observe parent/child messages
3. **Bonus:** Implement process pool (create N children, distribute work)

### Exercise 5: Explore libc Source Code

**Goal:** Understand how libc functions work internally.

**Research these:**

1. **String functions** - `lib/src/string.c`
   - How does `strlen()` work?
   - Why is it fast?

2. **Memory allocation** - `lib/src/stdlib.c`
   - How does malloc track allocated blocks?
   - What's the overhead per allocation?

3. **Printf** - `lib/src/vsprintf.c`
   - How does printf parse format strings?
   - How does it handle different format specifiers?

4. **Syscall wrappers** - `lib/src/unistd/*.c`
   - Compare with their kernel counterparts
   - Notice how simple the wrappers are!

**Challenge:** Modify `strlen()` to count only alphabetic characters. Recompile libc and verify your change works!

## Further Reading

- [[System Calls]] - Available system calls
- [[Architecture]] - Program address space
- [[Development Guide]] - Using libc in programs
- POSIX Specifications - For detailed function behavior
