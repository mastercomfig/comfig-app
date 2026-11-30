---
date: 2026-11-14
---

## Competitive Updates

* Updated win conditions:
  * KOTH High Skill
    * Reduced from Best-of-7 to Best-of-5
  * KOTH Normal Skill
    * Reduced from Best-of-5 to Best-of-3
  * CTF High Skill
    * Increased from 3 caps to 7 caps
    * Added 45 minute time limit
    * New stalemate resolution rules enabled
  * CTF Normal Skill
    * Increased from 3 caps to 5 caps
    * Added 30 minute time limit
    * New stalemate resolution rules enabled
  * CP High Skill
    * Added 45 minute time limit
    * New competitive stalemate resolution rules enabled
  * CP Normal Skill
    * Added 30 minute time limit
    * New competitive stalemate resolution rules enabled

* Implemented match summary medals
* Implemented matchmaking leaderboards
* Improved placement UI
* Renamed Competitive ranks
  * Uncalibrated: Fresh Meat
  * Rank 1: Troublemaker
  * Rank 2: Ruffian
  * Rank 3: Thug
  * Rank 4: Mercenary I
  * Rank 5: Mercenary II
  * Rank 6: Mercenary III
  * Rank 7: Executioner I
  * Rank 8: Executioner II
  * Rank 9: Executioner III
  * Rank 10: Liquidator
  * Rank 11: Assassin
  * Rank 12: Exterminator
  * Rank 13: Death Merchant
* Ranks will receive a larger rework/update later on

* Stopwatch is no longer extended by overtime

* Fixed matches getting stuck on waiting for players due to late joiners
* Fixed players being able to avoid being assigned to a team in competitive matches
* Fixed ready up being immediately canceled in some cases where a player was AFK but returned
* Fixed bots never spawning in some cases
* Fixed bot class selection failing due to differing class limits
* Fixed bots sometimes spawning in item draft
* Fixed some desync with switchable spawn binds
* Fixed player slot state being outdated/incorrect in the scoreboard in some cases

* Added ability to request a class swap from a human player
* Fixed class swaps resulting in unnecessary self-kills

* Fixed missing icons for leaderboards panel
* Fixed a crash when bots were removed for item draft after players readied up
* Fixed ready status being mismanaged for bots
* Bots no longer show their ready status
* Fixed player ready status positioning not handling bots correctly in competitive matches
* Improved class swap messaging
* Fixed a crash when joining a match on Linux

## General Updates

* Updated Pyro bot reflect behavior
  * Point blank projectiles no longer accumulate reaction time
  * Bots no longer reflect projectiles outside of their vision
  * Bots will now only predict/prefire reflects if the shooter is their active focus
  * Fixed some timing bugs with misfire/mistime behavior where it actually helped the bot reflect
  * Retuned bot difficulty curves for reaction time and hit chance to better emulate what is possible for humans