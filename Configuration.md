# Configuration Guide

This comprehensive guide covers all AntiCheatX configuration options. The main configuration file is located at `plugins/AntiCheatX/config.yml`.

## 📁 Configuration File Structure

```yaml
# AntiCheatX Configuration
prefix: "&8[&c&lAntiCheatX&8]"

welcomeMessage: { ... }
violations: { ... }
messages: { ... }
checks: { ... }
punishments: { ... }
logging: { ... }
```

## 🎨 General Settings

### Plugin Prefix

```yaml
# Plugin prefix used in all messages
prefix: "&8[&c&lAntiCheatX&8]"
```

**Customization Examples**:
```yaml
# Minimalist style
prefix: "&7[&cACX&7]"

# Colorful style
prefix: "&6[&4&lAnti&c&lCheat&6X&6]"

# Professional style
prefix: "&8[&bSecurity&8]"
```

### Welcome Message

```yaml
welcomeMessage:
  # Enable/disable welcome message
  enabled: true
  
  # Server name (empty = auto-detect)
  serverName: ""
  
  # Message format
  # Placeholders: %server%, %player%
  message: "&a%server% &fserver protected by using &8[&c&lAntiCheatX&8]"
  
  # Delay in ticks (20 ticks = 1 second)
  delay: 40
```

**Customization Examples**:
```yaml
# Disable welcome message
welcomeMessage:
  enabled: false

# Custom server branding
welcomeMessage:
  enabled: true
  serverName: "AwesomeCraft Network"
  message: "&6Welcome to &e%server%&6! &7Protected by AntiCheatX"
  delay: 60  # 3 second delay
```

## ⚠️ Violation Thresholds

Configure how many violations trigger punishments:

```yaml
violations:
  fly: 10              # Flying without permission
  speed: 8             # Movement speed hacks
  reach: 6             # Extended reach/attack range
  xray: 3              # X-ray/ore finding hacks
  irregularMovement: 8 # Impossible movement patterns
  killAura: 5          # Combat automation
  noFall: 5            # Fall damage prevention
  timer: 5             # Client tick manipulation
  scaffold: 5          # Automated block placement
```

### Recommended Thresholds by Server Type

#### Large Public Servers (100+ players)
```yaml
violations:
  fly: 15              # Higher threshold for lag compensation
  speed: 12
  reach: 8
  xray: 5              # More strict on X-ray
  irregularMovement: 12
  killAura: 8
  noFall: 8
  timer: 8
  scaffold: 8
```

#### Small Private Servers (1-20 players)
```yaml
violations:
  fly: 5               # Lower threshold, faster detection
  speed: 4
  reach: 3
  xray: 2              # Very strict
  irregularMovement: 4
  killAura: 3
  noFall: 3
  timer: 3
  scaffold: 3
```

#### Creative Servers
```yaml
violations:
  fly: 20              # Very high, creative builds may trigger
  speed: 15
  reach: 10
  xray: 1              # Still detect X-ray in survival areas
  irregularMovement: 15
  killAura: 8
  noFall: 15
  timer: 10
  scaffold: 15
```

## 💬 Message Configuration

### Alert Messages

```yaml
messages:
  # Admin alert format
  adminAlert: "&8[&c&lAntiCheatX&8] &f%player% &cmay be using &f%cheat% &c(&f%violations% violations&c)"
  
  # Player kick message
  kick: "&8[&c&lAntiCheatX&8] &cYou have been kicked for suspicious activity.\n&fReason: %cheat%\n\n&7If this is a mistake, please contact server staff."
  
  # Warning message
  warning: "&8[&c&lAntiCheatX&8] &cPlease disable any cheats or hacks you may be using."
  
  # Ban message
  ban: "&8[&c&lAntiCheatX&8] &cYou have been banned for using unfair advantages.\n&fReason: %cheat%\n&fDuration: %duration%\n\n&7If this is a mistake, please contact server staff."
```

### Message Placeholders

| Placeholder | Description | Example |
|------------|-------------|---------|
| `%player%` | Player name | "Steve" |
| `%cheat%` | Cheat type detected | "Fly", "Speed", "XRay" |
| `%violations%` | Current violation count | "5", "12" |
| `%duration%` | Ban duration | "60 minutes", "Permanent" |
| `%server%` | Server name | "AwesomeCraft" |

### Custom Message Examples

