# 🐧 Linux File System Hierarchy (FHS)

## 1. Introduction

The **Linux File System Hierarchy** defines how files and directories are organized in a Linux operating system.

Linux follows a hierarchical directory structure that starts from a single root directory `/`. All files, directories, mounted storage devices, and system resources are accessible through this directory tree.

Unlike Windows, which uses separate drive letters such as `C:\` and `D:\`, Linux organizes everything under a single root directory.

### Key Concepts

| Concept | Description |
|---|---|
| Root (`/`) | Starting point of the entire filesystem |
| Absolute Path | Complete path starting from `/` |
| Relative Path | Path specified relative to the current directory |
| Parent Directory | Directory containing another file or directory |
| Child Directory | Directory located inside another directory |
| Mount Point | Directory through which another filesystem is accessed |

**Example:**

```bash
/home/ubuntu/project/app.py
```

- `/` → Root directory
- `home` → Parent directory
- `ubuntu` → User directory
- `project` → Project directory
- `app.py` → File

---

## 2. Linux Directory Structure

Linux follows the **Filesystem Hierarchy Standard (FHS)**, which defines the purpose and organization of standard directories.

### Directory Tree

```text
/
├── bin       # Essential user commands
├── boot      # Bootloader and kernel files
├── dev       # Device files
├── etc       # System configuration files
├── home      # Regular users' home directories
├── lib       # Essential shared libraries
├── lib64     # 64-bit libraries (where applicable)
├── media     # Removable media mount points
├── mnt       # Temporary mount points
├── opt       # Optional third-party software
├── proc      # Process and kernel information
├── root      # Root user's home directory
├── run       # Runtime system data
├── sbin      # System administration commands
├── srv       # Data served by system services
├── sys       # Kernel and device information
├── tmp       # Temporary files
├── usr       # User applications and utilities
│   ├── bin
│   ├── lib
│   ├── local
│   ├── sbin
│   └── share
│
└── var       # Variable data
    ├── log
    ├── cache
    ├── lib
    ├── tmp
    └── spool
```

---

## 3. Important Linux Directories

### 3.1 `/etc` - System Configuration

Contains system-wide configuration files used by Linux services and applications.

| File | Purpose |
|---|---|
| `/etc/passwd` | User account information |
| `/etc/shadow` | Password hashes and password aging information |
| `/etc/group` | Group information |
| `/etc/hostname` | System hostname |
| `/etc/hosts` | Local hostname-to-IP mappings |
| `/etc/fstab` | Filesystem mount configuration |
| `/etc/ssh/sshd_config` | SSH server configuration |
| `/etc/sudoers` | Sudo permissions |
| `/etc/resolv.conf` | DNS resolver configuration |

**DevOps Applications:**
- Configure SSH access.
- Manage users and permissions.
- Configure DNS and networking.
- Maintain application and service configurations.

```bash
# List configuration files
ls -l /etc

# Display hostname
cat /etc/hostname
```

### 3.2 `/var` - Variable Data

Stores data that changes during system operation.

| Directory | Purpose |
|---|---|
| `/var/log` | System and application logs |
| `/var/cache` | Cached application data |
| `/var/lib` | Persistent application state |
| `/var/tmp` | Temporary files with longer retention |
| `/var/spool` | Queued data |

**DevOps Applications:**
- Troubleshoot application failures.
- Monitor system logs.
- Investigate deployment issues.
- Identify excessive log growth and disk usage.

```bash
# List log files
ls -lh /var/log

# Monitor system logs
sudo tail -f /var/log/syslog

# View system journal
sudo journalctl -f

# Check log directory size
sudo du -sh /var/log
```

### 3.3 `/home` - User Directories

Contains the home directories of regular users.

Example:

```text
/home/
├── ubuntu/
├── developer/
└── admin/
```

**DevOps Applications:**
- Store application source code.
- Maintain deployment scripts.
- Store user-specific SSH configurations.
- Manage development environments.

```bash
# Navigate to user directory
cd /home/ubuntu

# Display current location
pwd

