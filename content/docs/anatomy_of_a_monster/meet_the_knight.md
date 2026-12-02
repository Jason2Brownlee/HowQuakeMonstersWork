---
title: "Meet the Knight"
weight: 10
---

# Meet the Knight

In the preceding chapters, we introduced the foundations of Quake's game logic. We examined the QuakeC programming language, the entity system, and the mechanisms through which entities execute functions, schedule future actions and display animation frames.

We are now ready to see how these mechanisms are used together to implement a complete monster.

For the remainder of this part of the book, we will investigate the Knight, one of the relatively simple monsters in the original Quake. We will follow its implementation from the moment it is created in the game world to the moment it is killed, examining both the code written specifically for the Knight and the shared infrastructure used by other monsters.

Our investigation is based on the original QuakeC version 1.01 source code, as subsequently released by id Software under the GNU General Public License. Where relevant, we will also examine changes introduced in later releases of the game code.

In this chapter, we will familiarize ourselves with the Knight, tour its implementation and develop an initial mental model of how its behavior is organized.

## The Knight in the Game

The Knight is an armored humanoid armed with a sword. It is a ground-based monster that must approach its enemy to attack. Unlike the larger Hell Knight, which is implemented separately, the ordinary Knight has no ranged attack.

The two monsters are represented by different entity classnames in the game code:

- `monster_knight`: The Knight.
- `monster_hell_knight`: The Hell Knight.

Throughout this part of the book, we are concerned exclusively with the ordinary Knight.

<!-- FIGURE: A screenshot of the ordinary Knight in the original Quake. Optionally include a smaller comparison image of the Hell Knight. -->
> **🔴 EDITORIAL — EXPERIMENT:** Capture screenshots of the Knight and Hell Knight in the original game. Verify their visual appearance, relative size and equipment against the original game assets. Establish which engine, game data and compiled QuakeC version are being used for the observations.

An encounter with a Knight can involve a variety of recognizable behaviors.

Before becoming aware of the player, a Knight may stand in place or walk along a predetermined patrol route. Once it becomes aware of an enemy, it can run toward that enemy and attempt to attack with its sword.

The Knight has two distinct attack animations. It can perform a sword attack from a relatively stationary position or execute an attack while moving. If the Knight receives damage, it may interrupt its current behavior to perform a pain animation. If it receives fatal damage, it may collapse to the ground or, in the case of sufficiently severe damage, be gibbed.

We can identify seven broad categories of observable behavior.

| Behavior | Description |
|---|---|
| Standing | Remains in place while waiting or looking for an enemy. |
| Walking | Moves along a predetermined patrol route. |
| Running | Pursues an enemy. |
| Standing attack | Performs a sword attack at close range. |
| Running attack | Performs a sword attack while moving. |
| Pain | Reacts to receiving damage. |
| Death | Performs a death animation or is gibbed. |

The distinction between a standing attack and a running attack is relative. As we will discover, the standing attack also incorporates some movement.

<!-- FIGURE: Contact sheet showing representative Knight poses for standing, walking, running, standing attack, running attack, pain and death. -->
> **🔴 EDITORIAL — EXPERIMENT:** Observe and record each of these behaviors in a controlled test environment. In particular, confirm stationary idle behavior, patrol startup, pursuit, both sword attacks, both pain animations, both normal death animations and gibbing. Capture representative screenshots or model frames for the behavior contact sheet. The descriptions here are currently derived from the source code rather than newly conducted gameplay observations.

These behaviors provide a starting point for our investigation.

For example, consider a Knight standing in a room. Although it appears relatively inactive, something must be executing that allows it to become aware of the player. Once it detects the player, something must cause it to change from its standing animation to its running animation and begin moving toward the player.

Similarly, when the Knight reaches the player, something must decide that it is appropriate to attack. The attack itself must coordinate the movement of the monster, the animation of its sword, the associated sound effects and the application of damage.

Finally, the Knight must be able to respond to events that occur independently of its current behavior. A Knight that is running or attacking may suddenly receive damage and begin a pain or death animation.

From the perspective of the player, these actions appear to form a coherent repertoire of monster behaviors. Our objective is to understand how that repertoire emerges from the source code.

## The Knight in the Source Code

The implementation specific to the Knight is located in the file `knight.qc`.

In the version 1.01 GPL source distribution, this file is located alongside the implementations of the other monsters and the shared game logic. In the official GitHub distribution of the original Quake development tools, it can be found at:

```text
qcc/v101qc/knight.qc
```

The file is surprisingly small.

Including the license header, comments and blank lines, `knight.qc` contains just 288 lines of source code. Nevertheless, it describes a monster capable of standing, patrolling, pursuing enemies, performing multiple attacks, reacting to damage and dying.

As we will discover, the small size of the implementation is largely a consequence of its use of shared code.

The organization of the file can be understood by dividing it into three kinds of content: model and frame declarations, state functions, and ordinary functions.

### Model and Frame Declarations

The first part of `knight.qc` contains directives describing the Knight's model and its animation frames.

The model-related directives are followed by groups of `$frame` declarations. Each group generally corresponds to an animation or a collection of related poses.

