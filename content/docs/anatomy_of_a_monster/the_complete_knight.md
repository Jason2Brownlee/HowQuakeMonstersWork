---
title: "The Complete Knight"
weight: 230
---

# The Complete Knight

The Knight's implementation can now be understood as a collection of cooperating mechanisms rather than a collection of individual functions.

We will bring these mechanisms together into a conceptual model of the monster's lifecycle, examine where its behavioral state resides, and establish a reference for investigating other monsters.

## The Complete Monster Lifecycle

At a high level, the Knight begins by standing or walking, hunts an enemy when one is acquired, and attacks when the relevant conditions are satisfied. Damage may interrupt these behaviors, initiating pain or death.

```mermaid
flowchart TD
    C["Creation and initialization"] -->|"Initial behavior"| I["Standing or walking"]
    I -->|"Enemy acquired"| H["Hunting"]
    H -->|"No living enemy to pursue"| I
    H -->|"Attack selected"| A["Attacking"]
    A -->|"Default completion"| H
    L["Any applicable living behavior"] -->|"Nonfatal damage; pain permitted"| P["Pain"]
    P -->|"Default completion"| H
    L -->|"Fatal damage"| D["Death"]
    D -->|"Normal death"| B["Corpse"]
    D -->|"Gibbing"| G["Head and gibs"]
```

*Figure: Illustrative high-level lifecycle of the Knight. All arrows in this overview denote conceptual transitions, not individual function calls. Nonfatal damage may initiate pain from any applicable living behavior; damage or activation may also initiate hunting. The detailed panels below explain the conditions, recovery paths and possible interruptions.*

The following four panels expand this overview. Solid directed arrows indicate immediate function calls unless otherwise labeled as control flow, external events or conceptual relationships. Dashed directed arrows indicate scheduled continuations or explicitly scheduled functions. The diagrams describe the ordinary single-player Knight, rather than every branch of the shared monster AI.

### Initialization, Standing and Patrolling

The Knight's two-phase initialization initiates standing or walking. Both behaviors can lead to hunting through target acquisition.

```mermaid
flowchart TD
    S["Creation: monster_knight()"] -. "walkmonster_start() schedules startup" .-> I["Deferred initialization"]
    I -->|"No patrol point: th_stand()"| A["Standing"]
    I -->|"Path corner found: th_walk()"| B["Walking"]
    A -. "Default sequence repeats" .-> A
    B -. "Default sequence repeats" .-> B
    A -->|"No enemy acquired; pause expires: th_walk()"| B
    B -- "Touch event at route end: t_movetarget() calls th_stand()" --> A
    A -->|"Successful FindTarget()"| F["FoundTarget()"]
    B -->|"Successful FindTarget()"| F
    U["Eligible monster_use()"] -. "Schedules FoundTarget()" .-> F
    F --> T["HuntTarget()"]
    T -. "Schedules th_run" .-> H["Hunting"]
```

*Figure: Initialization, standing, patrolling and acquisition of an enemy. The route-end transition is initiated by a touch event. An eligible use callback schedules `FoundTarget()` rather than invoking it immediately. Damage-induced enemy acquisition is shown in the nonfatal damage panel.*

### Hunting and Attacking

The shared running logic examines the enemy, considers attacks and requests movement when appropriate.

```mermaid
flowchart TD
    H["Hunting: running state function calls ai_run()"]
    H --> E{"Current enemy dead or absent?"}
    E -- "Yes" --> O{"Living previous enemy?"}
    O -- "Yes" --> R["Restore enemy; immediately call HuntTarget()"]
    O -- "No" --> M{"Movement target exists?"}
    M -->|"Yes: th_walk()"| W["Walking"]
    M -->|"No: th_stand()"| S["Standing"]
    E -- "No" --> A{"Ordinary attack selection succeeds?"}
    R -- "Continue the same ai_run() invocation" --> A
    A -- "No" --> G["Request goal-directed movement"]
    G -. "Ordinary running continuation; may be reset by HuntTarget()" .-> H
    A -- "Yes" --> K["knight_attack()"]
    K -->|"Viewing-position distance below 80"| X["Standing attack"]
    K -->|"Viewing-position distance at least 80"| Y["Running attack"]
    X -. "Final default continuation" .-> H
    Y -. "Final default continuation" .-> H
```

