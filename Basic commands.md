# 🐧 Linux Basic Commands

## 1. Introduction

Linux commands are instructions entered into the terminal to interact with the operating system.

They help users navigate directories, manage files, monitor system resources, download files, and perform administrative tasks.

Linux commands generally follow this syntax:

```bash
command [options] [arguments]
```

**Example:**

```bash
ls -la /home/ubuntu
```

- `ls` → Command
- `-la` → Options
- `/home/ubuntu` → Argument

---

# 2. Directory Navigation Commands

These commands help users navigate the Linux filesystem and identify their current location.

### 2.1 `pwd` - Print Working Directory

**Purpose:** Displays the absolute path of the current working directory.

**Syntax:**

```bash
pwd
```

**Example:**

```bash
pwd
```

**Output:**

```text
/home/ubuntu
```

**Use Case:** Identify your current location before executing filesystem operations.

### 2.2 `ls` - List Directory Contents

**Purpose:** Displays files and directories in the current or specified directory.

**Syntax:**

```bash
ls [options] [directory]
```

**Examples:**

```bash
# List files and directories
ls

# Display detailed information
ls -l

# Display hidden files
ls -a

# Display detailed information including hidden files
ls -la

# Display contents of a specific directory
ls /home/ubuntu
```

**Important Options:**

| Option | Purpose |
|---|---|
| `-l` | Long listing format |
| `-a` | Display hidden files |
| `-h` | Human-readable sizes (with `-l`) |
| `-R` | List directories recursively |
| `-t` | Sort by modification time |

### 2.3 `cd` - Change Directory

**Purpose:** Navigates between directories.

**Syntax:**

```bash
cd [directory_path]
```

**Examples:**

```bash
# Navigate to a directory
cd Documents

# Navigate using an absolute path
cd /home/ubuntu/Documents

# Navigate to the parent directory
cd ..

# Navigate to the root directory
cd /

# Navigate to the user's home directory
cd ~

# Navigate to the previous directory
cd -
```

**Important Shortcuts:**

| Command | Purpose |
|---|---|
| `cd /` | Root directory |
| `cd ~` | Home directory |
| `cd ..` | Parent directory |
| `cd -` | Previous directory |

---

# 3. Directory Management Commands

These commands are used to create, remove, and organize directories.

### 3.1 `mkdir` - Make Directory

**Purpose:** Creates new directories.

**Syntax:**

```bash
mkdir [options] directory_name
```

**Examples:**

```bash
# Create a directory
mkdir project

# Create multiple directories
mkdir dev test production

# Create nested directories
mkdir -p project/app/logs

# Create a directory with a specific path
mkdir /home/ubuntu/backup
```

**Important Option:**

| Option | Purpose |
|---|---|
| `-p` | Creates parent directories if they do not exist |

### 3.2 `rmdir` - Remove Directory

**Purpose:** Removes empty directories.

**Syntax:**

```bash
rmdir directory_name
```

**Examples:**

```bash
# Remove an empty directory
rmdir project

# Remove nested empty directories
rmdir -p project/app/logs
```

**Important:** `rmdir` only removes empty directories. It does not remove directories containing files.

### 3.3 `rm` - Remove Files and Directories

**Purpose:** Deletes files and directories.

**Syntax:**

```bash
rm [options] file_name
```

**Examples:**

```bash
# Delete a file
rm file.txt

# Delete multiple files
rm file1.txt file2.txt

# Delete a directory and its contents
rm -r project

# Forcefully delete without confirmation
rm -f file.txt

# Forcefully remove a directory and its contents
rm -rf project
```

**Important Options:**

| Option | Purpose |
|---|---|
| `-r` | Recursively remove directories |
| `-f` | Force removal without prompting |
| `-i` | Ask for confirmation before removal |

**Warning:** `rm` permanently removes files from the filesystem namespace. Be especially careful with `rm -rf` and always verify the target path before executing it.

---

# 4. File Management Commands

These commands help create, copy, move, rename, and inspect files.

### 4.1 `touch` - Create Empty Files

**Purpose:** Creates an empty file if it does not exist. If the file already exists, it updates its timestamps by default.

**Syntax:**

```bash
touch file_name
```

**Examples:**

```bash
# Create an empty file
touch file.txt

# Create multiple files
touch file1.txt file2.txt file3.txt

# Create a log file
touch application.log
```

### 4.2 `cp` - Copy Files and Directories

**Purpose:** Copies files or directories from one location to another.

**Syntax:**

```bash
cp [options] source destination
```

**Examples:**

```bash
# Copy a file
cp file.txt backup.txt

# Copy a file into another directory
cp file.txt /home/ubuntu/backup/

# Copy multiple files
cp file1.txt file2.txt /home/ubuntu/backup/

# Copy a directory recursively
cp -r project backup_project/

# Preserve file permissions and timestamps
cp -p file.txt backup.txt
```

**Important Options:**

| Option | Purpose |
|---|---|
| `-r` | Copy directories recursively |
| `-p` | Preserve file attributes |
| `-i` | Prompt before overwriting |
| `-v` | Display copied files |

### 4.3 `mv` - Move and Rename Files