For example, the nine frames associated with the Knight's standing animation are declared as follows:

```c
$frame stand1 stand2 stand3 stand4 stand5 stand6 stand7 stand8 stand9
```

As we saw in the foundations chapters, these declarations allow the source code to refer to animation frames by name rather than by their numeric indices.

Other groups of declarations describe running, walking, attacking, pain, kneeling and death animations.

The frame declarations do not, by themselves, implement any behavior. They provide names for poses that can be displayed using the Knight's model.

Displaying those poses in a particular order, scheduling the next action and performing game logic alongside the animation are responsibilities of the state functions that follow.

> **🔴 EDITORIAL — SOURCE:** Examine the original `progs/knight.mdl` model and the corresponding QuakeC compiler and model-generation tools. Verify the correspondence between the declared frame names, numeric frame indices and actual model poses. Investigate the duplicate `attackb1` declaration and the apparently unused animation frames. Generate a complete model-frame contact sheet for use throughout the subsequent chapters.

### State Functions

Most of `knight.qc` consists of small functions that use the special QuakeC state-function syntax introduced in the preceding chapters.

For example, the following function implements the second state of the Knight's walking sequence:

```c
void()	knight_walk2	=[	$walk2,		knight_walk3	] {ai_walk(2);};
```

Although the function occupies only a single line of source code, it specifies three things.

First, it specifies the animation frame to display, `$walk2`.

Second, it specifies the function to schedule for subsequent execution, `knight_walk3`.

Third, it specifies an action to perform during the current invocation of the function, a call to `ai_walk()` with an argument of `2`.

These three elements are characteristic of the Knight's state functions.

```mermaid
flowchart TB
    State["knight_walk2"] --> Frame["Display frame<br/>$walk2"]
    State --> Next["Schedule next function<br/>knight_walk3"]
    State --> Action["Perform action<br/>ai_walk(2)"]
```

*Figure: The three elements of a representative Knight state function. The diagram identifies responsibilities rather than depicting an execution timeline.*

The animation frame determines the pose of the monster. The continuation determines what is scheduled to happen next. The function body performs the game logic associated with the current state.

The body of a state function may contain a single function call, several statements, conditional logic or no statements at all.

For example, some functions move the monster, some perform attack-related calculations, and some play sound effects. Other functions merely display an animation frame and schedule another function.

Importantly, the function specified in the state declaration is the default continuation. Code executed within the function body can change that continuation or immediately invoke another state function.

As a result, a state function can participate in an animation sequence while also providing an opportunity for the monster to change its behavior.

There are 97 active state-function definitions in `knight.qc`.

> **🔴 EDITORIAL — SOURCE:** Verify the implementation of QuakeC state-function syntax in the original compiler and the corresponding execution mechanism in the original engine. Confirm the assignments to `frame`, `think` and `nextthink`, their execution order relative to the function body, the default scheduling interval and the conditions under which scheduled functions are invoked. Cross-reference the results from the foundations chapter on thinking, time and animation.

### Ordinary Functions

In contrast to the large number of state functions, there are only three ordinary function definitions in the file.

| Function | Responsibility |
|---|---|
| `knight_pain()` | Handles the Knight's response to receiving nonfatal damage. |
| `knight_die()` | Handles the Knight's death. |
| `monster_knight()` | Initializes an entity as a Knight. |

These functions do not use the state-function syntax.

Instead, they perform conventional game logic. They initialize entity fields, examine conditions, select animation sequences, play sounds and invoke other functions.

The pain and death handlers are located among the corresponding animation sequences. The initialization function is located at the end of the file.

Together, the frame declarations, state functions and ordinary functions form the monster-specific implementation of the Knight.

The following diagram summarizes the organization of the file in source order.

```mermaid
flowchart TB
    A["Model directives and frame declarations"]
    B["Standing sequence"]
    C["Walking sequence"]
    D["Running sequence"]
    E["Running and standing attack sequences"]
    F["Pain sequences and pain handler"]
    G["Bowing sequence"]
    H["Death sequences and death handler"]
    I["Monster initialization"]

    A --> B --> C --> D --> E --> F --> G --> H --> I

    classDef declaration fill:#e9edf2,stroke:#64748b,color:#17212b
    classDef sequence fill:#e8f0fb,stroke:#5379a9,color:#17212b
    classDef handler fill:#e7f2e9,stroke:#62866c,color:#17212b

    class A declaration
    class B,C,D,E,G sequence
    class F,H,I handler
```

*Figure: Organization of the Knight implementation in `knight.qc`. The arrows indicate the order of the sections in the source file, not the order in which the functions execute.*

We will examine nearly all of these sections in detail over the course of the following chapters.

## The Knight's Behavior Sequences

The state functions in `knight.qc` are organized into groups. The functions belonging to each group generally share a common name prefix and are numbered sequentially.

For example, the functions associated with standing are named `knight_stand1()` through `knight_stand9()`. The functions associated with walking are named `knight_walk1()` through `knight_walk14()`.

We will refer to these groups as behavior sequences.

A behavior sequence is a collection of state functions that are intended to execute in a particular order to implement an animation and its associated game logic.

