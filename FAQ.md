# Frequently Asked Questions (FAQ)

This page answers the most common questions about AntiCheatX installation, configuration, and usage.

## 🚀 Installation & Setup

### Q: What Minecraft versions does AntiCheatX support?

**A:** AntiCheatX is designed for **Minecraft 1.21.1** running on **Paper** server software. While it may work on other Paper-compatible forks (like Purpur), Paper is recommended for optimal performance and compatibility.

### Q: Can I use AntiCheatX on Spigot or CraftBukkit?

**A:** AntiCheatX is specifically designed for Paper and uses Paper-specific optimizations. While basic functionality might work on Spigot, we strongly recommend using Paper for full compatibility and performance benefits.

### Q: What Java version do I need?

**A:** AntiCheatX requires **Java 21 or higher**. This matches the requirements for Minecraft 1.21.1 servers.

### Q: How much RAM does AntiCheatX use?

**A:** AntiCheatX typically uses 50-150MB of RAM depending on server size and configuration. For optimal performance, ensure your server has at least 2GB of total RAM available.

### Q: Does AntiCheatX work with other anti-cheat plugins?

**A:** While AntiCheatX can technically run alongside other anti-cheat plugins, this is not recommended as it can cause:
- Conflicting detections
- Performance issues
- False positives
- Confusing violation reports

Choose one anti-cheat solution and configure it properly rather than running multiple.

## ⚙️ Configuration & Customization

### Q: How do I reduce false positives?

**A:** False positives can be reduced by:

1. **Increasing violation thresholds**:
   ```yaml
   violations:
     fly: 15      # Instead of 10
     speed: 12    # Instead of 8
   ```

2. **Adjusting detection sensitivity**:
   ```yaml
   checks:
     speed:
       baseMaxSpeed: 0.85    # Higher tolerance
       sprintMultiplier: 1.4 # More sprint allowance
   ```

3. **Monitoring server performance** - lag can cause false positives
4. **Testing thoroughly** before going live

### Q: My players are getting kicked for legitimate gameplay. What should I do?

**A:** This indicates false positives. Try these steps:

1. **Check server TPS**: Use `/tps` - if below 18, optimize server performance first
2. **Review violation logs**: Check `plugins/AntiCheatX/logs/violations.log` for details
3. **Increase thresholds temporarily**: Double current thresholds while you investigate
4. **Test specific scenarios**: Reproduce the conditions that cause false kicks
5. **Adjust configuration**: Fine-tune settings based on your findings

### Q: How do I configure AntiCheatX for a creative server?

**A:** For creative servers, use these settings:

```yaml
violations:
  fly: 50              # Very high tolerance
  speed: 30
  scaffold: 30         # Allow rapid building
  irregularMovement: 50
  noFall: 50

punishments:
  actions:
    fly: NONE          # Don't punish creative flying
    speed: WARN
    scaffold: NONE     # Allow building
    xray: KICK         # Still catch X-ray in survival areas
```

### Q: Can I have different settings for different worlds?

**A:** Currently, AntiCheatX uses global settings for all worlds. However, you can:

1. **Use bypass permissions** for specific worlds via a permissions plugin
2. **Configure checks** to be less strict globally
3. **Monitor specific worlds** more carefully with staff

World-specific configuration is planned for future updates.

## 🔐 Permissions & Commands

### Q: How do I give my staff access to AntiCheatX commands?

**A:** For LuckPerms:

```bash
# Create staff group
/lp creategroup staff

# Give permissions
/lp group staff permission set anticheatx.admin true
/lp group staff permission set anticheatx.alerts true

# Add user to group
/lp user <username> parent add staff
```

For other permission plugins, grant these permissions:
- `anticheatx.admin` - For commands
- `anticheatx.alerts` - For violation alerts

### Q: What does the bypass permission do and should I use it?

**A:** The `anticheatx.bypass` permission completely disables all anti-cheat checks for a player.

**Use cases**:
- Testing detection systems
- Temporary staff debugging
- Event setup (flying for builds)

