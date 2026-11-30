---
date: 2026-07-29
---

* Added slight bullet jitter to the fixed shotgun spread pattern, to improve visuals and breakup/variance in casual modes. This will very slightly vary each pellet around its intended location in the pattern.
* Added shotgun spread crosshair, which shows pellets hit/missed per shot
* Fixed an issue where spread penalties were lower than intended for fixed shotgun spread patterns
* Shotgun spread pattern is now square rather than circular by default

* Keybindings menu will now output debug information to console regarding detected key presses

* Fixed FOV displaying in 4:3 aspect ratio, rather than the current aspect ratio. 90 FOV is now displayed as 107 FOV on 16:9, as in line with most modern games. This helps players better understand their effective horizontal FOV.
* Ultrawide FOV scaling now restricted by default
  * Increased default ultrawide limit from 1.85 to 2.4 (~21:9), now adjustable with sv_restrict_aspect_ratio_fov_factor
  * Fixed some mismatches between restricted FOV scale and some systems still using the unrestricted FOV scale
* Fixed FOV scaling not working properly on portrait orientation monitors

* Optimized loadout switch time. Rather than validating every loadout preset again for every class, only the changed loadout preset will be revalidated. This should make loadout preset changing / item equips close to instant.
* Fixed "loadout changed" message appearing when experiencing network lag / frame hitches

* Fixed anonymous mode not working for other players
* Fixed streamer mode and anonymous mode affecting yourself
* Fixed anonymous mode not allowing you to open the text chat window
* Fixed being able to participate in some forms of communication even with anonymous mode on
* Fixed streamer mode not hiding crafted by or gifted by attributes
* Fixed missing textures on hidden player avatars

* Fixed chat suspensions in matches not blocking certain forms of chat

* Fixed animation between zoomed FOVs, like Sniper Zoom and Teleport effect, being slightly incorrect in its scaling
* Fixed distance fading (LOD, area portals, grass, etc) being slightly incorrect with zoomed FOVs
