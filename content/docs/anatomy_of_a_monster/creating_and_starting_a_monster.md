---
title: "Creating and Starting a Monster"
weight: 30
---

# Creating and Starting a Monster

A Knight begins as an entity defined in a map. Before it can stand, walk, or acquire an enemy, the game code must establish its physical properties, register its behavior callbacks, and initiate its first behavior.

The initialization of a Knight illustrates how monster-specific code, shared game logic, and the engine cooperate to establish a functioning monster.

| Function | Source File | Responsibility |
|---|---|---|
| `monster_knight()` | `knight.qc` | Configure the entity as a Knight. |
| `walkmonster_start()` | `monsters.qc` | Schedule further initialization. |
| `walkmonster_start_go()` | `monsters.qc` | Complete initialization and initiate behavior. |

The first two functions execute while the map is being loaded. The third executes later through the entity thinking mechanism.

## From Map Entity to Monster

Consider the following illustrative map entity definition, which specifies a Knight's classname, initial position, and horizontal orientation:

```text
{
    "classname" "monster_knight"
    "origin" "128 256 64"
    "angle" "90"
}
```

When loading the map, the engine creates an entity and assigns its map-defined properties. In `ED_LoadFromFile()` in `pr_edict.c`, the engine uses the classname to locate the corresponding QuakeC function, assigns the entity to the global variable `self` and invokes that function.

For the entity above, the function is `monster_knight()`. This is a *spawn function*: it configures an existing entity rather than allocating a new one. The map establishes properties such as its initial position, while the spawn function establishes the properties and callbacks that make it a Knight.

## Configuring the Knight

The Knight's spawn function is located at the end of `knight.qc`, following the implementation of its behaviors. Here is the complete function:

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

Unlike the state functions examined in [*Meet the Knight*](meet_the_knight.md), `monster_knight()` is an ordinary function. It explicitly configures the entity and registers its behavior callbacks without invoking a behavior entry point.

### Deathmatch and Resource Precaching

If deathmatch is enabled, the function removes the entity using the built-in function `remove()` and returns. None of the subsequent initialization operations takes place.

Otherwise, the function precaches two models and six sounds using the built-in functions `precache_model()` and `precache_sound()`. The models represent the Knight and its severed head. Precaching makes resources available to the engine in advance of their use; it does not assign a model to an entity or play a sound.

These operations take place while the server is loading. The engine avoids adding duplicate precache entries when multiple Knights request the same resources. Other resources, such as the generic gib models, are precached by shared game logic in `world.qc`.

### Configuring Solidity, Movement and Dimensions

The assignments to `solid` and `movetype` establish how the engine handles the Knight in the physical simulation. `SOLID_SLIDEBOX` determines its form of solidity, and `MOVETYPE_STEP` selects the physics used by walking monsters (`SV_Physics_Step()` in `sv_phys.c`). Assigning a movement type does not initiate a walking behavior; movement requests are made later by monster AI.

The call to `setmodel()` assigns the precached Knight model to the entity, making its animation frames available. This built-in also establishes dimensions from the model's bounds, which the following `setsize()` call replaces with explicit dimensions.

The vectors `'-16 -16 -24'` and `'16 16 40'` specify the minimum and maximum extents of an axis-aligned bounding box relative to the entity's origin. Subtracting the minimum from the maximum along each axis gives a bounding box measuring 32 × 32 × 64 Quake units. The origin is not at its geometric center: the box extends 24 units below it and 40 units above it.

The bounding box is used in movement and collision-related operations and is distinct from the visible model. Selecting a different animation frame does not, by itself, change the bounding box.

### Assigning Initial Health

The assignment to `health` gives every Knight that reaches it an initial health of 75, regardless of the difficulty setting. This is distinct from enabling the entity to receive damage, which takes place during shared initialization through the `takedamage` field.

### Registering Behavior Callbacks

The spawn function assigns function references to the monster's behavior callback fields. These fields are declared in `defs.qc`:

```c
.void() th_stand;
.void() th_walk;
.void() th_run;
.void() th_missile;
.void() th_melee;
.void(entity attacker, float damage) th_pain;
.void() th_die;
```

The Knight registers behavior entry points for standing, walking, running, melee attacks, pain and death. It leaves `th_missile` unassigned because it does not implement a ranged attack through this callback.

Registering a callback does not invoke the referenced function. For example, assigning `knight_stand1` to `th_stand` establishes which function will execute when shared game logic calls `self.th_stand()`. The same call can initiate the standing behavior of another kind of monster without shared game logic having to identify that monster's classname.

