# Contributing to HyDE-Ext

Thank you for your interest in contributing to HyDE-Ext! This guide will help you get started with contributing code, components, documentation, and more.

## 🎯 Ways to Contribute

### 🐛 Bug Reports
- Report issues you encounter
- Provide detailed reproduction steps
- Include system information and logs

### 💡 Feature Requests  
- Suggest new features or improvements
- Discuss implementation approaches
- Help prioritize development efforts

### 🔧 Code Contributions
- Fix bugs and implement features
- Improve performance and security
- Add tests and documentation

### 📦 Component Development
- Create new components for the community
- Improve existing component definitions
- Share useful configurations and scripts

### 📚 Documentation
- Improve existing documentation
- Write tutorials and guides
- Translate content to other languages

### 🧪 Testing
- Test new releases and features
- Report compatibility issues
- Validate security implementations

## 🚀 Getting Started

### Prerequisites

Before contributing, ensure you have:

- **Rust Development Environment**: Latest stable Rust toolchain
- **Git**: For version control and contribution workflow
- **Arch Linux**: For testing (or compatible environment)
- **HyDE Environment**: For component testing

### Development Setup

1. **Fork the Repository**
   ```bash
   # Fork on GitHub, then clone your fork
   git clone https://github.com/yourusername/Hyde-Ext.git
   cd Hyde-Ext
   ```

2. **Install Dependencies**
   ```bash
   # Install Rust if not already installed
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   
   # Install development dependencies
   cargo install cargo-clippy cargo-fmt
   ```

3. **Build and Test**
   ```bash
   # Build the project
   cargo build
   
   # Run tests
   cargo test
   
   # Check code formatting
   cargo fmt --check
   
   # Run linter
   cargo clippy
   ```

4. **Set Up Pre-commit Hooks**
   ```bash
   # Install pre-commit
   pip install pre-commit
   
   # Install hooks
   pre-commit install
   ```

## 📝 Development Workflow

### Branch Strategy