**⚠️ Security Warning**: This permission should be:
- Given only to absolutely trusted administrators
- Removed immediately after testing
- Never given permanently
- Monitored carefully

### Q: Why am I not receiving violation alerts?

**A:** Check these common issues:

1. **Permission**: Ensure you have `anticheatx.alerts` permission
2. **Toggle status**: Use `/acx alerts` to enable alerts
3. **Join the server**: Alerts only work for online players
4. **Check configuration**: Verify alerts are enabled in config

## 🔍 Detection Systems

### Q: How does X-ray detection work?

**A:** AntiCheatX uses advanced statistical analysis:

1. **Tracks mining ratios**: Monitors valuable ore vs. total blocks mined
2. **Pattern analysis**: Detects direct tunneling to ores
3. **Statistical validation**: Compares against normal mining patterns
4. **Context awareness**: Considers legitimate mining strategies

Normal players typically find 1-5% valuable ores. AntiCheatX flags ratios above 10% by default.

### Q: Can AntiCheatX detect all types of cheats?

**A:** AntiCheatX detects many common cheat types:

✅ **Detected**:
- Fly/Hover hacks
- Speed hacks
- X-ray/Ore finders
- KillAura/Combat hacks
- Reach hacks
- NoFall hacks
- Timer manipulation
- Scaffold hacks
- Irregular movement

❌ **Not Detected**:
- Advanced visual modifications (shaders, minimaps)
- Some inventory/item hacks
- Chat/social modifications
- Client-side only modifications that don't affect gameplay

### Q: Why do violations reset/decay over time?

**A:** Violation decay prevents permanent punishment for temporary issues:

- **Legitimate anomalies**: Network lag, server hiccups
- **Learning behavior**: New players learning game mechanics
- **Temporary issues**: One-time client problems
- **Fair treatment**: Focus on consistent patterns, not isolated incidents

Violations decrease gradually when players show normal behavior for 5+ minutes.

### Q: How accurate is AntiCheatX?

**A:** AntiCheatX maintains high accuracy through:

- **98%+ accuracy rate** in typical configurations
- **Multiple confirmation system** before flagging violations
- **Context-aware detection** that considers game state
- **Progressive violation system** that requires patterns, not single events

Accuracy improves with proper configuration and server optimization.

## 🚨 Troubleshooting

### Q: AntiCheatX isn't loading. What should I check?

**A:** Common solutions:

1. **Java version**: Ensure Java 21+ is installed (`java -version`)
2. **Server software**: Verify you're using Paper, not vanilla/Spigot
3. **File integrity**: Re-download the plugin if file might be corrupted
4. **Console errors**: Check server console for specific error messages
5. **Dependencies**: Ensure no missing dependencies

### Q: The plugin is causing server lag. How can I fix this?

**A:** Performance optimization steps:

1. **Check server specs**: Ensure adequate RAM and CPU
2. **Reduce check frequency**:
   ```yaml
   checks:
     xray:
       detectionInterval: 3600  # Check less frequently
   ```
3. **Increase thresholds**: Higher thresholds = less processing
4. **Disable intensive checks temporarily**:
   ```yaml
   checks:
     xray:
       enabled: false
   ```
5. **Monitor TPS**: Use `/tps` to identify performance bottlenecks

### Q: Players are complaining about being kicked unfairly. What should I do?

**A:** Investigation steps:

1. **Gather information**: Get specific examples from players
2. **Check logs**: Review violation logs for patterns
3. **Test scenarios**: Reproduce the reported conditions
4. **Monitor server health**: Check TPS and performance
5. **Adjust settings**: Increase thresholds for problematic detections
6. **Communicate**: Keep players informed about changes

### Q: How do I completely disable a specific check?

**A:** To disable any detection system:

```yaml
checks:
  fly:
    enabled: false    # Disables fly detection
  speed:
    enabled: false    # Disables speed detection
  xray:
    enabled: false    # Disables X-ray detection
```

Remember to `/acx reload` after making changes.

## 📊 Monitoring & Maintenance

