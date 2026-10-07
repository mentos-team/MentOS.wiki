Learn how to boot and interact with MentOS.

## Quick Start (QEMU)

The simplest way to run MentOS:

```bash
cd build
make filesystem
make qemu
```

This launches QEMU with the bootloader.bin and filesystem.

## Login

When MentOS boots, you'll be prompted for credentials.

Use one of the usernames from `filesystem/etc/passwd`:

- **root** - Root user (full privileges)
- **user** - Regular user

Passwords are enforced and stored as SHA-256 hashes in `filesystem/etc/shadow`. If you need to change credentials, edit the shadow file before rebuilding `rootfs.img`.

After a successful login, `/bin/login` execs the shell recorded in `/etc/passwd`, which is
**`/bin/shell`** — MentOS has no `/bin/sh`.

## Shell Commands

Once logged in, you can use the MentOS shell:

```bash
ls              # List directory
cd /home/user   # Change directory
cat file.txt    # Display file contents
ps              # List processes
pwd             # Print working directory
```

For a full list of available commands, see [[Userspace Programs]].

## Running Methods

### Method 1: Direct QEMU Boot (Recommended)

```bash
make qemu
```

**Boots**: Directly loads `bootloader.bin`  
**Fastest**: Immediate boot, no GRUB delay  
**Use for**: Development and testing

### Method 2: GRUB Boot

```bash
make qemu-grub
```

**Boots**: Creates ISO image, boots via GRUB bootloader  
**Realistic**: Mimics real hardware boot process  
**Use for**: Testing GRUB compatibility, more realistic environment

### Method 3: Testing Mode

```bash
make qemu-test
```

**Boots**: Runs `runtests` as init process instead of shell  
**Purpose**: Runs all test programs automatically  
**Use for**: Automated testing, CI/CD

Note: `qemu-test` does **not** go through the `EMULATOR_FLAGS` used by `make qemu`. It runs
`scripts/run-qemu-test`, which launches QEMU in `-nographic` mode with **two** serial ports and
an `isa-debug-exit` device:

| File | Serial port | Contents |
|---|---|---|
| `build/serial.log` | COM1 | kernel messages (`pr_*` output) |
| `build/test.log` | COM2 | the test report written by `/bin/runtests` |

When a test fails, read `test.log` to find out *which* test, then `serial.log` for the kernel
side. Both are also archived as CI artifacts. See [[Unit Testing]].

## QEMU Options

### Custom Memory Size

Edit the root CMakeLists (EMULATOR_FLAGS) or run QEMU manually:

The build's own flags (top-level `CMakeLists.txt`) are, in effect:

```bash
qemu-system-i386 -vga std -m 1096M -rtc base=localtime -nodefaults -no-reboot \
    -serial stdio \
    -drive file=build/rootfs.img,format=raw,if=ide,index=0,media=disk \
    -kernel build/mentos/bootloader.bin
```

To use a different memory size, either edit `EMULATOR_FLAGS` in the root `CMakeLists.txt` or run
QEMU by hand:

```bash
qemu-system-i386 -m 256M -kernel build/mentos/bootloader.bin -drive file=build/rootfs.img,format=raw,if=ide,index=0,media=disk
```

`-serial stdio` becomes `-serial file:build/serial.log` when you configure with
`-DEMULATOR_OUTPUT_TYPE=OUTPUT_LOG`.

### Serial Output

Serial output is routed based on `EMULATOR_OUTPUT_TYPE`:

- `OUTPUT_STDIO` (default): output appears directly in the terminal running `make qemu`.
- `OUTPUT_LOG`: output is written to `build/serial.log`.

### Exit QEMU

- Press `Ctrl+Alt+G` to release mouse
- Close QEMU window, or
- Press `Ctrl+C` in the terminal running `make qemu`

## GRUB Boot (Detailed)

### Prerequisites

Install GRUB tools:

```bash
sudo apt-get install -y grub-common grub-pc-bin xorriso
```

### Build and Boot

```bash
make qemu-grub
```

This:

1. Builds `bootloader.bin` and the filesystem image
2. Copies the checked-in `iso/` tree (which already contains `boot/grub/grub.cfg`) into
   `build/iso/` and drops `bootloader.bin` into it
