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

## Activator

An entity identified as being responsible for the activation of another entity.

The global variable `activator` is used by shared game logic to communicate this relationship when firing targets and invoking use callbacks.

For example, `monster_use()` may assign the activator as the monster's enemy.

The activator need not be the entity whose code directly invokes the use callback.

## Bounding Box

An axis-aligned rectangular volume associated with an entity, defined by minimum and maximum extents relative to its origin.

In QuakeC, an entity's bounding box can be established using the `setsize()` built-in function. Its extents are represented by the `mins` and `maxs` entity fields.

Bounding boxes participate in movement and collision-related operations.

An entity's bounding box need not correspond exactly to the visible dimensions of its model.

## Deferred Initialization

The performance of additional entity initialization through deferred execution.

For example, `walkmonster_start()` schedules `walkmonster_start_go()` to complete the initialization of a walking monster.

Deferred initialization allows some initialization operations to occur after other entities have been created and initialized.

## Entity Flag

A property represented by an individual bit within an entity's `flags` field.

Examples include `FL_MONSTER`, `FL_ONGROUND`, `FL_FLY` and `FL_SWIM`.

Multiple entity flags can be represented simultaneously within the same field.

Entity flags allow the engine and game code to identify properties and conditions of entities without necessarily examining their classnames.

## Movement Goal

The entity toward which a monster is currently attempting to move.

The movement goal is represented by the monster's `goalentity` field.

For a monster following a predefined route, the movement goal may be its current movement target. For a monster pursuing an enemy, the movement goal may instead be the enemy.

## Movement Target

An entity representing a destination along a monster's movement route.

A monster's current movement target is represented by its `movetarget` field.

For example, a movement target may refer to a `path_corner` entity.

A movement target is distinct from an enemy and may differ from the entity identified by `goalentity`.

## Precaching

The process of making resources such as models and sounds available to the engine in advance of their use.

In QuakeC, precaching is performed using built-in functions such as `precache_model()` and `precache_sound()`.

Precaching a resource is distinct from assigning a model to an entity or playing a sound.

## Spawn Function

An ordinary function responsible for initializing a particular type of entity.

When loading a map, the engine uses an entity's classname to identify the corresponding spawn function.

For example, `monster_knight()` is the Knight's spawn function.

A spawn function may establish entity properties, register callbacks, precache resources, remove the entity or schedule further initialization.

A spawn function need not allocate an entity itself.

## Think-Time Offset

An additional interval applied to an entity's scheduled think time.

For example, the initialization functions for walking monsters add random offsets to the entity's `nextthink` field in an attempt to distribute thinking across engine frames.

A think-time offset changes the scheduled time of a function without necessarily changing the scheduled function.

Think-time offset is a descriptive term adopted in this book rather than an explicit abstraction in QuakeC.

## Two-Phase Initialization

An organization of entity initialization in which an initial configuration operation is followed by a separate initialization operation.

For example, `monster_knight()` configures the entity as a Knight and invokes `walkmonster_start()`, which schedules further initialization through `walkmonster_start_go()`.

The second phase is performed through deferred execution.

Two-phase initialization is a descriptive term adopted in this book rather than an explicit initialization mechanism provided by QuakeC.

## Use Callback

A callback registered in an entity's `use` field that allows the entity to respond to activation by another entity.

Use callbacks are commonly invoked by shared game logic such as `SUB_UseTargets()`.

For walking monsters, the function `walkmonster_start_go()` registers `monster_use()` as the use callback.

A use callback may modify the entity's runtime state, invoke other functions or replace its scheduled function.

## View Offset

A vector specifying a viewing position relative to an entity's origin.

An entity's view offset is represented by its `view_ofs` field.

Shared monster AI uses the sum of an entity's origin and view offset when performing operations such as range calculations and visibility checks.

The viewing position established by the view offset need not correspond exactly to the position of the eyes represented in an entity's model.

## Pause Deadline

A point in game time after which a monster's standing logic may initiate its walking behavior.

The pause deadline is represented by the monster's `pausetime` field.

The function `ai_stand()` compares the current value of `time` against `self.pausetime`. If the current time is greater than the pause deadline, and no enemy has been acquired, the function invokes the registered walking behavior callback.