*Figure: Hunting and attack transitions. Arrows into decision nodes represent control flow within shared game logic. Attack selection includes visibility, the attack path and `RANGE_MELEE`. Both attack behavior sequences have a final default continuation of `knight_run1()`.*

When no living previous enemy is available, `ai_run()` can invoke `th_walk()` without explicitly restoring `goalentity` from `movetarget`. A return to walking does not by itself establish that the original patrol route resumes. The walking or standing entry point may itself immediately attempt target acquisition. The cooperative target-acquisition, pending-attack and sliding branches of `ai_run()` are omitted here.

### Transitions Caused by Nonfatal Damage

Nonfatal damage can change the Knight's enemy, initiate pain, or do both within the same invocation of `T_Damage()`.

```mermaid
flowchart TD
    A["Damage applied to living Knight: health remains above zero"]
    A -- "Control flow within T_Damage()" --> B{"Change of enemy permitted?"}
    B -- "Yes" --> C["Assign enemy; retain previous player enemy if applicable"]
    C --> D["FoundTarget()"]
    D --> E["HuntTarget()"]
    E -. "Establishes running continuation, subject to replacement" .-> R["Hunting"]
    E -- "Return to T_Damage()" --> P["knight_pain() via th_pain"]
    B -->|"No: existing enemy unchanged"| P
    P -- "Pain deadline not reached" --> N["No pain-induced scheduling change"]
    P -->|"Deadline permits; random below 0.85"| S["Short pain"]
    P -->|"Deadline permits; random at least 0.85"| L["Long pain"]
    S -. "Final default continuation" .-> R
    L -. "Final default continuation" .-> R
```

*Figure: Nonfatal damage and the pain response. Enemy reassignment may establish a running continuation that is subsequently replaced by the pain callback. If the pain deadline prevents a pain response, the continuation already established at that point remains intact.*

Both pain behavior sequences default to `knight_run1()`, rather than restoring the interrupted continuation. The running logic then examines the enemy and selects an appropriate course of action. A pain sequence may itself be interrupted by damage under applicable conditions.

### Transitions Caused by Fatal Damage

Fatal damage invokes the shared death-processing logic rather than the ordinary pain callback.

```mermaid
flowchart TD
    A["Damage applied to living Knight: health at or below zero"] --> B["Killed()"]
    B -->|"Before death callback"| U["monster_death_use()"]
    B -->|"th_die()"| C["knight_die()"]
    C -->|"Health below -40"| G["ThrowHead() and ThrowGib() calls"]
    C -->|"Normal death; random below 0.5"| D["First death sequence"]
    C -->|"Normal death; random at least 0.5"| E["Second death sequence"]
    G -- "Resulting entity configuration" --> H["Bouncing head; separate gib entities"]
    D -. "Default sequence progresses" .-> I["knight_die10(): corpse"]
    E -. "Default sequence progresses" .-> J["knight_dieb11(): corpse"]
    I -. "Self-repeating continuation" .-> I
    J -. "Self-repeating continuation" .-> J
```

*Figure: Fatal damage and the Knight's death response. Both normal death sequences reach a self-repeating final state function. Gibbing instead replaces the ordinary body representation and disables the previous think schedule. Neither outcome returns to hunting through its ordinary continuation.*

### A Conceptual Model, Not a Literal State Machine

These diagrams describe a conceptual finite state machine at the level of high-level behaviors. The source defines neither a centralized state-dispatch function nor a complete enumeration of these behaviors. A conceptual state may encompass many state functions, and its transitions may arise from immediate calls, deferred execution or external events. The diagrams group these mechanisms without implying that the game code implements the diagrams literally.

