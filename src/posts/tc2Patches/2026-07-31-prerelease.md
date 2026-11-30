---
date: 2026-07-31
---

* Updated the Manmelter
  * Fixed burning teammates extinguish not detecting burning players properly in the radius
  * Fixed weapon firing logic being inconsistent in various cases
  * Fixed particle effects not displaying properly in various cases
  * Fixed revenge crit counter not displaying when not equipped, unlike other revenge crit weapons
  * Fixed crits/shots getting fired and consumed when the shot did not actually go off

* Stalemate updates:
  * KOTH no longer ends upon stalemate when the point is neutral, or contested by the losing team
  * Fixed round stalemate handling not working when the teams were tied at 0-0
  * Full stopwatch mode no longer triggers in the middle of the second half if time ran out

* Updated the Shotgun spread crosshair color to be independent of the main crosshair color
  * Shotgun spread crosshair is now customizable through convars

* Updated some charged weapon logic to be shared across various weapon types (Stickybomb Launcher, Huntsman, etc)

* Reworked how item meters display and stack in the UI to be more dynamic
* Fixed energy weapons showing their charge outside of their own ammo counter

* Streamer and Anonymous Modes
  * Fixed connect, disconnect, team switch and name change messages not working properly with Streamer and Anonymous Modes
  * Fixed avatars not getting updated properly when toggling Streamer and Anonymous Modes
  * Fixed server reconnects causing item server connection failure

* Fixed Phlogistinator MMMPH charge getting drained during the taunt

* Fixed the Thermal Thruster showing an ammo count

* Fixed energy meters recharging while buff was active

* Fixed Gas Passer meter not being capitalized correctly

* Fixed bloom system being inactive due to a regression in the past few weeks
