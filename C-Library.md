# C Library (libc)

This page covers the MentOS C Standard Library implementation, available functions, and kernel integration.

## Overview

MentOS includes a complete C Standard Library (libc) that provides POSIX-compatible functions for user-space programs. The library is compiled separately from the kernel and linked with user programs.

## Directory Structure

```bash
lib/
├── CMakeLists.txt            # Library build configuration
├── inc/                      # Public headers
│   ├── array.h               # Dynamic arrays
│   ├── assert.h              # Assertions
│   ├── bits/                 # Platform-specific headers
│   ├── crypt/                # Cryptographic functions
│   ├── ctype.h               # Character classification
│   ├── dirent.h              # Directory entries
│   ├── err.h                 # Error functions
│   ├── errno.h               # Error numbers
│   ├── fcntl.h               # File control operations
│   ├── grp.h                 # Group database
│   ├── hashmap.h             # Hash table implementation
│   ├── io/                   # I/O functions
│   ├── libgen.h              # Pathname utility functions
│   ├── limits.h              # Implementation limits
│   ├── list.h                # Linked list implementation
│   ├── list_head.h           # Kernel-style lists
│   ├── math.h                # Mathematical functions
│   ├── ndtree.h              # N-dimensional tree
│   ├── pwd.h                 # Password database
│   ├── readline.h            # Line editing
│   ├── ring_buffer.h         # Ring buffer
│   ├── sched.h               # Scheduling constants
│   ├── shadow.h              # Shadow password file
│   ├── signal.h              # Signal handling
│   ├── stdarg.h              # Variable arguments
│   ├── stdbool.h             # Boolean type
│   ├── stddef.h              # Standard definitions
│   ├── stdint.h              # Integer types
│   ├── stdio.h               # Standard I/O
│   ├── stdlib.h              # Standard library
│   ├── strerror.h            # Error strings
│   ├── string.h              # String functions
│   ├── sys/                  # System-related headers
│   ├── syslog.h              # System logging
│   ├── system/               # System interfaces
│   ├── termios.h             # Terminal control
│   ├── time.h                # Time functions
│   └── unistd.h              # POSIX API
└── src/
    ├── crt0.S                # Runtime startup (x86 assembly)
    ├── libc_start.c          # libc initialization
    ├── abort.c               # Abort function
    ├── assert.c              # Assertion implementation
    ├── crypt/                # Cryptographic implementations
    ├── ctype.c               # Character type functions
    ├── err.c                 # Error functions
    ├── grp.c                 # Group database functions
    ├── hashmap.c             # Hash map implementation
    ├── io/                   # I/O implementations
    ├── libgen.c              # Pathname utilities
    ├── list.c                # List implementation
    ├── math.c                # Math functions
    ├── ndtree.c              # Tree implementation
    ├── pwd.c                 # Password database functions
    ├── readline.c            # Line reading/editing
    ├── sched.c               # Scheduling functions
    ├── setenv.c              # Environment variables
    ├── shadow.c              # Shadow password functions
    ├── stdio.c               # Standard I/O implementation
    ├── stdlib.c              # Standard library implementation
    ├── strerror.c            # Error string functions
    ├── string.c              # String functions
    ├── sys/                  # System call wrappers
    ├── syslog.c              # System logging
    ├── termios.c             # Terminal control
    ├── time.c                # Time functions
    ├── unistd/               # POSIX API implementations
    ├── vscanf.c              # Formatted input
    ├── vsprintf.c            # Formatted output
    └── CMakeFiles/           # Build artifacts
```

## Core Modules

### Standard I/O (stdio.h / stdio.c)

**File Operations:**

```c
FILE *fopen(const char *path, const char *mode);
FILE *fdopen(int fd, const char *mode);
int fclose(FILE *fp);
int fflush(FILE *fp);
```

**Reading and Writing:**

```c
int putchar(int c);                           // Write single character
void puts(const char *str);                   // Write string with newline
int getchar(void);                            // Read single character
char *gets(char *str);                        // Read string (unsafe)
char *fgets(char *str, int size, FILE *fp);  // Read string safely
int fputs(const char *str, FILE *fp);
int fprintf(FILE *fp, const char *fmt, ...);
int printf(const char *fmt, ...);
int sprintf(char *buf, const char *fmt, ...);
```

**Formatted I/O:**

```c
int vsprintf(char *buf, const char *fmt, va_list ap);
int vfprintf(FILE *fp, const char *fmt, va_list ap);
int vscanf(const char *fmt, va_list ap);
int vfscanf(FILE *fp, const char *fmt, va_list ap);
```

**File Positioning:**

```c
int fseek(FILE *fp, long offset, int whence);  // Seek in file
long ftell(FILE *fp);                          // Get current position
void rewind(FILE *fp);                         // Seek to beginning
```

**Buffering:**

```c
int setvbuf(FILE *fp, char *buf, int type, size_t size);
void setbuf(FILE *fp, char *buf);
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
int system(const char *cmd);         // Execute shell command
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

**Basic Operations:**

```c
double fabs(double x);       // Absolute value
double ceil(double x);       // Ceiling
double floor(double x);      // Floor
double fmod(double x, double y);  // Remainder

int abs(int x);              // Integer absolute value
```

**Trigonometric:**

```c
double sin(double x);
double cos(double x);
double tan(double x);
double asin(double x);
double acos(double x);
double atan(double x);
double atan2(double y, double x);
```

**Exponential and Logarithmic:**

```c
double exp(double x);        // e^x
double log(double x);        // Natural log
double log10(double x);      // Base-10 log
double pow(double x, double y);  // x^y
double sqrt(double x);       // Square root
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

The C runtime startup file (`libc/src/crt0.S`) performs x86-specific initialization:

1. **Entry Point** - Initial execution from kernel
2. **Register Setup** - Initialize registers per calling convention
3. **Stack Setup** - Prepare stack for argc/argv
4. **Global Variables** - Initialize .data section
5. **Call libc_start** - Jump to libc_start()
6. **Call main** - Execute user program
7. **Call exit** - Handle program termination

```asm
.global _start
_start:
    ; Load arguments
    mov %ebx, %edi          ; argc (from kernel)
    mov %ecx, %esi          ; argv (from kernel)
    
    ; Call libc initialization
    call libc_start
    
    ; libc_start calls main and then exit
```

## System Call Integration

The libc provides wrapper functions around kernel system calls:

```c
// Example: syscall wrapper for read()
#include <unistd.h>

ssize_t read(int fd, void *buf, size_t nbytes)
{
    // Invoke kernel syscall handler
    return sys_read(fd, buf, nbytes);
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

1. **Kernel loads program** - Loads ELF binary at 0x08048000
2. **Jump to _start** - Initial x86 entry point
3. **_start setup** - Initialize registers and stack
4. **Call libc_start** - Library initialization
5. **Call main** - User program entry
6. **Call exit** - Program termination
7. **Control back to kernel** - Cleanup process

## Further Reading

- [System Calls](System-Calls.md) - Available system calls
- [Architecture](Architecture.md) - Program address space
- [Development Guide](Development-Guide.md) - Using libc in programs
- POSIX Specifications - For detailed function behavior
