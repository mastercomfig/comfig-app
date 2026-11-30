---
date: 2026-11-07
---

* Added **Item Draft** to Competitive Matchmaking in High Skill brackets
  * Strategize with your team and select unlocks to ban. Prioritize what you think is most important to keep out of the match, keep enemies on their toes, and discover new metas.
  * Before drafting begins, one member of your team will volunteer as Team Captain and make selections.
  * Each team has 15 seconds to make a selection, going into their Reserve Time pool of 1 minute if time is exceeded. If time runs out, a random selection will be made.
  * Each team will be able to protect one item from being banned at the start of drafting, and another in between the two ban phases.
  * Each team gets 2 protects, and 6 bans, making 4 protects and 12 bans total.
* Full Item Draft order:
  * BLU Protect
  * RED Protect
  * RED Ban
  * BLU Ban
  * BLU Ban
  * RED Ban
  * RED Ban
  * BLU Ban
  * BLU Ban
  * RED Ban
  * BLU Protect
  * RED Protect
  * RED Ban
  * BLU Ban
  * BLU Ban
  * RED Ban

* Fixed Pyro bots having an absurdly unnatural chance to reflect projectiles in various cases:
  * Fixed Pyro bots having essentially many compounding rolls to reflect a projectile
  * Fixed assuming a Pyro would always want to choose to reflect in the first place. Instead, lower difficulty bots are less likely to choose to want to reflect in the first place.
  * Fixed Pyro bots not calculating airblast range properly for misfires, which instead of missing an reflect, would guarantee one
  * Fixed Pyro bots not calculating point-blank range correctly for pre-fire reflects, which instead guaranteed a successful reflect within close range
  * Fixed Pyro bots being aware of projectiles they could not see
  * Fixed Pyro bot enemy pushaway code interfering with projectile reflect behavior
  * Fixed some projectiles not being detected properly, like Sentry rockets
  * Fixed Pyro bots attempting to reflect the Passtime Ball causing a server crash

* Added ability to disable client projectile prediction
* Added ability to disable projectile spawn warping when using client projectile prediction
* Fixed projectile model overrides not being predicted for the Scottish Resistance, Sandman, and Wrap Assassin
* Fixed Jar reskins not being applied
* Fixed some cases of reflect visuals not being handled correctly

* Fixed explosive splash damage leniency not working properly due to a year old regression 

* Fixed whitelists getting desynced or not properly loaded in some cases

* Fixed game coordinator not connecting properly on Windows
* Fixed various cases of memory corruption / crashes
  * Properly implemented engine level key values change
  * Fixed key values not interpreting certain data types correctly
* Fixed memory leak with textures in the new UI system
* Fixed various crashes on game exit not allowing the game to exit cleanly

* Fixed a case where the launcher could fail to download the game if using a custom modified version of Windows
* Fixed some case where the launcher could fail to move the installation folder

* Added support for mods to set a custom projectile model for any base projectile
