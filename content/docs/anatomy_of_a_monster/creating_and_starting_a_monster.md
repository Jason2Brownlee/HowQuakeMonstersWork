---
title: "Creating and Starting a Monster"
weight: 30
draft: true
---

# Creating and Starting a Monster

- Trace `monster_knight()` and explain resource precaching, model assignment, dimensions, solidity, movement type, health and callback registration.
- Explain the shared `walkmonster_start()` and `walkmonster_start_go()` in `monsters.qc`.
- Why is initialisation deferred? Why spread out think times? What determines the first behaviour?
- Floor placement, placement checks, target lookup, monster flags and counters.
- Examine `monster_use()` as an alternative way to activate a monster.
- Figure: map entity to spawn function to delayed startup to standing or walking. Trace `self.th_stand` from assignment to invocation.
