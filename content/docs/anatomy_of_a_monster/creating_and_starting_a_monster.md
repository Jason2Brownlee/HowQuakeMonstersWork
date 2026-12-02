---
title: "Creating and Starting a Monster"
weight: 30
---

# Creating and Starting a Monster

In the previous chapter, we examined the organization of the Knight's implementation. We saw how state functions are organized into behavior sequences, how they select animation frames and how they schedule subsequent functions for execution.

We have not yet examined how any of these state functions are invoked in the first place.

How does the game create a Knight? How are its initial properties established? How does it begin standing or walking? What invokes the first state function, and how does the monster subsequently continue executing its own behavior?

Answering these questions requires examining the relationship between monster-specific code, shared game logic and the engine.

We will follow the creation and initialization of the Knight through three functions:

| Function | Source File | Responsibility |
|---|---|---|
| `monster_knight()` | `knight.qc` | Configure the entity as a Knight. |
| `walkmonster_start()` | `monsters.qc` | Schedule further initialization. |
| `walkmonster_start_go()` | `monsters.qc` | Complete initialization and initiate behavior. |

Together, these functions take an entity defined in a map and establish a functioning monster that executes its own state functions.

## From Map Entity to Monster

A monster begins as an entity defined in a map.

In addition to the geometry of the game world, a Quake map contains descriptions of the entities that inhabit it. These descriptions specify properties such as the type of entity, its position, its orientation and its relationships with other entities.

The following is an illustrative entity definition for a Knight:

```text
{
"classname" "monster_knight"
"origin" "128 256 64"
"angle" "90"
}
```

The `classname` identifies the type of entity. The `origin` specifies its initial position, and `angle` specifies its initial horizontal orientation.

When loading a map, the engine creates entities and assigns their map-defined properties to the corresponding entity fields. It then uses the classname of each entity to locate and invoke a QuakeC function of the same name.

For an entity with the classname `monster_knight`, the engine invokes the function `monster_knight()`.

We can verify this mechanism in the engine's `ED_LoadFromFile()` function in `pr_edict.c`. After parsing an entity and determining that it should be included in the game, the engine looks up the QuakeC function corresponding to its classname.

Before executing the function, the engine assigns a reference to the entity to the global QuakeC variable `self`.

Consequently, when `monster_knight()` begins executing, `self` refers to the entity that will become a Knight.

The function does not allocate a new entity. Rather, it configures an entity that the engine has already created.

We will refer to functions such as `monster_knight()` as *spawn functions*.

```mermaid
flowchart TD
    A["Map entity definition<br/>classname: monster_knight"]
    B["Engine<br/>Allocate entity and assign fields"]
    C["Engine<br/>Find function by classname"]
    D["Engine<br/>Assign entity to self"]
    E["monster_knight()"]

    A -->|Parsed by| B
    B -->|Then| C
    C -->|Then| D
    D -->|Invoke| E
```

*Figure: The engine creates an entity from its map definition, locates its spawn function and invokes the function with the entity assigned to `self`.*

Some properties of the Knight are established by the map. Others are established by its spawn function.

For example, the map determines where the Knight is initially located, whereas the Knight's spawn function determines which model it uses, how much health it has and which functions implement its behaviors.

> **🔴 EDITORIAL — SOURCE:** Extract an actual Knight entity definition from an original Quake map. Consider using it in place of the illustrative definition above, preferably one that can also be used in the later discussion of movement targets.

## Configuring the Knight

The Knight's spawn function is located at the end of `knight.qc`, following the implementation of its behaviors.

The complete function is reproduced below.

```c
void() monster_knight =
{
	if (deathmatch)
	{
		remove(self);
		return;
	}
	precache_model ("progs/knight.mdl");
	precache_model ("progs/h_knight.mdl");

	precache_sound ("knight/kdeath.wav");
	precache_sound ("knight/khurt.wav");
	precache_sound ("knight/ksight.wav");
	precache_sound ("knight/sword1.wav");
	precache_sound ("knight/sword2.wav");
	precache_sound ("knight/idle.wav");

	self.solid = SOLID_SLIDEBOX;
	self.movetype = MOVETYPE_STEP;

	setmodel (self, "progs/knight.mdl");

	setsize (self, '-16 -16 -24', '16 16 40');
	self.health = 75;

	self.th_stand = knight_stand1;
	self.th_walk = knight_walk1;
	self.th_run = knight_run1;
	self.th_melee = knight_atk1;
	self.th_pain = knight_pain;
	self.th_die = knight_die;

	walkmonster_start ();
};
```

The function is an ordinary function rather than a state function. It does not contain a state declaration specifying an animation frame and a default continuation.

Instead, it explicitly configures the entity through assignments to entity fields and calls to other functions.

We can divide its implementation into several responsibilities: determining whether the monster should exist, precaching resources, configuring its physical properties, registering its behavior callbacks and initiating shared monster initialization.

### Removing the Monster in Deathmatch

The first operation determines whether the Knight should exist in the current game mode.

```c
if (deathmatch)
{
	remove(self);
	return;
}
```

The global variable `deathmatch` indicates whether deathmatch is enabled.

If it is, the Knight removes itself using the engine built-in function `remove()` and returns from its spawn function.

No further initialization takes place. Its resources are not precached by this invocation, its behavior callbacks are not registered, and no subsequent function is scheduled for execution.

This illustrates that invoking a spawn function does not necessarily result in an entity that survives into the game.

### Precaching Resources

The next operation makes the resources required by the Knight available to the engine.

```c
precache_model ("progs/knight.mdl");
precache_model ("progs/h_knight.mdl");

precache_sound ("knight/kdeath.wav");
precache_sound ("knight/khurt.wav");
precache_sound ("knight/ksight.wav");
precache_sound ("knight/sword1.wav");
precache_sound ("knight/sword2.wav");
precache_sound ("knight/idle.wav");
```

The functions `precache_model()` and `precache_sound()` are engine built-in functions. They prepare resources for subsequent use by the game code.

This process is referred to as *precaching*.

The Knight requires two models and six sounds.

| Resource | Purpose |
|---|---|
| `progs/knight.mdl` | The Knight's model. |
| `progs/h_knight.mdl` | The Knight's severed head model. |
| `knight/kdeath.wav` | Death sound. |
| `knight/khurt.wav` | Pain sound. |
| `knight/ksight.wav` | Enemy acquisition sound. |
| `knight/sword1.wav` | Sword attack sound. |
| `knight/sword2.wav` | Sword attack sound. |
| `knight/idle.wav` | Idle sound. |

The model `progs/knight.mdl` contains the animation frames used by the Knight's state functions. The second model is used when the Knight is killed with sufficient damage to cause it to break apart into gibs.

Precaching a model is distinct from assigning it to an entity. Similarly, precaching a sound does not cause the sound to be played.

The implementation of these built-in functions can be found in `pr_cmds.c` in the engine source.

The function `PF_precache_model()` registers a model in the server's model precache and obtains the corresponding model data through `Mod_ForName()`. The function `PF_precache_sound()` registers a sound name in the server's sound precache.

Both functions require the server to be in its loading state.

Both functions also check whether the requested resource has already been precached. This means that a map containing many Knights can invoke these functions repeatedly without adding a separate entry for each Knight.

It is therefore appropriate for each Knight to precache the resources it requires, even when another Knight may already have precached them.

Not every resource used by the Knight is precached in `monster_knight()`.

For example, the Knight's death handler may use the generic gib models and the sound `player/udeath.wav`. These resources are precached by shared game logic in `world.qc`.

The complete collection of resources available to a monster can therefore include both monster-specific resources and resources shared by many kinds of entities.

### Configuring Solidity and Movement

The Knight's spawn function establishes two properties that determine how the entity participates in the physical simulation.

```c
self.solid = SOLID_SLIDEBOX;
self.movetype = MOVETYPE_STEP;
```

The `solid` field determines how the engine treats the entity in collision-related operations.

The `movetype` field determines how the engine handles the movement and physics of the entity.

