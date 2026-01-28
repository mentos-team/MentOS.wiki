# Features

Complete list of implemented and planned features in MentOS.

## High Priority Features

### Processes and Events

- [x] Memory protection (User vs Kernel mode, ring 0/3)
- [x] Process management (fork, exec, exit, wait)
- [x] Scheduler (multiple algorithms)
- [x] Interrupts and exceptions (IDT, ISR handlers)
- [x] Signals (POSIX-like signal handling)
- [x] Timers and RTC (Real-Time Clock driver)
- [x] Wait queues (process synchronization)
- [x] System calls (INT 0x80 interface, 60+ syscalls)
- [ ] Multi-core support (SMP)
- [ ] Thread support (POSIX threads)

### Memory Management

- [x] Paging (virtual memory with page tables)
- [x] Buddy system (physical page allocator)
- [x] Slab allocation (object caching)
- [x] Zone allocator (memory zones)
- [x] Cache allocator (L1/L2 cache awareness)
- [x] Heap management (userspace heap)
- [x] Virtual addressing (separate address spaces)
- [x] Memory mapping (mmap/munmap)
- [ ] Swapping (disk-based virtual memory)
- [ ] Huge pages (2MB/4MB pages)
- [ ] Memory cgroups (resource limits)

### File Systems

- [x] Virtual Filesystem (VFS layer)
- [x] Initramfs (initial RAM filesystem)
- [x] EXT2 filesystem (second extended filesystem)
- [x] Procfs (process information filesystem)
- [ ] Pipes (anonymous pipes for IPC)
- [ ] Named pipes (FIFOs)
- [ ] Tmpfs (RAM-based temporary filesystem)
- [ ] FAT32 support (DOS filesystem)
- [ ] EXT3/EXT4 (journaling filesystems)
- [ ] Symlinks (symbolic links)

### Input/Output

- [x] PIC drivers (Programmable Interrupt Controller)
- [x] PS/2 drivers (keyboard/mouse)
- [x] ATA drivers (IDE hard disk)
- [x] RTC drivers (Real-Time Clock)
- [x] Keyboard drivers (IT/US layouts)
- [x] Video drivers (text mode)
- [ ] VGA drivers (graphics mode)
- [ ] AHCI drivers (SATA)
- [ ] USB drivers (USB 2.0/3.0)
- [ ] Network drivers (Ethernet)
- [ ] Sound drivers (AC97/HDA)

## Medium Priority Features

### Inter-Process Communication (IPC)

- [x] Semaphores (System V semaphores)
- [x] Message queues (System V message queues)
- [x] Shared memory (System V shared memory)
- [ ] POSIX semaphores
- [ ] POSIX message queues
- [ ] Pipes (anonymous)
- [ ] Named pipes (FIFOs)
- [ ] Unix domain sockets
- [ ] Signals (enhanced POSIX compliance)

### Security

- [x] User/group management (passwd, group, shadow)
- [x] File permissions (Unix-style permissions)
- [x] Process privileges (UID/GID)
- [ ] Capabilities (fine-grained privileges)
- [ ] SELinux (Security-Enhanced Linux)
- [ ] Seccomp (syscall filtering)
- [ ] ASLR (Address Space Layout Randomization)

### Networking

- [ ] Network stack (TCP/IP)
- [ ] Socket API (Berkeley sockets)
- [ ] Ethernet driver
- [ ] IP protocol
- [ ] TCP protocol
- [ ] UDP protocol
- [ ] ICMP (ping)
- [ ] DNS resolution

### Development Tools

- [x] GDB support (remote debugging)
- [x] Serial console output
- [x] Kernel logging (pr_debug, pr_info, etc.)
- [x] Build system (CMake)
- [ ] Kernel profiler (performance analysis)
- [ ] Memory leak detector
- [ ] Code coverage tools

## Low Priority Features

### Advanced Scheduling

