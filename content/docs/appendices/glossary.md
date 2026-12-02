---
title: "Glossary"
weight: 80
---

# Glossary

This glossary defines terms used throughout the book when describing the implementation of monsters in the original Quake.

Some terms are part of the QuakeC language and the original game code. Others are descriptive terms adopted in this book to explain the organization and execution of the monster implementation.

Unless otherwise stated, references to the implementation concern the original QuakeC version 1.01 source code.

## Animation Frame

An individual pose of a model.

In Quake, animated models contain multiple frames representing different poses. The `frame` field of an entity identifies the model frame currently selected by the game code.

Animation frames may be referred to by names established using `$frame` declarations in QuakeC.

An animation frame is not itself an executable function or a monster behavior.

## Animation Sequence

An ordered collection of model animation frames that, when displayed in succession, produces the appearance of movement.

Examples include the Knight's standing, walking, running and sword-swinging animations.

An animation sequence concerns the visual presentation of an entity. A behavior sequence additionally encompasses the game logic associated with that animation.

## Behavior

An activity or response performed by a monster.

Examples include standing, walking, pursuing an enemy, attacking and reacting to damage.

In this book, a behavior generally refers to an identifiable activity rather than an individual animation frame or function invocation.

## Behavior Callback

A function reference stored in an entity field that allows another part of the game code to initiate a particular monster behavior.

Examples include `th_stand`, `th_walk`, `th_run`, `th_melee`, `th_pain` and `th_die`.

Different types of monsters can assign different functions to these fields, allowing shared game logic to initiate monster-specific behaviors.

A registered behavior callback does not indicate that the corresponding behavior is currently active.

## Behavior Entry Point

A function through which a particular monster behavior can be initiated.

For example, `knight_run1()` is the entry point for the Knight's running sequence.

A behavior entry point may be invoked directly, scheduled for subsequent execution or referenced through a behavior callback.

Some entry points perform additional logic before selecting a behavior sequence.

## Behavior Sequence

A collection of related state functions organized to implement a particular monster activity.

For example, `knight_walk1()` through `knight_walk14()` form the Knight's walking sequence.

A behavior sequence generally coordinates the selection of animation frames, the execution of game logic and the scheduling of subsequent functions.

A sequence may repeat, return the monster to another behavior or repeatedly execute its final state function.

Behavior sequence is a descriptive term adopted in this book rather than an explicit language construct in QuakeC.

## Built-In Function

A function exposed to QuakeC whose implementation is provided by the game engine rather than by ordinary QuakeC source code.

Built-in functions are identified by numeric declarations in the QuakeC source.

Examples include `walkmove()`, `movetogoal()`, `checkclient()`, `ChangeYaw()` and `traceline()`.

Built-in functions provide services such as movement, collision-related queries, entity management, sound playback and mathematical operations.

## Callback

A function that is made available to another part of a program for invocation when appropriate.

In QuakeC, callbacks are commonly implemented using function-valued entity fields.

Examples include engine-facing callbacks such as `think`, `touch` and `use`, and behavior callbacks such as `th_run` and `th_pain`.

A callback may be invoked immediately or at a later time, depending on the mechanism responsible for invoking it.

## Continuation

The function scheduled to execute subsequently as part of an entity's behavior.

In a QuakeC state function, the second element of the state declaration specifies a continuation.

For example:

```c
void() knight_walk2 = [$walk2, knight_walk3] {ai_walk(2);};
```

The continuation is `knight_walk3()`.

The scheduled continuation is represented by the entity's `think` field, with its execution time specified by `nextthink`.

In this book, continuation refers to this scheduling mechanism rather than the more general programming-language concept of a first-class continuation.

## Default Continuation

The continuation specified by a QuakeC state-function declaration before any additional game logic changes the scheduling of the entity.

For example, the default continuation of `knight_walk14()` is `knight_walk1()`.

A default continuation is not guaranteed to execute. The function body, another function or a subsequent game event may change the scheduled function or its execution time.

## Deferred Execution

The execution of a function at a later time rather than as part of the current sequence of function calls.

In Quake, an entity can schedule a function by assigning a function reference to its `think` field and an execution time to its `nextthink` field.

The engine is responsible for invoking the scheduled function when appropriate.

Deferred execution is an important mechanism through which monster behavior and animation progress over time.

## Engine

The software responsible for executing the game code and providing fundamental services used by the game.

In the original Quake, the engine is implemented primarily in C, while much of the gameplay logic is implemented in QuakeC.

Engine responsibilities include executing QuakeC functions, scheduling entity thinking, simulating physics, performing collision-related operations and providing built-in functions.

## Entity

An object represented within the Quake game world.

Examples include players, monsters, projectiles, doors, triggers and patrol route markers.

Entities contain fields describing their physical properties, appearance, relationships with other entities and associated functions.

A monster is a particular kind of entity configured with properties and functions that implement monster behavior.

## Entity Field

A named property associated with an entity.

Examples include `origin`, `health`, `frame`, `enemy`, `think` and `th_run`.

Entity fields may contain numeric values, vectors, strings, references to other entities or function references.

Much of a monster's runtime state is represented by the values of its entity fields.

## Event Handler

A function responsible for responding to a particular event or condition.

Examples include functions that handle contact with another entity, activation by a trigger, receipt of damage or death.

