---
title: "Beyond the Knight"
weight: 90
params:
  bookCollapseSection: true
---

# Beyond the Knight

Having examined the complete implementation of the Knight, we can now investigate the additional mechanisms used by other monsters.

Rather than repeat the examination of initialization, standing, walking, pursuit, pain, and death for each monster, we concentrate on the mechanisms that distinguish their implementations.

In this part, we examine eight case studies:

- **The Grunt: Shooting at the Player.** Hitscan attacks, weapon aiming, attack cooldowns, and refiring.
- **The Ogre: Choosing Between Attacks.** Attack selection, pending attacks, and chainsaw attacks.
- **The Ogre: Throwing a Grenade.** Projectile entities, bouncing physics, and radius damage.
- **The Fiend: Leaping at the Player.** Velocity-based attacks and touch callbacks.
- **The Scrag: Flying and Strafing.** Flying movement, sideways movement, and independently scheduled firing operations.
- **The Shambler: Claws and Lightning.** Alternative melee attacks, lightning effects, and damage traces.
- **The Vore: Homing Projectiles.** Independently thinking projectiles that repeatedly adjust their direction.
- **The Zombie: Falling Down and Getting Up.** Health restoration, knockdown, and recovery.

Each case study builds on the shared mechanisms established through the Knight while introducing additional ways in which monster-specific code, shared game logic, and the engine cooperate.