A pause deadline represents an absolute game-time value rather than a duration or countdown.

A sufficiently distant pause deadline can be used to keep a monster standing indefinitely under ordinary gameplay conditions.

Pause deadline is a descriptive term adopted in this book rather than an explicit abstraction in QuakeC.

## Actual Displacement

The change in an entity's position resulting from movement through the game world.

Actual displacement can be determined from the difference between an entity's origin before and after a movement operation.

The actual displacement resulting from a movement operation need not correspond to its requested movement distance. Movement may be obstructed, redirected, or otherwise affected by the engine and game logic.

## Desired Yaw

The intended horizontal orientation of an entity.

For monsters, the desired yaw is represented by the `ideal_yaw` entity field.

The desired yaw may differ from the monster's current yaw, represented by `angles_y`.

Assigning a desired yaw does not itself turn the monster. Subsequent operations may use the desired yaw when changing the monster's orientation or attempting movement.

## Entity Context

The entity or entities represented by context-dependent global variables during the execution of QuakeC code.

For example, `self` identifies the entity on which a function generally operates, while `other` may identify another entity participating in an interaction.

When the engine invokes the touch callback of a patrol point, `self` initially represents the patrol point and `other` represents the contacting entity.

Changing the entity context changes which entities subsequent operations refer to without necessarily modifying the entities themselves.

Entity context is a descriptive term adopted in this book.

## Entity Reference

A value identifying an entity in the game world.

In QuakeC, values of type `entity` can be stored in variables and entity fields.

For example, a monster's `enemy`, `movetarget`, and `goalentity` fields contain entity references.

An entity reference is distinct from a string used to identify an entity by name.

The `find()` built-in function can be used to resolve a name into an entity reference.

## Event-Driven Execution

The execution of a function in response to an event rather than as the result of reaching a scheduled think time.

For example, the engine may invoke an entity's touch callback when another entity contacts its trigger volume.

Event-driven execution may occur during an operation initiated by a monster's think function.

An event handler may modify entity fields, invoke behavior callbacks, or replace an already scheduled continuation.

Event-driven execution is a descriptive term used in this book to distinguish event-initiated execution from scheduled thinking.

## Goal-Directed Movement

Movement attempted with respect to an entity representing a current movement goal.

For Quake monsters, the movement goal is represented by the `goalentity` field.

The `movetogoal()` built-in function provides an interface through which game code can request goal-directed movement.

Goal-directed movement does not necessarily follow a straight line toward the movement goal, nor does it guarantee that movement succeeds.

## Patrol Point

An entity representing a destination along a patrol route.

In Quake, ordinary patrol points are implemented using `path_corner` entities.

A patrol point can identify a subsequent destination through its `target` field and can be identified by other entities through its `targetname` field.

A patrol point is configured as a trigger. Contact with the appropriate monster can cause the monster to select its next movement target.

Patrol point is a descriptive term adopted in this book.

## Patrol Route

A predefined sequence of destinations that a monster may follow while performing its walking behavior.

In Quake, patrol routes can be specified through named relationships between entities, ordinarily involving `path_corner` entities and their `target` and `targetname` fields.

A patrol route may be arranged to terminate at a destination or repeat through a circular arrangement of entity relationships.

A patrol route specifies destinations rather than an exact movement trajectory.

Patrol route is a descriptive term adopted in this book rather than an explicit data structure in the original implementation.

## Requested Movement Distance

A distance supplied to a function responsible for attempting movement of an entity.

For example, a Knight's walking state function supplies a requested movement distance to `ai_walk()`, which may pass the distance to the `movetogoal()` built-in function.

The requested movement distance is expressed in game-world units and is associated with a particular movement request rather than necessarily representing a movement rate.

The requested movement distance does not necessarily correspond to the actual displacement of the entity.

## Target

A string-valued entity field used to identify another entity or a collection of entities by name.

In QuakeC, the `target` field is commonly used in conjunction with the `targetname` field.

For example, a patrol point's `target` field can identify the next destination along a patrol route.

The `target` field is not an entity reference and should not be confused with the `enemy`, `movetarget`, or `goalentity` fields.

The meaning and use of the field depend on the game logic interpreting it.

