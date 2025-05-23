# Troubleshooting

This page covers common issues and their solutions when using the Multi-User Communicating Terminal Emulator.

## Table of Contents

- Build Issues
- Runtime Issues
- GUI Issues
- Inter-Terminal Communication Issues
- Command Execution Issues
- Performance Issues
- Platform-Specific Issues

---

## Build Issues

### GTK+ Headers Not Found

**Symptom**: 
```bash
fatal error: gtk/gtk.h: No such file or directory
```

**Cause**: GTK+ development libraries are not installed.

**Solution**:
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install libgtk-3-dev

# Fedora/RHEL/CentOS
sudo dnf install gtk3-devel

# Arch Linux
sudo pacman -S gtk3
```

**Verification**: Check if `pkg-config` can find GTK+:
```bash
pkg-config --cflags gtk+-3.0
```

---

### Compiler Errors with Threading

**Symptom**:
```bash
undefined reference to `pthread_create'
undefined reference to `pthread_join'
```

**Cause**: Missing pthread linking flags in the Makefile.

**Solution**: Ensure the Makefile includes `-pthread` in `LDFLAGS`:
```makefile
LDFLAGS = `pkg-config --libs gtk+-3.0` -lm -lrt -pthread
```

**Verification**: Check if threading functions are available:
```bash
nm terminal | grep pthread
```

---

### Shared Memory Errors During Build

**Symptom**:
```bash
undefined reference to `shm_open'
undefined reference to `shm_unlink'
```

**Cause**: Missing real-time library linking.

**Solution**: Ensure `-lrt` is included in Makefile `LDFLAGS`.

**Current Configuration**:
```makefile
LDFLAGS = `pkg-config --libs gtk+-3.0` -lm -lrt -pthread
```

---

## Runtime Issues

### Shared Memory Initialization Fails

**Symptom**:
```bash
shm_open error: Permission denied
```

**Cause**: Insufficient permissions or shm not mounted.

**Solutions**:

1. **Check shm mount**:
   ```bash
   df -h /dev/shm
   ```

2. **Verify permissions**:
   ```bash
   ls -la /dev/shm/
   ```

3. **Run with different permissions** (if needed):
   ```bash
   sudo ./terminal
   ```

4. **Clean up existing shared memory** from previous runs:
   ```bash
   ls /dev/shm/shared_buffer*
   sudo rm /dev/shm/shared_buffer*
   ```

**Related Code**: `init_shared_memory()` in model.c

---

### Application Crashes on Startup

**Symptom**: Segmentation fault or immediate crash.

**Debugging Steps**:

1. **Run with debugger**:
   ```bash
   gdb ./terminal
   (gdb) run
   (gdb) bt  # when it crashes
   ```

2. **Check for missing files**:
   ```bash
   ls -la gui.glade
   ```

3. **Verify GTK+ version**:
   ```bash
   pkg-config --modversion gtk+-3.0
   ```

**Common Causes**:
- Missing gui.glade file
- Corrupted GTK+ installation
- Missing environment variables

**Solution**: Ensure gui.glade is in the same directory as the executable.

---

### Child Terminals Not Starting

**Symptom**: Clicking "New Terminal" does nothing or shows error.

**Debugging**:

1. **Check if parent terminal**:
   - Only parent terminals (not child terminals) should have the "New Terminal" button
   - Child terminals automatically hide this button via `create_main_window()`

2. **Verify executable path**:
   ```bash
   pwd  # Should be in the directory containing the terminal executable
   ls -la terminal
   ```

3. **Check for fork errors** in the console output

**Related Code**: `create_new_terminal()` in model.c

---

## GUI Issues

### Text Not Displaying in Console

**Symptom**: Commands execute but no output appears.

**Debugging Steps**:

1. **Check if output callback is set**:
   - Verify `set_output_callback()` is called in `controller_init()`

2. **Test with simple commands**:
   ```bash
   echo "test"
   pwd
   ```

3. **Check text buffer**:
   - Ensure `append_text_to_console()` is receiving calls

**Related Functions**:
- `output_to_console()` in controller.c
- `append_text_to_console()` in view.c

---

### Prompt Not Appearing

**Symptom**: No command prompt (directory -> $) shown.

**Solution**: 
- Check if `display_prompt()` is called after `append_text_to_console()` with `"CMD_DONE"`
- Verify `get_current_directory()` returns valid path

**Debug Commands**:
```bash
# In terminal window
pwd
process  # Should show current directory and process ID
```

---

### Message Area Not Updating

**Symptom**: Messages sent but not displayed in message area.

**Debugging**:

1. **Test message sending**:
   ```bash
   @message Hello World
   ```

2. **Check shared memory**:
   ```bash
   ls -la /dev/shm/shared_buffer*
   ```

3. **Verify message monitoring thread**:
   - Ensure `start_message_monitor()` is called
   - Check that `monitor_messages()` thread is running

**Related Functions**:
- `send_message()` in model.c
- `append_message()` in view.c

---

## Inter-Terminal Communication Issues

### Messages Not Received by Other Terminals

**Symptom**: Messages sent from one terminal don't appear in others.

**Debugging Steps**:

1. **Verify shared memory setup**:
   ```bash
   ls -la /dev/shm/shared_buffer*
   ```

2. **Check process hierarchy**:
   - Parent terminal creates shared memory
   - Child terminals connect to existing shared memory

3. **Test message format**:
   ```bash
   @message Test message with spaces
   ```

**Common Issues**:
- Child terminal started before parent initializes shared memory
- Shared memory cleanup from previous session

**Solution**: Always start parent terminal first, then create child terminals.

---

### Message Ordering Issues

**Symptom**: Messages appear out of order or duplicated.

**Cause**: Race condition in shared memory buffer.

**Related Code**: `shared_message_buffer_t` structure in model.h

**Solution**: The current implementation uses a circular buffer with proper indexing. If issues persist, ensure:
- Only one writer at a time to shared memory
- Proper synchronization in `monitor_messages()`

---

## Command Execution Issues

### Commands Not Executing

**Symptom**: Commands typed but nothing happens.

**Debugging**:

1. **Test with built-in commands**:
   ```bash
   clear
   history
   cd /tmp
   process
   ```

2. **Test with simple shell commands**:
   ```bash
   ls
   pwd
   echo test
   ```

3. **Check command parsing** in `evaluate_command()`

**Related Functions**:
- `handle_builtin_command()` for built-in commands
- `execute_command()` for shell commands

---

### I/O Redirection Not Working

**Symptom**: Redirection operators (`>`, `>>`, `<`, `2>`) don't work as expected.

**Test Cases**:
```bash
ls > output.txt    # Should create output.txt
cat < input.txt    # Should read from input.txt
ls >> append.txt   # Should append to append.txt
gcc file.c 2> errors.txt  # Should redirect errors
```

**Debugging**: Check `parse_command()` function in model.c.

**Common Issues**:
- File permission errors
- Missing input files for `<` redirection
- Path resolution issues

---

### History Navigation Not Working

**Symptom**: Up/Down arrow keys don't navigate command history.

**Debugging**:

1. **Test history functionality**:
   ```bash
   ls
   pwd
   history  # Should show previous commands
   # Press Up arrow - should show "history"
   # Press Up arrow again - should show "pwd"
   ```

2. **Check key event handling** in `on_key_press()`

**Related Functions**:
- `get_prev_command()` and `get_next_command()`
- `add_command_to_history()`

---

## Performance Issues

### High CPU Usage

**Symptom**: Terminal emulator consumes excessive CPU.

**Common Causes**:

1. **Message monitoring thread**:
   - `monitor_messages()` polling too frequently
   - Current implementation uses 100ms sleep (`usleep(100000)`)

2. **GTK+ event handling**:
   - Too many GUI updates

**Solutions**:

1. **Increase polling interval** in `monitor_messages()`:
   ```c
   usleep(250000); // 250ms instead of 100ms
   ```

2. **Check for runaway processes**:
   ```bash
   ps aux | grep terminal
   top -p $(pgrep terminal)
   ```

---

### Memory Leaks

**Symptom**: Memory usage grows over time.

**Debugging**:

1. **Use Valgrind**:
   ```bash
   valgrind --leak-check=full ./terminal
   ```

2. **Check string allocations**:
   - Ensure `g_free()` is called for `g_strdup()` calls
   - Verify `free_text_data()` callback is working

**Common Areas**:
- Command history buffer (limited to `HISTORY_SIZE`)
- Message buffer allocations
- GTK+ widget references

---

## Platform-Specific Issues

### Ubuntu/Debian Issues

**Missing Package Dependencies**:
```bash
sudo apt install build-essential libgtk-3-dev pkg-config
```

**GTK+ Version Compatibility**:
- Requires GTK+ 3.24 or later (specified in `gui.glade`)
- Check version: `pkg-config --modversion gtk+-3.0`

---

### Fedora/RHEL Issues

**SELinux Restrictions**:
```bash
# Check SELinux status
sestatus

