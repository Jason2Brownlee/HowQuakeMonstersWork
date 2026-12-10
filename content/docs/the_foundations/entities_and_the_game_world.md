---
title: "Entities and the Game World"
weight: 50
---

# Entities and the Game World

A room in Quake may contain a player, several monsters, a moving projectile, a door, and an invisible trigger. Although these objects look and behave differently, the game code represents them using the same mechanism: entities. A monster is an entity configured with properties and functions that implement monster behavior.

We examine how entities are represented, how map definitions identify spawn functions, and how entity fields describe physical properties, relationships with other entities, and associated functions.

## A World of Entities

An entity is an object represented within the game world. An entity may have a visible model, occupy space, move, receive damage, or execute functions. None of these properties is required of every entity. A patrol point, for example, is invisible but participates in contact detection. A rocket has a model and moves through the world, but does not perform ordinary monster AI.

The world geometry represents the fixed structure of the map. It is associated with a special entity, `world`, which occupies entity slot zero in the server. Ordinary entities, including monsters and doors, exist within and interact with this environment. A moving door is an entity even though its model may resemble part of the surrounding architecture.

![Overhead view of a room containing a player, monsters, a projectile, a door, an invisible trigger, and an invisible patrol point.](/figures/entities-in-a-room.svg)

*Figure: Different kinds of entities within the world geometry. Dashed outlines identify invisible entities in this conceptual illustration; the room is not an actual Quake map.*

## The Representation of an Entity

The file `defs.qc` declares the entity fields used by the game code. Each entity has its own values for these fields.

The declarations preceding `end_sys_fields` in `defs.qc` define the system fields shared with the engine. These include `origin`, `solid`, `movetype`, `think`, and `nextthink`. Additional fields, such as `th_run` and `movetarget`, are defined for use by the game code. Both groups are accessed in the same way from QuakeC. System fields are not necessarily exclusive to the engine; game code also reads and modifies many of them.

