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

For ARM-based Linux (e.g., Apple Silicon using UTM/Parallels), install the i686 bare-metal cross-compiler:

```bash
# For Ubuntu ARM, you may need to build i686-elf-gcc from source or use a package manager
# Option 1: Using crosstool-ng (recommended)
wget http://crosstool-ng.github.io/download/crosstool-ng/crosstool-ng-1.25.0.tar.xz
tar xf crosstool-ng-1.25.0.tar.xz
cd crosstool-ng-1.25.0
./configure --prefix=$HOME/.local
make install
$HOME/.local/bin/ct-ng i686-elf
$HOME/.local/bin/ct-ng build

# Option 2: Using distro packages (if available)
# Check your distribution's package manager for gcc-i686-elf
```

Then use the toolchain file when building (see [[Building MentOS]]).

### macOS

For macOS, install the i686 bare-metal cross-compiler using Homebrew:

```bash
brew install i686-elf-gcc
brew install nasm
brew install cmake
brew install qemu
```

When building MentOS on macOS, always use the provided toolchain file:

```bash
cd MentOS
mkdir build && cd build
cmake .. -DCMAKE_TOOLCHAIN_FILE=../tools/toolchain-i686-elf.cmake
make
```

The toolchain file (`tools/toolchain-i686-elf.cmake`) configures CMake to use the `i686-elf-gcc` cross-compiler with the correct bare-metal compilation flags.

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