# If causing issues, temporarily disable
sudo setenforce 0
```

**Package Installation**:
```bash
sudo dnf groupinstall "Development Tools"
sudo dnf install gtk3-devel pkg-config
```

---

### macOS Issues

**Homebrew Dependencies**:
```bash
brew install gtk+3 pkg-config
```

**X11 Forwarding**: GTK+ on macOS may require XQuartz for proper display.

---

## Debugging Tips

### Enable Debug Output

Add debug prints to key functions:

```c
// In model.c functions
printf("DEBUG: Command received: %s\n", cmd);

// In controller.c
printf("DEBUG: Key pressed: %u\n", event->keyval);
```

### Check File Descriptors

Monitor file descriptor usage:
```bash
ls -la /proc/$(pgrep terminal)/fd/
```

### Monitor Shared Memory

Check shared memory usage:
```bash
ipcs -m  # Show shared memory segments
ls -la /dev/shm/  # Show shared memory files
```

### Log Analysis

Create log files for debugging:
```c
FILE *debug_log = fopen("debug.log", "a");
fprintf(debug_log, "Event: %s\n", event_description);
fclose(debug_log);
```

---

## Getting Help

If you continue to experience issues:

1. **Check the logs** for error messages
2. **Review the code** in the relevant component (model.c, view.c, `controller.c`)
3. **Use debugging tools** like `gdb`, `valgrind`, or `strace`
4. **Test on a minimal system** to isolate the issue
5. **Check GTK+ documentation** for GUI-related issues

### Useful Commands for Diagnosis

```bash
# System information
uname -a
pkg-config --modversion gtk+-3.0

# Process monitoring
ps aux | grep terminal
lsof -p $(pgrep terminal)

# Memory usage
pmap $(pgrep terminal)

# Shared memory
ipcs -m
ls -la /dev/shm/
```

---

## Navigation

- Home
- Building and Installation
- User Guide
- Developer Documentation
- API Reference
- Troubleshooting ← You are here