---
date: 2026-11-22
---

* Fixed some maps not adjusting respawn times correctly 
* Added autocompletion for mapcyclefile and motdfile commands

### Bots

* Fixed bots freezing in-place if they ended up on the edge or outside their navigation mesh data
* Fixed bots running into corners / walls in bending paths and various other geometry
* Fixed how bots handled traversing through doors
* Fixed bots not evaluating door paths correctly due to stale locked state being considered
* Fixed bots not evaluating doors leading into wide open spaces correctly
* Fixed bots simplifying sharp turns in paths even if they were needed to traverse a space

* Improved Medic bot behavior
  * Medic bots now consider other classes other than combat classes in a smarter priority consideration list
  * Medic bots now heal disguised friendly Spies calling out for Medic
  * Medic bots now fallback to going to spawn only if they cannot find another teammate to go to
  * Medic bots now leave spawn with another teammate that is leaving rather than waiting in spawn with their initial patient
  * Medic bots now leave spawnrooms that have been disabled or that they have been in longer than 2.5 seconds
  * Fixed Medic bots abandoning cover randomly
  * Fixed Medic bots being overly aggressive when UberCharge was ready to activate
  * Fixed Medic bots running ahead of their patient into enemy fire
  * Fixed Medic bots not considering enemy Sentries a threat they should hide from
  * Fixed Medic bots still considering dead enemy players a threat
  * Fixed Medic bots not using Medi-Gun beam range effectively when evaluating where to stand
  * Fixed Medic bots not trying to pick up health kits when they need them (low health or taking damage over time)
  * Improved Vaccinator resist behavior to account for incoming damage and currently active threats rather than randomly switching very often
  * Removed Go! Go! Go! voice command from activating UberCharge. Now only Active Charge! will activate UberCharge manually
  * Fixed Medic activating Ubers for allies that are not their patient
  * Fixed Medics activating Ubers for low health allies that have not taken damage recently and are not in any danger of dying
  * Improved how Medics evaluate and predict incoming damage to better use UberCharge in high burst damage / projectile spam scenarios

### Weapons

* Fixed subtick timing issues with continually firing and aiming
* Fixed not being able to cloak or detonate Stickybombs in some situations due to prediction issues
* Fixed not being able to cloak shortly after some attack actions
* Fixed some cases of class special skills being overridden by secondary fire actions
* Bleeds no longer deal damage immediately upon application, starting a bleed tick later instead (0.5)
* Fixed a bug where bleeds would not deal damage at the start of a game

### > Medi-Gun

* Fixed UberCharge usage not being predicted properly, especially right upon acquiring it
* Fixed Vaccinator usage not being predicted properly, resulting in double usages or double switching, as well as incorrect sound volumes
* Fixed Medic shield usage not being predicted properly
* Fixed Quick-Fix Mega Heal exponentially increasing healing the more healers are healing the patient

###  > Stickybomb Launcher

* Fixed Stickybombs predicting arm time ~30ms earlier on the client than they were on the server
* Removed delay between failed Stickybomb detonations (when no Stickybombs were available and armed to detonate), which caused delayed detonations or ignored inputs in some cases
* Fixed some Stickybomb detonations being delayed due to tick alignment issues

### > Flamethrower

* Flame particle path is now client predicted, better matching actual server origin and trajectory
* Fixed flame particle simulation being lagged behind by shooter latency
* Fixed incorrect lag compensation being applied randomly on some ticks of Flamethrower firing
* Fixed flame particles snapping connections and getting out of order in some cases

### Visuals

* Reintroduced rim/specular shaping
* Reintroduced anti-aliasing to specular highlight edges
* Fixed tightness of specular highlights being clamped to be too broad, especially on Uber overlay for characters
* Fixed contrast and brightness on Uber overlay materials
* Fixed roughness blur on cubemaps
* Fixed rimlighting not adjusting properly to darker ambient lighting
* Fixed specular on grazing angles being too aggressive
* Fixed non-glossy surfaces being ~10% too dark
* Fixed shading on characters not having warm terminator component
* Fixed eye adaption brightness not adjusting at an appropriate speed due to graphics pipeline latency and incorrect weighting of temporal samples
* Fixed eye adaption brightness not correctly adjusting for the correct white point (thus causing some surfaces/areas to have incorrect brightness)
* Fixed incorrect contrast curve causing some brightness to rolloff/rampup incorrectly compared to the legacy HDR model
* Fixed true HDR levels of brightness not being considered properly in eye adaption algorithm
* Fixed brightness adjustment being applied twice in the HDR pipeline

### Item Servers

* Added support for increasing strange counters on official servers
* Fixed backpack slots, premium access, phone verification & competitive access, and other account status items not syncing properly between TF2 and TC2
* Improved game coordinator authentication performance
* Fixed game servers losing their server browser listing in some cases

### Stability

* Fixed a few client crashes on Linux
* Fixed listen servers not properly setting up game coordinator access
* Fixed a memory corruption issue with the new UI system, which could cause crashes and visual issues
* Fixed game coordinator communication not properly preparing messages to send, which could cause crashes
* Fixed crash reporting not working properly on listen servers
