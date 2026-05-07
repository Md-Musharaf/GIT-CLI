# Command Line Interface (CLI)

Linux provides a command-line environment where users can interact directly with the operating system using commands. Compared to graphical interfaces, command-line operations are faster, more flexible, and easier to automate.

---

# 1. File and Directory Management

Linux provides several commands for creating, reading, updating, deleting, and moving files and folders.

---

## 1.1 Creating Files and Folders

### Create a File

```bash
touch file.txt
```

### Create a Directory

```bash
mkdir myfolder
```

### Create Nested Directories

```bash
mkdir -p project/src/components
```

---

## 1.2 Reading Files

### Display File Contents

```bash
cat file.txt
```

### View Large Files

```bash
less file.txt
```

### Display First Few Lines

```bash
head file.txt
```

### Display Last Few Lines

```bash
tail file.txt
```

---

## 1.3 Updating Files

### Append Text to File

```bash
echo "Hello Linux" >> file.txt
```

### Edit File Using Nano Editor

```bash
nano file.txt
```

---

## 1.4 Deleting Files and Folders

### Delete File

```bash
rm file.txt
```

### Delete Empty Folder

```bash
rmdir myfolder
```

### Delete Folder Recursively

```bash
rm -r myfolder
```

---

## 1.5 Moving and Renaming Files

### Move File

```bash
mv file.txt Documents/
```

### Rename File

```bash
mv old.txt new.txt
```

---

# 2. Checking Disk Status

Linux provides utilities to monitor storage and disk usage.

---

## 2.1 Display Disk Usage

```bash
df -h
```

### Explanation

- `df` → Displays filesystem disk usage
- `-h` → Human-readable format

---

## 2.2 Check Directory Size

```bash
du -sh Downloads/
```

### Explanation

- `du` → Disk usage
- `-s` → Summary
- `-h` → Human-readable size

---

# 3. Process Management

Processes are running programs in Linux. The operating system provides commands to monitor and control them.

---

## 3.1 View Running Processes

```bash
ps aux
```

### Explanation

- `a` → All users
- `u` → User-oriented format
- `x` → Background processes

---

## 3.2 Extract Process IDs Using Pipes

```bash
ps aux | grep python | awk '{print $2}'
```

### Explanation

- `ps aux` → List all processes
- `grep python` → Filter Python processes
- `awk '{print $2}'` → Extract PID column

---

## 3.3 Kill a Process

```bash
kill PID
```

Example:

```bash
kill 2456
```

---

## 3.4 Using xargs with kill

```bash
ps aux | grep python | awk '{print $2}' | xargs kill
```

This command kills all Python processes returned by the pipeline.

---

# 4. Getting the Most Senior Parent Process

Linux processes are organized in a hierarchy.

### Display All Processes

```bash
ps -ef
```

### Find Parent Process ID

```bash
ps -o ppid= -p PID
```

Example:

```bash
ps -o ppid= -p 1234
```

The top-most parent process is usually `systemd` or `init`.

---

# 5. File Permissions and Ownership

Linux uses permissions to control access to files and directories.

---

## 5.1 View File Permissions

```bash
ls -l
```

Example Output:

```bash
-rwxr-xr-- 1 user user 1200 file.txt
```

---

## 5.2 Understanding Numerical Permissions

| Permission | Value |
|------------|-------|
| Read (r)  | 4 |
| Write (w) | 2 |
| Execute (x) | 1 |

---

## 5.3 chmod Command

### Example

```bash
chmod 755 script.sh
```

### Breakdown of 755

| User Type | Permission | Value |
|-----------|------------|------|
| Owner | rwx | 7 |
| Group | r-x | 5 |
| Others | r-x | 5 |

---

## 5.4 chown Command

### Change Ownership

```bash
chown username file.txt
```

Example:

```bash
chown musharaf file.txt
```

---

# 6. Text Processing Commands

Linux provides powerful tools for searching and manipulating text.

---

## 6.1 Extract Last X Lines

```bash
tail -n 10 file.txt
```

---

## 6.2 Count Occurrences of a Word

```bash
grep -o "Linux" file.txt | wc -l
```

### Explanation

- `grep -o` → Prints matching words
- `wc -l` → Counts lines

---

## 6.3 Find a Particular Word

```bash
grep "error" logfile.txt
```

---

# 7. Basics of sed and awk


## 7.1 sed Command

`sed` is a stream editor used for text transformations.

### Replace Word

```bash
sed 's/old/new/g' file.txt
```

### Delete Specific Line

```bash
sed '3d' file.txt
```

---

## 7.2 awk Command

`awk` is used for pattern scanning and data extraction.

### Print First Column

```bash
awk '{print $1}' data.txt
```

### Print Multiple Columns

```bash
awk '{print $1, $3}' data.txt
```

---

# 8. Absolute vs Relative Paths

## 8.1 Absolute Path

An absolute path starts from the root directory `/`.

### Example

```bash
/home/musharaf/Documents/file.txt
```

---

## 8.2 Relative Path

A relative path starts from the current working directory.

### Example

```bash
Documents/file.txt
```

---

# 9. Practicing Path Navigation

## Print Current Directory

```bash
pwd
```

---

## Move to Parent Directory

```bash
cd ..
```

---

## Move to Home Directory

```bash
cd ~
```

---

# 10. Using the find Command

The `find` command searches for files and directories.

---

## Find File by Name

```bash
find . -name "file.txt"
```

---

## Find Python Files

```bash
find . -name "*.py"
```

---

# 11. Commonly Used ls Flags

## Basic ls Command

```bash
ls
```

---

## View Hidden Files

```bash
ls -a
```

---

## Sort by Time

```bash
ls -t
```

---

## Reverse Sorting

```bash
ls -r
```

---

## Human Readable File Sizes

```bash
ls -h
```

---

## Combining Multiple Flags

```bash
ls -altrh
```

### Explanation

- `a` → Hidden files
- `l` → Long format
- `t` → Sort by modification time
- `r` → Reverse order
- `h` → Human-readable sizes

---

# 12. Terminal Control Codes

Terminal shortcuts improve productivity.

| Shortcut | Function |
|----------|----------|
| Ctrl + C | Terminate running process |
| Ctrl + Z | Suspend running process |
| Ctrl + D | Logout / End input |
| Ctrl + L | Clear terminal |
| Ctrl + A | Move cursor to line start |
| Ctrl + E | Move cursor to line end |

---

# 13. Difference Between Ctrl + C and Ctrl + Z

| Ctrl + C | Ctrl + Z |
|----------|----------|
| Terminates process | Suspends process |
| Stops execution completely | Sends process to background |
| Cannot resume | Can resume using `fg` |

### Resume Suspended Process

```bash
fg
```

---

# 14. Reverse Search Using Ctrl + R

`Ctrl + R` searches command history in reverse order.

### Usage

Press:

```bash
Ctrl + R
```

Then type part of the command:

```bash
git
```

The terminal automatically searches previous Git commands.

---

# 15. Tab Autocompletion

Linux terminals support command and file autocompletion using the `Tab` key.

### Example

Typing:

```bash
cd Doc
```

Then pressing `Tab` completes:

```bash
cd Documents/
```

This feature reduces typing effort and minimizes mistakes.

---

# 16. Navigating Command History

Arrow keys can be used to navigate previously executed commands.

| Key | Action |
|-----|--------|
| ↑ Up Arrow | Previous command |
| ↓ Down Arrow | Next command |

### Display Full History

```bash
history
```

---