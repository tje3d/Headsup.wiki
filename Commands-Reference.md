# 💻 Commands Reference

Complete reference for all Headsup slash commands. Commands can be prefixed with either `/headsup` or `/hu`.

## 📋 Command Syntax

```
/headsup <command> [arguments]
/hu <command> [arguments]
```

## 🔧 Core Commands

### **Help & Information**

| Command    | Description                  | Example    |
| ---------- | ---------------------------- | ---------- |
| `/headsup` | Show all available commands  | `/headsup` |
| `/hu`      | Shorter alias for `/headsup` | `/hu`      |

### **Configuration**

| Command           | Description                      | Example           |
| ----------------- | -------------------------------- | ----------------- |
| `/headsup config` | Open GUI configuration interface | `/headsup config` |
| `/headsup gui`    | Alternative to open GUI          | `/headsup gui`    |

### **Testing & Management**

| Command           | Description                         | Example           |
| ----------------- | ----------------------------------- | ----------------- |
| `/headsup test`   | Display test buffs for preview      | `/headsup test`   |
| `/headsup clear`  | Clear all currently displayed buffs | `/headsup clear`  |
| `/headsup toggle` | Enable/disable the addon            | `/headsup toggle` |

## 📐 Display Settings

### **Icon Size**

| Command                      | Arguments | Description              | Default |
| ---------------------------- | --------- | ------------------------ | ------- |
| `/headsup size <number>`     | 8-128     | Set icon size in pixels  | 26      |
| `/headsup iconsize <number>` | 8-128     | Alternative size command | 26      |

**Examples:**

```bash
/headsup size 32          # Set icons to 32x32 pixels
/headsup iconsize 40      # Set icons to 40x40 pixels
```

### **Icon Spacing**

| Command                     | Arguments | Description               | Default |
| --------------------------- | --------- | ------------------------- | ------- |
| `/headsup spacing <number>` | 0-50      | Set spacing between icons | 4       |

**Examples:**

```bash
/headsup spacing 6        # 6 pixels between icons
/headsup spacing 0        # No spacing (icons touch)
```

### **Position**

| Command                     | Arguments   | Description                   | Default |
| --------------------------- | ----------- | ----------------------------- | ------- |
| `/headsup yoffset <number>` | -400 to 400 | Vertical position from center | -50     |
| `/headsup offset <number>`  | -400 to 400 | Alternative position command  | -50     |

**Position Guide:**

- **Negative values**: Higher on screen
- **Positive values**: Lower on screen
- **0**: Exact screen center

**Examples:**

```bash
/headsup yoffset -100     # Position above center
/headsup offset 50        # Position below center
/headsup yoffset 0        # Exact screen center
```

### **Display Options**

| Command              | Arguments | Description                    | Default  |
| -------------------- | --------- | ------------------------------ | -------- |
| `/headsup spellname` | None      | Toggle spell names below icons | Disabled |
| `/headsup showname`  | None      | Alternative spell name toggle  | Disabled |

## 🔤 Font Settings

| Command                       | Arguments | Description          | Default |
| ----------------------------- | --------- | -------------------- | ------- |
| `/headsup timerfont <number>` | 6-24      | Timer text font size | 12      |
| `/headsup namefont <number>`  | 6-24      | Spell name font size | 9       |

**Examples:**

```bash
/headsup timerfont 14     # Larger timer text
/headsup namefont 8       # Smaller spell names
```

## 🎯 Spell Management

### **Adding Spells**

| Command                       | Arguments       | Description           |
| ----------------------------- | --------------- | --------------------- |
| `/headsup addspell <spellID>` | Spell ID number | Add spell to tracking |

**Examples:**

```bash
/headsup addspell 12345   # Add spell ID 12345
/headsup addspell 48108   # Add Hot Streak
```

### **Removing Spells**

| Command                          | Arguments       | Description                |
| -------------------------------- | --------------- | -------------------------- |
| `/headsup removespell <spellID>` | Spell ID number | Remove spell from tracking |

**Examples:**

```bash
/headsup removespell 12345  # Remove spell ID 12345
/headsup removespell 48108  # Remove Hot Streak
```

### **Spell Information**

| Command                | Arguments | Description                          |
| ---------------------- | --------- | ------------------------------------ |
| `/headsup listspells`  | None      | List all currently tracked spells    |
| `/headsup resetspells` | None      | Reset to default spell configuration |

**Examples:**

```bash
/headsup listspells       # Show tracked spells (limited output)
/headsup resetspells      # Remove custom spells, restore defaults
```

## 🔊 Sound Settings

### **Sound Control**