- [x] Round-Robin (RR)
- [x] Priority-based
- [x] Completely Fair Scheduler (CFS)
- [x] Earliest Deadline First (EDF - real-time)
- [x] Rate Monotonic (RM - real-time)
- [x] Adaptive EDF (AEDF - real-time)
- [ ] O(1) scheduler
- [ ] CPU affinity
- [ ] cgroups (control groups)
- [ ] Nice values (priority adjustment)

### Power Management

- [ ] ACPI support (Advanced Configuration and Power Interface)
- [ ] CPU frequency scaling
- [ ] Suspend/resume
- [ ] Hibernation
- [ ] Power profiles

### Graphics and UI

- [ ] Framebuffer support
- [ ] VGA graphics mode
- [ ] Windowing system
- [ ] GUI framework
- [ ] Mouse cursor
- [ ] Terminal emulator (graphical)

### System Services

- [x] init system (PID 1)
- [x] Login/authentication
- [x] Shell (command-line interface)
- [ ] Daemon management (systemd-like)
- [ ] Cron (scheduled tasks)
- [ ] Syslog (system logging daemon)

### Userspace Programs

- [x] Core utilities (cat, ls, mkdir, rm, cp, etc.) - 40+ programs
- [x] System tools (ps, kill, uptime, uname, etc.)
- [x] Text editor (edit)
- [x] Manual pages (man)
- [ ] Package manager
- [ ] Compiler toolchain (gcc, ld)
- [ ] Text processing (grep, sed, awk)
- [ ] Scripting language (sh, python)

### Testing and Quality

- [x] Test suite (60+ tests)
- [x] CI/CD pipeline (GitHub Actions)
- [x] Documentation (Doxygen)
- [ ] Unit tests (kernel unit tests)
- [ ] Integration tests (automated)
- [ ] Stress tests (memory, CPU, I/O)
- [ ] Fuzzing (security testing)

### Miscellaneous

- [ ] Loadable kernel modules (LKM)
- [ ] Dynamic linking (shared libraries)
- [ ] Kernel configuration (Kconfig-like)
- [ ] Hot-plugging (USB, PCI)
- [ ] Virtualization support (KVM-like)
- [ ] Container support (namespaces)

## Feature Status Summary

**Implemented**: ~50 features
**In Progress**: ~10 features
**Planned**: ~70 features

**Total Coverage**: ~38% complete

## Prioritization Rationale

### High Priority

Features essential for a functional, educational operating system:

- Core OS functionality (processes, memory, syscalls)
- Basic I/O and drivers
- File system support
- Development/debugging tools

### Medium Priority

Features that enhance functionality and usability:

- Advanced IPC mechanisms
- Network stack
- Security features
- More device drivers

### Low Priority

Advanced or specialized features:

- Power management
- Graphics/UI
- Advanced scheduling
- Optional system services

## Roadmap

### Near-term (next 6 months)

- [ ] Complete pipe implementation
- [ ] Add named pipes (FIFOs)
- [ ] Improve VGA driver
- [ ] Basic network stack (IP/TCP)
- [ ] Thread support

### Mid-term (6-12 months)

- [ ] Multi-core support (SMP)
- [ ] Advanced scheduling (CPU affinity)
- [ ] More filesystems (FAT32, tmpfs)
- [ ] USB support
- [ ] Sound drivers

### Long-term (12+ months)

- [ ] Graphics subsystem
- [ ] Windowing system
- [ ] Package manager
- [ ] Compiler toolchain
- [ ] Container support

## Contributing

Want to help implement a feature? See [[Contributing]] for guidelines.

Suggested starter features:

- [ ] Named pipes (medium difficulty)
- [ ] Tmpfs (medium difficulty)
- [ ] Additional keyboard layouts (easy)
- [ ] More test programs (easy)
- [ ] Documentation improvements (easy)

## Feature Requests

Have an idea for a new feature? [Open an issue](https://github.com/mentos-team/MentOS/issues) with:

- Feature description
- Use case
- Priority justification

---

**Previous**: [[Debugging]] | **Next**: [[Scheduling]] →
