# API Reference

This page provides comprehensive documentation for all the functions, structures, and constants in the Multi-User Communicating Terminal Emulator.

## Table of Contents

- Model Component
- View Component
- Controller Component
- Data Structures
- Constants
- Examples

---

## Model Component

The model component (model.h / `model.c`) handles command execution, history management, shared memory communication, and process management.

### Initialization and Cleanup

#### `model_init()`
```c
void model_init();
```
**Description**: Initializes the model component, setting up current directory and command history.

**Parameters**: None

**Returns**: None

---

#### `init_shared_memory()`
```c
int init_shared_memory(int is_parent);
```
**Description**: Initializes POSIX shared memory for inter-terminal messaging.

**Parameters**:
- `is_parent`: Flag indicating if this is the parent terminal (1) or child (0)

**Returns**: 
- `1` on success
- `0` on failure

---

#### `model_cleanup()`
```c
void model_cleanup();
```
**Description**: Cleans up model resources including shared memory.

**Parameters**: None

**Returns**: None

---

### Directory Management

#### `get_current_directory()`
```c
const char* get_current_directory();
```
**Description**: Gets the current working directory.

**Parameters**: None

**Returns**: String containing the current directory path

---

#### `set_current_directory()`
```c
int set_current_directory(const char* dir);
```
**Description**: Changes the current working directory.

**Parameters**:
- `dir`: The new directory path

**Returns**:
- `1` on success
- `0` on failure

---

### Command History

#### `add_command_to_history()`
```c
void add_command_to_history(const char* cmd);
```
**Description**: Adds a command to the command history buffer.

**Parameters**:
- `cmd`: The command string to add

**Returns**: None

---

#### `get_prev_command()`
```c
const char* get_prev_command();
```
**Description**: Gets the previous command from history for up-arrow navigation.

**Parameters**: None

**Returns**: 
- Previous command string
- `NULL` if at the beginning of history

---

#### `get_next_command()`
```c
const char* get_next_command();
```
**Description**: Gets the next command from history for down-arrow navigation.

**Parameters**: None

**Returns**: 
- Next command string
- `NULL` if at the end of history

---

### Command Execution

#### `evaluate_command()`
```c
void evaluate_command(const char* cmd);
```
**Description**: Parses and evaluates a command, determining if it's a shell command, built-in command, or message.

**Parameters**:
- `cmd`: The command string to evaluate

**Returns**: None

---

#### `execute_command()`
```c
void execute_command(const char* cmd);
```
**Description**: Executes a shell command using fork/exec with I/O redirection support.

**Parameters**:
- `cmd`: The command string to execute

**Returns**: None

---

#### `handle_builtin_command()`
```c
int handle_builtin_command(const char* cmd);
```
**Description**: Handles built-in commands (cd, clear, history, process) without forking.

**Parameters**:
- `cmd`: The command string to process

**Returns**:
- `1` if command was handled
- `0` if not a built-in command

---

#### `parse_command()`
```c
void parse_command(char *cmd, char **parsed_cmd, int *input_fd, int *output_fd, int *append_fd, int *error_fd);
```
**Description**: Parses command for I/O redirections and splits into command array.

**Parameters**:
- `cmd`: Input command string (modified during parsing)
- `parsed_cmd`: Output array of command parts
- `input_fd`: Output file descriptor for input redirection
- `output_fd`: Output file descriptor for output redirection
- `append_fd`: Output file descriptor for append redirection
- `error_fd`: Output file descriptor for error redirection

**Returns**: None

---

### Inter-Process Communication

#### `send_message()`
```c
int send_message(const char* message);
```
**Description**: Sends a message to other terminal instances via shared memory.

**Parameters**:
- `message`: The message content to send

**Returns**:
- `1` on success
- `0` on failure

---

#### `start_message_monitor()`
```c
void start_message_monitor();
```
**Description**: Starts the background thread that monitors for new messages in shared memory.

