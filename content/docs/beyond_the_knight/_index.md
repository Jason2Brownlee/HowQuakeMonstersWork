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

- [*The Grunt: Shooting at the Player*](the_grunt_shooting_at_the_player.md). Hitscan attacks, weapon aiming, attack cooldowns, and refiring.
- [*The Ogre: Choosing Between Attacks*](the_ogre_choosing_between_attacks.md). Attack selection, pending attacks, and chainsaw attacks.
- [*The Ogre: Throwing a Grenade*](the_ogre_throwing_a_grenade.md). Projectile entities, bouncing physics, and radius damage.
- [*The Fiend: Leaping at the Player*](the_fiend_leaping_at_the_player.md). Velocity-based attacks and touch callbacks.
- [*The Scrag: Flying and Strafing*](the_scrag_flying_and_strafing.md). Flying movement, sideways movement, and independently scheduled firing operations.
- [*The Shambler: Claws and Lightning*](the_shambler_claws_and_lightning.md). Alternative melee attacks, lightning effects, and damage traces.
- [*The Vore: Homing Projectiles*](the_vore_homing_projectiles.md). Independently thinking projectiles that repeatedly adjust their direction.
- [*The Zombie: Falling Down and Getting Up*](the_zombie_falling_down_and_getting_up.md). Health restoration, knockdown, and recovery.

Each case study builds on the shared mechanisms established through the Knight while introducing additional ways in which monster-specific code, shared game logic, and the engine cooperate.
