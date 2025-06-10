# 🛠️ Developer Guide

Technical documentation for developers who want to understand, modify, or contribute to the Headsup addon.

## 📋 Project Overview

Headsup is a World of Warcraft addon for Wrath of the Lich King 3.3.5a that displays important buff procs in the center of the player's screen. It's written in Lua and uses the WoW addon API.

### **Architecture**

```
Headsup/
├── Headsup.lua          # Core addon logic
├── HeadsupGUI.lua       # Configuration interface
├── Headsup.toc          # Addon metadata
└── README.md           # Documentation
```

### **Key Components**

1. **Core Engine** (`Headsup.lua`): Event handling, buff tracking, display management
2. **GUI System** (`HeadsupGUI.lua`): Configuration interface using AceConfig pattern
3. **Spell Database**: Pre-configured spell IDs for all classes
4. **Settings System**: Per-character saved variables

## 🏗️ Core Architecture

### **Addon Initialization**

```lua
-- Namespace setup
Headsup = {}
local addon = Headsup

-- Global spell database
TRACKED_SPELLS = {
    [51124] = true, -- Killing Machine
    [48108] = true, -- Hot Streak
    -- ... more spells
}

-- Default configuration
local defaults = {
    enabled = true,
    iconSize = 26,
    spacing = 4,
    yOffset = -50,
    -- ... more settings
}
```

### **Event System**

Headsup uses WoW's event system to track buffs:

```lua
-- Main event handler
local function OnEvent(self, event, ...)
    if event == "ADDON_LOADED" then
        -- Initialize addon
    elseif event == "COMBAT_LOG_EVENT_UNFILTERED" then
        -- Process combat log events
        local eventType = arg2
        if eventType == "SPELL_AURA_APPLIED" then
            -- Handle buff application
        elseif eventType == "SPELL_AURA_REMOVED" then
            -- Handle buff removal
        end
    end
end

-- Register events
eventFrame:RegisterEvent("ADDON_LOADED")
eventFrame:RegisterEvent("COMBAT_LOG_EVENT_UNFILTERED")
eventFrame:SetScript("OnEvent", OnEvent)
```

### **Frame Management**

Dynamic frame creation and positioning:

```lua
-- Create display frame for a spell
local function CreateSpellFrame(spellID)
    local frame = CreateFrame("Frame", frameName, mainFrame)
    frame:SetWidth(HeadsupDB.iconSize)
    frame:SetHeight(HeadsupDB.iconSize)

    -- Create spell icon texture
    frame.icon = frame:CreateTexture(nil, "BACKGROUND")
    frame.icon:SetAllPoints(frame)

    -- Timer and spell name text
    frame.timer = frame:CreateFontString(nil, "OVERLAY")
    frame.spellName = frame:CreateFontString(nil, "OVERLAY")

    return frame
end

-- Position all active frames horizontally
function PositionFrames()
    local activeFrames = {}
    for spellID, buffData in pairs(activeBuffs) do
        if buffData.frame and buffData.frame:IsShown() then
            table.insert(activeFrames, buffData.frame)
        end
    end

    local totalWidth = #activeFrames * HeadsupDB.iconSize +
                      (#activeFrames - 1) * HeadsupDB.spacing
    local startX = -totalWidth / 2 + HeadsupDB.iconSize / 2

    for i, frame in ipairs(activeFrames) do
        local x = startX + (i - 1) * (HeadsupDB.iconSize + HeadsupDB.spacing)
        frame:SetPoint("CENTER", mainFrame, "CENTER", x, 0)
    end
end
```

## 🎯 Spell Tracking System

### **Spell Database Structure**

The `TRACKED_SPELLS` table uses spell IDs as keys:

```lua
TRACKED_SPELLS = {
    -- Death Knight
    [51124] = true, -- Killing Machine
    [59052] = true, -- Rime (Freezing Fog)

    -- Mage
    [48108] = true, -- Hot Streak
    [44544] = true, -- Fingers of Frost

    -- Add more spells as needed
}
```

### **Dynamic Spell Management**

