---
title: "Swinging a Sword"
weight: 170
draft: true
---

# Swinging a Sword

- Read the standing attack (`knight_atk*`) and running attack (`knight_runatk*`) as complete timed sequences.
- Explain `ai_face()`, `ai_charge()`, `ai_melee()` and any other helpers actually invoked by the sequences.
- Identify when the attack moves the monster, plays a sound, attempts damage and returns to running.
- How is melee damage calculated? When can an apparent hit miss? Can one animation attempt damage more than once?
- Trace the call into `T_Damage()` without repeating the next chapter's explanation.
- Figures: side-by-side attack keyframes, timeline of movement and damage checks, melee reach geometry.
