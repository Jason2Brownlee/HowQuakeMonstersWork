---
title: "Waking Up and Hunting"
weight: 110
draft: true
---

# Waking Up and Hunting

- What changes when the Knight first acquires a target?
- Trace `FoundTarget()`, `SightSound()` and `HuntTarget()`.
- Examine enemy assignment, hostility, the shared sight signal, goal assignment, desired yaw and the scheduled running callback.
- How can one monster alert another? Is this an explicit hearing simulation or a shared targeting mechanism?
- Contrast activation through a map trigger, target detection and damage-induced hostility (damage covered in Chapter 14).
- Figure: immediate call chain from idle to target acquisition, followed by a clearly marked delayed engine callback into running.
