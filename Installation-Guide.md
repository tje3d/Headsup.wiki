# 📥 Installation Guide

This guide will walk you through installing and setting up Headsup for World of Warcraft: Wrath of the Lich King 3.3.5a.

## 📋 Requirements

- **World of Warcraft: Wrath of the Lich King 3.3.5a**
- **No additional libraries required** - Headsup is completely self-contained

## 🔽 Download

### Option 1: GitHub Releases (Recommended)

1. Visit the [latest release page](https://github.com/tje3d/Headsup/releases/latest)
2. Download `Headsup.zip`
3. The ZIP file contains the complete addon folder

### Option 2: Clone Repository

```bash
cd "World of Warcraft/Interface/AddOns/"
git clone https://github.com/tje3d/Headsup.git
```

## 📁 Installation Steps

### Step 1: Locate Your AddOns Folder

Navigate to your World of Warcraft installation directory:

```
World of Warcraft/
├── Interface/
│   └── AddOns/          <- This is where you install
│       ├── Headsup/     <- Extract here
│       └── (other addons...)
└── (other WoW files...)
```

**Common WoW Installation Paths:**

- **Windows**: `C:\Program Files (x86)\World of Warcraft\Interface\AddOns\`
- **Private Servers**: Often in custom locations - check your server files

### Step 2: Extract the Addon

1. **Extract** the downloaded `Headsup.zip` file
2. **Copy** the `Headsup` folder to your `Interface/AddOns/` directory
3. **Verify** the folder structure looks like this:

```
World of Warcraft/Interface/AddOns/Headsup/
├── Headsup.lua
├── Headsup.toc
├── HeadsupGUI.lua
├── README.md
└── (other files...)
```

### Step 3: Enable the Addon

1. **Start World of Warcraft**
2. At the character selection screen, click **"AddOns"**
3. **Find "Headsup"** in the addon list
4. **Check the box** to enable it
5. **Enter the game** with your character

### Step 4: Verify Installation

Once in-game, type one of these commands:

```
/headsup
/hu
```

If installation was successful, you'll see the Headsup command list.

## ⚡ Quick Setup

### Immediate Configuration

```
/headsup config    # Open the GUI configuration
/headsup test      # Test with sample buffs
```

### Essential First Steps

1. **Position the display**: `/headsup yoffset <number>` (try -100 to start)
2. **Set icon size**: `/headsup size <number>` (26 is default, try 32-40 for better visibility)
3. **Test the display**: `/headsup test` to see sample buffs

## 🔧 Post-Installation Configuration

### Using the GUI (Recommended)

```
/headsup config
```

This opens a comprehensive configuration interface where you can:

- Adjust icon size and spacing
- Configure sounds
- Manage tracked spells
- Set fonts and display options

### Using Commands

All settings can also be configured via slash commands. See the [Commands Reference](Commands-Reference) for details.

## 🎯 Class-Specific Setup

Headsup works immediately for all classes with pre-configured spell lists:

- **Death Knight**: Killing Machine, Rime, Desolation, etc.
- **Druid**: Eclipse, Nature's Grace, Omen of Clarity, etc.
- **Hunter**: Improved Steady Shot, Lock and Load, etc.
- **Mage**: Hot Streak, Fingers of Frost, Brain Freeze, etc.
- **And all other classes...**

See [Supported Spells](Supported-Spells) for the complete list.

## ✅ Verification Checklist

- [ ] Addon appears in the AddOns list at character selection
- [ ] `/headsup` command shows help text
- [ ] `/headsup config` opens the configuration GUI
- [ ] `/headsup test` displays sample buff icons
- [ ] Icons appear in the center of your screen
- [ ] No error messages in chat

## 🚨 Troubleshooting Installation

### Addon Not Appearing

**Check folder structure:**

```
Interface/AddOns/Headsup/Headsup.toc  ← This file must exist
```

**Verify `.toc` file contents:**
The first line should show: `## Interface: 30300`

### Commands Not Working

1. **Restart WoW completely** (not just `/reload`)
2. **Check addon is enabled** at character selection
3. **Try `/reload` once in-game**

### Configuration GUI Not Opening

The GUI requires no additional libraries and should work immediately. If it doesn't open:

1. Try `/reload`
2. Check for error messages
3. Use slash commands instead: `/headsup size 32`, etc.

### Icons Not Displaying

1. **Test first**: `/headsup test`
2. **Check position**: `/headsup yoffset 0` (resets to center)
3. **Verify enabled**: `/headsup toggle`

## 🔄 Updating

### From GitHub Releases

1. **Download** the new version
2. **Delete** the old `Headsup` folder
3. **Extract** the new version to the same location
4. **Restart** WoW or `/reload`

### Settings Preservation

Your settings are stored in:

```
World of Warcraft/WTF/Account/[Account]/[Server]/[Character]/SavedVariables/Headsup.lua
```

Settings are automatically preserved between updates.

## 🆘 Need Help?

If you encounter issues:

1. Check the [Troubleshooting](Troubleshooting) guide
2. Review the [FAQ](FAQ)
3. Report issues on [GitHub](https://github.com/tje3d/Headsup/issues)

---

**Next Steps:** Visit the [Configuration Guide](Configuration-Guide) to customize your Headsup experience!
