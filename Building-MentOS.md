This guide covers compiling MentOS from source.

## Quick Build

For most systems (Ubuntu/WSL):

```bash
cd MentOS
mkdir build
cd build
cmake ..
make
```

This will compile:

- The bootloader
- The kernel
- The C library
- All userspace programs and tests

## Cross-compilation Build

For non-x86 host systems (Apple Silicon, Ubuntu ARM, etc.), or any time you want to be certain
the host's own libc is not involved, use the provided toolchain file:

```bash
cd MentOS
mkdir build
cd build
cmake .. -DCMAKE_TOOLCHAIN_FILE=../cmake/toolchain-i686-elf.cmake
make
```

### Why a cross-compiler at all?

Your system compiler is a *hosted* compiler: it assumes a standard C library, a dynamic loader,
program startup files, and an operating system underneath. MentOS **is** the operating system —
there is nothing underneath. If the host toolchain quietly links in `/usr/lib/crt1.o` or the
host's `libc`, the result will not boot, and the failure shows up as a triple fault rather than
a helpful error.

A **freestanding** toolchain targeting `i686-elf` has no host OS baked in, which is exactly what
you want. `cmake/toolchain-i686-elf.cmake` sets:

```cmake
set(CMAKE_SYSTEM_NAME Generic)          # "no operating system"
set(CMAKE_SYSTEM_PROCESSOR i386)
set(TRIPLE i686-elf)
set(CMAKE_C_COMPILER   ${TRIPLE}-gcc)
set(CMAKE_ASM_COMPILER ${TRIPLE}-gcc)

set(USERSPACE_CFLAGS
    "-m32 -march=i386 -ffreestanding -fno-pic -fno-pie -no-pie -fno-stack-protector")
set(USERSPACE_LDFLAGS
    "-static -nostdlib -nostartfiles -Wl,--build-id=none -m32")
```

The important flags: `-ffreestanding` (do not assume a hosted environment or the usual builtins),
`-nostdlib -nostartfiles` (do not link the host libc or its CRT objects), `-static` (there is no
dynamic loader in MentOS), and `-fno-pic -fno-pie` (MentOS links everything at fixed addresses).

On an x86-64 Linux host the system GCC/Clang can produce 32-bit freestanding code with the same
flags, which is why the plain `cmake ..` build works there too. This is also the path the CI
uses — see [[Unit Testing]] for the compiler matrix.

## Build Targets

### Build Everything

```bash
make
```

Compiles bootloader, kernel, libc, and all programs.

### Build Specific Components

```bash
make bootloader.bin    # Bootloader + kernel
make kernel.bin        # Kernel only
make libc              # C library only
make programs          # All userspace programs
make tests             # All test programs
```

### Generate Filesystem

```bash
make filesystem
```

Creates `build/rootfs.img` — a 32 MiB EXT2 image with 4 KiB blocks, produced by
`mke2fs -L 'rootfs' -N 0 -d filesystem -b 4096 -m 5 -r 1 -t ext2 -v -F rootfs.img 32M` — with:

- Compiled programs in `/bin`
- Test programs in `/bin/tests`
- Configuration files from `filesystem/`

**Important**: You only need to run `make filesystem` once. If you modify a program, you need to re-run `make filesystem`, but this will override any changes made to files inside the `rootfs.img`.

### Clean Build

```bash
make clean              # Clean build artifacts
rm -rf build && mkdir build && cd build && cmake .. && make
```

## Build Configuration

### Using CMake Options

Configure build options with CMake flags:

```bash
cmake .. -DSCHEDULER_TYPE=SCHEDULER_RR
```

### Using ccmake (Interactive)

For a curses-based configuration interface:

```bash
cd build
cmake ..
ccmake ..
```

Navigate options with arrow keys:

- Press `Enter` to edit a value
- Press `c` to configure
- Press `g` to generate and exit

Then build:

```bash
make
```

## Available Build Options

### Scheduler Type

Choose the CPU scheduling algorithm:

```bash
# Round-Robin (default)
cmake .. -DSCHEDULER_TYPE=SCHEDULER_RR

# Priority-based
cmake .. -DSCHEDULER_TYPE=SCHEDULER_PRIORITY

# Completely Fair Scheduler
cmake .. -DSCHEDULER_TYPE=SCHEDULER_CFS

# Earliest Deadline First (real-time)
cmake .. -DSCHEDULER_TYPE=SCHEDULER_EDF

# Rate Monotonic (real-time)
cmake .. -DSCHEDULER_TYPE=SCHEDULER_RM

# Adaptive EDF (real-time)
cmake .. -DSCHEDULER_TYPE=SCHEDULER_AEDF
```

See [[Scheduling]] for details on each algorithm.

### Keyboard Layout

```bash
cmake .. -DKEYMAP_TYPE=KEYMAP_US    # US keyboard (default)
cmake .. -DKEYMAP_TYPE=KEYMAP_IT    # Italian keyboard
cmake .. -DKEYMAP_TYPE=KEYMAP_DE    # German keyboard
```

### Emulator Output

```bash
cmake .. -DEMULATOR_OUTPUT_TYPE=OUTPUT_STDIO   # Serial output to terminal (default)
cmake .. -DEMULATOR_OUTPUT_TYPE=OUTPUT_LOG     # Serial output to build/serial.log
```

`OUTPUT_LOG` is what the CI uses, and what `make qemu-test` expects.

### Kernel Tests

```bash
cmake .. -DENABLE_KERNEL_TESTS=ON        # Enable kernel tests (default: OFF)
```

See [[Unit Testing]] for what these run and how they differ from the userspace test suite.

### Memory Tracing

All default to `OFF` (see `kernel/CMakeLists.txt`):

```bash
cmake .. -DENABLE_KMEM_TRACE=ON     # Trace kmalloc allocations
cmake .. -DENABLE_PAGE_TRACE=ON     # Trace page allocations
cmake .. -DENABLE_EXT2_TRACE=ON     # Trace EXT2 allocations
cmake .. -DENABLE_FILE_TRACE=ON     # Trace vfs_file allocations
```

### Scheduler Feedback

```bash
cmake .. -DENABLE_SCHEDULER_FEEDBACK=ON   # On-terminal scheduling feedback (default: OFF)
```

### Documentation

```bash
make mentos_documentation            # Generate docs (requires Doxygen)
```

The target is named after the CMake project (`project(mentos ...)`), and it is only created when
CMake's `find_package(Doxygen)` succeeds.

## Build Output

After building, you'll find:

```bash
build/
├── mentos/
│   ├── bootloader.bin     ← Final bootable binary
│   └── kernel.bin         ← Kernel binary (standalone)
└── rootfs.img             ← EXT2 filesystem image (after make filesystem)

filesystem/
├── bin/                   ← Userspace programs (after make programs)
└── bin/tests/             ← Test programs (after make tests)
```

## Parallel Builds

Speed up compilation with parallel jobs:

```bash
make -j$(nproc)    # Use all CPU cores
make -j4           # Use 4 cores
```

## Rebuilding After Changes

### Modified Kernel Code

```bash
make kernel.bin
make bootloader.bin    # Re-link bootloader with new kernel
```

### Modified Userspace Program

```bash
make programs
make filesystem        # Rebuild filesystem with new binaries
```

### Modified Library

```bash
make libc
make programs          # Re-link programs with new libc
make filesystem        # Update filesystem
```

### Changed CMake Configuration

```bash
cd build
cmake ..               # Re-run CMake
make                   # Rebuild
```

## Common Issues

### "Bootloader.bin not found"

Run `make` first to build everything before running `make qemu`.

### "Permission denied" on qemu

Ensure QEMU is installed correctly:

```bash
which qemu-system-i386
```

### Build Errors After Git Pull

Clean and rebuild:

```bash
cd build
make clean
make
```

### Linker Errors

If you see "undefined reference" errors, try:

```bash
rm -rf build
mkdir build && cd build
cmake ..
make
```

## Next Steps

- **[[Running MentOS]]** - Boot your compiled OS
- **[[Debugging]]** - Debug the kernel with GDB
- **[[Development Guide]]** - Make your first modification

---

**Previous**: [[Getting Started]] | **Next**: [[Running MentOS]] →
