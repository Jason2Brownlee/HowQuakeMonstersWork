---
title: "Introduction"
weight: 30
---

# Introduction

## What This Book Is About

Imagine starting a new game of Quake.

You enter the first level of the first episode, E1M1, *The Slipgate Complex*. As you explore the level, you encounter a Grunt, one of the game's most familiar monsters. It notices you, makes a sound, turns toward you, and begins to approach. It stops and fires its shotgun. You return fire, causing it to recoil. Eventually, it falls to the ground, dead.

For anyone who has played Quake, this is an unremarkable encounter. It is the sort of interaction that takes place countless times while playing the game.

But how does it actually work?

How does the Grunt know that you are there? What determines whether it can see you? How does it decide when to move and when to attack? How does it aim its weapon? What coordinates its movements with its animation? What happens when it takes damage in the middle of an attack? How does the game know when the monster is dead?

Each of these questions has an answer in the original source code of Quake.

This book is an investigation of that source code.

Released by id Software in 1996, Quake provides an opportunity to study a complete, commercially successful game AI implementation. Rather than examining an invented teaching example or a collection of artificial intelligence algorithms in isolation, we can examine a working system in which all the pieces must cooperate to produce the behavior experienced by the player.

Our objective is to connect what we see and hear in the game with the functions, entity fields, animation frames, timers, and engine operations responsible for it.

A monster does not simply have an algorithm that tells it how to behave. It must exist within a game world, interact with its environment, move through space, present an animated appearance, respond to other entities, and perform actions that have consequences. Understanding how these responsibilities are coordinated is as important as understanding how the monster makes decisions.

One of the interesting aspects of Quake's monsters is how comparatively simple rules can combine to produce convincing opponents. Monsters pursue the player, navigate around obstacles, interrupt their attacks, respond to damage, and sometimes turn against one another. We will investigate how these behaviors arise from the interaction of relatively small pieces of game code.

Rather than attempt to understand every monster at once, we begin with a single monster: the Knight.

The Knight is a relatively simple opponent whose implementation makes extensive use of shared monster AI. By following its entire lifecycle, from its creation in the game world to its eventual death, we can develop an understanding of the mechanisms that underpin many of Quake's monsters.

Once these mechanisms are understood, other monsters become opportunities to study variations and extensions of a familiar system. A monster that fires a weapon, launches a projectile, leaps toward its enemy, or flies through the game world introduces additional problems to solve without necessarily requiring an entirely different AI implementation.

Along the way, we will encounter interesting design choices, trade-offs, limitations, and implementation quirks. We will examine what the code does rather than assume what its developers intended it to do, distinguishing implementation details established by reading the source from interpretations and conjecture.

The ultimate objective is not to memorize how each monster works. It is to develop a mental model of the system that allows you to open an unfamiliar monster's source file, understand its behavior, reason about changes to its implementation, and perhaps design a monster of your own.

There is also a historical motivation for this book. Quake occupies an important place in the history of video games, and its publicly available source code provides a valuable record of how games were developed at the time. By studying and documenting its monster implementation in a freely accessible technical book, we can help preserve some of that knowledge for future programmers.

## Who This Book Is For

This book is written for programmers who are interested in understanding how a real game AI system works.

It assumes that you are familiar with ordinary programming concepts such as variables, functions, conditional statements, and basic data structures. It does not assume any previous experience with game development, QuakeC, the Quake engine, or formal artificial intelligence techniques.

You may be a Quake enthusiast curious about what happens behind the scenes, a modder interested in understanding the original implementation, a game developer looking for ideas, or a programmer interested in studying a small and self-contained example of game AI.

You do not need to have previously written a Quake modification or worked with animated models, game physics, or three-dimensional game worlds. The concepts needed to understand the monster code will be introduced as they become relevant.

This is not a general introduction to game development. Nor is it a comprehensive reference to the QuakeC programming language, a tour of the entire Quake engine, or a step-by-step tutorial on creating a modification.

It is a guided source code study.

The subject of the study is the implementation of Quake's monsters. We will learn enough about the surrounding technology to understand that implementation, following the code into other parts of the game and engine when necessary, but always returning to the question of how monsters work.

## How to Read This Book

The approach taken throughout this book is to begin with a recognizable monster behavior and investigate its implementation in the source code.

For example, we might consider a Knight walking along a corridor. We can examine the functions responsible for its walking behavior, determine how its animation progresses, identify how movement is requested, and investigate how the engine determines whether that movement is possible.