The first function of a sequence generally acts as its entry point. Beginning a particular behavior therefore often involves invoking or scheduling the first function of the corresponding sequence.

The following table summarizes all ten groups of state functions defined in `knight.qc`.

| Sequence | First Function | State Functions |
|---|---|---:|
| Standing | `knight_stand1()` | 9 |
| Walking | `knight_walk1()` | 14 |
| Running | `knight_run1()` | 8 |
| Running attack | `knight_runatk1()` | 11 |
| Standing attack | `knight_atk1()` | 10 |
| Short pain | `knight_pain1()` | 3 |
| Long pain | `knight_painb1()` | 11 |
| Bowing | `knight_bow1()` | 10 |
| First death | `knight_die1()` | 10 |
| Second death | `knight_dieb1()` | 11 |
| **Total** | | **97** |

These counts refer to active state-function definitions rather than the number of declared animation frames. The distinction is important because a model frame may be used by more than one function, and a declared frame need not be used by any function.

Together with the three ordinary functions described previously, these groups account for all 100 active function definitions in the file.

### Repeating and Non-Repeating Sequences

Although the individual state functions have a similar structure, the groups to which they belong exhibit different continuation patterns.

Consider the final function of the Knight's walking sequence.

```c
void()	knight_walk14	=[	$walk14,	knight_walk1	] {ai_walk(3);};
```

Rather than scheduling a fifteenth walking function, the function schedules `knight_walk1()`, the first function in the sequence.

This produces a repeating sequence. Provided that none of the functions changes the scheduled continuation, the walking animation and its associated game logic will execute repeatedly.

The standing and running sequences are organized in the same way.

Other sequences are intended to execute once before returning the monster to another behavior.

For example, the final function of the standing attack sequence is defined as follows:

```c
void()	knight_atk10=[	$attackb10,		knight_run1	] {ai_charge(5);};
```

Rather than returning to the beginning of the attack sequence, this function schedules the beginning of the running sequence.

The attack is therefore implemented as a temporary sequence of states that, upon completion, returns the Knight to its running behavior.

Both attack sequences and both pain sequences exhibit this general pattern.

A third continuation pattern can be found in the death sequences.

Consider the final function of the first death sequence.

```c
void()	knight_die10=[	$death10,	knight_die10] {};
```

This function schedules itself.

Unlike the walking sequence, which repeatedly displays a collection of animation frames, the final death function repeatedly displays the same animation frame. The function body is empty.

The result is a fixed final animation pose rather than a repeating death animation.

We can summarize these three continuation patterns as follows.

The dashed arrows in the following diagrams represent default scheduled continuations rather than immediate function calls.

```mermaid
flowchart LR
    A["First"] -.-> B["Intermediate"]
    B -.-> C["Last"]
    C -.-> A

    classDef state fill:#e8f0fb,stroke:#5379a9,color:#17212b
    class A,B,C state
```

*(a) Repeating sequence, as used for standing, walking and running.*

```mermaid
flowchart LR
    A["First"] -.-> B["Intermediate"]
    B -.-> C["Last"]
    C -.-> R["Running"]

    classDef state fill:#e8f0fb,stroke:#5379a9,color:#17212b
    classDef behavior fill:#e7f2e9,stroke:#62866c,color:#17212b

    class A,B,C state
    class R behavior
```

*(b) Temporary sequence returning to running, as used for attacks and pain.*

```mermaid
flowchart LR
    A["First"] -.-> B["Intermediate"]
    B -.-> C["Last"]
    C -.-> C

    classDef state fill:#e8f0fb,stroke:#5379a9,color:#17212b
    class A,B,C state
```

*(c) Sequence holding its final animation frame, as used for normal death.*

*Figure: Three continuation patterns used by the Knight's state functions. Each diagram shows the default continuations defined by the state functions. Possible interruptions and alternative continuations are omitted.*

> **🔴 EDITORIAL — EXPERIMENT:** Instrument representative walking, attack and death sequences to confirm their scheduled continuations at runtime. In particular, verify that the final normal death function continues executing after the visible death animation has finished. Determine whether any engine behavior or subsequent game event can prevent further execution of this function.

These patterns allow a relatively small collection of functions to implement persistent activities, temporary activities and animations that settle into a final pose.

It is important to distinguish holding a final animation frame from terminating execution. In the third pattern, the final state function continues to schedule itself even though the selected animation frame does not change.

The diagrams also illustrate that the relationships between the state functions are as important as the contents of the individual functions. Together, these relationships determine the default progression of the monster's behavior.

### The Bowing Sequence

An interesting feature of `knight.qc` is that it contains a sequence of functions corresponding to a behavior that is not part of the ordinary repertoire described at the beginning of this chapter.

The functions `knight_bow1()` through `knight_bow10()` implement a kneeling or bowing animation.

The first five functions progressively select the kneeling frames. The fifth function schedules itself, allowing the Knight to remain in its kneeling pose unless another function changes its behavior.

The functions `knight_bow6()` through `knight_bow9()` select the preceding kneeling frames in reverse order. The final function, `knight_bow10()`, selects the first walking frame and schedules the beginning of the walking sequence.

