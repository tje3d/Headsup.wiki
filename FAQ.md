# ❓ Frequently Asked Questions

Common questions and answers about Headsup usage, features, and troubleshooting.

## 🔰 Getting Started

### **Q: What is Headsup and why do I need it?**

**A:** Headsup displays important buff procs in the center of your screen where you can see them immediately. Instead of watching your buff bar and potentially missing critical procs like Hot Streak, Brain Freeze, or Maelstrom Weapon, you'll see them prominently displayed where your attention is naturally focused during combat.

### **Q: Does Headsup work with all classes?**

**A:** Yes! Headsup comes pre-configured with optimal spell tracking for all 10 classes in WotLK. From Death Knight Killing Machine procs to Druid Eclipse states, every class has relevant spells tracked by default. See [Supported Spells](Supported-Spells) for the complete list.

### **Q: Do I need any other addons for Headsup to work?**

**A:** No! Headsup is completely self-contained and doesn't require any libraries or dependencies. Just install and use.

## ⚙️ Configuration

### **Q: How do I open the configuration interface?**

**A:** Use the command `/headsup config` or `/hu config`. This opens a comprehensive GUI where you can adjust all settings with sliders and buttons.

### **Q: Can I change the position of the buff icons?**

**A:** Yes! Use `/headsup yoffset <number>` to adjust vertical position. Negative numbers move icons higher on screen, positive numbers move them lower. The default is -50 (slightly above center).

### **Q: How do I make the icons bigger/smaller?**

**A:** Use `/headsup size <number>` where the number is between 8-128 pixels. The default is 26 pixels. Most players prefer 26-40 for visibility without being overwhelming.

### **Q: Can I disable spell names under the icons?**

**A:** Yes! Use `/headsup spellname` to toggle spell name display on/off. By default, spell names are hidden for a cleaner look.

## 🎯 Spell Management

### **Q: How do I add my trinket procs to tracking?**

**A:**

1. Find your trinket's spell ID on [Wowhead](https://wowhead.com)
2. Use `/headsup addspell <spellID>` or add it via the GUI
3. The proc will immediately start being tracked

**Example:** `/headsup addspell 71432` adds Deathbringer's Will proc.

### **Q: How do I remove spells I don't want to see?**

**A:** Use the GUI ("Manage Tracked Spells" button) to see all spells and remove them with one click, or use `/headsup removespell <spellID>` for specific spells.

### **Q: Can I reset everything back to defaults?**

**A:** Yes! Use `/headsup resetspells` to remove all custom spells and restore all removed default spells.

### **Q: Why doesn't my custom spell show up?**

**A:** Common reasons:

- **Wrong spell ID**: Verify on Wowhead
- **Not a buff**: Headsup tracks auras/buffs, not passive effects
- **Different expansion**: Ensure it's a WotLK spell
- **Not triggered**: The effect needs to actually proc

## 🔊 Sound Settings

### **Q: Can Headsup play sounds when procs occur?**

**A:** Yes! Enable sounds with `/headsup sound` and choose from 10+ built-in WoW sounds via `/headsup config`. Sounds only play for new procs, not refreshes.

### **Q: What sounds are available?**

**A:** Built-in options include:

- ShaysBell (default)
- Flute, Netherwind, PolyCow
- Yarrrr!, Broken Heart
- Millhouse quotes, creature sounds
- And more! See the full list in [Commands Reference](Commands-Reference).

### **Q: Can I use my own custom sound files?**

**A:** Yes, but they must be WoW-compatible sound files in the proper directory structure. Use `/headsup setsound <path>` with the full file path.

## 🎮 Usage Questions

### **Q: Do the icons show timers?**

**A:** Yes! Remaining duration appears above each icon in yellow text. Timers show minutes (e.g., "2m") for long buffs and seconds (e.g., "5.2") for short ones.

### **Q: What happens if I get multiple procs at once?**

**A:** Headsup displays them side-by-side horizontally, centered on your screen. You can adjust spacing between icons with `/headsup spacing <number>`.

### **Q: Does Headsup work in combat?**

**A:** Absolutely! Headsup is designed specifically for combat situations and has minimal performance impact. It tracks procs in real-time as they occur.

### **Q: Can I use Headsup for PvP?**

**A:** Yes! Many PvP players find it essential for tracking burst procs. You can add PvP-specific set bonuses and remove PvE-only effects to customize it for arena/battleground use.