# List all files including hidden files
ls -la
```

### 3.4 `/root` - Root User Directory

The home directory of the root user (superuser).

Unlike `/`, which represents the entire filesystem, `/root` is specifically the root user's personal directory.

```bash
# List root user's files
sudo ls -la /root
```

### 3.5 `/usr` - Applications and Utilities

Contains user applications, commands, libraries, and shared resources.

| Directory | Purpose |
|---|---|
| `/usr/bin` | Common executable commands |
| `/usr/sbin` | System administration commands |
| `/usr/lib` | Application libraries |
| `/usr/local` | Locally installed software |
| `/usr/share` | Architecture-independent shared data |

**DevOps Applications:**
- Understand executable locations.
- Manage installed software.
- Troubleshoot application dependencies.

```bash
# Locate executable commands
which python3
which docker

# Display executable search paths
echo $PATH
```

### 3.6 `/opt` - Optional Software

Used for installing optional or third-party software.

**DevOps Applications:**
- Install additional monitoring tools.
- Maintain third-party applications.
- Store optional software packages.

```bash
ls -la /opt
```

### 3.7 `/tmp` - Temporary Files

Stores temporary files created by users and applications.

**DevOps Applications:**
- Temporary deployment files.
- Build artifacts.
- Package extraction.
- Short-lived application data.

```bash
cd /tmp
ls -la
```

**Note:** Files in `/tmp` may be automatically deleted during system cleanup or reboot.

### 3.8 `/var/tmp` - Longer-Lived Temporary Files

Stores temporary files that are generally preserved across system reboots, unlike `/tmp`.

### 3.9 `/proc` - Process and Kernel Information

A virtual filesystem that provides information about running processes and the Linux kernel.

| File/Directory | Purpose |
|---|---|
| `/proc/cpuinfo` | CPU information |
| `/proc/meminfo` | Memory information |
| `/proc/uptime` | System uptime |
| `/proc/loadavg` | System load averages |
| `/proc/PID` | Information about a specific process |

**DevOps Applications:**
- Investigate CPU and memory information.
- Inspect running processes.
- Troubleshoot system performance.

```bash
cat /proc/cpuinfo
cat /proc/meminfo
cat /proc/uptime
```

### 3.10 `/sys` - Kernel and Hardware Information

A virtual filesystem that exposes kernel, hardware, and device information.

**DevOps Applications:**
- Inspect hardware devices.
- Investigate kernel device information.
- Troubleshoot device-related issues.

```bash
ls /sys
```

### 3.11 `/dev` - Device Files

Contains special files representing physical and virtual devices.

| File | Purpose |
|---|---|
| `/dev/null` | Discards written data |
| `/dev/zero` | Provides zero-valued bytes |
| `/dev/random` | Provides random data |
| `/dev/sda` | Example disk device |
| `/dev/tty` | Terminal device |

**DevOps Applications:**
- Understand storage devices.
- Investigate disk partitions.
- Work with device-related operations.

```bash
ls -l /dev
lsblk
```

### 3.12 `/boot` - Boot Files

Contains files required to boot the Linux operating system, including kernel images and bootloader-related files.

### 3.13 `/mnt` - Mount Point

Commonly used as a temporary mount point for filesystems.

### 3.14 `/media` - Removable Media

Commonly used as a mount point for removable storage devices.

### 3.15 `/run` - Runtime Data

Contains runtime data created since the system started, such as PID files and service-related information.

---

## 4. Most Important Directories for DevOps Engineers

| Directory | DevOps Use Case | Priority |
|---|---|---|
| `/etc` | System and service configuration | High |
| `/var/log` | Application and system log monitoring | High |
| `/home` | Source code and deployment scripts | High |
| `/usr/local` | Locally installed tools | Medium |
| `/opt` | Third-party applications | Medium |
| `/tmp` | Temporary build and deployment files | High |
| `/proc` | Process and resource monitoring | High |
| `/dev` | Storage and device management | Medium |
| `/sys` | Kernel and hardware information | Medium |
| `/boot` | Boot and kernel troubleshooting | Low |
| `/var/lib` | Persistent application and service data | High |
| `/run` | Runtime service information | Medium |

---

## 5. Practical Linux Commands for DevOps

### 5.1 Filesystem Navigation

```bash
# Display current directory
pwd

