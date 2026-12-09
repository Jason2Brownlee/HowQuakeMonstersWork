---
title: "How Quake Monsters Work"
weight: 90
---

# How Quake Monsters Work

A Knight runs toward its enemy and swings its sword. An Ogre alternates between pursuing its enemy, attacking with its chainsaw and throwing grenades. A Fiend can leave the ground and inflict damage through contact with another entity. Despite these differences, the monsters share much of the same implementation.

The architecture of an ordinary Quake monster brings together monster-specific behavior callbacks and state functions, shared monster AI, shared game logic and the engine. This chapter examines how these parts cooperate, where runtime state resides, how decisions become actions, and how the resulting architecture supports the design of other monsters. The unusual monsters and bosses illustrate departures from this architecture rather than defining it.

## The Organization of Monster Code

A monster is an entity configured with properties and functions that give it a particular appearance, physical presence and set of behaviors. Its implementation is distributed across the game code and the engine. No single function is responsible for everything it does.

The monster-specific code typically establishes the monster's physical properties, precaches its resources and registers its behavior callbacks. It defines behavior sequences for activities such as standing, running, attacking and dying. These sequences determine much of what distinguishes one monster from another: the timing of its actions, the movement distances it requests, the sounds it plays and the attacks it performs.

Shared monster AI implements operations and decisions used by multiple monsters, including target acquisition, hunting and attack selection. Shared game logic provides more general mechanisms, such as damage processing and the activation of map targets. The principal files divide these responsibilities as follows.

| Source File | Principal Responsibilities |
|---|---|
| Individual monster files | Configuration, behavior sequences and individual responses |
| `monsters.qc` | Common initialization, activation and death-related operations |
| `ai.qc` | Target acquisition, hunting, pursuit and attack dispatch |
| `fight.qc` | Attack selection and shared attack operations |
| `combat.qc` | Damage processing and death handling |
| `subs.qc` | Common operations, including attack timing and target activation |

These boundaries are not strict. `CheckAnyAttack()` in `ai.qc` dispatches to several monster-specific attack selectors, some of which are implemented in individual monster files. `CheckAttack()` in `fight.qc` contains special handling for the Knight, while `combat.qc` contains exceptions associated with particular monsters. Monster-specific code is not confined to monster-specific files.

The engine executes the compiled QuakeC program and provides built-in functions for interacting with the game world. The division of responsibility is particularly apparent in pursuit: the game code establishes an enemy and a movement goal, while the engine implements the movement attempts and collision-related operations requested through `movetogoal()`. We examine this boundary in [*Running and Chasing*](../anatomy_of_a_monster/running_and_chasing.md).

Execution does not proceed exclusively from monster-specific code to shared code and then to the engine. Shared functions invoke monster-specific behavior callbacks, and the engine invokes QuakeC functions through scheduled thinking and touch callbacks. Built-in functions can themselves cause further game code to execute. A monster's implementation is therefore better understood in terms of cooperation between these parts than as a strict hierarchy of software layers.

## Where Monster State Lives

The runtime state of a monster is distributed across its entity fields and other relevant game state. The following table groups representative fields by their responsibilities. These groups describe how the fields are used; they are not separate data structures in the implementation.

| Aspect | Representative Entity Fields |
|---|---|
| Physical condition | `origin`, `angles`, `velocity`, `movetype`, `solid`, `flags` |
| Health and damage eligibility | `health`, `takedamage` |
| Relationships | `enemy`, `oldenemy`, `goalentity`, `movetarget` |
| Visual presentation | `model`, `frame` |
| Registered behaviors | `th_stand`, `th_walk`, `th_run`, `th_melee`, `th_missile`, `th_pain`, `th_die` |
| Scheduled execution | `think`, `nextthink` |
| Combat decisions and timing | `attack_state`, `attack_finished`, `pain_finished` |
| Other timing-related information | `pausetime`, `search_time`, `show_hostile` |

Three fields illustrate why there is no single value that describes everything a monster is doing. The Knight registers `knight_run1` in `th_run`, identifying how its running behavior can be initiated. Its `frame` field identifies the currently selected animation frame. Its `think` field identifies the function that will be invoked at the time specified by `nextthink`, provided that thinking remains scheduled.

