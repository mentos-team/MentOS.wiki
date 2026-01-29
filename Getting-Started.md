This guide will help you set up your development environment for MentOS.

## Prerequisites

MentOS is compatible with Unix-based operating systems. It has been tested on:

- **Ubuntu** (20.04+)
- **WSL1 / WSL2** (Windows Subsystem for Linux)
- **macOS** (via cross-compilation using i686 toolchains)
- **ARM-based Linux** (Ubuntu ARM, Apple Silicon VMs)

## Installation

### Ubuntu / WSL1 / WSL2

Install the required development tools and QEMU:

```bash
sudo apt-get update && sudo apt-get upgrade -y
sudo apt-get install -y git build-essential nasm make cmake cmake-curses-gui e2fsprogs gcc-multilib
sudo apt-get install -y qemu-system-x86
sudo apt-get install -y gdb cgdb
```

**Note**: On some distributions, QEMU is exposed as `qemu-system-i386` (installed by `qemu-system-x86`).

### ARM Systems (Ubuntu ARM / Apple Silicon)

For ARM-based Linux (e.g., Apple Silicon using UTM/Parallels), install a cross-compilation toolchain:

```bash
sudo apt-get install -y gcc-i686-linux-gnu binutils-i686-linux-gnu libc6-dev-i386-cross
```

### macOS

For macOS, you'll need to install cross-compilation tools using Homebrew (or a manual toolchain):

```bash
brew install i686-elf-gcc
brew install nasm
brew install cmake
brew install qemu
```

When building MentOS on macOS, you must use the provided toolchain file:

```bash
cd MentOS
mkdir build && cd build
cmake .. -DCMAKE_TOOLCHAIN_FILE=../tools/toolchain-i686-elf.cmake
make
```

The toolchain file configures CMake to use an `i686-elf-gcc` cross-compiler instead of the native macOS compiler.

## Verify Installation

Check that all tools are installed correctly:

```bash
gcc --version
nasm --version
cmake --version
qemu-system-i386 --version
```

## Clone the Repository

```bash
git clone https://github.com/mentos-team/MentOS.git
cd MentOS
```

## Optional Tools

### For GRUB Booting

If you want to boot MentOS from GRUB in QEMU:

```bash
sudo apt-get install -y grub-common grub-pc-bin xorriso
```

### For Better Debugging

We recommend `cgdb` (curses-based GDB frontend):

```bash
sudo apt-get install -y cgdb
```

## Next Steps

Now that your environment is set up:

1. **[[Building MentOS]]** - Compile the operating system
2. **[[Running MentOS]]** - Launch in QEMU
3. **[[Architecture]]** - Understand the project structure

## Troubleshooting

### Missing qemu-system-x86

If `qemu-system-x86` is not found, try:

```bash
sudo apt-get install -y qemu-system-i386
```

### CMake Version Too Old

MentOS requires CMake 3.1+ (as specified in the root CMakeLists). Check your version:

```bash
cmake --version
```

If it's too old, install from the official CMake website or use a PPA.

### Cross-compilation Issues

If you're on ARM and get compilation errors, ensure you're using the cross-compiler:

```bash
cmake .. -DCMAKE_C_COMPILER=i686-linux-gnu-gcc -DCMAKE_LINKER=i686-linux-gnu-ld
```

---

**Next**: [[Building MentOS]] →

