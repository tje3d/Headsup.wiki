# ⚙️ Configuration Guide

This guide covers all configuration options available in Headsup, both through the graphical interface and slash commands.

## 🖥️ GUI Configuration (Recommended)

### Opening the Configuration Interface

```
/headsup config
```

This opens the Headsup configuration panel with live preview of all changes.

### 📐 Display Settings

#### **Enable Addon**

- **Description**: Master toggle to enable/disable Headsup
- **Default**: Enabled
- **Effect**: Shows/hides all buff displays

#### **Icon Size**

- **Range**: 8-128 pixels
- **Default**: 26 pixels
- **Recommended**: 26-40 for most users
- **Effect**: Changes the size of buff icons

#### **Icon Spacing**

- **Range**: 0-50 pixels
- **Default**: 4 pixels
- **Effect**: Space between multiple buff icons

#### **Vertical Position**

- **Range**: -400 to +400 pixels
- **Default**: -50 (slightly above center)
- **Negative values**: Higher on screen
- **Positive values**: Lower on screen

#### **Show Spell Names**

- **Description**: Display spell names below icons
- **Default**: Disabled
- **Effect**: Shows text labels under buff icons

### 🔤 Font Settings

#### **Timer Font Size**

- **Range**: 6-24 pixels
- **Default**: 12 pixels
- **Effect**: Size of duration timers above icons

#### **Spell Name Font Size**

- **Range**: 6-24 pixels
- **Default**: 9 pixels
- **Effect**: Size of spell name text below icons

### 🎮 Testing & Management

#### **Test Display**

- Shows sample buffs: Arcane Concentration, Hot Streak, Maelstrom Weapon
- Useful for previewing your configuration changes

#### **Clear All**

- Removes all currently displayed buffs
- Helpful for testing or clearing stuck buffs

### 🔊 Sound Settings

#### **Enable Sound**

- **Description**: Play audio when tracked spells are applied
- **Default**: Disabled
- **Note**: Only plays for new buffs, not refreshes

#### **Sound Choice**

Available sounds include:

- **ShaysBell** (Default)
- **Flute**
- **Netherwind**
- **PolyCow**
- **Rockbiter**
- **Yarrrr!**
- **Broken Heart**
- **Millhouse** (2 variants)
- **Pissed Satyr**
- **Pissed Dwarf**

#### **Test Sound**

- Plays the currently selected sound
- Use this to preview different audio options

## 🎯 Spell Management

### Adding Spells

#### **GUI Method:**

1. Enter spell ID in "Add Spell ID" field
2. Click "Add Spell" button
3. Spell is immediately tracked

#### **Finding Spell IDs:**

- Visit [Wowhead](https://wowhead.com)
- Search for your spell
- The URL shows the spell ID: `spell=12345`

### Managing Tracked Spells

#### **Interactive Spell List:**

1. Click "Manage Tracked Spells" button
2. Scrollable window shows all tracked spells with:
   - **Spell Icon**: Visual identification
   - **Spell Link**: Clickable spell name (Shift+click to link in chat)
   - **Spell ID**: Numerical identifier
   - **Type**: Default or Custom
   - **Remove Button**: Click to stop tracking

#### **Spell List Features:**

- **Tooltips**: Hover over spells for detailed information
- **Search by scrolling**: All spells are listed alphabetically
- **Remove any spell**: Both default and custom spells
- **Type indicators**: See which spells are built-in vs custom

### Removing Spells

#### **From Spell List:**

- Click "Remove" next to any spell in the management window

#### **By Spell ID:**

1. Enter spell ID in "Remove Spell ID" field
2. Click "Remove Spell" button

### Resetting Spells

#### **Reset to Defaults:**

- Removes all custom spells
- Restores all removed default spells
- Returns to original spell configuration

## 💻 Command Line Configuration

All GUI options are available via slash commands for advanced users.

### Basic Commands

```bash
/headsup config          # Open GUI configuration
/hu config              # Shorter alias

/headsup toggle         # Enable/disable addon
/headsup test           # Show test buffs
/headsup clear          # Clear all buffs
```

### Display Settings

```bash
# Icon size (8-128)
/headsup size 32
/headsup iconsize 40

# Icon spacing (0-50)
/headsup spacing 6

# Vertical position (-400 to 400)
/headsup yoffset -100
/headsup offset 50

# Toggle spell names
/headsup spellname
/headsup showname
```

### Font Settings

```bash
# Timer font size (6-24)
/headsup timerfont 14

# Spell name font size (6-24)
/headsup namefont 10
```

### Spell Management

```bash
# Add custom spell
/headsup addspell 12345

# Remove spell (custom or default)
/headsup removespell 12345

# List all tracked spells
/headsup listspells

# Reset to defaults
/headsup resetspells
```

### Sound Settings

```bash
# Toggle sound on/off
/headsup sound

# Set custom sound file
/headsup setsound Sound\\Spells\\ShaysBell.wav

# Test current sound
/headsup testsound
```

## 🎨 Recommended Configurations

### For Raiding

```bash
/headsup size 32           # Larger icons for visibility
/headsup spacing 6         # More space between icons
/headsup yoffset -80       # Position above center
/headsup sound             # Enable audio alerts
/headsup spellname         # Show spell names for clarity
```

### For PvP

```bash
/headsup size 28           # Medium size for quick recognition
/headsup spacing 4         # Compact spacing
/headsup yoffset -120      # Higher position
/headsup sound             # Audio alerts crucial for PvP
```

### For Minimal/Clean UI

```bash
/headsup size 24           # Smaller, subtle icons
/headsup spacing 2         # Tight spacing
/headsup yoffset -60       # Close to center
# No spell names, no sound for minimal distraction
```

### For Learning New Class

```bash
/headsup size 40           # Large, easy-to-see icons
/headsup spacing 8         # Plenty of space
/headsup spellname         # Show names to learn spells
/headsup sound             # Audio helps with recognition
```

## 🔍 Live Preview

All configuration changes take effect immediately:

- **Size changes**: Existing buffs resize instantly
- **Position changes**: All buffs move to new location
- **Font changes**: Text updates in real-time
- **Sound changes**: Test immediately with test button

Use `/headsup test` to preview changes with sample buffs.

## 💾 Settings Storage

Your configuration is automatically saved and includes:

- All display preferences
- Custom spell additions
- Removed default spells
- Sound preferences
- Font settings

Settings persist through:

- Game restarts
- Addon updates
- Character switching (per-character settings)

## 🚨 Configuration Troubleshooting

### GUI Not Opening

1. Try `/reload`
2. Check for addon conflicts
3. Use command line options instead

### Changes Not Taking Effect

1. Verify commands with `/headsup` (shows current values)
2. Try `/reload` to refresh
3. Check that addon is enabled with `/headsup toggle`

### Settings Not Saving

1. Check WoW has write permissions to WTF folder
2. Ensure clean logout (not Alt+F4)
3. Verify SavedVariables folder exists

---

**Next:** Check out [Commands Reference](Commands-Reference) for a complete command list, or [Spell Management](Spell-Management) for advanced spell configuration.
