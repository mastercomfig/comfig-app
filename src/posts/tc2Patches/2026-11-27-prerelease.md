---
date: 2026-11-27
---

* Fixed the Loose Cannon being affected by the Smissmas 2014 rampup change for Grenade Launchers
* Fixed various cases of weapons being retrieved by slot (1, 2, 3) when they should have been retrieved by type (primary, secondary, melee)
* Fixed bots using weapons that deal no damage in combat
* Fixed bots continuing to fire after their weapon had run out of ammo
* Multiple resistances stacked on players now have diminishing returns:
  * Now provide a linearly stacking effective HP bonus
  * Each individual damage resistance is converted into its effective HP (EHP) bonus and that HP bonus is combined linearly, before then being converted back from EHP to the final damage resistance
  * For example, let's say we have 2 50% damage resistance effects applied to a Soldier
  * Each damage resistance effect would individually provide Soldier with +100% effective HP (200 HP), since a 50% damage resistance requires double the damage to reduce the same amount of health
  * That effective HP is then added together: 200 HP (base HP) + 200 EHP + 200 EHP = 600 EHP
  * Then, that effective HP is then compared to the base health: 600 EHP / 200 HP = 3x effective HP multiplier
  * That EHP multiplier is then converted to effective damage resistence: 1 - (1 / 3x EHP mult) = 66% damage resistance
  * So, two 50% damage resistance effects stack to 66% damage resist
  * before, the damage resistance would stack multiplicatively, resulting in 75% damage resist (1 - (0.5 * 0.5) = 1 - 0.25 = 0.75)
  * Now let's compare a more extreme example, let's say we had 5 50% damage resist effects. Previously, this would result in 97% damage resistance. Now, it results in 83%.
* Fixed Medi-Guns randomly becoming non-functional after healing a patient respawns
* Fixed resupply cabinet not cancelling in-progress reload animations
* Fixed recent regression where damage numbers could show from behind walls
* Damage numbers from DoTs no longer update the position of the damage number if the player was behind a wall, even if the player is now visible
* Fixed some loadout desync and loadout update ignore issues

## Experimental Updates

* Adjusted brightness curve to improve visibility in darker areas
* Fixed incorrect mixing of sun/ambient light
* Fixed incorrect rim directional filters
* Improved weapon crit glow visuals
* Increased bloom intensity slightly
