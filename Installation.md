# Installation Guide

This guide will walk you through installing AntiCheatX on your Minecraft Paper server.

## 📋 Prerequisites

Before installing AntiCheatX, ensure your server meets these requirements:

### Server Requirements
- **Minecraft Version**: 1.21.1
- **Server Software**: Paper (recommended) or Paper-compatible fork
- **Java Version**: 21 or higher
- **RAM**: Minimum 2GB available for AntiCheatX operations
- **Storage**: 50MB free space for plugin files and logs

### Recommended Setup
- **Server Software**: [Paper](https://papermc.io/downloads) for best performance
- **Java**: OpenJDK 21 or Oracle JDK 21
- **RAM**: 4GB+ for optimal performance on larger servers
- **CPU**: Modern multi-core processor

## 🔧 Installation Steps

### Step 1: Download AntiCheatX

1. Go to the [Releases page](https://github.com/teaminfinitydev/AntiCheatX/releases)
2. Download the latest `AntiCheatX-x.x.x.jar` file
3. Verify the file is not corrupted (check file size)

### Step 2: Install the Plugin

1. **Stop your server** completely
2. **Navigate** to your server's `plugins` folder
3. **Copy** the `AntiCheatX-x.x.x.jar` file into the `plugins` folder
4. **Start your server**

```bash
# Example server structure
server/
├── plugins/
│   ├── AntiCheatX-1.0.0.jar  ← Place the jar file here
│   └── other-plugins.jar
├── world/
├── server.jar
└── start.sh
```

### Step 3: Verify Installation

1. **Check server console** for successful loading:
   ```
   [INFO] [AntiCheatX] AntiCheatX v1.0.0 has been enabled!
   ```

2. **Check plugins folder** for generated files:
   ```
   plugins/
   ├── AntiCheatX/
   │   ├── config.yml       ← Configuration file
   │   └── logs/           ← Log directory
   │       └── violations.log
   └── AntiCheatX-1.0.0.jar
   ```

3. **Test plugin commands**:
   ```
   /acx status
   ```

## ⚙️ Initial Configuration

### Step 1: Basic Settings

Edit `plugins/AntiCheatX/config.yml`:

```yaml
# Essential settings for first-time setup
prefix: "&8[&c&lAntiCheatX&8]"

welcomeMessage:
  enabled: true
  serverName: "Your Server Name"  # Replace with your server name
  
violations:
  # Start with higher thresholds to avoid false positives
  fly: 15
  speed: 12
  xray: 5
  killAura: 8
```

### Step 2: Configure Punishments

Choose appropriate punishment levels:

```yaml
punishments:
  actions:
    fly: KICK          # Recommended for movement hacks
    speed: KICK
    xray: BAN          # Serious offense
    killAura: KICK
    
  banDuration: 60      # 60 minutes temporary ban
  resetAfterBan: true  # Reset violations after ban
```

### Step 3: Logging Setup

Configure logging for monitoring:

```yaml
logging:
  console: true        # Enable for initial testing
  file: true
  filePath: "logs/violations.log"
```

### Step 4: Reload Configuration

Apply your changes:
```
/acx reload
```

## 🔐 Permissions Setup

### Using a Permissions Plugin

If you use LuckPerms, PermissionsEx, or similar:

```yaml
# Give admin permissions
/lp user <username> permission set anticheatx.admin true
/lp user <username> permission set anticheatx.alerts true

# Create a staff group
/lp creategroup staff
/lp group staff permission set anticheatx.admin true
/lp group staff permission set anticheatx.alerts true
```

### Using Op-Only Setup

If you don't use a permissions plugin, the default `op` permissions will work:
- All operators automatically get `anticheatx.admin` and `anticheatx.alerts`
- Regular players have no special permissions

### Bypass Permissions

⚠️ **Use with caution!** Only give bypass permissions to trusted staff for testing:

```yaml
# Temporary bypass for testing
/lp user <trusted-admin> permission set anticheatx.bypass true

# Remove bypass when testing is complete
/lp user <trusted-admin> permission unset anticheatx.bypass
```

## 🧪 Testing Your Installation

### Step 1: Verify Basic Functionality

1. **Join your server** with a test account
2. **Check welcome message** appears (if enabled)
3. **Run admin commands**:
   ```
   /acx status
   /acx violations <playername>
   ```

### Step 2: Test Detection Systems

⚠️ **Do this on a test server first!**

1. **Enable creative mode** for testing:
   ```
   /gamemode creative
   ```

2. **Test fly detection**:
   - Switch to survival: `/gamemode survival`
   - Try to fly without permission
   - Should trigger violations after configured threshold

3. **Test speed detection**:
   - Use speed effects: `/effect give @s speed 60 10`
   - Move around normally (should not trigger)
   - Remove effects and test normal movement

### Step 3: Monitor Performance

1. **Check server TPS**:
   ```
   /tps
   ```

2. **Monitor console** for any errors or warnings

3. **Check plugin status**:
   ```
   /acx status
   ```

## 🚨 Common Installation Issues

### Plugin Not Loading

**Error**: "Could not load 'plugins/AntiCheatX-x.x.x.jar'"

**Solutions**:
1. Verify Java 21+ is installed: `java -version`
2. Check server software compatibility (use Paper)
3. Ensure file isn't corrupted (re-download)
4. Check file permissions on Linux: `chmod 644 AntiCheatX-x.x.x.jar`

### Configuration Errors

**Error**: "Invalid configuration file"

**Solutions**:
1. Check YAML syntax (use [YAML validator](https://yamlchecker.com/))
2. Restore default config: delete `config.yml` and restart
3. Check for special characters in strings

### Permission Errors

**Error**: "You don't have permission to use this command"

**Solutions**:
1. Verify you are server operator: `/op <username>`
2. Check permissions plugin configuration
3. Test with a fresh permissions setup

### High CPU Usage

**Symptoms**: Server lag, high TPS usage

**Solutions**:
1. Increase violation thresholds
2. Disable intensive checks temporarily
3. Reduce mining sample sizes for X-ray detection
4. Increase detection intervals

## 📊 Performance Monitoring

### Initial Performance Check

After installation, monitor these metrics:

1. **Server TPS**: Should remain above 19.5
2. **RAM Usage**: AntiCheatX typically uses 50-100MB
3. **CPU Usage**: Should be minimal (1-3% on modern hardware)

### Optimization Commands

```bash
# Check current plugin status
/acx status

# Monitor player violations
/acx violations <player>

# Check server performance
/tps
/plugins
```

## 🎯 Next Steps

Once installation is complete:

1. **[Configure Advanced Settings](Configuration)** - Customize for your server
2. **[Set Up Admin Tools](Commands-and-Permissions)** - Learn all commands
3. **[Optimize Performance](Performance)** - Fine-tune for your hardware
4. **[Monitor and Maintain](Best-Practices)** - Ongoing server management

## 🆘 Getting Help

Installation problems? Try these resources:

1. **[Troubleshooting Guide](Troubleshooting)** - Common solutions
2. **[FAQ](FAQ)** - Frequently asked questions
3. **[GitHub Issues](https://github.com/teaminfinitydev/AntiCheatX/issues)** - Report bugs
4. **[GitHub Discussions](https://github.com/teaminfinitydev/AntiCheatX/discussions)** - Community support

---

**Installation complete?** Great! Next, learn about **[Basic Configuration](Configuration)** to customize AntiCheatX for your server.