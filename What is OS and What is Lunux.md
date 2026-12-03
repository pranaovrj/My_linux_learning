# 🐧 Linux Operating System

## 1. What is an Operating System (OS)?

An **Operating System (OS)** acts as an intermediary between the user, applications, and computer hardware. It provides a controlled interface that allows users and applications to interact with hardware resources.

In both single-user and enterprise environments, the OS coordinates hardware and software resources efficiently.

### Responsibilities of an Operating System

1. **Memory Management** – Manages the allocation and deallocation of RAM.
2. **Process Management** – Creates, schedules, and terminates processes.
3. **Device Management** – Controls and coordinates hardware devices.
4. **Security** – Protects system resources and prevents unauthorized access.
5. **Resource Allocation** – Distributes CPU, memory, and other resources among applications.

---

## 2. What is Linux?

**Linux** is an open-source, Unix-like operating system based on the Linux kernel.

- **Created by:** Linus Torvalds
- **Year:** 1991
- **Type:** Open-source operating system
- **Kernel:** Linux Kernel

Linux is widely used in servers, cloud computing, embedded systems, supercomputers, and personal computers.

---

## 3. Linux Architecture

Linux architecture consists of four major components:

1. Kernel
2. Shell
3. System Utilities
4. Applications

### Linux Architecture Diagram

```text
        +---------------------------+
        |        Applications       |
        +---------------------------+
                    |
        +---------------------------+
        |      System Utilities     |
        +---------------------------+
                    |
        +---------------------------+
        |           Shell           |
        +---------------------------+
                    |
        +---------------------------+
        |           Kernel          |
        +---------------------------+
                    |
        +---------------------------+
        |      Computer Hardware    |
        +---------------------------+
```

### 3.1 Kernel

The **Kernel** is the core component of the Linux operating system.

It acts as an interface between user space and hardware. It manages system resources and ensures effective communication between software and hardware.

#### Responsibilities of the Kernel

1. **Memory Management** – Manages system memory and allocation.
2. **Process Management** – Handles process creation, scheduling, and termination.
3. **Device Management** – Manages communication with hardware devices through device drivers.
4. **Resource Allocation** – Allocates CPU time, memory, and other resources to processes.

#### Types of Kernel Architectures

**1. Monolithic Kernel**

- All major OS services run in kernel space.
- Includes process management, memory management, device drivers, and file systems.
- Services share the same kernel address space.

**2. Microkernel**

- Only essential services run in kernel space.
- Other services, such as device drivers and file systems, execute in user space.
- Aims to improve modularity and fault isolation.

**3. Exokernel**

- Provides applications with low-level access to hardware resources.
- Allows applications to manage resources with greater flexibility.
- Keeps the kernel layer minimal.

**4. Hybrid Kernel**

- Combines features of monolithic and microkernel architectures.
- Keeps critical services in kernel space while supporting modular components.
- Designed to balance performance and modularity.

---

### 3.2 Shell

A **Shell** is a command-line interface that acts as an intermediary between the user and the operating system.

It accepts commands from the user, interprets them, and requests the operating system to perform the required operations.

#### Working of a Shell

```text
       User
         |
         v
       Shell
         |
         v
       Kernel
         |
         v
      Hardware
```

#### Different Types of Shells

| Shell | Full Form / Description |
|---|---|
| `sh` | Bourne Shell |
| `csh` | C Shell |
| `ksh` | Korn Shell |
| `bash` | Bourne Again Shell |
| `zsh` | Z Shell |
| `fish` | Friendly Interactive Shell |

**Note:** Bash and Zsh are commonly used interactive shells in Linux environments.

---

### 3.3 System Utilities

**System Utilities** are command-line tools and programs that help users and system administrators manage, configure, and monitor Linux systems.

They simplify system administration by providing ready-to-use commands for common operations.

#### Examples of Linux System Utilities

| Command | Purpose |
|---|---|
| `ls` | Lists files and directories |
| `pwd` | Displays the current working directory |
| `mkdir` | Creates a directory |
| `touch` | Creates an empty file |
| `cp` | Copies files and directories |
| `mv` | Moves or renames files |
| `rm` | Removes files and directories |
| `cat` | Displays file contents |
| `ps` | Displays running processes |
| `df` | Displays disk space usage |
| `free` | Displays memory usage |
| `top` | Monitors system processes |

---

### 3.4 Applications

Applications are software programs that run on top of the operating system to perform specific tasks for users.

Examples include:

- Web browsers
- Text editors
- Database management systems
- Media players
- Development tools
- Cloud management tools

---

## 4. Advantages of Linux

1. **Free and Open Source** – Linux is freely available, and its source code can be modified and distributed under its license.
2. **Highly Flexible** – Can be adapted to different environments and requirements.
3. **Security** – Provides user permissions, access controls, and security mechanisms.
4. **Large Community Support** – Has a huge developer and user community.
5. **Customization** – Users can customize the operating system according to their requirements.
6. **Stability and Reliability** – Widely used for systems that require continuous operation.
7. **Cloud and Server Support** – Commonly used in cloud infrastructure, web servers, and DevOps environments.

---

## 5. Quick Revision

| Component | Main Function |
|---|---|
| OS | Manages hardware and software resources |
| Kernel | Core of the operating system |
| Shell | Accepts and interprets user commands |
| System Utilities | Provides tools for system management |
| Applications | Performs user-specific tasks |

### Key Takeaway

**Linux Architecture = Kernel + Shell + System Utilities + Applications**

The kernel manages hardware resources, the shell provides a command interface, system utilities simplify administration, and applications perform user tasks.

---