However, a search of the complete version 1.01 QuakeC source reveals no calls from outside the bowing sequence that would cause the Knight to enter it or resume from its kneeling pose.

The file `ai.qc` contains the following forward declarations:

```c
void() knight_bow6;
void() knight_bow1;
```

Neither function is subsequently invoked in that file.

There are also comments in `ai.qc` referring to standing and bowing at points along a patrol route. These comments, together with the remaining animation functions, suggest that the sequence may be a remnant of an earlier implementation of monster patrol behavior.

The surviving source is not sufficient to establish precisely how the feature was originally intended to work. What we can establish is that the bowing sequence exists in the source, but has no entry path from the ordinary Knight behavior implemented in this version of the game code.

This is a useful reminder when studying an existing software system: not all of the code present in the source necessarily participates in the behavior of the finished program.

> **🔴 EDITORIAL — HISTORY:** Investigate the origin and intended purpose of the Knight's bowing behavior. Examine earlier Quake development releases, historical source code, model assets, map entity definitions and developer documentation for references to `path_bow`, `path_stand`, `knight_bow1()` and `knight_bow6()`. Determine whether the behavior was ever accessible in a released or prerelease version of Quake. Do not describe it as a removed feature unless historical evidence establishes that it was previously implemented and accessible.

## The Knight as a State Machine

One useful way to think about the Knight is as a finite state machine.

A finite state machine provides a way of describing a system in terms of a collection of states and the transitions between them. At any particular moment, the system is in a particular state. Events or changing conditions may cause it to transition to another state.

The Knight lends itself naturally to this kind of description.

For example, we can describe a Knight as standing, walking, running, attacking, reacting to damage or dying. Detecting an enemy, reaching an enemy or receiving damage may cause it to change from one behavior to another.

However, the manner in which the Knight is implemented differs from a conventional centralized state machine.

### A Conceptual State Machine

A programmer implementing a simple monster might define a collection of states using an enumeration, such as the following illustrative C code.

```c
enum MonsterState {
    STANDING,
    WALKING,
    RUNNING,
    ATTACKING,
    PAIN,
    DEAD
};
```

The monster might have a field containing its current state and a centralized update function that selects the appropriate behavior.

For example:

```c
switch (monster.state) {
    case STANDING:
        update_standing();
        break;

    case WALKING:
        update_walking();
        break;

    case RUNNING:
        update_running();
        break;

    // Other states...
}
```

This is not code from Quake. It illustrates one possible implementation of a finite state machine.

We might expect to find an equivalent structure somewhere in `knight.qc`: a field containing the current Knight state and a function responsible for executing the behavior corresponding to that state.

There is no such structure.

Instead, the Knight is implemented using a collection of small functions that schedule one another, invoke shared functions and modify fields of the monster entity.

The state of the monster is represented, in part, by the functions that are being executed and those that are scheduled to execute in the future.

### Two Levels of Behavior

When we describe the Knight as running, we are referring to a recognizable, high-level behavior.

Within the implementation, however, running is not represented by a single state function. It is represented by a sequence of eight state functions.

Each function displays a different animation frame and performs the game logic associated with that part of the running sequence.

The same distinction applies to standing, walking, attacking and the other animated behaviors.

We can therefore distinguish between two levels of description:

- High-level behaviors, such as standing, walking and running.
- Individual state functions, such as `knight_run1()`, `knight_run2()` and `knight_run3()`.

The former provides a convenient vocabulary for describing what the monster is doing. The latter describes the structure of the implementation.

```mermaid
flowchart TB
    subgraph Behaviors["High-Level Behaviors"]
        Stand["Standing"]
        Walk["Walking"]
        Run["Running"]
        Attack["Attacking"]
        Pain["Pain"]
        Death["Death"]
    end

    subgraph Running["Running State Functions"]
        direction LR
        R1["run1"] --> R2["run2"]
        R2 --> R3["run3"]
        R3 --> R4["run4"]
        R4 --> R5["run5"]
        R5 --> R6["run6"]
        R6 --> R7["run7"]
        R7 --> R8["run8"]
        R8 --> R1
    end

    Run -.- R1

    classDef behavior fill:#e7f2e9,stroke:#62866c,color:#17212b
    classDef state fill:#e8f0fb,stroke:#5379a9,color:#17212b

    class Stand,Walk,Run,Attack,Pain,Death behavior
    class R1,R2,R3,R4,R5,R6,R7,R8 state
```

*Figure: The distinction between high-level behaviors and individual state functions. The running behavior is expanded to reveal its eight state functions and their default continuations. Function names are abbreviated for clarity.*

There is no explicit hierarchy of this kind defined in the source code. It is a conceptual model that helps us understand how the individual functions combine to implement recognizable behaviors.

It is also important to distinguish an animation frame from a state function.

Although a state function typically displays a particular animation frame, the two are not interchangeable. A state function can perform actions in addition to displaying a frame, and more than one state function can display the same frame.

The bowing sequence, for example, contains functions that display the same kneeling frames in different orders.

The displayed pose is therefore only one aspect of the monster's state.

### Where Is the State Stored?

As we saw in the foundations chapters, Quake entities contain fields that describe their properties and behavior.

The Knight uses several different kinds of entity fields to represent its runtime state.

