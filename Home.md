MentOS (Mentoring Operating System) is an open-source educational operating system designed to provide a realistic yet understandable environment for learning OS development.

## 🚀 Quick Links

- **[[Getting Started]]** - Set up your development environment
- **[[Building MentOS]]** - Compile and build the OS
- **[[Running MentOS]]** - Launch MentOS in QEMU or GRUB
- **[[Architecture]]** - Understand the project structure
- **[[Development Guide]]** - Add programs and features
- **[[Features]]** - Feature overview and roadmap

## 📚 Core Components

- **[[Bootloader]]** - First code executed, loads the kernel
- **[[Kernel]]** - Core OS functionality (processes, memory, drivers)
- **[[C Library]]** - Standard library and system call wrappers
- **[[Userspace Programs]]** - User applications and utilities

## 🛠️ Advanced Topics

- **[[Debugging]]** - GDB debugging and kernel logging
- **[[Unit Testing]]** - Writing kernel unit tests safely
- **[[Process Management]]** - Processes, `fork()`, `execve()`, task state
- **[[Scheduling]]** - CPU scheduling algorithms
- **[[Kernel Context Switching]]** - Trap frames, blocking syscalls, and resumable continuations
- **[[System Calls]]** - Adding and using system calls
- **[[Syscall Boundaries and Security]]** - User pointers, buffers, and trust boundaries
- **[[File Systems]]** - EXT2 and VFS implementation
- **[[VFS and FD Lifetime]]** - `fd_list`, references, `dup`, `fork`, and close
- **[[Execve and ELF]]** - Loading programs and building the user stack
- **[[Signals]]** - Pending signals, masks, handlers, and `sigreturn`
- **[[Memory Management]]** - Paging, VMAs, buddy, slab, and kernel stacks
- **[[Interrupts and Devices]]** - IRQs, timers, device wakeups, and blocking I/O
- **[[Video and Console]]** - Console abstraction and video backends
- **[[IPC]]** - Inter-process communication mechanisms

## 🔧 Changing a Subsystem

