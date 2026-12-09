---
title: "Understanding the Bigger Picture"
weight: 110
params:
  bookCollapseSection: true
---

# Understanding the Bigger Picture

Having examined the implementation of an individual monster and the additional mechanisms used by other monsters, we can now consider Quake's monster AI as a whole.

In this part, we explore the exceptions to the mechanisms we have studied, examine how monsters interact with one another and consider how relatively simple behaviors combine to produce interesting encounters. We also investigate how the implementation changed following the original release of Quake and reflect on the design of the monster AI system.

Each chapter addresses a different question:

- [*Unusual Monsters*](unusual_monsters.md). How does Quake accommodate monsters with unusual movement, attacks and behaviors within its existing monster implementation?
- [*Boss Monsters*](boss_monsters.md). How are boss encounters implemented, and how do they differ from the behaviors of ordinary monsters?
- [*Difficulty, Infighting and Emergent Behavior*](difficulty_infighting_and_emergent_behaviour.md). How do difficulty settings, interactions between monsters and the combination of simple behavioral rules influence what happens during an encounter?
- [*The Evolution of Quake's Monsters*](the_evolution_of_quake_s_monsters.md). How did the implementation of Quake's monsters change across the original releases of the game code?
- [*How Quake Monsters Work*](how_quake_monsters_work.md). How do the mechanisms examined throughout this book fit together to form a complete game AI system, and what can we learn from its design?

The focus shifts from understanding individual functions and behaviors to understanding the relationships between them. Our objective is to develop a broader appreciation of how Quake achieves variety and complexity through a relatively small collection of shared AI functions, monster-specific code and interactions with the game world.
