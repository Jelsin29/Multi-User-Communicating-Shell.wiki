# Developer Documentation

This page provides detailed technical documentation for developers who want to understand, modify, or extend the Multi-User Communicating Terminal Emulator.

## Project Architecture

### MVC Design Pattern

The application strictly follows the **Model-View-Controller** architectural pattern:

```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│    View     │◄──►│ Controller   │◄──►│    Model    │
│  (GUI)      │    │ (Logic)      │    │ (Data)      │
└─────────────┘    └──────────────┘    └─────────────┘
       │                   │                   │
       │                   │                   │
   GTK+ UI            Event Handling      Command Exec
  Components           User Input         Shared Memory
   Styling            Key Processing      Process Mgmt
```

### Component Responsibilities

#### Model (model.h / `model.c`)
- **Command Execution**: Process shell commands and built-ins
- **History Management**: Track and navigate command history (50 commands)
- **Shared Memory**: Initialize and manage inter-process communication
- **I/O Redirection**: Parse and handle `>`, `>>`, `<`, `2>` operators
- **Process Management**: Fork processes and handle child terminals

#### View (view.h / `view.c`)
- **GTK+ Interface**: Create and manage GUI components
- **Text Display**: Handle console output and input areas
- **Widget Management**: Manage text views, buttons, and layouts
- **Event Signals**: Connect GUI events to controller callbacks
- **Styling**: Apply CSS styling and visual formatting

#### Controller (controller.h / `controller.c`)
- **Event Coordination**: Bridge between View events and Model operations
- **Input Processing**: Handle keyboard input and command parsing
- **Application Lifecycle**: Manage startup, shutdown, and state
- **Callback Management**: Register and handle GUI callbacks

## Core Data Structures

### AppData Structure
```c
typedef struct {
    GtkWidget *window;
    GtkWidget *console_view;
    GtkWidget *message_view;
    GtkWidget *new_terminal_button;
    
    char history[MAX_HISTORY][MAX_CMD_LEN];
    int history_count;
    int history_index;
    
    char *shared_memory;
    int shm_fd;
    pthread_mutex_t *mutex;
    pthread_t message_thread;
    
    gboolean is_parent;
    pid_t parent_pid;
} AppData;
```

Key fields:
- **GTK Widgets**: GUI component references
- **History Arrays**: Command history storage and navigation
- **Shared Memory**: Inter-process communication components
- **Process Info**: Parent/child relationship tracking

## Shared Memory Architecture

### Memory Layout
```c
#define SHM_NAME "/terminal_messages"
#define MAX_MESSAGES 100
#define MAX_MESSAGE_LEN 256

typedef struct {
    pthread_mutex_t mutex;
    int message_count;
    int read_index;
    char messages[MAX_MESSAGES][MAX_MESSAGE_LEN];
} SharedMemory;
```

### Communication Flow
1. **Initialization**: Parent creates shared memory segment
2. **Child Access**: Children attach to existing segment
3. **Message Writing**: Thread-safe writing with mutex protection
4. **Message Reading**: Background thread monitors for new messages
5. **Display Update**: GUI updated via GLib idle callbacks

## Command Processing Pipeline

### 1. Input Capture
```c
// In controller.c - key press handler
gboolean on_key_press(GtkWidget *widget, GdkEventKey *event, AppData *app_data)
{
    if (event->keyval == GDK_KEY_Return) {
        process_command(app_data);
    }
    // Handle history navigation, backspace, etc.
}
```

### 2. Command Classification
```c
// In model.c - command execution
void execute_command(const char *command, AppData *app_data)
{
    if (strncmp(command, "@message", 8) == 0) {
        handle_message_command(command + 9, app_data);
    } else if (strcmp(command, "cd") == 0) {
        handle_cd_command(command, app_data);
    } else if (strcmp(command, "clear") == 0) {
        clear_console(app_data);
    } else {
        execute_shell_command(command, app_data);
    }
}
```

### 3. Shell Command Execution
```c
// Simplified shell command execution flow
void execute_shell_command(const char *command, AppData *app_data)
{
    // 1. Parse I/O redirection
    parse_redirection(command, &input_file, &output_file, &append_mode, &error_file);
    
    // 2. Fork process
    pid_t pid = fork();
    
    if (pid == 0) {
        // Child process
        setup_redirection(input_file, output_file, append_mode, error_file);
        execvp(args[0], args);
    } else {
        // Parent process
        waitpid(pid, &status, 0);
        capture_output(app_data);
    }
}
```

## I/O Redirection Implementation

### Redirection Parser
```c
typedef struct {
    char *input_file;
    char *output_file;
    char *error_file;
    int append_mode;
} RedirectionInfo;

void parse_redirection(const char *command, RedirectionInfo *redir)
{
    // Parse operators: >, >>, <, 2>
    // Extract filenames and command parts
    // Set appropriate flags
}
```

### File Descriptor Management
```c
void setup_redirection(RedirectionInfo *redir)
{
    if (redir->input_file) {
        int fd = open(redir->input_file, O_RDONLY);
        dup2(fd, STDIN_FILENO);
        close(fd);
    }
    
    if (redir->output_file) {
        int flags = O_WRONLY | O_CREAT | (redir->append_mode ? O_APPEND : O_TRUNC);
        int fd = open(redir->output_file, flags, 0644);
        dup2(fd, STDOUT_FILENO);
        close(fd);
    }
    
    if (redir->error_file) {
        int fd = open(redir->error_file, O_WRONLY | O_CREAT | O_TRUNC, 0644);
        dup2(fd, STDERR_FILENO);
        close(fd);
    }
}
```

## Inter-Process Communication

