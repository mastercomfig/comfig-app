---
date: 2026-10-23
---

* Radial Wheel
  * Now out of beta
  * Fresh new look, can be adjusted in settings to increase transparency
  * Captures mouse more quickly as a default, but can be adjusted if the user wants to avoid mouse selection
  * Added customization options to settings menu

* Fixed friends only and unlisted servers being listed on Team Comtress specific server lists
* Fixed reported damage direction for honorbound damage
* Fixed an issue where all-stock loadouts would not load properly
* Fixed an issue where equipping a stock item would break item loads
* Improved loadout item change performance
* Fixed movement stutter while firing the Flamethrower (again)
* Fixed various other cases of movement stutter during weapon actions
* Fixed a case where throwables could get stuck in an unthrowable state after resupplying after a throw
* Fixed various cases of max overheal not being computed properly
* Fixed the Quick-Fix not calculating its overheal rounding correctly

* Some changes to the launcher to hopefully reduce download size, add a workaround to reduce anti-virus false positives, and fix some cases of download errors/offline mode occurring

### Performance

* Added additional optimizations and memory usage improvements for facial animations, gestures, and taunts

### Visuals

* Improved Reflections graphics quality setting
* Adjusted saturation/contrast levels
* Fixed some shader mismatches involving phong and bumpmaps for dynamic objects
* Further aligned syringes inside players
* Fixed outline names showing up for Robot Destruction robots' dispensers

### Networking

* Updated projectile spawning logic
  * Projectiles should now spawn instantly on the shooter's client, regardless of latency to server
  * Projectiles predict their path for a short time for continuous motion on the client until the server takes over
  * Projectiles now spawn directly at the viewmodel ejection point on the client, rather than on their position on the server, to help sync up client visuals with different viewmodel settings. The projectile will then sync up to the server view within the network latency window.

* Backstab fixes
  * Fixed subtick time not being used properly for instant swing melees due to a regression in melee swing subticking
  * Fixed attacker position not being subticked
  * Bot victims no longer consider their latest view angles for backstab conditions

* Subtick fixes
  * Fixed subticked position and angles not properly being used on client prediction
  * Fixed subticked angles not properly finding approximate angle at subtick time
  * Fixed pose parameters like rotation not wrapping during rewinds
  * This should fix most but not all causes of mispredicted Sniper Rifle headshots
  * It should also improve backstab registration
