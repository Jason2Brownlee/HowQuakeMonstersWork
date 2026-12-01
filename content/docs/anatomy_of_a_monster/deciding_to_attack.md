---
title: "Deciding to Attack"
weight: 150
draft: true
---

# Deciding to Attack

- Distinguish deciding to attack, beginning the attack sequence and actually applying damage.
- Trace `CheckAnyAttack()` to generic `CheckAttack()` in `fight.qc` for the Knight.
- Explain the attack path test, range check and behaviour callback.
- Inspect `knight_attack()` and its distance-dependent choice between standing and running attacks.
- Why does the supposedly shared attack selector include a special case for the Knight?
- A short overview of the generic missile-attack branch; defer the details to later chapters.
- Figure: a decision tree for the Knight, explicitly distinguishing range categories from the additional distance calculation used in `knight_attack()`.
