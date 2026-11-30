---
date: 2026-08-02
---

* Improved feedback for revamped Sudden Death mode

* Fixed health-based damage resist (Natascha, Brass Beast, Beta Equalizer) not calculating the portions of damage resist at each health threshold properly
  * For the Natascha and Brass Beast, the portion of damage above 50% HP will not be resisted, and the portion of damage below 50% HP will be resisted
  * For the Beta Equalizer, the effective damage resistance will be calculated for the continuous resistance curve, with damage above 50% HP not being resisted, damage between 10% and 50% HP being resisted properly at the effective damage resistance along the damage resist curve, and damage under 10% HP being resisted at the full percentage
  * Prior to this change, damage resistance was calculated at the final HP reached without any resistances (including other resists like the Vaccinator)

* Retuned Sniper bot aiming to be more natural and human-like
