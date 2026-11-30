---
date: 2026-11-09
---

* Fixed item draft not respawning players after preparation time was over
* Added music during item draft
* Redundant reload animations are now canceled when resupplying
* Stopwatch fixes
  * Fixed various bugs for when the defenders capped last and there is only a time to beat:
    * Fixed stopwatch instructions saying points could be capped beyond last
  * Fixed some cases of incorrect stopwatch instructions being displayed for Hybrid Stopwatch in the Casual ruleset
  * Fixed stopwatch showing incorrect information and not updating properly after the first round, until setup for the next round ends
  * Fixed stopwatch not updating properly for maps without setup time
  * Fixed stopwatch incorrectly recording KOTH-style capture points as captured upon initial capture, rather than when the point is fully secured (on maps like cp_sulfur)
  * Fixed stopwatch interfering with KOTH timers in tournament/competitive mode
  * Voting to end the current match now immediately disables hybrid stopwatch mode
  * Fixed stopwatch scoring in various edge cases
  * Fixed stopwatch not respecting overtime
  * Stopwatch HUD no longer immediately disappears upon resolving, instead holding and making it clear what score status was achieved
* Overhauled the main menu and loading screen backgrounds, thanks to Fry BG by slumberditch and 16:9 background fixes by lennyPaic
* Optimized many cases of inventory access
* Optimized Contracker animation logic, especially while the Contracker is inactive
* Optimized shadow CPU overhead when there are many shadows
* Fixed some shadow properties being computed multiple times per frame, especially in cases where there are multiple views rendered
* Worked around a crash in Robot Destruction by disabling pack drops on Robot death for now
* Fixed some cases of weapon charge bars not working
* Fixed various cases of instability, bugs, crashes, poor performance, etc
