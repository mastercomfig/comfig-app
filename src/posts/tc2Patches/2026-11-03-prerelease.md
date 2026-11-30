---
date: 2026-11-03
---

* Improved new loadout preset system
  * Modifications to the current preset are retained until discarded or switching to another preset
  * Added option to save to current preset, only shows when changes are pending
  * Added confirmation warning when switching to another preset with changes pending on the current one
  * Added icons to actions and reorganized buttons
  * Added button to create loadout from current preset
  * When duplicating/creating a preset, a prompt to name the preset appears

* Reworked the item card system in the armory [BETA]
  * Item cards are now consistently styled and cleaned up
  * Numbers and other stats/functions are highlighted for readability
  * Positive, neutral and negative stats are grouped together with consistent ordering
  * Cosmetic modifiers are now consistently grouped together, rather than being in often random places or in the middle of weapon stats
  * Work in this area is ongoing

* Fixed Steam avatars not refreshing in streamer/anonymous mode

* Fixed stream mode not blocking the following player name sources:
  * Squad Surplus
  * Dueling Medals
  * Something Special for Someone Special
  * Strange filters

* Fixed Minigun spin down time being delayed when Minigun was out of ammo
* Fixed Minigun ignoring weapon switching while revving, rather than waiting for the Minigun to spin down
* Fixed Minigun wind down causing input / animation delays in some cases
* Fixed Minigun spin animation not playing in some cases (thanks dilbertron2!)
* Restored 3D shell ejection models for the Pistol, SMG and Minigun (thanks Alieneer!)
* Fixed shell ejection being misaligned with the world model for other players (thanks NachosChipeados!)
