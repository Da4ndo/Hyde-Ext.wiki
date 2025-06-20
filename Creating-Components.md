# Creating Components

Learn how to create your own HyDE-Ext components to extend functionality and share configurations with the community.

## 🎯 What You'll Learn

- Component structure and schema
- Different component types and their usage
- Security considerations
- Testing and validation

## 📋 Prerequisites

- Understanding of JSON format
- Basic knowledge of file systems and shell commands
- Familiarity with HyDE environment structure

## 🏗️ Component Structure

### Basic Component Template

```json
{
  "id": "my-component",
  "name": "My Component Name",
  "description": "A brief description of what this component does",
  "component_type": "config",
  "enabled": true,
  "default": false,
  "target_path": "~/.config/my-app/config",
  "create_dirs": true,
  "executable": false,
  "options": {}
}
```

### Required Fields

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `id` | String | Unique component identifier | `"my-awesome-theme"` |
| `name` | String | Human-readable component name | `"My Awesome Theme"` |
| `description` | String | Brief component description | `"Dark theme for HyDE"` |
| `component_type` | String | Component category | `"config"` |
| `enabled` | Boolean | Whether component is enabled | `true` |
| `default` | Boolean | Install by default | `false` |

### Optional Fields

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `urls` | Array | URLs to download files from | `["https://example.com/file.conf"]` |
| `commands` | Array | Shell commands to execute | `["echo 'Hello World'"]` |
| `packages` | Array | System packages to install | `["git", "curl"]` |
| `target_path` | String | Where to install files | `"~/.config/app/"` |
| `create_dirs` | Boolean | Create target directories | `true` |
| `executable` | Boolean | Make files executable | `false` |
| `options` | Object | Component-specific options | `{"key": "value"}` |

## 🎨 Component Types

### Config Components
For configuration files and settings:

```json
{
  "id": "hyprland-config",
  "name": "Hyprland Configuration",
  "description": "Custom Hyprland configuration",
  "component_type": "config",
  "enabled": true,
  "default": false,
  "urls": [
    "https://raw.githubusercontent.com/user/repo/main/hyprland.conf"
  ],
  "target_path": "$XDG_CONFIG_HOME/hypr/hyprland.conf",
  "create_dirs": true
}
```

### Package Components
For system packages and dependencies:

```json
{
  "id": "essential-packages",
  "name": "Essential Packages",
  "description": "Essential packages for HyDE",
  "component_type": "package",
  "enabled": true,
  "default": true,
  "packages": [
    "neovim",
    "git", 
    "curl"
  ]
}
```

### Script Components
For automation and setup scripts:

```json
{
  "id": "setup-scripts",
  "name": "Setup Scripts",
  "description": "Automated setup scripts",
  "component_type": "script",
  "enabled": true,
  "default": false,
  "urls": [
    "https://raw.githubusercontent.com/user/repo/main/setup.sh"
  ],
  "target_path": "$LOCAL_BIN/setup",
  "executable": true,
  "commands": [
    "chmod +x $LOCAL_BIN/setup"
  ]
}
```

### Tool Components
For development tools and utilities:

```json
{
  "id": "my-tool",
  "name": "My Development Tool",
  "description": "A useful development tool",
  "component_type": "tool",
  "enabled": true,
  "default": false,
  "commands": [
    "curl -fsSL https://install.example.com | bash",
    "echo 'export PATH=\"$HOME/.tool/bin:$PATH\"' >> $TERMINAL_SOURCE"
  ]
}
```

### Wallpaper Components
For desktop wallpapers and themes:

```json
{
  "id": "anime-wallpapers",
  "name": "Anime Wallpapers",
  "description": "Collection of anime wallpapers",
  "component_type": "wallpaper",
  "enabled": true,
  "default": false,
  "urls": [
    "https://example.com/wallpaper1.jpg",
    "https://example.com/wallpaper2.png"
  ],
  "target_path": "~/.config/hyde/wallpapers/anime/",
  "create_dirs": true,
  "options": {
    "ask_themes": true
  }
}
```

### Image Components
For images and icons:

```json
{
  "id": "custom-icons",
  "name": "Custom Icons",
  "description": "Custom icon collection",
  "component_type": "image",
  "enabled": true,
  "default": false,
  "urls": [
    "https://example.com/icon1.png",
    "https://example.com/icon2.svg"
  ],
  "target_path": "~/.local/share/icons/",
  "create_dirs": true
}
```

