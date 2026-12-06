---
title: "Meet the Knight"
weight: 10
---

# Meet the Knight

We will investigate the Knight as a case study of how monsters work in the original Quake, from initialization through to death.

The Knight is a grounded melee monster that uses much of the shared infrastructure for monster initialization, perception, movement, combat and damage processing. Its relatively simple implementation allows us to study these mechanisms without first having to understand projectile attacks, hitscan weapons, flying, swimming or specialized jumping behavior. When we investigate other monsters, we can concentrate on the mechanisms that distinguish them from the Knight.

## The Knight in the Game

The Knight is an armored humanoid armed with a sword. Unlike the larger Hell Knight, which is implemented separately, the ordinary Knight has no ranged attack. The two monsters have different entity classnames: `monster_knight` and `monster_hell_knight`, respectively. Our investigation concerns only the ordinary Knight.

![The Knight, represented by the model progs/knight.mdl in the original Quake.](/figures/knight/attackb_003_045.png)

*Figure: The Knight, represented by the model `progs/knight.mdl` in the original Quake.*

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

The distinction between a standing attack and a running attack is relative. The standing attack also incorporates some movement.

These behaviors provide a starting point for our investigation.

## The Knight in the Source Code

The Knight-specific implementation in `knight.qc` occupies just 288 lines, including comments and blank lines. Much of its functionality is implemented in shared code. The file contains three kinds of content: model and frame declarations, state functions, and ordinary functions.

### Model and Frame Declarations

The file begins with model-related directives and groups of `$frame` declarations. For example, the nine frames of the standing animation are declared as follows:

```c
$frame stand1 stand2 stand3 stand4 stand5 stand6 stand7 stand8 stand9
```

These declarations name the individual animation frames, allowing state functions to refer to the corresponding model poses without using numeric frame indices. The declarations do not implement behavior; the state functions select the frames, schedule continuations and perform the associated game logic.

### State Functions

Most of `knight.qc` consists of state functions. For example, the second state function of the walking sequence is defined as follows:

```c
void()  knight_walk2    =[  $walk2,     knight_walk3    ] {ai_walk(2);};
```

When invoked, `knight_walk2()` selects the animation frame `$walk2`, establishes `knight_walk3()` as its default continuation and executes the function body, which calls `ai_walk(2)`. The call to `ai_walk()` is immediate, whereas execution of the scheduled continuation is deferred. The shared logic invoked by the function body may change that continuation.

## The Knight's Behavior Sequences

The state functions in `knight.qc` are organized into groups that generally share a common name prefix and are numbered sequentially. We refer to each group as a behavior sequence: a collection of related state functions organized to implement a particular monster activity. The first function is normally the entry point into the sequence.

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

In addition to these 97 state functions, the file defines three ordinary functions: `monster_knight()` initializes the Knight, `knight_pain()` handles nonfatal damage and `knight_die()` handles death.

The ten bowing state functions have no ordinary entry path in the version 1.01 game code and are excluded from our investigation.

### Repeating and Non-Repeating Sequences

The Knight uses three patterns of default continuation, illustrated by the final state functions of three behavior sequences. The walking sequence ends with:

```c
void()  knight_walk14   =[  $walk14,    knight_walk1    ] {ai_walk(3);};
```

The standing attack sequence ends with:

```c
void()  knight_atk10=[  $attackb10,     knight_run1 ] {ai_charge(5);};
```

The first death sequence ends with:

```c
void()  knight_die10=[  $death10,   knight_die10] {};
```

| Pattern | Continuation | Behaviors |
|---|---|---|
| Repeating | Return to the first state | Standing, walking, running |
| Temporary | Begin another behavior | Attacking, pain |
| Terminal pose | Schedule the final state again | Death |

These patterns describe default continuations, not all possible transitions. Game logic and events may interrupt a sequence. In the terminal-pose pattern, the final state function schedules itself even though the selected animation frame does not change.

## The Knight as a State Machine

A useful way to understand the Knight is to think of it as a finite state machine. We can identify a collection of high-level behaviors, such as standing, walking, running and attacking, and describe the circumstances under which the Knight transitions between them. Acquiring an enemy, for example, can cause the Knight to change from standing to running.

This is a conceptual model, not a literal description of the implementation. There is no centralized Knight state machine with a single variable identifying its current high-level behavior and a function that dispatches execution according to that variable. Instead, the implementation consists of state functions that schedule one another, invoke shared functions and operate on the monster entity.

Consider the running behavior. From the player's perspective, the Knight is performing a single recognizable activity. In the source code, that activity is implemented by eight state functions, `knight_run1()` through `knight_run8()`. Each selects an animation frame and performs the game logic associated with that part of the sequence. The default continuation links the state functions together. The behavior is therefore implemented by the sequence as a whole rather than by any one of its functions.

An animation frame must also be distinguished from a state function. A frame is a model pose; a state function is executable game code. More than one state function can select the same animation frame, and a state function can perform operations other than selecting a pose. Identifying the frame currently displayed by the Knight is not sufficient to determine what the monster will do next.