## Target Name

A name associated with an entity through its `targetname` field.

Other entities may refer to this name using their `target` fields.

Shared game logic can use the `find()` built-in function to locate an entity whose `targetname` matches a supplied string.

A target name need not uniquely identify an entity. Some game mechanisms intentionally allow multiple entities to share the same target name.

## Touch Callback

A callback registered in an entity's `touch` field that allows the entity to respond to contact with another entity.

For example, `path_corner` entities register `t_movetarget()` as their touch callback.

When the engine invokes a trigger's touch callback, `self` initially represents the trigger and `other` represents the contacting entity.

A touch callback may modify entity fields, invoke behavior callbacks, or replace a monster's scheduled continuation.

## Trigger

An entity configured to respond to contact with another entity without acting as an ordinary solid obstruction.

In Quake, an entity with its `solid` field set to `SOLID_TRIGGER` can act as a trigger.

The engine can invoke the entity's registered touch callback when contact is detected.

Patrol points are examples of triggers used to implement monster behavior.

## Trigger Volume

A spatial region associated with a trigger that participates in the engine's contact detection operations.

A patrol point establishes its nominal trigger volume using the `setsize()` built-in function.

The engine uses absolute bounding box extents when determining contact with triggers. These extents may differ slightly from the nominal bounds established by the game code.

An entity need not reach the origin of a trigger before its touch callback is invoked.


## Candidate Entity

An entity being considered by a monster during an attempt to acquire an enemy.

In `FindTarget()`, the candidate entity is represented by the local variable `client`. It may represent a player or another monster and need not be the entity that ultimately becomes the monster's enemy.

Candidate entity is a descriptive term adopted in this book.

## Enemy

An entity identified by a monster as an opponent.

A monster's current enemy is represented by its `enemy` entity field. An enemy need not currently be visible to the monster, and is distinct from the monster's movement goal and movement target.

## Target Acquisition

The process of identifying and assigning an entity as a monster's enemy.

The shared monster AI function `FindTarget()` performs target acquisition through candidate selection, eligibility tests, spatial tests and enemy resolution. Other game mechanisms can also assign an enemy.

## Viewing Position

A position in the game world calculated by adding an entity's view offset to its origin.

Shared monster AI uses viewing positions in range calculations and line-of-sight visibility tests. A viewing position need not coincide with the eyes represented in an entity's model.

## Range Category

A classification of the distance between two entities into one of several predefined intervals.

The function `range()` returns `RANGE_MELEE`, `RANGE_NEAR`, `RANGE_MID` or `RANGE_FAR` according to the distance between the entities' viewing positions. A range category does not necessarily establish whether an attack can reach an enemy.

## Line Trace

A collision-related query performed along a line segment between two positions in the game world.

In QuakeC, a line trace can be performed using the `traceline()` built-in function. Results are made available through shared global variables, including `trace_fraction`, `trace_ent`, `trace_inopen` and `trace_inwater`.

The entities considered during a line trace depend on the supplied arguments and the engine's collision rules.

## Trace Fraction

A value representing the fraction of a requested trace completed before an obstruction is encountered.

The result is exposed in QuakeC through the `trace_fraction` global variable. For an ordinary unobstructed line trace between valid positions, the trace fraction is 1.

## Line-of-Sight Visibility

Visibility determined through a spatial query between two positions in the game world.

The shared monster AI function `visible()` tests line-of-sight visibility between two entities' viewing positions using a line trace and its reported contents flags.

Line-of-sight visibility is independent of the monster's current orientation and does not necessarily imply an unobstructed attack path.

## Potentially Visible Set (PVS)

Precomputed information identifying spatial regions of a map that are potentially visible from a particular region.

The `checkclient()` built-in function uses a cached potentially visible set when deciding whether its current player candidate should be returned to the calling monster.

Potential visibility does not guarantee unobstructed line-of-sight visibility between individual entities.

## Forward Vector

A unit vector representing the forward direction associated with an orientation.

The `makevectors()` built-in function calculates a forward vector and stores it in the shared global variable `v_forward`. Shared monster AI uses this vector when determining whether another entity is in front of a monster.

## Forward Cone

