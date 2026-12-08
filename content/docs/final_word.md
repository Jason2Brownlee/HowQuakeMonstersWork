---
title: "Final Word"
weight: 130
---

# Final Word

Return for a moment to the encounter with the Grunt that opened this book.

You enter a room in *The Slipgate Complex*. A Grunt notices you, turns, approaches, and fires its shotgun. You return fire. The monster reacts to your attack and eventually falls to the ground.

Nothing about the encounter has changed.

What has changed is your understanding of it.

Where you once saw a monster noticing the player, you can now recognize a problem of target acquisition. Where you saw a monster running toward you, you can recognize the interaction between shared monster AI, monster-specific behavior sequences, and the movement services provided by the engine.

An attack is no longer simply an animation accompanied by a sound and a reduction in health. It is a sequence of decisions and operations performed over time. A monster's reaction to damage is an event that may interrupt its current behavior and change what happens next.

Behind each of these activities is a collection of functions operating on an entity, examining and modifying its fields, invoking other functions, and scheduling subsequent execution.

What appears to the player to be a single coherent opponent is the product of all these mechanisms working together.

## Learning From Quake

Three decades after its release, Quake remains an interesting subject for a study of game AI.

Its monster implementation is sufficiently compact that an individual programmer can investigate it in considerable detail. At the same time, it is sufficiently rich to demonstrate many of the problems that arise when implementing autonomous characters in a game world.

Monsters must perceive their surroundings, make decisions, move through an environment, coordinate actions with animations, manage time, and respond to events that may occur in the middle of other activities.

These are problems that remain relevant to game development today.

Perhaps the most interesting lesson from studying Quake is how much can be achieved by combining relatively simple mechanisms.

The individual functions are often straightforward. Much of the complexity arises from their composition, from the information they share, and from the circumstances under which they execute. Understanding the system requires more than understanding each function independently. It requires understanding how those functions cooperate over time.

Quake's implementation is not without limitations. It contains special cases, tightly coupled mechanisms, and decisions that we might approach differently if implementing a similar system today.

But the purpose of studying an existing system is not necessarily to reproduce it. It is to understand how its problems were solved, recognize the consequences of those solutions, and consider what we might learn from them.

There is particular value in studying a system that was built to serve a real game. Its implementation can be examined in the context of the experience it produces for the player.

We have the unusual privilege of being able to study both the game and the source code responsible for it.

## Continuing the Investigation

The original source code contains much more than any single book can reasonably explain.

There are other monsters to investigate, unusual interactions to explore, and details of the implementation that may only become apparent when examining particular situations in the running game.

You now have a foundation from which to pursue those investigations independently.

Open the source file of a monster that interests you. Identify its spawn function and registered behavior callbacks. Follow its behavior sequences. Examine the shared functions it invokes and the entity fields upon which it depends. Trace what happens when it acquires an enemy, decides to attack, or receives damage.

When you encounter something unexpected, resist the temptation to explain it solely from the name of a function or a comment in the source code. Follow the implementation. Observe the running game. Instrument the code if necessary.

You might also experiment with changing the behavior of an existing monster. A small change to an attack decision, a requested movement distance, or a scheduled continuation can provide an opportunity to test your understanding of the surrounding system.

Eventually, you may wish to implement a monster of your own.

The skills developed through this investigation extend beyond Quake. Reading unfamiliar source code, tracing execution across functions, understanding the representation of runtime state, and connecting implementation details with observable behavior are useful skills when investigating any software system.

I hope that this book has helped you develop those skills, as well as an appreciation for the software behind a familiar game.

The next time you play Quake, take a moment to watch the monsters.

There is a surprising amount happening behind those few frames of animation.
