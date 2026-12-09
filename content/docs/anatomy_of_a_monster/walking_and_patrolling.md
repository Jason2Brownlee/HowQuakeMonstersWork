---
title: "Walking and Patrolling"
weight: 70
---

# Walking and Patrolling

Some Knights stand in place, while others walk through the environment, visiting destinations specified by the map author.

Patrolling emerges from the cooperation of the Knight's state functions, shared monster AI, engine movement operations, and patrol point entities. We will examine how `ai_walk()` requests movement and how the touch callback `t_movetarget()` advances the monster along its patrol route.

## The Walking Behavior Sequence

The Knight's walking animation consists of fourteen animation frames, declared near the beginning of `knight.qc`:

```c
$frame walk1 walk2 walk3 walk4 walk5 walk6 walk7 walk8 walk9
$frame walk10 walk11 walk12 walk13 walk14
```

Each animation frame has a corresponding state function. Together, these functions form the Knight's walking behavior sequence, defined in `knight.qc`:

```c
void()  knight_walk1    =[  $walk1,     knight_walk2    ] {
if (random() < 0.2)
    sound (self, CHAN_VOICE, "knight/idle.wav", 1,  ATTN_IDLE);
ai_walk(3);};
void()  knight_walk2    =[  $walk2,     knight_walk3    ] {ai_walk(2);};
void()  knight_walk3    =[  $walk3,     knight_walk4    ] {ai_walk(3);};
void()  knight_walk4    =[  $walk4,     knight_walk5    ] {ai_walk(4);};
void()  knight_walk5    =[  $walk5,     knight_walk6    ] {ai_walk(3);};
void()  knight_walk6    =[  $walk6,     knight_walk7    ] {ai_walk(3);};
void()  knight_walk7    =[  $walk7,     knight_walk8    ] {ai_walk(3);};
void()  knight_walk8    =[  $walk8,     knight_walk9    ] {ai_walk(4);};
void()  knight_walk9    =[  $walk9,     knight_walk10   ] {ai_walk(3);};
void()  knight_walk10   =[  $walk10,    knight_walk11   ] {ai_walk(3);};
void()  knight_walk11   =[  $walk11,    knight_walk12   ] {ai_walk(2);};
void()  knight_walk12   =[  $walk12,    knight_walk13   ] {ai_walk(3);};
void()  knight_walk13   =[  $walk13,    knight_walk14   ] {ai_walk(4);};
void()  knight_walk14   =[  $walk14,    knight_walk1    ] {ai_walk(3);};
```

Each state function selects an animation frame, establishes a default continuation, and invokes `ai_walk()` with a requested movement distance. The final state function establishes the first as its default continuation, allowing the sequence to repeat.

The behavior entry point is `knight_walk1()`, registered as the walking behavior callback during initialization in `monster_knight()`:

```c
self.th_walk = knight_walk1;
```

Shared game logic can initiate the Knight's walking behavior by invoking `self.th_walk()`.