**Parameters**: None

**Returns**: None

---

#### `stop_message_monitor()`
```c
void stop_message_monitor();
```
**Description**: Stops the message monitoring thread and waits for it to terminate.

**Parameters**: None

**Returns**: None

---

### Process Management

#### `create_new_terminal()`
```c
int create_new_terminal(int terminal_number);
```
**Description**: Creates a new child terminal process.

**Parameters**:
- `terminal_number`: The terminal number to assign to the child

**Returns**: 
- Process ID of the new terminal
- `-1` on error

---

#### `get_child_count()`
```c
int get_child_count();
```
**Description**: Gets the number of child terminals created.

**Parameters**: None

**Returns**: Number of child terminals

---

### Callback Registration

#### `set_output_callback()`
```c
void set_output_callback(void (*callback)(const char*));
```
**Description**: Registers a callback function for sending output to the view.

**Parameters**:
- `callback`: Function pointer to the output callback

**Returns**: None

---

#### `set_message_callback()`
```c
void set_message_callback(void (*callback)(const char*));
```
**Description**: Registers a callback function for sending messages to the view.

**Parameters**:
- `callback`: Function pointer to the message callback

**Returns**: None

---

#### `read_output_callback()`
```c
gboolean read_output_callback(gint fd, GIOCondition condition, gpointer user_data);
```
**Description**: GTK callback for reading output from child processes.

**Parameters**:
- `fd`: File descriptor to read from
- `condition`: I/O condition that triggered the callback
- `user_data`: User data (ProcessData structure)

**Returns**: 
- `TRUE` to continue monitoring
- `FALSE` to stop

---

## View Component

The view component (view.h / `view.c`) manages the GTK-based user interface.

### Initialization and Setup

#### `view_init()`
```c
void view_init(int *argc, char ***argv);
```
**Description**: Initializes GTK and the view subsystem.

**Parameters**:
- `argc`: Pointer to argument count for GTK+ initialization
- `argv`: Pointer to argument array for GTK+ initialization

**Returns**: None

---

#### `create_main_window()`
```c
GtkWidget* create_main_window(int is_child);
```
**Description**: Creates the main window and initializes all widgets from the Glade file.

**Parameters**:
- `is_child`: Flag indicating if this is a child terminal

**Returns**: The created main window widget

---

#### `view_cleanup()`
```c
void view_cleanup();
```
**Description**: Cleans up view resources.

**Parameters**: None

**Returns**: None

---

### Text Display

#### `append_text_to_console()`
```c
void append_text_to_console(const char* text);
```
**Description**: Appends text to the console view, handling special control sequences.

**Parameters**:
- `text`: The text to append

**Special values**:
- `"CLEAR_CONSOLE"`: Clears the console
- `"PRINT_PROCESS"`: Displays current process ID
- `"CMD_DONE"`: Displays prompt for new command

**Returns**: None

---

#### `append_message()`
```c
void append_message(const char* text);
```
**Description**: Appends a message to the message view area.

**Parameters**:
- `text`: The message text to append

**Returns**: None

---

#### `clear_console()`
```c
void clear_console();
```
**Description**: Clears all text from the console widget.

**Parameters**: None

**Returns**: None

---

#### `display_prompt()`
```c
void display_prompt(const char* directory);
```
**Description**: Displays the command prompt with current directory.

**Parameters**:
- `directory`: The current directory to show in the prompt

**Returns**: None

---

### Input Handling

#### `get_console_input()`
```c
char* get_console_input();
```
**Description**: Retrieves user input from the console after the prompt.

**Parameters**: None

**Returns**: User input text (must be freed with `g_free`)

---

#### `connect_signals()`
```c
void connect_signals(GCallback key_press_callback, 
                    GCallback new_terminal_callback,
                    GCallback window_destroy_callback);
```
**Description**: Connects GTK signal handlers to UI events.

