---
title: "The Ogre: Choosing Between Attacks"
weight: 30
draft: true
---

# The Ogre: Choosing Between Attacks

- Introduce `ogre.qc` and compare its melee and missile callbacks with the Knight and Grunt.
- Examine `OgreCheckAttack()`, its attack choices and the relationship to `attack_finished`.
- Explain `attack_state`, `AS_MELEE`, `AS_MISSILE`, `AS_STRAIGHT`, `ai_run_melee()`, `ai_run_missile()` and `FacingIdeal()`.
- What is the difference between selecting an attack and waiting for the monster to face its enemy?
- Study `ogre_melee()`, chainsaw attack variants and their timed damage checks.
- Investigate apparent inconsistencies such as an assigned attack chance not subsequently tested; confirm against the pinned code.
- Figure: pending attack versus executing attack, plus a chainsaw animation timeline.
