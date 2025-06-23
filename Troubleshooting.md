# Troubleshooting Guide

Quick solutions for common AntiCheatX problems. If you can't find your issue here, check the [FAQ](FAQ) or [create an issue](https://github.com/teaminfinitydev/AntiCheatX/issues).

## 🚨 Installation Problems

### Plugin Won't Load

**Error**: "Could not load AntiCheatX"

**Quick Fixes**:
1. Check Java version: `java -version` (need Java 21+)
2. Use Paper server, not Spigot or Bukkit
3. Re-download the plugin file
4. Check console for specific error messages

### Commands Don't Work

**Error**: "Unknown command" or "No permission"

**Quick Fixes**:
1. Make sure you're OP: `/op <your_username>`
2. Try the full command: `/anticheatx` instead of `/acx`
3. Check plugin loaded: `/plugins` (should show AntiCheatX in green)
4. Reload the plugin: `/acx reload`

## ⚠️ False Positives (Players Kicked Unfairly)

### Players Kicked for Flying

**Problem**: Legitimate players getting kicked for "Fly" violations

**Quick Fixes**:
```yaml
# In config.yml, increase fly threshold
violations:
  fly: 20          # Instead of 10

# Or increase air time tolerance
checks:
  fly:
    maxAirTime: 2500   # Instead of 1500
```

Then run `/acx reload`

### Players Kicked for Speed

**Problem**: Players kicked while running normally

**Quick Fixes**:
```yaml
# In config.yml
violations:
  speed: 15        # Instead of 8

checks:
  speed:
    baseMaxSpeed: 0.85    # Instead of 0.75
    sprintMultiplier: 1.4 # Instead of 1.3
```

### X-Ray False Positives

**Problem**: Legitimate miners flagged for X-ray

**Quick Fixes**:
```yaml
# In config.yml
violations:
  xray: 5          # Instead of 3

checks:
  xray:
    thresholdRatio: 0.15    # Instead of 0.10
    miningSampleSize: 200   # Instead of 100
```

## 🐌 Performance Issues

### Server Lagging After Installing AntiCheatX

**Quick Fixes**:

1. **Check server TPS**: `/tps` (should be 19.5+)

2. **Reduce detection frequency**:
```yaml
checks:
  xray:
    detectionInterval: 3600  # Check every hour instead of 30 minutes
```

3. **Increase violation thresholds** (less processing):
```yaml
violations:
  fly: 20
  speed: 15
  xray: 8
```

4. **Disable console logging**:
```yaml
logging:
  console: false
  file: true
```

### Too Many Log Messages

**Problem**: Console spam with violation messages

**Quick Fixes**:
```yaml
# In config.yml
logging:
  console: false    # Disable console spam
  file: true        # Keep file logging

# Or increase thresholds to reduce violations
violations:
  fly: 15
  speed: 12
```

## 🔧 Configuration Issues

### Config File Broken

**Error**: "Invalid configuration" or plugin won't start

