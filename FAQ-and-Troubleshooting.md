# FAQ and Troubleshooting

Common questions and solutions for HyDE-Ext users.

## 🔧 Installation Issues

### Q: HyDE-Ext fails to load components
**A:** This usually happens due to network issues or GitHub API limits.

**Solutions:**
1. Check your internet connection
2. Try running with debug mode: `hyde-ext install --debug`
3. Clear the cache: `rm -rf ~/.cache/hyde-ext/`
4. Wait a few minutes and try again

### Q: "Permission denied" errors during installation
**A:** Some components require sudo access (like UFW firewall).

**Solutions:**
1. Ensure your user has sudo privileges
2. Run components individually to isolate the issue
3. Check that you can run `sudo ufw status` manually

### Q: Package installation fails
**A:** Package installation issues are usually related to AUR helpers or missing dependencies.

**Solutions:**
1. Ensure you have `yay` or another AUR helper installed
2. Update your system: `sudo pacman -Syu`
3. Check AUR helper configuration: `yay --version`

## 🛡️ Security Concerns

### Q: Why do I see "UNTRUSTED" warnings?
**A:** HyDE-Ext only marks official components from Da4ndo/Hyde-Ext as trusted.

**Explanation:**
- 🔒 **Trusted**: Official components verified with checksums
- ⚠️ **Untrusted**: Custom URLs or local files

### Q: Component installation is blocked by security
**A:** HyDE-Ext blocks dangerous command patterns for safety.

**Common blocked patterns:**
- `rm -rf /` - System deletion
- `curl | sh` - Direct execution from network
- `chmod 777` - Unsafe permissions

## 🔄 Backup and Restore

### Q: What does `hyde-ext restore` actually restore?
**A:** It restores HyDE configuration backups, NOT HyDE-Ext components.

**Important distinctions:**
- **Hyde backups**: Configuration files in `~/.config/cfg_backups/`
- **HyDE-Ext components**: Installed via component system
- **Restore scope**: Merges custom configs, switches waybar themes

### Q: How do I undo component installation?
**A:** Components are designed to be additive and safe.

**Approaches:**
1. Most components append to files with markers
2. Use `--force` to overwrite configurations
3. Manually remove added content using the markers
4. Restore from a Hyde backup made before installation

### Q: Restore command shows "No backup folders found"
**A:** This means no HyDE backups exist in the expected location.

**Solutions:**
1. Check if backups exist: `ls ~/.config/cfg_backups/`
2. Create a backup using HyDE's backup system first
3. Ensure you have the correct HyDE installation

## ⚙️ Configuration Issues

### Q: Bun installation doesn't add to PATH
**A:** Shell configuration may not be reloaded.

**Solutions:**
1. Restart your terminal
2. Source your shell config: `source ~/.zshrc` or `source ~/.bashrc`
3. Check if PATH was added: `echo $PATH | grep bun`

### Q: Scripts are not executable
**A:** File permissions may not be set correctly.

**Solutions:**
1. Check script permissions: `ls -la ~/.local/bin/hyde-scripts/`
2. Make executable manually: `chmod +x ~/.local/bin/hyde-scripts/*`
3. Reinstall scripts component with `--force`

### Q: Wallpapers don't appear in themes
**A:** Theme symlinks may not be created properly.

**Solutions:**
1. Check if themes exist: `ls ~/.config/hyde/themes/`
2. Verify symlinks: `ls -la ~/.config/hyde/themes/*/wallpapers`
3. Reinstall wallpapers and select themes again

## 🌐 Network Issues

### Q: "GitHub timeout" or "Cannot reach GitHub"
**A:** Network connectivity or GitHub availability issues.

**Solutions:**
1. Check GitHub status: https://www.githubstatus.com/
2. Test connectivity: `curl -I https://raw.githubusercontent.com`
3. Try again later or use different network
4. Check firewall settings

### Q: Components load slowly
**A:** Network speed or GitHub API limits may be affecting performance.

**Solutions:**
1. Components are cached after first download
2. Use debug mode to see detailed timing
3. Consider running during off-peak hours

## 🖥️ Environment Issues

### Q: Commands not found after installation
**A:** Shell may not be updated with new PATH or aliases.

**Solutions:**
1. Restart terminal or source profile
2. Check if aliases were added: `alias | grep hyde`
3. Verify PATH includes new directories

### Q: UFW rules not applied
**A:** UFW service may not be active or rules may conflict.

**Solutions:**
1. Check UFW status: `sudo ufw status`
2. Enable UFW: `sudo ufw enable`
3. List rules: `sudo ufw show added`
4. Reset if needed: `sudo ufw --force reset`

## 🔍 Debug Mode

### Q: How do I get more information about errors?
**A:** Use debug mode for detailed output.

```bash
# Enable debug mode
hyde-ext install --debug

# Check specific component
hyde-ext install --debug --force
```

**Debug output includes:**
- Component loading details
- Network request information
- Command execution details
- File operation results

## 📁 File Locations

### Q: Where are components stored?
**A:** Components are cached locally after download.

**Key locations:**
- **Cache**: `~/.cache/hyde-ext/components/`
- **Configs**: Various locations in `~/.config/`
- **Scripts**: `~/.local/bin/hyde-scripts/`
- **Wallpapers**: `~/.config/hyde/wallpapers/hyde-ext/`

### Q: How do I manually clean up HyDE-Ext?
**A:** Remove cache and manually installed files.

```bash
# Remove cache
rm -rf ~/.cache/hyde-ext/

# Remove specific installations (be careful!)
rm -rf ~/.local/bin/hyde-scripts/
rm -rf ~/.config/hyde/wallpapers/hyde-ext/

# Remove shell modifications (check first!)
# Look for "HyDE-Ext" markers in ~/.zshrc or ~/.bashrc
```

## 🛠️ Development and Custom Components

### Q: Can I create my own components?
**A:** Yes, see [Creating Components](Creating-Components) for details.

### Q: How do I test custom components?
**A:** Place them in a local directory and reference by path.

```bash
# Create component in local directory
mkdir my-components
cp my-component.json my-components/

# Install using path reference
# Add "./my-components/my-component.json" to assets.meta
```

### Q: Why aren't my custom components trusted?
**A:** Only official Da4ndo/Hyde-Ext components are automatically trusted.

**Explanation:**
- Trust is determined by source verification
- Custom components require user confirmation
- This is a security feature, not a bug

---

**Need more help?**
- [GitHub Issues](https://github.com/Da4ndo/Hyde-Ext/issues) - Report bugs
- [GitHub Discussions](https://github.com/Da4ndo/Hyde-Ext/discussions) - Ask questions
- [Contributing](Contributing) - Help improve HyDE-Ext

*Last Updated: 2025-06-20* 