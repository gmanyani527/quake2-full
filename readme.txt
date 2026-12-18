Quake 2 Wizard Mod
This mod turns the original Quake 2 weapons into magical spells and introduces a mana system, individual spell cooldowns, five status effects, elemental affinities, and five collectible artifacts.
Requirements
- The original Quake 2 (1997), not the 2023 rerelease.
- A legally obtained installation of the original game and its game assets.
- Visual Studio with C/C++ desktop development tools if building from source.
Installation
1. Open the quake2-full solution in Visual Studio.
2. Select Release | Win32 and build the game project.
3. Create a folder named Fall2026Mod inside the original Quake 2 installation directory, next to baseq2.
4. Place the compiled gamex86.dll in Fall2026Mod. If the project already builds directly into that folder, no copying is needed.
5. Copy the mod's autoexec.cfg into the same folder, or create it using the configuration below.
6. Launch the original game using the following command from its installation directory:
quake2.exe +set game Fall2026Mod
The installation should look like this:
Quake 2/
├── quake2.exe
├── baseq2/
└── Fall2026Mod/
    ├── gamex86.dll
    └── autoexec.cfg
To configure the custom keys and welcome message, use the following contents in Fall2026Mod/autoexec.cfg:
set scr_centertime 30
bind h "wizardhelp"
bind f "fireball"
bind t "teleport"
bind m "mana"
If the configuration does not load automatically, enter exec autoexec.cfg in the game console.

Open the console with the tilde (~) key and enter map base1 to begin a fresh game. Enter game to confirm that the active game directory is Fall2026Mod.
Controls
Control	Action
Normal Quake 2 movement controls	Move, aim and jump
Attack (normally left mouse button)	Cast the equipped weapon spell
Normal weapon selection keys	Switch spells
H	Display Wizard Mod help
F	Cast a standalone Fireball (25 mana)
T	Teleport forward (30 mana)
M	Display current and maximum mana
~	Open the console
The custom bindings above require the provided configuration to be loaded. The console commands wizardhelp, fireball, teleport, and mana also work directly.
Personal Deliverables
1. Ten Weapon Spells
The mod uses the original weapon names and models so the weapons can be found on existing maps.
Original weapon	Spell	Effect	Base cooldown
Blaster	Arcane Bolt	Magical projectile	0.5 s
Shotgun	Ice Shards	Freezes living monsters without direct damage	3 s
Super Shotgun	Wind Blast	Pushes nearby enemies away	2 s
Machinegun	Poison Stinger	Applies poison on hits	0.2 s
Chaingun	Lightning Barrage	Temporarily shocks enemies	0.3 s
Hand Grenades	Gravity Orb	Pulls nearby monsters toward the grenade before it explodes	5 s
Grenade Launcher	Meteor Blast	Explosive attack that applies burn	3 s
Rocket Launcher	Fireball	Explosive fire projectile	2 s
Hyperblaster	Arcane Beam	Slows enemies on impact	0.2 s
Railgun	Frost Spear	Pierces enemies and freezes them	5 s
2. Spell Cooldown System
Each weapon spell has its own cooldown timer. Weapon switching does not reset the timer. The live HUD shows the remaining cooldown for the equipped weapon in seconds. The Time Amulet reduces newly started cooldowns by 30%.
3. Five Status Effects
Effect	Behavior
Freeze	Temporarily pauses normal monster AI and animations; Ice Shards has a base duration of 3 seconds, Frost Spear 6 seconds.
Poison	Applies 5 damage per second for five ticks.
Shock	Briefly stuns monsters for a base duration of 0.5 seconds.
Burn	Applies 5 damage per second for five ticks.
Slow	Reduces normal AI movement distance by 90% for a base duration of 5 seconds.
Repeated applications refresh the effects as implemented. Elemental affinities can change damage or the duration of timed effects.
4. Elemental Affinity
Resistant monsters take 0.5× elemental damage, while vulnerable monsters take 1.5× damage. Other elements are neutral (1.0×). Timed freeze, shock and slow effects also respect the applicable elemental multiplier.
Monster	Resistance	Weakness
Soldier	Lightning	Ice
Tank	Fire	Lightning
Gunner	Poison	Fire
Mutant	Ice	Poison
Berserker	Fire	Ice
Gladiator	Arcane	Lightning
5. Five Artifacts
Existing pickups activate custom artifact bonuses immediately when collected, without needing to use them through the inventory.
Artifact	Original pickup	Bonus
Mana Crystal	Invulnerability	+50 maximum mana and refill mana
Heart Stone	Adrenaline	+50 maximum health and refill health
Wind Boots	Environment Suit	+25% movement input
Arcane Ring	Quad Damage	+25% elemental spell damage against monsters before affinity modifiers
Time Amulet	Silencer	30% shorter newly started cooldowns
Duplicate pickups cannot stack the same artifact bonus while its ownership flag is active.
Additional Features and Common Deliverables
- Mana begins at 100 and regenerates by five points per second.
- Standalone Fireball and Teleportation console abilities.
- A welcome message when entering a level, with directions to the help screen.
- In-game help accessible through H or the wizardhelp command.
- Custom HUD showing current and maximum mana, the equipped weapon's live cooldown, and the number of artifacts collected.
- Separate Fall2026Mod installation folder.
- This README with installation, controls, gameplay and testing instructions.
How to Test
Start a fresh single-player map, then use the console:
map base1
god
notarget
give weapons
give ammo
Avoid give all before testing artifacts individually. Toggle notarget off if you want monsters to move and attack normally while checking status effects.
Weapon and cooldown tests
Use use shotgun, use super shotgun, use machinegun, use chaingun, use grenades, use grenade launcher, use rocket launcher, use hyperblaster, use railgun, and use blaster to equip the ten spells. Fire each spell, observe its effect, wait for the HUD timer to reach zero, and confirm it can fire again. Check that weapon switching preserves individual cooldowns.

