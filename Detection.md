# Detection Systems Overview

AntiCheatX employs multiple sophisticated detection systems to identify various forms of cheating. This page provides an overview of all detection methods and how they work together.

## 🔍 Detection Categories

### Movement-Based Detection
- **[Fly Detection](Detection-Fly)** - Prevents unauthorized flight
- **[Speed Detection](Detection-Speed)** - Monitors movement velocity
- **[Irregular Movement](Detection-Movement)** - Catches impossible movements

### Combat-Based Detection
- **[KillAura Detection](Detection-Combat)** - Identifies automated combat
- **[Reach Detection](Detection-Combat)** - Prevents extended attack range

### World Interaction Detection
- **[X-Ray Detection](Detection-XRay)** - Advanced ore mining analysis
- **[Scaffold Detection](Detection-Misc)** - Suspicious block placement

### Client Manipulation Detection
- **[Timer Detection](Detection-Misc)** - Client tick rate manipulation
- **[NoFall Detection](Detection-Misc)** - Fall damage prevention

## 🧠 How Detection Works

### Multi-Layer Approach

AntiCheatX uses a multi-layer detection system:

```
1. Real-time Monitoring → 2. Pattern Analysis → 3. Violation Accumulation → 4. Punishment
```

#### Layer 1: Real-time Monitoring
- Continuous event listening
- Movement tracking
- Action pattern recording
- Physics validation

#### Layer 2: Pattern Analysis
- Statistical analysis of player behavior
- Comparison with normal gameplay patterns
- Context-aware detection (game mode, effects, etc.)
- False positive reduction algorithms

#### Layer 3: Violation Accumulation
- Progressive violation counting
- Decay system for temporary infractions
- Threshold-based escalation
- Context preservation across sessions

#### Layer 4: Punishment System
- Configurable punishment actions
- Graduated response system
- Administrative alerts
- Comprehensive logging

### Detection Philosophy

AntiCheatX follows these core principles:

#### Accuracy over Speed
- **Multiple confirmations** before flagging violations
- **Context awareness** to reduce false positives
- **Statistical validation** of suspicious behavior
- **Progressive escalation** rather than instant bans

#### Non-Intrusive Operation
- **Never modifies player movement** during detection
- **Minimal server performance impact**
- **Preserves normal gameplay experience**
- **Background operation** invisible to legitimate players

#### Adaptive Learning
- **Violation decay** for occasional anomalies
- **Pattern recognition** improves over time
- **Server-specific tuning** capabilities
- **Continuous refinement** of detection algorithms

## 📊 Detection System Details

### Fly Detection

**What it detects**:
- Unauthorized hovering in air
- Vertical movement without jump physics
- Extended air time without valid cause
- Creative-style flying in survival mode

**How it works**:
```java
// Simplified detection logic
if (!player.isOnGround() && !hasValidReason()) {
    trackAirTime();
    if (airTime > threshold && !hasUpwardMovement()) {
        incrementViolation();
    }
}
```

**Bypass conditions**:
- Creative/Spectator game mode
- Flight permission enabled
- Elytra usage
- Water/lava interaction
- Climbing (ladders, vines)

### Speed Detection

**What it detects**:
- Movement faster than physics allow
- Ignoring speed effect calculations
- Bypassing sprint limitations
- Teleportation-like movement

**How it works**:
```java
// Calculate maximum allowed speed
double maxSpeed = baseSpeed;
if (player.isSprinting()) maxSpeed *= sprintMultiplier;
if (hasSpeedEffect()) maxSpeed *= (1 + effectLevel * multiplier);

// Check actual movement
if (actualDistance > maxSpeed) {
    incrementViolation();
}
```

**Considerations**:
- Potion effects (Speed, Slowness)
- Vehicle usage
- Ice/slime block physics
- Server lag compensation

### X-Ray Detection

**What it detects**:
- Unnatural ore discovery patterns
- Direct tunneling to valuable blocks
- Impossible mining efficiency
- Statistical anomalies in ore ratios

**How it works**:
```java
// Track mining statistics
totalBlocks++;
if (isValuableOre(block)) {
    valuableBlocks++;
    
    // Check ratio
    double ratio = valuableBlocks / totalBlocks;
    if (ratio > threshold && totalBlocks > sampleSize) {
        incrementViolation();
    }
}
```