## Where Behavioral State Resides

There is no single entity field that completely describes what a monster is doing. Its current appearance, scheduled execution, behavior callbacks and other runtime state must be interpreted together.

### Different Levels of State

| Concept | Representation | Meaning |
|---|---|---|
| Animation frame | `frame` | The currently selected pose of the model. |
| Scheduled function | `think`, `nextthink` | The function designated for subsequent execution and its scheduled time. |
| High-level behavior | A conceptual grouping of related operations | An activity such as standing, hunting or attacking, not an explicit state value in the source. |
| Registered behavior callback | Fields such as `th_run` and `th_pain` | A function reference through which shared game logic can initiate a particular behavior. |

For example, when target acquisition succeeds during `knight_stand4()`, `HuntTarget()` schedules `knight_run1()` without immediately selecting a running animation frame. The Knight can still display `$stand4` while its next scheduled function belongs to the running behavior sequence.

The registered running behavior callback, `th_run`, refers to `knight_run1` even when the Knight is standing, attacking or reacting in pain. Unlike `think`, it identifies a behavior entry point rather than the function currently scheduled for execution. This separation lets shared game logic initiate a monster-specific behavior without knowing which state function the monster last executed.

### Runtime State Within the Entity

The following fields describe the Knight's appearance, execution schedule, relationships, physical condition and available callbacks.

| Role | Representative entity fields |
|---|---|
| Appearance and selected animation frame | `model`, `frame` |
| Scheduled execution | `think`, `nextthink` |
| Registered behavior callbacks | `th_stand`, `th_walk`, `th_run`, `th_melee`, `th_missile`, `th_pain`, `th_die` |
| Enemy relationships | `enemy`, `oldenemy` |
| Movement goals and targets | `goalentity`, `movetarget` |
| Map-defined relationships | `target`, `targetname`, `spawnflags` |
| Position and orientation | `origin`, `angles`, `ideal_yaw`, `yaw_speed`, `view_ofs` |
| Physical condition | `mins`, `maxs`, `solid`, `movetype`, `flags`, `velocity` |
| Damage and health | `health`, `takedamage` |
| Timing information | `pausetime`, `pain_finished`, `attack_finished`, `search_time`, `show_hostile` |
| Engine-facing event callbacks | `touch`, `use` |

Some fields are relatively stable, such as the registered behavior callbacks. Others, including `frame`, `think`, `origin` and `health`, change during play. Entity references such as `enemy` and `goalentity` also make the Knight's behavior dependent on the current properties of other entities.

### Runtime State Outside the Entity

Shared monster AI also uses global variables and information supplied by the engine. These are not persistent fields belonging to an individual monster.

| Role | Shared globals or other information | Location |
|---|---|---|
| Enemy information calculated by `ai_run()` | `enemy_vis`, `enemy_infront`, `enemy_range`, `enemy_yaw` | `fight.qc` |
| Requested movement distance used by running logic | `movedist` | `defs.qc` |
| Shared sight signal | `sight_entity`, `sight_entity_time` | `ai.qc` |
| Entity context and game conditions | `self`, `other`, `world`, `time`, `skill`, game mode | Shared game state |
| Spatial queries, movement and physics | Map geometry, collision conditions, properties of other entities | Engine and game world |
| Random choices | Results of random-number generation | Engine services |

The enemy-related globals and `movedist` provide temporary information for shared AI operations and may be overwritten by another invocation. The shared sight signal serves a different purpose: it persists across monster invocations so that another monster may consider the recently alerted entity during target acquisition.

Inspecting a monster's entity fields therefore provides only part of the information needed to predict the outcome of its next function invocation.

### What About `attack_state`?

The shared monster AI examines the `attack_state` entity field, but this is not a complete representation of a monster's high-level behavior. The Knight does not explicitly assign attack-state constants in its ordinary behavior sequences; `knight_attack()` immediately invokes the entry point of the selected attack rather than assigning `AS_MELEE` to indicate that a sword swing is underway. We will investigate the use of `attack_state` for pending attacks and sliding movement when studying other monsters.

