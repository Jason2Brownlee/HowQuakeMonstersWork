---
title: "How Quake Monsters Work"
weight: 90
draft: true
---

# How Quake Monsters Work

- Synthesize the architecture: shared functions, per-monster callbacks, animation-driven execution, scheduled continuations and engine events.
- Explain where state lives, how decisions become actions, and how damage and world events interrupt ongoing behaviours.
- Relate the implementation to finite state machines, polymorphism, event-driven programming and simple local movement, without imposing abstractions that are not actually present.
- Reflect on advantages, limitations and possible trade-offs: simplicity, reuse, responsiveness, coupling, special cases and debugging.
- Explain conceptually what would be needed to design a new monster: spawn, resources, movement, callbacks, attack selection, animation, damage and death. No complete new monster implementation is required.
- Final figure: the complete ordinary monster architecture with links to relevant chapters.
