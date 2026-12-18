
# Quake 2 Wizard Mod

**Developer:** Guriqbal Manyani  
**Engine:** Original Quake 2 (1997)  
**Language:** C  
**Development Environment:** Visual Studio

---

## Overview

Quake 2 Wizard Mod transforms the original Quake 2 weapons into magical spells and introduces RPG-inspired gameplay mechanics, including mana regeneration, spell cooldowns, elemental affinities, status effects, and collectible artifacts.

## Table of Contents

- Installation
- Controls
- Personal Deliverables
- Common Deliverables
- Testing Instructions
- Source Code Overview
- Known Limitations
- Credits

---

## Installation

### Requirements

- Original Quake 2 (1997), not the 2023 rerelease.
- An installation of Quake 2 with its original game assets.
- Visual Studio with C/C++ development tools for building from source.

### Setup Instructions

1. Open the `quake2-full` solution in Visual Studio.
2. Select `Release | Win32`.
3. Build the `game` project.
4. Create a folder named `Fall2026Mod` inside your Quake 2 installation directory.
5. Place `gamex86.dll` and `autoexec.cfg` inside that folder.

### Folder Structure

```text
Quake 2/
├── quake2.exe
├── baseq2/
└── Fall2026Mod/
    ├── gamex86.dll
    └── autoexec.cfg
```

### Launching the Mod

Launch Quake 2 using:

```bash
quake2.exe +set game Fall2026Mod
```

Alternatively, enter the following commands in the game console:

```text
disconnect
set game Fall2026Mod
map base1
```

### Configuration

The `autoexec.cfg` file should contain:

```cfg
set scr_centertime 30

bind h "wizardhelp"
bind f "fireball"
bind t "teleport"
bind m "mana"
```

If the configuration does not load automatically, enter:

```text
exec autoexec.cfg
```

---

## Controls

| Key | Action |
|---|---|
| W, A, S, D | Movement, if using WASD bindings |
| Mouse | Aim |
| Left Mouse Button | Cast equipped weapon spell |
| Number Keys | Switch weapons/spells |
| H | Open help screen |
| F | Cast standalone Fireball |
| T | Teleport |
| M | Display mana |
| ~ | Open console |

---

## Personal Deliverables

### 1. Ten Weapon Spells

The original weapons have been modified into magical spells while retaining their existing models and inventory names.

| Original Weapon | Spell | Ability | Cooldown |
|---|---|---|---|
| Blaster | Arcane Bolt | Magical projectile | 0.5s |
| Shotgun | Ice Shards | Freezes enemies without direct damage | 3s |
| Super Shotgun | Wind Blast | Pushes nearby enemies away | 2s |
| Machinegun | Poison Stinger | Applies poison damage | 0.2s |
| Chaingun | Lightning Barrage | Shocks and stuns enemies | 0.3s |
| Grenades | Gravity Orb | Pulls enemies toward the grenade | 5s |
| Grenade Launcher | Meteor Blast | Explodes and applies burn | 3s |
| Rocket Launcher | Fireball | Explosive fire projectile | 2s |
| Hyperblaster | Arcane Beam | Slows enemy movement | 0.2s |
| Railgun | Frost Spear | Pierces and freezes enemies | 5s |

### 2. Spell Cooldown System

Each spell has an independent cooldown timer.

- Prevents continuous spell spamming.
- Preserves cooldowns when switching weapons.
- Displays the remaining cooldown on the HUD.
- Supports cooldown reduction through the Time Amulet.

### 3. Status Effect System

Five status effects have been implemented.

| Status Effect | Description | Base Duration |
|---|---|---|
| Freeze | Pauses normal enemy AI and animations | 3s or 6s |
| Poison | Deals 5 damage per second | 5s |
| Shock | Temporarily stuns enemies | 0.5s |
| Burn | Deals 5 fire damage per second | 5s |
| Slow | Reduces normal AI movement speed by 90% | 5s |

Colored visual effects are used to indicate several active status effects.

### 4. Elemental Affinity

Different monsters have strengths and weaknesses against magical elements.

| Affinity | Damage Multiplier |
|---|---|
| Resistant | 0.5x |
| Neutral | 1.0x |
| Weak | 1.5x |

#### Monster Affinities

| Monster | Resistance | Weakness |
|---|---|---|
| Soldier | Lightning | Ice |
| Tank | Fire | Lightning |
| Gunner | Poison | Fire |
| Mutant | Ice | Poison |
| Berserker | Fire | Ice |
| Gladiator | Arcane | Lightning |

Elemental affinities also affect the duration of Freeze, Shock, and Slow.

### 5. Artifacts

Five existing pickups have been converted into artifacts that improve player statistics.

| Artifact | Original Item | Bonus |
|---|---|---|
| Mana Crystal | Invulnerability | +50 maximum mana |
| Heart Stone | Adrenaline | +50 maximum health |
| Wind Boots | Environment Suit | +25% movement input |
| Arcane Ring | Quad Damage | +25% elemental spell damage |
| Time Amulet | Silencer | 30% shorter cooldowns |

