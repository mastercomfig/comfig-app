---
date: 2026-11-29
---

* Added Protected Respawn system: when spawning during a round and not taking any damage, your spawn is considered Protected
  * Competitive mode also expires Protected Respawn status after 7 seconds of spawning
  * Protected Respawns allow class switching / loadout changes on your spawn point without any other conditions (like touching a resupply cabinet in Competitive mode)

* Added Unprotected Respawns:
  * Can only be used if have not been damaged in the last 5 seconds or have any active debuffs
  * Does not resupply or fresh the player. HP, ammo, metal, crit heal timer, buffs/debuffs are all preserved. Both raw HP and percentage of max health are preserved when switching class / loadout. Position is not changed when switching class/loadout in the spawn room.
  * Changes are queued, so upon passing the damage threshold or debuffs expiring, the change will apply immediately if you are still in the spawn.

* For Competitive Mode, spawn rooms without a resupply cabinet use an Unprotected Respawn to change classes / loadouts

* Switch spawns in Competitive is now only available when your spawn room is stranded (switched to forward/back spawn), or when there are separate alternate rooms, during your initial protected spawn
* Switch spawns in Competitive now allows cycling through separate respawn rooms rather than only allowing 1 switch spawn per life
* Switch spawns in Casual now switches between separate rooms rather than cycling through each spawn point, and is only functional if a separate room is available
* Switching spawns, loadouts, or class in Casual upon re-entering a spawn room during your life is now considered an Unprotected Respawn

* Fixed being able to use respawn bind during humiliation within 0.1s of spawning
* Fixed spawn switching being available during pre-round

* Added optional dedicated bind for switching spawns, which, when bound, will disable overlap with inspect binds 

* Switching classes while dead now update class limit restrictions in Competitive mode
* Switching away from Engineer while dead now destroys buildings in Competitive mode
* Class swaps are now available in any spawn room, using the unprotected respawn system
* Class swaps now prioritize dead teammates with the longest respawn timer, then players in spawn
* Improved class swap notification positioning and key binding
* Enemy portraits on the team status HUD are no longer ordered by class

* Improved round start fixed class spawn order in Competitive mode:
  * Medics now always spawn at the closest spawn point to the door
  * Players spawn around the Medic in this priority: Demoman, Soldier, Pyro, Heavy, Engineer, Sniper, Spy, Scout
  * Fixed class selections prior to spawning not being considered

* Fixed MVP screen overlapping with team scoreboards on 16:10 and 4:3 aspect ratios
* Fixed winners and team score text not consistently displaying during the match summary

* Fixed competitive warmup mode sometimes spawning players in map geometry or outside playable area
* Fixed competitive warmup mode not always spawning players around the first point and instead spawning them in another area behind a wall that's near the first point

* Fixed a bug where teleporter upgrade metal would get desynced if another player upgraded one end of your teleporter while you were carrying another
* Fixed bugs where teleporter effects would incorrectly display during upgrades
* Fixed bugs where teleports that should have went through get aborted due to a teleporter state change
* Teleporter glow now lights the world around it

* Attempting to cloak after using your knife will now play a deny sound for the 0.8 second cooldown to make the delay more obvious

* Fixed cases of projectiles colliding with player models during certain animations that extended past player bounds, causing bounces rather than impacts/correct collisions with the projectile hitbox
* Reintroduced cylindrical projectile hitboxes

* Detonatable projectiles now track if a detonation was requested on the same tick as firing the projectile, and now will detonate the projectile immediately rather than waiting a tick later after the projectile spawned
* Detonatable projectiles now resync their simulation to the owning player's tick upon detonation (since player tick simulates before projectiles, projectiles will be a tick behind if they were detonated)
* Detonatable projectiles now realign the blast jump trajectories of their owner if they were air-detonated to sync up discrepancies with rocket jump spawn position vs launch trajectory

* Fixed a crash on Linux to do with the new UI system
* Fixed a crash on Linux regarding cross-module keyvalues

* Fixed not tracking server list entry by true IP, causing issues where relisting servers that got disconnected did not list quickly

* Disabled Vulkan by default on Windows due to issues
* Fixed updating status not appearing on launch
* Fixed game checking for updates twice on launch
* Added updater window on startup
* Fixed some issues with some startups failing
* Fixed some issues with paths on Windows in some cases
* Fixed logo being draggable