During an uninterrupted invocation of `knight_run2()`, the selected animation frame becomes `$runb2` and the default continuation becomes `knight_run3`. If the function's body does not replace the continuation, and no other operation changes it, the engine will subsequently invoke `knight_run3()`. The registered `th_run` callback remains `knight_run1` throughout. It may retain this value even while the Knight is attacking or dying.

The distinctions matter when inspecting a monster during execution. A running animation frame does not establish that another running state function is scheduled. A registered running behavior callback does not establish that the monster is currently running. Even `attack_state`, used by the shared running logic, describes only a particular aspect of combat behavior rather than the monster's complete runtime state. See [*Thinking, Time and Animation*](../the_foundations/thinking_time_and_animation.md) and [*The Ogre: Choosing Between Attacks*](../beyond_the_knight/the_ogre_choosing_between_attacks.md).

Some of the information influencing a monster resides outside its entity. The global variables `time` and `skill` affect decisions, and the shared sight signal permits information to pass between monsters. The variables `enemy_vis`, `enemy_range`, `enemy_yaw` and `movedist` are shared temporary values used by the AI functions, not independently maintained fields of each monster. The state of other entities and the results of engine spatial queries also influence its decisions.

Understanding a monster at a particular instant may therefore require examining its own fields, the executing function and the surrounding game state.

## How Monster Behavior Executes

State functions provide much of the structure for ongoing monster behavior. Each can select an animation frame, establish a default continuation and perform game logic. The following three state functions, from `knight.qc`, `soldier.qc` and `ogre.qc`, illustrate the common organization of their running behaviors.

From `knight.qc`:

```c
void()    knight_run2    =[    $runb2,        knight_run3    ] {ai_run(20);};
```

From `soldier.qc`:

```c
void()    army_run2    =[    $run2,        army_run3    ] {ai_run(15);};
```

From `ogre.qc`:

```c
void() ogre_run2    =[    $run2,        ogre_run3    ] {ai_run(12);};
```

Each monster selects one of its own animation frames and establishes a continuation within its own running sequence. All three invoke `ai_run()`, supplying different requested movement distances: 20, 15 and 12 game-world units, respectively. These arguments do not guarantee movement of those distances. The shared function may choose another behavior instead, and a movement attempt may be obstructed or redirected.

The state functions coordinate animation with AI operations without requiring a separate recurring AI function for each monster. The animation frame does not cause movement; the game logic associated with the state function makes the movement request.

When the engine invokes a scheduled function, that function can schedule another invocation. Control eventually returns to the engine, which processes the game world and other entities. The ordinary server processing loop, `SV_Physics()` in `sv_phys.c`, processes entities in turn. `SV_RunThink()` invokes an entity's scheduled function when its think time is eligible, clearing `nextthink` before the invocation. The state-function instruction `OP_STATE` in `pr_exec.c` establishes the next think time and continuation when a state function executes.

Each monster has its own `think` and `nextthink` fields, permitting behavior sequences to progress independently in game time. The think-time offsets established during initialization can distribute their invocations across engine frames. Monsters do not require separate threads of execution to exhibit apparently simultaneous behaviors.

![Two monsters with interleaved scheduled state-function invocations, each maintaining its own default continuation, against a common game-time axis.](/figures/interleaved-thinking.svg)

*Figure: Interleaved scheduled thinking for a Knight and a Grunt. Dashed arrows represent their default continuations. The execution order and relative offsets are illustrative, not measured; engine frame boundaries, other entity processing and interruptions are omitted.*

A behavior sequence can continue through its default continuations, invoke another behavior entry point immediately, or replace its scheduled function. There need not be a separate assignment declaring that the monster has entered a new high-level behavior. Changing the scheduled continuation can redirect its subsequent thinking, while immediately calling a state function can also change its selected animation frame during the current invocation.

## How Decisions Become Actions