**Parameters**:
- `key_press_callback`: Callback for key press events
- `new_terminal_callback`: Callback for new terminal button
- `window_destroy_callback`: Callback for window close event

**Returns**: None

---

### Widget Accessors

#### `get_text_view()`
```c
GtkWidget* get_text_view();
```
**Description**: Gets the console text view widget.

**Parameters**: None

**Returns**: The console text view widget

---

#### `get_message_view()`
```c
GtkWidget* get_message_view();
```
**Description**: Gets the message text view widget.

**Parameters**: None

**Returns**: The message text view widget

---

#### `get_new_terminal_button()`
```c
GtkWidget* get_new_terminal_button();
```
**Description**: Gets the new terminal button widget.

**Parameters**: None

**Returns**: The new terminal button widget

---

#### `get_console_buffer()`
```c
GtkTextBuffer* get_console_buffer();
```
**Description**: Gets the text buffer for the console.

**Parameters**: None

**Returns**: The console text buffer

---

#### `get_message_buffer()`
```c
GtkTextBuffer* get_message_buffer();
```
**Description**: Gets the text buffer for the message view.

**Parameters**: None

**Returns**: The message text buffer

---

#### `get_input_start_mark()`
```c
GtkTextMark* get_input_start_mark();
```
**Description**: Gets the text mark indicating the start of user input.

**Parameters**: None

**Returns**: The input start text mark

---

#### `set_input_start_mark()`
```c
void set_input_start_mark(GtkTextMark* mark);
```
**Description**: Sets the input start mark.

**Parameters**:
- `mark`: The text mark to set as input start

**Returns**: None

---

#### `get_console()`
```c
Console* get_console();
```
**Description**: Gets the console structure.

**Parameters**: None

**Returns**: Pointer to the console structure

---

#### `set_console()`
```c
void set_console(Console* c);
```
**Description**: Sets the console structure.

**Parameters**:
- `c`: Pointer to the console structure to set

**Returns**: None

---

#### `start_main_loop()`
```c
void start_main_loop();
```
**Description**: Enters the GTK main event loop.

**Parameters**: None

**Returns**: None

---

## Controller Component

The controller component (controller.h / `controller.c`) coordinates between model and view.

### Initialization

#### `controller_init()`
```c
void controller_init(int argc, char **argv);
```
**Description**: Initializes the controller, model, and view components.

**Parameters**:
- `argc`: Command line argument count
- `argv`: Command line argument values

**Returns**: None

---

#### `controller_cleanup()`
```c
void controller_cleanup();
```
**Description**: Cleans up controller resources.

**Parameters**: None

**Returns**: None

---

### Event Handlers

#### `on_key_press()`
```c
gboolean on_key_press(GtkWidget *widget, GdkEventKey *event, gpointer data);
```
**Description**: Handles key press events in the terminal window.

**Parameters**:
- `widget`: The widget that received the event
- `event`: The key event data
- `data`: User data passed to the callback (unused)

**Key Handling**:
- `Enter`: Executes command
- `Up Arrow`: Previous command from history
- `Down Arrow`: Next command from history
- `Backspace`: Prevented at prompt position

**Returns**: 
- `TRUE` if event was handled
- `FALSE` to propagate further

---

#### `on_new_terminal()`
```c
void on_new_terminal(GtkWidget *widget, gpointer data);
```
**Description**: Handles the "New Terminal" button click event.

**Parameters**:
- `widget`: The button that was clicked
- `data`: User data (unused)

**Returns**: None

**Note**: Only available in parent terminal windows.

---

#### `on_window_destroy()`
```c
void on_window_destroy(GtkWidget *widget, gpointer data);
```
**Description**: Handles window destroy event, cleaning up and terminating application.

**Parameters**:
- `widget`: The window being destroyed
- `data`: User data (unused)

**Returns**: None

---

### Callback Functions

#### `output_to_console()`
```c
void output_to_console(const char* text);
```
**Description**: Output callback from model to view for console text.