A geometric region containing directions sufficiently close to an entity's forward direction.

The function `infront()` tests whether the dot product of the monster's forward vector and the normalized direction from its origin to another entity's origin is greater than 0.3. For nonzero displacement vectors, this corresponds to a cone with a half-angle of approximately 72.54 degrees.

The forward cone is not a complete representation of the monster's effective detection region. Forward cone is a descriptive term adopted in this book.

## Hostility Deadline

A point in game time used by shared monster AI to determine whether an entity exhibits recent hostility for the purposes of target acquisition.

The hostility deadline is represented by the `show_hostile` entity field. In `FindTarget()`, a candidate whose deadline is greater than or equal to the current game time can pass the near-range direction and hostility test without being in front of the detecting monster.

A hostility deadline is distinct from an enemy relationship and does not necessarily indicate that an entity is currently attacking. Hostility deadline is a descriptive term adopted in this book.

## Sight Entity

An entity identified by the shared `sight_entity` global variable.

The associated `sight_entity_time` global records when the sight entity was established. Under appropriate conditions, `FindTarget()` considers the sight entity as a candidate instead of obtaining a player candidate through `checkclient()`.

The sight entity can allow a monster to acquire a player indirectly through another monster.

## Direct Enemy Acquisition

Target acquisition in which the candidate entity itself becomes the monster's enemy.

For example, a Knight can directly acquire a player supplied by `checkclient()`.

Direct enemy acquisition is a descriptive term adopted in this book.

## Indirect Enemy Acquisition

Target acquisition in which the monster obtains its enemy from an entity reference associated with the candidate entity.

In `FindTarget()`, a non-player candidate can be resolved to a player through the candidate's `enemy` entity field. The function does not repeat its spatial and eligibility tests against the player who ultimately becomes the enemy.

Indirect enemy acquisition is a descriptive term adopted in this book.

## Attack Cooldown

A time-based restriction on the eligibility of a monster to perform certain attacks.

The attack cooldown is represented by the `attack_finished` entity field, which contains an absolute game-time value. Applicable attack-selection logic compares the current game time with this value.

The shared function `SUB_AttackFinished()` can establish an attack cooldown by assigning a future time to `attack_finished`.

An attack cooldown does not necessarily restrict every attack available to a monster. Its effect depends on the attack-selection logic that examines the field.

For example, the generic `CheckAttack()` function evaluates its melee attack branch before examining `attack_finished`.

## Hunting

The high-level behavior of pursuing an established enemy.

The shared monster AI function `HuntTarget()` prepares a monster to hunt by establishing its enemy as its movement goal, calculating its desired yaw, and scheduling its registered running behavior callback.

Hunting encompasses more than the visual presentation of the running animation sequence. It includes the movement and decision-making operations associated with pursuing an enemy.

Hunting is not represented by a single explicit behavioral state value in the original implementation.

## Shared Sight Signal

Information shared between monsters that allows a recently alerted entity to be considered during target acquisition.

The shared sight signal consists of the `sight_entity` and `sight_entity_time` global variables, which identify the sight entity and the time at which it was established.

When `FoundTarget()` processes the acquisition of a player as an enemy, it establishes the acquiring monster as the sight entity and records the current game time.

Other monsters may subsequently examine the sight entity through `FindTarget()`, potentially acquiring the player through indirect enemy acquisition.

The shared sight signal is not a collection or queue of alerts. Establishing a new sight entity replaces the previous shared signal.

The mechanism is independent of sound playback.

Shared sight signal is a descriptive term adopted in this book rather than an explicit abstraction in the original implementation.

## Sight Sound

A monster-specific sound associated with the acquisition of an enemy.

The shared monster AI function `SightSound()` selects a sound according to the monster's classname and requests playback through the `sound()` built-in function.

For example, the Knight's sight sound is the resource `knight/ksight.wav`.

A sight sound provides audible feedback associated with enemy acquisition. Its playback is distinct from the shared sight signal used to influence target acquisition by other monsters.

## Current Yaw

The current horizontal orientation of an entity, expressed as an angle in degrees.

For monsters, the current yaw is represented by the `angles_y` component of the entity's `angles` field. It may differ from the desired yaw and from the direction toward the monster's enemy.

