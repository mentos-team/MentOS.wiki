Complete list of implemented and planned features in MentOS.

## How to read this list

A plain checkbox hides too much. Several MentOS features exist in more than one sense — the
build option is there, or the data structures are there, but the behaviour is not. This page
uses the following markers:

| Marker | Meaning |
|---|---|
| `[x]` | **Implemented** and exercised by the test suites |
| `[x]` + *(limited)* | Implemented, but with semantics that differ from a mature Unix/Linux system |
| `[~]` | **Infrastructure present**, but not used on the normal code path |
| `[e]` | **Teaching scaffold** — selectable and compiling, but left as a student exercise |
| `[ ]` | Planned / not implemented |

When a marker is not `[x]`, the entry says why.

## High Priority Features

### Processes and Events

- [x] Memory protection (User vs Kernel mode, ring 0/3) — enforced by paging: kernel pages have
  the page-table `user` bit clear. *(limited: within a process there is no text/data protection —
  see "ELF segment permissions" below)*
- [x] Process management (fork, exec, exit, wait)
  - *(limited)* `execve()` supports bounded argv/envp and builds a candidate address space
    before committing it; ELF/script coverage is intentionally narrower than Linux. See
    [[Process Management]] and [[Execve and ELF]].
- [x] Scheduler — but see **Advanced Scheduling** below: only Round-Robin is implemented
- [x] Interrupts and exceptions (IDT, ISR handlers)
- [x] Signals (POSIX-like signal handling)
- [x] Timers and RTC (Real-Time Clock driver)
- [x] Wait queues (process synchronization)
- [x] System calls (INT 0x80 interface) — 80 handlers registered in `syscall_init()`
- [ ] Multi-core support (SMP)
- [ ] Thread support (POSIX threads) — **not implemented.** `__NR_clone` has a number and the
  syscall dispatcher special-cases it, but no `sys_clone` handler is registered or written.
  The presence of the number is not evidence of a working `clone()`.

### Memory Management

- [x] Paging (virtual memory with page tables)
- [x] Buddy system (physical page allocator)
- [x] Slab allocation (object caching)
- [x] Zone allocator (memory zones)
- [x] Cache allocator (kmem_cache)
- [x] Heap management (userspace heap)
- [x] Virtual addressing (separate address spaces)
- [x] Memory mapping (mmap/munmap)
- [~] Copy-on-write — the machinery exists (`vm_area_clone(..., cow, ...)`, the `kernel_cow`
  page-table bit, `__page_handle_cow()`), but `sys_fork()` calls `mm_clone()`, which clones every
  VMA with `cow = 0`. **`fork()` therefore performs an eager full copy of the address space.**
- [ ] Swapping (disk-based virtual memory)
- [ ] Huge pages (2MB/4MB pages)
- [ ] Memory cgroups (resource limits)

### File Systems

- [x] Virtual Filesystem (VFS layer)
- [ ] Initramfs (initial RAM filesystem)
- [x] EXT2 filesystem (second extended filesystem)
- [x] Procfs (process information filesystem)
- [x] Pipes (anonymous pipes for IPC) — implemented in `kernel/src/fs/pipe.c` through the VFS
- [~] Named pipes (FIFOs) — `pipe.c` contains FIFO scaffolding (it sets and reports `S_IFIFO`),
  but there is **no creation path**: no `mkfifo()`, and `sys_mknod` is not registered in
  `syscall_init()`
- [ ] Tmpfs (RAM-based temporary filesystem)
- [ ] FAT32 support (DOS filesystem)
- [ ] EXT3/EXT4 (journaling filesystems)
- [x] Symlinks (symbolic links) — `sys_symlink`/`sys_readlink` are registered and EXT2 handles
  them

### Input/Output

- [x] PIC drivers (Programmable Interrupt Controller)
- [x] PS/2 drivers (keyboard/mouse)
- [x] ATA drivers (IDE hard disk)
- [x] RTC drivers (Real-Time Clock)
- [x] Keyboard drivers — layouts are selected through `keymap_type` in
  `kernel/src/drivers/keyboard/keymap.c` (the default is `KEYMAP_IT`)
- [x] Video drivers (text and framebuffer backends; see [[Video and Console]])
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
- [x] Pipes (anonymous) — implemented in the VFS layer; see [[File Systems]]
- [~] Named pipes (FIFOs) — scaffolding only, no creation path
- [ ] Unix domain sockets
- [x] Signals *(limited)* — asynchronous notification with the usual POSIX names, but not full
  POSIX signal semantics; a signal carries a number, not a payload