Custom spells are managed separately:

```lua
-- Check if a spell should be tracked
function IsSpellTracked(spellID)
    -- Check if removed by user
    if HeadsupDB.removedSpells and HeadsupDB.removedSpells[spellID] then
        return false
    end

    -- Check default spells or custom additions
    return TRACKED_SPELLS[spellID] or
           (HeadsupDB.customSpells and HeadsupDB.customSpells[spellID])
end

-- Get all currently tracked spells
function GetAllTrackedSpells()
    local allSpells = {}

    -- Add default spells that aren't removed
    for spellID in pairs(TRACKED_SPELLS) do
        if not HeadsupDB.removedSpells or not HeadsupDB.removedSpells[spellID] then
            allSpells[spellID] = true
        end
    end

    -- Add custom spells
    if HeadsupDB.customSpells then
        for spellID in pairs(HeadsupDB.customSpells) do
            allSpells[spellID] = true
        end
    end

    return allSpells
end
```

### **Buff Detection Logic**

```lua
-- Show buff when detected
function ShowBuff(spellID, duration)
    if not IsSpellTracked(spellID) then
        return
    end

    -- Check if this is a new buff (for sound)
    local isNewBuff = not activeBuffs[spellID] or
                      not activeBuffs[spellID].frame or
                      not activeBuffs[spellID].frame:IsShown()

    local buffData = activeBuffs[spellID] or {}

    -- Create frame if needed
    if not buffData.frame then
        buffData.frame = CreateSpellFrame(spellID)
    end

    -- Get actual expiration time from UnitAura
    local spellName = GetSpellInfo(spellID)
    if spellName then
        local _, _, _, _, _, _, expirationTime = UnitAura("player", spellName)
        if expirationTime then
            buffData.expireTime = expirationTime
        end
    end

    -- Show frame and play sound if needed
    buffData.frame:Show()
    activeBuffs[spellID] = buffData
    PositionFrames()

    if isNewBuff and HeadsupDB.enableSound then
        PlaySoundFile(HeadsupDB.soundChoice)
    end
end
```

## 🖥️ GUI System

### **Configuration Framework**

Headsup uses an AceConfig-inspired pattern for the GUI:

```lua
-- Option table structure
local optionsFrameModel = {
    name = "Headsup",
    handler = Headsup,
    type = "group",
    args = {
        enable = {
            type = "toggle",
            name = "Enable Addon",
            get = "IsHeadsupEnabled",
            set = "ToggleEnable",
            order = 2
        },
        iconSize = {
            type = "range",
            name = "Icon Size",
            min = 8,
            max = 128,
            step = 1,
            get = "GetIconSize",
            set = "SetIconSize",
            order = 3
        },
        -- More options...
    }
}
```

### **Getter/Setter Pattern**

```lua
-- Configuration getters and setters
function Headsup:GetIconSize()
    return HeadsupDB.iconSize
end

function Headsup:SetIconSize(info, value)
    HeadsupDB.iconSize = value
    if UpdateFrameSizes then
        UpdateFrameSizes()
    end
end
```

### **Spell List Management**

Interactive spell list with scrolling:

```lua
-- Create scrollable spell management interface
function Headsup:CreateSpellListFrame()
    -- Main frame
    spellListFrame = CreateFrame("Frame", "HeadsupSpellListFrame", UIParent)
    spellListFrame:SetWidth(520)
    spellListFrame:SetHeight(500)

    -- Scroll frame for large spell lists
    spellListScrollFrame = CreateFrame("ScrollFrame",
        "HeadsupSpellListScrollFrame", spellListFrame, "UIPanelScrollFrameTemplate")

    -- Content container
    spellListContent = CreateFrame("Frame", "HeadsupSpellListContent",
        spellListScrollFrame)
    spellListScrollFrame:SetScrollChild(spellListContent)
end

-- Create individual spell rows with tooltips and remove buttons
function Headsup:CreateSpellRow(spellID, yOffset)
    local row = CreateFrame("Frame", nil, spellListContent)

    -- Spell icon
    row.spellIcon = row:CreateTexture(nil, "ARTWORK")
    local spellName, _, spellIcon = GetSpellInfo(spellID)
    row.spellIcon:SetTexture(spellIcon)

    -- Spell link with tooltip
    row.spellLinkFrame = CreateFrame("Frame", nil, row)
    row.spellLinkFrame:SetScript("OnEnter", function(self)
        GameTooltip:SetOwner(self, "ANCHOR_RIGHT")
        local spellLink = GetSpellLink(spellID)
        if spellLink then
            GameTooltip:SetHyperlink(spellLink)
        end
        GameTooltip:Show()
    end)

    -- Remove button
    row.removeButton = CreateFrame("Button", nil, row, "UIPanelButtonTemplate")
    row.removeButton:SetScript("OnClick", function()
        Headsup:RemoveSpell(spellID)
        Headsup:RefreshSpellsList()
    end)

    return row
end
```

