---
title: "Taking Damage and Feeling Pain"
weight: 190
draft: true
---

# Taking Damage and Feeling Pain

- Follow `T_Damage()` in `combat.qc`: target, inflictor, attacker and damage arguments, health changes and context switching.
- Distinguish the receipt of damage from the decision to show a pain animation.
- Inspect `knight_pain()`, pain timing, random choices, animation interruptions and recovery.
- Explain how damage can provoke a previously idle monster or redirect its hostility.
- Introduce `oldenemy` and monster infighting; reserve cross-species and same-class exceptions for a later comparative chapter.
- Figure: attacker-to-target sequence diagram; trace damage interrupting an ongoing animation.
