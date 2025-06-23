# Commands and Permissions

This guide covers all AntiCheatX commands, permissions, and administrative tools for managing your anti-cheat system.

## 🎮 Commands Overview

All AntiCheatX commands use the base command `/acx` (or `/anticheatx` as an alias).

### Quick Reference

| Command | Permission | Description |
|---------|------------|-------------|
| `/acx` | `anticheatx.admin` | Show help menu |
| `/acx reload` | `anticheatx.admin` | Reload plugin configuration |
| `/acx status` | `anticheatx.admin` | Display plugin status |
| `/acx violations <player>` | `anticheatx.admin` | Show player violation levels |
| `/acx alerts` | `anticheatx.admin` | Toggle violation alerts |

## 📋 Detailed Command Reference

### `/acx` - Help Menu

**Permission**: `anticheatx.admin`  
**Description**: Shows the main help menu with all available commands.

```
/acx
```

**Output**:
```
=== [AntiCheatX] Commands ===
/acx reload - Reload the entire plugin
/acx status - Show plugin status
/acx violations <player> - Show player violations
/acx alerts - Toggle violation alerts
```

### `/acx reload` - Reload Plugin

**Permission**: `anticheatx.admin`  
**Description**: Reloads the entire plugin configuration without restarting the server.

```
/acx reload
```

**What it does**:
- Unregisters all event listeners
- Reloads `config.yml` from disk
- Re-registers event listeners
- Restarts scheduled tasks
- Preserves player data and violation levels

**Output Examples**:
```
[AntiCheatX] Plugin successfully reloaded!
[AntiCheatX] Error reloading plugin. Check console for details.
```

**Use cases**:
- After modifying `config.yml`
- Applying new violation thresholds
- Changing punishment settings
- Updating detection parameters

### `/acx status` - Plugin Status

**Permission**: `anticheatx.admin`  
**Description**: Displays comprehensive plugin status and configuration summary.

```
/acx status
```

**Output**:
```
=== [AntiCheatX] Status ===
Version: 1.0.0
Players monitored: 15
Welcome message: Enabled
Server name: AwesomeCraft
Thresholds:
 - Fly: 10
 - Speed: 8
 - Reach: 6
 - XRay: 3
 - Irregular Movement: 8
 - KillAura: 5
 - NoFall: 5
 - Timer: 5
 - Scaffold: 5
```

**Information included**:
- Plugin version
- Number of players being monitored
- Welcome message status
- Configured server name
- All violation thresholds
- Active detection systems

### `/acx violations <player>` - Player Violations

**Permission**: `anticheatx.admin`  
**Description**: Shows detailed violation information for a specific player.

```
/acx violations Steve
/acx violations <player>
```

**Output**:
```
=== [AntiCheatX] Violations for Steve ===
Fly: 3
Speed: 0
Reach: 1
XRay: 0
Irregular Movement: 2
KillAura: 0
NoFall: 0
Timer: 0
Scaffold: 1
Mining Stats: 12 valuable ores out of 156 total blocks (7.69%)
```

**Color coding**:
- 🟢 **Green (0)**: No violations
- 🟡 **Yellow (1-threshold/2)**: Low violations
- 🟠 **Red (threshold/2-threshold)**: Warning level
- 🔴 **Dark Red (≥threshold)**: Punishment level

**Information included**:
- Current violation levels for all check types
- Mining statistics (if player has mined blocks)
- Valuable ore ratio for X-ray detection

### `/acx alerts` - Toggle Alerts

**Permission**: `anticheatx.admin`  
**Description**: Toggles violation alerts on/off for the executing player.

```
/acx alerts
```

**Output**:
```
[AntiCheatX] Alerts enabled.
[AntiCheatX] Alerts disabled.
```

**Note**: Only works for players (not console). Alerts are automatically enabled for players with `anticheatx.alerts` permission when they join.

## 🔐 Permissions System

### Permission Nodes

| Permission | Default | Description |
|------------|---------|-------------|
| `anticheatx.admin` | `op` | Administrative commands access |
| `anticheatx.alerts` | `op` | Receive violation alerts |
| `anticheatx.bypass` | `false` | Bypass all anti-cheat checks |

