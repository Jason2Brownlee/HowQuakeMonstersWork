---
title: "The Fiend: Leaping at the Player"
weight: 70
draft: true
---

# The Fiend: Leaping at the Player

- Introduce `demon.qc` and the idea that a missile callback need not launch a projectile.
- Study `DemonCheckAttack()`, `CheckDemonMelee()`, `CheckDemonJump()` and their geometric conditions.
- Compare claw attacks to the Knight's melee attacks.
- Trace the leap animation into velocity-based movement, ground-state changes and the `Demon_JumpTouch()` callback.
- How does a collision cause damage? How does the leap end and normal movement resume?
- Contrast the Rottweiler (`dog.qc`) briefly if it reveals a useful difference.
- Figures: jump geometry, launch/collision/landing timeline and the handoff between QuakeC and engine physics.