This separation between shared game logic and monster-specific behavior entry points is fundamental to Quake's monster implementation. Having registered these callbacks, the spawn function delegates the remaining initialization to `walkmonster_start()` in `monsters.qc`.

## Scheduling Initialization

The complete implementation of `walkmonster_start()` is:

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

The function assigns `walkmonster_start_go` to `think` and adds a random offset to `nextthink`. Rather than invoking `walkmonster_start_go()` immediately, it schedules the function for execution by the engine. Control returns to the spawn function, which then returns to the engine.

### Why Initialization Is Deferred

The comments identify two reasons for the scheduling arrangement. First, the engine invokes spawn functions as it processes the map's entity definitions. Other entities may not have been initialized when a monster's spawn function executes. Deferring floor placement allows supporting entities, such as doors, to be spawned first. It also allows movement targets defined elsewhere in the map to be available when the monster looks for them.

Second, monsters commonly execute state functions at intervals of approximately one tenth of a second. If many monsters have the same scheduled think times, their AI and movement operations can become concentrated within the same engine frames. The random think-time offsets introduced during initialization are intended to distribute this work over time. A second offset is applied after behavior has been initiated, as we will see shortly.

We refer to this arrangement as *two-phase initialization*: monster-specific configuration and scheduling during map loading, followed by deferred initialization. This is a descriptive term for the organization of the code, not a special QuakeC mechanism. The separation is implemented using ordinary entity thinking.

In this implementation, the initial randomized deadline is ordinarily already in the past when server physics begins. The second random offset, applied after the initial behavior callback executes, is therefore the one that distributes subsequent monster thinking over time.

### Counting Monsters

The final statement increments the global `total_monsters` counter. The monster is counted before deferred initialization completes, regardless of whether it is subsequently placed successfully or begins executing a behavior sequence. A Knight removed by the deathmatch guard never reaches this statement. We will examine the corresponding `killed_monsters` counter in [*Dying*](dying.md).

## Completing Initialization

When the engine executes the scheduled function, `walkmonster_start_go()` in `monsters.qc`, it assigns the monster to `self` again. The original spawn function is no longer executing.

The shared function first performs floor placement and establishes properties common to walking monsters. The first portion of the function is reproduced below; its remaining statements follow in the next section.

```c
void() walkmonster_start_go =
{
    local string stemp;
    local entity etemp;

    self.origin_z = self.origin_z + 1;    // raise off floor a bit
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

```mermaid
flowchart LR
    accTitle: Common initialization of a walking monster
    accDescr: Two-column flowchart connected by matching continuation markers. A failed placement check does not stop initialization.

    subgraph P["Placement and Initial Properties"]
        direction TB

        A["walkmonster_start_go()"]
        B["Raise origin_z by 1"]
        C["droptofloor()"]
        D{"walkmove(0,0)<br/>succeeds?"}
        E["Print placement<br/>diagnostic"]
        F["Set takedamage and<br/>ideal_yaw"]
        X(("1"))

        A --> B
        B --> C
        C --> D
        D -->|No| E
        D -->|Yes| F
        E --> F
        F --> X
    end

    subgraph Q["Remaining Common Properties"]
        direction TB

        Y(("1"))
        G{"yaw_speed<br/>is zero?"}
        H["Set yaw_speed = 20"]
        I["Set view_ofs<br/>Register use callback"]
        J["Set FL_MONSTER"]
        K["Initial behavior selection"]

        Y --> G
        G -->|Yes| H
        G -->|No| I
        H --> I
        I --> J
        J --> K
    end

    P ~~~ Q

    classDef default fill:#edf4f8,stroke:#285b77,color:#20313d,stroke-width:1.3px;
    classDef decision fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef connector fill:#ffffff,stroke:#285b77,color:#20313d,stroke-width:1.5px;

    style P fill:none,stroke:#a5b4bf
    style Q fill:none,stroke:#a5b4bf

    linkStyle default stroke:#4c606e,stroke-width:1.5px;
    linkStyle 13 stroke:transparent,fill:none;

    class D,G decision;
    class X,Y connector;
