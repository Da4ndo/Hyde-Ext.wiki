# Technical Documentation

Complete technical documentation for HyDE-Ext developers and maintainers.

## 🏗️ Project Architecture

HyDE-Ext is a Rust-based command-line application designed to enhance the HyDE (HyprLand Desktop Environment) with a modular, secure, and extensible component system.

### Core Design Principles

- **Security First**: Built-in validation, command filtering, and trust verification
- **Modular Architecture**: Component-based system for easy extensibility
- **User Experience**: Rich terminal UI with progress indicators and clear feedback
- **Performance**: Optimized for speed with caching and parallel operations
- **Reliability**: Comprehensive error handling and backup systems

## 📁 Project Structure

### Source Code Organization

```
src/
├── main.rs              # Application entry point and CLI handling
├── commands/            # Command implementations
│   ├── mod.rs          # Command module exports
│   ├── install.rs      # Installation command logic
│   └── restore.rs      # Backup restoration logic
├── components.rs        # Component system implementation
├── config.rs           # Configuration loading and validation  
├── ui.rs               # User interface and display logic
└── const.rs            # Application constants and settings
```

### Asset Structure

```
assets/
├── Configs/            # Configuration templates
├── Scripts/            # Automation scripts
├── Packages/           # Package lists
├── FastFetch/          # FastFetch customization assets
└── Wallpapers/         # Desktop wallpaper collections
```

### Component System

```
components/             # Official component definitions
├── bun.json           # Bun runtime installer
├── configs.json       # Configuration files
├── packages.json      # System packages
├── scripts.json       # Automation scripts
├── ufw.json          # Firewall configuration
├── wallpapers.json   # Wallpaper management
└── fastfetch-images.json # FastFetch customization
```

## 🔧 Core Components

### CLI Interface (`main.rs`)

The main entry point handles:
- Command-line argument parsing with `clap`
- Global flag management (`--debug`, `--force`)
- Subcommand routing (`install`, `restore`)
- Beautiful banner display
- Comprehensive help system

```rust
// Global flags using lazy_static
lazy_static! {
    pub static ref DEBUG: AtomicBool = AtomicBool::new(false);
    pub static ref FORCE: AtomicBool = AtomicBool::new(false);
}
```

### Component System (`components.rs`)

Manages the entire component lifecycle:

#### Component Definition
```rust
#[derive(Debug, Deserialize)]
pub struct Component {
    pub name: String,
    pub description: String,
    pub version: String,
    pub component_type: ComponentType,
    pub trusted: Option<bool>,
    pub default: bool,
    pub dependencies: Vec<String>,
    pub actions: Vec<Action>,
}
```

#### Component Types
```rust
#[derive(Debug, Deserialize)]
pub enum ComponentType {
    Config,    // ⚙️ Configuration files
    Package,   // 📦 System packages  
    Script,    // 📜 Automation scripts
    Tool,      // 🛠️ Development tools
    Wallpaper, // 🎨 Desktop wallpapers
    Image,     // 🖼️ Images and icons
}
```

#### Action System
```rust
#[derive(Debug, Deserialize)]
pub enum Action {
    Copy {
        source: String,
        destination: String,
        backup: Option<bool>,
        permissions: Option<String>,
    },
    Command {
        command: String,
        description: Option<String>,
        working_directory: Option<String>,
    },
    Download {
        url: String,
        destination: String,
        verify_checksum: Option<String>,
    },
}
```

### Configuration Management (`config.rs`)

Handles component loading and validation:

#### Security Features
- **SHA256 Validation**: Cryptographic verification of official components
- **Trust Assessment**: Automatic trust evaluation based on source
- **Command Filtering**: Blocks dangerous command patterns
- **Domain Whitelisting**: Restricts downloads to trusted domains

#### Loading Process
1. **Metadata Parsing**: Load `assets.meta` with component list
2. **Component Discovery**: Resolve component sources (GitHub, local, URL)
3. **Security Validation**: Verify checksums and assess trust levels
4. **Caching**: Store validated components for performance

### User Interface (`ui.rs`)

Rich terminal interface with:
- **Component Selection**: Interactive multi-select with search
- **Progress Indicators**: Real-time installation progress
- **Status Tables**: Beautiful bordered tables with UTF-8 styling
- **Error Handling**: Clear error messages and recovery suggestions

### Installation Engine (`commands/install.rs`)

Orchestrates the complete installation process:
1. **Component Loading**: Load and validate all available components
2. **User Selection**: Interactive component selection interface
3. **Dependency Resolution**: Automatic dependency installation
4. **Backup Creation**: Automatic backup before modifications
5. **Action Execution**: Execute component actions with progress tracking
6. **Result Summary**: Comprehensive installation summary

### Backup System (`commands/restore.rs`)

Comprehensive backup and restore functionality:
- **Automatic Backups**: Created before any system modifications
- **Timestamped Storage**: Organized backup folders with timestamps
- **Selective Restore**: Choose specific backup versions
- **Configuration Merging**: Smart merging of custom configurations
- **Waybar Integration**: Special handling for Waybar configuration switching

## 🔒 Security Architecture

### Trust Model

#### Trusted Components (🔒)
- Verified against official checksums
- Undergo security review
- Full access to defined operations
- Automatic updates from official repository

#### Untrusted Components (⚠️)
- Require user confirmation
- Limited command execution
- Blocked dangerous operations
- Manual security review recommended

### Security Mechanisms