The constants assigned to these fields are defined in `defs.qc`.

The Knight uses `SOLID_SLIDEBOX` and `MOVETYPE_STEP`, a combination also identified in the engine source as being used by walking monsters.

The movement type is particularly important because it determines which physics function the engine uses to process the entity.

In `SV_Physics()` in the engine's `sv_phys.c`, an entity with the movement type `MOVETYPE_STEP` is processed by `SV_Physics_Step()`. This function handles operations such as falling when the entity is unsupported and executing its scheduled think function.

We will examine the physics and movement of monsters in more detail later.

For now, the important observation is that assigning a movement type does not initiate the Knight's walking behavior.

The movement type establishes how the engine handles the entity. The monster's state functions and shared monster AI will subsequently determine when and where it attempts to move.

### Assigning the Model

Having precached the Knight's model, the spawn function assigns it to the entity.

```c
setmodel (self, "progs/knight.mdl");
```

The function `setmodel()` is an engine built-in function.

Its implementation, `PF_setmodel()` in `pr_cmds.c`, locates the requested model in the server's model precache, assigns the corresponding model name and model index to the entity, and establishes its dimensions using the model's bounds.

The entity now has the model used to represent the Knight.

Recall from the previous chapter that an animation frame identifies an individual pose within a model. The Knight's state functions select animation frames using names such as `$stand1` and `$walk1`.

Assigning the model makes these animation frames available for use by the entity. It does not initiate an animation sequence or invoke any of the Knight's state functions.

These are separate operations.

### Establishing the Monster's Dimensions

The next statement establishes the dimensions of the Knight.

```c
setsize (self, '-16 -16 -24', '16 16 40');
```

The `setsize()` built-in function accepts an entity and two vectors. These vectors specify the minimum and maximum extents of the entity relative to its origin.

Together, they define an axis-aligned rectangular volume referred to as a *bounding box*.

The dimensions of the Knight's bounding box can be calculated by subtracting the minimum extent from the maximum extent along each axis.

| Axis | Minimum | Maximum | Dimension |
|---|---:|---:|---:|
| X | -16 | 16 | 32 |
| Y | -16 | 16 | 32 |
| Z | -24 | 40 | 64 |

The Knight therefore has a bounding box measuring 32 by 32 by 64 Quake units.

Notice that the origin of the entity is not at the geometric center of the bounding box.

The bounding box extends 24 units below the origin and 40 units above it.

```text
                 Z
                 ^
                 |
       +-------------------+  +40
       |                   |
       |                   |
       |                   |
       |                   |
       |         *---------+    0 (origin)
       |                   |
       |                   |
       +-------------------+  -24
       |                   |
      -16                 +16

       <------ 32 -------->
```

*Figure: A vertical cross-section of the Knight's bounding box relative to its origin. The bounding box has a total height of 64 units. The horizontal dimensions are both 32 units.*

The implementation of `setsize()` in the engine assigns the minimum and maximum extents to the entity's `mins` and `maxs` fields and calculates its `size` field.

Notice the order of operations in the Knight's spawn function.

```c
setmodel (self, "progs/knight.mdl");

setsize (self, '-16 -16 -24', '16 16 40');
```

The call to `setmodel()` establishes dimensions based on the model. The subsequent call to `setsize()` explicitly replaces those dimensions with those required by the Knight.

This separates the dimensions used in collision-related operations from the visual appearance of the monster.

Selecting a different animation frame does not, by itself, change these dimensions. The Knight can raise its sword, swing its arm or change its pose without its bounding box being recalculated from the model's current animation frame.

We can also find the same minimum and maximum extents in the comment immediately preceding the Knight's spawn function.

```c
/*QUAKED monster_knight (1 0 0) (-16 -16 -24) (16 16 40) Ambush
*/
```

This is metadata intended for map-editing tools rather than executable game code.

It describes properties of the entity that are useful when placing it in a map, including dimensions that match those established by `setsize()`.

> **🔴 EDITORIAL — SOURCE:** Examine the original map-editing tools to establish the precise interpretation of the `QUAKED` metadata.

> **🔴 EDITORIAL — EXPERIMENT:** Produce an illustration showing an actual Knight model within its bounding box, including its origin and viewing position. Compare several animation frames to demonstrate that the bounding box remains unchanged as the model changes pose.

### Assigning Initial Health

The Knight's initial health is established by a single assignment.

```c
self.health = 75;
```

Every Knight that reaches this statement begins with 75 health points, regardless of the current difficulty setting.

Health is one component of the monster's runtime state. Subsequent damage-processing operations may reduce this value and eventually cause the Knight to die.

Interestingly, assigning a value to `health` does not itself enable the entity to receive damage.

As we will see shortly, damage eligibility is established separately during shared monster initialization.

### Registering Behavior Callbacks

The next group of statements connects the entity to the functions that implement its behaviors.

```c
self.th_stand = knight_stand1;
self.th_walk = knight_walk1;
self.th_run = knight_run1;
self.th_melee = knight_atk1;
self.th_pain = knight_pain;
self.th_die = knight_die;
```

These statements assign function references to entity fields.

The fields are declared in `defs.qc` along with other monster-related entity fields.

```c
.void()		th_stand;
.void()		th_walk;
.void()		th_run;
.void()		th_missile;
.void()		th_melee;
.void(entity attacker, float damage)		th_pain;
.void()		th_die;
```

The fields are function-valued rather than containing numeric values, strings or entity references.

We refer to these fields, and the function references registered in them, as *behavior callbacks*.

Each behavior callback provides a means by which another part of the game code can initiate a particular behavior.

The Knight registers the following behavior entry points.

| Behavior Callback | Behavior Entry Point |
|---|---|
| `th_stand` | `knight_stand1()` |
| `th_walk` | `knight_walk1()` |
| `th_run` | `knight_run1()` |
| `th_melee` | `knight_atk1()` |
| `th_pain` | `knight_pain()` |
| `th_die` | `knight_die()` |

The first four behavior entry points are state functions. The remaining two are ordinary functions that perform additional logic before initiating an appropriate response.

Notice also that the Knight does not register a function in `th_missile`. The Knight does not implement a ranged attack through this behavior callback.

The important aspect of these assignments is that they do not invoke the functions.

Consider the assignment:

```c
self.th_stand = knight_stand1;
```

This establishes which function should be invoked when shared game logic wishes to initiate the Knight's standing behavior.

It does not invoke `knight_stand1()`, select the `$stand1` animation frame or schedule `knight_stand2()`.

Those operations take place only when the state function is actually invoked.

```mermaid
flowchart TD
    A["Knight entity"]
    B["th_stand"]
    C["th_walk"]
    D["th_run"]
    E["th_melee"]
    F["knight_stand1"]
    G["knight_walk1"]
    H["knight_run1"]
    I["knight_atk1"]

    A ---|Entity field| B
    A ---|Entity field| C
    A ---|Entity field| D
    A ---|Entity field| E
    B -->|References| F
    C -->|References| G
    D -->|References| H
    E -->|References| I
```

*Figure: Selected behavior callbacks registered by the Knight's spawn function. The arrows identify stored function references, not function calls or scheduled continuations.*

The registration of behavior callbacks allows shared game logic to initiate monster-specific behaviors without explicitly identifying the type of monster.

For example, shared game logic can invoke the standing behavior using:

```c
self.th_stand ();
```

If `self` refers to a Knight, this invokes `knight_stand1()`.

If `self` refers to a different type of monster, the same statement may invoke an entirely different function.

The interface provided by the behavior callback remains the same, while the implementation of the behavior varies between monsters.

This is a fundamental organizational mechanism in Quake's monster implementation. We will encounter it repeatedly when examining shared monster AI.

### Delegating to Shared Initialization

The final statement in the Knight's spawn function is:

```c
walkmonster_start ();
```

The function is defined in `monsters.qc` rather than `knight.qc`.

This is an immediate function call from monster-specific code into shared game logic.