The shared monster AI functions provide recurring opportunities to make decisions. `ai_stand()` and `ai_walk()` invoke `FindTarget()` to attempt target acquisition, while `ai_run()` evaluates the monster's circumstances and can select an attack or request movement. These decisions occur when the relevant functions execute, not through a separate process continuously evaluating every possible behavior.

Behavior callbacks connect these shared decisions with monster-specific implementations. Consider the following excerpt from `HuntTarget()` in `ai.qc`:

```c
self.goalentity = self.enemy;
self.think = self.th_run;
self.ideal_yaw = vectoyaw(self.enemy.origin - self.origin);
self.nextthink = time + 0.1;
```

The shared function establishes the enemy as the movement goal, sets the desired yaw and schedules the registered running behavior callback. It need not know which running sequence belongs to the monster. The corresponding spawn functions establish that information.

| Monster | Function Assigned to `th_run` |
|---|---|
| Knight | `knight_run1` |
| Grunt | `army_run1` |
| Ogre | `ogre_run1` |
| Fiend | `demon1_run1` |
| Scrag | `wiz_run1` |
| Vore | `shal_run1` |

Assigning `self.think = self.th_run` schedules the appropriate function when accompanied by a think time. Calling `self.th_run()` instead would initiate that behavior immediately. Other behavior callbacks, such as `th_walk`, are invoked immediately in the shared monster AI. The complete hunting setup, including its attack cooldown, is examined in [*Waking Up and Hunting*](../anatomy_of_a_monster/waking_up_and_hunting.md).

Selecting an attack and performing its actions are also distinct. The attack-selection logic may invoke an attack behavior entry point immediately or establish a pending attack through `attack_state`. Once an attack behavior sequence begins, its state functions determine when to turn, move, play sounds, attempt damage or create a projectile.

The Knight provides a short example of the immediate selection path. Its running sequence invokes `ai_run()`, which can dispatch through `CheckAnyAttack()` and `CheckAttack()` to `knight_attack()`. That function chooses an attack sequence. In the standing attack, `knight_atk6()` later invokes `ai_melee()`, which may call `T_Damage()` if the enemy remains within melee reach.

```mermaid
flowchart TD
    accTitle: From attack decision to damage attempt
    accDescr: A Knight running state calls shared attack-selection functions, which enter its standing attack. Scheduled continuations lead to a state function that can attempt melee damage.
    A["knight_run2()"] --> B["ai_run()"]
    B --> C["CheckAnyAttack()"]
    C --> D["CheckAttack()"]
    D --> E["knight_attack()"]
    E -->|standing attack chosen| F["knight_atk1()"]
    F -.->|through intervening states| G["knight_atk6()"]
    G --> H["ai_melee()"]
    H -->|if eligible| I["T_Damage()"]
    classDef specific fill:#eaf2fb,stroke:#54759a,color:#18334e;
    classDef shared fill:#f4f5f6,stroke:#73808b,color:#23313d;
    class A,E,F,G specific;
    class B,C,D,H,I shared;
```

*Figure: A representative path from attack selection to a damage attempt by the Knight. Solid arrows are immediate function calls; the dashed arrow summarizes several scheduled continuations. Alternative attack choices, other calls within the state functions and possible interruptions are omitted.*

Other attacks distribute their operations differently. The Grunt's shotgun attack uses immediate spatial queries, while the Vore creates a projectile that schedules its own `ShalHome()` function and registers a touch callback. The projectile's subsequent movement and damage are not simply further steps in the Vore's attack behavior sequence. These mechanisms are examined in [*The Grunt: Shooting at the Player*](../beyond_the_knight/the_grunt_shooting_at_the_player.md) and [*The Vore: Homing Projectiles*](../beyond_the_knight/the_vore_homing_projectiles.md).

The common architecture accommodates all these attacks because it does not prescribe what an attack behavior must do. It provides mechanisms for selecting the behavior, executing it over time and interacting with the game world.

## Responding to Events

Scheduled thinking is not the only means by which monster-related code executes. A monster may come into contact with a patrol point, be activated by another entity, receive damage or collide with something during a leap. Each can cause game logic to execute outside the monster's scheduled thinking.