The `frame` field identifies the model frame currently being displayed. The `think` field identifies a function that is scheduled for execution, and the `nextthink` field identifies when that function is due to execute.

Other fields record information about the monster's circumstances. For example, the `enemy` field identifies its current enemy, the `goalentity` field identifies its current movement goal, and the `health` field records its remaining health.

There are also function-valued fields that identify the entry points for particular behaviors.

| Field | Responsibility |
|---|---|
| `frame` | The currently selected model frame. |
| `think` | The scheduled function. |
| `nextthink` | The scheduled execution time. |
| `th_stand` | The entry function for standing. |
| `th_walk` | The entry function for walking. |
| `th_run` | The entry function for running. |
| `th_melee` | The registered melee attack function. |
| `enemy` | The current enemy. |
| `goalentity` | The current movement goal. |
| `health` | Remaining health. |
| `attack_state` | Additional state used by shared combat and pursuit logic. |

The table is not an exhaustive inventory of the fields used by the Knight. It identifies several important examples that we will encounter throughout our investigation.

The distinction between the scheduled function and the registered behavior functions is particularly important.

For example, the Knight's `th_run` field identifies the entry function for running regardless of whether the Knight is currently standing, walking, attacking or running. The presence of a function reference in that field does not indicate that the behavior is active.

By comparison, the `think` field describes a scheduled continuation. It changes as the monster progresses through its behavior sequences.

Even the scheduled function does not provide a complete description of the current behavior. While displaying the final frame of an attack, for example, the Knight may already have the first running function scheduled as its next action.

There is also an explicit `attack_state` field in the shared monster implementation. The possible values are defined in `defs.qc`:

```c
float	AS_STRAIGHT		= 1;
float	AS_SLIDING		= 2;
float	AS_MELEE		= 3;
float	AS_MISSILE		= 4;
```

These constants describe modes used by the shared pursuit and attack machinery. They do not represent all of the possible behaviors of a Knight.

The runtime state of the monster is therefore distributed across several fields and mechanisms rather than being represented by a single state variable.

### Is the Knight a Finite State Machine?

The Knight can be understood in terms of a finite state machine, but its implementation is not a conventional centralized state machine.

The individual state functions form a network of possible continuations. The function bodies can alter those continuations, and other parts of the game code can initiate behaviors in response to events.

Furthermore, the actions taken by those functions may depend on the contents of the monster entity, the current game time and information obtained from the game world.

We can think of the implementation as a function-based state machine whose execution is scheduled by the engine and whose behavior can be redirected by game events.

This interpretation provides a useful way of reasoning about the monster without imposing a more formal architecture on the code than is actually present.

As we investigate the Knight, we will discover the conditions under which its behavior changes and the functions responsible for making those changes.

At the end of this part of the book, we will be able to construct a much more complete description of the Knight's state transitions.

For now, it is sufficient to understand the repertoire of behaviors and the manner in which they are represented.

## The Shared Monster AI

One of the most striking aspects of the Knight's implementation is how little artificial intelligence appears to be implemented directly in `knight.qc`.

For example, the walking functions contain almost no logic concerned with determining where the monster should walk. Similarly, the running functions contain no explicit logic concerned with choosing an enemy, determining whether an enemy is visible or selecting an attack.

Instead, the state functions delegate these responsibilities to functions defined elsewhere in the game code.

This reuse of shared functions is central to understanding how Quake's monsters work.

### Shared AI Functions

Consider two consecutive functions from the Knight's running sequence.

```c
void()	knight_run2	=[	$runb2,		knight_run3	] {ai_run(20);};
void()	knight_run3	=[	$runb3,		knight_run4	] {ai_run(13);};
```

The functions specify different animation frames, different continuations and different arguments to `ai_run()`.

However, they delegate their running behavior to the same shared function.

The numeric arguments express different requested movement distances. The Knight-specific code determines the distance associated with each part of the animation, while the shared code determines what should actually happen when the function is invoked.

This is an important separation of responsibilities.

The monster-specific code describes the animation sequence and provides parameters appropriate for the particular monster. The shared code implements behavior that can be used by multiple monsters.

The same general pattern can be observed in the standing, walking, attacking and pain sequences.

There are nine distinct functions with the `ai_` prefix invoked directly from `knight.qc`.

| Function | Source File | General Responsibility |
|---|---|---|
| `ai_stand()` | `ai.qc` | Standing and waiting behavior. |
| `ai_walk()` | `ai.qc` | Walking and patrolling behavior. |
| `ai_run()` | `ai.qc` | Pursuit and combat decisions. |
| `ai_turn()` | `ai.qc` | Turning and detecting enemies. |
| `ai_painforward()` | `ai.qc` | Movement during a pain animation. |
| `ai_charge()` | `fight.qc` | Facing and approaching an enemy during an attack. |
| `ai_charge_side()` | `fight.qc` | Moving along an offset approach to an enemy. |
| `ai_melee()` | `fight.qc` | Attempting to inflict melee damage. |
| `ai_melee_side()` | `fight.qc` | Moving and attempting to inflict melee damage. |

