# Welcome to the AntiCheatX Wiki

![AntiCheatX Logo](https://img.shields.io/badge/AntiCheatX-v1.0.0-brightgreen?style=for-the-badge)

Welcome to the comprehensive documentation for **AntiCheatX**, a powerful anti-cheat plugin for Minecraft Paper servers. This wiki contains everything you need to install, configure, and optimize AntiCheatX for your server.

## 🚀 Quick Start

New to AntiCheatX? Start here:

1. **[Installation Guide](Installation)** - Get AntiCheatX up and running
2. **[Basic Configuration](Configuration)** - Essential settings for your server
3. **[Commands and Permissions](Commands-and-Permissions)** - Admin tools overview
4. **[First Steps](Getting-Started)** - Recommended initial setup

## 📚 Documentation Sections

### Core Documentation
- **[Installation](Installation)** - Complete installation instructions
- **[Configuration](Configuration)** - Detailed configuration guide
- **[Commands and Permissions](Commands-and-Permissions)** - All commands and permission nodes
- **[Getting Started](Getting-Started)** - Step-by-step setup guide

### Anti-Cheat Features
- **[Detection Systems](Detection-Systems)** - Overview of all detection methods
- **[Fly Detection](Detection-Fly)** - Flying and hovering prevention
- **[Speed Detection](Detection-Speed)** - Movement speed monitoring
- **[X-Ray Detection](Detection-XRay)** - Advanced ore mining analysis
- **[Combat Detection](Detection-Combat)** - KillAura and reach checks
- **[Movement Detection](Detection-Movement)** - Irregular movement patterns
- **[Miscellaneous Checks](Detection-Misc)** - NoFall, Timer, and Scaffold

### Advanced Topics
- **[Performance Optimization](Performance)** - Optimize for your server
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[API Documentation](API)** - For developers
- **[Best Practices](Best-Practices)** - Recommended server configurations

### Support & Development
- **[FAQ](FAQ)** - Frequently asked questions
- **[Changelog](Changelog)** - Version history and updates
- **[Contributing](Contributing)** - How to contribute to the project
- **[Support](Support)** - Getting help

## 🎯 Popular Pages

The most visited pages in our wiki:

1. **[Installation Guide](Installation)** - Essential first step
2. **[X-Ray Detection Configuration](Detection-XRay)** - Most requested feature
3. **[Performance Optimization](Performance)** - Keep your server running smoothly
4. **[Troubleshooting False Positives](Troubleshooting#false-positives)** - Common admin concern
5. **[Commands Reference](Commands-and-Permissions)** - Quick command lookup

## 🔧 Configuration Quick Reference

### Essential Settings
```yaml
# Violation thresholds (recommended starting values)
violations:
  fly: 10
  speed: 8
  xray: 3
  killAura: 5

# Punishment actions
punishments:
  actions:
    fly: KICK
    speed: KICK
    xray: BAN
```

### Performance Settings
```yaml
# Optimize for large servers
checks:
  xray:
    detectionInterval: 3600  # 1 hour
    miningSampleSize: 200
  
logging:
  console: false  # Reduce console spam
  file: true
```

## 🚨 Important Notes

### Before You Start
- **Backup your server** before installing any new plugins
- **Test thoroughly** on a development server first
- **Review all settings** before going live
- **Monitor performance** after installation

### Compatibility
- **Minecraft Version**: 1.21.1
- **Server Software**: Paper (recommended)
- **Java Version**: 21 or higher
- **RAM**: Minimum 2GB for AntiCheatX operations

## 🆘 Need Help?

Can't find what you're looking for? Here are your options:

1. **Search this wiki** using the search box above
2. **Check our [FAQ](FAQ)** for common questions
3. **Visit our [Troubleshooting](Troubleshooting)** page
4. **Create an issue** on our [GitHub Issues](https://github.com/your-repo/issues) page
5. **Join the discussion** on our [GitHub Discussions](https://github.com/your-repo/discussions)

## 📖 Wiki Navigation

Use the sidebar to navigate through all documentation sections. Each page includes:
- **Table of contents** for quick navigation
- **Code examples** with syntax highlighting
- **Screenshots** and visual guides where helpful
- **Cross-references** to related topics
- **Troubleshooting tips** for common issues

## 🔄 Staying Updated

This wiki is regularly updated with new features, configuration options, and troubleshooting information. To stay current:

- **Watch** the GitHub repository for updates
- **Check the [Changelog](Changelog)** for new versions
- **Review updated pages** after plugin updates

---

**Ready to get started?** Head to our **[Installation Guide](Installation)** to begin your AntiCheatX journey!

*This wiki is maintained by the AntiCheatX development team. Last updated: $(date)*