## 🔧 Settings System

### **Saved Variables Structure**

```lua
-- Default settings template
local defaults = {
    enabled = true,
    iconSize = 26,
    spacing = 4,
    yOffset = -50,
    showSpellName = false,
    timerFontSize = 12,
    spellNameFontSize = 9,
    customSpells = {},     -- User-added spells
    removedSpells = {},    -- User-removed default spells
    enableSound = false,
    soundChoice = "Sound\\Spells\\ShaysBell.wav"
}

-- Initialize settings with defaults
function addon:Initialize()
    for key, value in pairs(defaults) do
        if HeadsupDB[key] == nil then
            HeadsupDB[key] = value
        end
    end
end
```

### **Settings Storage Location**

```
World of Warcraft/WTF/Account/[Account]/[Server]/[Character]/SavedVariables/Headsup.lua
```

Example saved file:

```lua
HeadsupDB = {
    ["enabled"] = true,
    ["iconSize"] = 32,
    ["spacing"] = 6,
    ["yOffset"] = -80,
    ["customSpells"] = {
        [71432] = true,  -- Custom trinket
        [64741] = true,  -- Custom trinket
    },
    ["removedSpells"] = {
        [48108] = true,  -- Removed Hot Streak
    },
    ["enableSound"] = true,
    ["soundChoice"] = "Sound\\Spells\\ShaysBell.wav"
}
```

## 🎮 Command System

### **Slash Command Registration**

```lua
-- Register slash commands
SLASH_HEADSUP1 = "/headsup"
SLASH_HEADSUP2 = "/hu"

SlashCmdList["HEADSUP"] = function(msg)
    local cmd, arg = msg:match("^(%S*)%s*(.-)$")
    cmd = string.lower(cmd or "")

    if cmd == "config" then
        -- Open GUI
    elseif cmd == "size" then
        local size = tonumber(arg)
        if size and size >= 8 and size <= 128 then
            HeadsupDB.iconSize = size
            UpdateFrameSizes()
        end
    -- More commands...
    end
end
```

### **Input Validation**

```lua
-- Validate numeric inputs
elseif cmd == "size" then
    local size = tonumber(arg)
    if size and size >= 8 and size <= 128 then
        HeadsupDB.iconSize = size
        UpdateFrameSizes()
        print("Headsup: Icon size set to " .. size)
    else
        print("Headsup: Current icon size is " .. HeadsupDB.iconSize)
        print("Usage: /headsup size <number> (8-128)")
    end
```

## 🔍 Performance Considerations

### **Frame Management**

- **Lazy Creation**: Frames only created when needed
- **Automatic Cleanup**: Frames hidden when buffs expire
- **Minimal Updates**: Only update visible frames

### **Event Optimization**

```lua
-- Efficient event handling
local function OnEvent(self, event, ...)
    if event == "COMBAT_LOG_EVENT_UNFILTERED" then
        local eventType = arg2

        -- Only process relevant events
        if eventType == "SPELL_AURA_APPLIED" or
           eventType == "SPELL_AURA_REMOVED" then

            -- Only process player events
            if arg7 == UnitName("player") then
                local spellID = arg9
                if IsSpellTracked(spellID) then
                    -- Process the event
                end
            end
        end
    end
end
```