The Knight's `knight_pain()` and `knight_die()` functions are examples of monster-specific event handlers.

An event handler may change the monster's properties, invoke a state function or replace its scheduled behavior.

## Finite State Machine (FSM)

A conceptual model of a system consisting of a finite collection of states and transitions between those states.

In game AI, states may represent activities such as standing, pursuing an enemy or attacking.

The behavior of Quake's monsters can be understood using a state machine model, although the original implementation does not necessarily contain an explicit state enumeration or a centralized state-dispatch function.

In this book, finite state machines are used as explanatory models where appropriate.

## Game Code

The implementation of the rules, behaviors and interactions specific to the game.

In the original Quake, much of the game code is written in QuakeC.

Monster behavior, weapons, damage processing, items, doors and triggers are examples of functionality implemented in the game code.

The game code makes use of services provided by the engine.

## High-Level Behavior

A recognizable monster activity considered independently of the individual state functions used to implement it.

Examples include standing, walking, running, attacking, pain and death.

A high-level behavior may correspond to an entire behavior sequence containing many state functions.

The high-level behaviors identified in this book are conceptual groupings and need not correspond to explicit state values in the original implementation.

## Immediate Function Call

The invocation of a function as part of the currently executing game code.

For example, a call to `ai_walk(2)` within `knight_walk2()` executes as part of the current invocation of `knight_walk2()`.

An immediate function call is distinct from assigning a function to `think` for subsequent execution.

Invoking another state function immediately may change the animation frame and scheduled continuation of the entity before the calling function has finished.

## Monster-Specific Code

Game code that implements properties, animation sequences or behavior particular to a specific type of monster.

For example, much of the Knight-specific code is contained in `knight.qc`.

Monster-specific code is not necessarily confined to a single source file. Some Knight-specific decisions are implemented in shared files such as `ai.qc` and `fight.qc`.

## Ordinary Function

A QuakeC function defined without the special state-function declaration syntax.

An ordinary function executes the statements in its body without the implicit animation-frame selection and scheduling operations associated with state-function syntax.

It may nevertheless modify those properties explicitly or invoke a state function.

For example, `monster_knight()`, `knight_pain()` and `knight_die()` are ordinary functions.

The term is used in this book to distinguish these functions from state functions.

## QuakeC

The programming language used to implement much of the original Quake game logic.

QuakeC provides mechanisms for operating on entities, invoking functions, accessing engine built-ins and defining animation-associated state functions.

QuakeC source files are compiled into a program executed by the Quake engine.

## Runtime State

The information describing the current condition of a monster during execution of the game.

Examples include its health, position, enemy, movement goal, selected animation frame, scheduled function and timing-related fields.

The runtime state of a Quake monster is distributed across entity fields and other relevant game state.

It is not represented solely by its currently selected animation frame or a single behavioral state variable.

## Scheduled Function

A function designated for subsequent execution by the engine through an entity's thinking mechanism.

The entity's `think` field identifies the function, and `nextthink` specifies the associated execution time.

A scheduled function may be replaced or rescheduled before it is invoked.

When a scheduled function represents the next step in a behavior sequence, it is also referred to in this book as a continuation.

## Shared Game Logic

Game code used by multiple kinds of entities or monsters.

Examples include damage processing, entity initialization, target acquisition and common movement operations.

Shared game logic may contain conditional branches that perform actions specific to particular types of monsters.

## Shared Monster AI

The collection of reusable QuakeC functions implementing operations and decisions common to multiple monsters.

Examples include `ai_stand()`, `ai_walk()`, `ai_run()`, `FindTarget()` and `CheckAttack()`.

Monster-specific code invokes these functions to implement much of its behavior.

Shared monster AI is implemented in the game code and should not be confused with engine built-in functions.

## State

A distinguishable condition of a system used when describing its behavior or execution.

In this book, the term may refer to a conceptual behavioral state or to an executable state associated with a QuakeC state function.

Where the distinction is important, the more specific terms high-level behavior, behavioral state, state function, animation frame or runtime state are preferred.

## State Function

A QuakeC function defined using the special state-function syntax.

For example:

```c
void() knight_stand1 = [$stand1, knight_stand2] {ai_stand();};
```

A state function specifies an animation frame, a default continuation and a function body.

When invoked, it selects the specified frame, establishes a default scheduled continuation and executes the statements in its body.

The body may modify the scheduling established by the state declaration.

State functions are used extensively to coordinate monster animation and game logic.

## State Transition

A change from one state to another.

A transition may occur between individual state functions within a behavior sequence or between high-level behaviors.

For example, progressing from `knight_walk1()` to `knight_walk2()` is a transition within the walking sequence. Changing from walking to running is a transition between high-level behaviors.

Transitions may arise from scheduled continuations, immediate function calls, decisions made by shared game logic or responses to external events.

## Think Function

A function invoked through the entity thinking mechanism.

The function is identified by the entity's `think` field, and its execution is scheduled using the `nextthink` field.

A think function may perform game logic, modify entity fields, invoke other functions or schedule further execution.

State functions frequently serve as think functions, but not every think function is a state function.

## Thinking

The mechanism through which an entity performs scheduled game logic.

Thinking allows entities to execute functions independently at different times during the game.

For monsters, thinking is used extensively to advance animation sequences, perform AI operations and change behavior.