Even the scheduled function describes only part of the monster's runtime state. While the Knight displays the final frame of an attack, for example, its scheduled continuation may already be the first running function. Furthermore, events such as receiving damage can redirect execution independently of the sequence's default continuations.

We can use a state machine model to reason about the Knight's behavior at both the high-level and state-function levels. We will develop a more complete account of its transitions and distributed runtime state in *The Complete Knight*.

## The Shared Monster AI

Much of the logic that determines what the Knight does is implemented outside `knight.qc`. The monster-specific state functions delegate these responsibilities to shared monster AI functions.

### Shared AI Functions

Consider two consecutive state functions from the Knight's running sequence:

```c
void()  knight_run2 =[  $runb2,     knight_run3 ] {ai_run(20);};
void()  knight_run3 =[  $runb3,     knight_run4 ] {ai_run(13);};
```

Both functions delegate running behavior to `ai_run()`, but specify different animation frames, continuations and requested movement distances. The Knight-specific code supplies parameters appropriate to the animation, while shared code handles pursuit and combat decisions. A call to `ai_run()` may result in a change of behavior rather than movement.

The following table identifies the nine distinct `ai_*` functions invoked directly from `knight.qc` and the chapters in which they are examined.

| Function | Source File | General Responsibility | Chapter |
|---|---|---|---|
| `ai_stand()` | `ai.qc` | Standing and waiting behavior. | Standing Idle |
| `ai_walk()` | `ai.qc` | Walking and patrolling behavior. | Walking and Patrolling |
| `ai_run()` | `ai.qc` | Pursuit and combat decisions. | Running and Chasing |
| `ai_turn()` | `ai.qc` | Turning and detecting enemies. | Not covered (unused by the Knight's ordinary behaviors) |
| `ai_painforward()` | `ai.qc` | Movement during a pain animation. | Taking Damage and Feeling Pain |
| `ai_charge()` | `fight.qc` | Facing and approaching an enemy during an attack. | Swinging a Sword |
| `ai_charge_side()` | `fight.qc` | Moving along an offset approach to an enemy. | Swinging a Sword |
| `ai_melee()` | `fight.qc` | Attempting to inflict melee damage. | Swinging a Sword |
| `ai_melee_side()` | `fight.qc` | Moving and attempting to inflict melee damage. | Swinging a Sword |

`ai_turn()` is included because it is called by the bowing sequence, not because it participates in the Knight's ordinary behaviors.

### Monster Behavior Callbacks

The shared game logic can also initiate monster-specific behaviors through registered behavior callbacks. For example, `monster_knight()` assigns the function `knight_run1` to the entity field `self.th_run`. Shared code can invoke or schedule the function referenced by `self.th_run` without having to know which kind of monster it is operating on. The registered callback identifies a behavior entry point, not the behavior currently being performed. We will examine the registration of these callbacks in the next chapter.

### Shared Code Is Not Always Generic

The separation between shared and monster-specific code is not complete. For example, `SightSound()` in `ai.qc` checks the Knight's classname when selecting its sight sound, and `CheckAttack()` in `fight.qc` has a special case that invokes `knight_attack()` to select between the Knight's attacks. Although the Knight has its own source file, some of its monster-specific logic is implemented in shared files.

## A Map of the Knight Implementation

Understanding the Knight requires following calls between its monster-specific code and the shared QuakeC game logic. The following source files are particularly relevant:

| Source File | Responsibilities Relevant to the Knight |
|---|---|
| `knight.qc` | Animation sequences, monster-specific actions, pain and death handlers, initialization. |
| `monsters.qc` | Shared monster initialization, activation and death-related events. |
| `ai.qc` | Perception, patrol routes, standing, walking, pursuit and target acquisition. |
| `fight.qc` | Attack selection and attack-related operations. |
| `combat.qc` | Damage processing and the invocation of pain and death handlers. |
| `defs.qc` | Shared entity fields, constants, globals and built-in function declarations. |
| `subs.qc` | Supporting functions used by the shared game logic. |

The shared AI functions are ordinary QuakeC functions, not engine built-ins. They implement game logic and use built-in functions such as `movetogoal()`, `walkmove()` and `traceline()` to interact with the game world. The engine also executes the monster's scheduled functions and handles physics and collision-related operations. The distinction between monster-specific code, shared game logic and engine services gives us a conceptual map of the implementation.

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

## Our Investigation of the Knight

The following chapters examine the mechanisms of the Knight in roughly the order in which they arise during an encounter. This is the order of our investigation, not a fixed sequence of events in the game.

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

## Chapter Summary

The Knight's implementation consists largely of behavior sequences that combine animation frames, scheduled continuations and game logic. Much of its intelligence is implemented in shared QuakeC functions, while registered behavior callbacks allow shared code to initiate monster-specific behaviors. Both the monster-specific and shared code rely on services provided by the engine. In the next chapter, we will begin tracing these mechanisms with `monster_knight()` and the initialization of a monster.