```

*Figure: The first portion of `walkmonster_start_go()`, read from top to bottom in the left column and then in the right column, following the matching numbered connectors. Solid arrows show control flow, including immediate calls to built-in functions. Initialization continues even if the placement check fails. The two groupings are explanatory rather than separate functions.*

### Floor Placement and Placement Checking

The function raises the monster's current origin by one unit and calls `droptofloor()`. This built-in attempts to move the monster's bounding box downward by tracing toward a position 256 units below its origin (`PF_droptofloor()` in `pr_cmds.c`). If successful, it places the monster on a supporting surface, sets `FL_ONGROUND` and assigns the supporting entity to `groundentity`. The operation uses the bounding box established by `setsize()`, not the geometry of the visible model.

![Before and after a successful droptofloor call. The box and origin move downward together until the lower face rests on the supporting surface.](/figures/knight-floor-placement.svg)

*Figure: Illustrative successful floor placement by `droptofloor()`, after the one-unit rise. The solid blue arrow shows downward displacement, and the dashed outline marks the earlier position. The bounding box and its origin move together; the starting clearance is illustrative, not a measured drop distance.*

The initialization code does not check the return value of `droptofloor()`. Instead, it calls `walkmove(0,0)`, requesting a movement attempt with zero horizontal displacement. If this fails, it prints a diagnostic containing the monster's origin and continues initialization.

Despite the wording of the diagnostic, failure does not necessarily mean that the monster is inside a wall: the built-in can also fail when a walking monster lacks floor support. Furthermore, `walkmove(0,0)` is a movement attempt rather than a read-only collision query. It can adjust the monster's vertical position or supporting entity and invoke touch callbacks. We will examine the underlying movement operations in [*Running and Chasing*](running_and_chasing.md).

### Common Monster Properties

The remaining assignments establish common monster properties:

| Field | Initial Value or Operation | Purpose |
|---|---|---|
| `takedamage` | `DAMAGE_AIM` | Enables damage reception and makes the entity eligible for consideration by the engine's `aim()` built-in. |
| `ideal_yaw` | `self.angles * '0 1 0'` | Sets the desired yaw to the current yaw. |
| `yaw_speed` | `20`, if previously zero | Limits rotation during an individual `ChangeYaw()` operation; preserves a previously assigned nonzero value. |
| `view_ofs` | `'0 0 25'` | Establishes the view offset relative to the origin. |
| `use` | `monster_use` | Registers the shared use callback for activation by another entity. |
| `flags` | Set `FL_MONSTER` | Identifies the entity as a monster without clearing existing flags, such as `FL_ONGROUND`. |

The `angles` field is a vector containing pitch, yaw and roll. Multiplying two vectors in QuakeC calculates their dot product. The expression `self.angles * '0 1 0'` therefore calculates pitch × 0 + yaw × 1 + roll × 0, extracting the yaw component. Assigning this value to `ideal_yaw` makes the initial desired yaw match the current yaw without changing the entity's orientation.

The view offset establishes a viewing position 25 units above the monster's origin. Shared monster AI uses `self.origin + self.view_ofs` when calculating the starting position of a visibility trace in `visible()` in `ai.qc`.

The `FL_MONSTER` flag allows shared game logic to recognize the entity as a monster independently of its classname. With these common properties established, the function proceeds to select the initial behavior.

## Selecting the Initial Behavior

The remainder of `walkmonster_start_go()` resolves the monster's movement target, invokes behavior callbacks and adjusts the scheduled think time:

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

// spread think times so they don't all happen at same time
self.nextthink = self.nextthink + random()*0.5;
```

