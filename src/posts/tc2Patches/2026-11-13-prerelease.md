---
date: 2026-11-13
---

* Competitive matchmaking updates
  * Added class MMR and captain MMR
  * Added class priority and class roster preferences. Class priority allows you to specify what classes you'd like to play, and class roster allows you to specify what you'd like your team to play. Roster selection is evaluated on captain MMR. Class MMR is determined by your class preference and performance on that class in competitive matchmaking, and is used to determine compatible team configurations. These options are solely used as a way to improve matchmaking quality, and do not impose any restrictions on players.
  * Item Draft captain is now determined by highest captain MMR when the game starts
  * Improved timing for how long the matchmaker waits to start an initial lobby so that the matchmaker can query for an appropriate pool of players for initial match parameters like server region, map and class compatibility matchmaking
  * Added highlight to class tab for item draft suggestions for easier navigation
  * Improved visibility and style of banned items in the loadout menu
  * Added matchmaking settings to the settings menu
  * Fixed match results not being reported to the game coordinator
  * Fixed issues with how matchmaking handled starting matches with a lobby of initial players
  * Fixed players being unable to join a match if they were backfilled within the initial match start state
  * Fixed players being unable to backfill for other regions before matches formed
  * Fixed server availability being incorrectly communicated when all servers are busy
  * Fixed being able to start a competitive match with no human opponent
  * Fixed bots not fighting during pre-match warmup

* Server browser updates
  * Can now filter for servers that can fit your party
  * Party leader can now join servers with party
  * Server browser now only shows game slots in the player count, and spectator count in details
  * Fixed some cases of servers being listed on the server browser when they should not have been

* Fixed the Tomislav firing sound being an incorrect pitch
* Fixed the Shortstop reload sound being misaligned to its animation
* Fixed screen resolution auto-detection not properly using DPI scale
* Fixed screen resolution auto-detection merging monitor sizes together on Linux
* Improved hit registration in some cases
* Chat now retains its last channel for a few seconds
* Stability and performance improvements
