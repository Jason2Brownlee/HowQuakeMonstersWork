---
title: "The Foundations"
weight: 50
params:
  bookCollapseSection: true
---

# The Foundations

Before we can understand how a monster in Quake behaves, we need to understand the environment in which its code executes. We need to know where the monster implementation resides, how to read the code, how the game represents a monster, and how its functions execute over time.

In this part, we establish these foundations in four chapters:

- [*The Source Code of Quake*](the_source_code_of_quake.md). We explore the organization of the original source code, identify the files responsible for monster behavior, and examine the relationship between the game code and the engine.
- [*A Little QuakeC*](a_little_quakec.md). We introduce the features of the QuakeC programming language commonly encountered in monster implementations, including entity fields, function references, and the use of shared global variables.
- [*Entities and the Game World*](entities_and_the_game_world.md). We examine how Quake represents monsters and other objects as entities, how entities are initialized, and how their fields describe their properties, relationships, and associated functions.
- [*Thinking, Time and Animation*](thinking_time_and_animation.md). We examine how monsters schedule their own execution, coordinate animation with game logic, and change from one behavior to another.

Our aim is not to learn the entire QuakeC programming language or the internal workings of the Quake engine. Instead, we concentrate on the concepts and mechanisms needed to understand the implementation of monsters.

These foundations will allow us to investigate a complete monster in [*Anatomy of a Monster*](../anatomy_of_a_monster/_index.md), following its implementation from creation through movement, perception, combat, and ultimately death.