```mermaid
flowchart LR
    accTitle: Initial behavior selection in walkmonster_start_go
    accDescr: Two-column flowchart connected by matching numbered continuation markers. If target is present, resolve the movement target and desired yaw, report missing targets, and call th_walk for a path_corner. All paths directly call th_stand; non-path-corner paths also set pausetime. After the callback returns, add the random think-time offset before subsequent thinking.

    subgraph P["Movement Target Resolution"]
        direction TB

        A["After common monster properties"]
        B{"self.target<br/>is set?"}
        C["Find matching targetname<br/>Set goalentity, movetarget<br/>Calculate ideal_yaw"]
        D{"movetarget<br/>is nonzero?"}
        E["Print missing-target<br/>diagnostic"]
        X1(("1"))
        X2(("2"))

        A --> B
        B -->|Yes| C
        C --> D
        D -->|No| E
        D -->|Yes| X1
        E --> X1
        B -->|No| X2
    end

    subgraph Q["Initial Behavior and Scheduling"]
        direction TB

        Y1(("1"))
        Y2(("2"))
        F{"movetarget.classname<br/>is path_corner?"}
        G["Call self.th_walk()"]
        H["Set pausetime = 99999999"]
        I["Call self.th_stand()"]
        J["Add random offset<br/>to nextthink"]
        K["Function scheduled<br/>by behavior logic"]

        Y1 --> F
        F -->|Yes| G
        F -->|No| H
        Y2 --> H
        G -->|Callback returns| I
        H --> I
        I -->|Callback returns| J
        J -.->|Deferred execution| K
    end

    P ~~~ Q

    classDef default fill:#edf4f8,stroke:#285b77,color:#20313d,stroke-width:1.3px;
    classDef decision fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef deferred fill:#eaf4f0,stroke:#28665e,color:#20313d,stroke-width:1.3px;
    classDef terminal fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef connector fill:#ffffff,stroke:#285b77,color:#20313d,stroke-width:1.5px;

    style P fill:none,stroke:#a5b4bf
    style Q fill:none,stroke:#a5b4bf

    linkStyle default stroke:#4c606e,stroke-width:1.5px;
    linkStyle 15 stroke:transparent,fill:none;

    class B,D,F decision;
    class K deferred;
    class X1,X2,Y1,Y2 connector;
```

*Figure: The second portion of `walkmonster_start_go()`, read from the left column to the right column using the matching numbered connectors. Solid arrows show control flow and immediate callback invocations, while the dashed arrow indicates subsequent thinking. The diagram shows the direct calls made by initialization, not every call made within the behavior callbacks. The two groupings are explanatory rather than separate functions.*

### Movement Targets

A map can specify an initial destination for a monster using the string-valued fields `target` and `targetname`. Consider a Knight configured to walk toward a patrol point:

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

The Knight's `target` matches the `targetname` of the `path_corner` entity. During initialization, the built-in function `find()` searches for the first entity with a matching target name, starting after `world`. The resulting entity reference is assigned to both `movetarget` (the current movement target along a patrol route) and `goalentity` (the current movement goal).

These fields initially refer to the same entity, but can differ later, such as when a monster pursues an enemy. The call to `vectoyaw()` calculates the desired yaw from the displacement vector between the monster and its movement goal; it does not turn the monster immediately. We will examine patrol routes and their touch callbacks in [*Walking and Patrolling*](walking_and_patrolling.md).

### Standing or Walking

If the target lookup fails, `find()` returns the world entity, whose entity reference has a value of zero. The code prints a diagnostic containing the monster's origin and continues initialization. The preceding calculation of desired yaw can access the world entity's fields even in this case.

If the monster has no target, or if the resolved target is not a `path_corner`, the initialization code assigns `99999999` to `pausetime` and invokes `th_stand()`. This establishes a distant pause deadline. In `ai_stand()` in `ai.qc`, the monster first attempts to acquire an enemy through `FindTarget()`. If that fails, it invokes `th_walk()` only when `time > self.pausetime`.

The large pause deadline therefore prevents the ordinary time-based transition from standing to walking. It does not prevent the monster from thinking or attempting to acquire an enemy. We will examine the standing behavior in detail in [*Standing Idle*](standing_idle.md).

### An Unexpected Behavior-Selection Detail

Examine the unbraced inner conditional in the preceding source listing. Although the indentation suggests that both the assignment to `pausetime` and the call to `th_stand()` belong to the inner `else` branch, only the assignment does. The call to `th_stand()` executes unconditionally within the target-present branch. A monster with a valid path-corner target therefore invokes `th_walk()` and then `th_stand()` during the same invocation of `walkmonster_start_go()`. For a Knight, the second call selects the standing animation frame and establishes the standing state function's default continuation, replacing whatever was established by the first walking state function. However, the standing state function also invokes `ai_stand()`. In the path-corner case, initialization has not set the distant pause deadline. If no enemy is acquired and the pause deadline is still zero, `time > self.pausetime` is true and `ai_stand()` immediately calls `th_walk()` again. The Knight may thus execute its first walking state function twice during initialization, illustrating why the direct invocation of a behavior entry point does not necessarily determine which behavior continues after it returns.

## Initiating the First Behavior Sequence

The behavior callbacks connect shared initialization to monster-specific state functions. For a Knight with no movement target, the call to `th_stand()` invokes `knight_stand1()`. Its state declaration selects `$stand1`, establishes `knight_stand2()` as the default continuation and schedules it for `time + 0.1`. Its function body invokes `ai_stand()`, which may alter the scheduled continuation. The engine clears `nextthink` before invoking a scheduled function, so establishing a new think time is essential to continued thinking.

