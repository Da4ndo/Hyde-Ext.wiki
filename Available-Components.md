# Available Components

Complete catalog of official and community components available for HyDE-Ext installation.

## 🔒 Official Components

These components are maintained by the HyDE-Ext team and are cryptographically verified for security.

### ⚙️ Configuration Components

#### configs
- **Type**: Config
- **Trust**: 🔒 Trusted
- **Default**: ✅ Yes
- **Description**: Essential HyDE configuration files including Hyprland, waybar, and desktop settings
- **What it installs**:
  - Hyprland configuration optimized for HyDE
  - Waybar themes and configurations
  - Desktop environment settings
  - Window manager rules and keybindings
- **Dependencies**: None
- **File locations**: `~/.config/hypr/`, `~/.config/waybar/`

### 📦 Package Components

#### packages
- **Type**: Package  
- **Trust**: 🔒 Trusted
- **Default**: ✅ Yes
- **Description**: Core system packages required for a functional HyDE environment
- **What it installs**:
  - Essential development tools (git, curl, wget)
  - Desktop environment dependencies
  - Media and graphics libraries
  - Terminal utilities and enhancements
- **Dependencies**: None
- **Installation method**: `pacman` and AUR helpers

#### bun
- **Type**: Tool
- **Trust**: 🔒 Trusted  
- **Default**: ❌ No
- **Description**: Fast JavaScript runtime and package manager
- **What it installs**:
  - Bun runtime binary
  - Package manager functionality
  - Node.js compatibility layer
- **Dependencies**: None
- **Installation location**: `~/.local/bin/bun`

### 📜 Script Components

#### scripts
- **Type**: Script
- **Trust**: 🔒 Trusted
- **Default**: ❌ No  
- **Description**: Automation scripts for HyDE environment setup and maintenance
- **What it installs**:
  - System optimization scripts
  - Maintenance and cleanup utilities
  - Development environment setup
  - Custom HyDE utilities
- **Dependencies**: Shell (bash/zsh)
- **Installation location**: `~/.local/bin/`

#### auto-layout
- **Type**: Script
- **Trust**: 🔒 Trusted
- **Default**: ❌ No
- **Description**: Automatic window layout management for Hyprland
- **What it installs**:
  - Dynamic window arrangement scripts
  - Workspace management utilities
  - Layout switching shortcuts
- **Dependencies**: `hyprland`, `jq`
- **Usage**: Automatic on workspace switch

#### auto-monitor
- **Type**: Script  
- **Trust**: 🔒 Trusted
- **Default**: ❌ No
- **Description**: Automatic monitor configuration and management
- **What it installs**:
  - Monitor detection scripts
  - Resolution and refresh rate optimization
  - Multi-monitor setup automation
- **Dependencies**: `hyprland`, `wlr-randr`
- **Usage**: Automatic on monitor connect/disconnect

### 🛡️ Security Components

#### ufw
- **Type**: Config
- **Trust**: 🔒 Trusted
- **Default**: ❌ No
- **Description**: Uncomplicated Firewall configuration optimized for development
- **What it installs**:
  - Developer-friendly firewall rules
  - Common development ports (3000, 8000, 9090)
  - SSH and web server access
  - Security hardening settings
- **Dependencies**: `ufw` package
- **Allowed ports**: SSH, HTTP(S), development servers

### 🎨 Visual Components

#### wallpapers
- **Type**: Wallpaper
- **Trust**: 🔒 Trusted
- **Default**: ❌ No
- **Description**: Curated collection of high-quality wallpapers for HyDE
- **What it installs**:
  - Anime-themed wallpapers
  - Landscape and nature scenes  
  - Abstract and minimalist designs
  - HyDE-branded wallpapers
- **Dependencies**: None
- **Installation location**: `~/Pictures/wallpapers/`
- **File formats**: JPEG, PNG
- **Resolution**: 4K optimized

#### fastfetch-images  
- **Type**: Image
- **Trust**: 🔒 Trusted
- **Default**: ❌ No
- **Description**: Custom images for FastFetch system information display
- **What it installs**:
  - Anime character portraits
  - HyDE logo variants
  - Minimalist graphics
  - Seasonal themes
- **Dependencies**: `fastfetch`
- **Installation location**: `~/.config/fastfetch/images/`
- **Usage**: Configure in FastFetch config

## ⚠️ Community Components

These components are created by the community and require user confirmation to install.

### 🎨 Theme Components

#### custom-themes
- **Type**: Config
- **Trust**: ⚠️ Untrusted
- **Description**: Community-created themes and color schemes
- **Repository**: Various community repositories
- **Note**: Review component source before installation