```yaml
# Professional server messages
messages:
  adminAlert: "&c[SECURITY] &f%player% &7flagged for &c%cheat% &7(&f%violations%&7)"
  kick: "&c&lSECURITY ALERT\n\n&7Your account was flagged for: &c%cheat%\n&7Please contact staff if this is an error."
  
# Friendly server messages
messages:
  adminAlert: "&6🛡️ &f%player% &emight be cheating &7(&c%cheat%&7)"
  warning: "&6⚠️ &eHey there! Please make sure you're playing fair! &6⚠️"
```

## 🔍 Detection System Configuration

### Fly Detection

```yaml
checks:
  fly:
    enabled: true
    # Maximum air time before triggering (milliseconds)
    maxAirTime: 1500
```

**Fine-tuning**:
```yaml
# Strict detection (competitive servers)
fly:
  enabled: true
  maxAirTime: 1000

# Relaxed detection (casual servers)
fly:
  enabled: true
  maxAirTime: 2500

# Disable for creative-heavy servers
fly:
  enabled: false
```

### Speed Detection

```yaml
checks:
  speed:
    enabled: true
    # Base movement speed (blocks per tick)
    baseMaxSpeed: 0.75
    # Sprint speed multiplier
    sprintMultiplier: 1.3
    # Speed effect multiplier per level
    speedEffectMultiplier: 0.2
```

**Advanced Configuration**:
```yaml
# Strict speed detection
speed:
  enabled: true
  baseMaxSpeed: 0.65        # Slightly lower base speed
  sprintMultiplier: 1.25    # Reduced sprint bonus
  speedEffectMultiplier: 0.15

# Relaxed for parkour servers
speed:
  enabled: true
  baseMaxSpeed: 0.9         # Higher base speed
  sprintMultiplier: 1.5     # More sprint tolerance
  speedEffectMultiplier: 0.3
```

### X-Ray Detection

```yaml
checks:
  xray:
    enabled: true
    # Ores considered valuable
    valuableOres:
      - DIAMOND_ORE
      - DEEPSLATE_DIAMOND_ORE
      - ANCIENT_DEBRIS
      - EMERALD_ORE
      - DEEPSLATE_EMERALD_ORE
      - GOLD_ORE
      - DEEPSLATE_GOLD_ORE
    
    # Blocks to mine before checking ratio
    miningSampleSize: 100
    
    # Violation threshold (valuable/total ratio)
    thresholdRatio: 0.10
    
    # Reset interval (seconds)
    detectionInterval: 1800
```

**Custom Ore Lists**:
```yaml
# Include all ores
valuableOres:
  - DIAMOND_ORE
  - DEEPSLATE_DIAMOND_ORE
  - EMERALD_ORE
  - DEEPSLATE_EMERALD_ORE
  - GOLD_ORE
  - DEEPSLATE_GOLD_ORE
  - IRON_ORE
  - DEEPSLATE_IRON_ORE
  - COPPER_ORE
  - DEEPSLATE_COPPER_ORE
  - COAL_ORE
  - DEEPSLATE_COAL_ORE
  - LAPIS_ORE
  - DEEPSLATE_LAPIS_ORE
  - REDSTONE_ORE
  - DEEPSLATE_REDSTONE_ORE
  - ANCIENT_DEBRIS

# Only precious ores
valuableOres:
  - DIAMOND_ORE
  - DEEPSLATE_DIAMOND_ORE
  - ANCIENT_DEBRIS
```

**Performance Tuning**:
```yaml
# High-performance servers
xray:
  miningSampleSize: 200      # Larger sample
  thresholdRatio: 0.15       # Higher threshold
  detectionInterval: 3600    # 1 hour intervals

# Small servers (more sensitive)
xray:
  miningSampleSize: 50       # Smaller sample
  thresholdRatio: 0.08       # Lower threshold
  detectionInterval: 900     # 15 minute intervals
```

### Combat Detection

```yaml
checks:
  killAura:
    enabled: true
    # Detects automated combat assistance
  
  reach:
    enabled: true
    # Maximum reach distance
    maxReach: 3.5
```

### Movement Detection

```yaml
checks:
  irregularMovement:
    enabled: true
    # Detects impossible movement patterns
  
  noFall:
    enabled: true
    # Detects fall damage prevention
  
  timer:
    enabled: true
    # Detects client tick manipulation
  
  scaffold:
    enabled: true
    # Detects automated block placement
```

