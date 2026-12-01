---
title: "Walking and Patrolling"
weight: 70
draft: true
---

# Walking and Patrolling

- Study `knight_walk*`, `ai_walk()` and the per-frame movement distances.
- Explain `path_corner`, `movetarget_f()`, `t_movetarget()` and how map authors connect patrol points.
- Distinguish `movetarget`, `goalentity`, `target` and `targetname`.
- What happens at the end of a route? What interrupts a patrol?
- Introduce `movetogoal()` and `walkmove()` from the perspective of their callers; defer engine internals to the pursuit chapter.
- Figures: a simple patrol route with entity links, frame contact sheet with requested movement distances, patrol-to-idle transition.