The server represents an entity using a structure called an edict (`edict_t` in the engine's `progs.h`). This structure contains engine bookkeeping information in addition to the entity's QuakeC field storage. In `pr_edict.c`, `PR_LoadProgs()` calculates the storage required for each edict using the number of entity field storage units specified by the compiled game program.

There is no separate monster class, player class, or projectile class in this representation. Instead, the game code configures ordinary entities differently. For example, `monster_army()` in `soldier.qc` configures the Grunt, `PutClientInServer()` in `client.qc` configures the player, and `W_FireRocket()` in `weapons.qc` configures a rocket.

| Field | Grunt | Player | Rocket | Patrol point |
|---|---|---|---|---|
| `classname` | `monster_army` | `player` | Not assigned | `path_corner` |
| `movetype` | `MOVETYPE_STEP` | `MOVETYPE_WALK` | `MOVETYPE_FLYMISSILE` | `MOVETYPE_NONE` |
| `solid` | `SOLID_SLIDEBOX` | `SOLID_SLIDEBOX` | `SOLID_BBOX` | `SOLID_TRIGGER` |
| `health` | 30 | 100 | Not assigned | Not assigned |
| `model` | Soldier model | Player model | Missile model | None assigned |

These are representative initial configurations, not immutable properties of entity types.

The `classname` field identifies a kind of entity by name. Both the engine and game code make use of this string, but it is not a QuakeC type declaration. Changing a classname does not automatically change the entity's model, movement type, or callbacks.

## Entities Defined in a Map

A compiled Quake map contains textual entity definitions in addition to the data describing its geometry. These definitions consist of named properties expressed as key-value pairs. The following illustrative definition describes a Grunt placed at a particular position, facing a particular direction, with a named destination:

```text
{
    "classname" "monster_army"
    "origin" "128 256 24"
    "angle" "90"
    "target" "patrol_1"
}
```

The classname identifies the spawn function. The origin specifies the entity's initial position, while `angle` supplies its initial yaw. The `target` field names another entity, a relationship we examine below. A map may also supply `spawnflags`, a set of bit flags that configure the entity or restrict its inclusion in particular game modes or difficulty settings.

The engine's `SV_SpawnServer()` function in `sv_main.c` loads the map and passes its entity definitions to `ED_LoadFromFile()` in `pr_edict.c`. For an ordinary map entity, the latter allocates an edict using `ED_Alloc()` and parses the supplied fields using `ED_ParseEdict()`. The parser looks up each field declaration and converts the textual value to the appropriate type. The singular `angle` key is handled specially: the value `90` becomes the `angles` vector `'0 90 0'`.

After applying the applicable spawn restrictions, `ED_LoadFromFile()` looks up the QuakeC function whose name matches the classname. The following excerpt omits the intervening check for a missing function:

```c
func = ED_FindFunction ( pr_strings + ent->v.classname );
/* ... */
pr_global_struct->self = EDICT_TO_PROG(ent);
PR_ExecuteProgram (func - pr_functions);
```

The engine establishes the newly parsed entity as `self` and invokes the function. For the example above, the function is `monster_army()`. It is called on an entity that already exists. The engine processes map definitions successively, so other map entities may not yet have been initialized when a particular spawn function runs.

```mermaid
flowchart TD
    accTitle: Loading a map entity
    accDescr: Top-to-bottom sequence from a textual map definition through edict allocation and spawn function invocation.
    A["Map entity definition<br/>classname: monster_army"] --> B["Allocate edict and parse fields"]
    B --> C["Apply spawn restrictions"]
    C --> D["Find function named by classname"]
    D --> E["Set self to the entity"]
    E --> F["Invoke monster_army()"]
    F --> G["Entity configured as a Grunt"]
    classDef data fill:#e8eff7,stroke:#55799c,color:#172b40
    classDef process fill:#f4f5f6,stroke:#8795a3,color:#243344
    classDef result fill:#e3f2eb,stroke:#48816a,color:#183c30
    class A data
    class B,C,D,E,F process
    class G result
```

*Figure: Loading one ordinary monster from a map. Arrows indicate successive processing steps, not scheduled continuations. Rejected entities, missing functions, and additional initialization are omitted.*

The map supplies the monster's initial location and optional configuration. The spawn function configures the existing entity with its model, bounding box, initial health, and other properties. We examine the complete initialization process in [*Creating and Starting a Monster*](../anatomy_of_a_monster/creating_and_starting_a_monster.md).

Entities can also be created during gameplay rather than loaded from a map. For example, `W_FireRocket()` in `weapons.qc` begins configuring a new projectile using these statements:

```c
missile = spawn ();
missile.owner = self;
missile.movetype = MOVETYPE_FLYMISSILE;
missile.solid = SOLID_BBOX;
```

The `spawn()` built-in function allocates an entity and returns an entity reference. It does not look up or invoke a spawn function. The calling game code is responsible for configuring the new entity. The `remove()` built-in function allows game code to remove an entity from the world. Allocation, configuration, and removal are distinct operations.

### Entity Lifetime and Reference Reuse

An entity reference identifies storage within the server's collection of edicts. It is not a reference-counted handle that keeps the referenced entity alive.

When `remove()` releases an entity, `ED_Free()` marks its edict as free and clears selected fields. It does not search the other entities and clear their references to the removed entity. The storage may subsequently be reused by `ED_Alloc()` for an entirely different entity.

Consequently, fields such as `enemy`, `oldenemy`, and `owner` can retain references to entities that have been removed or whose storage has been reused. A nonzero entity reference does not guarantee that the original entity still exists.

## Physical Properties

Several entity fields describe an entity's appearance and its spatial and physical properties. These properties are related, but they can be configured independently.

### Model and Animation Frame

The `model` field identifies the entity's model, and `modelindex` identifies that model in the engine's list of precached models. The `setmodel()` built-in function assigns both fields.

The `frame` field selects an animation frame of the model. An animation frame is a pose, not an executable state function.

### Position, Orientation, and Velocity

The `origin` field is a vector specifying the entity's position in the game world. The x- and y-axes lie in the horizontal plane, and the z-axis is vertical. Distances are expressed in game-world units. The `setorigin()` built-in function updates the origin and links the entity at its new position for engine spatial operations. This is why repositioning an entity involves more than merely changing a vector.

The `angles` field describes the entity's orientation in degrees. Its components represent pitch (`angles_x`), yaw (`angles_y`), and roll (`angles_z`). The yaw is particularly important for the horizontal orientation of monsters.

A monster also has a `view_ofs` field, which specifies its view offset. Adding this vector to its origin gives its viewing position. For example, `walkmonster_start_go()` in `monsters.qc` assigns the view offset `'0 0 25'`. The resulting viewing position is used by shared monster AI in operations such as visibility and range tests, explored in [*Finding an Enemy*](../anatomy_of_a_monster/finding_an_enemy.md).

![Side and overhead views showing the monster origin, viewing position 25 units above it, horizontal facing direction, and yaw measured from the positive x-axis.](/figures/entity-position.svg)

*Figure: A monster's origin, orientation, and viewing position. The view offset is taken from walking monster initialization; the illustrated pose and yaw are conceptual.*

The `velocity` field represents linear velocity in game-world units per second. Its direction need not match the entity's orientation.

Ordinary walking and running monsters, however, commonly move through discrete requests to built-in functions such as `walkmove()` and `movetogoal()`. A monster can change its origin without assigning a corresponding forward velocity. The engine mechanisms responsible for such movement are examined in [*Running and Chasing*](../anatomy_of_a_monster/running_and_chasing.md).

### Bounding Box

An entity's bounding box is an axis-aligned rectangular volume defined by the `mins` and `maxs` vectors. These vectors specify its minimum and maximum extents relative to its origin, not absolute positions in the world.

The `setsize()` built-in function establishes these extents. For example, `monster_army()` in `soldier.qc` assigns the following bounding box after selecting the model:

```c
setsize (self, '-16 -16 -24', '16 16 40');
```

The box measures 32 units along each horizontal axis and 64 units vertically. The origin is 24 units above the bottom of the box and 40 units below the top. The `size` field holds the difference between the maximum and minimum extents.

![Front and top views of a Grunt's nominal bounding box, with horizontal extents minus 16 to plus 16, vertical extents minus 24 to plus 40, and the origin marked.](/figures/entity-bounding-box.svg)

*Figure: The nominal bounding box established by `monster_army()`. The dimensions are derived from the source code; the silhouette is schematic and is not a measured model frame.*

The bounding box participates in movement and collision-related operations. It need not match the precise shape of a model, nor does it automatically change to follow each animation frame.

The engine also maintains `absmin` and `absmax`, absolute bounds used for spatial queries. These are derived from the origin and relative extents, but need not correspond exactly to the nominal bounding box.

### Solidity

The `solid` field describes how an entity participates in collision-related interactions. Its value is independent of whether the entity has a visible model. The constants in `defs.qc` describe the following categories:

| Constant | Role |
|---|---|
| `SOLID_NOT` | Does not act as an ordinary solid obstruction or trigger. |
| `SOLID_TRIGGER` | Detects contact without blocking ordinary movement. |
| `SOLID_BBOX` | Blocks movement using bounding-box collision. |
| `SOLID_SLIDEBOX` | Blocking bounding-box solidity commonly used for players and monsters. |
| `SOLID_BSP` | Uses BSP-based collision, as used by the world and solid brush-model entities. |

For example, an invisible patrol point uses `SOLID_TRIGGER` to detect contact without blocking ordinary movement.

### Movement Type

The `movetype` field specifies how the engine processes movement and physics for an entity. The following are representative values from `defs.qc`:

| Constant | Representative use |
|---|---|
| `MOVETYPE_NONE` | Stationary patrol points and triggers. |
| `MOVETYPE_WALK` | Ordinary player movement. |
| `MOVETYPE_STEP` | Ordinary walking monsters. |
| `MOVETYPE_FLY` | Velocity-based movement without gravity. |
| `MOVETYPE_FLYMISSILE` | Flying projectiles, with special collision treatment against monsters. |
| `MOVETYPE_TOSS` | Falling or thrown entities affected by gravity. |
| `MOVETYPE_BOUNCE` | Bouncing entities. |
| `MOVETYPE_PUSH` | Moving brush-model entities such as doors. |

Movement type is not a high-level behavior. A walking monster can stand, walk, run, and attack while retaining `MOVETYPE_STEP`. The movement type governs engine processing, whereas the monster-specific code and shared monster AI determine what the monster attempts to do.

## Health and Entity Flags

### Health and Damage Eligibility

The `health` field represents the entity's current health. The separate `takedamage` field controls eligibility for ordinary damage processing. An entity can retain a health value while no longer being eligible to receive ordinary damage.

The three values declared in `defs.qc` are `DAMAGE_NO` (not eligible for ordinary damage processing), `DAMAGE_YES` (eligible), and `DAMAGE_AIM` (eligible and considered by the engine's aiming assistance). We examine damage processing in [*Taking Damage and Feeling Pain*](../anatomy_of_a_monster/taking_damage_and_feeling_pain.md) and [*Dying*](../anatomy_of_a_monster/dying.md).

### Entity Flags

The `flags` field holds multiple entity flags, each represented by an individual bit. Flags allow the game code and engine to identify properties and conditions without necessarily examining the entity's classname.

| Flag | Property or condition |
|---|---|
| `FL_MONSTER` | Identifies an entity as a monster to relevant game and engine logic. |
| `FL_CLIENT` | Identifies a client entity. |
| `FL_ONGROUND` | Indicates a grounded condition. |
| `FL_FLY` | Identifies an entity for flying-related movement treatment. |
| `FL_SWIM` | Identifies an entity for swimming-related movement treatment. |

Setting `FL_MONSTER` does not install or execute monster AI. It allows other code to recognize a monster where that distinction matters.

The `spawnflags` field is separate from `flags`. Spawn flags commonly originate in map entity definitions and provide configuration interpreted by the engine or spawn functions. Entity flags describe properties and conditions consulted during game execution. Both fields use bit flags, but their meanings are different.

## Relationships Between Entities

An entity reference identifies another entity in the game world. It can be stored in an entity field and used to access the referenced entity's properties. Three such fields are particularly important to ordinary monster behavior.

| Field | Meaning |
|---|---|
| `enemy` | The entity identified as the monster's opponent. |
| `goalentity` | The monster's current movement goal. |
| `movetarget` | The monster's current movement target along a movement route. |

These fields do not necessarily refer to the same entity. A monster may retain its movement target while pursuing an enemy. Its movement goal is an entity reference rather than a destination vector, and its enemy need not currently be visible. When no entity has been assigned, the zero-valued entity reference corresponds to `world`, which also serves as the conventional false entity reference in QuakeC.

### Named Relationships

A map can identify relationships between entities using the string fields `target` and `targetname`. For example, the earlier Grunt definition specifies `"target" "patrol_1"`. A corresponding patrol point could be defined as follows:

```text
{
    "classname" "path_corner"
    "origin" "384 256 24"
    "targetname" "patrol_1"
}
```

These strings are not entity references. Game code can resolve a name into an entity reference using the `find()` built-in function. A target name need not be unique.

The following figure illustrates how the movement goal may refer to a patrol point while the monster is following a patrol route, or to its enemy while it is pursuing an opponent.

```mermaid
flowchart TD
    accTitle: Monster entity references
    accDescr: Two snapshots: while patrolling, the movement goal and movement target refer to a patrol point; while pursuing, the enemy and movement goal refer to a player.
    subgraph P["Following a patrol route"]
        direction TB
        P1["Monster fields<br/>enemy · goalentity · movetarget"]
        P1 -->|enemy| W["world — no enemy"]
        P1 -->|goalentity and movetarget| C1["Patrol point"]
    end
    subgraph H["Pursuing an enemy"]
        direction TB
        H1["Monster fields<br/>enemy · goalentity · movetarget"]
        H1 -->|enemy and goalentity| E["Player entity"]
        H1 -->|movetarget| C2["Patrol point"]
    end
    P ~~~ H
    classDef monster fill:#e8eff7,stroke:#55799c,color:#172b40
    classDef point fill:#e3f2eb,stroke:#48816a,color:#183c30
    classDef opponent fill:#f8e7e0,stroke:#af6951,color:#542b20
    class P1,H1 monster
    class C1,C2 point
    class E opponent
```

*Figure: Two illustrative snapshots of the same monster's entity references. Labeled arrows represent stored references, not movement directions or function calls. The patrol point can remain the movement target while the enemy becomes the movement goal.*

We examine patrol route progression in [*Walking and Patrolling*](../anatomy_of_a_monster/walking_and_patrolling.md) and the assignment of an enemy as a movement goal in [*Waking Up and Hunting*](../anatomy_of_a_monster/waking_up_and_hunting.md).

## Functions Associated With an Entity

Entity fields can contain function references. These fields allow different entities to respond to the same kind of event or request by executing different functions. Two groups of callbacks are particularly important when studying monsters.

### Engine-Facing Callbacks

The system fields in `defs.qc` include the following function-valued fields:

```c
.void() touch;
.void() use;
.void() think;
```

The `touch` field registers a function responsible for responding to contact with another entity. The `use` field registers a function responsible for responding to activation. The `think` field identifies a function that can be scheduled for execution through the entity thinking mechanism, with its execution time specified by `nextthink`.

The engine has direct mechanisms for invoking `think` and `touch` callbacks. Ordinary target-based invocation of `use`, however, is performed by the game code, for example through `SUB_UseTargets()` in `subs.qc`. Despite its declaration among system fields, `use` is not automatically invoked by the engine whenever an entity is activated.

### Behavior Callbacks

The game-specific entity fields in `defs.qc` include the following declarations under the comment `monster ai`:

```c
.void() th_stand;
.void() th_walk;
.void() th_run;
.void() th_missile;
.void() th_melee;
.void(entity attacker, float damage) th_pain;
.void() th_die;
```

These are behavior callbacks. They make monster-specific functions available to shared game logic through a common set of fields.

| Field | Responsibility |
|---|---|
| `th_stand` | Initiate standing behavior. |
| `th_walk` | Initiate walking behavior. |
| `th_run` | Initiate running behavior. |
| `th_melee` | Initiate a melee attack. |
| `th_missile` | Initiate a missile attack or other attack assigned to this field. |
| `th_pain` | Respond to nonfatal damage when invoked by damage-processing logic. |
| `th_die` | Respond to fatal damage when invoked by damage-processing logic. |

Not every monster registers all these callbacks. The Grunt, for example, does not register a melee behavior callback, and its `th_missile` callback initiates a shooting behavior that does not create a missile entity. The field names describe conventional responsibilities rather than enforcing particular attack implementations. These callback fields are not exclusive to monsters: `PutClientInServer()` also registers player-specific pain and death callbacks.

Different types of monsters can assign different functions to the same fields. Registered behavior callbacks identify available behaviors rather than the monster's currently scheduled function.

## Anatomy of a Monster Entity

A monster is an ordinary entity with a particular configuration of entity field values. The following figure groups selected fields according to their roles.

```mermaid
flowchart TB
    accTitle: Conceptual monster entity — properties and entity references
    accDescr: Selected monster entity fields describing identification, physical properties, combat properties, and references to other entities.

    subgraph M["Monster entity — selected fields"]
        direction TB

        I["Identification and map configuration<br/>classname · spawnflags<br/>target · targetname"]

        A["Appearance and physical properties<br/>model · frame · origin · angles<br/>velocity · mins · maxs<br/>solid · movetype · view_ofs"]

        S["Combat and other properties<br/>health · takedamage · flags"]

        R["Entity references<br/>enemy · goalentity · movetarget"]

        I ~~~ A
        S ~~~ R
    end

    E["Player entity"]
    P["Patrol point"]

    R -->|enemy and goalentity| E
    R -->|movetarget| P

    classDef field fill:#e8eff7,stroke:#55799c,color:#172b40
    classDef ref fill:#e3f2eb,stroke:#48816a,color:#183c30
    classDef other fill:#f4f5f6,stroke:#8795a3,color:#243344

    class I,A,S field
    class R ref
    class E,P other
```

*Figure: Selected properties and entity references of a monster pursuing a player while retaining a patrol point as its movement target. Arrows indicate references to other entities.*

```mermaid
flowchart TB
    accTitle: Conceptual monster entity — callbacks and timing
    accDescr: Selected monster entity fields containing engine-facing callbacks, scheduling information, and behavior callbacks.

    subgraph M["Monster entity — selected fields"]
        direction LR

        C["Engine-facing callbacks and timing<br/>think · nextthink<br/>touch · use"]

        B["Behavior callbacks<br/>th_stand · th_walk · th_run<br/>th_melee · th_missile<br/>th_pain · th_die"]
    end

    F["Functions in the game code"]

    C -->|callback references| F
    B -->|callback references| F

    classDef field fill:#e8eff7,stroke:#55799c,color:#172b40
    classDef other fill:#f4f5f6,stroke:#8795a3,color:#243344

    class C,B field
    class F other
```

*Figure: Callback and timing fields belonging to the same monster entity shown in the preceding figure. Arrows indicate function references. All fields in both figures belong to one entity; the groupings are explanatory, not separate structures or classes.*

Much of the monster's runtime state is distributed across these fields; it is not represented solely by an animation frame, a scheduled function, or a single behavioral state variable.

## Summary

Quake represents monsters, players, projectiles, triggers, and other objects through a common entity mechanism. Map definitions supply initial field values and identify spawn functions that configure existing entities. The resulting fields describe appearance, physical properties, combat-related properties, relationships with other entities, and associated functions. Different configurations allow entities to serve different purposes without requiring separate object types.

Behavior callbacks make monster-specific functions available to shared game logic, while `think` and `nextthink` establish scheduled execution. Having established how a monster is represented, we examine how its functions execute and coordinate animation and game logic in [*Thinking, Time and Animation*](thinking_time_and_animation.md).