Engine and game code callbacks have different roles in these interactions. The engine invokes touch callbacks during contact processing, for example through `SV_TouchLinks()` or `SV_Impact()`. Use callbacks are invoked by game logic such as `SUB_UseTargets()`. Pain and death callbacks are invoked by shared damage-processing functions, not directly by the engine.

| Event | Representative Function | Possible Consequence |
|---|---|---|
| Contact with a patrol point | `t_movetarget()` | Change movement target or begin standing |
| Activation by another entity | `monster_use()` | Assign an enemy and schedule `FoundTarget()` |
| Nonfatal damage | `T_Damage()` | Change enemy or initiate pain behavior |
| Fatal damage | `Killed()` | Initiate death behavior and activate map targets |
| Contact during a leap | `Demon_JumpTouch()` | Inflict damage or change the leap behavior |

An event handler operates on the same entity fields used by the monster's scheduled functions. It can therefore redirect behavior without waiting for a behavior sequence to finish. For example, if a monster receives damage during an attack and its pain callback invokes a pain state function, the new state function replaces the scheduled attack continuation. There is no separate operation to cancel the attack sequence, nor a general mechanism that automatically resumes an interrupted sequence where it left off.

Receiving damage does not necessarily initiate a pain sequence. `T_Damage()` may also change the monster's enemy and invoke `FoundTarget()`, which can schedule a different continuation independently of the pain response. The circumstances under which these changes occur are examined in [*Taking Damage and Feeling Pain*](../anatomy_of_a_monster/taking_damage_and_feeling_pain.md).

Such interruptions need not occur between separate invocations of the monster's scheduled functions. Movement can cause a touch callback to execute before the movement operation returns. Event-driven execution in this context does not imply concurrent QuakeC execution or the cancellation of the currently executing function. Once an immediately invoked handler returns, its caller can continue executing.

Monsters also initiate events that affect other entities. Their attacks cause damage, movement can activate triggers, and death can activate map targets through `monster_death_use()`. Their behavior is consequently part of the interaction of many entities rather than an isolated sequence of decisions. We explore some of the resulting interactions in [*Difficulty, Infighting and Emergent Behavior*](difficulty_infighting_and_emergent_behaviour.md).

## Familiar Programming and AI Patterns

The implementation can be understood in terms of several familiar programming and game AI concepts. These are interpretations of the code, not necessarily distinct abstractions provided by QuakeC or subsystems of the game.

### Finite State Machines

A finite state machine is a useful model of monster behavior. At one level, states represent high-level behaviors such as standing, hunting, attacking and reacting to damage. At another level, individual state functions establish continuations and perform operations associated with more specific executable states.

Neither view requires the implementation to contain an explicit enumeration of high-level behaviors or a centralized state-dispatch function. Instead, a continuation is represented directly by a function reference, and transitions are implemented through function calls and assignments. Entity fields such as `attack_state` represent additional aspects of runtime state and can influence these transitions.

A default continuation graph captures part of this organization, but not all the transitions that can occur during execution. The body of a state function and subsequent events can change the scheduled continuation. The conceptual state machine in [*The Complete Knight*](../anatomy_of_a_monster/the_complete_knight.md) provides an overview of these changes for one monster.

### Polymorphism

Behavior callbacks provide a form of polymorphism through function-valued entity fields. A shared function can invoke different implementations of the same behavior depending on the entity it operates upon. The spawn function establishes these implementations when it registers the callbacks.

This is not a class hierarchy or a language-level virtual method mechanism. The entity's classname identifies a kind of entity, while its function-valued fields identify particular functions. Assigning a classname does not establish the corresponding behavior callbacks. The relationships are configured explicitly by game code.

### Event-Driven Programming

Monster execution combines scheduled thinking with event-driven execution. The engine invokes scheduled functions and touch callbacks, while the game code invokes other callbacks when particular circumstances arise. Runtime state persists between these invocations and can be modified by any of the applicable handlers.

There is no need for a central monster event queue to explain these interactions. The engine's entity processing and ordinary function calls account for the mechanisms examined here.

### Rule-Based Decision-Making

