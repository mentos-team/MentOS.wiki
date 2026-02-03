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

For non-x86 host systems (Apple Silicon, Ubuntu ARM, etc.), use the provided toolchain file:

```bash
cd MentOS
mkdir build
cd build
cmake .. -DCMAKE_TOOLCHAIN_FILE=../tools/toolchain-i686-elf.cmake
make
```

The toolchain file automatically configures CMake to use the i686-elf cross-compiler with correct flags for bare-metal compilation.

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

Creates `build/rootfs.img` (32MB EXT2 filesystem image) with:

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
cmake .. -DKEYMAP_TYPE=KEYMAP_US    # US keyboard
cmake .. -DKEYMAP_TYPE=KEYMAP_IT    # Italian keyboard
cmake .. -DKEYMAP_TYPE=KEYMAP_DE    # German keyboard
```

### Emulator Output

```bash
cmake .. -DEMULATOR_OUTPUT_TYPE=OUTPUT_STDIO   # Serial output to terminal
cmake .. -DEMULATOR_OUTPUT_TYPE=OUTPUT_LOG     # Serial output to build/serial.log
```

### Kernel Tests

```bash
cmake .. -DENABLE_KERNEL_TESTS=ON        # Enable kernel tests
```

### Memory Tracing

```bash
cmake .. -DENABLE_KMEM_TRACE=ON     # Trace kernel memory allocations
cmake .. -DENABLE_PAGE_TRACE=ON     # Trace page allocations
```

### Documentation

```bash
make mentos_documentation            # Generate docs (requires Doxygen)
```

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
