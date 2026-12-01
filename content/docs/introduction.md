---
title: "Introduction"
weight: 30
draft: true
---

# Introduction

## What This Book Is About

- Explore how the monsters in the original 1996 Quake actually work, by reading the original game source code.
- Open with a familiar encounter with a Grunt in E1M1: what makes it notice, approach, aim, shoot, react to damage and die?
- Explain a complete, real-world game AI implementation rather than an invented teaching example or a collection of algorithms in isolation.
- Connect behaviour observed in the game with the functions, entity fields, animation frames, timers and engine operations responsible for it.
- Show how comparatively simple rules and reusable behaviours produce convincing opponents.
- Progress from a complete understanding of one simple monster to increasingly sophisticated and unusual monsters.
- Identify the design decisions, trade-offs, quirks and limitations of the original implementation without assuming the developers' intentions.
- Give the reader sufficient understanding to inspect unfamiliar monster code, reason about changes to an existing monster, or design a new one independently.
- Preserve and document an interesting piece of game development and game AI history in a freely accessible technical book.

## Who This Book Is For

- Programmers familiar with functions, variables, control flow and basic data structures.
- Quake enthusiasts, modders, game developers and readers interested in artificial intelligence.
- No prior knowledge of QuakeC, Quake's engine internals, model formats or formal AI techniques is assumed.
- This is a guided source-code study, not a general game development course, a QuakeC language reference or a step-by-step modding tutorial.

## How to Read This Book

- Introduce each mechanism in terms of something visible in the game, then inspect the original code and trace its effects.
- Explain shared functions once, revisit them through different examples, and cross-reference rather than repeat.
- Use state diagrams for behaviour, flowcharts for branching decisions, sequence diagrams for calls and events, timelines for animation, and geometric diagrams for movement and perception.
- Use original source excerpts with filenames and function names; distinguish verbatim code, omissions, annotated versions and conceptual pseudocode.
- Distinguish direct function calls from functions scheduled to run later and from engine-triggered callbacks.
- Where useful, demonstrate behaviour with actual execution traces from a controlled test map. Identify illustrative traces as such.
- Provide static figures for print/PDF and optional animations for the web edition; verify rights to any game artwork before publishing it.