Monster decisions are predominantly expressed through direct conditional logic. The presence of an enemy, its visibility, its range category, applicable timing restrictions and random choices influence the operations selected by the executing function.

The rules are distributed among shared monster AI and monster-specific code. They do not constitute a separate rule engine, a behavior tree or a general-purpose planning system.

### Goal-Directed Movement

The game code selects movement goals, but ordinary pursuit does not construct a complete navigation route. The engine's movement implementation, particularly `SV_MoveToGoal()` and `SV_NewChaseDir()` in `sv_move.c`, attempts movement steps and performs local directional search when appropriate.

This differs from following a predefined patrol route, in which a sequence of destinations is specified by relationships between map entities. Ordinary pursuit uses neither a navigation mesh nor a global route-planning algorithm.

## Architectural Trade-Offs

The organization of Quake's monsters has several practical advantages and limitations. These follow from the implementation; they need not have been explicitly intended or documented as design decisions.

### Simplicity and Reuse

A short state function can specify an animation frame, a continuation and a call to shared monster AI. This representation makes individual behavior sequences relatively easy to inspect. Many of the operations necessary to support an ordinary monster need not be implemented separately for each monster.

Behavior callbacks support variation in the opposite direction: shared functions can initiate individual monster behaviors without containing their implementations. The common damage-processing functions also allow players, monsters, weapons and projectiles to interact using the same underlying mechanisms.

### Responsiveness and Timing

A monster can reconsider its circumstances each time an applicable AI function executes. External events can redirect its behavior between scheduled invocations or during an operation that invokes further game code.

Responsiveness is nevertheless constrained by where decisions are made. An attack behavior sequence may contain fewer opportunities to reconsider an enemy than an ordinary running sequence. Attack cooldowns and pain deadlines restrict particular responses. The timing and distribution of decisions are properties of the code actually executed, rather than of a universal AI update rate.

### Coupling Between Animation and Behavior

State functions associate gameplay operations with particular animation frames. This makes it straightforward to coordinate the visible swing of a sword with a damage attempt or the movement of a monster with a particular pose.

It also means that changes to behavior sequences can have effects beyond appearance. Adding state functions can extend the duration of a sequence; moving a damage attempt to another state function can change its timing; modifying requested movement distances can change how a monster moves; and changing where `ai_run()` is invoked can change how frequently decisions are reconsidered. Changing model frames alone need not have these effects, but changing the code that selects them may.

### Special Cases and Extensibility

Behavior callbacks provide a way to introduce new implementations without rewriting shared decisions. Not all variation is represented by callbacks, however. `CheckAnyAttack()` dispatches to specialized attack selectors using classname comparisons, and `SightSound()` uses similar comparisons to select sight sounds. Adding a monster that requires these mechanisms may therefore require changes to shared source files as well as the creation of monster-specific code.

Local directional search presents another trade-off. It supports pursuit without requiring a complete route through the level, but provides no general means of planning a sequence of movements around complex obstacles. A series of locally successful movement decisions need not lead to the movement goal.

### Debugging

The simplicity of an individual state function does not guarantee that its execution is easy to predict. A function can invoke shared monster AI, which can invoke another state function. A movement request can cause a touch callback, and damage originating from another entity can replace a continuation. Shared temporary values also create dependencies that are not apparent from the fields of one monster.

When investigating an unexpected behavior, it is useful to distinguish the function executing now, the animation frame selected, the scheduled function, the entity context and the event or decision that last changed them. The default continuations provide a starting point for the investigation, not a complete record of runtime execution.

## Designing a New Monster

The architecture suggests the responsibilities involved in designing an ordinary new monster. Consider a monster with a new appearance and attack but conventional ground movement. Much of its target acquisition, hunting, pursuit and damage processing can potentially be reused. Its distinctive behavior is primarily established through its configuration, registered callbacks and behavior sequences.

The spawn function must establish the relevant resources and entity properties, register the appropriate behavior callbacks, and select an initialization mechanism. The standing, walking and running sequences must provide suitable opportunities for shared monster AI to execute. The attack-selection logic must be able to initiate the intended attacks, and the attack sequences must implement their effects and arrange appropriate subsequent behavior.

