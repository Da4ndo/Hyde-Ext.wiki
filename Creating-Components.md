# Creating Components

Learn how to create your own HyDE-Ext components to extend functionality and share configurations with the community.

## 🎯 What You'll Learn

- Component structure and schema
- Different action types and their usage
- Security considerations
- Testing and validation
- Publishing components

## 📋 Prerequisites

- Understanding of JSON format
- Basic knowledge of file systems and shell commands
- Familiarity with HyDE environment structure

## 🏗️ Component Structure

### Basic Component Template

```json
{
  "name": "my-component",
  "description": "A brief description of what this component does",
  "version": "1.0.0",
  "component_type": "Config",
  "trusted": false,
  "default": false,
  "author": "Your Name <your.email@example.com>",
  "homepage": "https://github.com/yourusername/your-repo",
  "dependencies": [],
  "actions": []
}
```

### Required Fields

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `name` | String | Unique component identifier | `"my-awesome-theme"` |
| `description` | String | Brief component description | `"Dark theme for HyDE"` |
| `version` | String | Semantic version | `"1.0.0"` |
| `component_type` | Enum | Component category | `"Config"` |
| `actions` | Array | List of installation actions | `[...]` |

### Optional Fields

| Field | Type | Description | Default |
|-------|------|-------------|---------|
| `trusted` | Boolean | Is this an official component | `false` |
| `default` | Boolean | Install by default | `false` |
| `author` | String | Component author | `""` |
| `homepage` | String | Component homepage/repo | `""` |
| `dependencies` | Array | Required dependencies | `[]` |
| `tags` | Array | Component tags | `[]` |
| `min_version` | String | Minimum HyDE-Ext version | `"1.0.0"` |

## 🎨 Component Types

### Config Components ⚙️
For configuration files and settings:

```json
{
  "name": "hyprland-config",
  "component_type": "Config",
  "description": "Custom Hyprland configuration",
  "actions": [
    {
      "type": "copy",
      "source": "assets/hyprland.conf",
      "destination": "~/.config/hypr/hyprland.conf",
      "backup": true
    }
  ]
}
```

### Package Components 📦
For system packages and dependencies:

```json
{
  "name": "essential-packages",
  "component_type": "Package",
  "description": "Essential packages for HyDE",
  "actions": [
    {
      "type": "command",
      "command": "pacman -S --needed neovim git curl",
      "description": "Install essential packages"
    }
  ]
}
```

### Script Components 📜
For automation and setup scripts:

```json
{
  "name": "setup-scripts",
  "component_type": "Script",
  "description": "Automated setup scripts",
  "actions": [
    {
      "type": "copy",
      "source": "scripts/setup.sh",
      "destination": "~/.local/bin/setup",
      "permissions": "755"
    },
    {
      "type": "command",
      "command": "~/.local/bin/setup",
      "description": "Run setup script"
    }
  ]
}
```

### Wallpaper Components 🎨
For desktop wallpapers and themes:

```json
{
  "name": "anime-wallpapers",
  "component_type": "Wallpaper",
  "description": "Collection of anime wallpapers",
  "actions": [
    {
      "type": "copy",
      "source": "wallpapers/",
      "destination": "~/Pictures/wallpapers/anime/",
      "recursive": true
    }
  ]
}
```

## 🔧 Action Types

### Copy Actions

Copy files from the component to the system:

```json
{
  "type": "copy",
  "source": "assets/config.conf",
  "destination": "~/.config/app/config.conf",
  "backup": true,
  "permissions": "644",
  "recursive": false
}
```

**Options:**
- `backup`: Create backup before overwriting (default: `true`)
- `permissions`: Set file permissions (e.g., `"755"`, `"644"`)
- `recursive`: Copy directories recursively (default: `false`)

### Command Actions

Execute shell commands:

```json
{
  "type": "command",
  "command": "pacman -S --needed package-name",
  "description": "Install required package",
  "working_directory": "/tmp",
  "timeout": 300,
  "ignore_errors": false
}
```

**Options:**
- `description`: Human-readable description
- `working_directory`: Command execution directory
- `timeout`: Command timeout in seconds (default: `300`)
- `ignore_errors`: Continue on command failure (default: `false`)

### Download Actions

Download files from the internet:

```json
{
  "type": "download",
  "url": "https://example.com/file.zip",
  "destination": "~/Downloads/",
  "verify_checksum": "sha256:abc123...",
  "extract": true,
  "extract_to": "~/extracted/"
}
```

**Options:**
- `verify_checksum`: Verify file integrity
- `extract`: Extract archives (default: `false`)
- `extract_to`: Extraction destination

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
- `/home/other-user/` - Other users

### Best Practices

1. **Minimize Permissions**: Request only necessary permissions
2. **Validate Inputs**: Check file paths and URLs
3. **Use Relative Paths**: Avoid absolute system paths
4. **Backup First**: Always backup before modifying files
5. **Error Handling**: Handle failures gracefully

## 🧪 Testing Components

### Local Testing

Create a test environment:

```bash
# Create local components directory
mkdir -p local-components

# Place your component
cp my-component.json local-components/

# Test installation
hyde-ext install
```

### Validation

Validate your component JSON:

```bash
# Check JSON syntax
cat my-component.json | jq .

# Validate with schema (if available)
hyde-ext validate my-component.json
```

### Test Installation