The final statement in `walkmonster_start_go()` adds a random think-time offset of up to half a second to the value of `nextthink` established by the preceding behavior logic. In the uninterrupted standing example, the resulting requested interval before the next state function is approximately 0.1 to 0.6 seconds. The offset changes the scheduled time, not the function stored in `think`, and is not reapplied by initialization on subsequent state-function invocations.

From this point on, the state functions ordinarily maintain the progression of the behavior sequence through the entity thinking mechanism. The initialization functions are no longer needed.

### The Complete Startup Process

The following diagram brings together the monster-specific and shared initialization phases. It shows the startup path through the direct behavior callbacks and subsequent thinking, rather than the internal decisions made by every invoked state function.

```mermaid
flowchart LR
    accTitle: Two-phase startup of a Knight
    accDescr: Two-column flowchart connected by matching numbered continuation markers. During map loading the engine invokes monster_knight, removes the entity in deathmatch or configures it and calls walkmonster_start to schedule initialization. Later the engine invokes walkmonster_start_go, which establishes common properties and selects initial behavior. Path-corner targets call th_walk then th_stand. After the random offset, thinking continues through the function scheduled by behavior logic.

    subgraph P1["Phase 1: Map loading"]
        direction TB

        A["Engine creates map entity<br/>Assigns self"]
        B["monster_knight()"]
        C{"Deathmatch?"}
        D["Remove entity<br/>and return"]
        E["Precache resources<br/>Set model, dimensions, health<br/>Configure solidity and movement<br/>Register behavior callbacks"]
        F["walkmonster_start()<br/>Set think and nextthink<br/>Increment total_monsters"]
        X(("1"))

        A -->|Invoke spawn function| B
        B --> C
        C -->|Yes| D
        C -->|No| E
        E -->|Immediate call| F
        F -.-> X
    end

    subgraph P2["Phase 2: Deferred initialization"]
        direction TB

        Y(("1"))
        G["walkmonster_start_go()<br/>Floor placement and check<br/>Common monster properties"]
        H{"self.target<br/>is set?"}
        I["Resolve target and ideal_yaw<br/>Print diagnostic if missing"]
        J{"movetarget.classname<br/>is path_corner?"}
        K["Set distant pause deadline"]
        L["Call self.th_walk()"]
        M["Call self.th_stand()<br/>May invoke th_walk() again"]
        N["Add random offset<br/>to nextthink"]
        O["Function scheduled<br/>by behavior logic"]

        Y -.->|Engine invokes scheduled function| G
        G --> H
        H -->|Yes| I
        I --> J
        H -->|No| K
        J -->|No| K
        J -->|Yes| L
        L -->|Callback returns| M
        K --> M
        M -->|Callback returns| N
        N -.->|Subsequent thinking| O
    end

    P1 ~~~ P2

    classDef default fill:#edf4f8,stroke:#285b77,color:#20313d,stroke-width:1.3px;
    classDef decision fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef deferred fill:#eaf4f0,stroke:#28665e,color:#20313d,stroke-width:1.3px;
    classDef terminal fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef connector fill:#ffffff,stroke:#285b77,color:#20313d,stroke-width:1.5px;

    style P1 fill:#ffffff,stroke:#b2c0c9,color:#20313d;
    style P2 fill:#ffffff,stroke:#b2c0c9,color:#20313d;

    linkStyle default stroke:#4c606e,stroke-width:1.5px;
    linkStyle 0,4 stroke:#285b77,stroke-width:1.7px;
    linkStyle 17 stroke:transparent,fill:none;

    class C,H,J decision;
    class D terminal;
    class G,O deferred;
    class X,Y connector;
```

*Figure: The complete startup process of a Knight, read from the left column to the right column using the matching numbered connectors. Solid arrows represent control flow and immediate calls; dashed arrows represent deferred execution, including the transition between the two startup phases. Monster-specific code registers behavior callbacks, shared game logic invokes them, and the engine executes scheduled functions. A path-corner target causes the direct calls to walking and then standing; the eventual scheduled function depends on the logic within those callbacks.*


## Activating a Monster

A monster that is standing or walking is already executing game logic and can acquire an enemy through ordinary perception. However, the use callback registered during initialization provides an alternative way to acquire an enemy.

### Activating Entities Through Targets