## A Reference to the Shared Monster AI

The following table identifies the principal shared monster AI and supporting game logic encountered during our investigation of the Knight. It is organized by responsibility rather than source-file order, with references to the chapters that explain each mechanism in detail.

| Behavior or operation | Principal functions | Source file | Relevant chapter |
|---|---|---|---|
| Two-phase initialization | `walkmonster_start()`, `walkmonster_start_go()` | `monsters.qc` | Creating and Starting a Monster |
| Activation by another entity | `monster_use()` | `monsters.qc` | Creating and Starting a Monster |
| Standing and pause deadline | `ai_stand()` | `ai.qc` | Standing Idle |
| Walking | `ai_walk()` | `ai.qc` | Walking and Patrolling |
| Patrol point setup and progression | `path_corner()`, `movetarget_f()`, `t_movetarget()` | `ai.qc` | Walking and Patrolling |
| Target acquisition | `FindTarget()` | `ai.qc` | Finding an Enemy |
| Perception tests | `range()`, `visible()`, `infront()` | `ai.qc` | Finding an Enemy |
| Enemy acquisition response and shared sight signal | `FoundTarget()`, `SightSound()` | `ai.qc` | Waking Up and Hunting |
| Preparing to hunt | `HuntTarget()` | `ai.qc` | Waking Up and Hunting |
| Attack cooldown | `SUB_AttackFinished()` | `subs.qc` | Waking Up and Hunting; Deciding to Attack |
| Pursuit and enemy recovery | `ai_run()` | `ai.qc` | Running and Chasing |
| Attack dispatch | `CheckAnyAttack()` | `ai.qc` | Deciding to Attack |
| Generic attack eligibility and selection | `CheckAttack()` | `fight.qc` | Deciding to Attack |
| Facing and charging during an attack | `ai_face()`, `ai_charge()`, `ai_charge_side()` | `fight.qc` | Swinging a Sword |
| Melee damage attempts | `ai_melee()`, `ai_melee_side()` | `fight.qc` | Swinging a Sword |
| Damage-path checks | `CanDamage()` | `combat.qc` | Swinging a Sword |
| Damage processing, enemy reassignment and pain dispatch | `T_Damage()` | `combat.qc` | Taking Damage and Feeling Pain |
| Movement during pain | `ai_painforward()` | `ai.qc` | Taking Damage and Feeling Pain |
| Death processing and death callback dispatch | `Killed()` | `combat.qc` | Dying |
| Death-triggered map events | `monster_death_use()` | `monsters.qc` | Dying |
| Target activation | `SUB_UseTargets()` | `subs.qc` | Dying |
| Obituary processing | `ClientObituary()` | `client.qc` | Dying |
| Head and gib effects | `ThrowHead()`, `ThrowGib()` | `player.qc` | Dying |
| Null callbacks and entity removal | `SUB_Null()`, `SUB_Remove()` | `subs.qc` | Dying |

Not every function in a shared source file is reusable across monsters. For example, `knight_attack()` in `fight.qc` implements the Knight's particular attack-selection policy, while `SightSound()` in `ai.qc` contains monster-specific branches.

The table lists QuakeC functions, not engine built-in functions. Operations such as `checkclient()`, `traceline()`, `ChangeYaw()`, `walkmove()` and `movetogoal()` are provided by the engine; their roles are examined in *Finding an Enemy*, *Walking and Patrolling*, and *Running and Chasing*. The engine's execution of state functions and scheduled thinking is covered in *Thinking, Time and Animation*.

## What Makes the Knight a Monster?

The Knight's implementation combines animation, game logic and physical operations. Its model provides the animation frames, but it is the state functions that coordinate their selection with the execution of game logic. Each state function selects an animation frame, establishes a default continuation and performs any associated operations. A running state function, for example, may request movement, while an attack state function may attempt to damage an enemy.