The table includes `ai_turn()`, which is invoked by the bowing sequence even though that sequence is not entered during ordinary gameplay.

These functions provide a vocabulary of reusable operations from which much of the Knight's behavior is constructed.

They are not necessarily small or independent operations. Some invoke other shared functions, inspect the state of the monster and change its behavior.

For example, a call to `ai_run()` can result in something other than movement. It may cause the Knight to begin an attack or abandon its current pursuit.

This is why the Knight cannot be understood solely by examining the sequence of animation frames.

Each state function must also be understood in terms of the shared functions it invokes.

### Monster Behavior Callbacks

The Knight-specific code can invoke shared functions, but the shared functions must also be able to initiate monster-specific behaviors.

For example, the shared AI implementation must be able to cause a Knight to run. It must also be able to cause an Ogre, a Shambler or another kind of monster to run.

Each monster may have a different model, different animation frames and a different running sequence.

How does the shared code select the appropriate implementation?

Much of this flexibility is achieved through function-valued entity fields.

Near the end of `monster_knight()`, the Knight assigns several of these fields.

```c
self.th_stand = knight_stand1;
self.th_walk = knight_walk1;
self.th_run = knight_run1;
self.th_melee = knight_atk1;
self.th_pain = knight_pain;
self.th_die = knight_die;
```

Each assignment stores a reference to a function in a field of the monster entity.

The fields act as entry points into the monster-specific implementation.

For example, shared code that wishes to initiate the running behavior can refer to `self.th_run` rather than referring directly to `knight_run1()`.

For a Knight, the field identifies the Knight's first running function. For another type of monster, the same field may identify an entirely different function.

The following diagram summarizes the arrangement for the Knight's principal behavior callbacks.

```mermaid
flowchart LR
    subgraph Callbacks["Entity Behavior Callbacks"]
        Stand["th_stand"]
        Walk["th_walk"]
        Run["th_run"]
        Melee["th_melee"]
        Pain["th_pain"]
        Death["th_die"]
    end

    subgraph Knight["Knight-Specific Functions"]
        KS["knight_stand1"]
        KW["knight_walk1"]
        KR["knight_run1"]
        KM["knight_atk1"]
        KP["knight_pain"]
        KD["knight_die"]
    end

    Stand --> KS
    Walk --> KW
    Run --> KR
    Melee --> KM
    Pain --> KP
    Death --> KD

    classDef callback fill:#e9edf2,stroke:#64748b,color:#17212b
    classDef behavior fill:#e7f2e9,stroke:#62866c,color:#17212b

    class Stand,Walk,Run,Melee,Pain,Death callback
    class KS,KW,KR,KM,KP,KD behavior
```

*Figure: The Knight's registered behavior callbacks and their associated functions. The arrows represent stored function references, not function calls.*

We can think of these fields as providing a small behavior interface between the shared monster implementation and the implementations of individual monsters.

The interface also allows different monsters to support different capabilities.

For example, the entity system provides a `th_missile` field for ranged attack behavior. The Knight does not assign a function to this field because it does not possess a ranged attack.

We will examine how these fields are initialized in the next chapter and how they are used throughout the remainder of our investigation.

### Shared Code Is Not Always Generic

Although the behavior callbacks provide a convenient mechanism for reusing code, the separation between the shared implementation and the monster-specific implementations is not complete.

There are places in the shared code where the implementation explicitly checks the type of the monster and performs monster-specific actions.

For example, the `SightSound()` function in `ai.qc` selects a sound effect when a monster becomes aware of an enemy.

Among its conditions is a specific check for the Knight:

```c
else if (self.classname == "monster_knight")
	sound (self, CHAN_VOICE, "knight/ksight.wav", 1, ATTN_NORM);
```

The shared code explicitly knows about the Knight and the name of its sound effect.

A more substantial example can be found in `fight.qc`.

The function responsible for selecting between the Knight's standing and running attacks is named `knight_attack()`, but it is not defined in `knight.qc`. Instead, it is defined in the shared combat AI file.

The generic attack-selection function, `CheckAttack()`, contains a special case that invokes `knight_attack()` when the monster is a Knight.

Consequently, the value assigned to the Knight's `th_melee` field does not describe all of its attack behavior. Its second attack sequence is selected through additional code located elsewhere.

These examples illustrate the pragmatic nature of the implementation.

Quake makes extensive use of shared functions and behavior callbacks, but it does not enforce a strict separation between generic AI mechanisms and the implementations of particular monsters.

We will therefore need to follow the execution of the code across source-file boundaries rather than assuming that each monster is entirely contained within its own source file.

### The Shared AI and the Engine

There is another important distinction to make between the shared AI functions and the services provided by the Quake engine.

Functions such as `ai_walk()`, `ai_run()` and `ai_melee()` are implemented in QuakeC. Their source code can be found alongside the Knight implementation.

They are ordinary game logic functions, not engine built-ins.

However, the shared functions make use of operations provided by the engine.

For example, the following declarations appear in `defs.qc`:

```c
entity() checkclient				= #17;	// returns a client to look for
float(float yaw, float dist) walkmove	= #32;	// returns TRUE or FALSE
void() ChangeYaw = #49;						// turn towards self.ideal_yaw
void(float step) movetogoal				= #67;
```

