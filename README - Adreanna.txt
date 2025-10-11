====================================================
   QUAKE 4: MEGA MAN MOD  (Midterm Project)
   Created by: Adreanna Danao
   Fall 2025
====================================================

OVERVIEW
----------------------------------------------------
This mod transforms Quake 4 into a Mega Man–inspired
experience featuring new weapons, power-ups, and an
energy-based combat system. All base weapons have
been replaced with Mega Man equivalents, enemies drop
energy loot, and bosses drop elemental powers that
tie into the new Infinity System for weaknesses.

----------------------------------------------------
HOW TO INSTALL AND LAUNCH
----------------------------------------------------
1. Place the folder named:
   megaman_mod
   inside your Quake 4 directory, for example:
   D:\Steam\steamapps\common\Quake 4\

2. Launch Quake 4 with the mod enabled:
   Option A:
      In Steam, right-click Quake 4 → Properties →
      Launch Options → enter this line:
      +set fs_game "megaman_mod"

   Option B:
      Use the shortcut named:
      Mega Man Mod.lnk
      (this automatically loads the mod)

3. Verify it loaded:
   On the Quake 4 main menu, look in the bottom
   right corner for:
   Game: megaman_mod

----------------------------------------------------
WEAPON CONVERSIONS
----------------------------------------------------
All original Quake 4 weapons are now Mega Man themed.

  Blaster .......... Mega Buster
  Machinegun ....... Needle Cannon
  Shotgun .......... Fire Storm
  Hyperblaster ..... Thunder Beam
  Nailgun .......... Rolling Cutter
  Rocket Launcher .. Magnet Missile
  Grenade Launcher . Hyper Bomb
  Railgun .......... Pharaoh Shot
  Lightning Gun .... Spark Shock
  Dark Matter Gun .. Super Arm
  Grabber .......... Magnet Beam (Utility)

All weapons now use ENERGY UNITS (ammo_energy).

----------------------------------------------------
ENEMY & BOSS LOOT
----------------------------------------------------
• Standard enemies can drop energy pickups.
• Bosses drop elemental upgrades (Fire, Ice, etc.).
• Elemental drops increase weapon damage for
  matching Mega Man powers.

----------------------------------------------------
INFINITY SYSTEM
----------------------------------------------------
The Infinity System creates elemental weaknesses:
   - Bosses take more damage from specific elements.
   - Damage multipliers range from 1.5x–2x.
   - Controlled through custom damage.def logic.

----------------------------------------------------
PLAYER ABILITIES / POWER-UPS
----------------------------------------------------
1. Speed Boost ........ Faster movement + fire rate
2. Invulnerability ..... Short damage immunity
3. Destructive Dash .... Forward charge explosion
4. Insta-Kill Mode ..... Temporary power surge
5. Energy Expansion .... Larger ammo capacity

----------------------------------------------------
IN-GAME HELP SCREEN
----------------------------------------------------
Press F1 (or Pause → Help) to open the custom
Mega Man Help Menu. It explains:
   • All weapons and abilities
   • Energy system
   • Infinity weaknesses
   • Boss strategy tips

----------------------------------------------------
CUSTOM USER INTERFACE
----------------------------------------------------
• New Energy Bar replaces standard ammo count.
• Custom HUD icons for each Mega Man weapon.
• Designed using .gui and .mtr materials.

----------------------------------------------------
FILE STRUCTURE
----------------------------------------------------
megaman_mod/
│
├── def/
│   ├── ammo.def
│   ├── megaman_weapons.def
│   ├── megaman_projectiles.def
│   └── weapons/
│       └── weapon_blaster.def
│
├── guis/
│   └── megaman_help.gui
│
├── models/
│   └── items/, weapons/, bosses/
│
├── sound/
│   └── weapons/, items/, bosses/
│
├── pak001.pak
├── megaman_mod.q4info
└── README.txt

----------------------------------------------------
TEST COMMANDS
----------------------------------------------------
Use the Quake 4 console (Ctrl + Alt + ~):

   give weapon_blaster
   give ammo_energy
   give all

----------------------------------------------------
HOW TO SEE ALL NEW FEATURES
----------------------------------------------------
1. Load any single-player map (for example: map game/mars_city1)
2. Open the console and type:
      give all
   This provides every Mega Man weapon.
3. Test each weapon to see their unique firing modes.
4. Defeat enemies to observe energy loot drops.
5. Fight a boss encounter to trigger an elemental drop.
6. Activate power-ups using your assigned keybinds.
7. Press F1 at any time to open the Help Screen.
8. Observe the custom HUD elements and energy bar.
9. Exit to the menu to confirm your mod name appears
   at the bottom-right of the main screen.

----------------------------------------------------
CREDITS
----------------------------------------------------
Original Game: Quake 4 (Raven Software, 2005)
Mod Design: Adreanna Danao
Assets: Custom models, icons, and sound effects
Tools: Quake 4 SDK, Visual Studio, GIMP, Audacity