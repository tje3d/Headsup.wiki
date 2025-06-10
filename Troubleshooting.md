# 🚨 Troubleshooting

Solutions for common Headsup issues and problems you might encounter while using the addon.

## 🔧 Quick Fixes

Try these first for most issues:

```bash
/reload              # Reload the UI
/headsup toggle      # Check if addon is enabled
/headsup test        # Test with sample buffs
```

## 📋 Installation Issues

### **Addon Not Appearing in Addon List**

**Symptoms:**

- Headsup doesn't show up at character selection screen
- Cannot enable the addon

**Solutions:**

1. **Check folder structure:**

   ```
   Interface/AddOns/Headsup/Headsup.toc  ← This file must exist
   ```

2. **Verify .toc file:**

   - First line should be: `## Interface: 30300`
   - File should not be corrupted

3. **Restart WoW completely:**

   - Exit WoW entirely (not just logout)
   - Restart the game

4. **Check file permissions:**
   - Ensure WoW can read the addon folder
   - On some systems, unblock files after extraction

### **Addon Enabled But Commands Don't Work**

**Symptoms:**

- Addon shows as enabled
- `/headsup` gives "unknown command" error

**Solutions:**

1. **Complete restart:**

   ```bash
   # Close WoW completely, restart, then try:
   /headsup
   ```

2. **Check for conflicts:**

   - Disable other addons temporarily
   - Test if Headsup works alone

3. **Verify file integrity:**
   - Re-download and extract the addon
   - Ensure all .lua files are present

## 🖥️ Display Issues

### **No Icons Appearing**

**Symptoms:**

- Commands work but no buff icons show
- Test command shows nothing

**Solutions:**

1. **Check if addon is enabled:**

   ```bash
   /headsup toggle     # Should show "Enabled"
   ```

2. **Reset position:**

   ```bash
   /headsup yoffset 0  # Reset to screen center
   ```

3. **Test display:**

   ```bash
   /headsup test       # Should show sample buffs
   ```

4. **Check icon size:**
   ```bash
   /headsup size       # Should show current size
   /headsup size 32    # Set to visible size
   ```

### **Icons Appearing in Wrong Position**

**Symptoms:**

- Icons show but in unexpected location
- Icons off-screen or barely visible

**Solutions:**

1. **Reset to center:**

   ```bash
   /headsup yoffset 0
   ```

2. **Gradually adjust:**

   ```bash
   /headsup yoffset -50   # Try different values
   /headsup yoffset -100  # Higher on screen
   /headsup yoffset 50    # Lower on screen
   ```

3. **Check for UI scale conflicts:**
   - Some UI addons affect positioning
   - Try with default UI scale

### **Icons Too Small/Large**

**Symptoms:**

- Icons barely visible or overwhelmingly large
- Text overlapping or unreadable

**Solutions:**

1. **Reset icon size:**

   ```bash
   /headsup size 26    # Default size
   ```

2. **Adjust gradually:**

   ```bash
   /headsup size 32    # Medium size
   /headsup size 40    # Larger size
   /headsup size 20    # Smaller size
   ```

3. **Adjust spacing:**
   ```bash
   /headsup spacing 4  # Default spacing
   /headsup spacing 8  # More space between icons
   ```

## ⚙️ Configuration Issues

### **GUI Not Opening**

**Symptoms:**

- `/headsup config` does nothing
- No error message appears

**Solutions:**

1. **Try reload:**

   ```bash
   /reload
   /headsup config
   ```

2. **Check for missing libraries:**

   - Headsup should work standalone
   - Try with minimal addons

3. **Use command line instead:**
   ```bash
   /headsup size 32
   /headsup spacing 6
   /headsup yoffset -80
   ```

### **Settings Not Saving**

**Symptoms:**

- Changes reset after logout/restart
- Configuration doesn't persist

**Solutions:**

1. **Check WTF folder permissions:**

   - WoW needs write access to save settings
   - Located: `World of Warcraft/WTF/`

2. **Proper logout:**

   - Don't use Alt+F4 or task manager
   - Use in-game logout or exit

3. **Verify SavedVariables:**

   ```
   WTF/Account/[Account]/[Server]/[Character]/SavedVariables/Headsup.lua
   ```

4. **Clear corrupted settings:**
   - Delete `Headsup.lua` from SavedVariables
   - Restart WoW (will use defaults)

## 🎯 Spell Tracking Issues

### **Spells Not Being Tracked**

**Symptoms:**

- Known procs don't appear
- Only some spells work

**Solutions:**

1. **Verify spell is tracked:**

   ```bash
   /headsup listspells  # Check if spell is in list
   ```

2. **Add spell manually:**

   ```bash
   /headsup addspell 12345  # Add specific spell ID
   ```

3. **Check spell ID:**

   - Verify on Wowhead
   - Ensure it's the correct WotLK spell ID

4. **Test with known working spell:**
   ```bash
   /headsup test  # Should show Arcane Concentration
   ```

### **Wrong Spells Showing**

**Symptoms:**

- Irrelevant spells appear
- Too many/few procs displayed

**Solutions:**

1. **Remove unwanted spells:**

   ```bash
   /headsup removespell 12345
   ```

2. **Use GUI management:**

   ```bash
   /headsup config
   # Click "Manage Tracked Spells"
   ```