As we saw in the foundations chapters, the numeric identifiers following the `#` symbol identify engine built-in functions.

Their implementations reside outside the QuakeC game code.

The distinction becomes particularly important when investigating monster movement and perception.

A monster-specific function may specify how far the monster would like to move. A shared AI function may decide that the movement is appropriate. An engine built-in may then attempt the movement, taking into account the geometry of the world and the physical properties of the monster entity.

The following table identifies some of the shared QuakeC functions and engine built-ins that we will encounter.

| Shared QuakeC Functions | Engine Built-Ins |
|---|---|
| `ai_stand()` | `checkclient()` |
| `ai_walk()` | `walkmove()` |
| `ai_run()` | `movetogoal()` |
| `ai_charge()` | `ChangeYaw()` |
| `ai_melee()` | `traceline()` |

The columns are independent examples rather than corresponding pairs of functions.

The shared QuakeC functions implement much of the logic that determines what the monster should do. The engine provides lower-level operations through which that behavior can interact with the game world.

Both are necessary to understand the behavior of the monster.

> **🔴 EDITORIAL — SOURCE:** Select and record a canonical version of the GPL Quake engine source for use throughout the book. Verify the engine implementations corresponding to the QuakeC built-in declarations, particularly `checkclient()`, `walkmove()`, `movetogoal()`, `ChangeYaw()` and `traceline()`. Distinguish the operations implemented in QuakeC from those implemented by the engine, and document any relevant differences between the selected engine version and the original 1.01 release.

## A Map of the Knight Implementation

Although our investigation begins with `knight.qc`, we will spend considerable time examining other parts of the source code.

Several files are particularly important.

| Source File | Responsibilities Relevant to the Knight |
|---|---|
| `knight.qc` | Animation sequences, monster-specific actions, pain and death handlers, initialization. |
| `monsters.qc` | Shared monster initialization, activation and death-related events. |
| `ai.qc` | Perception, patrol routes, standing, walking, pursuit and target acquisition. |
| `fight.qc` | Attack selection and attack-related operations. |
| `combat.qc` | Damage processing and the invocation of pain and death handlers. |
| `defs.qc` | Shared entity fields, constants, globals and built-in function declarations. |
| `subs.qc` | Supporting functions used by the shared game logic. |

We will occasionally encounter relevant code in additional files.

For example, `client.qc` contains a specific check for the Knight when selecting a message describing the death of a player.

However, the files listed above contain much of the game logic that we need to understand the monster.

We can organize the principal responsibilities into a conceptual architecture consisting of three parts:

- The monster-specific implementation.
- The shared QuakeC game logic.
- The engine services used by the game logic.

```mermaid
flowchart TB
    subgraph QC["QuakeC Game Code"]
        Knight["knight.qc<br/>Monster-specific behavior"]

        subgraph Shared["Shared Game Logic"]
            Monsters["monsters.qc<br/>Initialization and activation"]
            AI["ai.qc<br/>Perception and pursuit"]
            Fight["fight.qc<br/>Attack selection and execution"]
            Combat["combat.qc<br/>Damage processing"]
        end

        Knight --- Monsters
        Knight --- AI
        Knight --- Fight
        Knight --- Combat
    end

    Engine["Quake Engine<br/>Scheduling, movement, collision,<br/>traces, sounds and physics"]

    QC --- Engine

    classDef monster fill:#e8f0fb,stroke:#5379a9,color:#17212b
    classDef shared fill:#e7f2e9,stroke:#62866c,color:#17212b
    classDef engine fill:#e9edf2,stroke:#64748b,color:#17212b

    class Knight monster
    class Monsters,AI,Fight,Combat shared
    class Engine engine
```

*Figure: A conceptual map of the principal components involved in the Knight's implementation. The connections indicate interactions between components rather than individual function calls or a strict hierarchy of dependencies.*

The diagram is an initial map of the territory we will investigate.

It is not a literal representation of the organization of the QuakeC program. The source files are compiled together, and the relationships between their functions and shared fields are more extensive than the diagram suggests.

Nevertheless, the distinction between these responsibilities will be useful throughout the following chapters.

When investigating a particular behavior, we can begin with the corresponding sequence of functions in `knight.qc`, follow the calls into the shared game logic, and, where necessary, examine the engine implementation of the built-in functions.

In other cases, such as receiving damage, we will begin elsewhere in the game code and follow the execution into the Knight-specific implementation.

Understanding the monster requires following both directions.

## Why Start With the Knight?

Quake contains a variety of monsters with different methods of movement, attack and interaction with the game world.

Why begin with the Knight?

The principal advantage of the Knight is that it exposes much of the general monster infrastructure without requiring us to understand a large number of specialized mechanisms.

The Knight uses the shared infrastructure for monster initialization, perception, patrol routes, pursuit, attack selection, damage processing and death.

Its implementation also illustrates the close relationship between animation, movement and combat that is characteristic of Quake's monsters.

At the same time, several more specialized mechanisms are absent from its implementation.

