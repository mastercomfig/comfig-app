---
date: 2026-10-24
---

* Adjusted projectile trajectory prediction to reconcile differences between server and client better
* Fixed some weapons having bad projectile prediction spawn positions
* Added in-game action buttons (vote, mute, change team/class) to the bottom bar

### Voting

* Changed how Yes / No votes are counted
  * Previously, Yes / No votes required 60% of people to vote at all for a vote to pass, which causes cases where No votes are actually more favored the less No votes there are
  * Now, all eligible voters who abstain from voting are counted as half of a No vote. Yes needs more votes than No votes to pass.
* Idle players are no longer counted in final vote tallies as an eligible voter
* Targets of any kick vote can no longer vote on their own kick and are not counted as an eligible voter
* Toggling a vote back within the same match now requires a majority of players to beat the previous vote state (enabling/disabling random crits, auto team balance, etc)

* Added End Match vote in Casual Mode
  * Both teams vote independently on whether to cut the match time short
  * If both teams' vote pass, the Match Time is set to 0, thereby ending the match as soon as the current round ends, going to a tiebreaker round if needed.
  * We may support match draws in the future to skip the tiebreaker in this case if needed.
* Enabled Extend Level vote in Casual mode

* Disabling random crits now persists through subsequent matches up to 60 minutes after the vote passed