- **main**: Stable production code
- **develop**: Integration branch for new features
- **feature/**: Feature development branches
- **bugfix/**: Bug fix branches
- **hotfix/**: Critical production fixes

### Creating a Feature Branch

```bash
# Update main branch
git checkout main
git pull upstream main

# Create feature branch
git checkout -b feature/amazing-new-feature

# Make your changes
# ... code, test, commit ...

# Push to your fork
git push origin feature/amazing-new-feature

# Create pull request on GitHub
```

### Commit Message Convention

We follow [Conventional Commits](https://conventionalcommits.org/):

```
type(scope): description

[optional body]

[optional footer]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix  
- `docs`: Documentation changes
- `style`: Code style changes
- `refactor`: Code refactoring
- `perf`: Performance improvements
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples:**
```bash
feat(components): add wallpaper installation component
fix(ui): resolve table alignment issues with ANSI colors  
docs(wiki): add comprehensive FAQ page
perf(config): optimize component loading with caching
```

## 🔧 Code Guidelines

### Rust Code Style

Follow official Rust style guidelines:

```rust
// Use descriptive names
let component_list = load_components()?;

// Prefer explicit types when helpful
let timeout: Duration = Duration::from_secs(30);

// Use ? operator for error handling
let content = fs::read_to_string(&path)?;

// Document public functions
/// Loads components from the specified configuration
/// 
/// # Arguments
/// * `config_path` - Path to the configuration file
/// 
/// # Returns
/// * `Result<Vec<Component>, String>` - List of loaded components or error
pub fn load_components(config_path: &Path) -> Result<Vec<Component>, String> {
    // Implementation
}
```

### Error Handling

- Use `Result<T, E>` for fallible operations
- Provide descriptive error messages
- Use `?` operator for error propagation
- Handle errors gracefully in UI code

```rust
// Good error handling
match load_component(&path) {
    Ok(component) => println!("✅ Loaded: {}", component.name),
    Err(e) => {
        eprintln!("❌ Failed to load component: {}", e);
        return Err(format!("Component loading failed: {}", e));
    }
}
```

### Security Considerations

- Validate all user inputs
- Sanitize file paths and URLs
- Use whitelisted commands only
- Implement proper permission checks

```rust
// Validate file paths
fn validate_path(path: &str) -> Result<PathBuf, String> {
    let path = Path::new(path);
    
    // Prevent directory traversal
    if path.components().any(|c| c == Component::ParentDir) {
        return Err("Path traversal not allowed".to_string());
    }
    
    // Ensure path is within allowed directories
    let canonical = path.canonicalize()
        .map_err(|_| "Invalid path".to_string())?;
        
    if !is_allowed_path(&canonical) {
        return Err("Path not in allowed directory".to_string());
    }
    
    Ok(canonical)
}
```

### Testing

Write tests for new functionality:

```rust
#[cfg(test)]
mod tests {
    use super::*;
    
    #[test]
    fn test_component_validation() {
        let component = Component {
            name: "test".to_string(),
            version: "1.0.0".to_string(),
            // ... other fields
        };
        
        assert!(validate_component(&component).is_ok());
    }
    
    #[test]
    fn test_invalid_component() {
        let component = Component {
            name: "".to_string(), // Invalid empty name
            // ... other fields
        };
        
        assert!(validate_component(&component).is_err());
    }
}
```

## 📦 Component Contributions

### Creating Components

1. **Design Component**
   - Define clear purpose and scope
   - Identify target files and dependencies
   - Plan installation steps

2. **Create Component Definition**
   ```json
   {
     "name": "my-component",
     "description": "Brief description of functionality",
     "version": "1.0.0",
     "component_type": "Config",
     "author": "Your Name <your.email@example.com>",
     "actions": [
       {
         "type": "copy",
         "source": "assets/config.conf",
         "destination": "~/.config/app/config.conf"
       }
     ]
   }
   ```

3. **Test Component**
   ```bash
   # Place in local components directory
   mkdir -p local-components
   cp my-component.json local-components/
   
   # Test installation
   hyde-ext install --debug
   ```

4. **Submit for Review**
   - Create pull request with component
   - Include documentation and tests
   - Follow security guidelines

### Component Guidelines

- **Security**: Only safe operations, no dangerous commands
- **Idempotency**: Can be run multiple times safely
- **Documentation**: Clear description and usage instructions
- **Testing**: Verify on clean systems
- **Dependencies**: Minimal and well-documented

## 📚 Documentation Contributions

### Wiki Pages

Improve existing pages or create new ones:

```markdown
# Page Title

Brief introduction to the topic.

## Section Headers

Use descriptive section headers with emoji icons.

### Code Examples

```bash
# Include relevant code examples
hyde-ext install --debug
```

### Navigation

Include navigation links at the bottom:

---

**Next**: [Next Page](Next-Page) - Brief description  
**Previous**: [Previous Page](Previous-Page) - Brief description
```

### Documentation Standards

- **Clear Language**: Write for various skill levels
- **Code Examples**: Include practical, working examples
- **Screenshots**: Add visual aids when helpful
- **Navigation**: Link between related pages
- **Updates**: Keep content current with latest features

## 🧪 Testing Contributions

### Test Types

#### Unit Tests
```bash
# Run unit tests
cargo test unit

# Test specific module
cargo test config::tests
```

#### Integration Tests
```bash
# Run integration tests
cargo test integration

# Test component loading
cargo test test_component_installation
```

#### Security Tests
```bash
# Run security-focused tests
cargo test security

# Test command filtering
cargo test test_blocked_commands
```

### Test Environment

Set up isolated test environment:

```bash
# Create test environment
mkdir test-env
cd test-env

# Use test configuration
export HYDE_EXT_CONFIG_DIR="./test-config"
export HYDE_EXT_CACHE_DIR="./test-cache"

# Run tests in isolation
../target/debug/hyde-ext install --debug
```

## 📋 Pull Request Process

### Before Submitting

- [ ] Code follows style guidelines
- [ ] Tests pass (`cargo test`)
- [ ] Code is formatted (`cargo fmt`)
- [ ] Linting passes (`cargo clippy`)
- [ ] Documentation is updated
- [ ] Commit messages follow convention

### Pull Request Template

```markdown
## Description
Brief description of changes made.

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Performance improvement
- [ ] Refactoring

## Testing
- [ ] Tests added/updated
- [ ] Manual testing performed
- [ ] No regression introduced

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] Tests pass
```

### Review Process

1. **Automated Checks**: CI/CD runs tests and checks
2. **Code Review**: Maintainers review changes
3. **Testing**: Changes tested in various environments
4. **Approval**: Approved changes merged to main

## 🏷️ Release Process

### Version Management

We use [Semantic Versioning](https://semver.org/):

- **MAJOR**: Breaking changes
- **MINOR**: New features (backward compatible)
- **PATCH**: Bug fixes (backward compatible)

### Release Checklist

1. **Update Version**: Update `Cargo.toml` version
2. **Update Changelog**: Document changes in `CHANGELOG.md`
3. **Create Release**: Tag and create GitHub release
4. **Build Binaries**: Generate release binaries
5. **Update AUR**: Update AUR package definition
6. **Announce**: Post release announcement

## 🤝 Community Guidelines

### Code of Conduct

- **Be Respectful**: Treat all contributors with respect
- **Be Inclusive**: Welcome contributors from all backgrounds
- **Be Constructive**: Provide helpful feedback and suggestions
- **Be Patient**: Help newcomers learn and contribute

### Communication Channels

- **GitHub Issues**: Bug reports and feature requests
- **GitHub Discussions**: Questions and general discussion
- **Pull Requests**: Code review and collaboration
- **Reddit**: Community discussions (r/HyprlandDE)

### Recognition

Contributors are recognized through:
- **Contributors File**: Listed in CONTRIBUTORS.md
- **Release Notes**: Acknowledged in release announcements
- **GitHub Profile**: Contribution history and statistics

## 🆘 Getting Help

### Development Questions
- Open GitHub Discussion for questions
- Check existing issues and documentation
- Ask in community forums

### Mentorship
- New contributors can request mentorship
- Experienced contributors provide guidance
- Pair programming sessions available

### Resources
- [Rust Book](https://doc.rust-lang.org/book/) - Learn Rust
- [Cargo Book](https://doc.rust-lang.org/cargo/) - Rust package manager
- [GitHub Docs](https://docs.github.com/) - Git and GitHub usage

## 🎉 Thank You!

Every contribution, no matter how small, helps make HyDE-Ext better for everyone. Thank you for being part of the community!

---

**Related**: [Creating Components](Creating-Components) - Component development guide  
**See Also**: [Technical Documentation](Technical-Documentation) - Architecture overview 