### Permission Details

#### `anticheatx.admin`

**Default**: Operators (`op`)  
**Description**: Grants access to all administrative commands.

**Included permissions**:
- `/acx` command and all subcommands
- Plugin reload capability
- Player violation viewing
- Status monitoring

**Who should have this**:
- Server owners
- Senior administrators
- Trusted moderators

#### `anticheatx.alerts`

**Default**: Operators (`op`)  
**Description**: Enables receiving real-time violation alerts.

**Features**:
- Automatic alert notifications
- Real-time violation updates
- Administrative monitoring capability
- Toggle alerts on/off individually

**Who should have this**:
- Active moderators
- Staff members monitoring gameplay
- Anti-cheat specialists

#### `anticheatx.bypass`

**Default**: `false` (no one)  
**Description**: Completely bypasses all anti-cheat detection.

**⚠️ Critical Warning**: This permission should be used **extremely carefully**!

**Legitimate uses**:
- Testing detection systems
- Temporary staff debugging
- Event setup (flying for builds)
- Plugin compatibility testing

**Security considerations**:
- Only give to absolutely trusted administrators
- Remove immediately after testing
- Monitor who has this permission
- Consider temporary grants only

## 🛠️ Setting Up Permissions

### Using LuckPerms

#### Basic Staff Setup
```bash
# Create staff group
/lp creategroup staff

# Give admin permissions
/lp group staff permission set anticheatx.admin true
/lp group staff permission set anticheatx.alerts true

# Add user to staff group
/lp user <username> parent add staff
```

#### Individual User Setup
```bash
# Give specific user admin access
/lp user <username> permission set anticheatx.admin true
/lp user <username> permission set anticheatx.alerts true

# Temporary bypass permission (for testing)
/lp user <username> permission set anticheatx.bypass true server survival temp 1h
```

#### Advanced Group Structure
```bash
# Create hierarchy
/lp creategroup moderator
/lp creategroup admin
/lp creategroup owner

# Moderator - alerts only
/lp group moderator permission set anticheatx.alerts true

# Admin - full access
/lp group admin permission set anticheatx.admin true
/lp group admin permission set anticheatx.alerts true
/lp group admin parent add moderator

# Owner - includes bypass for testing
/lp group owner parent add admin
# (bypass given individually when needed)
```

### Using PermissionsEx

```yaml
# In permissions.yml
groups:
  staff:
    permissions:
      - anticheatx.admin
      - anticheatx.alerts
    
  moderator:
    permissions:
      - anticheatx.alerts
    
users:
  admin_username:
    permissions:
      - anticheatx.admin
      - anticheatx.alerts
```

### Using GroupManager

```yaml
# In groups.yml
groups:
  Staff:
    permissions:
      - anticheatx.admin
      - anticheatx.alerts
  
  Moderator:
    permissions:
      - anticheatx.alerts
```

### Op-Only Setup (No Permissions Plugin)

If you don't use a permissions plugin:

```bash
# Give operator status
/op <username>

# Operators automatically get:
# - anticheatx.admin
# - anticheatx.alerts

# For bypass (use sparingly):
# Temporarily add bypass permission in config or give creative mode
```

## 📊 Administrative Workflows

### Daily Monitoring Routine

```bash
# 1. Check plugin status
/acx status

# 2. Review high-violation players
/acx violations <suspicious_player>

# 3. Monitor overall server health
/tps
```

### Investigating Suspected Cheaters

```bash
# 1. Check violation levels
/acx violations <player>

# 2. Enable alerts if not already active
/acx alerts

# 3. Monitor player in real-time
# (Watch for alert messages)

# 4. Review log files
# Check plugins/AntiCheatX/logs/violations.log
```

### Configuration Changes

```bash
# 1. Edit config file
# nano plugins/AntiCheatX/config.yml

# 2. Test configuration syntax
# Use online YAML validator

# 3. Reload plugin
/acx reload

# 4. Verify changes
/acx status
```

### Testing Detection Systems