**Purpose:** Moves files and directories or renames them.

**Syntax:**

```bash
mv [options] source destination
```

**Examples:**

```bash
# Rename a file
mv old.txt new.txt

# Move a file into another directory
mv file.txt /home/ubuntu/backup/

# Rename a directory
mv old_project new_project

# Move multiple files into a directory
mv file1.txt file2.txt backup/
```

**Important Options:**

| Option | Purpose |
|---|---|
| `-i` | Prompt before overwriting |
| `-v` | Display moved files |
| `-n` | Do not overwrite existing files |

### 4.4 `cat` - Display File Contents

**Purpose:** Displays file contents in the terminal. It can also concatenate multiple files.

**Syntax:**

```bash
cat [options] file_name
```

**Examples:**

```bash
# Display file contents
cat file.txt

# Display multiple files
cat file1.txt file2.txt

# Display contents with line numbers
cat -n file.txt

# Combine files into another file
cat file1.txt file2.txt > combined.txt
```

**Note:** For large files, use `less` instead of `cat` to navigate through the contents.

### 4.5 `nano` - Nano Text Editor

**Purpose:** Opens a simple terminal-based text editor to create and modify files.

**Syntax:**

```bash
nano file_name
```

**Example:**

```bash
nano file.txt
```

**Useful Shortcuts:**

| Shortcut | Purpose |
|---|---|
| `Ctrl + O` | Save the file |
| `Ctrl + X` | Exit Nano |
| `Ctrl + W` | Search text |
| `Ctrl + K` | Cut a line |
| `Ctrl + U` | Paste a line |

### 4.6 `vi` / `vim` - Text Editors

**Purpose:** Opens a terminal-based text editor used to create and modify files.

**Syntax:**

```bash
vi file_name
```

Or:

```bash
vim file_name
```

**Example:**

```bash
vim application.conf
```

**Important Vim Commands:**

| Command | Purpose |
|---|---|
| `i` | Enter insert mode |
| `Esc` | Return to normal mode |
| `:w` | Save the file |
| `:q` | Quit |
| `:wq` | Save and quit |
| `:q!` | Quit without saving |
| `dd` | Delete a line |
| `yy` | Copy a line |
| `p` | Paste copied content |

---

# 5. Text and Output Commands

These commands are useful for displaying text, printing messages, and understanding command documentation.

### 5.1 `echo` - Display Text

**Purpose:** Prints text or variable values to standard output.

**Syntax:**

```bash
echo [options] [text]
```

**Examples:**

```bash
# Display a message
echo "Hello DevOps Engineer"

# Display a variable
echo $HOME

# Display the PATH variable
echo $PATH

# Write text into a file (overwrite)
echo "Linux Basics" > notes.txt

# Append text to an existing file
echo "DevOps Learning" >> notes.txt
```

**Important Operators:**

| Operator | Purpose |
|---|---|
| `>` | Redirect output and overwrite the file |
| `>>` | Append output to the file |

### 5.2 `clear` - Clear Terminal Screen

**Purpose:** Clears the visible terminal screen.

**Syntax:**

```bash
clear
```

**Example:**

```bash
clear
```

### 5.3 `man` - Manual Pages

**Purpose:** Displays detailed documentation for Linux commands and utilities.

**Syntax:**

```bash
man command_name
```

**Examples:**

```bash
# Open the ls manual
man ls

# Open the mkdir manual
man mkdir

# Open the cp manual
man cp
```

**Useful Navigation:**

| Key | Purpose |
|---|---|
| `Space` | Next page |
| `b` | Previous page |
| `/keyword` | Search for a keyword |
| `n` | Next search result |
| `q` | Exit manual |

---

# 6. System Information Commands

These commands provide information about the operating system, logged-in user, and available system resources.

### 6.1 `uname` - System Information

**Purpose:** Displays information about the operating system kernel and hardware platform.

**Syntax:**

```bash
uname [options]
```

**Examples:**

```bash
# Display kernel name
uname

# Display all available system information
uname -a

# Display kernel release
uname -r

# Display machine architecture
uname -m
```

### 6.2 `whoami` - Current Username

**Purpose:** Displays the username of the effective user running the command.

**Syntax:**

```bash
whoami
```

**Example:**

```bash
whoami
```

**Output:**

```text
ubuntu
```

### 6.3 `whereis` - Locate Command Files

**Purpose:** Locates the binary, source files, and manual pages associated with a command.

**Syntax:**

```bash
whereis command_name
```

**Examples:**

```bash
whereis ls
whereis python3
whereis docker
```

### 6.4 `ps` - Process Status

**Purpose:** Displays information about currently running processes.

**Syntax:**

```bash
ps [options]
```

**Examples:**

```bash
# Display processes associated with the current terminal
ps

# Display processes for all users
ps aux

# Display processes in full format
ps -ef

# Search for a particular process
ps aux | grep nginx
```

**Important Options:**

| Option | Purpose |
|---|---|
| `a` | Show processes associated with terminals |
| `u` | Display user-oriented details |
| `x` | Include processes without a controlling terminal |
| `-e` | Select all processes |
| `-f` | Full-format listing |