Shared monster AI allows these operations to depend on the condition of the game world. Functions such as `FindTarget()`, `ai_run()` and `CheckAttack()` examine available information and determine whether to acquire an enemy, continue pursuit or initiate an attack. Registered behavior callbacks allow shared logic to initiate monster-specific behaviors. The same running state function can therefore produce different outcomes on successive invocations.

The engine supplies the execution environment and physical services. It invokes scheduled functions and event callbacks, and implements built-in functions for movement, collision-related queries and other operations requested by the game code. The decisions about when to pursue or attack reside in QuakeC.

Behavior is also interruptible. Events such as contact with a patrol point, activation or damage can change the entity's runtime state and replace its scheduled continuation. An attack need not finish before a pain response or death begins.

These mechanisms cooperate without a centralized behavioral controller. Runtime state is distributed across entity fields, shared globals and the game world. The Knight's recognizable behaviors emerge from the repeated execution of state functions, decisions made by shared and monster-specific game logic, and responses to events.

## What Would Another Melee Monster Require?

Our understanding of the Knight gives us a useful starting point for considering another ordinary walking melee monster.

We would not necessarily need to implement target acquisition, general pursuit, damage processing or engine movement again. Much of that behavior is already available through shared monster AI and shared game logic.

The monster-specific code would nevertheless need to establish the properties and behaviors that distinguish the new monster.

| Component | What might differ from the Knight |
|---|---|
| Resources | Model, animation frames and sounds |
| Physical properties | Bounding box, health and other entity properties |
| Standing, walking and running | Behavior sequences and requested movement distances |
| Melee attacks | Attack variants, movement, timing of damage attempts and damage calculation |
| Pain response | Available sequences, selection conditions and pain deadline |
| Death response | Death sequences, physical changes and effects |
| Spawn function | Classname-specific setup and behavior callback registration |

A new monster need not have the same number of state functions or the same attack variants. Its state functions can call appropriate shared helpers, or implement different operations when required.

The following table identifies some of the operations that can potentially be reused by a conventional walking melee monster.

| Shared operation | Representative functions |
|---|---|
| Two-phase initialization | `walkmonster_start()`, `walkmonster_start_go()` |
| Standing and patrolling | `ai_stand()`, `ai_walk()` |
| Enemy acquisition | `FindTarget()`, `FoundTarget()` |
| Hunting | `HuntTarget()`, `ai_run()` |
| Attack eligibility | `CheckAnyAttack()`, `CheckAttack()` |
| Applicable melee helpers | `ai_charge()`, `ai_melee()`, `ai_melee_side()` |
| Damage and death processing | `T_Damage()`, `Killed()` |

There are also places where adding or customizing a monster may require changes to shared code. The Knight illustrates this directly. Its sight sound is selected by a classname test in `SightSound()`, and its special choice between standing and running attacks is reached through a classname test in `CheckAttack()`.

A new monster using the generic melee branch may simply register its own `th_melee` callback, whereas one requiring a distinct selection policy may need additional logic. Registering a new monster's callbacks does not automatically supply all monster-specific decisions.

This completes our study of the Knight and establishes a reference for the rest of the book. We can now investigate other monsters by identifying which of these mechanisms they reuse, which they extend, and which require a different approach. In the next part, we will concentrate on those differences rather than repeat the ordinary monster lifecycle.

## Summary

The Knight's behavior emerges from the cooperation of monster-specific state functions, shared monster AI, scheduled thinking, entity fields, and event-driven execution. These mechanisms coordinate animation with decisions, movement, combat, and responses to changes in the game world without requiring a centralized behavioral controller.

Much of this implementation is shared by other monsters. We can now investigate those monsters by identifying the mechanisms they reuse, the mechanisms they extend, and the additional code responsible for their distinctive behaviors.

This is the starting point for our investigation beyond the Knight.
