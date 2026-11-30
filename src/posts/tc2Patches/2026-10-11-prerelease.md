---
date: 2026-10-11
---

* Added server_quickplay_base.cfg to the game files
  * This serves as an easy to use base for community servers

* Fixed random crits vote showing up on competitive matchmaking servers

* Added convar tf_bot_taunt_bots, which can be set to make bots taunt other bots after kill

* Fixed barrier damage not displaying on damage numbers properly
* Fixed combined damage numbers not moving properly at certain viewing angles

* Fixed being able to destroy/build as Engineer during invalid states (dead, stunned, etc.)

* Fixed regression in attribute parsing causing the Widowmaker to have a clip

* Renamed Reset button on class menu to Respawn to be more clear of its function

* Hit syringes now stick to enemies
* Improved flesh impact sound for bullet hits, syringes, and generic other projectiles
* Fixed teammates blocking Syringe Gun projectiles

* Added vignette-style damage indicator display for damage coming from above you
* Fixed various cases of damage source being reported incorrectly for directional damage indicators.
  * The new behavior is intended to improve awareness of the actual damage threat and help players orient themselves accordingly
  * Fixed most projectiles reporting damage source as the projectile rather than the enemy responsible
  * Fixed Sentry Gun rockets not reporting the damage source as the Sentry Gun
  * Fixed Stickybomb traps reporting the damage source as the enemy rather than the trap location
  * Bullet damage will consistently report the damage source at the shot location, preventing desync issues
  * Self-damage from projectiles will now always report the projectile location as the damage source, notably Stickybombs and Grenades
* Fixed damage indicators not properly recalculating relative position to the damage source
