# Fundamentals

## What is an Operating System

An Operating System (OS) is system software that acts as an intermediary between users/applications and the computer hardware, managing hardware resources and providing services for programs.

## What is Linux?

- Linux is an open-source, Unix-like operating system kernel created by Linus Torvalds in 1991.
- Kernel is the core component of OS, that manages the communication between hardware and software resources.
- **Kernel** = just the core engine that controls hardware and enforces rules.
- **Operating System** = Kernel + everything (Shell, libraries, utilities, package manager, GUI, etc.) built around it so humans and apps can actually use the computer.

## Kernel space vs User space

- **Kernel space (privileged mode)**: Where the kernel runs. Kernel and device drivers has unrestricted access to hardware and system resources. A bug here can crash the whole system.
- **User space (unprivileged mode)**: Regular programs (bash, python, applications, docker containers, etc.) run here with restricted access. They cannot directly access hardware and system resources. Instead, they make system calls to the kernel to request services.

## What Kernel actually does?

- **Process Management**
  - Manages the lifecycle of processes, including creation, scheduling, and termination.
  - Ex: Running nginx.
- **Memory Management**:
  - Manages the system's memory, including allocation and deallocation of memory to processes.
  - Ex: When you run nginx, the kernel allocates memory to nginx.
- **File System Management**:
  - Manages file systems, including file creation, deletion, and modification.
  - Ex: Reading from nginx configuration files from disk and writing logs to disk.
- **Device Management**:
  - Talks to hardware through device drivers.
  - Ex: Managing hard disks, SSDs, NICs, GPUs, etc
- **Networking**:
  - Manages network communication, including network protocols and network interfaces.
  - Ex: Handling TCP/IP packets, managing network interfaces, etc.
- **Security**:
  - Enforces permissions, manages authentication and authorization.
  - Ex: Managing user permissions, managing access control, etc.
- **System Calls Interface**:
  - Allows user-space programs to request services from the kernel.
  - Ex: When you run nginx, nginx makes system calls to the kernel to request services.

## Core components of a Linux based Operating Systems

![Core linux OS component](Core%20linux%20OS%20component.png)

### Hardware: The Physical Foundation

- CPU (Central Processing Unit): The "brain" of the computer that performs calculations and executes instructions.
- RAM (Random Access Memory): Temporary memory. Used for temporary storage of data that the CPU needs to access quickly.
- Storage (Disk): Hard drives (HDD) or solid-state drives (SSD) where the operating system, applications, and your files are stored.
- Network Interfaces: Components that allow the computer to connect to a network.
- Peripherals: Devices like keyboards, mice, monitors, and printers.

### Linux Kernel: The Core of the Operating System

- Core component of the linux operating system.
- Manages processes, memory, file systems, devices, and networking.
- Implements system calls to allow user-space programs to request services.

### System Libraries: The Interface to the Kernel

- Provide precompiled code and APIs for applications to use system services.
- Includes standard libraries for I/O, networking, and cryptography.

### System Utilities: Core OS Tools

- Core tools provided by the OS to manage files, processes, and services.
- Enable system administration, monitoring, and configuration

### Shell: The Command-Line Interface

- Command-line interface for interacting with the OS.
- Acts as a bridge between the user and system utilities.
- Supports scripting, pipelines, and automation of tasks.

### User Applications: The Software You Use

- Run in user space, isolated from the kernel for security and stability.
- Include text editors, databases, web servers, and container runtimes.
- Interact with the system via system calls and libraries.

Analogy: Diagram shows how the whole company is structured from customer to factory.

<!-- ## Linux Kernel Architecture

![Linux Kernel Architecture](image.png)

- Process Management:
  - It is responsible for creating, scheduling, and terminating processes.
  - The scheduler determines which process gets to use the CPU at any given time, ensuring fair and efficient CPU utilization.
- Memory Management:
  - It manages the system's memory.
  - It handles the allocation and deallocation of memory to processes, implements virtual memory to give each process its own address space, and manages swapping between RAM and disk.