This wiki introduces the system. Once you are about to modify one, the reference is
[`docs/maintainer/`](https://github.com/mentos-team/MentOS/tree/develop/docs/maintainer) in the
repository itself, which is kept next to the code so that the two move together:

- [Maintainer knowledge base](https://github.com/mentos-team/MentOS/blob/develop/docs/maintainer/README.md) — index, subsystem map, and the invariants each one relies on
- [Testing and CI](https://github.com/mentos-team/MentOS/blob/develop/docs/maintainer/testing-and-ci.md) — how both suites run, and how to tell a real pass from a green exit code
- [Security model](https://github.com/mentos-team/MentOS/blob/develop/docs/maintainer/security-model.md) — the kernel/user boundary and what is trusted where
- [Debugging playbook](https://github.com/mentos-team/MentOS/blob/develop/docs/maintainer/debugging-playbook.md) — reproducing a failure that only happens in the guest

Open bugs live in [the issue tracker](https://github.com/mentos-team/MentOS/issues) and nowhere
else.

## 🎯 What is MentOS?

MentOS is an educational operating system that aims to:

- **Follow Linux guidelines** - Uses Linux-inspired data structures and design patterns
- **Be beginner-friendly** - Well-documented, simple enough to understand
- **Provide realistic experience** - Real OS features (processes, filesystems, drivers)
- **Enable hands-on learning** - Students can modify and extend it

### Why MentOS?

There are many educational operating systems, but MentOS stands out by:

1. Following Linux's design patterns and structures
2. Providing comprehensive documentation
3. Offering a build-time choice of scheduling policy (RR, Priority, CFS, EDF, RM, AEDF), where Round-Robin is the complete default and the others are deliberately left as guided student exercises
4. Including a project-provided C library and a set of userspace programs
5. Building quickly on modern hardware (typically seconds)

### Credits

Parts of MentOS are inherited or inspired by [DreamOS](https://github.com/dreamos82/DreamOs) by Ivan Gualandri.

## ✅ Source-Verified Highlights

The following items are directly supported by the current codebase:

- **Scheduling policy**: selectable at build time through the CMake `SCHEDULER_TYPE` option
  (`SCHEDULER_RR`, `SCHEDULER_PRIORITY`, `SCHEDULER_CFS`, `SCHEDULER_EDF`, `SCHEDULER_RM`,
  `SCHEDULER_AEDF`; see `kernel/CMakeLists.txt`). Only `SCHEDULER_RR` — the default — is fully
  implemented; the other branches in `kernel/src/process/scheduler_algorithm.c` are left as
  `/*...*/` exercise placeholders. Selecting one of them **intentionally makes the build fail at
  those placeholders** until the missing implementation is completed. See [[Scheduling]].
- **File systems**: VFS with EXT2 and procfs implementations; EXT2 on `/dev/hda` is mounted as `/`
  and procfs is mounted at `/proc`
- **Userspace stack**: project-provided C library (`lib/`) + statically linked user programs under `userspace/`
- **Boot flow**: Multiboot boot path in `boot/` and `iso/`; MentOS is started by a Multiboot-compliant
  loader such as GRUB and its own bootstrap code runs in 32-bit protected mode

## 🎓 Learning Paths

Choose a path based on your interests and experience level:

### 👶 Path 1: Getting Started (Beginner)

1. **[[Getting Started]]** - Install prerequisites and tools
2. **[[Building MentOS]]** - Compile the OS
3. **[[Running MentOS]]** - Boot and interact with the OS
4. **[[Development Guide]]** - Make your first change
5. **[[Debugging]]** - Learn basic debugging with GDB

### 🧠 Path 2: Core Concepts (Intermediate)

1. **[[Architecture]]** - Project structure and layers
2. **[[Bootloader]]** - How the OS starts
3. **[[Kernel]]** - Process management, memory, filesystems
4. **[[Scheduling]]** - How the CPU is shared between processes
5. **[[System Calls]]** - How user programs request kernel services
6. **[[IPC]]** - How processes communicate

### 💻 Path 3: Hands-On Development (Advanced)

1. **[[System Calls]]** - Learn syscall architecture
2. **[[Userspace Programs]]** - Write C programs for MentOS
3. **[[File Systems]]** - Understand how files work
4. **[[Debugging]]** - Advanced debugging techniques
5. **[[Development Guide]]** - Add new features

### 🧯 Path 4: Troubleshooting

- **[[Debugging]]** - GDB, kernel logs, common issues
- **[[Running MentOS]]** - Boot problems
- **[[System Calls]]** - Syscall issues

### 🎯 Quick Reference by Topic

**I want to understand...**

- **How processes work** → [[Kernel]] (Process Management section)
- **How a blocked syscall resumes** → [[Kernel Context Switching]]
- **How memory is managed** → [[Kernel]] (Memory Management section)
- **How memory ownership works** → [[Memory Management]]
- **How files are stored** → [[File Systems]]
- **How descriptors are closed** → [[VFS and FD Lifetime]]
- **How programs run** → [[Userspace Programs]]
- **How `execve()` loads a program** → [[Execve and ELF]]
- **How processes talk** → [[IPC]]
- **How signals are delivered** → [[Signals]]
- **How programs communicate with kernel** → [[System Calls]]
- **How user pointers are checked** → [[Syscall Boundaries and Security]]
- **How the OS starts** → [[Bootloader]]
- **How to write a program** → [[Userspace Programs]] → [[Development Guide]]
- **How to test my kernel changes** → [[Unit Testing]]
- **How to debug issues** → [[Debugging]]
- **How to contribute code** → [[Contributing]]

---

## 🤝 Contributing

Interested in contributing? See the [[Contributing]] guide for:

- Code style guidelines
- Git workflow
- Testing procedures
- Documentation standards

## 📊 Features

See [[Features]] for a complete list of implemented and planned features.

## 🐛 Troubleshooting

Having issues? Check:

- [[Debugging]] - Common debugging techniques
- [GitHub Issues](https://github.com/mentos-team/MentOS/issues) - Report bugs or ask questions

## 📬 Contact

- **GitHub**: [mentos-team/MentOS](https://github.com/mentos-team/MentOS)
- **Issues**: [Report bugs or request features](https://github.com/mentos-team/MentOS/issues)

---

*Happy hacking! 🎉*