| Command              | Arguments | Description         | Default  |
| -------------------- | --------- | ------------------- | -------- |
| `/headsup sound`     | None      | Toggle sound on/off | Disabled |
| `/headsup testsound` | None      | Play current sound  | N/A      |

### **Sound Selection**

| Command                        | Arguments       | Description           |
| ------------------------------ | --------------- | --------------------- |
| `/headsup setsound <filename>` | Sound file path | Set custom sound file |

**Available Sounds:**

```bash
# Built-in WoW sounds
/headsup setsound Sound\\Spells\\ShaysBell.wav
/headsup setsound Sound\\Spells\\FluteRun.wav
/headsup setsound Sound\\Spells\\NetherwindFocusImpact.wav
/headsup setsound Sound\\Spells\\PolyMorphCow.wav
/headsup setsound Sound\\Spells\\RockBiterImpact.wav
/headsup setsound Sound\\Spells\\YarrrrImpact.wav
/headsup setsound Sound\\Spells\\valentines_brokenheart.wav

# Creature sounds
/headsup setsound Sound\\Creature\\MillhouseManastorm\\TEMPEST_Millhouse_Ready01.wav
/headsup setsound Sound\\Creature\\MillhouseManastorm\\TEMPEST_Millhouse_Pyro01.wav
/headsup setsound Sound\\Creature\\Satyre\\SatyrePissed4.wav
/headsup setsound Sound\\Creature\\Mortar Team\\MortarTeamPissed9.wav
```

## 🎨 Common Command Combinations

### **Quick Setup Profiles**

#### **Raiding Setup:**

```bash
/headsup size 32
/headsup spacing 6
/headsup yoffset -80
/headsup sound
/headsup spellname
```

#### **PvP Setup:**

```bash
/headsup size 28
/headsup spacing 4
/headsup yoffset -120
/headsup sound
```

#### **Minimal Setup:**

```bash
/headsup size 24
/headsup spacing 2
/headsup yoffset -60
```

#### **Learning Setup:**

```bash
/headsup size 40
/headsup spacing 8
/headsup spellname
/headsup sound
/headsup timerfont 14
/headsup namefont 10
```

### **Testing Configuration:**

```bash
/headsup test           # Show sample buffs
/headsup clear          # Clear when done testing
```

### **Troubleshooting Commands:**

```bash
/headsup toggle         # Check if addon is enabled
/headsup yoffset 0      # Reset position to center
/headsup size 26        # Reset to default size
```

## 📖 Command Details

### **Status Commands (No Arguments)**

These commands show current values when used without arguments:

```bash
/headsup size           # Shows: "Current icon size is 26"
/headsup spacing        # Shows: "Current spacing is 4"
/headsup yoffset        # Shows: "Current Y offset is -50"
/headsup timerfont      # Shows: "Current timer font size is 12"
/headsup namefont       # Shows: "Current spell name font size is 9"
```

### **Toggle Commands**

These commands switch between on/off states:

```bash
/headsup toggle         # Enable ↔ Disable addon
/headsup spellname      # Show ↔ Hide spell names
/headsup sound          # Enable ↔ Disable sounds
```

### **Input Validation**

Commands validate input ranges:

```bash
/headsup size 200       # Error: "Usage: /headsup size <number> (8-128)"
/headsup spacing 100    # Error: "Usage: /headsup spacing <number> (0-50)"
/headsup yoffset 500    # Error: "Usage: /headsup yoffset <number> (-400 to 400)"
```

## 🔍 Command Aliases

Some commands have multiple aliases:

| Primary Command      | Aliases             | Purpose             |
| -------------------- | ------------------- | ------------------- |
| `/headsup`           | `/hu`               | Main command prefix |
| `/headsup config`    | `/headsup gui`      | Open configuration  |
| `/headsup size`      | `/headsup iconsize` | Icon size setting   |
| `/headsup yoffset`   | `/headsup offset`   | Position setting    |
| `/headsup spellname` | `/headsup showname` | Spell name toggle   |

## 💡 Tips & Best Practices

### **Finding the Right Position:**

```bash
/headsup test           # Show test buffs first
/headsup yoffset -100   # Try different values
/headsup yoffset -50    # Adjust until comfortable
/headsup clear          # Clear test buffs when done
```

### **Spell ID Discovery:**

1. Use [Wowhead](https://wowhead.com) to search spells
2. Look for spell ID in the URL: `spell=12345`
3. Test with `/headsup addspell 12345`

### **Configuration Backup:**

Your settings are automatically saved, but you can recreate any setup using the commands above.

---

**See Also:** [Configuration Guide](Configuration-Guide) for GUI options, or [Spell Management](Spell-Management) for advanced spell configuration.