### Process execution and scheduling

- [x] Preemptive Round-Robin scheduling (the default policy)
- [x] Resumable kernel continuations for blocking syscalls — private per-task kernel stacks,
  wait queues, and `schedule()`/`switch_to()`; see [[Kernel Context Switching]]
- [x] Timer, pipe, waitpid, keyboard, and signal wakeup paths covered by focused regression tests
- [~] Alternative scheduler policies — selectable scaffolds exist, but RR is the only complete
  implementation in `scheduler_algorithm.c`

### Security

- [x] User/group management (passwd, group, shadow)
- [x] File permissions (Unix-style permissions)
- [x] Process privileges (UID/GID)
- [ ] Capabilities (fine-grained privileges)
- [ ] SELinux (Security-Enhanced Linux)
- [ ] Seccomp (syscall filtering)
- [ ] ASLR (Address Space Layout Randomization) — note that `userspace/bin/CMakeLists.txt` picks
  a per-program `.text` address by hashing the filename, but that is a fixed **build-time**
  choice to keep GDB symbols apart, not runtime randomization
- [ ] ELF segment permissions — `elf_load_exec()` maps **every** `PT_LOAD` segment as
  `MM_USER | MM_RW | MM_PRESENT` instead of deriving protections from the ELF `PF_R`/`PF_W`/`PF_X`
  flags. There is therefore no read-only `.text` and no W^X separation inside a process.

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

All six are **selectable** through the CMake `SCHEDULER_TYPE` option, but selectable is not
implemented — the non-RR branches in `kernel/src/process/scheduler_algorithm.c` contain `/*...*/`
exercise placeholders, and selecting one of them intentionally causes the build to fail there
until the missing implementation is completed. They are the exercises the course is built
around. See [[Scheduling]].

- [x] Round-Robin (RR) — the default, and the only complete implementation
- [e] Priority-based — `__scheduler_priority()`
- [e] Completely Fair Scheduler (CFS) — `__scheduler_cfs()`
- [e] Earliest Deadline First (EDF - real-time) — `__scheduler_edf()`
- [e] Rate Monotonic (RM - real-time) — `__scheduler_rm()`
- [e] Adaptive EDF (AEDF - real-time) — `__scheduler_aedf()`
- [ ] O(1) scheduler
- [ ] CPU affinity
- [ ] cgroups (control groups)
- [x] Nice values (priority adjustment)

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
- [ ] Syslog (system logging *daemon*) — note `sys_syslog` **is** implemented, so userspace
  can write into the kernel log; what is missing is a daemon collecting it

### Userspace Programs

- [x] Core utilities (cat, ls, mkdir, rm, cp, etc.) — **39** programs; the authoritative list is
  `PROGRAM_LIST` in `userspace/bin/CMakeLists.txt`
- [x] System tools (ps, kill, uptime, uname, etc.)
- [x] Text editor (edit)
- [x] Manual pages (man)
- [ ] Package manager
- [ ] Compiler toolchain (gcc, ld)
- [ ] Text processing (grep, sed, awk)
- [ ] Scripting language (sh, python)

### Testing and Quality

- [x] Userspace test suite — **89** test programs built from `userspace/tests/CMakeLists.txt`,
  **87** of which are run by `/bin/runtests`; `t_big_write` and `t_nospace` are intentionally
  omitted from the default run because they are slow or resource-heavy
- [x] Kernel unit tests — **17** subsystem suites in `kernel/src/tests/unit/`, run during
  `kmain()` when built with `-DENABLE_KERNEL_TESTS=ON`. See [[Unit Testing]].
- [x] CI/CD pipeline (GitHub Actions) — build matrix across GCC 12/13/14 and Clang 17/18/19 on
  Ubuntu, plus an `i686-elf` cross-toolchain build on macOS, plus an automated QEMU test run
- [x] Documentation (Doxygen)
- [ ] Integration tests beyond the QEMU suite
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

- **Implemented** `[x]`: see checked items above
- **Implemented with limitations** `[x]` *(limited)*: `execve()` failure semantics, in-process
  memory protection, signals
- **Infrastructure present but unused** `[~]`: copy-on-write on the `fork()` path, named pipes
- **Teaching scaffolds** `[e]`: five of the six scheduling policies
- **Planned** `[ ]`: see unchecked items above

The three most commonly misread entries, collected in one place:

1. **Scheduling algorithms** — six selectable, one implemented.
2. **Copy-on-write** — the code exists; `fork()` does not use it.
3. **Threads / `clone()`** — a syscall number and a dispatcher special case, no handler.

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
