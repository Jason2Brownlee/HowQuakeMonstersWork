---
title: "The Grunt: Shooting at the Player"
weight: 10
draft: true
---

# The Grunt: Shooting at the Player

- Introduce `soldier.qc`, `monster_army()` and the relevant `army_*` callbacks by comparison with the Knight.
- Study `SoldierCheckAttack()` in `fight.qc`: distance-based chances, conditions and cooldowns; contrast with the generic selector.
- Trace `army_atk*`, `army_fire()`, aiming direction, projectile spread in the hitscan sense, and `FireBullets()` / `TraceAttack()` / damage accumulation in `weapons.qc`.
- Why does the aiming calculation use the target's velocity? Explain the actual sign and result instead of assuming conventional leading.
- Study `SUB_AttackFinished()` and `SUB_CheckRefire()`; how can a firing sequence repeat, and how does difficulty affect it?
- Cover the dropped backpack briefly as a new death effect.
- Figures: attack-decision tree, shotgun hit traces and firing timeline.