**Quick Fixes**:
1. **Backup and delete** `config.yml` - plugin will create new one
2. **Check YAML syntax** at [yamlchecker.com](https://yamlchecker.com/)
3. **Common issues**:
   - Missing quotes around special characters
   - Wrong indentation (use spaces, not tabs)
   - Missing colons after keys

### Changes Not Taking Effect

**Problem**: Modified config but nothing changed

**Quick Fixes**:
1. **Save the file** properly
2. **Reload plugin**: `/acx reload`
3. **Check console** for reload errors
4. **Verify syntax**: Use YAML validator

## 🎮 Player Complaints

### "I'm Not Cheating But Got Kicked"

**Investigation Steps**:

1. **Check their violations**:
```
/acx violations <playername>
```

2. **Review what they were doing**:
   - Using speed potions?
   - In creative mode?
   - Server lagging?
   - Using elytra?

3. **Temporary fix**:
```yaml
# Double the thresholds temporarily
violations:
  fly: 20
  speed: 16
  xray: 6
```

4. **Give bypass permission** for testing:
```
/lp user <playername> permission set anticheatx.bypass true temp 1h
```

### Creative Mode Players Getting Kicked

**Problem**: Creative players flagged for flying/speed

**Quick Fixes**:
```yaml
# Increase creative-related thresholds
violations:
  fly: 50           # Very high for creative
  speed: 30
  scaffold: 30      # Allow fast building
  irregularMovement: 50

# Or set punishments to warnings only
punishments:
  actions:
    fly: WARN
    speed: WARN
    scaffold: NONE
```

## 🚦 Alert Issues

### Not Receiving Violation Alerts

**Problem**: Staff not getting notified of violations

**Quick Fixes**:
1. **Check permission**: `/lp user <staff> permission check anticheatx.alerts`
2. **Enable alerts**: `/acx alerts`
3. **Make sure you're online** (alerts only work for online players)
4. **Test with**: `/acx violations <active_player>`

### Too Many Alerts

**Problem**: Alert spam overwhelming staff

**Quick Fixes**:
```yaml
# Reduce alert frequency by increasing thresholds
violations:
  fly: 20
  speed: 15

# Or disable specific alerts
checks:
  fly:
    enabled: false    # Temporarily disable problematic checks
```

## 🔍 Detection Issues

### AntiCheatX Not Catching Obvious Cheaters

**Problem**: Known cheaters not being detected

**Quick Fixes**:

1. **Lower thresholds**:
```yaml
violations:
  fly: 5
  speed: 3
  killAura: 2
```

2. **Check if player has bypass**:
```
/lp user <player> permission check anticheatx.bypass
```

3. **Verify checks are enabled**:
```yaml
checks:
  fly:
    enabled: true
  speed:
    enabled: true
```

4. **Monitor manually**: Watch the player and use `/acx violations <player>`

### X-Ray Detection Not Working

**Problem**: X-ray cheaters not being caught

**Quick Fixes**:
```yaml
checks:
  xray:
    enabled: true
    thresholdRatio: 0.08      # Lower threshold (stricter)
    miningSampleSize: 50      # Smaller sample for faster detection
    detectionInterval: 900    # Check every 15 minutes
```

## 🆘 Emergency Quick Fixes

### Disable Everything Temporarily
```yaml
# If AntiCheatX is causing major issues
checks:
  fly:
    enabled: false
  speed:
    enabled: false
  xray:
    enabled: false
  killAura:
    enabled: false
  reach:
    enabled: false
  irregularMovement:
    enabled: false
  noFall:
    enabled: false
  timer:
    enabled: false
  scaffold:
    enabled: false
```

### Reset to Safe Defaults
```yaml
# Conservative settings that rarely cause false positives
violations:
  fly: 25
  speed: 20
  xray: 8
  killAura: 10
  reach: 10
  irregularMovement: 20
  noFall: 10
  timer: 15
  scaffold: 15

punishments:
  actions:
    fly: WARN
    speed: WARN
    xray: KICK
    killAura: WARN
```

### Monitoring Mode Only
```yaml
# Log violations but don't punish
punishments:
  actions:
    fly: NONE
    speed: NONE
    xray: NONE
    killAura: NONE
    reach: NONE
    irregularMovement: NONE
    noFall: NONE
    timer: NONE
    scaffold: NONE

logging:
  console: true
  file: true
```

## 📋 Quick Diagnostic Commands

```bash
# Check plugin status
/acx status

# Check player violations
/acx violations <player>

# Check server performance
/tps

# Reload after config changes
/acx reload

# Check if player has bypass
/lp user <player> permission check anticheatx.bypass

# Check plugin list
/plugins
```

## 🔄 When All Else Fails

1. **Stop the server**
2. **Backup your config**: `cp config.yml config.yml.backup`
3. **Delete config file**: Plugin will create fresh one
4. **Start server** and reconfigure from scratch
5. **Copy working settings** from backup as needed

## 📞 Getting Help

If these quick fixes don't work:

1. **Check the [FAQ](FAQ)** for detailed explanations
2. **Search [GitHub Issues](../../issues)** for similar problems
3. **Create a new issue** with:
   - Your exact error message
   - Your config.yml file
   - Server version and Java version
   - Steps to reproduce the problem

---

**Remember**: After any config change, always run `/acx reload` to apply changes!