#### wallpaper-collections
- **Type**: Wallpaper  
- **Trust**: ⚠️ Untrusted
- **Description**: Extended wallpaper collections from community
- **Repository**: Community curated collections
- **Note**: May include NSFW content, review before installation

### 🛠️ Development Tools

#### development-setup
- **Type**: Package + Config
- **Trust**: ⚠️ Untrusted  
- **Description**: Complete development environment setup
- **What it might install**:
  - IDEs and editors (VS Code, Neovim)
  - Programming language toolchains
  - Development utilities and plugins
  - Git configuration and aliases
- **Location**: `./local-components/development-setup.json`

### 🎮 Gaming Components

#### gaming-optimizations
- **Type**: Config + Package
- **Trust**: ⚠️ Untrusted
- **Description**: Gaming performance optimizations for HyDE
- **What it might install**:
  - Lutris and gaming tools
  - Performance tuning scripts
  - Graphics driver optimizations
  - Gaming-specific Hyprland rules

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

### 👨‍💻 Developer Setup  
**For development environment:**
- ✅ `configs` - Essential configurations
- ✅ `packages` - Core system packages  
- ✅ `bun` - JavaScript runtime
- ✅ `scripts` - Development utilities
- ⚠️ `development-setup` - Extended dev tools

### 🎨 Visual Enthusiast
**For aesthetic customization:**
- ✅ `configs` - Essential configurations
- ✅ `wallpapers` - Desktop wallpapers
- ✅ `fastfetch-images` - System info theming
- ⚠️ `custom-themes` - Extended themes

### 🔒 Security Focused
**For security-conscious users:**
- ✅ `configs` - Essential configurations
- ✅ `packages` - Core system packages
- ✅ `ufw` - Firewall configuration
- ❌ Avoid untrusted components

## 🔍 Component Details

### Installation Size

| Component | Size | Files | Description |
|-----------|------|-------|-------------|
| configs | ~2MB | 50+ | Configuration files |
| packages | ~500MB | N/A | System packages |
| wallpapers | ~100MB | 30+ | High-res images |
| scripts | ~1MB | 10+ | Shell scripts |
| bun | ~50MB | 1 | Runtime binary |
| ufw | ~1KB | 5 | Config files |
| fastfetch-images | ~20MB | 15+ | Image files |

### Dependency Tree

```
configs (base)
├── packages (recommended)
│   ├── hyprland
│   ├── waybar  
│   └── essential tools
├── wallpapers (optional)
├── scripts (optional)
│   └── shell utilities
└── fastfetch-images (optional)
    └── fastfetch package
```

### Update Frequency

- **configs**: Weekly (feature updates)
- **packages**: Monthly (package list updates)  
- **wallpapers**: Monthly (new additions)
- **scripts**: Bi-weekly (improvements)
- **bun**: As needed (version updates)
- **ufw**: Rarely (rule updates)
- **fastfetch-images**: Monthly (new themes)

## 📥 Installing Components

### Interactive Selection
```bash
# Browse and select components interactively
hyde-ext install
```

### Programmatic Installation
```bash
# Install specific components (when supported)
hyde-ext install --components configs,packages,wallpapers
```

### Batch Installation
```bash
# Install default components
hyde-ext install --defaults

# Install everything
hyde-ext install --all
```

## 🔄 Component Updates

Components are automatically updated when:
- New versions are available
- Security updates are released  
- Bug fixes are published

Check for updates:
```bash
# Update HyDE-Ext (includes component definitions)
yay -Syu hyde-ext

# Force component cache refresh
rm -rf ~/.cache/hyde-ext/
hyde-ext install
```

## 🛠️ Custom Components

### Local Development
Create components in `./local-components/`:
```bash
mkdir local-components
cp my-component.json local-components/
hyde-ext install
```

### Adding Repositories
Add GitHub repositories to `assets.meta`:
```json
{
  "components": [
    "configs",
    "https://raw.githubusercontent.com/user/repo/main/component.json"
  ]
}
```

## ❓ Component FAQ

### Q: Can I install only specific parts of a component?
**A:** Components are atomic units. For granular control, create custom components or modify existing ones.

### Q: How do I uninstall a component?
**A:** Use the restore functionality:
```bash
hyde-ext restore --from backup-before-component
```

### Q: Can components conflict with each other?
**A:** Official components are designed to work together. Community components may conflict - review before installation.

### Q: How do I contribute new components?
**A:** See [Creating Components](Creating-Components) guide for detailed instructions.

---

**Next**: [Creating Components](Creating-Components) - Build your own components  
**Related**: [Using Components](Using-Components) - Installation and management 