At this point, the entity has the model, dimensions, initial health and behavior callbacks of a Knight.

However, its initialization is incomplete.

It has not yet been explicitly placed on the floor by the game code. It has not been assigned its common monster flags and other properties. Most importantly, none of its behavior entry points has been invoked.

These remaining responsibilities are handled by the shared initialization functions used by walking monsters.

## Scheduling Initialization

The function `walkmonster_start()` is remarkably short.

Its complete implementation in `monsters.qc` is:

```c
void() walkmonster_start =
{
// delay drop to floor to make sure all doors have been spawned
// spread think times so they don't all happen at same time
	self.nextthink = self.nextthink + random()*0.5;
	self.think = walkmonster_start_go;
	total_monsters = total_monsters + 1;
};
```

The function performs three operations.

It modifies the entity's scheduled think time, assigns the function that should execute at that time, and increments the global monster counter.

Notice that `walkmonster_start_go()` is not invoked.

Instead, a reference to the function is assigned to the entity's `think` field.

Together, the `think` and `nextthink` fields establish deferred execution of the function through the engine's thinking mechanism.

```mermaid
flowchart TD
    A["monster_knight()"]
    B["walkmonster_start()"]
    C["walkmonster_start_go()"]

    A --> B
    B -.->|think and nextthink| C
```

*Figure: The Knight's spawn function immediately invokes `walkmonster_start()`, which schedules `walkmonster_start_go()` for subsequent execution.*

When `walkmonster_start()` returns, control returns to `monster_knight()`. The Knight's spawn function then returns to the engine.

The remaining initialization will take place when the engine executes the scheduled function.

### Why Initialization Is Deferred

Why does `walkmonster_start()` schedule another function rather than completing initialization immediately?

The first comment provides an explanation.

```c
// delay drop to floor to make sure all doors have been spawned
```

Recall that the engine processes map entities in sequence, invoking each entity's spawn function as it is encountered.

While `monster_knight()` is executing, other entities described in the map may not yet have been created and initialized.

This can be a problem when completing the initialization of a monster.

For example, a Knight may be positioned above a door or another solid entity that should support it. Attempting to place the Knight on that surface before the supporting entity has been initialized could produce an incorrect result.

Similarly, a monster may refer to a movement target described later in the map.

Deferring these operations allows them to take place after the map's entities have been spawned.

We can confirm the ordering of these operations in the engine's `SV_SpawnServer()` function in `sv_main.c`.

The relevant portion of the function is reproduced below.

```c
ED_LoadFromFile (sv.worldmodel->entities);

sv.active = true;

// all setup is completed, any further precache statements are errors
sv.state = ss_active;

// run two frames to allow everything to settle
host_frametime = 0.1;
SV_Physics ();
SV_Physics ();
```

The call to `ED_LoadFromFile()` creates the map's entities and invokes their spawn functions.

Only after this function returns does the engine execute the two initial physics frames.

These physics frames provide an opportunity for entities to execute their scheduled think functions, including the deferred initialization functions of monsters.

The initialization of the Knight can therefore be understood as a two-phase process.

```mermaid
flowchart TD
    subgraph P1["Phase 1: Map Entity Initialization"]
        direction TB
        A["Create entity from map"]
        B["monster_knight()"]
        C["walkmonster_start()"]
        A -->|Invoke spawn function| B
        B --> C
    end

    D["Engine finishes loading map entities"]

    subgraph P2["Phase 2: Deferred Initialization"]
        direction TB
        E["walkmonster_start_go()"]
        F["Place monster and establish common properties"]
        G["Resolve movement target and initiate behavior"]
        E -->|Then| F
        F -->|Then| G
    end

    C -->|Return to engine| D
    D -->|Begin physics| E
    C -.->|Scheduled function| E
```

*Figure: The two phases of monster initialization. Monster-specific configuration occurs while the map is being loaded. Further initialization is deferred until the engine begins processing physics and thinking.*

The term *two-phase initialization* is a descriptive characterization of the implementation rather than a named mechanism in QuakeC.

The mechanism responsible for the separation is the ordinary entity thinking mechanism.

### Spreading Out Think Times

The second comment identifies another reason for introducing a delay.

```c
// spread think times so they don't all happen at same time
```

Many monsters execute state functions at intervals of approximately one tenth of a second.

If all monsters begin executing their behavior sequences at the same time, their subsequent think times may coincide.

Consequently, much of the work associated with monster AI and movement could occur during the same engine frames.

A random offset provides a simple means of staggering the execution times of different monsters.

```mermaid
flowchart TD
    subgraph A["Aligned Think Times"]
        direction TB
        A1["Knight A: 0.1, 0.2, 0.3, 0.4"]
        A2["Knight B: 0.1, 0.2, 0.3, 0.4"]
        A3["Knight C: 0.1, 0.2, 0.3, 0.4"]

        A1 ~~~ A2
        A2 ~~~ A3
    end
```

```mermaid
flowchart TD
    subgraph B["Staggered Think Times"]
        direction TB
        B1["Knight A: 0.1, 0.2, 0.3, 0.4"]
        B2["Knight B: 0.13, 0.23, 0.33, 0.43"]
        B3["Knight C: 0.17, 0.27, 0.37, 0.47"]

        B1 ~~~ B2
        B2 ~~~ B3
    end
```

*Figure: Conceptual examples of aligned (top) and staggered (bottom)
think times, expressed in seconds relative to an arbitrary starting
time. Staggering the requested execution times may distribute thinking
across different engine frames.*

This does not involve executing monsters concurrently on separate threads. The intention is to distribute work over time rather than concentrate it within particular engine frames.

There is, however, an interesting detail in the implementation.

The statement is:

```c
self.nextthink = self.nextthink + random()*0.5;
```

The random offset is added to the existing value of `nextthink`, rather than to the current game time.

These are not necessarily equivalent.

When the engine creates an ordinary map entity, its entity fields are initialized to zero before the map-defined properties are assigned. Neither the Knight's usual map definition nor `monster_knight()` establishes an initial value for `nextthink`.

Consequently, the statement in `walkmonster_start()` ordinarily produces a value between zero and 0.5.

However, the engine initializes its server time to 1.0 in `SV_SpawnServer()`.

The resulting think time is therefore already in the past.

To understand the consequence of this, we can examine part of `SV_RunThink()` in the engine's `sv_phys.c`.

```c
thinktime = ent->v.nextthink;
if (thinktime <= 0 || thinktime > sv.time + host_frametime)
	return true;

if (thinktime < sv.time)
	thinktime = sv.time;
```

The engine first determines whether the entity has a think function due for execution. A nonpositive think time indicates that no thinking should take place.

If an eligible think time lies in the past, the engine adjusts the effective execution time to the current server time.

Consider three Knights created while loading a map.

| Monster | Assigned `nextthink` | Effective Think Time |
|---|---:|---:|
| Knight A | 0.12 | 1.0 |
| Knight B | 0.28 | 1.0 |
| Knight C | 0.44 | 1.0 |

Although their assigned think times differ, they are all overdue when the engine begins processing its initial physics frame.

Under ordinary startup conditions, all three monsters would therefore be expected to execute `walkmonster_start_go()` during the same engine frame.

This suggests that the first random offset does not ordinarily distribute the execution of the deferred initialization functions across engine frames.

It does, nevertheless, defer their execution until the engine begins processing physics.

There is also a small edge case. The implementation of `random()` in `PF_random()` can return exactly zero. If the existing value of `nextthink` is zero and the random offset is also zero, the resulting value remains zero. The engine's thinking mechanism will not execute the scheduled function unless something subsequently changes the think time.

A second random offset is applied at the end of `walkmonster_start_go()`. As we will see, that offset operates under different circumstances.

> **🔴 EDITORIAL — EXPERIMENT:** Instrument `monster_knight()`, `walkmonster_start()` and `walkmonster_start_go()` to record `time`, `nextthink` and the current engine frame. Confirm whether the deferred initialization functions of several Knights execute during the same initial physics frame.

