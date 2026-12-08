<div align="center">

# Mage Utility

**Mage teleport, portal, and mana gem interface for World of Warcraft Vanilla 1.12.**

[![Version](https://img.shields.io/badge/version-1.2.0-blue.svg)](#changelog)
[![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b.svg)](LICENSE)
![WoW Version](https://img.shields.io/badge/WoW-1.12.x-orange.svg)
![Class](https://img.shields.io/badge/Class-Mage-69ccf0.svg)

</div>

---

## Table of Contents
- [About the Project](#about-the-project)
- [Key Features](#key-features)
- [Installation](#installation)
- [Usage](#usage)
- [Default Spells](#default-spells)
- [Customization](#customization)
- [Technical Details](#technical-details)
- [File Structure](#file-structure)
- [Troubleshooting](#troubleshooting)
- [Requirements](#requirements)
- [Known Limitations](#known-limitations)
- [Credits & Contact](#credits-and-contact)
- [Changelog](#changelog)
- [License](#license)

---

## About the Project

Mage Utility is a standalone World of Warcraft Vanilla (1.12.x) addon that consolidates Mage teleports, portals, and mana gems into a single sectioned interface. It validates spell availability in real time against learned spells, reagents in bags, current mana, and combat state.

---

## Key Features
- **Organized Interface**: Displays all teleports, portals, and mana gems in a sectioned window.
- **Rune Counter**: Shows real-time counts of available teleportation and portal runes.
- **Spell Validation**: Disables buttons when:
  - The spell is not learned.
  - Reagents are insufficient (displays a `"0"` counter).
  - Current mana is insufficient to cast the spell.
  - The character is in combat (teleports and portals only).
  - Updates dynamically as mana changes or combat status shifts.
- **Configurable Window Closing**:
  - Configurable window closing behavior via constants in `MageUtility.lua`.
  - Default behavior: closes after casting teleports and portals, remains open for mana gems.
  - Controlled per spell type through `MageUtility.CloseOnCast`.
- **Status Tooltips**: Displays specific reasons for disabled spells (missing mana, in combat, missing reagent).
- **Dynamic Width**: Adjusts window width based on the number of spells available in each section.
- **Per-Character Settings**: Saves window position individually for each character.
- **Faction Detection**: Displays only spells matching the character's faction (Alliance or Horde).

---

## Installation

### Method 1: Direct Download (Recommended)
1. Click the **`<> Code`** button at the top of the repository page.
2. Select **Download ZIP**.
3. Extract the ZIP file.
4. Rename the folder from `MageUtility-main` to `MageUtility` (if needed).
5. Move the `MageUtility` folder to `World of Warcraft/Interface/AddOns/`.
6. Restart WoW or type `/reload` in-game.

### Method 2: Git Clone
Navigate to the WoW installation folder's `Interface/AddOns/` directory and run:
```bash
git clone https://github.com/Devilquest/MageUtility.git
```

### Verification
After installation, the folder structure should match:
```text
World of Warcraft/
└── Interface/
    └── AddOns/
        └── MageUtility/
            ├── MageUtility.toc
            ├── MageUtility.lua
            ├── Modules/
            │   ├── Portals.lua
            │   ├── Teleports.lua
            │   └── ManaGems.lua
            └── UI/
                └── MainFrame.lua
```

**Common Issues:**
- **Incorrect (too nested)**: `AddOns/MageUtility-main/MageUtility/`
- **Correct**: `AddOns/MageUtility/`

---

## Usage

### Commands
- `/mage` or `/mu`: Toggle the Mage Utility window.

*Tip: Create a macro containing `/mage` and drag it to an action bar for quick access.*

### Interface Controls

The window displays three sections:
1. **Teleports**: All learned teleportation spells.
2. **Portals**: All portal spells with rune counters.
3. **Mana Gems**: Conjure Mana Gem spells of all available types.

**Button Interactions:**
- **Left Click**: Cast the spell.
- **Hover**: Display the native game tooltip with spell information and status messages.
- **Drag Title Bar**: Move the window (position is saved per character).

Each button displays:
- Spell icon with the native game tooltip on hover.
- Reagent counter (bottom-right corner) for teleports and portals.
- Disabled state (grayed out) when the spell cannot be cast.
- Status messages in the tooltip explaining why a spell is disabled.

**Spell Validation:**
Buttons are disabled if:
- The spell is not learned.
- Reagents are insufficient (displays `"0"` counter).
- Current mana is below the spell's required mana cost.
- The character is in combat (teleports and portals only).

---

## Default Spells

### Alliance
**Teleports & Portals:**
- [Teleport: Stormwind](https://www.wowhead.com/classic/spell=3561) / [Portal: Stormwind](https://www.wowhead.com/classic/spell=10059)
- [Teleport: Ironforge](https://www.wowhead.com/classic/spell=3562) / [Portal: Ironforge](https://www.wowhead.com/classic/spell=11416)
- [Teleport: Darnassus](https://www.wowhead.com/classic/spell=3565) / [Portal: Darnassus](https://www.wowhead.com/classic/spell=11419)

### Horde
**Teleports & Portals:**
- [Teleport: Orgrimmar](https://www.wowhead.com/classic/spell=3567) / [Portal: Orgrimmar](https://www.wowhead.com/classic/spell=11417)
- [Teleport: Thunder Bluff](https://www.wowhead.com/classic/spell=3566) / [Portal: Thunder Bluff](https://www.wowhead.com/classic/spell=11420)
- [Teleport: Undercity](https://www.wowhead.com/classic/spell=3563) / [Portal: Undercity](https://www.wowhead.com/classic/spell=11418)

### Mana Gems (Both Factions)
- [Mana Agate](https://www.wowhead.com/classic/spell=759) (Level 28, 530 mana)
- [Mana Jade](https://www.wowhead.com/classic/spell=3552) (Level 38, 800 mana)
- [Mana Citrine](https://www.wowhead.com/classic/spell=10053) (Level 48, 1130 mana)
- [Mana Ruby](https://www.wowhead.com/classic/spell=10054) (Level 58, 1470 mana)

---

## Customization

### Window Close Behavior
Control whether the window closes after casting spells by editing `MageUtility.lua`:

```lua
-- Window close behavior constants
MageUtility.CloseOnCast = {
    TELEPORTS = true,   -- Set to false to keep window open after teleporting
    PORTALS = true,     -- Set to false to keep window open after creating portals
    MANAGEMS = false    -- Set to true to close window after conjuring gems
}
```

**Default Behavior:**
- **Teleports**: Window closes after casting.
- **Portals**: Window closes after casting.
- **Mana Gems**: Window stays open (useful for conjuring multiple gems in sequence).

**Example Use Cases:**
- Set all values to `false` to keep the window open after every cast.
- Set `MANAGEMS = true` when conjuring only one gem at a time.

### Mana Cost Configuration
The addon tracks mana costs to disable spells when current mana is insufficient. Mana costs can be defined in two ways:

#### Shared Mana Costs (Teleports & Portals)
Teleports and portals use **shared constants** defined in `MageUtility.lua`:

```lua
-- Mana cost constants
MageUtility.ManaCosts = {
    TELEPORT = 120,  -- All teleports cost 120 mana
    PORTAL = 850     -- All portals cost 850 mana
}
```

These constants are referenced in each spell entry:
```lua
-- In Teleports.lua or Portals.lua
{
    name = "Teleport: Stormwind",
    icon = "Interface\\Icons\\Spell_arcane_teleportstormwind",
    reagent = MageUtility.Reagents.TELEPORT_RUNE,
    manaCost = MageUtility.ManaCosts.TELEPORT  -- Uses the shared constant
}
```

- **To change all teleport costs**: Edit the `TELEPORT` value in `MageUtility.lua`.
- **To change all portal costs**: Edit the `PORTAL` value in `MageUtility.lua`.

#### Individual Mana Costs (Mana Gems)
Mana Gems define **individual costs** in each spell entry in `Modules/ManaGems.lua`:

```lua
MageUtility.ManaGems.Data = {
    {
        name = "Conjure Mana Agate",
        icon = "Interface\\Icons\\Inv_misc_gem_emerald_01",
        manaCost = 530  -- Specific cost for this gem
    },
    {
        name = "Conjure Mana Jade",
        icon = "Interface\\Icons\\Inv_misc_gem_emerald_02",
        manaCost = 800  -- Different cost
    },
    {
        name = "Conjure Mana Citrine",
        icon = "Interface\\Icons\\Inv_misc_gem_opal_01",
        manaCost = 1130
    },
    {
        name = "Conjure Mana Ruby",
        icon = "Interface\\Icons\\Inv_misc_gem_ruby_01",
        manaCost = 1470
    }
}
```

**To change a specific gem's cost**: Edit the `manaCost` value in that gem's entry.

#### Adding Mana Costs to Custom Spells
When adding custom spells, either approach works:

**Option 1: Use a shared constant (recommended for spell groups)**
```lua
-- First, add to MageUtility.lua if needed
MageUtility.ManaCosts = {
    TELEPORT = 120,
    PORTAL = 850,
    MY_CUSTOM_SPELL = 500  -- New constant
}

-- Then reference it in the spell entry
{
    name = "My Custom Spell",
    icon = "Interface\\Icons\\Spell_custom",
    manaCost = MageUtility.ManaCosts.MY_CUSTOM_SPELL
}
```

**Option 2: Define inline (for unique spells)**
```lua
{
    name = "My Unique Spell",
    icon = "Interface\\Icons\\Spell_unique",
    manaCost = 650  -- Specified inline
}
```

*Note: The `manaCost` field is optional. If omitted, mana validation is skipped for that spell.*

### Adding New Spells
Add new spells by editing the data files in `Modules/`:

#### Adding a New Teleport
Edit `Modules/Teleports.lua`:
```lua
Alliance = {
    -- Existing teleports...
    {
        name = "Teleport: Moonglade",
        icon = "Interface\\Icons\\Spell_arcane_teleportmoonglade",
        reagent = MageUtility.Reagents.TELEPORT_RUNE,  -- Recommended: predefined constant
        manaCost = MageUtility.ManaCosts.TELEPORT      -- Shared constant (120 mana)
    }
}
```

**Alternative (inline reagent):**
```lua
Alliance = {
    -- Existing teleports...
    {
        name = "Teleport: Moonglade",
        icon = "Interface\\Icons\\Spell_arcane_teleportmoonglade",
        reagent = {
            id = 17031,  -- Rune of Teleportation
            name = "Rune of Teleportation",
            count = 1
        },
        manaCost = MageUtility.ManaCosts.TELEPORT
    }
}
```

#### Adding a New Portal
Edit `Modules/Portals.lua`:
```lua
Horde = {
    -- Existing portals...
    {
        name = "Portal: Silvermoon",
        icon = "Interface\\Icons\\Spell_arcane_portalsilvermoon",
        reagent = MageUtility.Reagents.PORTAL_RUNE,  -- Recommended: predefined constant
        manaCost = MageUtility.ManaCosts.PORTAL      -- Shared constant (850 mana)
    }
}
```

**Alternative (inline reagent):**
```lua
Horde = {
    -- Existing portals...
    {
        name = "Portal: Silvermoon",
        icon = "Interface\\Icons\\Spell_arcane_portalsilvermoon",
        reagent = {
            id = 17032,  -- Rune of Portals
            name = "Rune of Portals",
            count = 1
        },
        manaCost = MageUtility.ManaCosts.PORTAL
    }
}
```

#### Adding a New Mana Gem
Edit `Modules/ManaGems.lua`:
```lua
MageUtility.ManaGems.Data = {
    -- Existing gems...
    {
        name = "Conjure Mana Diamond",
        icon = "Interface\\Icons\\Inv_misc_gem_diamond_01",
        manaCost = 1800  -- Individual cost defined here
    }
}
```

**Predefined Reagents** (available in `MageUtility.lua`):
- `MageUtility.Reagents.TELEPORT_RUNE`: Rune of Teleportation (ID `17031`)
- `MageUtility.Reagents.PORTAL_RUNE`: Rune of Portals (ID `17032`)

**Field Explanations:**
- **`name`**: Exact spell name as shown in the spellbook (case-sensitive).
- **`icon`**: Game texture path for the spell icon.
  - Check existing entries in `Modules/` for format examples.
  - Icon names can be found on [Wowhead Classic](https://www.wowhead.com/classic/) on the spell's page.
  - Common path format: `Interface\\Icons\\Spell_arcane_teleportironforge` (use double backslashes `\\`).
  - Icon paths are case-insensitive in Vanilla, though exact Wowhead casing is recommended for consistency.
- **`reagent`** (optional):
  - **`id`**: Item ID from Wowhead (`wowhead.com/classic/item=17031`).
  - **`name`**: Readable item name for tooltip display.
  - **`count`**: Number of reagents consumed per cast.
- **`manaCost`** (optional):
  - For Teleports/Portals: use `MageUtility.ManaCosts.TELEPORT` or `MageUtility.ManaCosts.PORTAL`.
  - For Mana Gems: specify the numeric mana cost.
  - If omitted, no mana validation is performed for that spell.

**Notes:**
- Spell names must match the in-game spellbook name exactly (including colons and capitalization).
- `icon` must reference a valid texture path from the WoW client.
- Reagent info is optional for conjured or reagent-free spells (such as mana gems).
- Window width adjusts to accommodate additional spells in each section.

---

## Technical Details
- **Dynamic Width Calculation**: Computes window width based on the section with the most spells (`max_buttons * 50 + padding`).
- **Per-Character Storage**: Uses `SavedVariablesPerCharacter` (`MageUtility_Config`) to store window position independently per character.
- **Event-Driven Bag Scanning**: Updates reagent counts on `BAG_UPDATE` events.
- **Real-Time Mana Tracking**: Updates mana availability on `UNIT_MANA` events.
- **Combat Detection**: Uses `PLAYER_REGEN_DISABLED` and `PLAYER_REGEN_ENABLED` events to track combat state.
- **No Cooldown Tracking**: Omitted because these spells have no cooldowns in Vanilla.
- **Native Tooltips**: Displays native in-game spell tooltips via spellbook lookup using `GetSpellID()`.
- **Status Messages**: Tooltips append specific reasons when a spell is disabled.

---

## File Structure

```text
MageUtility/
├── MageUtility.toc      Addon manifest (defines load order)
├── MageUtility.lua      Core initialization and utilities
├── Modules/
│   ├── Portals.lua      Portal spell definitions
│   ├── Teleports.lua    Teleport spell definitions
│   └── ManaGems.lua     Mana gem spell definitions
└── UI/
    └── MainFrame.lua    UI rendering and interaction logic
```

---

## Troubleshooting

**The window does not appear:**
- Check if the addon is enabled in the AddOns menu at character selection.
- Run `/reload` to refresh the UI.
- Verify the folder structure: `Interface/AddOns/MageUtility/`.

**Buttons are grayed out:**
- Confirm the spell has been learned from a class trainer.
- Check for [Rune of Teleportation](https://www.wowhead.com/classic/item=17031) or [Rune of Portals](https://www.wowhead.com/classic/item=17032) in bags.
- Verify sufficient mana to cast the spell.
- Confirm the character is out of combat (for teleports and portals).
- Verify character level requirements (see Default Spells above).
- Hover over the button to read the specific disable reason in the tooltip.

**Window position resets:**
- Position is saved per character in `SavedVariables`.
- Exit the game properly (avoid `Alt+F4`) to save settings to disk.
- `/reload` preserves the saved position.

**Reagent counter shows `"0"` despite having runes:**
- Close and reopen bags to trigger a `BAG_UPDATE` event.
- Run `/reload` to force a reagent count refresh.

**Buttons do not update when mana changes:**
- Keep the window open when mana changes (`UNIT_MANA` updates run while visible).
- Run `/reload` if the issue persists.
- Confirm World of Warcraft 1.12.x is running (`UNIT_MANA` event support).

---

## Requirements
- **Game Version**: World of Warcraft 1.12.x (Vanilla).
- **Dependencies**: None (standalone addon).

---

## Known Limitations
- Compatible only with World of Warcraft Vanilla 1.12.x.
- Spell names must match exact spellbook spelling and capitalization.
- Icons must use valid texture paths from the game client.
- Does not support spell ranks or alternative versions.

---

## Credits & Contact <a id="credits-and-contact"></a>

### Authors
- **Devilquest** - *Lead Developer* - [@devilquest](https://github.com/devilquest)

### Related Projects
- **[RaidConsumableChecker](https://github.com/Devilquest/RaidConsumableChecker)**: WoW 1.12 raid consumable tracker with inventory counts and buff timers.
- **[VendorPriceScan](https://github.com/Devilquest/VendorPriceScan)**: WoW 1.12 addon for scanning and storing item vendor prices.
- **[AHPriceChecker](https://github.com/Devilquest/AHPriceChecker)**: WoW 1.12 addon that highlights Auction House buyouts below vendor sell price.
- **[AHPriceMemory](https://github.com/Devilquest/AHPriceMemory)**: WoW 1.12 addon that remembers and auto-fills Auction House prices per item and stack size.

---

## Changelog

### [1.2.0]
- **Added**: Real-time mana and combat validation.
  - **Mana cost validation**: Buttons disable when current mana is below the configured `manaCost`, with centralized `MageUtility.ManaCosts` constants.
  - **Combat detection**: Teleports and portals disable during combat via `PLAYER_REGEN_DISABLED` and `PLAYER_REGEN_ENABLED`.
  - **Real-time event updates**: Spell availability updates dynamically on `UNIT_MANA` and combat state transitions.
  - **Status tooltips**: Added specific tooltip messages for disabled spells (no mana, in combat, missing reagent).

### [1.1.0]
- **Added**: Configurable window close behavior.
  - **Close-on-cast constants**: Added `MageUtility.CloseOnCast` in `MageUtility.lua` to control window closure independently for Teleports, Portals, and Mana Gems.

### [1.0.0]
- **Added**: Initial release.
  - **Sectioned Mage interface**: Support for Vanilla Alliance and Horde teleports, portals, and mana gem conjuration.
  - **Reagent and layout support**: Real-time reagent tracking, per-character saved window positions, and dynamic window width adjustment.

---

## License
This project is licensed under the [MIT License](LICENSE).

Copyright &copy; 2025 Devilquest.

---

## Donations
**Donations are always greatly appreciated. Thank you for your support!**

<div align="center">
<a href="https://www.buymeacoffee.com/devilquest" target="_blank"><img src="https://i.imgur.com/RHHFQWs.png" alt="Buy Me A Dinosaur"></a>
</div>