**Parameters**:
- `text`: The text to display in the console

**Returns**: None

---

#### `message_to_view()`
```c
void message_to_view(const char* text);
```
**Description**: Message callback from model to view for message area.

**Parameters**:
- `text`: The message text to display

**Returns**: None

---

## Data Structures

### Console Structure

#### `Console`
```c
typedef struct {
    GtkTextMark *input_start;   /**< Mark indicating start of user input area */
    GtkTextBuffer *buffer;      /**< Text buffer for console content */
} Console;
```
**Description**: Tracks terminal console state including input position and text buffer.

**Members**:
- `input_start`: Text mark indicating where user input begins
- `buffer`: GTK text buffer containing console content

---

### Command History

#### `CommandHistory`
```c
typedef struct {
    char commands[HISTORY_SIZE][1024]; /**< Array of command strings */
    int count;                         /**< Number of commands in history */
    int current;                       /**< Current position in history when navigating */
} CommandHistory;
```
**Description**: Stores command history for navigation with arrow keys.

**Members**:
- `commands`: Array storing up to 50 command strings
- `count`: Current number of commands stored
- `current`: Current position when navigating history

---

### Shared Memory Buffer

#### `shared_message_buffer_t`
```c
typedef struct {
    /* Header section */
    int write_index;   /**< Where the next message will be written */
    int message_count; /**< Total messages written (can overflow) */

    /* Message section */
    struct {
        int sender_pid; /**< Process ID of sender */
        char content[1024]; /**< Message content */
    } messages[MSG_BUFFER_SIZE]; /**< Array of messages */
} shared_message_buffer_t;
```
**Description**: Shared memory structure for inter-terminal messaging.

**Members**:
- `write_index`: Index where next message will be written (circular buffer)
- `message_count`: Total messages written (can exceed buffer size)
- `messages`: Array of message structures containing sender PID and content

---

### Process Data

#### `ProcessData`
```c
typedef struct {
    int fd;          /**< File descriptor to read from */
    pid_t child_pid; /**< Child process ID */
} ProcessData;
```
**Description**: Structure to pass process information between threads.

**Members**:
- `fd`: File descriptor for reading process output
- `child_pid`: Process ID of the child process

---

## Constants

### `HISTORY_SIZE`
```c
#define HISTORY_SIZE 50
```
**Description**: Maximum number of commands stored in history.

---

### `MSG_BUFFER_SIZE`
```c
#define MSG_BUFFER_SIZE 100
```
**Description**: Maximum number of messages stored in the shared buffer.

---

## Examples

### Basic Command Execution
```c
// Initialize the model
model_init();

// Set up callbacks
set_output_callback(my_output_function);

// Execute a command
evaluate_command("ls -la");
```

### History Navigation
```c
// Add commands to history
add_command_to_history("ls");
add_command_to_history("pwd");

// Navigate history
const char* prev = get_prev_command(); // Returns "pwd"
const char* prev2 = get_prev_command(); // Returns "ls"
const char* next = get_next_command(); // Returns "pwd"
```

### Inter-Terminal Messaging
```c
// Initialize shared memory (parent)
init_shared_memory(1);

// Start message monitoring
start_message_monitor();

// Send a message
send_message("Hello from terminal 1!");

// The message will appear in all terminal instances
```

### Creating Child Terminals
```c
// Only in parent terminal
int child_pid = create_new_terminal(1);
if (child_pid > 0) {
    printf("Created child terminal with PID: %d\n", child_pid);
}
```

### I/O Redirection
```c
// These commands support redirection
evaluate_command("ls > output.txt");        // Redirect stdout
evaluate_command("grep error < log.txt");   // Redirect stdin
evaluate_command("make >> build.log");      // Append stdout
evaluate_command("gcc file.c 2> errors.txt"); // Redirect stderr
```

---

## Navigation

- Home
- Building and Installation
- User Guide
- Developer Documentation
- API Reference ← You are here
- Troubleshooting