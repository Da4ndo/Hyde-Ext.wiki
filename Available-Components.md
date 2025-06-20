# Available Components

Complete catalog of official components available for HyDE-Ext installation.

## 🔒 Official Components

These components are maintained by the HyDE-Ext team and are cryptographically verified for security.

### ⚙️ Configuration Components

#### configs
- **Type**: Config
- **Trust**: 🔒 Trusted
- **Default**: ✅ Yes
- **Description**: Enhanced configurations for Hyprland and shell environments with automatic detection
- **What it installs**:
  - Enhanced Hyprland configurations (monitors.conf, userprefs.conf)
  - Shell environment setup with HyDE-specific variables
  - Terminal aliases for HyDE operations
- **Target**: `$XDG_CONFIG_HOME/hypr/userprefs.conf`

### 📦 Package Components

#### packages
- **Type**: Package  
- **Trust**: 🔒 Trusted
- **Default**: ✅ Yes
- **Description**: Essential development and system packages based on packages.list
- **What it installs**:
  - Archive tools (p7zip, unrar, zip, unzip)
  - Nerd fonts (JetBrains Mono, Fira Code, Hack, Meslo)
  - Development tools (docker, cmake, git, sublime-text-4)
  - System utilities (fastfetch, zoxide, ufw, hyprshot)
  - Media tools (vlc, opencl-amd)
- **Installation method**: `yay` package manager

#### bun
- **Type**: Tool
- **Trust**: 🔒 Trusted  
- **Default**: ✅ Yes
- **Description**: High-performance JavaScript runtime and package manager with automatic terminal configuration
- **What it installs**:
  - Bun runtime binary via official installer
  - PATH configuration in shell profile
  - Terminal aliases for Bun commands
- **Installation location**: `~/.bun/bin/bun`

### 📜 Script Components

#### scripts
- **Type**: Script
- **Trust**: 🔒 Trusted
- **Default**: ✅ Yes  
- **Description**: Automation scripts for monitor setup and window layout management with dynamic shell configuration
- **What it installs**:
  - auto-monitor.sh - Automatic monitor configuration
  - auto-layout.sh - Window layout management
  - Shell aliases (hyde-monitor, hyde-layout)
- **Installation location**: `$LOCAL_BIN/hyde-scripts`

### 🛡️ Security Components

#### ufw
- **Type**: Tool
- **Trust**: 🔒 Trusted
- **Default**: ✅ Yes
- **Description**: Configure UFW firewall with developer-friendly rules
- **What it installs**:
  - UFW firewall rules with default deny incoming/allow outgoing
  - Allowed ports: SSH, HTTP(S), development servers (3000, 8000, 9090, 24880)
  - Automatic UFW activation
- **Requirements**: sudo access

### 🎨 Visual Components

#### wallpapers
- **Type**: Wallpaper
- **Trust**: 🔒 Trusted
- **Default**: ✅ Yes
- **Description**: High-quality wallpapers for HyDE themes
- **What it installs**:
  - Curated wallpaper collection (apex_octane.jpg, cyberpunk_dave.png, gojo.png, hyprland.png)
  - Theme integration with symlinks
  - User-selectable theme installation
- **Installation location**: `~/.config/hyde/wallpapers/hyde-ext`

#### fastfetch-images  
- **Type**: Image
- **Trust**: 🔒 Trusted
- **Default**: ❌ No
- **Description**: Anime character images for FastFetch display
- **What it installs**:
  - Anime character portraits (GojoSatoru.png, ZeroTwo.png, Tanjiro.png, pochita.png)
  - FastFetch configuration images
- **Installation location**: `~/.config/fastfetch/images`
- **Dependencies**: `fastfetch` package

## 📋 Component Selection Guide

### 🚀 Minimal Installation
**For basic HyDE setup:**
- ✅ `configs` - Essential configurations
- ✅ `packages` - Core system packages

### 🖥️ Complete Desktop
**For full desktop experience:**
- ✅ `configs` - Essential configurations  
- ✅ `packages` - Core system packages
- ✅ `wallpapers` - Desktop wallpapers
- ✅ `scripts` - Automation utilities
- ✅ `ufw` - Firewall configuration

### 👨‍💻 Developer Setup  
**For development environment:**
- ✅ `configs` - Essential configurations
- ✅ `packages` - Core system packages  
- ✅ `bun` - JavaScript runtime
- ✅ `scripts` - Development utilities
- ✅ `ufw` - Secure firewall setup

### 🎨 Visual Enthusiast
**For aesthetic customization:**
- ✅ `configs` - Essential configurations
- ✅ `wallpapers` - Desktop wallpapers
- ✅ `fastfetch-images` - System info theming

## 🔍 Component Details

### Installation Size

| Component | Type | Size | Description |
|-----------|------|------|-------------|
| configs | Config | ~5KB | Configuration files |
| packages | Package | ~500MB | System packages |
| wallpapers | Wallpaper | ~10MB | High-res images |
| scripts | Script | ~10KB | Shell scripts |
| bun | Tool | ~50MB | Runtime binary |
| ufw | Tool | ~1KB | Config commands |
| fastfetch-images | Image | ~5MB | Image files |

### Security Features

- **Official Components**: All components are from the trusted Da4ndo/Hyde-Ext repository
- **Checksum Validation**: Components verified against SHA256 checksums
- **Command Filtering**: Dangerous commands automatically blocked
- **Trusted Execution**: Only safe operations allowed

---

**Next**: [Creating Components](Creating-Components) - Build your own components  
**Related**: [Component System Overview](Component-System-Overview) - Architecture details

*Last Updated: 2025-06-20* 