### Message Threading
```c
void* message_monitor_thread(void *arg)
{
    AppData *app_data = (AppData*)arg;
    
    while (app_data->running) {
        pthread_mutex_lock(app_data->mutex);
        
        // Check for new messages
        if (new_messages_available()) {
            char *message = read_next_message();
            
            // Schedule GUI update on main thread
            g_idle_add(update_message_display, message);
        }
        
        pthread_mutex_unlock(app_data->mutex);
        usleep(100000); // 100ms polling interval
    }
    
    return NULL;
}
```

### Thread Safety
- **Mutex Protection**: All shared memory access protected by pthread_mutex
- **GUI Thread Safety**: GUI updates only from main thread using `g_idle_add()`
- **Signal Handling**: Proper cleanup on application termination

## GTK+ Integration

### Widget Hierarchy
```
GtkWindow (main_window)
└── GtkBox (main_box, vertical)
    ├── GtkScrolledWindow (console_scroll)
    │   └── GtkTextView (console_view)
    ├── GtkScrolledWindow (message_scroll)
    │   └── GtkTextView (message_view)
    └── GtkButton (new_terminal_button) [parent only]
```

### CSS Styling
```c
// Applied in view.c
const char *css_data = 
    "textview { "
    "  font-family: 'Courier New', monospace; "
    "  font-size: 12px; "
    "  background-color: #1e1e1e; "
    "  color: #ffffff; "
    "}";
```

### Event Handling
```c
// Signal connections in view.c
g_signal_connect(window, "destroy", G_CALLBACK(gtk_main_quit), NULL);
g_signal_connect(window, "key-press-event", G_CALLBACK(on_key_press), app_data);
g_signal_connect(button, "clicked", G_CALLBACK(on_new_terminal_clicked), app_data);
```

## Process Management

### Parent-Child Relationship
```c
// In controller.c - new terminal creation
void on_new_terminal_clicked(GtkWidget *widget, AppData *app_data)
{
    if (app_data->is_parent) {
        pid_t child_pid = fork();
        
        if (child_pid == 0) {
            // Child process
            execl("./terminal", "terminal", "--child", NULL);
        } else {
            // Parent continues normally
            // Child runs independently
        }
    }
}
```

### Process Identification
```c
// In main.c - application startup
int main(int argc, char *argv[])
{
    AppData app_data = {0};
    
    // Check if started as child terminal
    app_data.is_parent = (argc == 1);
    app_data.parent_pid = getppid();
    
    // Initialize based on role
    if (app_data.is_parent) {
        init_shared_memory(&app_data);
    } else {
        attach_shared_memory(&app_data);
    }
}
```

## Memory Management

### Initialization and Cleanup
```c
void init_application(AppData *app_data)
{
    // Initialize GTK components
    init_view(app_data);
    
    // Initialize model components
    init_history(app_data);
    init_shared_memory(app_data);
    
    // Start message monitoring thread
    pthread_create(&app_data->message_thread, NULL, message_monitor_thread, app_data);
}

void cleanup_application(AppData *app_data)
{
    // Stop background thread
    app_data->running = FALSE;
    pthread_join(app_data->message_thread, NULL);
    
    // Cleanup shared memory
    if (app_data->is_parent) {
        shm_unlink(SHM_NAME);
    }
    munmap(app_data->shared_memory, sizeof(SharedMemory));
    close(app_data->shm_fd);
}
```

## Error Handling

### System Call Error Handling
```c
int fd = open(filename, O_RDONLY);
if (fd == -1) {
    display_error("Error opening file: %s", strerror(errno));
    return;
}
```

### GUI Error Display
```c
void display_error(AppData *app_data, const char *format, ...)
{
    va_list args;
    va_start(args, format);
    
    char error_msg[256];
    vsnprintf(error_msg, sizeof(error_msg), format, args);
    
    // Display in console with error formatting
    append_to_console(app_data, error_msg, TRUE); // TRUE = error formatting
    
    va_end(args);
}
```

## Build System Integration

### Makefile Targets
```makefile
# Main build target
terminal: $(OBJECTS)
	$(CC) $(OBJECTS) -o $@ $(LDFLAGS)

# Individual object files
%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@

# Documentation generation
docs:
	doxygen Doxyfile

# Development target with debug symbols
debug: CFLAGS += -DDEBUG -O0
debug: terminal
```

### Compiler Configuration
```makefile
# GTK+ configuration via pkg-config
CFLAGS = `pkg-config --cflags gtk+-3.0` -Wall -Wextra -g
LDFLAGS = `pkg-config --libs gtk+-3.0` -lm -lrt -pthread
```

## Testing and Debugging

### Debug Macros
```c
#ifdef DEBUG
#define DEBUG_PRINT(fmt, args...) fprintf(stderr, "DEBUG: " fmt "\n", ##args)
#else
#define DEBUG_PRINT(fmt, args...)
#endif
```

### Common Debug Points
- Command parsing and execution
- Shared memory access and synchronization
- GTK+ event handling and widget updates
- Process creation and management
- I/O redirection setup and teardown

### Memory Debugging
```bash
# Run with Valgrind for memory leak detection
valgrind --leak-check=full ./terminal

# Run with GDB for debugging
gdb ./terminal
```

## Extension Points

### Adding New Built-in Commands
1. Add command detection in `execute_command()`
2. Implement command handler function
3. Update help documentation

### Adding New I/O Operators
1. Extend `parse_redirection()` function
2. Update `setup_redirection()` for new operators
3. Test with various command combinations

### Enhancing GUI
1. Modify gui.glade for layout changes
2. Update `init_view()` for new widgets
3. Add event handlers in controller

### Inter-Terminal Features
1. Extend `SharedMemory` structure
2. Implement new message types
3. Update message processing thread

---

## Navigation

- Home
- Building and Installation
- User Guide
- Developer Documentation ← You are here
- API Reference
- Troubleshooting