# List files and directories
ls -l

# Display hidden files
ls -la

# Navigate to root
cd /

# Navigate to home directory
cd ~

# Display directory structure
tree /
```

### 5.2 Disk and Storage Monitoring

```bash
# Display filesystem disk usage
df -h

# Display filesystem types
df -Th

# Display block devices
lsblk

# Check directory size
du -sh /var/log

# Display mounted filesystems
findmnt
```

### 5.3 File and Directory Management

```bash
# Create a directory
mkdir project

# Create an empty file
touch app.log

# Copy a file
cp app.log backup.log

# Move or rename a file
mv app.log application.log

# Search for configuration files
find /etc -name "*.conf"

# Identify file type
file /etc/passwd
```

### 5.4 Log Monitoring

```bash
# Display the last 50 log lines
sudo tail -n 50 /var/log/syslog

# Continuously monitor logs
sudo tail -f /var/log/syslog

# Search for errors in logs
sudo grep -i "error" /var/log/syslog

# View recent system journal entries
sudo journalctl -xe
```

---

## 6. Real-World DevOps Scenarios

| Scenario | Where to Investigate | Useful Commands |
|---|---|---|
| Application configuration issue | `/etc` | `cat`, `grep` |
| Application failure | `/var/log` | `tail`, `journalctl` |
| SSH connection failure | `/etc/ssh` | `systemctl`, `journalctl` |
| DNS resolution issue | `/etc/resolv.conf` | `cat`, `getent` |
| Disk space running out | Filesystem and `/var` | `df -h`, `du -sh` |
| High memory usage | `/proc` | `free -h`, `cat /proc/meminfo` |
| CPU investigation | `/proc` | `top`, `cat /proc/cpuinfo` |
| Running process investigation | `/proc` | `ps`, `top` |
| Storage device issue | `/dev` | `lsblk`, `findmnt` |
| Software installation issue | `/usr`, `/opt` | `which`, `find` |

---

## 7. Hands-on Practice (Ubuntu EC2)

Practice these commands on your Ubuntu EC2 instance.

### Task 1: Explore the Root Directory

```bash
cd /
ls -la
```

### Task 2: Explore System Configuration

```bash
cd /etc
ls
cat hostname
```

### Task 3: Explore System Logs

```bash
cd /var/log
ls -lh
sudo journalctl -n 20
```

### Task 4: Check Disk and Memory Usage

```bash
df -h
free -h
```

### Task 5: Explore Process Information

```bash
cat /proc/uptime
cat /proc/meminfo
ps aux
```

### Task 6: Check Storage Devices

```bash
lsblk
findmnt
```

### Task 7: Create a Practice Directory

```bash
mkdir -p ~/linux-practice/logs
cd ~/linux-practice
touch logs/application.log
ls -R
```

---

## 8. Quick Revision

| Directory | Remember |
|---|---|
| `/` | Root of the filesystem |
| `/etc` | Configuration |
| `/var/log` | Logs |
| `/var/lib` | Application state |
| `/home` | Regular user data |
| `/root` | Root user home |
| `/usr` | Applications and utilities |
| `/opt` | Optional software |
| `/tmp` | Temporary files |
| `/proc` | Process and kernel information |
| `/sys` | Hardware and kernel information |
| `/dev` | Device files |
| `/boot` | Bootloader and kernel files |
| `/mnt` | Mount point |
| `/run` | Runtime data |

### Key Takeaways for DevOps

- **Configuration:** `/etc`
- **Logs:** `/var/log`
- **Application Data:** `/var/lib`
- **Processes:** `/proc`
- **Storage:** `/dev`
- **Disk Monitoring:** `df -h` and `du -sh`

Understanding the Linux filesystem hierarchy is essential for managing servers, troubleshooting application failures, monitoring resources, and working with cloud infrastructure.

---

**End of Notes** 🐧
