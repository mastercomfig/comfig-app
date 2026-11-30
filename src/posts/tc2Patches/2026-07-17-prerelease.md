---
date: 2026-07-17
---

* Improved match end visuals
  * Separated out match end win logic from round win logic
  * Added team match win animation
  * Improved visibility of which team won the match
  * Added more animations for XP and team contribution
* Fixed stopwatch not working on some maps that have complex capture logic
  * When the attacking team wins, it is treated as though they captured all control points, to avoid cases where an early capture that bypasses the all points captured requirement breaking stopwatch win conditions
  * The last point to be captured is not recorded into stopwatch until the attacking team wins the round, to avoid cases where stopwatch win conditions break if the attacking team is required to hold the last point for a certain amount of time and it could be recaptured any number of times
  * Point recaptures are ignored as new points, but they do increase the stopwatch timer
* Fixed stopwatch getting into invalid states during team switches and setup time
* Fixed stopwatch overlapping with KOTH timers if the map used them
* Improved timer panel scaling for the clock text
* Fixed gap being players in the scoreboard list being too large, causing them not to fit as expected
* Fixed some cases of not being able to select certain players in the scoreboard
* Fixed weapons clipping through the doors during the series intermission
* Reverted change that showed carrier team color for the flag
* Fixed misprediction errors for random crits for continuous fire weapons
  * These caused various sound crackling issues and incorrect firing sounds
* Continuous fire weapons will now have a critical glow for the 2 second duration of their random crits
* Adjusted Flame Thrower heat scaling to require more sustained aim to regain damage
* Fixed projectiles blocking line of sight checks
  * Most notably, this fixes issues where a projectile could block airblast reflects
  * Example 1: not being able to push a stack of Stickybombs with airblast
  * Example 2: not being able to deflect an enemy projectile due to a friendly Medic syringe in the way
* Fixed the team that won the series not being used for MVP at the end of a match
* Fixed weapons being invisible on players that were spectating you
* Fixed the spectator HUD not resetting after respawn when dead during a series intermission
* Added support for custom votes for community servers