> **🔴 EDITORIAL — EXPERIMENT:** Temporarily force the first random offset to zero. Determine the resulting runtime state and visible behavior of a Knight whose deferred initialization is never executed.

> **🔴 EDITORIAL — HISTORY:** Examine subsequent QuakeC releases for changes to the calculation of the first scheduled think time. Establish whether the implementation was changed and, if possible, why.

### Counting Monsters

The final statement in `walkmonster_start()` increments a global variable.

```c
total_monsters = total_monsters + 1;
```

The variable `total_monsters` is declared in `defs.qc`.

It records the total number of monsters counted by the game code.

This is distinct from the `killed_monsters` variable, which records the number of monsters killed.

We can find the corresponding operation in the `Killed()` function in `combat.qc`.

```c
if (self.flags & FL_MONSTER)
{
	killed_monsters = killed_monsters + 1;
	WriteByte (MSG_ALL, SVC_KILLEDMONSTER);
}
```

A monster contributes to the total monster count when `walkmonster_start()` is invoked and contributes to the killed monster count when the relevant death-processing code executes.

Notice that the total is incremented before deferred initialization takes place.

The monster does not need to have been successfully placed on the floor or have begun executing a behavior sequence to contribute to the total.

In contrast, a Knight removed by the deathmatch guard in `monster_knight()` never reaches `walkmonster_start()` and does not contribute to this count.

## Completing Initialization

When the engine executes the scheduled function, control passes to `walkmonster_start_go()` in `monsters.qc`.

This function completes the initialization common to walking monsters.

Its responsibilities include floor placement, placement checking, establishment of common monster properties, movement target lookup and initiation of the first behavior.

Although the original invocation of `monster_knight()` has finished, `self` once again refers to the Knight.

The engine establishes the value of `self` before executing the scheduled think function. No suspended invocation of `monster_knight()` is required.

The first portion of `walkmonster_start_go()` is reproduced below.

```c
void() walkmonster_start_go =
{
local string	stemp;
local entity	etemp;

	self.origin_z = self.origin_z + 1;	// raise off floor a bit
	droptofloor();

	if (!walkmove(0,0))
	{
		dprint ("walkmonster in wall at: ");
		dprint (vtos(self.origin));
		dprint ("\n");
	}

	self.takedamage = DAMAGE_AIM;

	self.ideal_yaw = self.angles * '0 1 0';
	if (!self.yaw_speed)
		self.yaw_speed = 20;
	self.view_ofs = '0 0 25';
	self.use = monster_use;

	self.flags = self.flags | FL_MONSTER;
```

The remainder of the function is concerned with movement targets and the selection of the initial behavior, which we will examine separately.

### Placing the Monster on the Floor

The first operation raises the monster slightly and attempts to place it on a supporting surface.

```c
self.origin_z = self.origin_z + 1;	// raise off floor a bit
droptofloor();
```

The field `origin` is a vector representing the position of the entity. QuakeC also allows the individual components of a vector field to be accessed directly.

The statement modifies the vertical component of the entity's origin, raising it by one Quake unit.

The subsequent call to `droptofloor()` attempts to place the entity on the floor.

The implementation of the built-in function, `PF_droptofloor()` in `pr_cmds.c`, constructs a position 256 units below the entity's current origin and traces the entity's bounding box toward that position.

If the trace finds a suitable blocking surface, the function updates the entity's origin to the position at which the movement stopped.

It also sets the `FL_ONGROUND` flag and assigns the supporting entity to the `groundentity` field.

```text
       Initial position            Final position

          +---------+
          |         |
          |    *    |
          |         |                 +---------+
          +---------+                 |         |
               |                      |    *    |
               |                      |         |
               v                      +---------+
    =================================================
                    Supporting surface
```

*Figure: Floor placement moves the monster's bounding box downward until it encounters a supporting surface. The entity's origin moves with the bounding box.*

The placement operation uses the dimensions established earlier by `setsize()` rather than tracing the visible geometry of the Knight model.

This is one reason why configuring the entity's dimensions precedes floor placement.

The built-in function returns a value indicating whether the operation succeeded.

Interestingly, `walkmonster_start_go()` does not examine this return value.

It proceeds to a separate placement check.

One qualification is that the engine may already have applied some physics to the entity before invoking `walkmonster_start_go()`. The implementation of `SV_Physics_Step()` performs its freefall-related operations before invoking `SV_RunThink()`.

The position from which `droptofloor()` begins is therefore the entity's current position, which need not be identical to the position originally specified in the map.

### Checking Placement

Immediately after attempting to place the monster on the floor, the function performs the following check.

```c
if (!walkmove(0,0))
{
	dprint ("walkmonster in wall at: ");
	dprint (vtos(self.origin));
	dprint ("\n");
}
```

The function `walkmove()` is an engine built-in function normally used to attempt to move an entity in a specified direction by a specified distance.

Here, both arguments are zero.

The direction is irrelevant because the requested horizontal displacement is zero.

The game code uses the success or failure of this movement attempt as a check of the monster's placement.

If the operation fails, the function prints a diagnostic message containing the monster's current origin.

Notice that initialization continues after the diagnostic message.

The monster is not removed, and no alternative position is explicitly selected by the QuakeC code.

The engine implementation reveals that the diagnostic message is somewhat more specific than the conditions actually being tested.

The function `PF_walkmove()` first checks whether the entity has any of the `FL_ONGROUND`, `FL_FLY` or `FL_SWIM` flags.

If none is present, the function returns failure without attempting movement.

Consequently, the diagnostic message may be produced because the monster has no supporting surface rather than because it is inside a wall.

If the initial check succeeds, `PF_walkmove()` delegates the movement attempt to `SV_movestep()` in `sv_move.c`.

For a walking monster, this function performs a vertical trace around the requested destination and checks whether the monster is adequately supported.

Even when the requested horizontal displacement is zero, this operation can adjust the entity's vertical position and update its supporting entity. It can also cause touch callbacks to be invoked when the entity is relinked.

The call to `walkmove(0,0)` is therefore not necessarily a read-only collision query.

It is a movement attempt with zero requested horizontal displacement, used here as a placement check.

> **🔴 EDITORIAL — EXPERIMENT:** Create a small test map containing Knights placed on a floor, intersecting a wall, above a floor, and without a nearby supporting surface. Record the return values of `droptofloor()` and `walkmove(0,0)`, together with any changes to the entity's origin, flags and supporting entity.

### Enabling Damage Reception

Having performed floor placement and the placement check, the function enables the monster to receive damage.

```c
self.takedamage = DAMAGE_AIM;
```

Recall that the Knight's spawn function establishes its initial health.

```c
self.health = 75;
```

The assignment to `takedamage` establishes a separate property.

The distinction can be seen at the beginning of the `T_Damage()` function in `combat.qc`.

```c
if (!targ.takedamage)
	return;
```

An entity with a zero value for `takedamage` is excluded from this damage-processing function, regardless of its health.

The game code uses several constants to describe damage eligibility, including `DAMAGE_NO`, `DAMAGE_YES` and `DAMAGE_AIM`.

The value `DAMAGE_AIM` also makes the entity eligible for consideration by the engine's `aim()` built-in function, as can be seen in `PF_aim()`.

We will leave the details of damage processing and weapon aiming until later chapters.

For now, we can see that establishing the Knight's initial health and enabling it to receive damage are two separate initialization operations, performed in different functions.

### Establishing Orientation and Viewing Position

The next statements establish properties related to the monster's orientation and perception.

```c
self.ideal_yaw = self.angles * '0 1 0';
if (!self.yaw_speed)
	self.yaw_speed = 20;
self.view_ofs = '0 0 25';
```

The `angles` field contains the orientation of the entity, represented by a vector containing its pitch, yaw and roll angles.

The yaw angle describes its horizontal facing direction.

In QuakeC, multiplying two vectors produces their dot product. The expression:

```c
self.angles * '0 1 0'
```

therefore extracts the yaw component of the entity's orientation.