Pain and death callbacks determine how the monster responds when shared damage-processing logic invokes them. Their implementation may reuse existing mechanisms or introduce special behavior, as the Zombie demonstrates. If the monster needs unusual movement, specialized attack selection or other classname-specific treatment, the existing shared logic may also need to be extended.

The following table identifies the responsibilities and the relevant explanations in this book. It is a guide to the existing implementation, rather than a prescription that every monster must implement every behavior.

| Responsibility | Existing Code to Consult | Chapter |
|---|---|---|
| Configuration and initialization | `monster_knight()`, `walkmonster_start()` | [*Creating and Starting a Monster*](../anatomy_of_a_monster/creating_and_starting_a_monster.md) |
| Standing and patrolling | `ai_stand()`, `ai_walk()` | [*Standing Idle*](../anatomy_of_a_monster/standing_idle.md), [*Walking and Patrolling*](../anatomy_of_a_monster/walking_and_patrolling.md) |
| Target acquisition and hunting | `FindTarget()`, `FoundTarget()`, `HuntTarget()` | [*Finding an Enemy*](../anatomy_of_a_monster/finding_an_enemy.md), [*Waking Up and Hunting*](../anatomy_of_a_monster/waking_up_and_hunting.md) |
| Pursuit | `ai_run()`, `movetogoal()` | [*Running and Chasing*](../anatomy_of_a_monster/running_and_chasing.md) |
| Attack selection | `CheckAnyAttack()`, `CheckAttack()` | [*Deciding to Attack*](../anatomy_of_a_monster/deciding_to_attack.md), [*The Ogre: Choosing Between Attacks*](../beyond_the_knight/the_ogre_choosing_between_attacks.md) |
| Attack execution | State functions, `ai_melee()` and other attack functions | [*Swinging a Sword*](../anatomy_of_a_monster/swinging_a_sword.md), [*Beyond the Knight*](../beyond_the_knight/_index.md) (part) |
| Damage and pain | `T_Damage()`, `th_pain` | [*Taking Damage and Feeling Pain*](../anatomy_of_a_monster/taking_damage_and_feeling_pain.md), [*The Zombie: Falling Down and Getting Up*](../beyond_the_knight/the_zombie_falling_down_and_getting_up.md) |
| Death | `Killed()`, `th_die` | [*Dying*](../anatomy_of_a_monster/dying.md) |
| Alternative movement | Leap, flying and swimming implementations | [*The Fiend: Leaping at the Player*](../beyond_the_knight/the_fiend_leaping_at_the_player.md), [*The Scrag: Flying and Strafing*](../beyond_the_knight/the_scrag_flying_and_strafing.md), [*Unusual Monsters*](unusual_monsters.md) |
| Interactions and difficulty | Shared combat and monster AI | [*Difficulty, Infighting and Emergent Behavior*](difficulty_infighting_and_emergent_behaviour.md) |

A programmer who understands these responsibilities can decide which existing mechanisms to reuse, which behavior callbacks and sequences to implement, and where a new monster requires changes to the common architecture. Implementing a new monster need not involve implementing a new AI system.

### Modifying an Existing Monster

Consider how we might modify the Knight now that we understand its implementation.

Increasing its health requires changing a field assignment in `monster_knight()`. Changing its running speed requires examining the movement distances supplied to `ai_run()` by its running state functions. Changing when it attempts to inflict damage requires modifying its attack behavior sequences.

Other changes require looking beyond `knight.qc`. The choice between the Knight's two attacks is implemented by `knight_attack()` in `fight.qc`. Its melee damage calculation is implemented by shared attack functions. Modifying those shared functions may therefore affect other monsters as well.

Adding a ranged attack would require more than registering a `th_missile` callback. The attack-selection logic must be able to select it, the attack behavior must implement its effects, and its state functions must arrange for subsequent behavior.

The same approach applies when investigating an unfamiliar monster, including one implemented by a third-party modification. Begin with its spawn function, identify its registered behavior callbacks, examine the associated behavior sequences, and follow their calls into shared game logic.