## Yaw Speed

A value that limits the magnitude of horizontal rotation performed by an individual turning operation.

For monsters, yaw speed is represented by the `yaw_speed` entity field. The `ChangeYaw()` built-in function uses this value when adjusting the monster's current yaw toward its desired yaw.

Yaw speed is expressed in degrees per turning operation, rather than necessarily representing a rotation rate in degrees per second.

## Enemy Yaw

The horizontal direction from a monster's origin toward its enemy's origin.

The shared monster AI function `ai_run()` calculates this direction using the `vectoyaw()` built-in function and stores the result in the shared global variable `enemy_yaw`.

Enemy yaw may differ from both the monster's current yaw and its desired yaw.

## Previous Enemy

An entity retained as a previous opponent of a monster.

A previous enemy is represented by the monster's `oldenemy` entity field. Under appropriate conditions, the damage-processing logic can retain a monster's current player enemy before assigning a different enemy.

The shared monster AI function `ai_run()` can restore a living previous enemy when the current enemy dies.

## Search Deadline

A point in game time used by the shared running logic to determine when additional target-acquisition attempts become eligible in cooperative games.

The search deadline is represented by the monster's `search_time` entity field. When `ai_run()` determines that the current enemy is visible, it establishes a search deadline five seconds in the future.

Expiration of the search deadline does not itself cause the monster to abandon its current enemy. Search deadline is a descriptive term adopted in this book.

## Movement Direction

The direction associated with an attempted or actual movement of an entity through the game world.

In the engine's goal-directed movement implementation, a proposed movement direction may be represented as a yaw angle supplied to `SV_StepDirection()`.

A movement direction need not correspond exactly to the entity's current yaw or the direction toward its movement goal.

## Movement Step

An individual attempt to move an entity by a specified displacement through the game world.

The engine function `SV_movestep()` implements movement steps for monsters, including collision-related checks and adjustments for suitable floor positions.

A movement step may fail, resulting in no change to the entity's position. A successful movement step may also be followed by restoration of the original position, as in the orientation check in `SV_StepDirection()`.

A movement step is distinct from an animation frame or state function.

## Floor Support

The physical support provided by surfaces beneath an entity.

The engine function `SV_CheckBottom()` examines the support beneath a monster's bounding box. Floor-support checks help determine whether a proposed position is suitable for ordinary grounded movement.

## Local Directional Search

The examination of candidate movement directions in the vicinity of a moving entity in an attempt to identify a suitable direction of movement.

The engine function `SV_NewChaseDir()` performs local directional search using the previous desired yaw, the relative position of the movement goal, candidate directions, randomness and movement attempts.

Local directional search does not construct a complete route to the movement goal. Local directional search is a descriptive term adopted in this book rather than an explicit abstraction named in the original implementation.

## Right Vector

A unit vector representing the rightward direction associated with an entity's orientation.

The `makevectors()` built-in function calculates a right vector and stores it in the shared global variable `v_right`.

For example, `ai_charge_side()` uses the right vector to calculate a position offset to one side of a monster's enemy.

The right vector represents a direction rather than a position.

## Melee Reach

The distance within which an enemy may be eligible to receive damage from a melee attack.

The shared monster AI functions `ai_melee()` and `ai_melee_side()` require the distance between the monster's origin and its enemy's origin to be no greater than 60 game-world units.

Melee reach is distinct from a range category and need not correspond to the visible reach of an animated weapon.

Different melee attack implementations may use different distance thresholds and additional conditions.

Melee reach is a descriptive term adopted in this book rather than an explicit abstraction in the original implementation.

## Damage Attempt

An invocation of game logic that examines whether damage should be inflicted on an entity and, when applicable, invokes the shared damage-processing logic.

For example, each invocation of `ai_melee()` during the Knight's standing attack represents a separate damage attempt.

A behavior sequence may contain multiple damage attempts.

A damage attempt does not necessarily result in a call to `T_Damage()` or a reduction in the recipient's health.

Damage attempt is a descriptive term adopted in this book rather than an explicit abstraction in the original implementation.


## Attacker

An entity credited with causing damage to another entity.

