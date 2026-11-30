---
date: 2026-08-09
---

* Added workshop map support

* Revamped player model HUD panel lighting for all classes, giving each class a specific look tailored for them and reducing the intensity of the brightness
* Minor clipping fixes to player model HUD panels

* Fixed the Huntsman not handling its inaccuracy time correctly with the new charge system

* Fixed issues with the accuracy indicator on Spy's Revolver
* Accuracy indicator can now be disabled with tf_revolver_dynamic_crosshair 2

* Fixed Scottish Resistance aim bias not being normalized to the size of the trap targeting ring

* Fixed Sudden Death conditions and some UI bugs

* Fixed rendering issues with glow outlines, causing them to disappear or glitch out at range / certain orientations

* Fixed some loadout desync issues caused by regressions in recent pre-release updates

* Fixed shadows being clipped off, low quality, or misaligned in various cases

* Fixed cl_first_person_uses_world_model 1 not applying until entering third person, for example through a taunt

* Fixed some effects not rendering properly while spectating, while in third person, and in other cases

## Experimental changes

* Experimenting with a new color tonemapper that departs from the original Source style. Very early / WIP.
  * Designed to make colors more distinct and pop more, and improve visibility in lower lit areas
  * Also designed to allude to the original poster style inspirations of Team Fortress 2
  * Known issue: some colors are shifted too radically, fog is too bright, glow sprites are too bright

* Added first person perspective body
  * Known issue: may make projectile classes harder to aim while blast jumping

* Added filled glow support to players. You will now see filled in silhouettes of players off of spawn and while spectating