#### Command Filtering
```rust
const BLOCKED_COMMAND_PATTERNS: &[&str] = &[
    "rm -rf /",
    "dd if=/dev/zero",
    "curl | sh",
    "chmod 777",
    // ... extensive pattern list
];
```

#### File System Restrictions
- **Allowed**: User directories (`~/.config/`, `~/.local/`, `~/Pictures/`)
- **Blocked**: System directories (`/etc/`, `/usr/`, `/root/`)
- **Sandboxed**: Temporary operations in `/tmp/`

#### Network Security
- **HTTPS Only**: All network requests require HTTPS
- **Domain Whitelisting**: Restricted to trusted domains
- **Timeout Protection**: Network requests have strict timeouts
- **Checksum Verification**: Downloaded files verified against checksums

## 📊 Performance Optimizations

### Caching Strategy
- **Component Caching**: Validated components cached locally
- **Metadata Caching**: Asset metadata cached with expiration
- **Download Caching**: Network resources cached efficiently
- **Parallel Processing**: Concurrent component loading and validation

### Network Optimization
- **HTTP/2 Support**: Modern HTTP protocol for efficiency
- **Connection Pooling**: Reuse connections for multiple requests  
- **Timeout Management**: Aggressive timeouts for faster failure detection
- **Retry Logic**: Smart retry with exponential backoff

### Memory Management
- **Streaming**: Large files processed in streams
- **Lazy Loading**: Components loaded on-demand
- **Resource Cleanup**: Automatic cleanup of temporary resources
- **Memory Monitoring**: Debug mode memory usage tracking

## 🛠️ Development Tools

### Build System
```bash
# Development build
cargo build

# Release build  
cargo build --release

# Run tests
cargo test

# Format code
cargo fmt

# Lint code
cargo clippy
```

### Testing Framework
```bash
# Unit tests
cargo test unit

# Integration tests  
cargo test integration

# Performance tests
cargo test perf

# Security tests
cargo test security
```

### Debugging Tools
```bash
# Enable debug mode
hyde-ext install --debug

# Trace logging
RUST_LOG=hyde_ext=trace hyde-ext install

# Memory profiling
RUST_LOG=hyde_ext::memory=debug hyde-ext install
```

## 📈 Monitoring and Observability

### Logging Levels
- **ERROR**: Critical failures requiring attention
- **WARN**: Potential issues or degraded functionality  
- **INFO**: General operational information
- **DEBUG**: Detailed debugging information
- **TRACE**: Extremely verbose internal operations

### Metrics Collection
- **Installation Success Rate**: Track component installation success
- **Performance Metrics**: Monitor load times and execution speed
- **Error Rates**: Track and categorize error occurrences
- **User Behavior**: Understand component selection patterns

### Health Checks
- **Dependency Verification**: Ensure required system dependencies
- **Network Connectivity**: Verify GitHub and download accessibility
- **File System Permissions**: Check required directory access
- **System Compatibility**: Validate Arch Linux compatibility

## 🔄 Configuration Management

### Application Settings (`const.rs`)
```rust
// Security settings
pub const ALLOW_UNTRUSTED_DEFAULT: bool = false;
pub const VALIDATE_DOWNLOADS_DEFAULT: bool = true;

// Performance settings  
pub const DEFAULT_BATCH_SIZE: usize = 10;
pub const PROGRESS_BAR_WIDTH: usize = 20;

// Cache settings
pub const CACHE_DIR_NAME: &str = ".cache/hyde-ext/components";
```

### Environment Variables
- `HYDE_EXT_DEBUG`: Enable debug mode
- `HYDE_EXT_CACHE_DIR`: Custom cache directory
- `HYDE_EXT_CONFIG_FILE`: Custom configuration file
- `RUST_LOG`: Rust logging configuration

### User Preferences
- **Cache Management**: Configure cache location and expiration
- **Security Settings**: Adjust trust levels and validation
- **UI Preferences**: Customize interface colors and layouts
- **Network Settings**: Configure timeouts and retry behavior

## 🚀 Deployment

### Release Process
1. **Version Update**: Update version in `Cargo.toml`
2. **Changelog**: Update `CHANGELOG.md` with changes
3. **Testing**: Run full test suite
4. **Build**: Create release builds for target platforms
5. **GitHub Release**: Create GitHub release with binaries
6. **AUR Update**: Update AUR package definition

### Distribution Channels
- **GitHub Releases**: Pre-built binaries for direct download
- **AUR Package**: Arch User Repository package
- **Cargo Registry**: Published to crates.io
- **Docker Image**: Containerized version for CI/CD

### Installation Methods
```bash
# Direct download
curl -L https://github.com/Da4ndo/Hyde-Ext/releases/latest/download/hyde-ext

# AUR installation
yay -S hyde-ext

# Cargo installation
cargo install hyde-ext

# Build from source
git clone https://github.com/Da4ndo/Hyde-Ext.git
cargo build --release
```

## 📋 Maintenance

### Regular Tasks
- **Security Updates**: Regular dependency updates for security patches
- **Component Updates**: Keep official components current
- **Performance Monitoring**: Track and optimize performance metrics
- **User Feedback**: Process and respond to user issues

### Release Schedule
- **Major Releases**: Quarterly with significant features
- **Minor Releases**: Monthly with improvements and new components
- **Patch Releases**: As needed for critical fixes
- **Security Releases**: Immediate for security vulnerabilities

---

**Related**: [Component System Overview](Component-System-Overview) - Component architecture details  
**See Also**: [API Reference](API-Reference) - Complete API documentation

*Last Updated: 2025-06-20* 