| Mechanism | Used by the Knight? |
|---|---|
| Standing and idling | Yes |
| Walking and patrolling | Yes |
| Enemy detection | Yes |
| Alerting other monsters | Yes |
| Ground-based pursuit | Yes |
| Melee attacks | Yes |
| Alternative attack sequences | Yes |
| Pain reactions | Yes |
| Death animations and gibbing | Yes |
| Hitscan attacks | No |
| Projectile attacks | No |
| Specialized jumping attacks | No |
| Flying | No |
| Swimming | No |

Because the Knight does not possess a ranged attack, we do not initially need to investigate the creation, movement and collision of projectile entities or the implementation of hitscan weapons.

Similarly, because it is a walking monster, we can concentrate on the shared movement infrastructure without immediately considering specialized flying, swimming or jumping behavior.

This does not mean that the Knight is trivial.

Its implementation contains alternative attack and pain sequences, conditional transitions, reactions to external events, shared AI operations and interactions with the engine. There are also Knight-specific exceptions in the shared code that we will need to understand.

By studying the Knight completely, we can develop an understanding of the mechanisms that are common to many of Quake's monsters.

When we subsequently investigate another monster, much of its implementation will already be familiar. We can concentrate on what distinguishes it from the Knight rather than beginning our investigation again from first principles.

## Our Investigation of the Knight

We will investigate the Knight roughly in the order in which its behavior might unfold during an encounter.

We will begin with the creation of the monster. This will establish how an entity described in a map becomes an active monster with a model, physical properties and registered behavior functions.

We will then examine what happens while the Knight is standing or patrolling. These apparently simple behaviors will introduce the relationship between animation sequences, shared AI functions and scheduled execution.

Next, we will investigate how the Knight becomes aware of an enemy and how it changes from its initial behavior to pursuing that enemy.

Having established how the Knight pursues an enemy, we will examine how it decides to attack and how its sword attacks are implemented. This will require us to distinguish between the decision to attack, the execution of an attack animation and the actual application of damage.

Finally, we will examine the Knight from the perspective of an entity that receives damage. We will investigate how it reacts to being hurt, how damage can change its behavior and what happens when it is killed.

The following table summarizes the progression of the investigation.

| Chapter | Principal Question |
|---|---|
| Creating and Starting a Monster | How is a Knight created and activated? |
| Standing Idle | What happens while the Knight appears to do nothing? |
| Walking and Patrolling | How does the Knight follow a predetermined route? |
| Finding an Enemy | How does the Knight become aware of an enemy? |
| Waking Up and Hunting | How does awareness of an enemy become pursuit? |
| Running and Chasing | How does the Knight move toward an enemy? |
| Deciding to Attack | How does the Knight decide when and how to attack? |
| Swinging a Sword | How does an attack animation result in damage? |
| Taking Damage and Feeling Pain | How does the Knight respond to receiving damage? |
| Dying | What happens when the Knight is killed? |
| The Complete Knight | How do all of these mechanisms work together? |

This progression is an organization of our investigation rather than a fixed sequence of events in the game.

A particular Knight may never patrol. It may attack repeatedly, change enemies or die before reaching its intended target. Its behavior may be interrupted by damage at almost any point during an encounter.

By investigating the mechanisms individually, we will eventually be able to understand these more complicated interactions.

We will also encounter implementation details that reflect the history of the game code. Some are remnants of earlier features, some are limitations of the implementation, and some are errors that were corrected in subsequent releases.

For example, the original frame declarations in `knight.qc` contain two consecutive declarations of `attackb1`:

```c
$frame attackb1 attackb1 attackb2 attackb3 attackb4 attackb5
$frame attackb6 attackb7 attackb8 attackb9 attackb10
```

> **🔴 EDITORIAL — HISTORY:** Compare the Knight's attack frame declarations and corresponding state functions across the historical QuakeC releases. Establish the earliest version containing the changed declarations. Determine how the original compiler handles duplicate frame names and whether the change affects the displayed animation. Verify the differences against original release archives rather than relying exclusively on a repository containing normalized source files.

In the game source published for the Quake rerelease in 2022, these declarations instead describe eleven consecutively named frames, from `attackb1` through `attackb11`.

We will investigate the significance of this difference when examining the Knight's attacks.

Historical comparisons of this kind can help us understand the original implementation, but we will maintain version 1.01 as the foundation of our study and explicitly identify behavior that differs in later versions.

## Chapter Summary

In this chapter, we introduced the Knight and examined the organization of its implementation in the original QuakeC source code.

We discovered that most of `knight.qc` consists of small state functions that combine animation frames, scheduled continuations and game logic. These functions are grouped into sequences that implement the recognizable behaviors of the monster.

We also discovered that much of the Knight's intelligence is implemented outside `knight.qc`. The monster-specific code relies on shared AI functions, while function-valued entity fields allow the shared code to initiate monster-specific behaviors. Both make use of services provided by the engine.

The Knight can be understood using a state machine model, although its implementation does not contain a single centralized state machine. Its runtime state is distributed across scheduled functions, animation frames, behavior callbacks and other entity fields.

We now have an initial map of the monster and the principal components involved in its implementation.

In the next chapter, we will begin our detailed investigation with the function `monster_knight()` and discover what happens when a Knight is created in the game world.