```bash
# Test with debug output
hyde-ext install --debug

# Test with force overwrite
hyde-ext install --force
```

## 📦 Component Examples

### Simple Config Component

```json
{
  "name": "minimal-waybar",
  "description": "Minimal waybar configuration",
  "version": "1.0.0",
  "component_type": "Config",
  "author": "John Doe <john@example.com>",
  "actions": [
    {
      "type": "copy",
      "source": "waybar/config",
      "destination": "~/.config/waybar/config",
      "backup": true
    },
    {
      "type": "copy",
      "source": "waybar/style.css",
      "destination": "~/.config/waybar/style.css",
      "backup": true
    }
  ]
}
```

### Package Installation Component

```json
{
  "name": "development-tools",
  "description": "Essential development tools",
  "version": "1.0.0",
  "component_type": "Package",
  "dependencies": ["base-devel"],
  "actions": [
    {
      "type": "command",
      "command": "pacman -S --needed git vim code",
      "description": "Install development tools"
    },
    {
      "type": "command",
      "command": "yay -S --needed visual-studio-code-bin",
      "description": "Install VS Code from AUR",
      "ignore_errors": true
    }
  ]
}
```

### Complex Multi-Action Component

```json
{
  "name": "complete-setup",
  "description": "Complete HyDE setup with theme",
  "version": "2.0.0",
  "component_type": "Config",
  "dependencies": ["hyprland", "waybar"],
  "actions": [
    {
      "type": "download",
      "url": "https://github.com/user/repo/archive/main.zip",
      "destination": "/tmp/theme.zip",
      "extract": true,
      "extract_to": "/tmp/theme/"
    },
    {
      "type": "copy",
      "source": "/tmp/theme/configs/",
      "destination": "~/.config/",
      "recursive": true,
      "backup": true
    },
    {
      "type": "copy",
      "source": "/tmp/theme/wallpapers/",
      "destination": "~/Pictures/wallpapers/",
      "recursive": true
    },
    {
      "type": "command",
      "command": "hyprctl reload",
      "description": "Reload Hyprland configuration",
      "ignore_errors": true
    }
  ]
}
```

## 📂 Directory Structure

For complex components with assets:

```
my-component/
├── component.json          # Component definition
├── assets/                 # Static files
│   ├── configs/
│   │   ├── hyprland.conf
│   │   └── waybar/
│   │       ├── config
│   │       └── style.css
│   ├── scripts/
│   │   └── setup.sh
│   └── wallpapers/
│       ├── bg1.jpg
│       └── bg2.png
├── README.md              # Component documentation
└── LICENSE                # Component license
```

## 🌐 Publishing Components

### GitHub Repository

1. **Create Repository**:
   ```bash
   git init my-hyde-components
   cd my-hyde-components
   ```

2. **Add Component**:
   ```bash
   mkdir components
   cp my-component.json components/
   git add .
   git commit -m "feat: add my-component"
   ```

3. **Push to GitHub**:
   ```bash
   git remote add origin https://github.com/username/my-hyde-components
   git push -u origin main
   ```

### Component URL

Reference your component in `assets.meta`:

```json
{
  "components": [
    "https://raw.githubusercontent.com/username/my-hyde-components/main/components/my-component.json"
  ]
}
```

### Best Practices for Publishing

1. **Documentation**: Include comprehensive README
2. **Versioning**: Use semantic versioning
3. **Testing**: Test on clean systems
4. **License**: Include appropriate license
5. **Screenshots**: Add visual examples

## 🔄 Dependency Management

### Declaring Dependencies

```json
{
  "dependencies": [
    "base-component",
    "https://example.com/dependency.json"
  ]
}
```

### Dependency Types

- **Component Dependencies**: Other HyDE-Ext components
- **Package Dependencies**: System packages
- **Tool Dependencies**: Required CLI tools

### Circular Dependencies

Avoid circular dependencies:

```
❌ A depends on B, B depends on A
✅ A depends on B, B depends on C
```

## 📊 Version Management

### Semantic Versioning

Use [SemVer](https://semver.org/) format: `MAJOR.MINOR.PATCH`

- **MAJOR**: Breaking changes
- **MINOR**: New features (backward compatible)
- **PATCH**: Bug fixes (backward compatible)

### Version Constraints

```json
{
  "min_version": "1.0.0",
  "max_version": "2.0.0"
}
```

## 🛠️ Advanced Features

### Conditional Actions

```json
{
  "type": "command",
  "command": "pacman -S package",
  "condition": {
    "os": "arch",
    "environment": "hyprland"
  }
}
```

### Template Variables

```json
{
  "type": "copy",
  "source": "config.template",
  "destination": "~/.config/app/config",
  "variables": {
    "username": "{{USER}}",
    "home": "{{HOME}}"
  }
}
```

## 📋 Component Checklist

Before publishing your component:

- [ ] JSON syntax is valid
- [ ] All required fields are present
- [ ] Version follows semantic versioning
- [ ] No dangerous commands are used
- [ ] File paths are safe and appropriate
- [ ] Component has been tested locally
- [ ] Documentation is included
- [ ] License is specified
- [ ] Dependencies are correctly declared

---

**Next**: [Security Guidelines](Security-Guidelines) - Learn security best practices  
**Previous**: [Component System Overview](Component-System-Overview) - Understanding the architecture 