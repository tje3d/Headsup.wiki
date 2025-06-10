# 🎯 Spell Management

Learn how to customize which spells Headsup tracks, including adding custom spells, removing defaults, and managing your personal spell configuration.

## 📋 Overview

Headsup allows complete customization of spell tracking:

- **Add any spell** by spell ID
- **Remove default spells** you don't want to see
- **Reset to defaults** anytime
- **Per-character settings** - each character can have different configurations

## 🔍 Understanding Spell Types

### **Default Spells**

- Pre-configured by class and general usefulness
- Can be **removed** but not deleted
- **Restored** when you reset to defaults
- See [Supported Spells](Supported-Spells) for complete list

### **Custom Spells**

- Added by you for specific needs
- **Permanently tracked** until manually removed
- **Not affected** by "Reset to Defaults"
- Useful for trinkets, set bonuses, consumables

### **Removed Spells**

- Default spells that you've hidden
- **Still exist** in the default list
- **Can be restored** individually or via reset

## ➕ Adding Custom Spells

### **Via GUI (Recommended)**

1. Open configuration: `/headsup config`
2. Find "**Add Spell ID**" field in Spell Management section
3. Enter the spell ID number
4. Click "**Add Spell**" button
5. Spell is immediately tracked

### **Via Commands**

```bash
/headsup addspell <spellID>
```

**Examples:**

```bash
/headsup addspell 12345   # Add spell ID 12345
/headsup addspell 71432   # Add ICC trinket proc
```

### **Finding Spell IDs**

#### **Method 1: Wowhead (Recommended)**