For example, a map trigger can have `target` set to `guard`, while a Knight has `targetname` set to `guard`. When a player activates that trigger, shared game logic in `SUB_UseTargets()` in `subs.qc` can locate the Knight and invoke its registered use callback, `monster_use()`. During the invocation, `self` refers to the Knight and the global variable `activator` identifies the player responsible for the activation.

The player need not be visible to the Knight for this mechanism to operate.

### The `monster_use()` Function

The complete function is defined near the beginning of `monsters.qc`:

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

The guard clauses reject activation if the monster already has an enemy or has no remaining health (`health <= 0`), or if the activator possesses the invisibility item, has the `FL_NOTARGET` flag or is not a player. In each of these cases, the function returns without changing the monster's enemy or its scheduled function. It does not check range, facing direction or line-of-sight visibility.

If activation is accepted, the function immediately assigns the activator to `enemy`. It then replaces the previously scheduled function with `FoundTarget()` and sets `nextthink` to `time + 0.1`. Thus, acquiring an enemy through the use callback can interrupt a behavior sequence, but the response to that enemy is deferred. The source comment explains the intended reason for delaying the response: if the monster is teleported, its sight sound should be heard from its new position.

```mermaid
flowchart LR
    accTitle: Activation through monster_use
    accDescr: Two-column flowchart connected by matching numbered continuation markers. Five guard conditions reject activation. Otherwise assign the activator to enemy, set nextthink to time plus 0.1 and think to FoundTarget. The engine invokes FoundTarget later if the schedule is not replaced.

    subgraph P["Initial Activation Checks"]
        direction TB

        A["monster_use()"]
        B{"self.enemy<br/>is nonzero?"}
        C{"self.health &lt;= 0?"}
        D{"Activator has<br/>IT_INVISIBILITY?"}
        R1["Return without<br/>changes"]
        X(("1"))

        A --> B
        B -->|Yes| R1
        B -->|No| C
        C -->|Yes| R1
        C -->|No| D
        D -->|Yes| R1
        D -->|No| X
    end

    subgraph Q["Remaining Checks and Activation"]
        direction TB

        Y(("1"))
        E{"Activator has<br/>FL_NOTARGET?"}
        F{"activator.classname<br/>is player?"}
        R2["Return without<br/>changes"]
        G["Assign enemy = activator"]
        H["Set nextthink = time + 0.1<br/>Set think = FoundTarget"]
        I["FoundTarget()"]

        Y --> E
        E -->|Yes| R2
        E -->|No| F
        F -->|No| R2
        F -->|Yes| G
        G --> H
        H -.->|Deferred execution| I
    end

    P ~~~ Q

    classDef default fill:#edf4f8,stroke:#285b77,color:#20313d,stroke-width:1.3px;
    classDef decision fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef deferred fill:#eaf4f0,stroke:#28665e,color:#20313d,stroke-width:1.3px;
    classDef terminal fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef connector fill:#ffffff,stroke:#285b77,color:#20313d,stroke-width:1.5px;

    style P fill:none,stroke:#a5b4bf
    style Q fill:none,stroke:#a5b4bf

    linkStyle default stroke:#4c606e,stroke-width:1.5px;
    linkStyle 14 stroke:transparent,fill:none;

    class B,C,D,E,F decision;
    class R1,R2 terminal;
    class I deferred;
    class X,Y connector;
```

*Figure: Activation through the use callback, read from the left column to the right column using the matching numbered connectors. Solid arrows show control flow through the guard clauses and assignments; the dashed arrow indicates deferred execution. The enemy is assigned immediately, but the response is scheduled for subsequent execution. Both return nodes represent the same outcome: rejected activations leave the existing schedule unchanged.*

When the engine executes `FoundTarget()` in `ai.qc`, that function invokes `HuntTarget()`, which prepares the monster to pursue its enemy and schedules its running behavior entry point. Both functions are examined in [*Waking Up and Hunting*](waking_up_and_hunting.md).

## Summary

A monster is initialized in two phases. Its spawn function configures an existing map entity with monster-specific resources, physical properties, health and behavior callbacks. The shared function `walkmonster_start()` schedules deferred initialization and increments the monster counter. The engine subsequently invokes `walkmonster_start_go()`, which performs floor placement, establishes common monster properties, resolves the movement target and initiates behavior through the registered callbacks.

The invoked state functions establish the continuations that allow the monster to keep thinking. Its use callback provides a separate way to acquire an enemy and schedule a response. The behavior callbacks established during initialization provide the entry points for the standing and walking behaviors.




