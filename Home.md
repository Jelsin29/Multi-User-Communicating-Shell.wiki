Collecting workspace information# Welcome to the Multi-User Communicating Terminal Emulator Wiki

## Project Overview

The Multi-User Communicating Terminal Emulator is a GTK-based terminal application that implements multiple terminal windows with inter-process communication capabilities. Built using the Model-View-Controller (MVC) architectural pattern, this project demonstrates advanced system programming concepts including process management, shared memory, and GUI development.

## Features

- **Multiple Terminal Windows**: Parent-child terminal relationships with process spawning
- **Standard Shell Commands**: Execute common shell commands with full I/O redirection support
- **Inter-Terminal Messaging**: Real-time communication between terminal instances via shared memory
- **Command History**: Navigate through previous commands using arrow keys (50-command capacity)
- **I/O Redirection**: Support for `>`, `>>`, `<`, and `2>` operators
- **Built-in Commands**: `cd`, `clear`, `history`, and `process` commands
- **GTK+ Interface**: Modern graphical user interface with terminal-like appearance

## Architecture

The application follows a strict **Model-View-Controller (MVC)** pattern:

### Model (model.h / `model.c`)
- Command execution and process management
- History tracking and navigation
- Shared memory initialization and management
- Inter-process communication handling
- I/O redirection parsing and implementation

### View (view.h / `view.c`)
- GTK-based user interface creation
- Text display and input handling
- Console and message area management
- Widget styling and layout
- Event signal setup

### Controller (controller.h / `controller.c`)
- Coordination between Model and View
- User input processing and routing
- Key event handling (Enter, arrows, backspace)
- Application lifecycle management
- Callback registration and management

## Quick Start

### Prerequisites
- GTK+ 3.x development libraries
- GCC compiler
- Make build system
- Linux/Unix environment

### Building
```bash
make
```

### Running
```bash
./terminal
```

### Creating Child Terminals
Click the "New Terminal" button in the parent window to spawn child terminals.

### Sending Messages
Use the `@message` command to send messages between terminals:
```bash
@message Hello from terminal 1!
```

## Key Concepts

### Shared Memory Communication
The application uses POSIX shared memory (`shm_open`) for inter-terminal messaging:
- Messages are stored in a circular buffer
- Synchronization handled via pthread mutexes
- Real-time message monitoring via background threads

### Process Management
- Parent terminal spawns child processes for new terminals
- Command execution uses `fork()` and `exec()` system calls
- Output capture through pipes and file descriptor redirection

### Command Processing
The application distinguishes between:
- **Shell commands**: `ls`, `grep`, `cat`, etc.
- **Built-in commands**: `cd`, `clear`, `history`, `process`
- **Messages**: Commands starting with `@message`

## Documentation

Comprehensive documentation is available via Doxygen:

```bash
make docs
```

Open `doc/html/index.html` to view the full API documentation.

## Contributing

This project demonstrates system programming concepts and serves as an educational example of:
- GTK+ GUI development in C
- Inter-process communication
- MVC architectural patterns
- Process management and I/O redirection
- Shared memory and synchronization

## License

MIT License - see LICENSE file for details.

---

## Navigation

- Home ← You are here
- Building and Installation
- User Guide
- Developer Documentation
- API Reference
- Troubleshooting