In shared damage-processing logic, the attacker is supplied through the `attacker` argument of `T_Damage()`. The attacker need not be the entity directly delivering the damage. For example, the attacker associated with a projectile is typically the entity that launched it.

The attacker may become the enemy of a monster receiving damage.

## Inflictor

The entity directly responsible for delivering damage to another entity.

In shared damage-processing logic, the inflictor is supplied through the `inflictor` argument of `T_Damage()`. It may refer to the attacker itself or to a separate entity, such as a projectile or an environmental damage source.

## Pain Callback

A behavior callback registered in an entity's `th_pain` field.

The shared damage-processing function `T_Damage()` invokes the registered pain callback, when present, after applying damage that does not kill the entity and processing any applicable change of enemy.

A pain callback may return without initiating a pain behavior sequence. For example, `knight_pain()` checks the monster's pain deadline before playing a pain sound and selecting a pain sequence.

## Pain Deadline

An absolute game-time value used by applicable monster-specific pain handling to determine whether another pain response is permitted.

The pain deadline is represented by the `pain_finished` entity field. The Knight's pain callback returns without initiating a pain sequence if this value is greater than the current game time.

A pain deadline need not correspond to the scheduled completion of a pain sequence. Shared or monster-specific game logic may modify it independently of animation and thinking.

Pain deadline is a descriptive term adopted in this book rather than an explicit abstraction in the original implementation.

## Monster Infighting

Combat between monsters that can arise when damage-processing logic assigns an attacking monster as the enemy of a damaged monster.

For example, under appropriate conditions, a Knight damaged by an Ogre's grenade may replace its current enemy with the Ogre. The Knight can then use its ordinary hunting and attack behaviors against the new enemy.

The previous enemy may be retained through the `oldenemy` entity field and restored later. Not every instance of damage between monsters results in infighting.


## Death Callback

A behavior callback registered in an entity's `th_die` field.

The shared damage-processing function `Killed()` invokes the registered death callback when handling fatal damage. For the Knight, `th_die` references `knight_die()`, which selects a normal death behavior sequence or gibbing according to the monster's remaining health.

A death callback may modify the entity, initiate a behavior sequence, or create additional entities.

## Gib

An entity representing a separated body part produced during a gibbing death.

For example, `ThrowGib()` creates a new entity, assigns a model and initial velocity, configures it for bouncing movement, and schedules its removal. `ThrowHead()` instead reuses the original entity to represent the head.

## Gibbing

A death behavior in which an entity is visually represented by separated body parts rather than an ordinary death animation sequence.

For the Knight, `knight_die()` selects gibbing when the remaining health is less than -40. It invokes shared game logic to transform the original entity into a head and create three additional gib entities.

The health threshold and effects of gibbing depend on the particular death callback.

## Angular Velocity

The rate of change of an entity's orientation, represented by its `avelocity` entity field.

The components specify angular rates in degrees per second about the corresponding orientation components. For bouncing entities, the engine updates `angles` using `avelocity` and the engine frame time.

Angular velocity is distinct from linear velocity, which describes the rate of change of an entity's position.


## Corpse

A dead monster entity remaining in the game world after
a normal death sequence.

For example, the Knight's normal death sequences reach
a final state function that repeatedly schedules itself.
The dead entity remains in the game world with its final
animation frame selected, despite no longer performing
ordinary monster AI or participating in combat.

A corpse need not be a separate entity or have stopped
scheduled thinking.


## Virtual Machine (VM)

The part of the Quake engine responsible for interpreting the
compiled QuakeC instructions contained in `progs.dat`.

The virtual machine executes game code and dispatches calls
to built-in functions implemented by the engine.

In the original GPL engine source, the principal QuakeC
interpreter is implemented by `PR_ExecuteProgram()` in
`pr_exec.c`.


## Classname

A string identifying a kind of entity, stored in its `classname` field.

When loading a map entity, the engine uses its classname to locate the corresponding spawn function. Game code can also examine an entity's classname when selecting entity-specific operations.

A classname is not a QuakeC type declaration. Assigning a classname does not itself configure an entity or invoke a spawn function.

## Movement Type

A value stored in an entity's `movetype` field that specifies its movement and physics treatment by the engine.