3. **Reset to defaults:**
   ```bash
   /headsup resetspells
   ```

### **Custom Spells Not Working**

**Symptoms:**

- Added spells don't appear
- Only default spells work

**Solutions:**

1. **Verify spell ID:**

   - Check Wowhead for correct ID
   - Ensure spell exists in WotLK

2. **Check if spell is a buff:**

   - Headsup tracks auras/buffs only
   - Not passive effects or abilities

3. **Test spell manually:**
   - Trigger the effect in-game
   - See if it appears as a buff

## 🔊 Sound Issues

### **No Sound Playing**

**Symptoms:**

- Sounds enabled but nothing plays
- Test sound doesn't work

**Solutions:**

1. **Check sound settings:**

   ```bash
   /headsup sound      # Should show "enabled"
   ```

2. **Test sound:**

   ```bash
   /headsup testsound
   ```

3. **Try different sound:**

   ```bash
   /headsup setsound Sound\\Spells\\ShaysBell.wav
   /headsup testsound
   ```

4. **Check WoW sound settings:**
   - Ensure game sound is enabled
   - Check master volume levels

### **Wrong Sound Playing**

**Symptoms:**

- Unexpected or annoying sounds
- Sound doesn't match preference

**Solutions:**

1. **Change sound:**

   ```bash
   /headsup setsound Sound\\Spells\\FluteRun.wav
   ```

2. **Use GUI to select:**

   ```bash
   /headsup config
   # Choose from sound dropdown
   ```

3. **Available sounds:**
   - See [Commands Reference](Commands-Reference) for full list

## 🖱️ Interface Issues

### **Spell List Not Loading**

**Symptoms:**

- "Manage Tracked Spells" button does nothing
- Spell list window empty

**Solutions:**

1. **Reload and retry:**

   ```bash
   /reload
   /headsup config
   ```

2. **Use command line:**

   ```bash
   /headsup listspells
   ```

3. **Check for addon conflicts:**
   - Try with minimal addon set

### **Tooltips Not Working**

**Symptoms:**

- No tooltips when hovering over spells
- Incomplete spell information

**Solutions:**

1. **Standard solutions:**

   - Try `/reload`
   - Check for UI addon conflicts

2. **Alternative information:**
   ```bash
   /headsup listspells  # Shows spell IDs and names
   ```

## ⚔️ Combat/Performance Issues

### **Lag or Frame Drops**

**Symptoms:**

- Game stutters when procs occur
- FPS drops during combat

**Solutions:**

1. **Reduce icon size:**

   ```bash
   /headsup size 20    # Smaller icons
   ```

2. **Disable spell names:**

   ```bash
   /headsup spellname  # Toggle off if enabled
   ```

3. **Remove unnecessary spells:**
   - Use GUI to remove spells you don't need

### **Buffs Not Updating Correctly**

**Symptoms:**

- Buffs stick around after expiring
- Timer inaccurate

**Solutions:**

1. **Force refresh:**

   ```bash
   /headsup clear
   /reload
   ```

2. **Check for combat log issues:**
   - Some private servers have modified combat logs
   - May affect buff detection

## 🔗 Addon Conflicts

### **Common Conflicting Addons**

**Buff/Aura Addons:**

- Power Auras Classic
- TellMeWhen
- WeakAuras (if present in WotLK)

**Solutions:**

1. **Test without conflicts:**

   - Disable other buff addons temporarily
   - Test Headsup alone

2. **Check load order:**
   - Ensure Headsup loads properly
   - Some addons modify aura events

## 📝 Error Messages

### **"Function not available"**

**Symptoms:**

- Error when using GUI features
- Commands fail with function errors

**Solutions:**

1. **Reload completely:**

   ```bash
   /reload
   ```

2. **Check addon loading:**
   - Ensure Headsup fully loaded
   - Look for loading errors

### **"Unknown command"**

**Symptoms:**

- `/headsup` not recognized
- Command system not working

**Solutions:**

1. **Verify addon enabled:**

   - Check at character selection
   - Restart WoW if needed

2. **Re-install addon:**
   - Fresh download and extraction
   - Verify file integrity

## 🆘 Getting Help

### **Before Reporting Issues**

1. **Try with minimal addons:**

   - Disable all other addons
   - Test if Headsup works alone

2. **Gather information:**

   - WoW version and client type
   - Complete error messages
   - Steps to reproduce

3. **Test basic functionality:**
   ```bash
   /headsup
   /headsup test
   /headsup toggle
   ```

### **Where to Get Help**

1. **Check this wiki:**

   - [FAQ](FAQ) for common questions
   - [Commands Reference](Commands-Reference) for syntax

2. **GitHub Issues:**

   - [Report bugs](https://github.com/tje3d/Headsup/issues)
   - Search existing issues first

3. **Community Support:**
   - WoW addon communities
   - Private server forums (if applicable)

### **Information to Include in Bug Reports**

- **WoW Version**: WotLK 3.3.5a (client details)
- **Headsup Version**: Check release/commit
- **Error Details**: Complete error messages
- **Reproduction Steps**: How to trigger the issue
- **Other Addons**: List of other installed addons
- **Server Type**: Official/private server details

---

**See Also:** [FAQ](FAQ) for common questions, or [Commands Reference](Commands-Reference) for command usage help.
