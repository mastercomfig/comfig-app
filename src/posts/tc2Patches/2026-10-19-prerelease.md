---
date: 2026-10-19
---

### Misc

* Enhanced viewmodel animation system:
  * Designed to be very responsive and express both the classes' characteristics and the weapons' physicality
  * Added unique weapon sway for every class and weapon
  * Added idle breath loop to weapons without an idle animation
  * Added weapon tilt while strafing
  * Added jump and land bounce animations
  * Added new viewmodel preset system to replace minimized viewmodels: default, minimized, couch, and classic. Is much more consistent across multi-class weapons, supports picked up weapons, and allows for greater customization.
* Fixed an issue where points in different rounds, or points that are not supposed to be visible, had outlines
* Temporarily disabled inspect weapon tutorial
* Fixed promotional codes button for eligible accounts obscuring menus
* Fixed MSAA being enabled when it is not supported

### Settings

* Added new color picker to relevant settings
* Added header sections to HUD settings
* Added streamer mode and anonymous mode to Social settings
* Add dropdown selection for Ambassador only dynamic crosshair
* Fixed delay/lag when switching between tabs

### Gameplay

* Medi-Guns no longer maintain an overheal above their own max overheal
* UberCharge rate no longer decreased by sources of healing other than the Medi-Gun. Before, a player healed by a dispenser or payload cart would give 1/2 as much Uber per heal source.
* Fixed screen overlays (Uber, afterburn, bleed, Jarate, Gas, cloaked) overriding each other
* Fixed BONK! invulnerability not having screen overlay
* Kills from bleed damage now additionally show the weapon icon the bleed originated from

### Weapons

* Fixed the Flame Thrower's flame particles not having a valid direction when initially spawned
  * This fixes flame contact being irregular at point-blank range, which reduced DPS
  * This also fixes an issue where the Flame Thrower could skip over certain thin walls/props
  * Flames now accurately travel out of the Flame Thrower and along even point-blank walls/other surfaces
  * Flame Thrower can now keep firing even when against a collision surface
* Fixed newly spawned Flame Thrower flame particles sometimes having an initial velocity faster than expected
* Fixed the Flame Thrower not using subticked view angle / position
* Fixed the Flame Thrower causing stuttered movement while firing in some cases

### Performance

* Fixed a TC2 performance regression where all map entities were rendering due to a badly ported optimization from an older version of TC2
  * Also fixes various particle, grass and prop rendering issues
  * The optimization now works properly and should improve performance

### Sound

* Disabled threaded sound for now due to issues
* Fixed a few sound corruption issues

### Visibility System

* Fixed an issue where players could remain invisible after entering PVS and becoming non-dormant
* Fixed an issue where weapons would become invisible after a player re-entered PVS (usually on round restart)
* Fixed an issue where owned weapons did not validate properly when spectating other players in first-person
* Fixed an issue where weapon unusual effects did not render properly when spectating other players in first-person
* Fixed a regression from world model first-person functionality addition that caused viewmodels and wearables to not display when spectating other players in first-person
* Fixed an issue where held weapons could become out of date after switching, respawning or re-entering PVS
* Fixed a regression where changing spectator targets could use stale visibility data

### Experimental Updates

* Fixed highlights being a bit washed out at extreme lighting conditions