### Q: How often should I check AntiCheatX logs?

**A:** Recommended monitoring schedule:

- **Daily**: Quick `/acx status` check
- **Weekly**: Review violation logs for patterns
- **Monthly**: Analyze trends and adjust configuration
- **Quarterly**: Comprehensive review and optimization

### Q: What should I do if I suspect someone is cheating but AntiCheatX hasn't caught them?

**A:** Investigation steps:

1. **Check violation levels**: `/acx violations <player>`
2. **Monitor actively**: Enable alerts and watch the player
3. **Review settings**: Ensure appropriate sensitivity for the cheat type
4. **Manual observation**: Sometimes manual monitoring is needed
5. **Consider other evidence**: Video evidence, player reports, etc.

### Q: How do I backup my AntiCheatX configuration?

**A:** Important files to backup:

```bash
# Essential files
plugins/AntiCheatX/config.yml       # Main configuration
plugins/AntiCheatX/logs/            # Violation logs (optional)

# Backup command example
cp -r plugins/AntiCheatX/ backups/AntiCheatX-$(date +%Y%m%d)/
```

### Q: Can I migrate from another anti-cheat plugin?

**A:** Migration steps:

1. **Backup everything**: Save current configurations and data
2. **Document current settings**: Note violation thresholds and punishment types
3. **Disable old plugin**: Stop the previous anti-cheat
4. **Install AntiCheatX**: Follow normal installation process
5. **Configure similarly**: Match previous settings as closely as possible
6. **Test thoroughly**: Verify everything works as expected
7. **Monitor closely**: Watch for any issues during transition

## 🔄 Updates & Compatibility

### Q: How do I update AntiCheatX?

**A:** Update process:

1. **Backup configuration**: Save your `config.yml`
2. **Download new version**: Get latest release
3. **Stop server**: Shut down completely
4. **Replace jar file**: Overwrite old plugin file
5. **Start server**: AntiCheatX will handle any config updates
6. **Check configuration**: Verify settings are preserved
7. **Test functionality**: Ensure everything works correctly

### Q: Will my configuration be preserved during updates?

**A:** Yes, AntiCheatX preserves your configuration during updates. However:

- **Always backup** before updating
- **New options** may be added with default values
- **Deprecated options** will be noted in changelogs
- **Manual review** recommended after major updates

### Q: How do I know if a new version is available?

**A:** Stay updated through:

- **GitHub Releases**: Watch the repository for new releases
- **Server console**: Some versions may include update notifications
- **Community**: Discord/forum announcements
- **Manual checking**: Periodically check the releases page

## 🆘 Getting Additional Help

### Q: Where can I get support if my question isn't answered here?

**A:** Support resources:

1. **GitHub Issues**: Report bugs and technical problems
2. **GitHub Discussions**: Community support and questions
3. **Documentation**: Comprehensive wiki guides
4. **Server Console**: Check for error messages and warnings

### Q: How do I report a bug?

**A:** When reporting bugs, include:

1. **AntiCheatX version**: From `/acx status`
2. **Server software**: Paper version and build
3. **Java version**: From `java -version`
4. **Error messages**: Full console output
5. **Steps to reproduce**: Exact steps to trigger the issue
6. **Configuration**: Your `config.yml` (remove sensitive info)

### Q: Can I request new features?

**A:** Yes! Feature requests are welcome:

1. **Check existing requests**: Search GitHub issues first
2. **Describe the feature**: Clear, detailed description
3. **Explain use case**: Why it would be useful
4. **Consider implementation**: How it might work

### Q: Is commercial support available?

**A:** AntiCheatX is open-source with community support. For specific commercial needs:

- **Custom development**: Contact the development team
- **Priority support**: May be available for server networks
- **Training**: Server administration training possible

---

**Still have questions?** 

- 📖 **Check the full wiki** for detailed guides
- 🐛 **Report issues** on GitHub Issues
- 💬 **Join discussions** on GitHub Discussions
- 📧 **Contact developers** for specific needs

*This FAQ is regularly updated. Last updated: June 2025*