**Advanced features**:
- Pattern analysis for direct tunneling
- World generation awareness
- Branch mining detection
- False positive reduction for legitimate strip mining

### Combat Detection (KillAura/Reach)

**What it detects**:
- Inhuman attack frequencies
- Impossible target switching
- Extended attack range
- Automated combat patterns

**How it works**:
```java
// Attack rate detection
long attackInterval = currentTime - lastAttackTime;
if (attackInterval < humanReactionTime) {
    incrementViolation();
}

// Reach detection
double distance = attacker.getLocation().distance(target.getLocation());
if (distance > maxReach) {
    incrementViolation();
}
```

**Considerations**:
- Lag compensation
- Hit registration timing
- Player movement during attacks
- Multi-target scenarios

## ⚙️ Configuration Impact

### Sensitivity Tuning

Each detection system can be fine-tuned:

```yaml
# High sensitivity (competitive servers)
violations:
  fly: 5
  speed: 3
  xray: 2

# Low sensitivity (casual servers)  
violations:
  fly: 20
  speed: 15
  xray: 8
```

### Performance vs Accuracy

```yaml
# Performance-focused
checks:
  xray:
    miningSampleSize: 200    # Larger samples
    detectionInterval: 3600  # Less frequent checks
    
# Accuracy-focused
checks:
  xray:
    miningSampleSize: 50     # Smaller samples
    detectionInterval: 900   # More frequent checks
```

## 🚨 Violation System

### Violation Accumulation

```
Normal Gameplay → No Violations
Suspicious Activity → +1 Violation
Continued Cheating → +Multiple Violations
Threshold Reached → Punishment Triggered
```

### Violation Decay

AntiCheatX implements smart violation decay:

```java
// Violations decrease over time for inactive players
if (timeSinceLastActivity > 5 minutes) {
    if (violationLevel > 0) violationLevel--;
}
```

### Threshold System

| Violation Level | Action |
|----------------|--------|
| 0-25% threshold | Monitor only |
| 25-50% threshold | Internal alerts |
| 50-75% threshold | Warning message |
| 75-100% threshold | Admin alerts |
| 100%+ threshold | Punishment triggered |

## 📈 Performance Considerations

### Optimized Algorithms

AntiCheatX uses performance-optimized detection:

- **Asynchronous processing** for complex calculations
- **Smart sampling** to reduce computational load
- **Efficient data structures** for player tracking
- **Minimal memory footprint** with automatic cleanup
- **Batch processing** for multiple violations
- **Lazy evaluation** for expensive checks

### Resource Usage

| Component | CPU Impact | Memory Usage | Network Impact |
|-----------|------------|--------------|----------------|
| Movement Detection | Low (1-2%) | 10-20MB | None |
| Combat Detection | Minimal (<1%) | 5-10MB | None |
| X-Ray Detection | Medium (2-5%) | 20-50MB | None |
| Logging System | Low (1%) | 10MB | None |

## 🔧 Detection Customization

### Per-World Configuration

Configure different settings for different worlds:

```yaml
# Example: Different rules for creative world
worlds:
  creative_world:
    checks:
      fly:
        enabled: false    # Allow flying in creative world
      scaffold:
        enabled: false    # Allow rapid building
    violations:
      speed: 50          # Higher tolerance
      
  survival_world:
    checks:
      xray:
        thresholdRatio: 0.05  # Stricter X-ray detection
    violations:
      xray: 2            # Lower tolerance
```

### Player Group Exceptions

Different rules for different player groups:

```yaml
# VIP players get higher thresholds
groups:
  vip:
    violations:
      fly: 20
      speed: 15
      
  staff:
    violations:
      fly: 100         # Very high tolerance for staff
```

### Time-Based Detection

Adjust detection based on server activity:

```yaml
# Stricter during peak hours
time_periods:
  peak_hours:
    time: "18:00-23:00"
    violations:
      xray: 2          # Stricter during busy times
      
  off_hours:
    time: "02:00-08:00"
    violations:
      xray: 5          # More relaxed during quiet times
```

## 🎯 Advanced Detection Features

### Machine Learning Integration

AntiCheatX includes basic learning capabilities:

```java
// Pattern recognition for player behavior
public void analyzePlayerPattern(Player player) {
    PlayerProfile profile = getPlayerProfile(player);
    
    // Learn normal behavior patterns
    profile.updateMovementPattern(player.getVelocity());
    profile.updateCombatPattern(player.getAttackFrequency());
    
    // Detect deviations from normal behavior
    if (profile.isAnomalous(currentBehavior)) {
        flagSuspiciousBehavior(player);
    }
}
```

