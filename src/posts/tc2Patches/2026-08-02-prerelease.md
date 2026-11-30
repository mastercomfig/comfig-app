---
date: 2026-08-02
---

* Added new stalemate resolution system to Capture Points gamemode:
  * The next team to capture a point wins the round
  * The round resets when round time expires
  * Overtime rules still apply to round time, i.e, cap progress will delay the new round when the round time hits 0
* Team switching is now blocked during Casual pre-game, to enforce auto-assignment until players settle into balanced teams
* Disabled pre-round move/attack freeze in Casual

### Airblast Fixes

* Fixed discrepancies in Pyro airblast reflection radius
* Fixed being able to reflect projectiles behind you as a Pyro

### Manmelter Fixes

* The Manmelter now uses energy to indicate when it can fire again

* Fixed the Manmelter not playing effects and animations properly in some cases

### Scottish Resistance Fixes

* Outer radius is no longer active if bombs are selected in the inner radius

### HUD Fixes

* All energy weapons now display an ENERGY meter when active in place of the ammo counter, rather than a persistent item meter that displays the weapon name

* Fixed some item meters not being updated to display correctly with the new system
* Updated item meter text to be fully dynamic

* Fixed some loadout changes not applying when touching the resupply locker
* Fixed Pressure meter appearing when switching from the Dragon's Fury to a Flame Thrower
* Fixed a case of large scoreboards not being used
* Fixed death badge in the team status HUD sometimes being the wrong team / not displaying correctly

### Bot fixes

* Normal difficulty Pyro bots now always have a chance to not airblast, no matter the time they had to react
* Pyro bots now have a 5% chance to mistime their airblast (2% chance on hard difficulty and above)
* Fixed Pyro bots compounding their reflect chance across ticks
* Fixed Pyro bots pre-firing their airblast at an extremely high unintended rate

### Effects Fixes

* Fixed Half-Zatoichi duel kills causing the victim's weapon to be dissolved by an AR2 alt-fire from Half-Life 2
* Fixed some cases of crit FX lingering
