---
date: 2026-08-01
---

* Fixed various weapons not integrating subtick properly, especially for the new view direction subtick to sample mouse input at the exact time clicked
  * Includes backstabs, projectiles, bullets, thrown Sandviches, Force A Nature knockback
  * Subtick accurate firing time is an area of investigation we will manage in the future, only implemented for melee weapons for now, as described below
* Fixed melee weapons not subticking properly according to swing start time and swing delay time up to the impact. Now melee swing time will operate relative to the subticked attack time, impacting the target precisely according to exact swing time between tick boundaries.
  * For example, before subtick, a melee swing that took 0.2 seconds would actually impact 0.203125 seconds later, and not be dependent on the subticked timing of the attack swing
  * Now with subtick, the melee swing will happen 0.2 seconds later exactly from the time of the subticked attack swing start, preserving both subtick accuracy on the attack start and the swing end
  * This not only includes player position/aim subtick, but also lag compensation subtick such that other players are simulated precisely at the time of impact
* Fixed lag compensation discrepancy where subtick shifted forwards by the time elapsed in the subtick, rather than backwards by the time remaining in the frame after the subtick
* Reduced blast jump window from 3 ticks to 1.5 ticks
  * Historically, blast jump window was a maximum of 8 ticks, but with Counter-Strike networking synchronization rules, this window was reduced to 3 ticks. However, due to the consistency of blast jump windows due to fixes in TC2, whereas before the window could be anywhere between 0 ticks to 8 ticks in live TF2 dependending on ping and other networking factors, we will set the window to a standard of 1 tick with a equidistant subframe boundary, as is customary for bunnyhops.
* Fixed a slight ~3.3% air strafing penalty when moving from 66 tick to 64 tick
  * Community servers using higher tickrates like 100 tick are also adjusted properly to a 66 tick reference to reduce headroom error from air speed cap (air strafing is not improved on higher tickrate)
  * Reference tick interval can be controlled away from the default of 15ms (66 tick) with tf_movement_aircontrol_ref_ms, or set to 0 to disable headroom correction