Pay particular attention to assignments to `think`, `nextthink`, `enemy` and `attack_state`, as well as touch callbacks and other event handlers that can change behavior independently of scheduled thinking.

Once these relationships are understood, the individual state functions become relatively easy to interpret. The challenge is understanding how they cooperate, what initiates them, and what can interrupt them.

## The Complete Monster Architecture

The figure brings together the relationships responsible for ordinary monster behavior. Initialization configures the entity and establishes its initial scheduled function. Scheduled thinking invokes game code, often a monster-specific state function. Shared monster AI examines the circumstances and may request movement or initiate a behavior. Monster-specific code performs individual actions, and shared game logic processes interactions between entities. Each of these operations can influence the entity fields that determine what happens subsequently.

The chapter links in the preceding table identify where the mechanisms are examined in detail. The foundational explanations are in [*Entities and the Game World*](../the_foundations/entities_and_the_game_world.md) and [*Thinking, Time and Animation*](../the_foundations/thinking_time_and_animation.md). The diagram is an architectural view, not a complete call graph or a state-transition diagram for a particular monster.

```mermaid
flowchart TD
    accTitle: Architecture of an ordinary Quake monster
    accDescr: Spawn and startup configure the monster entity. The engine reads its scheduled function and invokes game code. State functions call shared monster AI and perform actions. Shared game logic handles world interactions and can initiate or reschedule monster behavior.
    SPAWN["Spawn function and shared startup"]
    ENTITY["Monster entity<br/>Runtime state, th_* callbacks<br/>think and nextthink"]
    ENGINE["Engine<br/>Thinking, movement and physics"]
    ENTRY["Monster-specific code<br/>Behavior entry points, state functions"]
    AI["Shared monster AI<br/>Perception, pursuit, attack selection"]
    EVENTS["Shared game logic and event handlers"]
    WORLD["Other entities and the game world"]

    SPAWN -->|configures| ENTITY
    SPAWN -.->|schedules startup| ENTITY
    ENTITY -->|think and nextthink| ENGINE
    ENGINE -->|invokes scheduled game code| ENTRY
    ENTRY -.->|sets continuation| ENTITY
    ENTRY -->|calls| AI
    AI -->|may invoke behavior callback| ENTRY
    AI -.->|may schedule callback| ENTITY
    AI -->|built-in functions| ENGINE
    ENTRY -->|damage calls| EVENTS
    WORLD -->|interactions| EVENTS
    ENGINE -->|touch callbacks| EVENTS
    EVENTS -->|may invoke behavior callback| ENTRY
    EVENTS -.->|may reschedule| ENTITY
    classDef specific fill:#eaf2fb,stroke:#54759a,color:#18334e;
    classDef shared fill:#f4f5f6,stroke:#73808b,color:#23313d;
    classDef data fill:#e8f3ee,stroke:#568270,color:#20483a;
    classDef engine fill:#f4eee4,stroke:#9a8055,color:#493b25;
    class SPAWN,ENTRY specific;
    class AI,EVENTS shared;
    class ENTITY,WORLD data;
    class ENGINE engine;
```

*Figure: The complete ordinary monster architecture. Solid arrows denote immediate calls where labeled as such, or the explicitly labeled data and interaction relationships. Dashed arrows denote scheduling. The engine can also invoke ordinary scheduled functions, including shared startup functions; monster-specific code can call built-in functions directly. The figure summarizes these and other alternative execution paths rather than enumerating them.*

## Summary

An ordinary Quake monster is an entity configured with properties and behavior callbacks. Its behavior progresses largely through scheduled state functions that coordinate animation and game logic. Shared monster AI supplies recurring decisions and operations, while behavior callbacks connect those decisions to monster-specific implementations. The engine supplies execution, movement, collision detection and other services.

The monster's runtime state and scheduled continuation can be changed both by its own decisions and by interactions with other entities. Together, these mechanisms account for the ability of Quake's monsters to perceive, pursue, attack and respond to their surroundings, without requiring a separate AI architecture for each kind of monster.

