---
title: "Entities and the Game World"
weight: 50
draft: true
---

# Entities and the Game World

- What is an entity, and how does a monster differ from a player, projectile, trigger or path marker?
- Map entity classnames, spawn functions and map-supplied fields.
- Model, frame, origin, angles, velocity, bounding box, solidity and movement type.
- `health`, `takedamage`, `flags`, `enemy`, `goalentity` and `movetarget`.
- Behaviour callbacks (`th_stand`, `th_walk`, `th_run`, `th_melee`, `th_missile`, `th_pain`, `th_die`) versus engine callbacks (`think`, `touch`, `use`).
- Figure: a conceptual monster entity with physical properties, behaviour pointers and references to other entities. Avoid implying a class hierarchy that does not exist.