Examples include `MOVETYPE_STEP` for ordinary walking monsters, `MOVETYPE_WALK` for players, and `MOVETYPE_FLYMISSILE` for flying projectiles.

Movement type is distinct from a monster's high-level behavior and from the direction or velocity of its movement.

## Solidity

A property stored in an entity's `solid` field that describes how the entity participates in collision-related interactions.

Examples include `SOLID_SLIDEBOX` for ordinary walking monsters, `SOLID_TRIGGER` for non-blocking contact detection, and `SOLID_NOT` for entities that do not act as ordinary solid obstructions or triggers.

Solidity is distinct from the entity's bounding box, model, and movement type.

## Edict

The engine's server-side representation of an entity, implemented using `edict_t`.

An edict contains the entity's QuakeC field storage and additional information maintained by the engine.

## Hitscan

An attack implementation in which collisions are determined through immediate spatial queries rather than by simulating the movement of projectile entities.

For example, `FireBullets()` uses line traces to determine the entities and surfaces hit by shotgun pellets.

## Shot Spread

Variation in the directions associated with individual pellets or other components of a shot.

The shared function `FireBullets()` calculates pellet directions by adding randomly scaled right and up vectors to a supplied base firing direction. The spread components specify magnitudes of vector offsets rather than angles.

## Damage Accumulation

The collection of multiple damage contributions before invoking the shared damage-processing logic.

In `weapons.qc`, `AddMultiDamage()` combines successive damageable hits associated with the currently accumulated entity. `ApplyMultiDamage()` submits the accumulated damage to `T_Damage()`. A change of hit entity can cause damage to be applied before the remaining pellet traces execute.

## Refire

The repetition of an attack behavior sequence without returning to the ordinary attack-selection logic.

The shared function `SUB_CheckRefire()` can replace a monster's scheduled continuation with a supplied attack behavior entry point when its conditions are satisfied. It does not change the scheduled think time or invoke the entry point immediately.

## Projectile

An entity that moves through the game world as part of an attack, independently of the entity that launched it.

For example, `OgreFireGrenade()` creates a grenade entity with an initial velocity, movement type, touch callback, and scheduled think function.

A projectile is distinct from a hitscan attack, in which collision detection is performed without simulating the movement of a projectile entity.

## Owner

An entity associated with another entity through its `owner` field.

For example, the Ogre's grenade retains a reference to the Ogre that created it. The engine uses this relationship in movement collision filtering, and the grenade's explosion function uses it to identify the attacker responsible for damage.

The interpretation of the owner relationship depends on the applicable engine and game code.

## Radius Damage

Damage determined by the spatial relationship between an inflictor and nearby entities.

The shared game logic function `T_RadiusDamage()` identifies nearby entities, calculates damage based on distance, tests whether damage can reach each entity, and invokes `T_Damage()` for eligible recipients.

A single invocation of `T_RadiusDamage()` may cause damage to multiple entities.

## Velocity

The rate and direction of movement of an entity, represented by its `velocity` entity field.

The vector components specify movement rates along the world axes in game-world units per second. The engine uses velocity when advancing an entity during applicable physics processing. For example, the Fiend assigns a velocity when launching into a leap.

Velocity is distinct from requested movement distance, actual displacement, and angular velocity.

## Strafing

Movement sideways relative to a facing or desired facing direction.

The shared monster AI function `ai_run_slide()` attempts to turn a monster toward its enemy and requests movement perpendicular to the enemy yaw using `walkmove()`. It retains a preferred side in the `lefty` entity field and reverses it when the first movement attempt fails.

The monster's current yaw need not exactly match its desired yaw. The actual displacement may also include vertical movement for flying monsters.

## Attack State

A value stored in a monster's `attack_state` entity field that influences attack execution and movement decisions in shared monster AI.

`AS_MELEE` and `AS_MISSILE` identify pending attacks handled by `ai_run_melee()` and `ai_run_missile()`, respectively. `AS_SLIDING` selects strafing through `ai_run_slide()` when no attack is selected; `AS_STRAIGHT` represents ordinary goal-directed movement.

The attack state is distinct from the currently executing state function, the scheduled continuation, and the monster's high-level behavior. It does not represent a complete enumeration of monster behaviors.