### Contextual Awareness

Detection systems understand game context:

```java
// Context-aware detection
public boolean shouldIgnoreViolation(Player player, ViolationType type) {
    GameContext context = analyzeContext(player);
    
    if (context.isInEvent()) return true;           // Ignore during events
    if (context.isLagging()) return true;           // Ignore during lag
    if (context.isInSafeZone()) return true;        // Ignore in safe areas
    if (context.hasValidExplanation()) return true; // Ignore if explained
    
    return false;
}
```

### Predictive Detection

Anticipate cheating before it happens:

```java
// Predictive analysis
public void predictiveScan(Player player) {
    BehaviorPattern pattern = analyzeBehavior(player);
    
    if (pattern.indicatesCheatPreparation()) {
        increaseMonitoringLevel(player);
        alertStaff("Player showing pre-cheat indicators");
    }
}
```

## 📊 Detection Analytics

### Real-time Statistics

Monitor detection effectiveness:

```yaml
# View detection statistics
/acx stats

# Output:
Detection Statistics (Last 24 Hours):
- Total Violations: 156
- False Positives: 3 (1.9%)
- True Positives: 153 (98.1%)
- Most Common: Speed (45%), Fly (30%), XRay (15%)
- Average Response Time: 2.3 seconds
```

### Historical Analysis

Track detection patterns over time:

```yaml
# Monthly detection report
Detection Trends (Last 30 Days):
- Violation Increase: +15% compared to previous month
- New Cheat Types Detected: Timer manipulation
- Peak Activity: Weekends 8-10 PM
- Effectiveness Rating: 97.8%
```

### Player Behavior Profiles

Individual player analysis:

```yaml
# Player behavior analysis
/acx profile Steve

Player Profile: Steve
- Account Age: 3 months
- Total Play Time: 127 hours
- Violation History: 2 minor speed violations (cleared)
- Risk Level: Low
- Behavior Pattern: Consistent with legitimate gameplay
- Notable Activities: Excellent builder, regular player
```

## 🛡️ Anti-Evasion Measures

### Bypass Protection

Protect against common bypass attempts:

```java
// Anti-bypass measures
public void checkBypassAttempts(Player player) {
    // Detect client modifications
    if (hasModifiedClient(player)) {
        flagForReview(player, "Modified client detected");
    }
    
    // Detect proxy usage
    if (isUsingProxy(player)) {
        increaseMonitoringLevel(player);
    }
    
    // Detect VPN/suspicious connections
    if (isSuspiciousConnection(player)) {
        requireAdditionalVerification(player);
    }
}
```

### Dynamic Thresholds

Adjust detection sensitivity based on threat level:

```java
// Dynamic threshold adjustment
public int calculateDynamicThreshold(Player player, ViolationType type) {
    int baseThreshold = getConfiguredThreshold(type);
    
    // Increase threshold for trusted players
    if (player.isTrusted()) baseThreshold *= 1.5;
    
    // Decrease threshold for suspicious players
    if (player.isSuspicious()) baseThreshold *= 0.7;
    
    // Adjust for server conditions
    if (server.isLagging()) baseThreshold *= 1.3;
    
    return baseThreshold;
}
```

### Stealth Mode

Operate without alerting potential cheaters:

```yaml
# Stealth detection configuration
stealth_mode:
  enabled: true
  silent_monitoring: true      # No messages to cheaters
  delayed_punishments: true    # Delay punishments to avoid pattern recognition
  fake_tolerance: true         # Appear more lenient than actually configured
```

## 🔍 Debugging Detection Systems

### Debug Mode

Enable detailed debugging information:

```yaml
# Enable debug mode in config.yml
debug:
  enabled: true
  verbose_logging: true
  detection_details: true
  performance_monitoring: true
```

### Detection Testing

Test detection systems safely:

```yaml
# Test detection without punishment
test_mode:
  enabled: true
  log_only: true              # Only log, don't punish
  test_accounts: ["TestUser1", "TestUser2"]
  duration: 3600              # Test for 1 hour
```

### Manual Detection Triggers

Manually trigger detection for testing:

```java
// Admin command for testing
/acx test fly Steve           // Test fly detection on Steve
/acx test speed Alex 10       // Test speed detection with 10 violations
/acx simulate xray Player123  // Simulate X-ray detection
```

## 📝 Detection Best Practices

### Configuration Guidelines

1. **Start Conservative**: Begin with higher thresholds, then tighten
2. **Monitor Performance**: Watch server TPS after configuration changes
3. **Test Thoroughly**: Use test accounts to verify detection accuracy
4. **Document Changes**: Keep track of what configurations work
5. **Regular Review**: Periodically review and adjust thresholds

### Monitoring Recommendations

1. **Daily Checks**: Review `/acx status` daily
2. **Weekly Analysis**: Analyze violation patterns weekly
3. **Monthly Tuning**: Adjust configurations monthly based on data
4. **Quarterly Audits**: Comprehensive review every quarter
5. **Continuous Learning**: Stay updated on new cheat methods

### Staff Training

1. **Understanding Detection**: Train staff on how detection works
2. **Recognizing Patterns**: Teach violation pattern recognition
3. **False Positive Handling**: Procedures for handling false positives
4. **Escalation Protocols**: When and how to escalate issues
5. **Documentation**: Maintain records of decisions and actions

## 🚨 Troubleshooting Detection Issues

### Common Problems

#### High False Positive Rate
```yaml
# Solutions:
# 1. Increase violation thresholds
violations:
  fly: 15    # Instead of 10
  speed: 12  # Instead of 8

# 2. Adjust detection sensitivity
checks:
  speed:
    baseMaxSpeed: 0.85  # Higher tolerance
```

#### Low Detection Rate
```yaml
# Solutions:
# 1. Decrease violation thresholds
violations:
  xray: 2    # Instead of 3
  killAura: 3 # Instead of 5

# 2. Increase detection sensitivity
checks:
  xray:
    thresholdRatio: 0.08  # Lower ratio threshold
```

#### Performance Issues
```yaml
# Solutions:
# 1. Reduce check frequency
checks:
  xray:
    detectionInterval: 3600  # Check less frequently

# 2. Increase sample sizes
checks:
  xray:
    miningSampleSize: 200   # Larger samples, less frequent analysis
```

### Diagnostic Commands

```bash
# Check detection system health
/acx diagnostics

# View detection performance
/acx performance

# Test specific detection
/acx test <type> <player>

# View detection logs
/acx logs recent 100
```

## 🎓 Understanding Detection Reports

### Violation Reports

```
[2025-06-23 14:30:15] Fly detected for Steve: Air time: 1800ms, Y-velocity trend: 0.15
[2025-06-23 14:30:16] Speed detected for Alex: Distance: 1.2 blocks, Max allowed: 0.75 blocks
[2025-06-23 14:30:17] XRay detected for Player123: 8 valuable ores out of 95 blocks mined (8.42%, threshold: 8.00%)
```

### Understanding Log Entries

Each log entry contains:
- **Timestamp**: When the violation occurred
- **Detection Type**: Which system detected the violation
- **Player**: Who triggered the detection
- **Details**: Technical information about the violation
- **Context**: Additional information (effects, game mode, etc.)

### Performance Reports

```
Detection Performance Summary:
- Average Detection Time: 0.3ms
- Memory Usage: 45MB
- CPU Impact: 2.1%
- Accuracy Rate: 98.7%
- Processing Queue: 3 pending
```

## 🔄 Continuous Improvement

### Feedback Integration

AntiCheatX continuously improves through:

1. **Community Feedback**: User reports and suggestions
2. **Performance Metrics**: Automated performance monitoring
3. **Accuracy Analysis**: False positive/negative tracking
4. **Cheat Evolution**: Adaptation to new cheat methods
5. **Server Diversity**: Learning from different server types

### Update Integration

Regular updates include:

- **New Detection Methods**: For emerging cheat types
- **Performance Improvements**: Optimization and efficiency gains
- **Accuracy Enhancements**: Better false positive reduction
- **Configuration Options**: More customization possibilities
- **Compatibility Updates**: Support for new Minecraft versions

---

**Want to dive deeper?** Check out specific detection guides:
- **[Fly Detection Details](Detection-Fly)**
- **[X-Ray Detection Advanced](Detection-XRay)**
- **[Combat Detection Guide](Detection-Combat)**
- **[Performance Optimization](Performance)**