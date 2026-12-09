---
title: "Glossary"
weight: 190
---

# Glossary

This glossary defines terms used throughout the book to describe how monsters in the original Quake work. Some come from QuakeC and the game code; others are descriptive terms adopted in this book rather than explicit constructs in the implementation.

## Activator

The entity identified as responsible for activating another entity. The global variable `activator` communicates this relationship when game code fires targets and invokes use callbacks. It need not identify the entity whose code directly invokes the callback.

## Animation Frame

An individual pose of a model, selected through an entity's `frame` field. QuakeC can refer to model frames using names established by `$frame` declarations. An animation frame is not an executable function or a monster behavior.

## Animation Sequence

An ordered collection of model animation frames that produces the appearance of movement when displayed in succession. Unlike a behavior sequence, an animation sequence concerns only the visual presentation of an entity.

## Attack Cooldown

A time-based restriction on the eligibility of a monster to perform certain attacks. The `attack_finished` field holds an absolute game-time value, which can be set by `SUB_AttackFinished()`. Not every attack-selection function or branch checks this field.

## Attack State

A value stored in a monster's `attack_state` field that influences shared attack and movement decisions. `AS_MELEE` and `AS_MISSILE` identify pending attacks, while `AS_SLIDING` and `AS_STRAIGHT` select movement modes when no attack is selected. The attack state does not represent the monster's complete behavioral state.

## Attacker

The entity credited with causing damage, supplied through the `attacker` argument of `T_Damage()`. It may differ from the inflictor, such as when a monster launches a projectile. The attacker may become the damaged monster's enemy.

## Behavior

A recognizable activity or response performed by a monster, such as standing, walking, hunting, attacking, or reacting to damage. A high-level behavior generally encompasses multiple state functions and need not correspond to an explicit state value in the implementation.

## Behavior Callback

A function reference stored in an entity field that allows shared game logic to initiate a monster-specific behavior. Examples include `th_stand`, `th_walk`, `th_run`, `th_melee`, `th_missile`, `th_pain`, and `th_die`. Registering a callback does not make its behavior active.

## Behavior Entry Point

A function through which a behavior can be initiated, such as `knight_run1()` for the Knight's running sequence. An entry point may be called immediately, scheduled, or referenced by a behavior callback. It may also select between alternative behavior sequences.

## Behavior Sequence

A collection of related state functions that implements a monster activity by coordinating animation frames, game logic, and scheduled continuations. A sequence may repeat, transfer control to another behavior, or repeatedly execute its final state function.

## Bounding Box

An axis-aligned rectangular volume defined by an entity's `mins` and `maxs` fields relative to its `origin`. It can be established using `setsize()` and participates in movement and collision operations. It need not match the visible dimensions of the model.

## Built-In Function

A function exposed to QuakeC but implemented by the engine. Built-ins have numbered declarations in the QuakeC source and provide services such as movement, collision queries, entity management, and sound playback. Examples include `walkmove()`, `movetogoal()`, `traceline()`, and `ChangeYaw()`.

## Callback

A function made available to another part of the program for invocation when appropriate. QuakeC commonly stores callbacks in function-valued entity fields, including `think`, `touch`, `use`, and the monster behavior callbacks. Callbacks may be invoked by the engine or by game code, immediately or through scheduled thinking.

## Candidate Entity

An entity being considered during target acquisition. In `FindTarget()`, the local variable `client` holds the candidate, which may be a player or another monster and need not be the entity that ultimately becomes the enemy.

## Classname

A string stored in an entity's `classname` field that identifies its kind. During map loading, the engine uses it to locate the corresponding spawn function. Assigning a classname does not itself configure an entity or invoke a spawn function.

## Continuation

The function scheduled to execute next as part of an entity's behavior. It is stored in `think`, with its execution time specified by `nextthink`. A continuation may be replaced before it executes. See also [**Default Continuation**](#default-continuation).

## Corpse

A dead monster entity remaining in the game world after a normal death sequence. A corpse need not be a separate entity or have stopped scheduled thinking: the Knight's final death state functions repeatedly schedule themselves.

## Damage Attempt

An execution of game logic that checks whether damage should be inflicted on an entity, such as a call to `ai_melee()`. An attack sequence can contain multiple damage attempts, not all of which necessarily invoke `T_Damage()` or reduce the recipient's health.

## Death Callback

The behavior callback stored in `th_die`, invoked by `Killed()` during ordinary monster death processing. It may select a normal death sequence, produce gibs, or otherwise modify the entity.

## Default Continuation

The continuation established by a state-function declaration before its body executes. It is not guaranteed to execute: the body, another function, or a game event may replace the scheduled function or change its execution time.