## 🔧 Technical Questions

### **Q: Does Headsup affect my FPS/performance?**

**A:** Headsup is designed to be lightweight with minimal performance impact. The addon only creates frames for active buffs and cleans up automatically when buffs expire.

### **Q: Is Headsup compatible with other buff addons?**

**A:** Generally yes, but you might want to configure other addons to avoid redundancy. Headsup doesn't modify the default buff bar, so they can coexist.

### **Q: Will my settings be saved between sessions?**

**A:** Yes! All your configurations are automatically saved per-character and persist through game restarts and addon updates.

### **Q: Can I use Headsup on multiple characters?**

**A:** Yes! Each character has independent settings, so your mage can track different spells than your warrior.

## 🐛 Common Issues

### **Q: I installed Headsup but `/headsup` says "unknown command"**

**A:**

1. Check that Headsup is enabled at the character selection screen
2. Restart WoW completely (not just `/reload`)
3. Verify the addon folder structure: `Interface/AddOns/Headsup/Headsup.toc`

### **Q: The GUI won't open when I type `/headsup config`**

**A:**

1. Try `/reload` first
2. Use command line options instead: `/headsup size 32`, etc.
3. Check for addon conflicts by disabling other addons

### **Q: My icons appear in the wrong position or off-screen**

**A:** Reset position with `/headsup yoffset 0` to center them, then adjust as needed. Some UI scale addons can affect positioning.

### **Q: Buffs aren't disappearing when they should**

**A:** Use `/headsup clear` and `/reload`. Some server modifications can affect buff tracking timing.

## 📊 Advanced Usage

### **Q: Can I track consumable buffs like flasks?**

**A:** Yes! Add their spell IDs just like any other spell. For example, `/headsup addspell 17628` tracks Flask of the Titans.

### **Q: How do I find spell IDs for custom tracking?**

**A:**

1. Search the spell on [Wowhead](https://wowhead.com)
2. Look at the URL: `spell=12345` where 12345 is the ID
3. Use in-game addons like IdTip for tooltips
4. Check the combat log for specific spell events

### **Q: Can I share my configuration with other players?**

**A:** You can share your custom spell list by telling others the spell IDs you've added. They can then use `/headsup addspell <ID>` to add the same spells. Configuration files are character-specific and not easily transferable.

### **Q: How many spells can I track simultaneously?**

**A:** There's no hard limit, but for practical purposes, most players track 20-50 spells total. The display automatically arranges multiple active procs horizontally.

## 🎯 Class-Specific Questions

### **Q: I'm a mage - which procs are most important to track?**

**A:** For mages, prioritize:

- **Hot Streak** (critical for Fire)
- **Brain Freeze** (Frost DPS)
- **Fingers of Frost** (Frost shatter combos)
- **Missile Barrage** (Arcane DPS)
  All are tracked by default in Headsup.

### **Q: As a Death Knight, what should I focus on?**

**A:** Key DK procs include:

- **Killing Machine** (weapon critical strikes)
- **Rime** (free Howling Blast)
- **Desolation** (damage increase)
  All are pre-configured for tracking.

### **Q: I play multiple specs - can I have different configurations?**

**A:** Currently, settings are per-character, not per-spec. However, you can quickly add/remove spells as needed with `/headsup addspell` and `/headsup removespell`.

## 🎨 Customization

### **Q: Can I make Headsup look more minimal/clean?**

**A:** Yes! Try this minimal setup:

```bash
/headsup size 20        # Smaller icons
/headsup spacing 2      # Tight spacing
/headsup yoffset -60    # Close to center
# Keep spell names off, sounds off
```

### **Q: What's the best setup for raiding?**

**A:** For raids, try:

```bash
/headsup size 32        # Larger for visibility
/headsup spacing 6      # More space
/headsup yoffset -80    # Higher up
/headsup sound          # Audio alerts
/headsup spellname      # Names for clarity
```

### **Q: How do I set up Headsup for PvP?**

**A:** PvP configuration:

```bash
/headsup size 28        # Medium size
/headsup yoffset -120   # Higher position
/headsup sound          # Critical for burst windows
# Add PvP set bonuses, remove PvE trinkets
```

---

**Still have questions?** Check the [Troubleshooting](Troubleshooting) guide or visit our [GitHub Issues](https://github.com/tje3d/Headsup/issues) page!
