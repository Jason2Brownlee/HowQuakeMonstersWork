---
title: "The Ogre: Throwing a Grenade"
weight: 50
draft: true
---

# The Ogre: Throwing a Grenade

- Distinguish an actual projectile entity from the Grunt's hitscan attack.
- Trace `OgreFireGrenade()`, projectile creation, owner, position, direction, velocity, movement type, collision and timeout.
- Study `OgreGrenadeTouch()` and `OgreGrenadeExplode()`; what happens when the grenade hits the world, the owner or a damageable entity?
- Trace `T_RadiusDamage()`, `CanDamage()` and the distinction between attacker and inflictor.
- Explain projectile removal and effects; demonstrate why a grenade can harm a different monster.
- Figures: projectile lifecycle state diagram, trajectory illustration and multi-entity sequence diagram.
