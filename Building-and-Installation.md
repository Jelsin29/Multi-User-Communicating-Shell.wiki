Collecting workspace informationBased on your project structure and codebase, here's the next wiki page for **Building and Installation**:

---

# Building and Installation

This page provides detailed instructions for building and installing the Multi-User Communicating Terminal Emulator from source.

## Prerequisites

Before building the project, ensure you have the following dependencies installed on your system:

### Required Dependencies

- **GTK+ 3.x Development Libraries**: For the graphical user interface
- **GCC or Compatible C Compiler**: For compiling the source code
- **Make Build System**: For automated building
- **POSIX-compliant System**: Linux, Unix, or similar environment
- **Development Headers**: For system libraries

### Installing Dependencies

#### Ubuntu/Debian
```bash
sudo apt update
sudo apt install build-essential libgtk-3-dev pkg-config
```

#### Fedora/RHEL/CentOS
```bash
sudo dnf groupinstall "Development Tools"
sudo dnf install gtk3-devel pkg-config
```

#### Arch Linux
```bash
sudo pacman -S base-devel gtk3 pkg-config
```

#### macOS (with Homebrew)
```bash
brew install gtk+3 pkg-config
```

### Optional Dependencies

- **Doxygen**: For generating API documentation
- **Graphviz**: For enhanced documentation graphs

```bash
# Ubuntu/Debian
sudo apt install doxygen graphviz

# Fedora/RHEL
sudo dnf install doxygen graphviz

# Arch Linux
sudo pacman -S doxygen graphviz

# macOS
brew install doxygen graphviz
```

## Building from Source

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Multi-User-Communicating-Shell.git
cd Multi-User-Communicating-Shell
```

### 2. Compile the Project

The project uses a Makefile for automated building:

```bash
make
```

This command will:
- Compile all source files (main.c, model.c, view.c, `controller.c`)
- Link against GTK+ libraries and system libraries
- Generate the `terminal` executable

### 3. Verify the Build

After successful compilation, you should see the `terminal` executable in the project directory:

```bash
ls -la terminal
```

## Build Configuration

### Compiler Flags

The Makefile uses the following compiler configuration:

- **CFLAGS**: `-Wall -Wextra -g` plus GTK+ flags from `pkg-config`
- **LDFLAGS**: GTK+ libraries plus `-lm -lrt -pthread` for math, real-time, and threading support

### Build Targets

The Makefile provides several targets:

| Target | Description |
|--------|-------------|
| `all` (default) | Builds the main executable |
| `clean` | Removes object files and executable |
| `docs` | Generates Doxygen documentation |

```bash
# Build everything (default)
make

# Clean build artifacts
make clean

# Generate documentation
make docs

# Clean and rebuild
make clean && make
```

## Installation

### Running from Build Directory

The simplest way to run the application is directly from the build directory:

```bash
./terminal
```

### System Installation (Optional)

For system-wide installation, you can manually copy the executable:

```bash
# Copy to system binary directory
sudo cp terminal /usr/local/bin/

# Make sure it's executable
sudo chmod +x /usr/local/bin/terminal

# Run from anywhere
terminal
```

## Troubleshooting Build Issues

### Common Problems and Solutions

#### 1. GTK+ Headers Not Found

**Error**: `fatal error: gtk/gtk.h: No such file or directory`

**Solution**: Install GTK+ development packages:
```bash
# Ubuntu/Debian
sudo apt install libgtk-3-dev

# Fedora
sudo dnf install gtk3-devel
```

#### 2. pkg-config Not Found

**Error**: `Package gtk+-3.0 was not found`

**Solution**: Install pkg-config:
```bash
sudo apt install pkg-config  # Ubuntu/Debian
sudo dnf install pkg-config  # Fedora
```

#### 3. Compilation Errors

**Error**: Various compilation errors

**Solution**: Ensure you have a complete development environment:
```bash
# Ubuntu/Debian
sudo apt install build-essential

# Fedora
sudo dnf groupinstall "Development Tools"
```

#### 4. Linking Errors

**Error**: `undefined reference to` errors

**Solution**: Check that all required libraries are installed and properly linked. The Makefile should handle this automatically.

#### 5. Permission Errors

**Error**: `Permission denied` when running

**Solution**: Ensure the executable has proper permissions:
```bash
chmod +x terminal
```

### Debugging Build Issues

For verbose build output:
```bash
make V=1
```

To see exactly what commands are being executed:
```bash
make -n
```

## File Dependencies

The build process requires these files to be present:

### Source Files
- main.c - Main application entry point
- model.c - Model implementation (command execution, shared memory)
- view.c - View implementation (GTK+ interface)
- controller.c - Controller implementation (user input handling)

### Header Files
- model.h - Model component interface
- view.h - View component interface  
- controller.h - Controller component interface

### UI Definition
- gui.glade - GTK+ UI layout definition

### Build Configuration
- Makefile - Build automation rules

## Verification

After successful installation, verify the application works:

### 1. Basic Functionality Test
```bash
./terminal
```

The application should open with:
- A main terminal window
- Console area for command input/output
- Message area for inter-terminal communication
- "New Terminal" button (in parent window)

### 2. Command Execution Test
In the terminal window, try:
```bash
ls
pwd
echo "Hello World"
```

### 3. Inter-Terminal Communication Test
1. Click "New Terminal" to create a child terminal
2. In one terminal, type: `@message Hello from terminal 1!`
3. The message should appear in both terminals' message areas

### 4. Built-in Commands Test
```bash
history
clear
process
cd /tmp
```

## Next Steps

After successful installation:

1. Read the User Guide for detailed usage instructions
2. Explore the API Reference for development information
3. Check Troubleshooting if you encounter runtime issues

---

## Navigation

- Home
- Building and Installation ← You are here
- User Guide
- Developer Documentation
- API Reference
- Troubleshooting