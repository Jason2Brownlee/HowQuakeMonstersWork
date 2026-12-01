---
title: "The Scrag: Flying and Strafing"
weight: 90
draft: true
---

# The Scrag: Flying and Strafing

- Introduce `wizard.qc` and `flymonster_start()` / `flymonster_start_go()`.
- Compare flying and walking monsters; distinguish engine movement flags from AI choices.
- Examine `WizardCheckAttack()`, `WizardAttackFinished()` and `ai_run_slide()`.
- How can a monster face the player but move sideways? When does it change direction or attack mode?
- Study `Wiz_StartFast()` and `Wiz_FastFire()` and the use of temporary entities to schedule shots. What does `self` refer to at each point?
- Figures: facing and strafe vectors, delayed firing sequence diagram and attack-mode state diagram.