1. Visit [Wowhead](https://wowhead.com)
2. Search for your spell name
3. Look at the URL: `https://wowhead.com/wotlk/spell=12345/spell-name`
4. The number after `spell=` is your spell ID

#### **Method 2: In-Game Addons**

- **IdTip**: Shows IDs in tooltips
- **SpellID**: Displays spell IDs
- **DevTools**: Built-in WoW development tools

#### **Method 3: Combat Log**

1. Enable combat log: `/combatlog`
2. Trigger the spell effect
3. Parse the log file for `SPELL_AURA_APPLIED` events

### **Common Custom Spell Categories**

#### **Trinket Procs**

```bash
# ICC Trinkets
/headsup addspell 71432    # Deathbringer's Will (Agility)
/headsup addspell 71485    # Deathbringer's Will (Strength)
/headsup addspell 71492    # Deathbringer's Will (AP)

# ToC Trinkets
/headsup addspell 67684    # Death's Choice (Agility)
/headsup addspell 67694    # Death's Choice (Strength)

# Ulduar Trinkets
/headsup addspell 64790    # Mjolnir Runestone
/headsup addspell 65004    # Pandora's Plea
```

#### **Set Bonus Effects**

```bash
# Tier Set Bonuses
/headsup addspell 70840    # T10 2-piece bonus
/headsup addspell 70841    # T10 4-piece bonus

# PvP Set Bonuses
/headsup addspell 61431    # PvP bonus effect
```

#### **Consumable Effects**

```bash
# Elixirs and Flasks
/headsup addspell 17538    # Elixir of the Mongoose
/headsup addspell 28497    # Flask of Fortification

# Food Buffs
/headsup addspell 57399    # Well Fed (spell power)
/headsup addspell 57371    # Well Fed (stamina)
```

#### **Profession Effects**

```bash
# Engineering
/headsup addspell 54999    # Hyperspeed Accelerators

# Enchanting
/headsup addspell 59626    # Black Magic weapon enchant

# Alchemy
/headsup addspell 17573    # Transmute mastery proc
```

## ➖ Removing Spells

### **Via Spell Management GUI**

1. Open configuration: `/headsup config`
2. Click "**Manage Tracked Spells**"
3. Find the spell in the scrollable list
4. Click "**Remove**" next to the spell
5. Spell stops being tracked immediately

### **Via Remove Field**

1. Open configuration: `/headsup config`
2. Enter spell ID in "**Remove Spell ID**" field
3. Click "**Remove Spell**" button

### **Via Commands**

```bash
/headsup removespell <spellID>
```

**Examples:**

```bash
/headsup removespell 12536  # Remove Arcane Concentration
/headsup removespell 48108  # Remove Hot Streak
```

### **What Happens When You Remove**

#### **Default Spells:**

- Marked as "removed" but not deleted
- Stop appearing in your tracking
- Can be restored later
- **Don't reappear** when addon updates

#### **Custom Spells:**

- Completely removed from your configuration
- Must be re-added manually if wanted later
- **Not affected** by "Reset to Defaults"

## 📝 Managing Your Spell List

### **Interactive Spell List**

The GUI provides a comprehensive spell management interface:

#### **Opening the Spell List**

```bash
/headsup config
# Click "Manage Tracked Spells" button
```

#### **Spell List Features**

**Visual Elements:**

- **Spell Icon**: Recognizable spell graphics
- **Spell Name**: Clickable spell links (Shift+click to link in chat)
- **Spell ID**: Numerical identifier
- **Type Indicator**: "(Default)" or "(Custom)"
- **Remove Button**: One-click removal

**Interactive Features:**

- **Tooltips**: Hover for detailed spell information
- **Scrollable**: Handle 100+ spells easily
- **Real-time Updates**: Changes take effect immediately
- **Search by Scrolling**: Spells listed alphabetically

### **Command Line Listing**

```bash
/headsup listspells
```

Shows currently tracked spells with type indicators. Limited to 20 spells in chat to prevent spam.

## 🔄 Reset & Restore Options

### **Reset to Defaults**

Completely resets your spell configuration:

#### **Via GUI:**

1. Open configuration: `/headsup config`
2. Click "**Reset to Defaults**" button
3. Confirm the action

#### **Via Command:**

```bash
/headsup resetspells
```

#### **What Reset Does:**

- ✅ **Removes** all custom spells
- ✅ **Restores** all removed default spells
- ✅ **Returns** to original configuration
- ✅ **Preserves** display settings (size, position, etc.)

### **Individual Spell Restoration**

To restore a specific default spell that was removed:

```bash
/headsup addspell <spellID>
```

Since it's a default spell, this will restore it rather than add it as custom.

## 🎨 Advanced Spell Management

### **Class-Specific Configurations**

#### **Pure DPS Focus**

Remove utility procs, keep only DPS-enhancing effects:

```bash
# Remove utility procs
/headsup removespell 16870  # Omen of Clarity (if you prefer mana management)
/headsup removespell 31834  # Light's Grace (if not a caster)

# Add DPS trinkets
/headsup addspell 71432     # Deathbringer's Will
/headsup addspell 50362     # Deathbringer's Will (different proc)
```

#### **Healing Focus**

Optimize for healing procs and mana management:

```bash
# Keep healing procs
# Remove DPS-only procs if not relevant
/headsup removespell 48108  # Hot Streak (if not DPS)

# Add healing trinkets
/headsup addspell 64741     # Purified Lunar Dust
/headsup addspell 65004     # Pandora's Plea
```

#### **PvP Configuration**

Focus on burst and survival procs:

```bash
# Add PvP-specific procs
/headsup addspell 46833     # Wrath of Elune (PvP set)
/headsup addspell 61431     # Various PvP set bonuses

# Remove PvE-only effects
/headsup removespell 71396  # Rage of the Fallen (PvE trinket)
```

### **Gear-Based Management**

#### **When Getting New Gear**

```bash
# Remove old trinket procs
/headsup removespell 64741  # Old trinket

# Add new trinket procs
/headsup addspell 71432     # New trinket
```

#### **Set Bonus Changes**

```bash
# Tier set upgrades
/headsup removespell 64823  # T8 bonus
/headsup addspell 70840     # T10 bonus
```

## 📊 Spell Configuration Examples

### **Mage Fire Spec**

```bash
# Keep fire-specific procs
# Remove non-fire procs to reduce clutter
/headsup removespell 44544  # Fingers of Frost
/headsup removespell 44401  # Missile Barrage

# Add fire-focused trinkets
/headsup addspell 71432     # Spell power trinket
```

### **Death Knight Tank**

```bash
# Remove DPS procs
/headsup removespell 51124  # Killing Machine

# Keep survival procs
# Add tanking trinkets
/headsup addspell 71403     # Stamina trinket proc
```

### **Hunter MM Spec**

```bash
# All hunter procs are generally useful
# Add ranged weapon procs
/headsup addspell 59620     # Berserking (weapon enchant)

# Add hunter-specific trinkets
/headsup addspell 71484     # Deathbringer's Will (Hunter)
```

## 🚨 Troubleshooting Spell Management

### **Spell Not Appearing**

1. **Verify spell ID**: Check on Wowhead
2. **Check if it's a passive**: Headsup tracks buffs, not passive effects
3. **Confirm spell exists in WotLK**: Some spells are from other expansions
4. **Test with known spell**: Try adding a confirmed working spell ID

### **Spell Shows "Unknown"**

1. **Spell ID might be wrong**: Double-check the number
2. **Spell might not exist**: Verify on Wowhead for WotLK
3. **Client cache issue**: Try `/reload`

### **GUI Not Updating**

1. **Refresh the spell list**: Close and reopen the management window
2. **Try command line**: Use `/headsup listspells` to verify changes
3. **Reload UI**: `/reload` if problems persist

### **Changes Not Saving**

1. **Check WTF folder permissions**: WoW needs write access
2. **Don't Alt+F4**: Exit WoW properly to save settings
3. **Verify SavedVariables**: Check if Headsup.lua exists in SavedVariables

## 💾 Backup & Sharing Configurations

### **Configuration Location**

```
World of Warcraft/WTF/Account/[Account]/[Server]/[Character]/SavedVariables/Headsup.lua
```

### **Backing Up**

1. Copy the `Headsup.lua` file
2. Store it safely
3. Restore by replacing the file (when WoW is closed)

### **Sharing Configurations**

1. Export your spell list: `/headsup listspells`
2. Share the spell IDs with other players
3. They can add them with: `/headsup addspell <ID>`

---

**Next:** Check out [Troubleshooting](Troubleshooting) for common issues, or [Commands Reference](Commands-Reference) for all spell-related commands.