The resulting value is assigned to `ideal_yaw`, which represents the direction toward which the monster should attempt to turn.

Initially, the desired facing direction matches the current facing direction.

The `yaw_speed` field controls how much the monster can turn during a call to the engine's `ChangeYaw()` built-in function.

If no value has previously been assigned, the function establishes a default value of 20.

Notice that this assignment is conditional. A previously established nonzero value is preserved.

Finally, the `view_ofs` field is assigned the vector:

```c
'0 0 25'
```

This establishes an offset of 25 units above the monster's origin.

The significance of this offset can be seen in the `visible()` function in `ai.qc`, which calculates positions from which a visibility trace is performed.

```c
spot1 = self.origin + self.view_ofs;
spot2 = targ.origin + targ.view_ofs;
```

The monster's viewing position is therefore not simply its origin.

Combining the Knight's dimensions with its view offset gives us the following vertical arrangement.

```text
       +-------------------+  +40  Top
       |                   |
       |         o---------+  +25  Viewing position
       |                   |
       |                   |
       |         *---------+    0  Origin
       |                   |
       |                   |
       +-------------------+  -24  Bottom
```

*Figure: The Knight's viewing position relative to its origin and bounding box. The viewing position is 49 units above the bottom of the bounding box and 15 units below its top.*

The viewing position is a property established by the game code. It does not necessarily correspond exactly to the position of the eyes represented in the Knight model.

> **🔴 EDITORIAL — SOURCE:** Compare the viewing position with the geometry of the Knight model in several animation frames. Include the viewing position in the proposed model and bounding-box illustration.

### Registering the Use Callback

The function also registers a callback for use events.

```c
self.use = monster_use;
```

The `use` field is a function-valued entity field that allows an entity to respond when activated by another entity.

Unlike the behavior callbacks registered by `monster_knight()`, this callback references a function implemented in shared game logic.

Every walking monster initialized by this function receives the same implementation of its use callback.

The callback provides an alternative mechanism through which a monster can acquire an enemy.

We will examine this mechanism at the end of the chapter.

### Identifying the Entity as a Monster

The final common property established before behavior selection is a flag.

```c
self.flags = self.flags | FL_MONSTER;
```

The `flags` field contains a collection of bit flags that describe properties of the entity.

The bitwise OR operation sets the `FL_MONSTER` flag without clearing any previously established flags.

For example, it preserves the `FL_ONGROUND` flag that may have been established during floor placement.

The distinction between the classname and the monster flag is useful.

The classname identifies the particular type of entity. For the Knight, this is `monster_knight`.

The `FL_MONSTER` flag identifies the entity as belonging to the broader category of monsters.

Shared game logic can therefore perform operations that apply to monsters without testing the classname of every known type of monster.

We have already seen an example of this in `Killed()`, where the flag is tested to determine whether the killed monster counter should be incremented.

At this point, the Knight has been configured as a particular type of monster by monster-specific code and as a walking monster by shared game logic.

What remains is to initiate a behavior.

## Selecting the Initial Behavior

A Knight encountered in the game may initially be standing in one place or walking along a predefined route.

This difference is determined, in part, by the properties of the monster specified in the map.

The remaining portion of `walkmonster_start_go()` examines these properties and invokes the registered behavior callbacks.

### Movement Targets

A monster may be assigned a destination toward which it should initially walk.

The destination is represented by another entity in the game world.

A common example is an entity with the classname `path_corner`. These entities provide destinations that monsters can use when walking along predefined routes.

The function `path_corner()` and the associated movement target logic are implemented in `ai.qc`.

Relationships between entities can be established in a map using two string-valued entity fields: `target` and `targetname`.

Consider the following illustrative entity definitions.

```text
{
"classname" "monster_knight"
"origin" "0 0 24"
"target" "corner1"
}
{
"classname" "path_corner"
"origin" "128 0 24"
"targetname" "corner1"
}
```

The Knight has a `target` value of `corner1`.

The path corner has a `targetname` value of `corner1`.

The matching strings describe a relationship between the two entities.

During initialization, the game code can resolve this relationship into an entity reference.

```mermaid
flowchart TD
    A["Knight entity<br/>target = corner1"]
    B["Path corner entity<br/>targetname = corner1"]
    C["Knight entity<br/>movetarget and goalentity"]

    A -->|Matching string values| B
    A -->|Target lookup establishes| C
    C -->|Entity references| B
```

*Figure: The map describes a relationship using matching string values. The game code resolves this relationship into entity references during deferred initialization.*

The distinction between the string-valued fields and the entity-valued fields is important.

| Entity Field | Type | Purpose |
|---|---|---|
| `target` | String | Identifies another entity by name. |
| `targetname` | String | Provides a name by which an entity can be located. |
| `movetarget` | Entity | Identifies the current destination along a movement route. |
| `goalentity` | Entity | Identifies the entity toward which the monster is currently attempting to move. |

A movement target is not necessarily an enemy.

A monster may walk toward a path corner without having acquired an enemy. Conversely, once it has acquired an enemy, its current movement goal may differ from its movement target.

We will examine how monsters follow movement routes in a later chapter.

Here, we are concerned only with establishing the initial destination.

### Resolving the Movement Target

The function first checks whether a target has been specified.

If it has, the following statements are executed.

```c
self.goalentity = self.movetarget = find(world, targetname, self.target);
self.ideal_yaw = vectoyaw(self.goalentity.origin - self.origin);
```

The function `find()` is an engine built-in function used to locate an entity whose specified field matches a given string.

Here, it searches for an entity whose `targetname` matches the monster's `target` value.

The search begins after the entity represented by `world`.

The implementation of `PF_Find()` in `pr_cmds.c` searches the allocated entities in order, skipping unused entities, and returns the first matching entity.

The resulting reference is assigned to both `movetarget` and `goalentity`.

Initially, the destination along the movement route and the current movement goal are the same entity.

The next statement establishes the desired facing direction toward this entity.

```c
self.ideal_yaw = vectoyaw(self.goalentity.origin - self.origin);
```

Subtracting the monster's origin from the goal entity's origin produces a displacement vector pointing from the monster toward its destination.

The built-in function `vectoyaw()` converts the horizontal component of this vector into a yaw angle.

The result is assigned to `ideal_yaw`.

Notice that this assignment does not change the monster's current orientation directly.

Instead, it establishes the direction toward which the monster should attempt to turn when it subsequently moves.

### Handling a Missing Target

The game code checks whether the target lookup succeeded.

```c
if (!self.movetarget)
{
	dprint ("Monster can't find target at ");
	dprint (vtos(self.origin));
	dprint ("\n");
}
// this used to be an objerror
```

If the target cannot be found, a diagnostic message is produced.

As with the earlier placement check, the function does not abort initialization.

The monster is not removed, and execution continues into the behavior-selection code.

There is an interesting detail in the ordering of these operations.

The function calculates the desired facing direction before checking whether `movetarget` refers to a successfully located entity.

In Quake, a failed `find()` operation returns a reference to the world entity.

The world entity has a zero-valued entity reference, allowing the game code to test the result using an expression such as:

```c
if (!self.movetarget)
```

However, this is not equivalent to dereferencing a null pointer in C.

The world entity is an actual entity with accessible fields. The expression `self.goalentity.origin` can therefore access the world entity's origin when the search fails.

This explains why the code can calculate a yaw angle before checking whether the target lookup succeeded.

The comment following the diagnostic message also suggests that the handling of missing targets was previously different.

> **🔴 EDITORIAL — HISTORY:** Investigate earlier available QuakeC sources for the referenced use of `objerror()`. Determine how the treatment of monsters with missing targets changed during development.

### Standing or Walking

We can now examine the complete behavior-selection block in `walkmonster_start_go()`.

The original indentation is preserved below.