---

# 7. Process and Resource Monitoring Commands

These commands are particularly useful when monitoring Linux servers and troubleshooting performance issues.

### 7.1 `top` - Real-Time Process Monitoring

**Purpose:** Displays real-time system information, including CPU usage, memory usage, and running processes.

**Syntax:**

```bash
top
```

**Example:**

```bash
top
```

**Useful Shortcuts:**

| Key | Purpose |
|---|---|
| `q` | Quit |
| `P` | Sort by CPU usage |
| `M` | Sort by memory usage |
| `k` | Send a signal to a process |

### 7.2 `df` - Disk Free Space

**Purpose:** Displays available and used disk space across mounted filesystems.

**Syntax:**

```bash
df [options] [filesystem]
```

**Examples:**

```bash
# Display disk usage
df -h

# Display filesystem types
df -Th

# Display inode usage
df -i
```

**Important Options:**

| Option | Purpose |
|---|---|
| `-h` | Human-readable output |
| `-T` | Display filesystem type |
| `-i` | Display inode usage |

### 7.3 `du` - Disk Usage

**Purpose:** Estimates the disk space used by files and directories.

**Syntax:**

```bash
du [options] [directory]
```

**Examples:**

```bash
# Display directory size
du -sh /var/log

# Display sizes of subdirectories
du -h --max-depth=1 /var

# Display individual file and directory sizes
du -ah /home/ubuntu
```

**Important Options:**

| Option | Purpose |
|---|---|
| `-h` | Human-readable sizes |
| `-s` | Display summary |
| `-a` | Include files |
| `--max-depth=1` | Display one directory level |

**Difference between `df` and `du`:**

| `df` | `du` |
|---|---|
| Displays filesystem space usage | Estimates file and directory space usage |
| Checks available disk space | Identifies which directories consume space |
| Useful for server disk monitoring | Useful for investigating large directories |

---

# 8. File Search and Download Commands

These commands help locate files and download resources from external sources.

### 8.1 `locate` - Search for Files

**Purpose:** Searches for files and directories using a prebuilt database.

**Syntax:**

```bash
locate [options] file_name
```

**Examples:**

```bash
# Search for a file
locate file.txt

# Search for files containing a specific name
locate "*.conf"

# Search for a specific configuration file
locate nginx.conf
```

**Important:** `locate` depends on an indexed database. On Ubuntu, the database can be updated using:

```bash
sudo updatedb
```

The `locate` utility may need to be installed separately.

### 8.2 `wget` - Download Files

**Purpose:** Downloads files from web servers using HTTP, HTTPS, or FTP.

**Syntax:**

```bash
wget [options] URL
```

**Examples:**

```bash
# Download a file
wget https://example.com/file.zip

# Download and save with a different filename
wget -O application.zip https://example.com/file.zip

# Download in the background
wget -b https://example.com/file.zip

# Resume an interrupted download
wget -c https://example.com/file.zip
```

**Important Options:**

| Option | Purpose |
|---|---|
| `-O` | Specify output filename |
| `-b` | Download in background |
| `-c` | Continue an interrupted download |
| `-q` | Quiet mode |

---

# 9. Command Aliases

### 9.1 `alias` - Create Command Shortcuts

**Purpose:** Creates shortcuts for longer commands or command sequences.

**Syntax:**

```bash
alias shortcut='command'
```

**Examples:**

```bash
# Create a shortcut for listing files
alias ll='ls -la'

# Create a shortcut for clearing the terminal
alias c='clear'

# Create a shortcut for displaying file contents
alias ccat='cat'
```

**Display Existing Aliases:**

```bash
alias
```

**Remove an Alias:**

```bash
unalias ll
```

**Important:** Aliases normally exist only in the current shell session unless added to a shell configuration file such as `~/.bashrc`.

---

# 10. Quick Command Reference

| Category | Command | Purpose |
|---|---|---|
| Navigation | `pwd` | Display current directory |
| Navigation | `ls` | List files and directories |
| Navigation | `cd` | Change directory |
| Directory Management | `mkdir` | Create directories |
| Directory Management | `rmdir` | Remove empty directories |
| File Management | `touch` | Create files or update timestamps |
| File Management | `rm` | Remove files and directories |
| File Management | `cp` | Copy files and directories |
| File Management | `mv` | Move or rename files |
| File Management | `cat` | Display file contents |
| File Editing | `nano` | Edit files using Nano |
| File Editing | `vi` / `vim` | Edit files using Vim |
| Text Output | `echo` | Print text or variables |
| Text Output | `clear` | Clear terminal screen |
| Documentation | `man` | Display command manuals |
| System Information | `uname` | Display kernel information |
| System Information | `whoami` | Display current username |
| System Information | `whereis` | Locate command files |
| Process Management | `ps` | Display running processes |
| Monitoring | `top` | Monitor system resources |
| Storage | `df` | Display filesystem disk usage |
| Storage | `du` | Display file and directory usage |
| Search | `locate` | Search indexed files |
| Download | `wget` | Download files |
| Shortcuts | `alias` | Create command shortcuts |

---


---

**End of Notes** 🐧
