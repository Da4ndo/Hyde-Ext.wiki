# Component System Overview

The HyDE-Ext component system provides a secure and flexible way to manage HyDE environment configurations and extensions.

## 🏗️ Architecture Overview

The component system follows a simple and secure design:

```
┌─────────────────────────────────────────────────┐
│                 HyDE-Ext Core                   │
├─────────────────────────────────────────────────┤
│  Component Loader  │  Security Manager  │  UI   │
├─────────────────────────────────────────────────┤
│            Component Sources                     │
├─────────────────────────────────────────────────┤
│  GitHub Repo  │  Local Files  │  Direct URLs    │
└─────────────────────────────────────────────────┘
```

## 📦 Component Structure

Every component is defined by a JSON configuration file with the following structure:

### Basic Component Schema

```json
{
  "id": "component-id",
  "name": "Human Readable Name",
  "description": "What this component does",
  "component_type": "config|package|script|tool|wallpaper|image",
  "enabled": true,
  "default": false,
  "target_path": "optional/target/path",
  "create_dirs": false,
  "executable": false,
  "options": {}
}
```

### Component Types

| Type | Purpose | Examples |
|------|---------|----------|
| `config` | Configuration files | Hyprland configs, shell settings |
| `package` | System packages | AUR packages, dependencies |
| `script` | Executable scripts | Setup automation, utilities |
| `tool` | Development tools | CLI tools, runtimes |
| `wallpaper` | Desktop wallpapers | Image collections, themes |
| `image` | Images and icons | Avatars, icons, graphics |

## 🔄 Component Lifecycle

### 1. Discovery Phase
```
assets.meta → Component List → URL Resolution → Security Assessment
```

### 2. Loading Phase
```
Source Detection → Download/Read → Parse JSON → Validate Schema
```

### 3. Installation Phase
```
Security Check → Execute Actions → Verify Results
```

## 🌐 Component Sources

### Official Repository
- **Source**: `Da4ndo/Hyde-Ext` GitHub repository
- **Trust Level**: 🔒 Trusted (cryptographically verified)
- **Location**: `/components/` directory
- **Validation**: SHA256 checksums

### Direct URLs
- **Source**: HTTPS URLs to component JSON files
- **Trust Level**: ⚠️ Untrusted (requires user confirmation)
- **Validation**: JSON schema validation only
- **Security**: Command filtering applied

### Local Files
- **Source**: Local filesystem paths
- **Trust Level**: ⚠️ Untrusted
- **Location**: Relative or absolute paths
- **Use Case**: Development and testing

## 🔒 Security Model

### Trust Levels

#### 🔒 Trusted Components
- Verified against official checksums
- From Da4ndo/Hyde-Ext repository
- Full access to defined operations
- Automatic security updates

#### ⚠️ Untrusted Components
- User confirmation required
- Limited command execution
- Dangerous operations blocked
- Manual review recommended

### Security Mechanisms

#### Command Filtering
```rust
const BLOCKED_PATTERNS: &[&str] = &[
    "rm -rf /",
    "dd if=/dev/zero",
    "curl | sh",
    "chmod 777",
    // ... more patterns
];
```

#### Domain Whitelisting
- Only `raw.githubusercontent.com` and `github.com` allowed
- HTTPS-only downloads
- Timeout protection

#### File System Restrictions
- User directories only (`~/.config/`, `~/.local/`, etc.)
- No system directory access
- Path validation

## 🎯 Component Actions

### URL Downloads
```json
{
  "urls": [
    "https://raw.githubusercontent.com/user/repo/main/config.conf"
  ],
  "target_path": "~/.config/app/config.conf"
}
```

### Command Execution
```json
{
  "commands": [
    "pacman -S --needed package-name",
    "echo 'export PATH=\"$HOME/.tool/bin:$PATH\"' >> $TERMINAL_SOURCE"
  ]
}
```

### Package Installation
```json
{
  "packages": [
    "git",
    "curl",
    "neovim"
  ]
}
```

## 📊 Metadata Management

### assets.meta Structure
```json
{
  "version": "2.1.0",
  "components": [
    "configs",
    "packages", 
    "wallpapers",
    "https://raw.githubusercontent.com/user/repo/main/component.json"
  ],
  "security": {
    "level": "normal",
    "allow_untrusted": false
  }
}
```

### Component Metadata
- **Trust Determination**: Based on source origin
- **Security Validation**: Against blocked patterns
- **Variable Expansion**: System variables in paths and commands
- **Cache Management**: Downloaded components cached locally

## 💾 Variable System

### Available Variables
- `$HOME` - User home directory
- `$USER` - Current username  
- `$XDG_CONFIG_HOME` - Config directory
- `$LOCAL_BIN` - Local bin directory
- `$TERMINAL_SOURCE` - Shell config file
- `$SHELL_TYPE` - Current shell
- `$AUR_HELPER` - Detected AUR helper
- `$PACKAGE_MANAGER` - System package manager

### Variable Expansion
Variables are expanded at runtime based on system detection:

```rust
// System detection
let shell_type = detect_shell();
let terminal_source = determine_shell_config(&shell_type);
let aur_helper = detect_aur_helper(); // yay, paru, etc.
```

## 🛠️ Security Features

### Command Validation
- Blocked dangerous patterns (file deletion, network execution, etc.)
- Whitelisted safe commands
- Context-aware validation

### Trust Verification
- SHA256 checksum validation for official components
- Source origin verification
- User confirmation for untrusted sources

### Sandboxing
- Limited file system access
- No system directory modification
- User-space operations only

## 📈 Performance Features

### Caching
- Downloaded components cached in `~/.cache/hyde-ext/`
- Network requests optimized with timeouts
- Parallel component loading

### Optimization
- HTTP/2 support for downloads
- Connection reuse
- Efficient JSON parsing

---

**Next**: [Creating Components](Creating-Components) - Learn to build your own components  
**Related**: [Available Components](Available-Components) - Official components catalog

*Last Updated: 2025-06-20* 