3. Runs `grub-mkrescue` to generate `build/cdrom.iso`
4. Boots QEMU from that ISO

### GRUB Configuration

The GRUB config is checked in at `iso/boot/grub/grub.cfg`:

```grub
set timeout=5
set default=0

menuentry "MentOS" {
     multiboot /boot/bootloader.bin
     boot
}
```

There is a second config next to it, `grub.cfg.runtests`, whose entry is
`multiboot /boot/bootloader.bin runtests`. The `cdrom_test.iso` target substitutes it, and
`kmain()` reacts to that command line by starting `/bin/runtests` instead of `/bin/init` — this
is the entire mechanism behind "test mode".

## Running Programs

Once booted, run userspace programs:

```bash
# System info
uname
uptime
cpuid

# File operations
ls
cat /etc/passwd
mkdir mydir
touch myfile.txt

# Process management
ps
kill <pid>

# Testing
/bin/tests/t_fork
/bin/tests/t_mem
```

## Running on Real Hardware

**Warning**: MentOS is experimental. Use only on dedicated hardware or VMs.

### Create Bootable USB

1. Build the ISO:

   ```bash
   make qemu-grub  # Generates cdrom.iso
   ```

2. Write to USB:

   ```bash
   sudo dd if=build/cdrom.iso of=/dev/sdX bs=4M status=progress
   ```

   Replace `/dev/sdX` with your USB device (check with `lsblk`).

3. Boot from USB on target machine

### Boot from Existing GRUB

Copy `bootloader.bin` to `/boot`:

```bash
sudo cp build/mentos/bootloader.bin /boot/
```

Add to `/etc/grub.d/40_custom`:

```grub
menuentry "MentOS" {
    multiboot /boot/bootloader.bin
}
```

Update GRUB:

```bash
sudo update-grub
```

Reboot and select "MentOS" from GRUB menu.

## Debugging While Running

### Enable Debug Output

Kernel debug messages go to the serial console and follow the same `EMULATOR_OUTPUT_TYPE` routing described above.

### Kernel Log Levels

See the *Kernel Logging* section of [[Debugging]] for controlling verbosity.

### GDB Debugging

For interactive debugging:

```bash
make qemu-gdb
```

See [[Debugging]] for details.

## Automated Testing

Run the test suite:

```bash
make qemu-test
```

This boots MentOS with `/bin/runtests` as the first process instead of `/bin/init`, which:

1. Forks and execs each test named in `all_tests[]` in `userspace/bin/runtests.c`
   (87 of the 89 built tests; `t_big_write` and `t_nospace` are intentionally commented out)
2. Writes a TAP-style report to COM2 → `build/test.log`
3. Signals completion through QEMU's `isa-debug-exit` device so the harness gets an exit status

Note this exercises the **userspace** test suite. The kernel unit tests are a separate thing,
built into the kernel with `-DENABLE_KERNEL_TESTS=ON` and run during boot. See [[Unit Testing]].

## Shutdown

To properly shut down MentOS:

```bash
poweroff
```

Or simply close the QEMU window.

## Troubleshooting

### "Kernel panic" on Boot

- Check if `make filesystem` was run
- Verify `rootfs.img` exists in `build/`
- Try a clean rebuild: `make clean && make && make filesystem`

### No Login Prompt

- Check serial output for kernel errors
- Try `make qemu-gdb` and debug boot process

### Keyboard Not Working

- Ensure QEMU window has focus
- Check keyboard layout setting (KEYMAP_TYPE in CMake)

### Screen Artifacts/Corruption

- Video driver issue, reboot usually fixes it
- Try different QEMU version

### Programs Not Found

- Run `make filesystem` after compiling programs
- Check `/bin` directory contents: `ls /bin`

## Performance

### Slow Boot

- This is normal for GRUB boot
- Use `make qemu` for faster direct boot

### Slow File Operations

- EXT2 filesystem on emulated hardware is slow
- This is expected behavior

## Next Steps

- **[[Userspace Programs]]** - Learn about available programs
- **[[Development Guide]]** - Add your own programs
- **[[Debugging]]** - Debug kernel and programs

---

**Previous**: [[Building MentOS]] | **Next**: [[Development Guide]] →