```c
if (self.target)
{
	self.goalentity = self.movetarget = find(world, targetname, self.target);
	self.ideal_yaw = vectoyaw(self.goalentity.origin - self.origin);
	if (!self.movetarget)
	{
		dprint ("Monster can't find target at ");
		dprint (vtos(self.origin));
		dprint ("\n");
	}
// this used to be an objerror
	if (self.movetarget.classname == "path_corner")
		self.th_walk ();
	else
		self.pausetime = 99999999;
		self.th_stand ();
}
else
{
	self.pausetime = 99999999;
	self.th_stand ();
}
```

The simplest case occurs when the monster does not have a target.

The outer `else` branch assigns a large value to the `pausetime` field and invokes the standing behavior callback.

For a Knight, this invokes `knight_stand1()`.

The purpose of `pausetime` can be understood by examining the shared monster AI function `ai_stand()` in `ai.qc`.

```c
void() ai_stand =
{
	if (FindTarget ())
		return;

	if (time > self.pausetime)
	{
		self.th_walk ();
		return;
	}

// change angle slightly

};
```

The function first attempts to acquire an enemy using `FindTarget()`.

If an enemy is not acquired, it checks whether the current time exceeds the value of `pausetime`.

If it does, the function invokes the walking behavior callback.

Setting `pausetime` to the very large value of `99999999` effectively prevents this time-based transition from standing to walking during ordinary gameplay.

Importantly, this does not prevent the monster from thinking.

The monster continues executing the state functions in its standing behavior sequence, each of which invokes `ai_stand()`.

It also continues attempting to acquire an enemy.

The `pausetime` field should therefore not be confused with `nextthink`.

The former influences decisions made within shared monster AI. The latter determines when the engine should execute the entity's scheduled function.

### An Unexpected Behavior-Selection Detail

At first glance, the behavior-selection block appears to initiate walking when the target is a path corner and standing otherwise.

However, closer examination reveals something interesting.

Consider the following portion of the original code.

```c
if (self.movetarget.classname == "path_corner")
	self.th_walk ();
else
	self.pausetime = 99999999;
	self.th_stand ();
```

The indentation suggests that the assignment to `pausetime` and the invocation of `th_stand()` both belong to the `else` branch.

They do not.

Because the `else` branch does not contain braces, it controls only the assignment to `pausetime`.

The subsequent invocation of `th_stand()` is unconditional within the enclosing target-present branch.

The following is a reformatted version of the same code, with braces added to make its actual control flow explicit.

```c
if (self.movetarget.classname == "path_corner")
{
	self.th_walk ();
}
else
{
	self.pausetime = 99999999;
}

self.th_stand ();
```

A monster whose target is a path corner therefore invokes both its walking and standing behavior callbacks.

The direct invocations made by `walkmonster_start_go()` can be summarized as follows.

| Initial Configuration | Behavior Callbacks Invoked | Assigns `pausetime` |
|---|---|---|
| No target | `th_stand()` | Yes |
| Target is a path corner | `th_walk()`, then `th_stand()` | No |
| Target is not a path corner or is missing | `th_stand()` | Yes |

What happens when the Knight invokes its standing behavior immediately after invoking its walking behavior?

Recall that both behavior entry points are state functions.

```c
void()	knight_stand1	=[	$stand1,	knight_stand2	] {ai_stand();};
```

```c
void()	knight_walk1	=[	$walk1,		knight_walk2	] {
if (random() < 0.2)
	sound (self, CHAN_VOICE, "knight/idle.wav", 1,  ATTN_IDLE);
ai_walk(3);};
```

Invoking `knight_walk1()` selects the `$walk1` animation frame, establishes `knight_walk2()` as its default continuation and executes the function body.

Invoking `knight_stand1()` afterward selects the `$stand1` animation frame and establishes `knight_stand2()` as its default continuation, replacing the frame and scheduled function previously established by `knight_walk1()`.

However, `knight_stand1()` also invokes `ai_stand()`.

Recall the time-based transition in `ai_stand()`.

```c
if (time > self.pausetime)
{
	self.th_walk ();
	return;
}
```

In the path-corner case, the initialization code does not assign the large value to `pausetime`.

For an ordinary Knight whose `pausetime` is still zero, the condition will be true, provided that `FindTarget()` has not already acquired an enemy.

The standing state function may therefore immediately invoke the first walking state function again.

```mermaid
sequenceDiagram
    participant S as walkmonster_start_go()
    participant W as knight_walk1()
    participant B as knight_stand1()
    participant A as ai_stand()

    S->>W: self.th_walk()
    Note over W: Select walk1<br/>Schedule knight_walk2<br/>Execute ai_walk(3)
    W-->>S: Return
    S->>B: self.th_stand()
    Note over B: Select stand1<br/>Schedule knight_stand2
    B->>A: Immediate call
    Note over A: No enemy acquired<br/>time > pausetime
    A->>W: self.th_walk()
    Note over W: Select walk1<br/>Schedule knight_walk2<br/>Execute ai_walk(3)
    W-->>A: Return
    A-->>B: Return
    B-->>S: Return
```

*Figure: A possible sequence of immediate function calls during the initialization of a Knight with a valid path-corner target. Dashed arrows in this sequence diagram denote function returns, not deferred execution. The sequence assumes that no enemy is acquired and that movement does not otherwise interrupt the behavior.*

Under these conditions, the Knight may execute the first walking state function twice during the same invocation of its deferred initialization function.

This includes two invocations of `ai_walk(3)` and two opportunities to select the Knight's idle sound.

This does not necessarily mean that the monster moves exactly six units. The movement attempts may be blocked, and the game code invoked during movement may change the monster's runtime state.

For example, reaching a path corner during the first movement attempt may modify the movement target or `pausetime`.

Nor does it necessarily mean that the player sees a walking frame followed by a standing frame followed by another walking frame.

These animation frames are selected during a sequence of immediate function calls. Intermediate selections may be replaced before the resulting entity state is communicated to the client.

The eventual result may simply be a Knight that appears to begin walking normally.

Nevertheless, the sequence of operations responsible for that result is more complicated than the indentation of the original code suggests.

This example demonstrates why we must distinguish the default continuation established by a state function from the function that is actually scheduled when all immediate function calls have finished.

> **🔴 EDITORIAL — EXPERIMENT:** Instrument `walkmonster_start_go()`, `knight_walk1()`, `knight_stand1()` and `ai_stand()` to record their invocation order for a Knight with a valid path-corner target. Record `origin`, `frame`, `pausetime`, `think` and `nextthink` before and after each invocation. Position the path corner sufficiently far away to avoid reaching it during initialization.

> **🔴 EDITORIAL — HISTORY:** Compare the behavior-selection block in subsequent QuakeC releases to determine whether the braces or control flow were changed. The control flow is established by the source, but its intended behavior and practical consequences require further investigation before describing it as a bug.

## Initiating the First Behavior Sequence

We have now established how the initialization code selects and invokes behavior callbacks.

Let us follow the simpler case of a Knight with no movement target to understand how initialization gives way to repeated thinking.

### Invoking the Standing Behavior

Recall that the Knight's spawn function registers its standing behavior callback using the assignment:

```c
self.th_stand = knight_stand1;
```

Later, during deferred initialization, shared game logic invokes the callback.

```c
self.th_stand ();
```

Because `self` refers to a Knight, the registered function is `knight_stand1()`.

The invocation therefore executes the following state function.

```c
void()	knight_stand1	=[	$stand1,	knight_stand2	] {ai_stand();};
```

The state declaration selects the `$stand1` animation frame, establishes `knight_stand2()` as the default continuation and establishes a think time one tenth of a second in the future.

The function body then invokes `ai_stand()`.

Assuming that no enemy is acquired and that no other operation changes the scheduled function, the state function returns with `knight_stand2()` scheduled for subsequent execution.

```mermaid
flowchart TD
    A["monster_knight()"]
    B["th_stand = knight_stand1"]
    C["walkmonster_start()"]
    D["walkmonster_start_go()"]
    E["self.th_stand()"]
    F["knight_stand1()"]
    G["ai_stand()"]
    H["knight_stand2()"]
    I["knight_stand3()"]

    A -->|Assign function reference| B
    A --> C
    C -.-> D
    D -->|Invoke behavior callback| E
    E -->|Invoke registered function| F
    B -->|Supplies function reference| E
    F --> G
    F -.->|Default continuation| H
    H -.->|Default continuation| I
```