## 🔒 Security Guidelines

### Command Safety

**❌ Dangerous Commands (Blocked):**
```bash
rm -rf /
dd if=/dev/zero
curl | sh
chmod 777
```

**✅ Safe Commands:**
```bash
pacman -S package
cp file destination
mkdir -p directory
echo "text" >> file
```

### File System Access

**✅ Allowed Paths:**
- `~/.config/` - User configuration
- `~/.local/` - User local files
- `~/Pictures/` - User pictures
- `/tmp/` - Temporary files

**❌ Restricted Paths:**
- `/etc/` - System configuration
- `/usr/` - System files
- `/root/` - Root directory

### Best Practices

1. **Minimize Permissions**: Request only necessary permissions
2. **Validate Inputs**: Check file paths and URLs
3. **Use Variables**: Use system variables like `$HOME`, `$XDG_CONFIG_HOME`
4. **Safe Commands**: Avoid dangerous operations
5. **Error Handling**: Handle failures gracefully

## 🧪 Testing Components

### Local Testing

Create a test directory and reference it:

```bash
# Create test component
mkdir test-components
cp my-component.json test-components/

# Test by adding to assets.meta:
# "./test-components/my-component.json"
```

### Validation

Validate your component JSON:

```bash
# Check JSON syntax
cat my-component.json | jq .

# Test installation
hyde-ext install --debug
```

## 📦 Component Examples

### Simple Config Component

```json
{
  "id": "minimal-waybar",
  "name": "Minimal Waybar Config",
  "description": "Minimal waybar configuration",
  "component_type": "config",
  "enabled": true,
  "default": false,
  "urls": [
    "https://raw.githubusercontent.com/user/repo/main/waybar-config"
  ],
  "target_path": "~/.config/waybar/config",
  "create_dirs": true
}
```

### Package Installation Component

```json
{
  "id": "development-tools",
  "name": "Development Tools",
  "description": "Essential development tools",
  "component_type": "package",
  "enabled": true,
  "default": false,
  "packages": [
    "git",
    "vim",
    "code"
  ]
}
```

### Multi-Action Component

```json
{
  "id": "complete-setup",
  "name": "Complete Setup",
  "description": "Complete HyDE setup with theme",
  "component_type": "config",
  "enabled": true,
  "default": false,
  "urls": [
    "https://github.com/user/repo/archive/main.zip"
  ],
  "target_path": "/tmp/theme.zip",
  "commands": [
    "cd /tmp && unzip theme.zip",
    "cp -r theme-main/configs/* ~/.config/",
    "hyprctl reload"
  ],
  "options": {
    "post_install_message": "Theme installed successfully!"
  }
}
```

## 🌐 Publishing Components

### Direct URL Reference

Add your component URL to `assets.meta`:

```json
{
  "components": [
    "configs",
    "packages",
    "https://raw.githubusercontent.com/username/repo/main/my-component.json"
  ]
}
```

### Local Directory

For development, use relative paths:

```json
{
  "components": [
    "configs",
    "./my-components/custom-component.json"
  ]
}
```

## 🔄 Variable System

Components support dynamic variables:

### Available Variables
- `$HOME` - User home directory
- `$USER` - Current username
- `$XDG_CONFIG_HOME` - Config directory
- `$LOCAL_BIN` - Local bin directory
- `$TERMINAL_SOURCE` - Shell config file
- `$SHELL_TYPE` - Current shell
- `$AUR_HELPER` - Detected AUR helper
- `$PACKAGE_MANAGER` - System package manager

### Usage Example
```json
{
  "target_path": "$XDG_CONFIG_HOME/myapp/config",
  "commands": [
    "echo 'export PATH=\"$HOME/.myapp/bin:$PATH\"' >> $TERMINAL_SOURCE"
  ]
}
```

## 📋 Component Checklist

Before using your component:

- [ ] JSON syntax is valid
- [ ] All required fields are present
- [ ] Component type is correct
- [ ] No dangerous commands are used
- [ ] File paths use appropriate variables
- [ ] Component has been tested locally
- [ ] URLs are accessible and safe

---

**Next**: [Component System Overview](Component-System-Overview) - Understanding the architecture  
**Previous**: [Available Components](Available-Components) - Official components catalog

*Last Updated: 2025-06-20* 