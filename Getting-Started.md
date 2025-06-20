# Getting Started with HyDE-Ext

Welcome to HyDE-Ext! This guide will help you get up and running with the universal component installer for HyDE environments.

## 🎯 What You'll Learn

- How to install HyDE-Ext
- Basic usage and commands
- Your first component installation
- Understanding the interface

## 📋 Prerequisites

Before you start, make sure you have:

- **HyDE Environment**: HyDE-Ext is designed for HyprLand Desktop Environment setups
- **Arch Linux**: Currently optimized for Arch-based distributions
- **Internet Connection**: Required for downloading components
- **Terminal Access**: Basic familiarity with command-line interface

## 🚀 Quick Installation

### Method 1: Download Release Binary (Recommended)

```bash
# Download the latest release
curl -L https://github.com/Da4ndo/Hyde-Ext/releases/latest/download/hyde-ext -o hyde-ext

# Make it executable
chmod +x hyde-ext

# Move to your PATH
sudo mv hyde-ext /usr/local/bin/
```

### Method 2: Install from AUR

```bash
# Using yay
yay -S hyde-ext

# Using paru  
paru -S hyde-ext
```

### Method 3: Build from Source

```bash
# Clone the repository
git clone https://github.com/Da4ndo/Hyde-Ext.git
cd Hyde-Ext

# Build with Cargo
cargo build --release

# Install binary
sudo cp target/release/hyde-ext /usr/local/bin/
```

## 🎯 Your First Component Installation

Let's install your first component to see HyDE-Ext in action:

### 1. Check Available Components

```bash
hyde-ext install
```

This command will:
- Load all available components
- Validate their security status
- Display them in an interactive table

### 2. Select Components

You'll see a beautiful table showing:
- **Trust Status**: 🔒 for trusted, ⚠️ for untrusted components
- **Type**: Icons indicating component type (⚙️ Config, 📦 Package, etc.)
- **Name**: Component name with (default) indicators
- **Description**: What the component does

Use the interactive selector to choose components:
- **Space**: Toggle selection
- **Enter**: Confirm selection
- **↑/↓**: Navigate through options

### 3. Installation Process

Once you confirm your selection, HyDE-Ext will:
1. **Validate Security**: Check component trustworthiness
2. **Create Backups**: Automatically backup existing configurations
3. **Install Components**: Execute installation with real-time progress
4. **Show Summary**: Display installation results

## 🎨 Understanding the Interface

### Progress Indicators

```
  ( 4/10) 🔒 TRUSTED wallpapers ✅
  ( 5/10) ⚠️  UNTRUSTED custom-theme ❌ (Network error)
```

- **Progress Counter**: `(4/10)` shows current/total
- **Trust Status**: 🔒 trusted, ⚠️ untrusted
- **Component Name**: What's being processed
- **Status**: ✅ success, ❌ failure with reason

### Component Table

| Trust | Type | Component | Description |
|-------|------|-----------|-------------|
| 🔒 | ⚙️ | configs (default) | Essential HyDE configuration files |
| 🔒 | 📦 | packages | Core system packages for HyDE |
| ⚠️ | 🎨 | custom-wallpapers | Community wallpaper collection |

## 🔄 Basic Commands

### Install Components
```bash
hyde-ext install
```
Interactive component selection and installation.

### Restore Configurations
```bash
# Restore from latest backup
hyde-ext restore --from latest

# Restore from specific backup
hyde-ext restore --from 2024-01-15_14-30-25
```

### Get Help
```bash
# Show help menu
hyde-ext help

# Show version
hyde-ext --version

# Enable debug mode
hyde-ext install --debug
```

## 🛡️ Understanding Security

HyDE-Ext prioritizes security:

### Trust Levels
- **🔒 Trusted**: Official components verified by checksums
- **⚠️ Untrusted**: Community or custom components

### Security Features
- **Command Validation**: Dangerous commands are blocked
- **Source Verification**: Components validated against official sources
- **Backup System**: Automatic backups before any changes
- **Permission Control**: Components can't exceed their defined scope

### Security Indicators
- **🚨 Strict**: Only trusted components allowed
- **⚠️ Normal**: Warnings for untrusted content (default)
- **ℹ️ Permissive**: Minimal restrictions

## 📁 File Locations

### Configuration
- **Cache**: `~/.cache/hyde-ext/components/`
- **Backups**: `~/.config/cfg_backups/`
- **Components**: Downloaded to cache automatically

### Logs
- **Debug Output**: Use `--debug` flag for detailed logs
- **Installation History**: Check backup folders for timestamps

## 🎯 Next Steps

Now that you're set up:

1. **Explore Components**: Check out [Available Components](Available-Components)
2. **Get Support**: Visit [FAQ & Troubleshooting](FAQ-and-Troubleshooting)
3. **Learn Component Development**: See [Creating Components](Creating-Components)
4. **Understand Architecture**: Read [Component System Overview](Component-System-Overview)

## 💡 Pro Tips

### Speed Up Development
```bash
# Skip validation for faster loading (development only)
export HYDE_EXT_DEV_MODE=1
hyde-ext install
```

### Force Installation
```bash
# Overwrite existing configurations
hyde-ext install --force
```

### Debug Issues
```bash
# Get detailed output for troubleshooting
hyde-ext install --debug
```

## 🆘 Need Help?

If you encounter issues:

1. **Check FAQ**: [FAQ & Troubleshooting](FAQ-and-Troubleshooting)
2. **Enable Debug**: Use `--debug` flag for detailed output
3. **Report Issues**: [GitHub Issues](https://github.com/Da4ndo/Hyde-Ext/issues)
4. **Ask Community**: [GitHub Discussions](https://github.com/Da4ndo/Hyde-Ext/discussions)

---

**Next**: [Available Components](Available-Components) - Explore available components
**Previous**: [Home](Home) - Return to home page

*Last Updated: 2025-06-20* 