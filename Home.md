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
- **[[Scheduling]]** - CPU scheduling algorithms
- **[[System Calls]]** - Adding and using system calls
- **[[File Systems]]** - EXT2 and VFS implementation
- **[[IPC]]** - Inter-process communication mechanisms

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
3. Supporting multiple scheduling algorithms (RR, Priority, CFS, EDF, RM, AEDF)
4. Including a full C library and userspace programs
5. Building quickly on modern hardware (typically seconds)

### Credits

Parts of MentOS are inherited or inspired by [DreamOS](https://github.com/dreamos82/DreamOs) by Ivan Gualandri.

## ✅ Source-Verified Highlights

The following items are directly supported by the current codebase:

- **Scheduling algorithms**: RR, Priority, CFS, EDF, RM, AEDF (build-time selection)
- **File systems**: VFS with EXT2 and procfs implementations
- **Userspace stack**: C library + user programs under userspace/
- **Boot flow**: Multiboot/GRUB boot path in boot/ and iso/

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
- **How memory is managed** → [[Kernel]] (Memory Management section)
- **How files are stored** → [[File Systems]]
- **How programs run** → [[Userspace Programs]]
- **How processes talk** → [[IPC]]
- **How programs communicate with kernel** → [[System Calls]]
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