⚠️ **Only on test servers or with extreme caution!**

```bash
# 1. Give yourself bypass permission temporarily
/lp user <your_username> permission set anticheatx.bypass true temp 10m

# 2. Test detection systems
# (Use creative mode, speed effects, etc.)

# 3. Remove bypass permission
/lp user <your_username> permission unset anticheatx.bypass

# 4. Check that detection works normally
/acx violations <test_player>
```

## 🚨 Alert System

### Understanding Alerts

Violation alerts appear in chat for players with `anticheatx.alerts` permission:

```
[AntiCheatX] Steve may be using Fly (5 violations)
[AntiCheatX] Alex may be using Speed (8 violations)
[AntiCheatX] Player123 may be using XRay (3 violations)
```

### Alert Frequency

Alerts are sent:
- Every 3 violations for most checks
- When violation threshold is reached
- For immediate severe violations

### Managing Alert Spam

```yaml
# In config.yml - reduce alert frequency
# Increase violation thresholds:
violations:
  fly: 15    # Instead of 10
  speed: 12  # Instead of 8

# Or disable console logging:
logging:
  console: false
  file: true
```

## 🔧 Troubleshooting Commands

### Permission Issues

```bash
# Check if player has permission
/lp user <player> permission check anticheatx.admin

# List all permissions for user
/lp user <player> permission info

# Test permission in-game
/acx status  # Should work if you have admin permission
```

### Plugin Not Responding

```bash
# Check if plugin is loaded
/plugins

# Check for errors
/acx status

# Try reload
/acx reload

# Check server console for errors
```

### Command Not Working

1. **Verify permission**: `/lp user <you> permission check anticheatx.admin`
2. **Check spelling**: Use `/acx` not `/anticheat`
3. **Try alias**: `/anticheatx` instead of `/acx`
4. **Check console**: Look for error messages

## 📝 Command Examples in Practice

### Scenario: Investigating a Report

```bash
# Player "SuspiciousUser" reported for flying
/acx violations SuspiciousUser

# Output shows:
# Fly: 12 (high violations)
# Speed: 3
# Other: low violations

# Enable alerts to monitor
/acx alerts

# Check plugin is working
/acx status
```

### Scenario: Server Maintenance

```bash
# Before making config changes
/acx status  # Record current settings

# Edit config file
# nano plugins/AntiCheatX/config.yml

# Reload configuration
/acx reload

# Verify changes applied
/acx status  # Compare with previous output
```

### Scenario: Training New Staff

```bash
# Give trainee monitoring permission only
/lp user <trainee> permission set anticheatx.alerts true

# Show them how to check violations
/acx violations <active_player>

# Later, give full admin access
/lp user <trainee> permission set anticheatx.admin true
```

## 🎯 Best Practices

### Command Usage Guidelines

1. **Regular Monitoring**: Check `/acx status` daily
2. **Investigate Violations**: Use `/acx violations` for suspicious players
3. **Careful Reloading**: Always test config before `/acx reload`
4. **Alert Management**: Toggle alerts based on activity level
5. **Document Changes**: Note what config changes you make

### Security Best Practices

1. **Limit Admin Access**: Only give `anticheatx.admin` to trusted staff
2. **Monitor Bypass Usage**: Never leave `anticheatx.bypass` permanently
3. **Regular Permission Audits**: Review who has what permissions
4. **Log Command Usage**: Monitor who uses admin commands
5. **Backup Configs**: Save working configurations

## 🆘 Getting Help

Command or permission issues? Try these resources:

1. **[Troubleshooting Guide](Troubleshooting)** - Common command problems
2. **[FAQ](FAQ)** - Frequently asked questions
3. **[Configuration Guide](Configuration)** - Settings help
4. **[GitHub Issues](https://github.com/teaminfinitydev/AntiCheatX/issues)** - Report bugs
5. **[GitHub Discussions](https://github.com/teaminfinitydev/AntiCheatX/discussions)** - Community support

---

**Ready to manage your server?** Next, learn about **[Detection Systems](Detection-Systems)** to understand how AntiCheatX works.