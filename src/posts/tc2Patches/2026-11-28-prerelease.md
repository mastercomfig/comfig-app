---
date: 2026-11-28
---

* Fixed a startup crash issue

* Casual mode series will no longer go to the waiting for players phase unless there is only one player left in the server at the start of the series. Previously, it followed match start rules (needed 9v9)
* Fixed a regression where bots did not count as players in Casual mode, due to an update to how bots were handled in Competitive
* Fixed bots leaving and rejoining in between series in Casual
* Fixed some bot settings between Casual and Competitive not being synced properly (like difficulty and taunt after kill)
 * Fixed a crash on Casual match end in emulated match mode, due to not having a real match

* Fixed a regression where loadouts would not sync at player connect
* Fixed some issues where loadout switch confirmation logic was throttled in some cases, causing unnecessary delays in client to server communication

* Fixed damage numbers not being deferred for non-DoT damage when turning a corner

* Fixed player input for Spy cloak getting ignored in some cases
  * Switching weapons while holding down cloak will no longer ignore or delay the cloak input
  * Cloak is no longer ignored on input tap if it was not available for a brief moment at the exact tap time, thereby previously requiring cloak to be held down

* Fixed a regression with Beggar's Bazooka refilling its clip and auto-firing when resupplying

* Fixed an issue where a server could not reclaim its server list entry, now the server list will verify a server through its public IP in order to allow it to reclaim an old or reserved hidden entry
* Fixed hibernating servers not updating their server list entries
* Fixed server list not updating their info reliably
* Fixed cases where the server list data would not be retried if it failed

* Fixed reload speed attribute stacking twice for reload starts
* Fixed some cases of large loadouts not syncing properly
* Fixed some more bot navigation issues:
  * Fixed doorways clamping their max width in some cases, decreasing the pathable margin to be considered unpathable
  * Fixed some sloped geometry around doors constraining door entryways
  * Fixed some navigation issues causing bots to get collective infectious hivemind brainworms and all join in to all repeatedly bashing into a wall corner
  * Fixed some cases of door navigation not getting enabled from map logic
  * Fixed a case of bot navigation not rebuilding on delayed map logic. Now whenever triggers or respawn points get enabled or disabled, we rebuild door and respawn room navigation
