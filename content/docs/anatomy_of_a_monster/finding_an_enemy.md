---
title: "Finding an Enemy"
weight: 90
draft: true
---

# Finding an Enemy

- Trace `FindTarget()` in `ai.qc`, including how `checkclient()` supplies candidates and how an already alerted monster can act as a sight target.
- Explain `range()`, range categories, `visible()`, `infront()` and hostility checks.
- Explain vector distance, line traces, view offsets, dot products and viewing direction only as needed.
- What prevents detection? Examine invisibility, notarget, obstacles, range, water boundaries and ambush flags as supported by the baseline code.
- Distinguish line-of-sight visibility from having an unobstructed attack path.
- Figures: range bands, forward cone, line-of-sight tests and a decision flowchart for `FindTarget()`.
