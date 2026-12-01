---
title: "Running and Chasing"
weight: 130
draft: true
---

# Running and Chasing

- Examine `knight_run*` and `ai_run()` as the shared hub for pursuit and combat decisions.
- Per-frame movement distances, enemy status, enemy visibility, attack dispatch and return to movement.
- Explain `ideal_yaw`, `angles_y`, `yaw_speed`, `ChangeYaw()` and turning toward a target. Check the actual baseline QuakeC implementation rather than assuming it is an engine built-in.
- When does a monster stop hunting, resume an old enemy or return to a patrol?
- Selective engine detour: inspect `movetogoal()` and relevant movement/collision code in a separately pinned GPL engine source. How does a monster navigate without a navigation mesh? What is handled by the engine rather than QuakeC?
- Figures: `ai_run()` flowchart, movement-distance chart, turning geometry and a blocked-pursuit example.
