---
title: "The Zombie: Falling Down and Getting Up"
weight: 150
draft: true
---

# The Zombie: Falling Down and Getting Up

- Introduce `zombie.qc`, its attack and unusual response to damage.
- Trace `zombie_pain()`, `inpain`, health resetting, thresholds, interruption, knockdown and recovery.
- Why is repeated ordinary damage different from a single sufficiently powerful hit? Under what exact conditions can a Zombie die?
- Explain the downed monster's collision state and attempts to get back up.
- Briefly inspect the projectile and contrast it with the already explained grenade mechanism.
- Figures: a distinct knockdown/recovery state machine, and timelines comparing different damage sequences.
