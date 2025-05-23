# User Guide

This page provides comprehensive instructions for using the Multi-User Communicating Terminal Emulator effectively.

## Getting Started

### Launching the Application

Start the terminal emulator from your build directory:

```bash
./terminal
```

Or if installed system-wide:

```bash
terminal
```

### Understanding the Interface

The application window consists of three main areas:

1. **Console Area** (top): Displays command output and allows command input
2. **Message Area** (bottom): Shows inter-terminal communication messages
3. **Control Panel**: Contains the "New Terminal" button (parent terminals only)

## Basic Terminal Operations

### Command Execution

Type any standard shell command and press **Enter** to execute:

```bash
ls -la
pwd
whoami
date
echo "Hello World"
```

### Navigation Controls

| Key | Action |
|-----|--------|
| **Enter** | Execute current command |
| **↑ (Up Arrow)** | Navigate to previous command in history |
| **↓ (Down Arrow)** | Navigate to next command in history |
| **Backspace** | Delete character before cursor |
| **Ctrl+C** | Interrupt current input (clears line) |

### Command History

The terminal maintains a history of the last 50 commands:

- Use **↑** and **↓** arrow keys to navigate through history
- View complete history with the `history` command
- History is maintained per terminal instance

```bash
# View command history
history
```

## Built-in Commands

The terminal provides several built-in commands that are handled internally:

### `cd` - Change Directory

```bash
# Change to home directory
cd

# Change to specific directory
cd /path/to/directory

# Change to parent directory
cd ..

# Change to previous directory
cd -
```

### `clear` - Clear Console

```bash
# Clear the console area
clear
```

### `history` - View Command History

```bash
# Display all previous commands
history
```

### `process` - Display Process Information

```bash
# Show current process details
process
```

## I/O Redirection

The terminal supports standard I/O redirection operators:

### Output Redirection

```bash
# Redirect stdout to file (overwrite)
ls -la > file_list.txt

# Redirect stdout to file (append)
echo "New line" >> file_list.txt

# Redirect stderr to file
ls /nonexistent 2> error.log
```

### Input Redirection

```bash
# Read input from file
sort < unsorted_file.txt

# Combine input and output redirection
sort < input.txt > sorted_output.txt
```

### Examples

```bash
# Create a file with directory listing
ls -la > directory_contents.txt

# Append date to existing file
date >> directory_contents.txt

# Count lines in a file
wc -l < directory_contents.txt

# Save error messages
find /root -name "*.txt" 2> search_errors.log
```

## Multi-Terminal Operations

### Creating Child Terminals

1. Click the **"New Terminal"** button in the parent terminal
2. A new terminal window will open as a child process
3. Child terminals have the same functionality but cannot spawn additional terminals

### Terminal Hierarchy

- **Parent Terminal**: The initial terminal that can create child terminals
- **Child Terminals**: Spawned from the parent, cannot create additional terminals
- Each terminal operates independently with its own command history

### Identifying Terminal Type

- **Parent terminals** display a "New Terminal" button
- **Child terminals** do not have this button
- Use the `process` command to see process information

## Inter-Terminal Communication

### Sending Messages

Use the `@message` command to send messages between all terminal instances:

```bash
@message Your message text here
```

### Message Examples

```bash
# Simple message
@message Hello from terminal 1!

# Status update
@message Task completed successfully

# Coordination message
@message Ready for next phase
```

### Message Display

- Messages appear in the **Message Area** of all terminal instances
- Format: `[Timestamp] Message content`
- Messages are displayed in real-time across all terminals

### Message Limitations

- Messages are text-only
- No private messaging between specific terminals
- Messages are broadcast to all active terminal instances

## Working with Files and Directories

### File Operations

```bash
# List files
ls
ls -la
ls /path/to/directory

# View file contents
cat filename.txt
less filename.txt
head -10 filename.txt
tail -5 filename.txt

# File manipulation
cp source.txt destination.txt
mv oldname.txt newname.txt
rm unwanted_file.txt
```

### Directory Operations

```bash
# Create directories
mkdir new_directory
mkdir -p path/to/nested/directory

# Remove directories
rmdir empty_directory
rm -rf directory_with_contents

# Navigate directories
cd /home/username
cd ~/Documents
cd ../..
```

### File Permissions

```bash
# Change permissions
chmod 755 script.sh
chmod +x executable_file

# View permissions
ls -la filename
```

## Process Management

### Running Background Processes

```bash
# Run command in background (note: output may interfere with terminal)
long_running_command &

# Combine with output redirection
long_process > output.log 2>&1 &
```

### Process Information

```bash
# View running processes
ps aux
ps -ef

# View process tree
pstree

# Monitor system processes
top
htop  # if available
```

## Advanced Usage Tips

### Command Chaining

```bash
# Sequential execution
command1; command2; command3

# Conditional execution
command1 && command2  # Run command2 only if command1 succeeds
command1 || command2  # Run command2 only if command1 fails
```

### Working with Text

```bash
# Search in files
grep "pattern" filename.txt
grep -r "pattern" directory/

# Text processing
sort filename.txt
uniq filename.txt
cut -d',' -f1 data.csv
```

### System Information

```bash
# System details
uname -a
whoami
id
date
uptime

# Disk usage
df -h
du -sh directory/

# Memory usage
free -h
```

## Best Practices

### 1. Command Organization

- Use descriptive commands and filenames
- Organize files in logical directory structures
- Use command history to avoid retyping complex commands

### 2. Inter-Terminal Communication

- Use clear, descriptive messages
- Include context in messages when coordinating tasks
- Remember messages are visible to all terminals

### 3. File Management

- Use output redirection to save important command results
- Be cautious with destructive commands (`rm`, `mv`)
- Test commands on sample data first

### 4. Process Management

- Monitor long-running processes
- Use appropriate working directories
- Clean up temporary files regularly

## Troubleshooting Common Issues

### Commands Not Working

**Issue**: Command not found or not executing
**Solutions**:
- Check command spelling
- Verify command is available: `which command_name`
- Check if it's a built-in command vs. system command

### File Permission Errors

**Issue**: Permission denied errors
**Solutions**:
- Check file permissions: `ls -la filename`
- Modify permissions if needed: `chmod +r filename`
- Ensure you're in the correct directory

### Inter-Terminal Messages Not Appearing

**Issue**: Messages not showing in other terminals
**Solutions**:
- Verify message format: `@message your text`
- Check that other terminals are still running
- Restart terminals if communication appears broken

### History Not Working

**Issue**: Arrow keys not navigating history
**Solutions**:
- Ensure you're using arrow keys, not other navigation keys
- Check if history has any commands: `history`
- Try executing a few commands first to populate history

## Keyboard Shortcuts Reference

| Shortcut | Action |
|----------|--------|
| **Enter** | Execute command |
| **↑** | Previous command |
| **↓** | Next command |
| **Backspace** | Delete character |
| **Ctrl+C** | Clear current line |
| **Ctrl+L** | Alternative to `clear` (if supported) |

---

## Navigation

- Home
- Building and Installation
- User Guide ← You are here
- Developer Documentation
- API Reference
- Troubleshooting