Artifacts activate automatically when collected. Duplicate pickups cannot stack their bonuses while the ownership flag is active.

---

## Additional Features

### Mana System

- Starting mana: 100
- Regeneration: 5 mana per second
- Fireball cost: 25 mana
- Teleportation cost: 30 mana

Mana automatically regenerates and cannot exceed its maximum capacity.

### Teleportation

The player can instantly teleport up to 300 units forward. Collision traces are used to prevent movement through walls and solid objects.

---

## Common Deliverables

| Deliverable | Implementation |
|---|---|
| Welcome Screen | Displays a welcome message and help instructions when entering the mod |
| Separate Mod Folder | Uses the `Fall2026Mod` folder |
| README | Documents installation, gameplay, and testing |
| Custom HUD | Displays mana, live weapon cooldown, and artifact count |
| Help Screen | Displays spell descriptions and instructions when H is pressed |

---

## Testing Instructions

### Preparing the Game

Open the console and enter:

```text
map base1
god
notarget
give weapons
give ammo
```

These commands provide the weapons and ammunition needed for testing while preventing the player from taking damage.

Avoid using `give all` before testing individual artifacts.

### Testing Weapons and Cooldowns

Equip each weapon using the following commands:

```text
use blaster
use shotgun
use super shotgun
use machinegun
use chaingun
use grenades
use grenade launcher
use rocket launcher
use hyperblaster
use railgun
```

For each weapon, verify that:

- The spell fires correctly.
- Its special ability works.
- The HUD displays its remaining cooldown.
- The weapon can fire again after the cooldown expires.
- Switching weapons does not reset the cooldown.

Additional grenade ammunition can be obtained using:

```text
give grenades 50
```

### Testing Mana and Special Abilities

```text
mana
fireball
mana
teleport
mana
```

Verify that mana decreases after casting abilities and regenerates over time.

### Testing Status Effects

| Weapon | Expected Result |
|---|---|
| Shotgun | Enemy freezes |
| Machinegun | Enemy receives periodic poison damage |
| Chaingun | Enemy is temporarily stunned |
| Grenade Launcher | Enemy receives periodic burn damage |
| Hyperblaster | Enemy movement slows down |

Toggle `notarget` off if necessary to observe normal enemy movement.

### Testing Elemental Affinity

| Monster | Weapon | Expected Multiplier |
|---|---|---|
| Soldier | Railgun | 1.5x |
| Soldier | Chaingun | 0.5x |
| Berserker | Grenade Launcher | 0.5x |
| Berserker | Railgun | 1.5x |
| Gunner | Machinegun | 0.5x |
| Gunner | Grenade Launcher | 1.5x |
| Tank | Grenade Launcher | 0.5x |
| Tank | Chaingun | 1.5x |

Additional enemy types can be found by loading other maps, such as:

```text
map ware2
```

### Testing Artifacts

Collect the artifacts individually using:

```text
give Invulnerability
give Adrenaline
give Environment Suit
give Quad Damage
give Silencer
```

Verify that:

- Maximum mana increases to 150.
- Maximum health increases by 50.
- Movement input increases.
- Elemental spell damage increases.
- Railgun cooldown decreases from 5s to 3.5s.
- The artifact counter reaches 5/5.
- Duplicate artifacts do not stack.

### Testing the User Interface

- Confirm that the welcome message appears.
- Press H to access the help screen.
- Confirm that the mana HUD updates.
- Confirm that the cooldown counts down automatically.
- Confirm that the artifact counter updates.
- Restart the mod to verify that the configuration loads correctly.

---

## Source Code Overview

| Source File | Responsibility |
|---|---|
| `g_local.h` | Custom variables, spell identifiers, and HUD statistics |
| `g_cmds.c` | Player commands, special abilities, and help screen |
| `p_client.c` | Mana regeneration, player initialization, and welcome screen |
| `g_weapon.c` | Spell behavior, projectiles, and status effects |
| `p_weapon.c` | Weapon firing behavior and cooldowns |
| `g_monster.c` | Enemy movement and status effect behavior |
| `g_main.c` | Poison and burn damage over time |
| `g_combat.c` | Elemental affinity and damage multipliers |
| `g_items.c` | Artifact pickups and stat bonuses |
| `p_hud.c` | Live HUD statistics |
| `g_spawn.c` | Custom HUD layout |

---

## Known Limitations

- Original weapon models, item models, and ammunition requirements are retained.
- Standalone Fireball and Teleportation are not included in the weapon cooldown HUD.
- Wind Boots may be limited by the original engine's maximum movement speed.
- Freeze and Shock do not disable all physics-driven movement.
- Artifact persistence across level transitions and save/load requires separate verification.
- Old save files may be incompatible with the modified player and entity structures.
- The welcome and help message duration also affects other centered messages.

---

## Credits

Developed by **Guriqbal Manyani** as a final project for the Quake 2 modding course.

Built using the original Quake 2 GPL source code released by id Software.

Original game assets belong to their respective owners.