## 🚨 Punishment Configuration

### Punishment Actions

```yaml
punishments:
  # Actions for each violation type
  actions:
    fly: KICK
    speed: KICK
    reach: KICK
    xray: BAN
    irregularMovement: KICK
    killAura: KICK
    noFall: KICK
    timer: KICK
    scaffold: KICK
  
  # Ban duration in minutes (0 = permanent)
  banDuration: 60
  
  # Reset violations after ban
  resetAfterBan: true
```

### Available Punishment Types

| Action | Description | When to Use |
|--------|-------------|-------------|
| `NONE` | No action, only log | Testing/monitoring mode |
| `WARN` | Send warning message | First-time offenders |
| `KICK` | Kick from server | Most movement/combat hacks |
| `BAN` | Temporary/permanent ban | Serious offenses like X-ray |

### Punishment Examples by Server Type

#### Strict Competitive Server
```yaml
punishments:
  actions:
    fly: BAN
    speed: BAN
    reach: BAN
    xray: BAN
    irregularMovement: BAN
    killAura: BAN
    noFall: KICK
    timer: BAN
    scaffold: BAN
  
  banDuration: 0           # Permanent bans
  resetAfterBan: false     # Keep violation history
```

#### Casual Community Server
```yaml
punishments:
  actions:
    fly: WARN
    speed: WARN
    reach: KICK
    xray: BAN
    irregularMovement: WARN
    killAura: KICK
    noFall: WARN
    timer: KICK
    scaffold: WARN
  
  banDuration: 1440        # 24 hour bans
  resetAfterBan: true      # Fresh start after ban
```

#### Educational/Learning Server
```yaml
punishments:
  actions:
    fly: NONE
    speed: NONE
    reach: WARN
    xray: KICK
    irregularMovement: NONE
    killAura: WARN
    noFall: NONE
    timer: WARN
    scaffold: NONE
  
  banDuration: 60          # Short bans for learning
  resetAfterBan: true
```

## 📊 Logging Configuration

### Basic Logging Settings

```yaml
logging:
  # Log to server console
  console: true
  
  # Log to file
  file: true
  
  # Log file location
  filePath: "logs/violations.log"
```

### Advanced Logging Configuration

```yaml
# Production server (minimal console spam)
logging:
  console: false           # Disable console logging
  file: true              # Keep file logging
  filePath: "logs/violations-%date%.log"  # Daily log files

# Development server (maximum visibility)
logging:
  console: true           # Enable console for debugging
  file: true
  filePath: "logs/debug-violations.log"

# Large server (performance focused)
logging:
  console: false          # Reduce server load
  file: true
  filePath: "logs/security.log"
```

## 🎛️ Server-Specific Configurations

### High-Performance Setup (1000+ players)

```yaml
# Optimized for performance
prefix: "&c[ACX]"

welcomeMessage:
  enabled: false          # Reduce join processing

violations:
  fly: 20
  speed: 15
  xray: 8
  killAura: 12
  irregularMovement: 15
  noFall: 10
  timer: 10
  scaffold: 12

checks:
  xray:
    miningSampleSize: 300
    thresholdRatio: 0.15
    detectionInterval: 7200  # 2 hours

logging:
  console: false
  file: true
```

### Creative Building Server

```yaml
violations:
  fly: 50                 # Very high tolerance
  speed: 30
  irregularMovement: 50
  scaffold: 30            # Builders place many blocks
  timer: 20
  noFall: 50

punishments:
  actions:
    fly: NONE             # Don't punish creative flying
    speed: WARN
    scaffold: NONE        # Allow rapid building
    irregularMovement: NONE
    xray: KICK            # Still catch X-ray in survival areas
    killAura: KICK
```

### PvP-Focused Server

```yaml
violations:
  killAura: 3             # Very strict combat detection
  reach: 2
  speed: 5
  timer: 3
  fly: 8

punishments:
  actions:
    killAura: BAN         # Zero tolerance for combat hacks
    reach: BAN
    speed: KICK
    timer: BAN
    xray: BAN

  banDuration: 0          # Permanent bans
```

### Survival Economy Server

