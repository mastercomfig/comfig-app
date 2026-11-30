---
date: 2026-09-11
---

### Graphics

* Adjusted tonemapper to retain SDR color accuracy and brightness
* Adjusted brightness of light source materials in the new tonemapper

### HUD

* Completely remade the main menu in a new UI system, rmlui
  * UI/UX improvements
  * Allows for better intergration into the game
  * Some features are currently broken / missing
  * Notable performance improvement due to no longer using Chromium-based UI
* Reworked the server browser
  * Added Internet, Favorites, History, and Blocked tabs
  * Reorganized server items in the list
  * Improved filtering options
* HUD Aspect Ratio 1:1 now positions HUD elements closer to the center of the screen both horizontally and vertically
* Fixed positioning of Energy Weapon status being misaligned, causing it to overlap with Engineer metal
* Fixed damage numbers getting incorrectly blocked when the enemy was not actually obscured

### Gameplay

* Added objective glows for capture points
* Players are now frozen in place during preround when maps do not have spawn door lock / unlock handling
* Fixed moving taunts being extremely slow because of movement substepping accumulating taunt movement slowdown in multiple subframes
* Fixed some rounds ending prematurely when match time ran out

### Bots

* Fixed Heavy bots not properly maintaining rev-up state

### Voice

* Removed spam cooldown for voice lines during pre-game and setup
* Removed local spam cooldown for voice lines. If a voice line is spammed, you will be able to personally hear it, but it will only be broadcast for everyone else when off cooldown
  * Chat will not print out if only played locally
* Adjusted default radial menu delay from 0.2s to 0.18s