### **Timer System**

```lua
-- Efficient timer updates
local function UpdateAllTimers()
    local currentTime = GetTime()

    for spellID, buffData in pairs(activeBuffs) do
        if buffData.expireTime then
            local timeLeft = buffData.expireTime - currentTime

            if timeLeft <= 0 then
                HideBuff(spellID)
            else
                UpdateTimer(buffData.frame, timeLeft)
            end
        end
    end
end

-- Use OnUpdate for timer updates
local timerFrame = CreateFrame("Frame")
timerFrame:SetScript("OnUpdate", UpdateAllTimers)
```

## 🧪 Testing & Debugging

### **Test Functions**

```lua
-- Built-in testing
function Headsup:TestDisplay()
    ShowBuff(12536, 15) -- Arcane Concentration
    ShowBuff(48108, 20) -- Hot Streak
    ShowBuff(53817, 30) -- Maelstrom Weapon
end

-- Debug spell information
function DebugSpell(spellID)
    local spellName, _, spellIcon = GetSpellInfo(spellID)
    print("Spell ID: " .. spellID)
    print("Name: " .. (spellName or "Unknown"))
    print("Icon: " .. (spellIcon or "None"))
    print("Tracked: " .. tostring(IsSpellTracked(spellID)))
end
```

### **Common Debug Commands**

```lua
-- Useful for development
/dump activeBuffs              -- See active buff data
/dump HeadsupDB               -- See current settings
/headsup listspells           -- List tracked spells
/run DebugSpell(12345)        -- Debug specific spell
```

## 🔌 Extension Points

### **Adding New Commands**

```lua
-- In the SlashCmdList function
elseif cmd == "mycommand" then
    local value = tonumber(arg)
    if value then
        -- Process the command
        print("My command executed with value: " .. value)
    else
        print("Usage: /headsup mycommand <number>")
    end
```

### **Custom Event Handling**

```lua
-- Add new event handlers
local function OnEvent(self, event, ...)
    -- Existing handlers...

    elseif event == "MY_CUSTOM_EVENT" then
        -- Handle custom event
        local customData = ...
        ProcessCustomEvent(customData)
    end
end

-- Register new events
eventFrame:RegisterEvent("MY_CUSTOM_EVENT")
```

### **Extending Spell Database**

```lua
-- Add class-specific spell sets
local PRIEST_SPELLS = {
    [33151] = true,  -- Surge of Light
    [63731] = true,  -- Serendipity
    -- More priest spells...
}

-- Merge into main database
for spellID, _ in pairs(PRIEST_SPELLS) do
    TRACKED_SPELLS[spellID] = true
end
```

## 📦 Build & Distribution

### **TOC File Requirements**

```
## Interface: 30300
## Title: Headsup
## Notes: Displays important buffs in the middle of the screen
## Author: YourName
## Version: 1.0.0
## SavedVariables: HeadsupDB

Headsup.lua
HeadsupGUI.lua
```

### **File Structure for Distribution**

```
Headsup.zip
└── Headsup/
    ├── Headsup.lua
    ├── HeadsupGUI.lua
    ├── Headsup.toc
    └── README.md
```

### **Version Compatibility**

- **Interface Version**: 30300 (WotLK 3.3.0+)
- **API Compatibility**: Uses standard WoW API functions
- **No External Dependencies**: Self-contained addon

## 🤝 Contributing

### **Code Style Guidelines**

1. **Use descriptive variable names**
2. **Comment complex logic**
3. **Follow WoW addon conventions**
4. **Test thoroughly before submitting**

### **Adding New Features**

1. **Check existing functionality** first
2. **Maintain backward compatibility**
3. **Update documentation**
4. **Add appropriate error handling**

### **Submitting Changes**

1. **Fork the repository**
2. **Create feature branch**
3. **Test changes thoroughly**
4. **Submit pull request with description**

---

**See Also:** [Installation Guide](Installation-Guide) for setup, or [Troubleshooting](Troubleshooting) for common development issues.