*Figure: Following the standing behavior callback from its registration in `monster_knight()` to its invocation during deferred initialization. The first state function establishes a default continuation, allowing the behavior sequence to progress through subsequent thinking.*

Notice that `walkmonster_start_go()` does not contain a direct reference to the function `knight_stand1()`.

The shared initialization code initiates the standing behavior through a behavior callback.

The Knight-specific implementation determines which function is actually invoked.

This completes the connection between the monster-specific configuration performed by the spawn function and the execution of the behavior sequences examined in the previous chapter.

### Applying the Second Random Offset

There is one remaining statement in `walkmonster_start_go()`.

After the behavior callbacks have been invoked, the function executes:

```c
// spread think times so they don't all happen at same time
self.nextthink = self.nextthink + random()*0.5;
```

This is the same expression used earlier in `walkmonster_start()`.

However, the circumstances under which it executes are different.

When `walkmonster_start()` is invoked, the entity's `nextthink` field ordinarily contains zero.

When the final statement in `walkmonster_start_go()` is executed, a state function or another behavior-related function has ordinarily already established a scheduled think time relative to the current game time.

For the uninterrupted standing case, `knight_stand1()` establishes a scheduled think time of approximately:

```c
time + 0.1
```

The final statement in `walkmonster_start_go()` adds a random offset of up to half a second to this existing think time.

Conceptually, the resulting value is:

```c
time + 0.1 + random()*0.5
```

This is an explanatory expression rather than a replacement for the original code.

The resulting interval before the next scheduled state function is approximately 0.1 to 0.6 seconds.

Unlike the first random offset, this offset is ordinarily applied to a think time that lies in the future.

It therefore has the potential to distribute the subsequent thinking of monsters across different engine frames.

Consider three Knights that invoke their first standing state functions at time 1.0.

| Monster | Default Think Time | Random Offset | Adjusted Think Time |
|---|---:|---:|---:|
| Knight A | 1.10 | 0.03 | 1.13 |
| Knight B | 1.10 | 0.27 | 1.37 |
| Knight C | 1.10 | 0.44 | 1.54 |

The numbers are illustrative, but demonstrate how the second random offset changes the subsequent scheduled think times.

The offset is not added again on every invocation of a state function.

Once the behavior sequence begins progressing normally, the state functions establish their usual think intervals.

The offset introduced during initialization can therefore shift the timing of the behavior sequence relative to those of other monsters.

Different requested think times do not guarantee execution in different engine frames. The engine determines when scheduled functions are eligible for execution, and subsequent game logic may modify their timing.

> **🔴 EDITORIAL — EXPERIMENT:** Measure the execution times and engine frames of successive state functions for a group of Knights. Compare the distribution of thinking with and without the second random offset. Produce a timeline based on the measured results to replace or supplement the illustrative timing examples.

### From Initialization to Thinking

We can now follow the scheduled function through the complete initialization process.

For a Knight with no movement target that does not acquire an enemy, the relevant entity fields progress through the following values.

| Execution Point | `think` | `nextthink` |
|---|---|---|
| After `walkmonster_start()` | `walkmonster_start_go` | Initial random offset |
| Entry to `walkmonster_start_go()` | `walkmonster_start_go` | Zero |
| State declaration in `knight_stand1()` | `knight_stand2` | Current time + 0.1 |
| End of `walkmonster_start_go()` | `knight_stand2` | Current time + 0.1 + random offset |
| State declaration in `knight_stand2()` | `knight_stand3` | Current time + 0.1 |

The zero value at entry to `walkmonster_start_go()` is established by the engine.

The implementation of `SV_RunThink()` clears the entity's `nextthink` field before invoking the scheduled function.

The function must therefore establish a new think time, directly or indirectly, if the entity is to continue thinking.

In this case, the state declaration in `knight_stand1()` establishes the subsequent think time and scheduled continuation.

The final statement in `walkmonster_start_go()` modifies that think time without changing the scheduled function.

The engine will subsequently execute `knight_stand2()`, which establishes its own default continuation, and so on.

There is no longer any need for either of the initialization functions.

The monster's state functions maintain the progression of its behavior sequence through the entity thinking mechanism.

### The Complete Startup Process

We can summarize the initialization of a Knight in a single diagram.

```mermaid
flowchart TD
    A["Map entity<br/>classname = monster_knight"]
    B["Engine<br/>Create entity and assign self"]
    C["monster_knight()<br/>Configure Knight and register callbacks"]
    D["walkmonster_start()<br/>Increment monster counter<br/>Schedule initialization"]
    E["walkmonster_start_go()<br/>Floor placement and common properties"]
    F{"Has target?"}
    G["Resolve target and establish ideal_yaw"]
    H{"Target is path_corner?"}
    I["Set large pausetime"]
    J["self.th_walk()"]
    K["self.th_stand()"]
    L["Add random think-time offset"]
    M["Scheduled function established<br/>by preceding behavior logic"]

    A -->|Loaded by| B
    B -->|Invoke spawn function| C
    C --> D
    D -.->|Deferred execution| E
    E -->|Continue initialization| F
    F -->|No| I
    F -->|Yes| G
    G -->|Then| H
    H -->|No| I
    H -->|Yes| J
    J -->|After callback returns| K
    I -->|Then| K
    K -->|After callback returns| L
    L -.->|Subsequent thinking| M
```

*Figure: The complete startup path of a Knight. The diagram shows the direct behavior-callback invocations made by the initialization code, including the unconditional invocation of `th_stand()` after `th_walk()` in the path-corner case. The eventual scheduled function depends on the logic executed by those callbacks.*

The monster-specific code establishes the properties and behavior entry points particular to the Knight.

Shared game logic performs the remaining initialization common to walking monsters.

The engine provides the mechanism through which initialization is deferred and subsequent thinking takes place.

The result is a functioning monster executing its own behavior sequences.

## Activating a Monster

A monster that is standing or walking is already active in the sense that it is executing game logic.

It does not need to acquire an enemy before it begins thinking.

The state functions in its standing or walking behavior sequence repeatedly invoke shared monster AI, which may eventually acquire an enemy through the ordinary perception mechanism.

However, there is another mechanism through which a monster can acquire an enemy.

Recall the use callback registered during `walkmonster_start_go()`.

```c
self.use = monster_use;
```

This callback allows another entity to activate the monster.

### Activating Entities Through Targets

Earlier, we saw how the `target` and `targetname` fields can be used to establish a relationship between a monster and its movement target.

The same fields are used more generally to establish relationships between entities that activate one another.

For example, a trigger may have a `target` value that matches the `targetname` of a monster.

When the player activates the trigger, shared game logic can locate the monster and invoke its use callback.

The relevant shared function is `SUB_UseTargets()` in `subs.qc`.

Among its responsibilities is locating entities whose `targetname` matches the activating entity's `target`.

For each matching entity, it temporarily assigns that entity to `self` and invokes its use callback when appropriate.

The global variable `activator` identifies the entity responsible for the activation.

Consider a trigger configured to activate a Knight.

```mermaid
flowchart TD
    A["Player"]
    B["Trigger<br/>target = guard"]
    C["SUB_UseTargets()"]
    D["Knight<br/>targetname = guard"]
    E["monster_use()"]

    A -->|Activates| B
    B -->|Through trigger game logic| C
    C -->|Locate matching target| D
    D -->|Invoke registered use callback| E
    A -->|Identified by activator| E
```

*Figure: A player activates a trigger that targets a Knight. Shared game logic locates the Knight and invokes its registered use callback, with the player identified by the global variable `activator`.*

The player does not necessarily need to be visible to the Knight when this occurs.

The activation mechanism is distinct from the monster's ordinary perception mechanism.

### The `monster_use()` Function