## Deferred Execution

Executing a function at a later time rather than as part of the current sequence of function calls. An entity schedules execution through `think` and `nextthink`, and the engine invokes the scheduled function when appropriate. See also [**Immediate Function Call**](#immediate-function-call) and [**Think Function**](#think-function).

## Deferred Initialization

Completing entity initialization through scheduled execution. Ordinary monster initialization is organized into two phases: for example, `monster_knight()` configures the Knight and calls `walkmonster_start()`, which schedules `walkmonster_start_go()` to complete initialization later.

## Enemy

The opponent currently identified by a monster's `enemy` field. An enemy need not be visible and is distinct from the monster's movement goal and movement target. A previous enemy may be retained in `oldenemy` and restored under appropriate conditions.

## Engine

The software, written primarily in C in the original Quake, that executes the game code and provides services such as scheduled thinking, physics, collision detection, and built-in functions.

## Entity

An object represented in the game world, such as a monster, player, projectile, or trigger. Its entity fields describe its properties, relationships, and associated functions. The corresponding server-side engine representation is an edict (`edict_t`).

## Entity Context

The entities represented by context-dependent global variables such as `self` and `other` during execution of QuakeC code. Changing these references changes which entities subsequent operations act on. For example, during a patrol point's touch callback, `self` initially identifies the patrol point and `other` the contacting entity.

## Entity Field

A named property associated with an entity, such as `origin`, `health`, `enemy`, or `think`. Fields can hold numbers, vectors, strings, entity references, or function references. Much of a monster's runtime state is stored in its fields.

## Entity Flag

A property represented by an individual bit in an entity's `flags` field. Multiple flags can be set simultaneously, such as `FL_MONSTER` and `FL_ONGROUND`. Flags allow game code and the engine to identify entity properties and conditions.

## Entity Reference

A value of type `entity` identifying an entity in the game world. Fields such as `enemy`, `goalentity`, and `movetarget` hold entity references, unlike the string-valued fields `target` and `targetname`.

## Event Handler

A function that responds to an event such as contact, activation, damage, or death. Event-driven execution can occur independently of scheduled thinking or during an operation initiated by a think function, potentially replacing a monster's continuation.

## Finite State Machine (FSM)

A model of behavior in terms of a finite set of states and transitions. Quake monster behavior can be described using this model, but the conceptual states in such a diagram need not correspond to an explicit state enumeration or centralized dispatcher in the code.

## Forward Cone

The geometric region of directions that satisfy the monster's directional test in `infront()`. The function compares the dot product of the forward vector (`v_forward`) and the normalized direction toward another entity with a threshold of 0.3. This cone is not the monster's complete detection region.

## Game Code

The implementation of game-specific rules and interactions, including monster behavior, weapons, damage processing, and triggers. In Quake, much of this code is written in QuakeC and uses services provided by the engine.

## Gibbing

A death behavior in which an entity is visually represented by separated body parts (gibs) instead of an ordinary death animation. `ThrowGib()` creates a separate gib entity, whereas `ThrowHead()` reuses the original entity to represent the head. The conditions for gibbing depend on the death callback.

## Goal-Directed Movement

Movement attempted with respect to a monster's current movement goal through operations such as `movetogoal()`. The engine can examine alternative movement directions locally without constructing a complete route. Movement need not follow a straight line toward the goal or succeed.

## Hitscan

An attack that determines collisions through immediate spatial queries rather than simulating projectile movement. For example, `FireBullets()` uses line traces to determine the entities and surfaces hit by shotgun pellets.

## Hostility Deadline

An absolute game-time value stored in `show_hostile`. In `FindTarget()`, a candidate whose deadline has not passed can satisfy the near-range direction and hostility test without being in front of the detecting monster. The field does not necessarily indicate that the candidate is currently attacking.

## Hunting

The high-level behavior of pursuing an established enemy. `HuntTarget()` prepares a monster to hunt by assigning its movement goal, establishing its desired yaw, and scheduling its running behavior callback. Hunting includes movement and decision-making, not just running animation.

## Immediate Function Call

A function invocation that executes as part of the current call sequence rather than being scheduled for later. Calling a state function immediately can replace an entity's animation frame and continuation before the calling function finishes.

## Inflictor

The entity directly responsible for delivering damage, supplied through the `inflictor` argument of `T_Damage()`. It may be the attacker itself or a separate entity, such as a projectile.

## Line-of-Sight Visibility

Visibility established through a spatial query between two positions. The shared `visible()` function uses a line trace between the entities' viewing positions and examines the reported contents flags. Visibility is independent of facing direction and does not necessarily imply an unobstructed attack path.

## Line Trace

A collision-related query along a line segment, performed using `traceline()`. Results include the hit entity (`trace_ent`), the fraction of the trace completed (`trace_fraction`), and contents flags (`trace_inopen` and `trace_inwater`). An ordinary unobstructed trace has a fraction of 1.

## Melee Reach

The distance within which an enemy may be eligible to receive damage from a melee attack. For example, `ai_melee()` checks a distance of 60 game-world units between entity origins. Melee reach is distinct from the melee range category and the visible reach of an animated weapon.

## Monster Infighting

Combat between monsters arising when damage processing assigns an attacking monster as the enemy of a damaged monster. The damaged monster may then use its ordinary hunting and attack behaviors against the new enemy. Not every instance of damage between monsters causes infighting.

## Monster-Specific Code

Game code that implements properties, animation sequences, or behaviors particular to a monster type. It is commonly located in individual monster files such as `knight.qc`, but can also appear in shared functions.

## Movement Goal

The entity toward which a monster is attempting to move, represented by `goalentity`. It may identify a patrol point or an enemy.

## Movement Step

An individual attempt to move an entity by a specified displacement. The engine function `SV_movestep()` performs monster movement with collision and floor-related checks. A movement step may fail or its positional change may subsequently be undone.

## Movement Target

The current destination along a monster's movement route, represented by `movetarget`. It may identify a `path_corner` entity and can differ from the movement goal when a monster is pursuing an enemy.

## Movement Type

The value in an entity's `movetype` field that determines how the engine treats its movement and physics. Examples include `MOVETYPE_STEP` for ordinary walking monsters and `MOVETYPE_FLYMISSILE` for flying projectiles. Movement type is not a high-level behavior.

## Ordinary Function

A QuakeC function defined without the special state-function syntax. It does not implicitly select an animation frame or schedule a continuation, although its body may perform these operations explicitly or invoke a state function.

## Owner

An entity associated with another entity through its `owner` field. For example, an Ogre's grenade refers to the Ogre that created it. The relationship can be used for collision filtering and identifying the attacker responsible for projectile damage.

## Pain Callback

The behavior callback stored in `th_pain`, invoked when applicable by `T_Damage()` after nonfatal damage. The callback may initiate a pain sequence or return without doing so.

## Pain Deadline

An absolute game-time value stored in `pain_finished` that applicable pain handlers use to limit pain responses. It does not necessarily correspond to the end of a pain animation sequence.

## Patrol Route

A predefined sequence of destinations that a monster may follow while walking. The destinations (patrol points) are ordinarily `path_corner` trigger entities connected using `target` and `targetname`. Contact with a patrol point can select the next movement target. The route specifies destinations, not an exact movement trajectory.

## Pause Deadline

An absolute game-time value stored in `pausetime`. When `ai_stand()` does not acquire an enemy and the current time exceeds this value, it invokes the walking behavior callback. A distant deadline can keep a monster standing indefinitely under ordinary gameplay conditions.

## Potentially Visible Set (PVS)

Precomputed map visibility information identifying regions potentially visible from a particular region. The `checkclient()` built-in uses a cached PVS when selecting whether to return a player candidate. Potential visibility does not guarantee line-of-sight visibility.

## Precaching

Making resources such as models and sounds available to the engine in advance of use through functions such as `precache_model()` and `precache_sound()`. Precaching is distinct from assigning a model or playing a sound.

## Projectile

An entity that moves through the game world as part of an attack, independently of the entity that launched it. Unlike a hitscan attack, a projectile has its own movement and may have touch callbacks and scheduled thinking.

## QuakeC

The programming language used to implement much of the original Quake game logic. QuakeC source files are compiled into `progs.dat`, which is executed by the engine's virtual machine (VM).

## Radius Damage

Damage determined by the spatial relationship between an inflictor and nearby entities. `T_RadiusDamage()` calculates distance-dependent damage, checks whether damage can reach each entity, and invokes `T_Damage()` for eligible recipients.

## Range Category

A classification returned by `range()` based on the distance between two entities' viewing positions: `RANGE_MELEE`, `RANGE_NEAR`, `RANGE_MID`, or `RANGE_FAR`. A range category does not necessarily establish whether an attack can reach an enemy.

## Refire

Repetition of an attack sequence without returning to ordinary attack selection. `SUB_CheckRefire()` can replace the scheduled continuation with an attack entry point without changing the scheduled think time or invoking the entry point immediately.

## Requested Movement Distance

The distance in game-world units supplied to a movement operation, such as the argument passed from a walking state function to `ai_walk()`. It specifies a movement request, not a rate, and need not equal the actual displacement of the entity.

## Runtime State

The information describing a monster's current condition during execution, including its position, health, enemy, animation frame, scheduled function, and timing fields. Runtime state is distributed across entity fields and other game state rather than being represented by a single behavioral state value.

## Shared Game Logic

QuakeC code used by multiple types of entities, including initialization, damage processing, and target activation. Shared game logic may contain monster-specific branches. See also [**Shared Monster AI**](#shared-monster-ai).

## Shared Monster AI

Reusable QuakeC functions that implement common monster operations and decisions, including `ai_stand()`, `ai_walk()`, `ai_run()`, `FindTarget()`, and `CheckAttack()`. These functions are game code, not engine built-ins.

## Shared Sight Signal

Information shared through the globals `sight_entity` and `sight_entity_time`. `FoundTarget()` can establish an alerted monster as the sight entity, allowing other monsters to consider it during target acquisition. A new signal replaces the previous one. This mechanism is independent of the monster's audible sight sound.

## Solidity

The property stored in an entity's `solid` field that describes its participation in collision-related interactions. Examples include `SOLID_SLIDEBOX`, `SOLID_TRIGGER`, and `SOLID_NOT`. Solidity is distinct from bounding box and movement type.

## Spawn Function

A function that initializes a particular kind of entity, such as `monster_knight()`. The engine uses a map entity's classname to locate its spawn function. The function configures the entity and may schedule further initialization; it need not allocate the entity itself.

## State Function

A QuakeC function defined using the special state-function syntax. For example, the following declaration selects an animation frame, establishes a default continuation, and executes its body when invoked:

```c
void() knight_stand1 = [$stand1, knight_stand2] {ai_stand();};
```

The body or subsequent game events may modify the scheduling established by the declaration. State functions coordinate monster animation and game logic.

## State Transition

A change between state functions or between high-level behaviors in a conceptual description of monster execution. Transitions may result from scheduled continuations, immediate function calls, or responses to events.

## Strafing

Movement sideways relative to a facing or desired facing direction. In `ai_run_slide()`, a monster attempts to turn toward its enemy and requests movement perpendicular to the enemy yaw using `walkmove()`.

## Target

The string-valued `target` field used to identify one or more entities by matching their `targetname` fields. It is not an entity reference and should not be confused with `enemy`, `goalentity`, or `movetarget`.

## Target Acquisition

The process of identifying and assigning an entity as a monster's enemy. `FindTarget()` evaluates a candidate and may acquire it directly or, for a suitable non-player candidate, acquire its player enemy indirectly. Other game mechanisms can also assign an enemy.

## Target Name

The string stored in `targetname` by which other entities can identify an entity through their `target` fields. Multiple entities may share a target name.

## Think Function

A function designated for scheduled execution through an entity's `think` field. Its execution time is held in `nextthink`. The engine invokes it through the entity thinking mechanism, and it may schedule further execution. Not every think function is a state function.

## Touch Callback

A function stored in an entity's `touch` field and invoked by the engine in response to contact. It may modify entity fields, invoke behavior callbacks, or replace a scheduled continuation.

## Trigger

An entity configured with `SOLID_TRIGGER` to detect contact without acting as an ordinary solid obstruction. The engine can invoke its touch callback when another entity contacts its trigger volume. Patrol points are examples of triggers.

## Use Callback

A function stored in an entity's `use` field and invoked by game code to respond to activation, for example through `SUB_UseTargets()`. Ordinary monsters register `monster_use()` during shared startup.

## Velocity

The rate and direction of an entity's movement, stored in `velocity` as world units per second. The engine uses it during applicable physics processing. Angular velocity (`avelocity`) instead specifies rates of orientation change in degrees per second. Both differ from a requested movement distance for a monster movement step.

## View Offset

A vector stored in `view_ofs` that specifies a viewing position relative to an entity's origin. Shared monster AI calculates viewing positions by adding this offset to `origin` for range and visibility tests. The resulting position need not coincide with the model's visible eyes.

## Yaw

The horizontal orientation or direction expressed as an angle in degrees. Monster movement and combat distinguish three values:

- Current yaw (`angles_y`): the monster's actual horizontal orientation.
- Desired yaw (`ideal_yaw`): the orientation toward which the monster is intended to turn.
- Enemy yaw (`enemy_yaw`): the shared global containing the direction from the monster toward its enemy, calculated by `ai_run()`.

These values need not agree with one another or with the actual direction of movement.

## Yaw Speed

The maximum magnitude of horizontal rotation applied by an individual turning operation, stored in `yaw_speed`. `ChangeYaw()` uses this value to adjust current yaw toward desired yaw. It is expressed in degrees per turning operation, not necessarily degrees per second.