The behavior provides the question. The source code provides the explanation.

Throughout this book, we refer to the official GPL releases of QuakeC version 1.01 and the Quake engine source code. We use the `WinQuake` implementation of the engine. Unless otherwise stated, all implementation details refer to these releases.

We introduce both sources and explain how to obtain them in [*The Source Code of Quake*](the_foundations/the_source_code_of_quake.md). They are also listed in [*Appendix C. Sources, License and Further Reading*](appendices/appendix_c_sources_licence_and_further_reading.md).

The early chapters introduce the programming language, the representation of entities, and the mechanisms through which game code is executed. These foundations provide the vocabulary and concepts needed to understand the monster implementation.

We then follow the Knight through its major behaviors. We examine how it is created, how it stands and walks, how it acquires an enemy, how it pursues and attacks that enemy, and how it responds to damage and death.

Many of the functions encountered during this investigation are shared by multiple types of monsters. We will examine these functions in detail when they are first introduced and refer back to their explanations when they appear in other contexts.

Although the chapters are intended to be read in order, they are also intended to serve as a reference. If you later encounter a call to an unfamiliar shared AI function while reading monster code, you should be able to return to the relevant chapter and understand what that function does.

### Reading the Source Code

Source code is central to this book.

We will examine original QuakeC functions, identify the source files in which they appear, and trace execution across those files. You are encouraged to keep a copy of the source code available as you read.

Source code excerpts preserve the original implementation, although whitespace and indentation may be adjusted for readability. Where excerpts omit unrelated statements or include explanatory annotations, this is indicated in the surrounding text or listing. Simplified code and pseudocode are identified explicitly.

Particular attention will be paid to when functions execute. An immediate function call, a function scheduled to execute later, and a callback invoked by the engine represent different mechanisms. Understanding these distinctions is essential to understanding how monster behavior progresses over time.

We will also distinguish between monster-specific code, shared monster AI, other shared game logic, and the built-in functions provided by the engine.

The terminology used to describe these mechanisms is collected in the [*Glossary*](glossary.md). Some terms originate in the source code itself, while others are descriptive terms adopted in this book to help explain its organization.

### Reading the Diagrams

Source code is not always the most convenient representation of a system.

Throughout the book, we will use different kinds of diagrams to explain different aspects of the implementation:

- State diagrams to describe monster behaviors and their transitions.
- Flowcharts to explain branching decisions within functions.
- Sequence diagrams to illustrate function calls and interactions between entities.
- Timelines to show how animation and game logic progress over time.
- Geometric diagrams to explain perception, orientation, movement, and attacks.

These diagrams are explanatory models of the implementation. They do not necessarily represent explicit abstractions or data structures present in the original code.

For example, a state diagram may be useful for understanding a monster's behavior without implying that the monster is implemented using an explicit state enumeration or a centralized state machine.

Static illustrations are intended to provide the essential information in both the web and print editions of the book. Where appropriate, supplementary animations may help illustrate behaviors that are difficult to appreciate in a single image.

The monster animation previews illustrate sequences of poses from the original game models. They are not recordings of gameplay and do not necessarily reproduce the timing, movement, interruptions, or other effects of the implemented behavior sequences.

### Scope of the Investigation

This book is a study of source code rather than an experimental investigation of the running game. The explanations of monster behavior are derived from reading the original QuakeC and, where necessary, the supporting engine and compiler source code.

This is a deliberate choice. Our objective is to understand the implementation by examining its functions, data structures, control flow, and interactions. The game was not run to test or independently verify the interpretations presented in this book. No runtime instrumentation, controlled gameplay experiments, or recorded execution traces were used.

Execution traces and examples presented in this book are therefore illustrative, constructed by reasoning about the source code rather than recording the execution of the game.

It is possible that experimentation with the running game may reveal behavior that differs from the explanations presented here. Such differences might arise from an overlooked interaction, an incorrect interpretation of the source, or differences between versions of the game code, engine, and assets.

If you discover such a discrepancy, I would be interested to hear about it. Details of how to contact me are provided in [*About the Author*](about_the_author.md).

By the end of the book, a familiar encounter with a Quake monster should look a little different.

You will still see an opponent trying to kill you. But you will also recognize the software system responsible for its behavior.

Let us begin by looking at [*The Source Code of Quake*](the_foundations/the_source_code_of_quake.md).