The implementation of `monster_use()` is located near the beginning of `monsters.qc`.

The complete function is reproduced below.

```c
void() monster_use =
{
	if (self.enemy)
		return;
	if (self.health <= 0)
		return;
	if (activator.items & IT_INVISIBILITY)
		return;
	if (activator.flags & FL_NOTARGET)
		return;
	if (activator.classname != "player")
		return;

// delay reaction so if the monster is teleported, its sound is still
// heard
	self.enemy = activator;
	self.nextthink = time + 0.1;
	self.think = FoundTarget;
};
```

The function first determines whether the activation should be accepted.

It then assigns an enemy and schedules the monster's response.

### Rejecting Activation

The first portion of the function consists of several guard clauses.

The activation is rejected if the monster already has an assigned enemy.

```c
if (self.enemy)
	return;
```

It is also rejected if the monster has no remaining health.

```c
if (self.health <= 0)
	return;
```

The remaining conditions concern the activator.

```c
if (activator.items & IT_INVISIBILITY)
	return;
if (activator.flags & FL_NOTARGET)
	return;
if (activator.classname != "player")
	return;
```

The activator must be a player that does not possess the invisibility item and is not marked with the `FL_NOTARGET` flag.

If any of these conditions causes the function to return, no enemy is assigned and the monster's existing scheduled function is left unchanged by `monster_use()`.

Notice what the function does not examine.

It does not calculate the distance between the monster and the activator. It does not perform a visibility trace. It does not determine whether the monster is facing the activator.

These operations are associated with the ordinary enemy-acquisition mechanism in shared monster AI.

The use callback provides a separate mechanism that can assign an eligible player as an enemy without performing those perception checks.

### Scheduling the Response

If none of the guard clauses causes the function to return, the monster accepts the activator as its enemy.

```c
self.enemy = activator;
self.nextthink = time + 0.1;
self.think = FoundTarget;
```

The assignment to `enemy` takes effect immediately.

The function `FoundTarget()`, however, is scheduled for subsequent execution.

This distinction is important.

The monster has acquired an enemy, but the function responsible for establishing its response to that enemy has not yet been invoked.

The assignment to `think` replaces any previously scheduled function.

For example, if a standing Knight previously had `knight_stand5()` scheduled as its continuation, that continuation is replaced with `FoundTarget()`.

The use callback can therefore interrupt the progression of an existing behavior sequence through the same thinking mechanism used to progress that sequence.

The source comment explains that the response is delayed to accommodate situations in which the monster is teleported.

```c
// delay reaction so if the monster is teleported, its sound is still
// heard
```

The intended effect is to allow the monster's position to change before its enemy acquisition sound is produced.

This provides another example of the use of deferred execution to coordinate operations involving multiple entities.

> **🔴 EDITORIAL — EXPERIMENT:** Identify or construct a map arrangement in which the activation of a monster is associated with teleportation. Compare the monster's position when `monster_use()` executes with its position when `FoundTarget()` executes, and examine the origin of the resulting sound.

### Initiating Hostile Behavior

When the engine executes the scheduled function, control passes to `FoundTarget()` in `ai.qc`.

The implementation is:

```c
void() FoundTarget =
{
	if (self.enemy.classname == "player")
	{	// let other monsters see this monster for a while
		sight_entity = self;
		sight_entity_time = time;
	}

	self.show_hostile = time + 1;		// wake up other monsters

	SightSound ();
	HuntTarget ();
};
```

The function establishes information related to the monster's acquisition of an enemy, plays the appropriate sound through `SightSound()` and invokes `HuntTarget()`.

For a Knight, the sound selected by `SightSound()` is `knight/ksight.wav`, one of the resources precached by `monster_knight()`.

The function `HuntTarget()` prepares the monster to pursue its enemy.

```c
void() HuntTarget =
{
	self.goalentity = self.enemy;
	self.think = self.th_run;
	self.ideal_yaw = vectoyaw(self.enemy.origin - self.origin);
	self.nextthink = time + 0.1;
	SUB_AttackFinished (1);	// wait a while before first attack
};
```

The function assigns the enemy as the monster's current movement goal, establishes the desired facing direction toward it and schedules the monster's running behavior entry point. It also invokes shared game logic concerned with attack timing.

Recall the assignment made in the Knight's spawn function.

```c
self.th_run = knight_run1;
```

The statement in `HuntTarget()` is:

```c
self.think = self.th_run;
```

For a Knight, this copies the function reference `knight_run1` into the entity's `think` field.

The running state function is not invoked immediately.

This provides a useful contrast with the manner in which the standing behavior is initiated during initialization.

```c
self.th_stand ();
```

The parentheses invoke the registered function immediately.

In contrast:

```c
self.think = self.th_run;
```

copies the registered function reference into the field used by the thinking mechanism.

Together with the assignment to `nextthink`, this establishes deferred execution of the running behavior entry point.

```mermaid
flowchart TD
    A["SUB_UseTargets()"]
    B["monster_use()"]
    C{"Activation accepted?"}
    D["Return"]
    E["enemy = activator<br/>think = FoundTarget<br/>nextthink = time + 0.1"]
    F["FoundTarget()"]
    G["SightSound()"]
    H["HuntTarget()"]
    I["knight_run1()"]
    J["knight_run2()"]

    A -->|Invoke use callback| B
    B -->|Evaluate guard clauses| C
    C -->|No| D
    C -->|Yes| E
    E -.->|Deferred response| F
    F --> G
    F --> H
    H -.->|think = th_run| I
    I -.->|Default continuation| J
```

*Figure: Activation through the monster's use callback. The enemy is assigned immediately. The enemy acquisition response and the running behavior entry point are scheduled for later execution.*

Assuming no intervening operations change the scheduled functions, the Knight begins its running behavior approximately two tenths of a second after the accepted invocation of `monster_use()`.

The first interval precedes the execution of `FoundTarget()`. The second precedes the execution of the running behavior entry point.

As always, the actual timing of these invocations depends on the engine's thinking mechanism.

The Knight now has an enemy and a movement goal corresponding to that enemy.

The details of how it pursues its enemy, selects attacks and responds to changes in the game world will be examined in subsequent chapters.

## Summary

In this chapter, we followed the creation and initialization of a Knight from its definition in a map through to the execution of its first behavior sequence.

The engine creates the entity, establishes its map-defined properties and invokes the corresponding spawn function with the entity assigned to `self`.

The Knight's spawn function configures its monster-specific properties, including its resources, physical dimensions, initial health and behavior callbacks.

The function then delegates further initialization to shared game logic.

Rather than completing initialization immediately, `walkmonster_start()` schedules `walkmonster_start_go()` for subsequent execution. This allows the remaining initialization operations to take place after the map's entities have been spawned.

The deferred initialization function places the monster on the floor, checks its placement, establishes common monster properties, resolves any specified movement target and invokes its behavior callbacks.

The invocation of a state function establishes an animation frame, a default continuation and a subsequent think time. The monster can then continue executing its behavior sequence through the engine's thinking mechanism.

We also examined several interesting details of the implementation.

The first random think-time offset is ordinarily applied to a zero-valued think time, producing a time that is already in the past when the engine begins thinking. The second offset is ordinarily applied to a think time that has been established relative to the current game time.

The initial behavior-selection code contains a conditional whose indentation does not accurately describe its control flow. A monster with a path-corner target invokes both its walking and standing behavior callbacks, potentially initiating walking again from within the standing state function.

Finally, we examined the use callback as an alternative mechanism for acquiring an enemy and initiating hostile behavior.

Together, these mechanisms reveal the division of responsibilities between monster-specific code, shared game logic and the engine.

The Knight-specific code describes the properties and behavior entry points of the Knight. Shared game logic initiates these behaviors and performs operations common to multiple monsters. The engine provides the services and deferred execution mechanism upon which the implementation depends.

The Knight is now a functioning monster.

We can proceed to examine what happens when its state functions invoke the shared monster AI responsible for standing, walking, perceiving the game world and pursuing an enemy.
