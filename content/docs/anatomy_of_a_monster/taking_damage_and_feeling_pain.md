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

i know for a fact that the knight to bow when taking damage
i want you to think hard and investigate where the bow logic fits
you have previously said it was isolated, it cannot be, i've seen it in game
you may need to look at v1.05 and v1.06 game src in case it was a bug that was later fixed and you can at least mention it.
i've attached both of these sources just in case you need to check
or maybe i am think about an animation where he goes down on one knee. i might be confusing things.