![The fourteen animation frames of the Knight's walking animation sequence, $walk1 through $walk14.](/figures/knight/walk_sheet.png)

*Figure: The fourteen animation frames of the Knight's walking animation sequence, `$walk1` through `$walk14`.*

![Figure: Animated preview of the Knight's repeating walking animation sequence.](/figures/knight/walk.gif)

*Figure: Animated preview of the Knight's repeating walking animation sequence.*

## Coordinating Animation and Movement

Unlike `ai_stand()`, `ai_walk()` receives a requested movement distance in game-world units. The distance varies across the walking behavior sequence:

| State Function | Animation Frame | Requested Movement Distance |
|---|---|---:|
| `knight_walk1()` | `$walk1` | 3 |
| `knight_walk2()` | `$walk2` | 2 |
| `knight_walk3()` | `$walk3` | 3 |
| `knight_walk4()` | `$walk4` | 4 |
| `knight_walk5()` | `$walk5` | 3 |
| `knight_walk6()` | `$walk6` | 3 |
| `knight_walk7()` | `$walk7` | 3 |
| `knight_walk8()` | `$walk8` | 4 |
| `knight_walk9()` | `$walk9` | 3 |
| `knight_walk10()` | `$walk10` | 3 |
| `knight_walk11()` | `$walk11` | 2 |
| `knight_walk12()` | `$walk12` | 3 |
| `knight_walk13()` | `$walk13` | 4 |
| `knight_walk14()` | `$walk14` | 3 |
| **Total** | | **43** |

An uninterrupted cycle supplies a total of 43 units of requested movement distance to `ai_walk()`. With the nominal 0.1-second interval between state functions, this amounts to approximately 30.7 units per second if all requests produce the requested horizontal movement.

The requested movement distance does not necessarily correspond to the actual displacement. An obstacle or a turning operation may limit movement, and acquiring an enemy may cause the movement request to be skipped altogether.

### Why Does the Movement Distance Vary?

Frame-specific movement distances provide a way to coordinate physical movement with an animated gait. The apparent movement of the body and feet between poses need not be uniform, and varying the distance can help reduce the appearance of feet sliding across the ground. These distances are explicit values in the state functions, not values calculated from the animation frames by `ai_walk()`.

## Making Sounds While Walking

Before invoking `ai_walk(3)`, `knight_walk1()` tests `random() < 0.2` and may request playback of the precached sound `knight/idle.wav` using the monster's voice channel (`CHAN_VOICE`) and idle attenuation (`ATTN_IDLE`). This is an occasional idle sound associated with the walking behavior, not a separate timer or a footstep mechanism.

## Shared Walking Logic

All fourteen walking state functions invoke the shared monster AI function `ai_walk()`, defined in `ai.qc`:

```c
void(float dist) ai_walk =
{
    local vector        mtemp;

    movedist = dist;

    if (self.classname == "monster_dragon")
    {
        movetogoal (dist);
        return;
    }
    // check for noticing a player
    if (FindTarget ())
        return;

    movetogoal (dist);
};
```

The function is an ordinary function that receives the requested movement distance as `dist`. Its first operation copies this value into `movedist`, declared in `defs.qc`:

```c
float   movedist;
```

This is a shared global variable, not an entity field. We will encounter other uses of `movedist` in subsequent investigations of shared monster AI.

For an entity with classname `monster_dragon`, the function calls `movetogoal(dist)` and returns without attempting to acquire an enemy; we will examine the consequences of this special case in a later monster investigation.

For other monsters, including the Knight, `ai_walk()` first invokes `FindTarget()`. If the function succeeds, `ai_walk()` returns without requesting movement. Otherwise, it calls `movetogoal(dist)` to request movement toward the monster's current movement goal.

```mermaid
flowchart TD
    accTitle: Control flow through ai_walk
    accDescr: The function copies dist to movedist. Dragons request movement and return. Other monsters attempt target acquisition, returning if successful or requesting movement otherwise.
    A["ai_walk(dist)"] --> B["movedist = dist"]
    B --> C{"self.classname<br/>is monster_dragon?"}
    C -->|Yes| D["movetogoal(dist)"]
    D --> R1["Return"]
    C -->|No| E["FindTarget()"]
    E --> T{"Target found?"}
    T -->|Yes| R2["Return"]
    T -->|No| F["movetogoal(dist)"]
    F --> R3["End of function"]

    classDef default fill:#edf4f8,stroke:#285b77,color:#20313d,stroke-width:1.3px;
    classDef decision fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef terminal fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef engine fill:#eaf4f0,stroke:#28665e,color:#20313d,stroke-width:1.3px;
    linkStyle default stroke:#4c606e,stroke-width:1.5px;
    class C,T decision;
    class R1,R2,R3 terminal;
    class D,F engine;
```

*Figure: Complete control flow through `ai_walk()`, including the dragon-specific branch. Solid arrows represent control flow and immediate calls. Teal nodes identify calls to engine built-in functions.*

The order of operations is significant: every walking state function of the Knight provides an opportunity to acquire an enemy before attempting movement.

## Requesting Movement

The `movetogoal()` and `walkmove()` built-in functions are declared in `defs.qc`:

```c
void(float step) movetogoal             = #67;
```

```c
float(float yaw, float dist) walkmove   = #32;  // returns TRUE or FALSE
```

Both request movement of the entity represented by `self`, but their interfaces differ. With `movetogoal()`, the engine determines how to move with respect to the entity's current movement goal (`goalentity`). With `walkmove()`, the caller supplies a yaw angle as well as a requested movement distance.

The `walkmove()` built-in reports movement success to its QuakeC caller, whereas `movetogoal()` has no return value. The `ai_walk()` function does not check whether movement succeeded, so a monster may continue its walking behavior sequence even when obstructed.

We will examine the engine implementation of goal-directed movement, including turning and obstacle handling, in [*Running and Chasing*](running_and_chasing.md). For now, we need to understand how the monster obtains its movement goal.

## Patrol Routes

The destinations along a patrol route are represented by entities placed in the map, not by coordinates stored in `knight.qc`. An ordinary patrol point is an entity with classname `path_corner`.

The relationships between patrol points are specified using two string-valued entity fields declared in `defs.qc`:

```c
.string     target;
.string     targetname;
```

The `targetname` field provides a name by which an entity can be found. The `target` field specifies a name used to identify another entity (or multiple entities in other uses of the targeting mechanism).

### Specifying a Patrol Route

Consider a Knight and three patrol points. The Knight's `target` identifies the first patrol point, which in turn identifies the second, and so on. The following illustrative map entity definitions specify such a route:

```text
{
    "classname" "monster_knight"
    "origin" "0 0 24"
    "target" "patrol_a"
}
{
    "classname" "path_corner"
    "origin" "128 0 24"
    "targetname" "patrol_a"
    "target" "patrol_b"
}
{
    "classname" "path_corner"
    "origin" "128 128 24"
    "targetname" "patrol_b"
    "target" "patrol_c"
}
{
    "classname" "path_corner"
    "origin" "256 128 24"
    "targetname" "patrol_c"
}
```

The relationships between the entities are shown in the following figure.

```mermaid
flowchart TD
    accTitle: Name-based patrol route relationships
    accDescr: The Knight target string matches patrol point A targetname. A targets B, B targets C, and C specifies no target.
    K["monster_knight<br/>target = patrol_a"]
    A["path_corner A<br/>targetname = patrol_a<br/>target = patrol_b"]
    B["path_corner B<br/>targetname = patrol_b<br/>target = patrol_c"]
    C["path_corner C<br/>targetname = patrol_c<br/>No target specified"]
    K -->|Name match| A
    A -->|Name match| B
    B -->|Name match| C

    classDef default fill:#eaf4f0,stroke:#28665e,color:#20313d,stroke-width:1.3px;
    linkStyle default stroke:#28665e,stroke-width:1.5px;
```

*Figure: Name-based relationships between a Knight and three patrol points. Teal arrows represent matches between the `target` and `targetname` strings, not entity references or function calls.*

The route is intended to end at patrol point C. Alternatively, setting C's `target` to `patrol_a` forms a repeating route:

![Overhead view of the Knight and patrol points A, B and C at the illustrative map coordinates, with C linking back to A.](/figures/knight-repeating-patrol-route.svg)

*Figure: A repeating patrol route using the illustrative map coordinates. Setting C’s `target` to `patrol_a` closes the route. Teal arrows identify successive destinations, not exact movement trajectories. All positions are shown in the horizontal plane; the example entities share z = 24.*

The relationships resemble a linked list or directed graph, with links initially represented by strings rather than entity references. No separate route object or list of coordinates is constructed for the monster. The patrol points specify successive destinations, not the exact trajectory the monster must follow between them.

## Movement Targets and Movement Goals

The `target` and `targetname` fields describe relationships using strings. Two additional fields, declared in `defs.qc`, retain entity references:

```c
.entity     movetarget;
```

```c
.entity     goalentity;     // a movetarget or an enemy
```

The four fields serve distinct purposes:

| Entity Field | Type | Purpose |
|---|---|---|
| `targetname` | `string` | Name by which an entity can be found. |
| `target` | `string` | Name used to identify another entity or entities. |
| `movetarget` | `entity` | Current movement target: a destination along the monster's movement route. |
| `goalentity` | `entity` | Current movement goal: the entity toward which the monster is attempting to move. |

As described in [*Creating and Starting a Monster*](creating_and_starting_a_monster.md), `walkmonster_start_go()` can resolve the initial destination and assign it to both `movetarget` and `goalentity`. In our example, both references initially identify patrol point A.

The separation matters when the monster acquires an enemy. The movement goal can change to the enemy while the movement target retains a destination along the patrol route. The two fields allow the monster's current movement objective to change without discarding its place in the route.

## Patrol Point Entities

The spawn function for a `path_corner` entity is defined in `ai.qc`:

```c
void() path_corner =
{
    movetarget_f ();
};
```

It delegates initialization to `movetarget_f()`, also defined in `ai.qc`:

```c
void() movetarget_f =
{
    if (!self.targetname)
        objerror ("monster_movetarget: no targetname");

    self.solid = SOLID_TRIGGER;
    self.touch = t_movetarget;
    setsize (self, '-8 -8 -8', '8 8 8');

};
```

Here, `self` represents the patrol point. The function checks that the entity has a `targetname` and calls `objerror()` if it does not. It then configures three properties:

- `solid = SOLID_TRIGGER`: the patrol point responds to contact without acting as an ordinary solid obstruction.
- `touch = t_movetarget`: the registered touch callback handles contact with another entity.
- `setsize()`: the minimum and maximum extents are eight units on either side of the origin, defining a nominal 16-by-16-by-16-unit bounding box.

No visible model is assigned. Nor does the function assign a think function or schedule a think time. The patrol point is an invisible entity that relies on contact events rather than periodic thinking to detect a monster's arrival.

### Detecting Arrival

The Knight does not need to reach the exact coordinates of a patrol point. The engine function `SV_TouchLinks()` in `world.c` examines the absolute bounding box extents of an entity and nearby triggers. When the relevant bounds overlap, it can invoke the trigger's touch callback.

Consider the Knight's nominal 32-by-32-unit horizontal bounding box approaching the patrol point's nominal 16-by-16-unit horizontal bounding box. The bounds can overlap while the origins are still separated. Contact also requires overlap in the vertical dimension.

The engine slightly expands the absolute bounds of ordinary non-item entities when linking them into the world, so the nominal bounding boxes do not establish the exact boundary at which contact is detected.

![Two equally scaled overhead views showing separated and overlapping nominal Knight and patrol point bounding boxes. The origins remain apart in both examples.](/figures/knight-patrol-point-contact.svg)

*Figure: Nominal horizontal bounding boxes at two illustrative origin separations. The Knight measures 32 by 32 units and the patrol point 16 by 16 units. The shaded overlap shows that the origins need not coincide. Dashed blue outlines mark the nominal trigger bounds; double-ended arrows measure origin separation. Actual contact also requires vertical overlap and uses the engine’s expanded absolute bounds.*

Arrival is recognized through an engine-generated contact event, not through an explicit distance or coordinate test in `ai_walk()`. As a result, an engine movement operation can advance the patrol route.

## Arriving at a Patrol Point

The complete touch callback registered by `movetarget_f()` is defined in `ai.qc`:

```c
void() t_movetarget =
{
local entity    temp;

    if (other.movetarget != self)
        return;

    if (other.enemy)
        return;     // fighting, not following a path

    temp = self;
    self = other;
    other = temp;

    if (self.classname == "monster_ogre")
        sound (self, CHAN_VOICE, "ogre/ogdrag.wav", 1, ATTN_IDLE);// play chainsaw drag sound

//dprint ("t_movetarget\n");
    self.goalentity = self.movetarget = find (world, targetname, other.target);
    self.ideal_yaw = vectoyaw(self.goalentity.origin - self.origin);
    if (!self.movetarget)
    {
        self.pausetime = time + 999999;
        self.th_stand ();
        return;
    }
};
```

The function advances the monster along its patrol route and handles the case where no subsequent destination is found.

### Checking the Contact

The first two conditions determine whether the contact should advance the route. When the engine invokes the callback, `self` represents the patrol point and `other` represents the contacting entity.

The test `other.movetarget != self` causes the function to return unless the patrol point is the contacting entity's current movement target. A Knight can therefore pass through unrelated patrol points without changing its route.

The test `other.enemy` causes the function to return if the contacting entity has an assigned enemy. A monster pursuing or fighting an enemy does not advance its retained patrol route merely by contacting its current movement target.

Neither condition explicitly tests the contacting entity's classname or monster flag. The guards depend on the entity's runtime state rather than its type.

### Changing Entity Context

Once the guards pass, the function exchanges the values of `self` and `other` using `temp`. For a Knight following a patrol route, `self` now represents the Knight and `other` represents the patrol point just reached. This allows the remaining operations to modify the monster's fields and invoke its behavior callbacks using the usual entity context.

The engine function `SV_TouchLinks()` saves the previous values of `self` and `other` before invoking the touch callback and restores them afterward. The exchange in `t_movetarget()` therefore does not need to be reversed explicitly before returning.

### Selecting the Next Movement Target and Desired Direction

The function first handles an Ogre-specific sound request, then looks up the next destination using the current patrol point's `target` field:

```c
self.goalentity = self.movetarget = find (world, targetname, other.target);
```

The `find()` built-in is declared in `defs.qc`:

```c
entity(entity start, .string fld, string match) find = #18;
```

Starting at `world`, the lookup searches subsequent entities for a `targetname` matching `other.target`. It returns the first matching entity, or `world` if no match is found. The result is assigned to both `movetarget` and `goalentity`.

For example, contact with patrol point A in our example resolves its `target` value of `patrol_b` to patrol point B.

![Before and after contact with patrol point A, showing movetarget and goalentity changing from A to B while the Knight target string remains unchanged.](/figures/knight-patrol-reference-update.svg)

*Figure: Contact with patrol point A changes the Knight’s movement target and movement goal to B. Teal arrows represent entity references; the panels show successive field values of the same Knight. The `target` string remains unchanged.*

The Knight's own `target` string remains unchanged. Routes are traversed incrementally: the next destination is resolved when the monster contacts its current movement target, without maintaining a list of remaining destinations or a route index. The callback does not validate the classname of the newly selected entity or check for duplicate target names.

Next, the function calculates the desired yaw:

```c
self.ideal_yaw = vectoyaw(self.goalentity.origin - self.origin);
```

For a successful lookup, subtracting the Knight's origin from the new movement goal's origin produces a vector pointing from the Knight toward its next destination. The `vectoyaw()` built-in converts the horizontal direction of this vector to a yaw angle, which is stored in `ideal_yaw`.

The desired yaw is distinct from the current yaw (`angles_y`). Assigning `ideal_yaw` does not itself turn the monster; subsequent movement operations can use it to change the monster's orientation.

If a subsequent destination is found, the callback returns without invoking the walking behavior callback. The walking behavior sequence can continue using the newly selected movement goal without restarting the walking animation at each patrol point.

## Reaching the End of a Patrol Route

The final branch of `t_movetarget()` handles the absence of a subsequent destination:

```c
if (!self.movetarget)
{
    self.pausetime = time + 999999;
    self.th_stand ();
    return;
}
```

Route termination occurs when the next-target lookup returns `world`, rather than through an explicit test for an absent `target` string.

In this case, both the movement target and movement goal refer to `world`. The function establishes a pause deadline 999,999 seconds beyond the current game time, effectively preventing `ai_stand()` from resuming walking through its ordinary pause-deadline check during gameplay.

It then immediately invokes the standing behavior callback. For the Knight, this executes `knight_stand1()`.

The desired yaw has already been calculated before the termination test. If the lookup returned `world`, that calculation uses the world entity's origin rather than a subsequent patrol point's origin. The assignment does not itself turn the Knight.

### Replacing the Default Continuation

Suppose `knight_walk4()` calls `ai_walk(4)`, which in turn calls `movetogoal(4)`. During the engine movement operation, contact with the final patrol point may invoke `t_movetarget()`.

If the next-target lookup returns `world`, the touch callback immediately invokes the standing behavior callback while the original walking state function is still executing. The state function `knight_stand1()` replaces the walking animation frame and the previously scheduled continuation, `knight_walk5()`, with the standing frame and `knight_stand2()` respectively, assuming no further interruption.

```mermaid
flowchart TD
    accTitle: Patrol contact replaces a scheduled walking continuation
    accDescr: knight_walk4 establishes knight_walk5 as its default continuation and calls ai_walk. During movetogoal, the engine detects contact and invokes t_movetarget. When no next destination is found, the standing callback invokes knight_stand1, replacing the old continuation with knight_stand2 in this example.
    W4["knight_walk4()"]
    W5["knight_walk5()<br/>Superseded continuation"]
    AW["ai_walk(4)"]
    MG["movetogoal(4)"]
    E["Engine detects<br/>trigger contact"]
    TM["t_movetarget()<br/>No next destination found"]
    S1["knight_stand1()"]
    S2["knight_stand2()"]

    W4 -.->|Default continuation| W5
    W4 --> AW
    AW --> MG
    MG --> E
    E -->|Touch callback| TM
    TM -->|"self.th_stand()"| S1
    S1 -.->|New continuation| S2

    classDef default fill:#edf4f8,stroke:#285b77,color:#20313d,stroke-width:1.3px;
    classDef decision fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef terminal fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef engine fill:#eaf4f0,stroke:#28665e,color:#20313d,stroke-width:1.3px;
    linkStyle default stroke:#4c606e,stroke-width:1.5px;
    classDef superseded fill:#f3f5f6,stroke:#8799a5,color:#4c606e,stroke-width:1.3px,stroke-dasharray:4 3;
    class W5 superseded;
    class MG,E engine;
```

*Figure: Contact with the final patrol point can interrupt the walking behavior sequence. Solid arrows represent immediate calls or entry into engine operations; dashed arrows represent scheduled continuations. The gray node identifies the superseded default continuation, which does not execute as the next scheduled function in this example. No enemy is acquired during the transition.*

When execution returns through the engine movement operation and `ai_walk()` to `knight_walk4()`, the old walking continuation is not automatically restored. A contact event during a movement request can therefore change the monster's behavior before the calling state function returns.

## Interrupting a Patrol

Reaching the end of a route is not the only way to interrupt walking. Successful target acquisition causes `ai_walk()` to return before requesting movement. As we will see in [*Waking Up and Hunting*](waking_up_and_hunting.md), the shared function `HuntTarget()` assigns the enemy to `goalentity` without clearing `movetarget`. The monster can pursue its enemy while retaining its current patrol destination.

An invocation of the monster's use callback, a response to damage, or fatal damage can also interrupt the walking behavior. Retaining a movement target does not guarantee that walking will resume after an enemy dies.

## Summary

The Knight's walking behavior sequence coordinates animation with repeated calls to `ai_walk()`, which ordinarily attempts target acquisition before requesting goal-directed movement.

A patrol is implemented through a chain of entities, goal-directed movement, and contact events, not through a separate pathfinding algorithm. The movement goal identifies the current destination, and the patrol point's touch callback selects the next destination or invokes the standing behavior callback when the route terminates. Scheduled thinking and event-driven execution cooperate to produce the patrol.

Both standing and walking depend on `FindTarget()` to acquire an enemy. Its implementation is examined in [*Finding an Enemy*](finding_an_enemy.md).

