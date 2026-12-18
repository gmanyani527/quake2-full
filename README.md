# Quake 2 Wizard Mod

**A magic-based combat overhaul for the original Quake 2.**

| Developer | Engine | Language | IDE |
| :--- | :--- | :--- | :--- |
| Guriqbal Manyani | Quake 2 (1997) | C | Visual Studio |

**10 weapon spells · 5 status effects · 5 artifacts · Elemental affinities · Live cooldowns**

---

## Overview

Wizard Mod transforms the original Quake 2 weapons into magical spells and introduces RPG-inspired mechanics, including mana regeneration, independent cooldowns, enemy status effects, elemental strengths and weaknesses, and collectible artifacts.

## Contents

- [Installation](#installation)
- [Controls](#controls)
- [Personal Deliverables](#personal-deliverables)
- [Additional Features](#additional-features)
- [Common Deliverables](#common-deliverables)
- [Testing Instructions](#testing-instructions)
- [Source Code Overview](#source-code-overview)
- [Known Limitations](#known-limitations)
- [Credits](#credits)

---

## Installation

### Requirements

- Original Quake 2 (1997), not the 2023 rerelease.
- An installed copy of the original game and its assets.
- Visual Studio with C/C++ development tools, if building from source.

### 1. Build and install

1. Open the `quake2-full` solution in Visual Studio.
2. Select **Release | Win32**.
3. Build the **game** project.
4. Create a folder named `Fall2026Mod` inside the Quake 2 installation directory, next to `baseq2`.
5. Place the compiled `gamex86.dll` and the mod's `autoexec.cfg` inside `Fall2026Mod`. If the build already outputs the DLL there, no manual copy is needed.

The installation should look like this:

```text
Quake 2/
├── quake2.exe
├── baseq2/
└── Fall2026Mod/
    ├── gamex86.dll
    └── autoexec.cfg
```

### 2. Launch the mod

Run the following from the Quake 2 installation directory:

```bat
quake2.exe +set game Fall2026Mod
```

Alternatively, open the in-game console and enter these commands individually:

```text
disconnect
set game Fall2026Mod
map base1
```

Enter `game` to confirm the active game directory is `Fall2026Mod`.

### 3. Configure the controls

The `Fall2026Mod/autoexec.cfg` file should contain:

```cfg
set scr_centertime 30

bind h "wizardhelp"
bind f "fireball"
bind t "teleport"
bind m "mana"
```

If the file does not load automatically, enter `exec autoexec.cfg` in the game console.

---

## Controls

| Input | Action |
| :--- | :--- |
| W, A, S, D | Movement, if using WASD bindings |
| Mouse | Aim |
| Left Mouse Button | Cast equipped weapon spell |
| Weapon selection keys | Switch spells |
| **H** | Open Wizard help |
| **F** | Cast standalone Fireball (25 mana) |
| **T** | Teleport forward (30 mana) |
| **M** | Display current and maximum mana |
| **~** | Open console |

The custom bindings require the configuration file to be loaded. The commands `wizardhelp`, `fireball`, `teleport` and `mana` can also be entered directly into the console.

---

## Personal Deliverables

### 1. Ten Weapon Spells

The original weapons retain their existing models and inventory names, allowing them to be found and equipped on existing maps.

| Original weapon | Spell | Special ability | Base cooldown |
| :--- | :--- | :--- | ---: |
| Blaster | Arcane Bolt | Magical projectile | 0.5 s |
| Shotgun | Ice Shards | Freezes living monsters without direct damage | 3 s |
| Super Shotgun | Wind Blast | Pushes nearby enemies away | 2 s |
| Machinegun | Poison Stinger | Applies poison damage over time | 0.2 s |
| Chaingun | Lightning Barrage | Briefly shocks and stuns enemies | 0.3 s |
| Hand Grenades | Gravity Orb | Pulls enemies inward before exploding | 5 s |
| Grenade Launcher | Meteor Blast | Explodes and applies burn | 3 s |
| Rocket Launcher | Fireball | Explosive fire projectile | 2 s |
| Hyperblaster | Arcane Beam | Slows enemy movement | 0.2 s |
| Railgun | Frost Spear | Pierces and freezes enemies | 5 s |

### 2. Spell Cooldown System

Each weapon spell has an independent cooldown timer.

- Prevents repeated casting before the cooldown expires.
- Preserves timers when switching weapons.
- Displays a live countdown for the equipped weapon on the HUD.
- Supports a 30% reduction in newly started cooldowns through the Time Amulet.

### 3. Five Status Effects

| Status effect | Behavior | Base duration |
| :--- | :--- | ---: |
| Freeze | Pauses normal monster AI and animations | 3 s (Ice Shards) or 6 s (Frost Spear) |
| Poison | 5 damage per second for five ticks | 5 s |
| Shock | Temporarily stuns enemies | 0.5 s |
| Burn | 5 fire damage per second for five ticks | 5 s |
| Slow | Reduces normal AI movement distance by 90% | 5 s |

Several status effects use colored shell effects for visual feedback. Repeated hits can refresh effects rather than stacking their full damage independently.

### 4. Elemental Affinity

Monsters have different strengths and weaknesses against magical elements.

| Affinity | Elemental damage multiplier |
| :--- | ---: |
| Resistant | 0.5× |
| Neutral | 1.0× |
| Weak | 1.5× |

#### Monster strengths and weaknesses

| Monster | Resistance | Weakness |
| :--- | :--- | :--- |
| Soldier | Lightning | Ice |
| Tank | Fire | Lightning |
| Gunner | Poison | Fire |
| Mutant | Ice | Poison |
| Berserker | Fire | Ice |
| Gladiator | Arcane | Lightning |

Other elements are neutral. The applicable elemental multiplier also affects the duration of Freeze, Shock, and Slow. Poison and Burn use elemental damage multipliers.

### 5. Five Artifacts

Existing pickups have been converted into artifacts that grant bonuses immediately upon collection.

| Artifact | Original pickup | Bonus |
| :--- | :--- | :--- |
| Mana Crystal | Invulnerability | +50 maximum mana and full mana refill |
| Heart Stone | Adrenaline | +50 maximum health and full healing |
| Wind Boots | Environment Suit | +25% movement input |
| Arcane Ring | Quad Damage | +25% elemental damage against monsters, before affinity |
| Time Amulet | Silencer | 30% shorter newly started cooldowns |

The same artifact cannot stack its bonus while its ownership flag is active.

---

## Additional Features

### Mana System

| Attribute | Value |
| :--- | ---: |
| Starting mana | 100 |
| Regeneration | 5 mana/s |
| Standalone Fireball | 25 mana |
| Teleportation | 30 mana |

Mana automatically regenerates without exceeding the player's maximum capacity. Standalone abilities cannot be cast without sufficient mana.

### Teleportation

Teleport moves the player up to 300 units forward. Bounding-box collision traces check the path and stop the movement before walls or solid objects.

---

## Common Deliverables

| Deliverable | Implementation |
| :--- | :--- |
| Welcome screen | Displays the mod introduction and directions to the help screen on level entry |
| Separate mod folder | `Fall2026Mod` |
| README | Installation, controls, features, and testing documentation |
| Custom HUD | Current/max mana, live equipped-weapon cooldown, and artifact count |
| In-game help | Spell list and instructions via H or `wizardhelp` |

---

## Testing Instructions

Start a fresh single-player map rather than an older save, and prepare for testing:

```text
map base1
god
notarget
give weapons
give ammo
```

**Note:** Avoid `give all` until individual artifacts have been tested. If a monster needs to move or attack normally during status-effect testing, toggle `notarget` off.

### Weapons and cooldowns

Use the individual commands to equip and test each weapon:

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

If additional grenade ammunition is needed, enter `give grenades 50`.

For each spell, verify that it fires correctly, applies its special effect, shows its cooldown on the HUD, and can fire again after the timer expires. Switch weapons to verify that their independent cooldowns are retained.

### Mana and teleportation

```text
mana
fireball
mana
teleport
mana
```

Check for the correct mana costs, automatic regeneration, sufficient-mana checks and safe teleportation near walls.

### Status effects

| Weapon | Expected result |
| :--- | :--- |
| Shotgun | Enemy freezes without direct damage |
| Machinegun | Enemy receives periodic poison damage |
| Chaingun | Enemy is temporarily stunned |
| Grenade Launcher | Surviving enemy receives periodic burn damage |
| Hyperblaster | Enemy moves substantially slower |

### Elemental affinity

| Monster | Weapon | Expected multiplier |
| :--- | :--- | ---: |
| Soldier | Railgun | 1.5× |
| Soldier | Chaingun | 0.5× |
| Berserker | Grenade Launcher | 0.5× |
| Berserker | Railgun | 1.5× |
| Gunner | Machinegun | 0.5× |
| Gunner | Grenade Launcher | 1.5× |
| Tank | Grenade Launcher | 0.5× |
| Tank | Chaingun | 1.5× |

Additional enemy types can be found on other maps, such as `map ware2`. Damage multipliers apply before subsequent armor and damage protection calculations.

### Artifacts

Collect the artifacts separately:

```text
give Invulnerability
give Adrenaline
give Environment Suit
give Quad Damage
give Silencer
```

| Test | Expected result |
| :--- | :--- |
| Mana Crystal | Maximum mana increases to 150 from 100 |
| Heart Stone | Maximum health increases by 50 |
| Wind Boots | Movement input increases |
| Arcane Ring | Elemental spell damage increases |
| Time Amulet | Railgun cooldown decreases from 5.0 to 3.5 seconds |
| Artifact counter | Increases to 5/5 after all five pickups |
| Duplicate pickup | Does not stack an active artifact bonus |

### User interface

- [ ] Welcome text appears on level entry.
- [ ] H opens the help screen.
- [ ] Mana values update during gameplay.
- [ ] Weapon cooldown counts down and stops at zero.
- [ ] Artifact count updates after pickup.
- [ ] Configuration and bindings work after restarting the mod.

These checklists describe the expected behavior for testing the submitted build.

---

## Source Code Overview

Source files are located in the `game/` project.

| File | Responsibility |
| :--- | :--- |
| `g_local.h` | Custom gameplay variables, spell IDs, elemental types, HUD statistics |
| `g_cmds.c` | Player commands, special abilities, help screen |
| `p_client.c` | Player initialization, mana regeneration, welcome screen, movement bonus |
| `g_weapon.c` | Projectile behavior, spell attacks, status effect application |
| `p_weapon.c` | Weapon firing logic and cooldowns |
| `g_monster.c` | Monster AI status effects and visuals |
| `g_main.c` | Periodic Poison and Burn damage |
| `g_combat.c` | Elemental affinity and Arcane Ring damage bonus |
| `g_items.c` | Artifact pickup functions |
| `p_hud.c` | Live mana, cooldown and artifact statistics |
| `g_spawn.c` | Single-player HUD layout |

## Known Limitations

- Original weapon and item models, names, and ammunition requirements are retained.
- Standalone Fireball and Teleportation are mana-based and are not included in the weapon cooldown HUD.
- The original engine's maximum movement speed may limit the effect of Wind Boots.
- Freeze and Shock interrupt normal monster AI but do not eliminate all physics-driven movement.
- Artifact persistence across level transitions and save/load requires separate verification.
- Older saves may be incompatible with the modified player and entity structures.
- The welcome/help message duration also affects other centered messages.

---

## Credits

Developed by **Guriqbal Manyani** as a final project for the Quake 2 modding course.

Built using the [original Quake 2 GPL source code](https://github.com/id-Software/Quake-2) released by id Software. Original game assets belong to their respective owners and are not included in this documentation.
