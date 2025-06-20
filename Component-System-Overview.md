# Component System Overview

The HyDE-Ext component system is the heart of the application, providing a flexible and secure way to manage HyDE environment configurations and extensions.

## 🏗️ Architecture Overview

The component system follows a modular design with clear separation of concerns:

```
┌─────────────────────────────────────────────────┐
│                 HyDE-Ext Core                   │
├─────────────────────────────────────────────────┤
│  Component Loader  │  Security Manager  │  UI   │
├─────────────────────────────────────────────────┤
│            Component Repository Layer           │
├─────────────────────────────────────────────────┤
│  GitHub Repo  │  Local Files  │  Custom URLs    │
└─────────────────────────────────────────────────┘
```

## 📦 Component Structure

Every component is defined by a JSON configuration file with the following structure:

### Basic Component Schema

```json
{
  "name": "component-name",
  "description": "What this component does",
  "version": "1.0.0",
  "component_type": "Config|Package|Script|Tool|Wallpaper|Image",
  "trusted": true,
  "default": false,
  "dependencies": ["dependency1", "dependency2"],
  "actions": [
    {
      "type": "copy|command|download",
      "source": "source/path",
      "destination": "dest/path",
      "command": "shell command to execute"
    }
  ]
}
```

### Component Types

| Type | Icon | Purpose | Examples |
|------|------|---------|----------|
| `Config` | ⚙️ | Configuration files | Hyprland configs, waybar themes |
| `Package` | 📦 | System packages | AUR packages, dependencies |
| `Script` | 📜 | Executable scripts | Setup automation, utilities |
| `Tool` | 🛠️ | Development tools | CLI tools, development utilities |
| `Wallpaper` | 🎨 | Desktop wallpapers | Image collections, themes |
| `Image` | 🖼️ | Images and icons | Avatars, icons, graphics |

## 🔄 Component Lifecycle

### 1. Discovery Phase
```
assets.meta → Component List → Validation → Trust Assessment
```

### 2. Loading Phase
```
Source Detection → Download → Parse JSON → Validate Schema
```

### 3. Installation Phase
```
Security Check → Backup → Execute Actions → Verify Results
```

### 4. Post-Installation
```
Update Metadata → Cache Component → Generate Summary
```

## 🌐 Component Sources

### Official Repository
- **Source**: `Da4ndo/Hyde-Ext` GitHub repository
- **Trust Level**: 🔒 Trusted (cryptographically verified)
- **Location**: `/components/` directory
- **Validation**: SHA256 checksums

### Custom Repositories
- **Source**: Any GitHub repository with compatible structure
- **Trust Level**: ⚠️ Untrusted (requires user confirmation)
- **Structure**: Must follow component schema
- **Security**: Limited to safe operations

### Local Components
- **Source**: Local filesystem
- **Trust Level**: ⚠️ Untrusted
- **Location**: `./local-components/` directory
- **Use Case**: Development and testing

### Direct URLs
- **Source**: Raw HTTPS URLs
- **Trust Level**: ⚠️ Untrusted
- **Validation**: JSON schema validation only
- **Security**: Command filtering applied

## 🔒 Security Model

### Trust Levels

#### 🔒 Trusted Components
- Verified against official checksums
- Undergo security review
- Full access to defined operations
- Automatic security updates

#### ⚠️ Untrusted Components
- User confirmation required
- Limited command execution
- Blocked dangerous operations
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
```rust
const WHITELISTED_DOMAINS: &[&str] = &[
    "raw.githubusercontent.com",
    "github.com"
];
```

#### Permission Validation
- File system access restrictions
- Network access limitations
- User permission requirements

## 🎯 Action Types

### Copy Actions
```json
{
  "type": "copy",
  "source": "assets/config.conf",
  "destination": "~/.config/hypr/hyprland.conf",
  "backup": true
}
```

### Command Actions
```json
{
  "type": "command",
  "command": "pacman -S --needed git",
  "working_directory": "/tmp",
  "timeout": 300
}
```

### Download Actions
```json
{
  "type": "download",
  "url": "https://example.com/file.png",
  "destination": "~/Pictures/wallpapers/",
  "verify_checksum": "sha256:abc123..."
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
    "allow_untrusted": false,
    "validate_downloads": true,
    "require_confirmation": false
  }
}
```

### Component Metadata
- **Version tracking**: Semantic versioning
- **Dependency resolution**: Automatic dependency installation
- **Cache management**: Efficient component caching
- **Update detection**: Version comparison and updates

## 🔄 Dependency Resolution

### Dependency Types
- **Package Dependencies**: System packages required
- **Component Dependencies**: Other HyDE-Ext components
- **Tool Dependencies**: Required CLI tools

### Resolution Strategy
1. **Parse Dependencies**: Extract from component definition
2. **Check Availability**: Verify packages/components exist
3. **Install Order**: Resolve installation sequence
4. **Circular Detection**: Prevent circular dependencies

### Example Dependency Chain
```
wallpapers → hyprland → wayland → graphics-drivers
```

## 💾 Caching System

### Cache Locations
- **Components**: `~/.cache/hyde-ext/components/`
- **Metadata**: `~/.cache/hyde-ext/metadata/`
- **Downloads**: `~/.cache/hyde-ext/downloads/`

### Cache Strategy
- **Time-based**: Cache expiration (24 hours default)
- **Version-based**: Invalidate on version change
- **Checksum-based**: Validate integrity

### Cache Performance
- **Parallel Downloads**: Multiple components simultaneously
- **Compression**: Efficient storage format
- **Cleanup**: Automatic cache management

## 🛠️ Development Tools

### Component Validation
```bash
# Validate component JSON
hyde-ext validate component.json

# Test component installation
hyde-ext test-install component.json
```

### Local Development
```bash
# Use local components directory
export HYDE_EXT_LOCAL_COMPONENTS="./my-components"
hyde-ext install
```

### Debugging
```bash
# Enable detailed logging
hyde-ext install --debug

# Trace component loading
export RUST_LOG=hyde_ext::components=trace
```

## 🔧 Advanced Features

### Custom Repositories
- Private component repositories
- Enterprise deployment
- Custom security policies

### Plugin System
- Extensible action types
- Custom validators
- Third-party integrations

### Automation Support
- Batch installations
- Configuration management
- CI/CD integration

## 📈 Performance Considerations

### Optimization Strategies
- **Parallel Processing**: Concurrent component loading
- **Caching**: Aggressive caching strategy
- **Network Efficiency**: HTTP/2, connection pooling
- **Memory Management**: Streaming large files

### Benchmarks
- **Cold Start**: ~2-3 seconds for 10 components
- **Cached Load**: ~500ms for 10 components
- **Network Bound**: Depends on connection speed
- **CPU Bound**: Minimal CPU usage

---

**Next**: [Creating Components](Creating-Components) - Learn to build your own components  
**Related**: [Security Guidelines](Security-Guidelines) - Security best practices 