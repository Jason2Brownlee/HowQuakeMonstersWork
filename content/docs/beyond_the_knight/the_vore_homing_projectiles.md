---
title: "The Vore: Homing Projectiles"
weight: 130
draft: true
---

# The Vore: Homing Projectiles

- Introduce `shalrath.qc` and compare the missile attack with the Ogre's grenade.
- Trace `ShalMissile()`, `ShalHome()` and `ShalMissileTouch()`.
- What information is retained by the missile? When is its direction updated? What happens if its target dies?
- Explain how an independently thinking projectile exhibits behaviour of its own; trace eventual damage and removal.
- Figures: trajectory with successive steering updates, independent monster and missile timelines.