```yaml
violations:
  xray: 2                 # Very strict on X-ray
  fly: 12
  speed: 10

checks:
  xray:
    miningSampleSize: 75  # Smaller sample for faster detection
    thresholdRatio: 0.08  # Lower threshold
    detectionInterval: 900 # 15 minutes

punishments:
  actions:
    xray: BAN             # Protect economy
    fly: KICK
    speed: KICK
```

## 🔧 Advanced Configuration Tips

### Reducing False Positives

```yaml
# Increase thresholds
violations:
  fly: 15                 # Instead of 10
  speed: 12               # Instead of 8

# Adjust detection sensitivity
checks:
  speed:
    baseMaxSpeed: 0.85    # Slightly higher tolerance
    sprintMultiplier: 1.4 # More sprint allowance
  
  fly:
    maxAirTime: 2000      # Allow longer air time
```

### Optimizing for Lag

```yaml
# Handle server lag better
violations:
  fly: 20                 # Higher tolerance during lag
  speed: 15
  timer: 15               # Timer checks affected by lag

checks:
  xray:
    detectionInterval: 3600 # Less frequent checks
```

### Custom Server Messages

```yaml
messages:
  adminAlert: "&c[ADMIN] &7%player% &ctriggered &7%cheat% &c(x%violations%)"
  kick: "&c&lYour account has been flagged\n\n&7Detected: &c%cheat%\n&7Appeal at: &bexample.com/appeal"
  warning: "&6&lWARNING: &eUnfair advantage detected!\n&7Disable any modifications immediately."
  ban: "&4&lACCOUNT SUSPENDED\n\n&7Reason: &c%cheat%\n&7Duration: &c%duration%\n&7Appeal: &bexample.com/appeal"
```

## 🔄 Configuration Validation

### Testing Your Configuration

1. **Syntax Check**: Use a [YAML validator](https://yamlchecker.com/)

2. **Reload Test**:
   ```
   /acx reload
   ```

3. **Status Check**:
   ```
   /acx status
   ```

4. **Performance Test**: Monitor `/tps` after changes

### Common Configuration Errors

#### YAML Syntax Errors
```yaml
# ❌ Wrong - Missing quotes around special characters
message: You've been kicked for %cheat%

# ✅ Correct - Quoted properly
message: "You've been kicked for %cheat%"
```

#### Invalid Thresholds
```yaml
# ❌ Wrong - Zero threshold disables detection
violations:
  fly: 0

# ✅ Correct - Minimum threshold of 1
violations:
  fly: 1
```

#### Performance Issues
```yaml
# ❌ Wrong - Too frequent checking
checks:
  xray:
    detectionInterval: 60    # Every minute is too often

# ✅ Correct - Reasonable interval
checks:
  xray:
    detectionInterval: 1800  # Every 30 minutes
```

## 📝 Configuration Templates

### Quick Start Template

```yaml
prefix: "&8[&c&lAntiCheatX&8]"

welcomeMessage:
  enabled: true
  serverName: "My Server"
  message: "&aWelcome to &e%server%&a! &7Protected by AntiCheatX"

violations:
  fly: 10
  speed: 8
  xray: 3
  killAura: 5
  irregularMovement: 8
  noFall: 5
  timer: 5
  scaffold: 5

punishments:
  actions:
    fly: KICK
    speed: KICK
    xray: BAN
    killAura: KICK
  banDuration: 60
  resetAfterBan: true

logging:
  console: true
  file: true
```

### Production Server Template

```yaml
prefix: "&7[&cSecurity&7]"

welcomeMessage:
  enabled: false

violations:
  fly: 15
  speed: 12
  xray: 5
  killAura: 8
  irregularMovement: 12
  noFall: 8
  timer: 8
  scaffold: 8

punishments:
  actions:
    fly: KICK
    speed: KICK
    xray: BAN
    killAura: BAN
  banDuration: 0
  resetAfterBan: false

logging:
  console: false
  file: true
  filePath: "logs/security-%date%.log"
```

## 🆘 Configuration Help

Need help with configuration? Check these resources:

1. **[Troubleshooting Guide](Troubleshooting)** - Common config issues
2. **[Performance Guide](Performance)** - Optimization tips
3. **[Best Practices](Best-Practices)** - Recommended settings
4. **[GitHub Discussions](https://github.com/teaminfinitydev/AntiCheatX/discussions)** - Community help

---

**Configuration complete?** Next, learn about **[Commands and Permissions](Commands-and-Permissions)** to manage your server effectively.