- Virtual File System (VFS):
  - The VFS provides a unified interface to various file systems.
  - This abstraction allows user applications to interact with different types of file systems (e.g., ext4, NTFS, NFS) in a consistent manner.
- Networking:
  - The kernel's networking stack is responsible for handling network communication.
  - It manages network protocols (like TCP/IP), network devices, and the routing of network packets.
- Device Drivers:
  - It facilitate communication between the kernel and the system's hardware devices.
  - They abstract the specifics of the hardware, presenting a common interface to the rest of the kernel.
- Inter-Process Communication (IPC):
  - It provides mechanisms for processes to communicate with each other.
  - This includes features like signals, pipes, and sockets.

Analogy: Diagram shows how the factory managers and machines are organized internally. -->

## Understanding the Terminal and Shell

### The Terminal

- A terminal provides a text-based interface to interact with the Shell.
- It allows users to input commands and view output.

### The Shell

- The shell is a command-line interpreter and scripting language.
- It processes user commands, executes them, and returns the output.
- Common shells include:
  - **sh** (Bourne Shell): The original Unix shell.
  - **Bash** (Bourne Again Shell): Default on many Linux distributions.
  - **Zsh** (Z Shell): Known for its features and customization. Default on macOS.

**When you enter a command:**

- Shell parses your syntax and expands variables, globs, wildcards.
- Shell checks if the command is a built-in command or an external binary in $PATH.
- Shell requests the Kernel to allocate resources and execute the process.

```bash
$ mkdir new_folder
# The flow is: Terminal → Shell → System Calls → Kernel → Hardware
```

### What is `root@linux:~#`?

- `root`: The username of the current user.
- `@`: Separator.
- `linux`: The hostname of the machine.
- `:`: Separator.
- `~`: Current working directory (home directory of the user).
- `#`: Prompt symbol indicating the user is logged in as root (superuser). For regular users, it would be `$`.

> for regular user, it will be like `user@linux:~$` where `$` indicates a non-root user.

## Information about the machine, hostname, kernel, and date.

#### To check the username

```bash
$ whoami
```

#### To check the hostname

```bash
$ hostname
```

#### To check the kernel details

```bash
# Print the kernel name
$ uname

# Print the  kernel release version
$ uname -r

# Print the kernel version
$ uname -v
```

#### To check the date and time

```bash
$ date
```

## Basic Linux Commands for daily usage

### Print working directory

```bash
# Print the current working directory
$ pwd
```

### Listing folder contents

```bash
# List files and directories in the current directory
$ ls

# List files and directories with detailed information
$ ls -l

# List all files, including hidden ones
$ ls -a

# List files with human-readable sizes
$ ls -lh
```

### Printing the contents of a file

```bash
# Display the contents of a file
$ cat filename.txt

# the machine's name, as stored on disk
$ cat /etc/hostname

# which Linux distribution and version
$ cat /etc/os-release
```

### Creating a directory

```bash
# Create a new directory
$ mkdir new_directory

# To create nested directories. -p means create parent directories if they do not exist
$ mkdir -p dir1/dir2/dir3
```

### Changing directory

```bash
# Change to a different directory
$ cd new_directory

# Change to the previous directory
$ cd ..

# Change to the home directory
$ cd ~
```

## Must know keyboard shortcuts in terminal

| Shortcut | Description                                     |
| -------- | ----------------------------------------------- |
| Ctrl + C | Kill the current process                        |
| Ctrl + L | Clear the terminal                              |
| Ctrl + A | Move to the beginning of the line               |
| Ctrl + E | Move to the end of the line                     |
| Ctrl + Z | Suspend the current process                     |
| Tab      | Auto-completion for file names and commands.    |
| Ctrl + D | Close the shell                                 |

## Run these when you enter the server for the first time

```bash
# check the username
$ whoami

# check the hostname
$ hostname

# check the kernel version
$ uname -r

# check the date and time
$ date
```