If grenade ammunition is needed:
give grenades 50
Mana and teleportation tests
mana
fireball
mana
teleport
mana
Verify mana consumption and regeneration. Teleport toward a wall to check that the spell stops at a reachable position.
Elemental affinity tests
Use the same weapon against different monster types and compare damage or status-effect duration. For example, the Railgun's ice damage is stronger against Soldiers and Berserkers, while the Grenade Launcher's fire effect is weaker against Tanks and Berserkers.
Artifact tests
Collect each artifact separately using these commands:
give Invulnerability
give Adrenaline
give Environment Suit
give Quad Damage
give Silencer
Check mana and health increases, compare elemental damage and movement, and verify that the Railgun cooldown drops from 5.0 to 3.5 seconds after collecting the Time Amulet. Verify that repeat pickups do not stack and the artifact counter reaches 5/5.
Interface tests
- Confirm the welcome text appears when the level loads.
- Press H to open the help screen.
- Verify that mana, cooldown and artifact values update during gameplay.
- Restart the mod and check the configuration and key bindings.
Implementation Overview
Source file	Responsibility
g_local.h	Gameplay variables, spell IDs, elemental types and HUD statistics
g_cmds.c	Console abilities and help command
p_client.c	Player initialization, mana regeneration, welcome text and movement bonus
g_weapon.c	Projectile behavior, weapon spells and status effect application
p_weapon.c	Weapon firing behavior and cooldowns
g_monster.c	Monster AI status effects and visual feedback
g_main.c	Periodic poison and burn damage
g_combat.c	Elemental damage multipliers and Arcane Ring bonus
g_items.c	Artifact pickup logic
p_hud.c	Live mana, artifact and cooldown statistics
g_spawn.c	Single-player HUD layout
Known Limitations
- The original item and weapon models, names and ammunition system are retained.
- The separate console Fireball and Teleportation abilities are mana-based and are not included in the weapon cooldown HUD.
- Wind Boots increases movement input; the original engine's speed cap may limit the actual running speed increase.
- Freeze and Shock pause normal AI actions but do not eliminate all physics-driven movement.
- Artifact ownership and bonuses are intended for the current life; level transitions and save/load behavior should be tested separately.
- Older save files may not be compatible with modified gameplay structures. Start a fresh map for testing.
- The welcome/help text uses the existing center-print system, so its duration also affects other centered messages.
Credits
Wizard Mod developed by Guriqbal Manyani for the Quake 2 modding course, using the original Quake 2 GPL source code by id Software. Original game assets are not included in this documentation.
