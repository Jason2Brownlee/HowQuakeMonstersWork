---
title: "Walking and Patrolling"
weight: 70
---

# Walking and Patrolling

In the previous chapter, we examined how the Knight stands in place, repeatedly advancing through its standing animation sequence while looking for an enemy.

Not all Knights begin by standing still. Some walk through the environment, following corridors, turning corners, and visiting a series of locations specified by the map author.

Walking introduces several new responsibilities. The monster must coordinate its animation with movement through the game world, determine where to go, recognize when it has reached its destination, and select its next destination.

Interestingly, there is no single function responsible for implementing this entire behavior.

Instead, patrolling emerges from the cooperation of the Knight's state functions, shared monster AI, engine movement operations, and additional entities placed in the map.

In this chapter, we will follow these mechanisms from the Knight's walking animation to the completion of a patrol route.

## The Walking Behavior Sequence

The Knight's walking animation consists of fourteen animation frames, declared near the beginning of `knight.qc`:

```c
$frame walk1 walk2 walk3 walk4 walk5 walk6 walk7 walk8 walk9
$frame walk10 walk11 walk12 walk13 walk14
```

These animation frames represent successive poses of the Knight as it walks.

Each animation frame has a corresponding state function. Together, these functions form the Knight's walking behavior sequence.

The complete sequence is defined in `knight.qc`:

```c
void()	knight_walk1	=[	$walk1,		knight_walk2	] {
if (random() < 0.2)
	sound (self, CHAN_VOICE, "knight/idle.wav", 1,  ATTN_IDLE);
ai_walk(3);};
void()	knight_walk2	=[	$walk2,		knight_walk3	] {ai_walk(2);};
void()	knight_walk3	=[	$walk3,		knight_walk4	] {ai_walk(3);};
void()	knight_walk4	=[	$walk4,		knight_walk5	] {ai_walk(4);};
void()	knight_walk5	=[	$walk5,		knight_walk6	] {ai_walk(3);};
void()	knight_walk6	=[	$walk6,		knight_walk7	] {ai_walk(3);};
void()	knight_walk7	=[	$walk7,		knight_walk8	] {ai_walk(3);};
void()	knight_walk8	=[	$walk8,		knight_walk9	] {ai_walk(4);};
void()	knight_walk9	=[	$walk9,		knight_walk10	] {ai_walk(3);};
void()	knight_walk10	=[	$walk10,	knight_walk11	] {ai_walk(3);};
void()	knight_walk11	=[	$walk11,	knight_walk12	] {ai_walk(2);};
void()	knight_walk12	=[	$walk12,	knight_walk13	] {ai_walk(3);};
void()	knight_walk13	=[	$walk13,	knight_walk14	] {ai_walk(4);};
void()	knight_walk14	=[	$walk14,	knight_walk1	] {ai_walk(3);};
```

The organization of the walking behavior sequence is similar to that of the standing behavior sequence.

Each state function selects an animation frame, establishes a default continuation, and executes a small amount of game logic. The final state function establishes the first state function as its default continuation, allowing the sequence to repeat.

The behavior entry point is `knight_walk1()`, which is registered as the walking behavior callback during initialization in `monster_knight()`:

```c
self.th_walk = knight_walk1;
```

Other parts of the game code can therefore initiate the Knight's walking behavior by invoking `self.th_walk()` without knowing the names or organization of its walking state functions.

The principal difference between the standing and walking sequences is the shared monster AI function invoked by each state function.

Whereas the standing state functions invoke `ai_stand()`, the walking state functions invoke `ai_walk()`.

Furthermore, each invocation of `ai_walk()` supplies an argument.

## Coordinating Animation and Movement

Consider the second state function in the walking behavior sequence:

```c
void()	knight_walk2	=[	$walk2,		knight_walk3	] {ai_walk(2);};
```

When invoked, this state function selects the animation frame `$walk2`, establishes `knight_walk3()` as its default continuation, and immediately invokes `ai_walk(2)`.

The argument supplied to `ai_walk()` represents a requested movement distance.

In this case, the Knight requests movement of two game-world units as part of executing this state function.

The requested movement distance varies throughout the walking behavior sequence.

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

Most state functions request three units of movement. Some request two units, while others request four.

An uninterrupted execution of the entire walking behavior sequence therefore supplies a total of 43 units of requested movement distance to `ai_walk()`.

Recall that state functions normally establish their continuations for execution 0.1 seconds later. The fourteen state functions consequently form a nominal walking cycle of 1.4 seconds.

If every movement request results in the requested horizontal displacement, the nominal movement rate is approximately:

{{< katex displayMode=true >}}
\frac{43}{1.4} \approx 30.7
{{< /katex >}}

That is, approximately 30.7 game-world units per second.

This value describes an idealized movement rate rather than a guaranteed walking speed. The timing of execution may vary, and movement requests do not necessarily produce the requested displacement.

For example, the Knight may encounter an obstacle, need to turn toward its destination, or acquire an enemy before requesting movement from the engine.

### Why Does the Movement Distance Vary?

The variation in movement distance is interesting.

The walking animation is composed of individual poses. The apparent movement of the Knight's body and feet between consecutive poses need not be uniform.

One possible reason for varying the requested movement distance is to coordinate movement through the environment with the apparent movement represented by the animation frames.

If the monster moves too far or not far enough relative to its animation, its feet may appear to slide across the ground rather than remain planted during appropriate portions of the walking animation.

The state functions provide a convenient mechanism for coordinating these operations. Each state function selects a particular pose and supplies a movement distance appropriate to that point in the animation sequence.

The movement distances are explicit values in the game code. They are not calculated automatically from the animation frames by `ai_walk()`.

> **🔴 EDITORIAL — EXPERIMENT:** Inspect the original Knight model's fourteen walking animation frames. Compare changes in the apparent positions of the feet with the requested movement distances. Determine whether the variation in movement distance appears to compensate for differences in the animation. The correspondence and its intended purpose have not yet been established.

<!--
FIGURE: Walking animation contact sheet.

Render the fourteen walking animation frames of the Knight from a
consistent side or three-quarter viewing angle.

Arrange the frames in two rows of seven. Annotate each image with:

- Animation frame name.
- Corresponding state function.
- Requested movement distance.

Optionally include an animated GIF in the web edition.
-->

*Figure: The fourteen animation frames of the Knight's walking animation sequence and their associated requested movement distances.*

> **🔴 EDITORIAL — SOURCE:** Obtain the original Knight model asset, verify the correspondence between the named animation frames and the model frames, and establish permission to reproduce the rendered poses.

## Making Sounds While Walking

The first state function in the walking behavior sequence performs an additional operation:

```c
void()	knight_walk1	=[	$walk1,		knight_walk2	] {
if (random() < 0.2)
	sound (self, CHAN_VOICE, "knight/idle.wav", 1,  ATTN_IDLE);
ai_walk(3);};
```

Before invoking `ai_walk()`, the function may play the sound resource `knight/idle.wav`.

The sound resource was precached during initialization in `monster_knight()`.

The expression:

```c
random() < 0.2
```

provides an approximately 20 percent chance of playing the sound each time `knight_walk1()` is invoked.

The sound is played using the monster's voice channel and idle attenuation setting.

Notice that this operation is performed only by the first state function in the walking behavior sequence. The remaining thirteen state functions do not perform the same sound operation.

Consequently, during uninterrupted walking, an opportunity to play the sound occurs nominally once every 1.4 seconds.

This is not a timer that operates independently of the walking behavior. Instead, the repeated execution of the behavior sequence provides the opportunity to play the sound.

Nor is this an explicit implementation of footsteps synchronized with the Knight's feet. It is an occasional sound associated with its walking behavior.

The walking behavior sequence therefore coordinates several activities:

- Selecting animation frames.
- Requesting movement.
- Occasionally playing a sound.
- Executing shared monster AI.

The state functions themselves remain small because most of the work is delegated to other functions.

## Shared Walking Logic

All fourteen walking state functions invoke the same shared monster AI function, `ai_walk()`.

The function is defined in `ai.qc`:

```c
void(float dist) ai_walk =
{
	local vector		mtemp;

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

Unlike the Knight's walking state functions, `ai_walk()` is an ordinary function.

It does not select an animation frame or automatically establish a default continuation. These responsibilities belong to the state function that invokes it.

The parameter `dist` receives the requested movement distance supplied by the calling state function.

The first operation copies this value into `movedist`:

```c
movedist = dist;
```

The variable `movedist` is declared in `defs.qc`:

```c
float	movedist;
```

Notice that this declaration is not preceded by a dot. It defines a shared global variable rather than an entity field.

The variable is used elsewhere in shared monster AI. It does not represent a separate movement distance retained independently by every monster.

We will encounter additional uses of this variable when examining other movement operations.

The function then checks whether the monster has the classname `monster_dragon`. This is a special case that bypasses the following enemy-acquisition operation.

Since we are examining the Knight, this branch does not concern us here.

The next operation is particularly important:

```c
if (FindTarget ())
	return;
```

As in the standing behavior, the monster attempts to acquire an enemy.

If `FindTarget()` succeeds, `ai_walk()` returns immediately.

Otherwise, the function invokes:

```c
movetogoal (dist);
```

This is the operation responsible for requesting movement toward the monster's current movement goal.

The following figure summarizes the control flow through `ai_walk()` for the Knight.

```mermaid
flowchart TD
    A["ai_walk(dist)"]
    B["movedist = dist"]
    C{"FindTarget() succeeds?"}
    D["movetogoal(dist)"]
    E["Return"]

    A --> B
    B --> C
    C -->|Yes| E
    C -->|No| D
    D --> E
```

*Figure: Control flow through ai_walk() for the Knight. The dragon-specific branch is omitted. Arrows represent control flow.*

The order of these operations is significant.

The Knight attempts to acquire an enemy before requesting movement. If an enemy is acquired, the walking movement operation is skipped during that invocation of `ai_walk()`.

Walking is therefore not an activity that prevents the monster from looking for enemies.

Instead, every walking state function provides another opportunity to acquire an enemy.

We will examine the implementation of `FindTarget()` in the next chapter. For now, it is sufficient to understand that its successful execution can interrupt the walking behavior.

## Requesting Movement

The `movetogoal()` function is declared in `defs.qc`:

```c
void(float step) movetogoal				= #67;
```

This is a built-in function.

Unlike `ai_walk()`, its implementation is provided by the engine rather than by ordinary QuakeC source code.

From the perspective of the calling QuakeC function, `movetogoal()` requests movement of the entity represented by `self` toward its current movement goal.

The argument specifies the requested movement distance.

The following figure shows the relationship between the Knight's state function, shared monster AI, and the engine.

```mermaid
flowchart TD
    subgraph QC["QuakeC Game Code"]
        A["knight_walk2()"]
        B["ai_walk(2)"]
        C["movetogoal(2)"]
        D["knight_walk3()"]

        A --> B
        B -->|"No enemy acquired"| C
        A -.->|"Default continuation"| D
    end

    subgraph ENGINE["Engine"]
        E["Movement operations"]
    end

    C --> E
```

*Figure: The immediate function calls responsible for requesting movement and the default continuation established by the Knight's walking state function.*

The state function supplies the requested movement distance but does not determine the detailed movement direction or perform collision detection.

Those responsibilities belong to the engine.

### Goal-Directed and Directional Movement

There is another movement built-in that we encountered during monster initialization: `walkmove()`.

Its declaration in `defs.qc` is:

```c
float(float yaw, float dist) walkmove	= #32;	// returns TRUE or FALSE
```

Although both built-in functions request movement, their interfaces differ.

| Property | `movetogoal()` | `walkmove()` |
|---|---|---|
| Arguments | Requested movement distance | Yaw and requested movement distance |
| Movement direction | Goal-directed | Explicitly supplied |
| QuakeC return type | `void` | `float` |
| Reports movement success to its QuakeC caller | No | Yes |

The `walkmove()` built-in requests movement in a specified horizontal direction.

For example, the shared function `ai_forward()` in `ai.qc` uses `walkmove()` to request movement in the direction the monster is currently facing:

```c
void(float dist) ai_forward =
{
	walkmove (self.angles_y, dist);
};
```

By contrast, the caller of `movetogoal()` does not supply a direction. The engine uses the monster's movement goal and other movement-related runtime state when determining how to proceed.

This distinction will become useful when we examine the Knight's running and attacking behavior sequences.

For now, we will treat these built-in functions as movement interfaces. The engine algorithms responsible for turning, handling obstacles, and selecting movement directions will be examined in the chapter on running and chasing.

There is, however, an important question that we can investigate now.

How does the Knight obtain its movement goal?

## Patrol Routes

A Knight following a patrol route may visit several locations in succession.

For example, a map author may want a Knight to walk along a corridor, turn a corner, and continue toward another room.

These destinations are not encoded in `knight.qc`.

Instead, they are represented by entities placed in the map.

The classname used to identify an ordinary patrol point is `path_corner`.

A patrol point represents a destination along a patrol route. A route can be constructed by arranging relationships between multiple patrol points.

The relationships are specified using two string-valued entity fields declared in `defs.qc`:

```c
.string		target;
.string		targetname;
```

The `targetname` field provides a name by which an entity can be found.

The `target` field specifies a name that can be used to look up another entity, or to identify multiple entities in other uses of the targeting mechanism.

Together, these fields provide a simple mechanism through which entities can refer to one another using names supplied by the map author.

### Specifying a Patrol Route

Consider a Knight and three patrol points.

The Knight's `target` field identifies the first patrol point. The first patrol point's `target` field identifies the second, and the second patrol point's `target` field identifies the third.

The following map entity definitions illustrate such a configuration.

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

This is an illustrative collection of map entity definitions rather than a complete playable map.

The relationships between the entities are shown in the following figure.

```mermaid
flowchart TD
    K["monster_knight<br/>target = patrol_a"]
    A["path_corner A<br/>targetname = patrol_a<br/>target = patrol_b"]
    B["path_corner B<br/>targetname = patrol_b<br/>target = patrol_c"]
    C["path_corner C<br/>targetname = patrol_c<br/>No target specified"]

    K -->|"Name match"| A
    A -->|"Name match"| B
    B -->|"Name match"| C
```

*Figure: Name-based relationships between a Knight and three patrol points. Arrows represent relationships established by the target and targetname fields, not function calls.*

The map author can construct a route that is intended to terminate at a particular destination.

Alternatively, the route can repeat. For example, if the third patrol point has its `target` field set to `patrol_a`, the relationships form a cycle.

```mermaid
flowchart TD
    K["Knight"]
    A["Patrol point A"]
    B["Patrol point B"]
    C["Patrol point C"]

    K -->|"Initial destination"| A
    A --> B
    B --> C
    C --> A
```

*Figure: A repeating patrol route. Arrows identify the next destination in the route.*

No special instruction is required to repeat the route. The relationships between the entities describe the repetition.

Programmers may recognize a similarity to a linked list or a directed graph.

Each patrol point identifies a subsequent destination. However, the relationships are initially represented by strings rather than direct entity references, and there is no separate route object constructed for the monster.

Also, the locations of the patrol points specify destinations rather than an exact trajectory that the monster must follow.

The monster still relies on the engine to move through the environment between these destinations.

<!--
FIGURE: A patrol route viewed from above.

Show a Knight walking through an L-shaped corridor containing three
patrol points. Label the patrol points A, B, and C.

Use arrows to illustrate the intended order of destinations, rather
than claiming to show the exact trajectory produced by the engine.
-->

*Figure: A conceptual top-down view of a patrol route defined using three patrol points.*

> **🔴 EDITORIAL — EXPERIMENT:** Construct a small test map containing a Knight and three patrol points. Capture a top-down view or trace the Knight's actual positions to illustrate how the geometric movement trajectory relates to the destinations specified by the map.

## Movement Targets and Movement Goals

The entity fields `target` and `targetname` describe relationships using strings.

Once the map has been loaded and its entities have been created, these names can be resolved into entity references.

Two additional entity fields are important to the walking behavior.

The first is `movetarget`, declared in `defs.qc`:

```c
.entity 	movetarget;
```

The second is `goalentity`, also declared in `defs.qc`:

```c
.entity 	goalentity;		// a movetarget or an enemy
```

We refer to the entity identified by `movetarget` as the monster's movement target.

The movement target represents a destination along the monster's movement route.

We refer to the entity identified by `goalentity` as the monster's movement goal.

The movement goal represents the entity toward which the monster is currently attempting to move.

Although these two entity fields may refer to the same entity, they serve different purposes.

The four similarly named fields can be summarized as follows:

| Entity Field | Type | Purpose |
|---|---|---|
| `targetname` | `string` | Provides a name by which an entity can be found. |
| `target` | `string` | Provides a name used to identify another entity or entities. |
| `movetarget` | `entity` | Identifies the monster's current movement target. |
| `goalentity` | `entity` | Identifies the monster's current movement goal. |

The first two fields describe named relationships. The latter two fields retain references to entities in the game world.

### Establishing the Initial Movement Target

Recall from the chapter on monster initialization that the following operation occurs in `walkmonster_start_go()` when the monster has a `target`:

```c
self.goalentity = self.movetarget = find(world, targetname, self.target);
```

The `find()` built-in function is declared in `defs.qc`:

```c
entity(entity start, .string fld, string match) find = #18;
```

The function searches for an entity whose specified string-valued field matches a supplied string.

In this example, the search begins at `world` and examines the `targetname` fields of subsequent entities, looking for a match with `self.target`.

For the ordinary Quake engine implementation, a successful lookup returns the first matching entity. If no match is found, it returns `world`.

The result is assigned to both `movetarget` and `goalentity`.

For the example patrol route, both entity fields initially refer to patrol point A.

```mermaid
flowchart TD
    subgraph KNIGHT["Knight Entity"]
        T["target = patrol_a"]
        M["movetarget"]
        G["goalentity"]
    end

    subgraph POINT["Patrol Point A"]
        N["targetname = patrol_a"]
        P["target = patrol_b"]
    end

    T -->|"Name match"| N
    M -->|"Entity reference"| POINT
    G -->|"Entity reference"| POINT
```

*Figure: The initial name-based relationship is resolved into two entity references. The movement target and movement goal refer to the same patrol point.*

Subsequent movement operations can use these references without repeatedly searching for the entity named by the Knight's `target` field.

As discussed during initialization, `walkmonster_start_go()` can invoke the registered walking behavior callback when the initial movement target is a `path_corner`.

There is a subtle detail in the implementation: the final `else` in the target-handling branch has no enclosing braces. Consequently, the call to `self.th_stand()` that follows it is executed even when the preceding call to `self.th_walk()` has been made.

The actual scheduled continuation therefore depends on the execution of these state functions and their calls to shared monster AI. For example, `ai_stand()` may immediately invoke the walking behavior callback again if the pause deadline has passed.

For the remainder of this chapter, we will consider a Knight that has successfully entered its walking behavior and has a valid patrol point as its movement target.

### Why Are There Two Entity References?

During ordinary patrolling, the movement target and movement goal refer to the same entity.

When the monster acquires an enemy, however, its immediate objective changes.

Rather than moving toward a patrol point, the monster may need to move toward its enemy.

The movement goal can therefore be changed without discarding the movement target.

This separation allows the monster's runtime state to retain information about its patrol route while it pursues an enemy.

We will examine how the movement goal changes when an enemy is acquired in the chapter on waking up and hunting.

For now, the important distinction is that the movement target represents a destination along the route, while the movement goal represents the monster's current movement objective.

## Patrol Point Entities

A patrol point is an entity in its own right.

It has its own classname, origin, bounding box, entity fields, and callbacks.

The spawn function for a `path_corner` entity is defined in `ai.qc`:

```c
void() path_corner =
{
	movetarget_f ();
};
```

The function delegates initialization to another ordinary function, `movetarget_f()`, also defined in `ai.qc`:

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

At this point, `self` represents the patrol point rather than the Knight.

The initialization function performs four operations.

First, it checks that the entity has a `targetname`:

```c
if (!self.targetname)
	objerror ("monster_movetarget: no targetname");
```

A patrol point is expected to have a name so that other entities can identify it.

If the name is absent, the function reports an error using the `objerror()` built-in.

Second, the function establishes the entity's solidity:

```c
self.solid = SOLID_TRIGGER;
```

A trigger can respond to contact with another entity without physically obstructing its movement.

Unlike a wall or another solid obstacle, the patrol point is intended to be encountered as the monster moves through the environment.

Third, the function registers a touch callback:

```c
self.touch = t_movetarget;
```

The registered function is responsible for responding to contact with the patrol point.

Finally, the function establishes the entity's bounding box:

```c
setsize (self, '-8 -8 -8', '8 8 8');
```

The minimum and maximum extents establish a nominal bounding box that extends eight units in each direction from the patrol point's origin.

The resulting volume is 16 units wide, 16 units deep, and 16 units high.

No visible model is assigned by these functions. An ordinary patrol point is therefore an invisible entity that defines a location and an associated trigger volume.

### Detecting Arrival

The use of a trigger is an important design detail.

The Knight does not need to move until its origin exactly matches the origin of the patrol point.

Instead, arrival is detected through contact between entities.

The engine function `SV_TouchLinks()` in `world.c` examines the absolute bounding box extents of an entity and nearby triggers. When the relevant bounds overlap, it can invoke the trigger's registered touch callback.

Consider the Knight's bounding box approaching a patrol point's trigger volume.

Contact can occur before the Knight's origin reaches the patrol point's origin because both entities occupy a volume of space.

<!--
FIGURE: Contact between a Knight and a patrol point.

Create a top-down geometric illustration showing:

- The Knight's nominal 32-by-32-unit horizontal bounding box.
- The patrol point's nominal 16-by-16-unit horizontal bounding box.
- The origin of each entity.
- An arrow indicating the Knight's movement direction.
- A shaded region showing overlap between the bounding boxes.

The origins should be visibly separated when the bounding boxes overlap.
-->

> **🔴 EDITORIAL — ADD FIGURE** Contact between a Knight and a patrol point.


*Figure: A Knight overlapping a patrol point's trigger volume before reaching the patrol point's origin. The figure illustrates nominal bounding boxes.*

The engine expands the absolute bounds of ordinary non-item entities slightly when linking them into the world. Consequently, the nominal bounding boxes do not describe the exact boundary at which a touch callback will be invoked.

The important point for this chapter is that reaching a patrol point is recognized through an engine-generated contact event rather than an explicit comparison of the two entity origins inside `ai_walk()`.

This also means that the patrol route can advance as a consequence of an engine movement operation.

We can now examine what happens when the engine reports contact with a patrol point.

## Arriving at a Patrol Point

The touch callback registered by `movetarget_f()` is `t_movetarget()`.

The complete function is defined in `ai.qc`:

```c
void() t_movetarget =
{
local entity	temp;

	if (other.movetarget != self)
		return;

	if (other.enemy)
		return;		// fighting, not following a path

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

This function is responsible for advancing the monster along its patrol route.

Unlike `ai_walk()`, which is invoked by the monster's state functions, `t_movetarget()` is invoked by the engine in response to contact with another entity.

The distinction is important because the entity represented by `self` is initially the patrol point.

Let us examine the function in several parts.

### Checking the Contact

The first two conditions determine whether the contact should advance the route.

```c
if (other.movetarget != self)
	return;

if (other.enemy)
	return;		// fighting, not following a path
```

When the engine invokes the patrol point's touch callback:

- `self` represents the patrol point.
- `other` represents the entity that has contacted the patrol point.

The first condition compares the contacting entity's movement target with the patrol point itself.

If the patrol point is not the contacting entity's current movement target, the function returns immediately.

This prevents unrelated contact from advancing a monster's route.

For example, a Knight may happen to pass through the trigger volume of a patrol point belonging to another route. Such contact does not change its movement target.

The function also returns if the contacting entity has an assigned enemy.

This prevents a monster pursuing or fighting an enemy from advancing its patrol route merely because it happens to encounter its retained movement target.

Notice that neither condition explicitly checks whether the contacting entity is a monster.

There is no check of `FL_MONSTER` or a particular monster classname. Instead, the function checks the entity relationship represented by `movetarget` and the presence of an enemy.

For the remainder of the function, we will assume that a Knight without an assigned enemy has contacted its current movement target.

### Changing Entity Context

The function next exchanges the values of `self` and `other`:

```c
temp = self;
self = other;
other = temp;
```

Initially, `self` represents the patrol point and `other` represents the Knight.

After these assignments, `self` represents the Knight and `other` represents the patrol point.

```mermaid
flowchart TD
    subgraph BEFORE["Before the Exchange"]
        A["self = Patrol Point"]
        B["other = Knight"]
    end

    subgraph AFTER["After the Exchange"]
        C["self = Knight"]
        D["other = Patrol Point"]
    end

    A -->|"Becomes other"| D
    B -->|"Becomes self"| C
```

*Figure: Exchanging the entity references represented by self and other. Arrows represent the transfer of entity references, not function calls.*

No entities are moved through the environment by these assignments.

The function merely changes which entities are represented by the two context-dependent global variables.

Why is this necessary?

The remainder of the function needs to modify the monster's runtime state. Furthermore, it may need to invoke one of the monster's behavior callbacks.

Monster state functions and shared monster AI generally operate on the entity represented by `self`.

By making the Knight the current `self`, the function can use the same conventions followed by the rest of the monster implementation.

The exchange also allows the function to refer to the patrol point using `other`.

Notice that `t_movetarget()` does not exchange the variables again before returning.

This is not necessarily an omission.

The engine function `SV_TouchLinks()` saves the previous values of `self` and `other` before establishing the context for the touch callback. It restores those values after the callback returns.

Consequently, the modified entity context is available to the operations performed within `t_movetarget()`, but the engine restores the previous context when execution returns to the calling movement operation.

### Selecting the Next Movement Target

Following the exchange of entity references, the function contains a special case that plays a sound when the contacting monster is an Ogre.

The operation does not concern the Knight, so we will move on to the next assignment:

```c
self.goalentity = self.movetarget = find (world, targetname, other.target);
```

This operation is similar to the initial lookup performed in `walkmonster_start_go()`.

There is, however, an important difference.

During initialization, the lookup uses the monster's `target` field:

```c
self.target
```

Here, the lookup uses the current patrol point's `target` field:

```c
other.target
```

Recall that `other` now represents the patrol point that the Knight has just reached.

Its `target` field identifies the next destination along the route.

For example, patrol point A in our example has its `target` field set to `patrol_b`.

When the Knight contacts patrol point A, the `find()` built-in searches for an entity whose `targetname` matches `patrol_b`.

The resulting entity reference is assigned to both the movement target and the movement goal.

The Knight is now directed toward patrol point B.

The following figure illustrates this change in runtime state.

```mermaid
flowchart TD
    subgraph BEFORE["Before Contact With A"]
        M1["Knight.movetarget"]
        G1["Knight.goalentity"]
        A1["Patrol Point A"]

        M1 --> A1
        G1 --> A1
    end

    T["t_movetarget()<br/>Resolve A.target"]

    subgraph AFTER["After Contact With A"]
        M2["Knight.movetarget"]
        G2["Knight.goalentity"]
        B2["Patrol Point B"]

        M2 --> B2
        G2 --> B2
    end

    BEFORE -->|"Contact event"| T
    T -->|"Updated entity references"| AFTER
```

*Figure: Contact with a patrol point changes the monster's movement target and movement goal to the next destination. Arrows within each group represent entity references.*

An interesting detail is that the Knight's own `target` field has not changed.

It still contains the name supplied by the map author.

The monster progresses through its route by changing its `movetarget` and `goalentity` references, rather than repeatedly replacing the string stored in its `target` field.

This distinction also matters because the `target` field participates in other game mechanisms, including the activation of map targets when a monster dies.

We will revisit that use of the field in the chapter on dying.

### Establishing the Desired Direction

After selecting the next movement target, the function executes:

```c
self.ideal_yaw = vectoyaw(self.goalentity.origin - self.origin);
```

The subtraction:

```c
self.goalentity.origin - self.origin
```

produces a vector from the Knight's origin to the origin of its new movement goal.

The `vectoyaw()` built-in converts the horizontal direction represented by this vector into a yaw angle.

The result is assigned to `ideal_yaw`.

This entity field represents the monster's desired yaw.

The desired yaw is distinct from the monster's current yaw, represented by `angles_y`.

Assigning a value to `ideal_yaw` does not itself turn the monster. Instead, it establishes information that subsequent movement operations can use.

<!--
FIGURE: Changing direction at a patrol point.

Show a top-down view of a Knight that has just contacted patrol point A.

Show patrol point B in a different direction.

Draw:
- The Knight's current facing direction.
- A vector from the Knight's origin to B.
- The desired yaw associated with this vector.

Label the current yaw and desired yaw separately.
-->
> **🔴 EDITORIAL — ADD FIGURE** Contact between a Knight and a patrol point.

*Figure: Selecting a new movement goal establishes a desired yaw toward the next patrol point. The monster need not already be facing that direction.*

The engine operations responsible for changing the monster's orientation will be examined in the chapter on running and chasing.

### Continuing the Walking Behavior

Suppose the lookup successfully identifies the next patrol point.

The movement target and movement goal have been updated, and the desired yaw has been calculated.

What happens to the Knight's walking behavior sequence?

The function does not invoke `self.th_walk()`.

Nor does it explicitly modify `self.think` or `self.nextthink`.

Instead, execution returns to the engine operation responsible for the contact event.

Under ordinary conditions, the previously scheduled walking continuation remains in place.

For example, if contact occurred during the execution of `knight_walk4()`, the default continuation may still be `knight_walk5()`.

When the next walking state function executes, its movement operation uses the newly selected movement goal.

The Knight therefore does not need to restart its walking animation each time it reaches a patrol point.

This illustrates a useful distinction between changing runtime state and changing behavior.

The monster's destination has changed, but the walking behavior sequence can continue.

In effect, two sequences are progressing independently:

- The sequence of walking state functions.
- The sequence of destinations along the patrol route.

The first progresses primarily through scheduled continuations. The second progresses through engine-generated contact events.

Neither sequence needs to remain synchronized with the other.

## Reaching the End of a Patrol Route

A patrol route need not repeat indefinitely.

The map may specify a final destination after which the Knight is intended to remain standing.

The comments preceding `movetarget_f()` describe an absent `target` field as indicating the end of a route.

The implemented termination condition occurs at the end of `t_movetarget()`:

```c
if (!self.movetarget)
{
	self.pausetime = time + 999999;
	self.th_stand ();
	return;
}
```

This condition follows the lookup of the next destination.

Strictly speaking, the function tests the result of that lookup rather than directly testing whether the patrol point has a `target` string.

If the lookup returns `world`, the values assigned to both `movetarget` and `goalentity` represent the absence of a subsequent destination.

The function then establishes a distant pause deadline:

```c
self.pausetime = time + 999999;
```

The value is expressed relative to the current game time.

It places the pause deadline 999,999 seconds, or approximately 11.6 days of game time, into the future.

Recall the implementation of `ai_stand()`:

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

The ordinary mechanism through which a standing monster resumes walking depends on the current time exceeding its pause deadline.

By establishing such a distant deadline, `t_movetarget()` effectively prevents this mechanism from resuming walking under ordinary gameplay conditions.

The function then immediately invokes the standing behavior callback:

```c
self.th_stand ();
```

For the Knight, this invokes `knight_stand1()`.

The monster has transitioned from its walking behavior to its standing behavior.

### A Subtlety in Route Termination

The intended behavior is straightforward, but there is a detail worth distinguishing from the comments in the source.

The function does not explicitly check whether `other.target` is absent before passing it to `find()`:

```c
self.goalentity = self.movetarget = find (world, targetname, other.target);
```

For a nonempty name that matches no entity, the ordinary engine implementation returns `world`, and the route-termination branch is executed.

An absent target string warrants closer examination.

In the supplied engine source, `PF_Find()` obtains C string pointers from the QuakeC string values. Its checks for null pointers are not equivalent to checks for empty strings.

The comparison is then performed using `strcmp()`.

If an absent QuakeC string is represented by a pointer to an empty string, it may compare equal to the `targetname` of an unnamed entity.

Consequently, we should not assume that an absent `target` necessarily produces a failed lookup in every engine implementation.

The behavior implemented by the final branch of `t_movetarget()` is clear. Whether that branch is reliably reached for an ordinary final patrol point with no `target` requires additional verification.

> **🔴 EDITORIAL — EXPERIMENT:** Test two otherwise identical terminating patrol routes. In the first, omit the final patrol point's `target` field. In the second, supply a nonempty target name that matches no entity. Record the entity returned by `find()` in each case. Verify whether the route-termination branch executes in the original engine and in any modern engine used for testing.

> **🔴 EDITORIAL — SOURCE:** Examine the QuakeC compiler's representation of absent strings and the compiled program's string table. Compare the original engine's `PF_Find()` implementation with historical and modern implementations to establish the exact treatment of absent and empty strings.

For the following discussion, we will assume that the lookup has returned `world` and that the route-termination branch is executed.

### Replacing the Default Continuation

The transition from walking to standing provides an interesting example of how a behavior sequence can be interrupted.

Suppose the Knight is executing `knight_walk4()`:

```c
void()	knight_walk4	=[	$walk4,		knight_walk5	] {ai_walk(4);};
```

The state declaration selects `$walk4` and establishes `knight_walk5()` as its default continuation.

The function then invokes `ai_walk(4)`.

Assuming that no enemy is acquired, `ai_walk()` invokes `movetogoal(4)`.

During this movement operation, the engine may detect contact with the final patrol point and invoke its touch callback, `t_movetarget()`.

If no subsequent movement target is found, the touch callback establishes the distant pause deadline and invokes the Knight's standing behavior callback.

This immediately executes `knight_stand1()`:

```c
void()	knight_stand1	=[	$stand1,	knight_stand2	] {ai_stand();};
```

The state declaration selects the standing animation frame `$stand1` and establishes `knight_stand2()` as its default continuation.

The previously scheduled continuation, `knight_walk5()`, has now been replaced.

Assuming that the subsequent call to `ai_stand()` does not acquire an enemy, the next scheduled state function is `knight_stand2()`.

```mermaid
flowchart TD
    W4["knight_walk4()"]
    W5["knight_walk5()"]
    AW["ai_walk(4)"]
    MG["movetogoal(4)"]
    E["Engine detects trigger contact"]
    TM["t_movetarget()"]
    ST["self.th_stand()"]
    S1["knight_stand1()"]
    S2["knight_stand2()"]

    W4 -.->|"Default continuation, replaced"| W5
    W4 --> AW
    AW --> MG
    MG --> E
    E -->|"Touch callback"| TM
    TM -->|"No next destination"| ST
    ST --> S1
    S1 -.->|"New scheduled continuation"| S2
```

*Figure: Contact with the final patrol point can interrupt the walking behavior sequence. Solid arrows represent immediate calls or entry into engine operations. Dashed arrows represent scheduled continuations. The example assumes that no enemy is acquired during the transition.*

Notice that the Knight does not need to complete its walking behavior sequence before it can begin standing.

Nor does the transition necessarily wait until the next scheduled think time.

The standing state function is invoked immediately through the touch callback, while the original walking state function is still in the process of executing.

Eventually, control returns through the engine movement operation, `ai_walk()`, and the original invocation of `knight_walk4()`.

The previously established walking continuation is not automatically restored.

This follows from the organization of state functions. Their state declarations establish default continuations before executing their function bodies. They do not establish those continuations again when their function bodies finish.

The result is that a nested function call can replace the animation frame and scheduled continuation of the monster before the original state function returns.

This is an important example of the interaction between scheduled execution and event-driven execution in the monster implementation.

> **🔴 EDITORIAL — EXPERIMENT:** Instrument a Knight approaching a terminating patrol point. Record `frame`, `think`, `nextthink`, `movetarget`, `goalentity`, and `pausetime` before entering `movetogoal()`, during `t_movetarget()`, and after `movetogoal()` returns. Verify the replacement of the scheduled walking continuation. Determine whether the engine performs any additional movement operations after the touch callback changes the monster's behavior.

### The Desired Yaw at the End of a Route

There is another small detail in `t_movetarget()`.

The desired yaw is calculated before the function checks whether the next movement target was successfully found:

```c
self.goalentity = self.movetarget = find (world, targetname, other.target);
self.ideal_yaw = vectoyaw(self.goalentity.origin - self.origin);
if (!self.movetarget)
{
	self.pausetime = time + 999999;
	self.th_stand ();
	return;
}
```

When the lookup returns `world`, the desired yaw is calculated using the origin of the world entity rather than the origin of a subsequent patrol point.

This does not necessarily mean that the Knight will visibly turn toward the world origin.

As we saw in the previous chapter, the ordinary standing logic does not perform a turning operation.

The assignment therefore illustrates another distinction between modifying an entity field and producing an observable change in behavior.

The desired yaw has changed, but the monster's current orientation need not change as a consequence.

## Interrupting a Patrol

Reaching the end of a patrol route is only one way in which the walking behavior can be interrupted.

Recall the implementation of `ai_walk()`:

```c
if (FindTarget ())
	return;

movetogoal (dist);
```

Every ordinary walking state function provides an opportunity to acquire an enemy.

When `FindTarget()` successfully acquires an enemy, it invokes the shared enemy-acquisition logic before returning. The movement operation at the end of `ai_walk()` is skipped.

The monster can also be activated through its registered use callback, as described in the chapter on monster initialization.

Similarly, receiving damage may cause the monster to acquire an enemy or execute a pain behavior sequence.

Fatal damage initiates death behavior.

These events can occur without the monster completing its walking behavior sequence or reaching its current patrol point.

The following figure summarizes several possible outcomes during walking.

```mermaid
flowchart TD
    W["Walking"]
    S["Standing"]
    H["Hunting and Running"]
    P["Pain Response"]
    D["Death"]

    W -->|"Next patrol point selected"| W
    W -->|"No subsequent destination"| S
    W -->|"Enemy acquired"| H
    W -->|"Pain response selected"| P
    W -->|"Fatal damage"| D
```

*Figure: A conceptual model of selected high-level behavior transitions that may occur while the Knight is walking. Arrows represent behavior transitions rather than literal function calls. This is not a complete state-transition model.*

An important distinction is that not every interruption of movement is an interruption of the walking behavior.

For example, the Knight may encounter an obstacle that prevents it from progressing toward its movement goal.

The `movetogoal()` built-in has no return value exposed to its QuakeC caller, and `ai_walk()` contains no subsequent operation that checks whether the monster successfully moved.

Consequently, the state functions may continue executing and selecting walking animation frames even when little or no physical movement occurs.

This is another reason to distinguish the walking animation sequence, the walking behavior sequence, and the actual movement of the monster through the environment.

### Retaining the Patrol Route

When a monster acquires an enemy, the shared function `HuntTarget()` assigns the enemy to `goalentity`.

It does not clear `movetarget`.

The monster can therefore retain a reference to a destination along its patrol route while moving toward a different entity.

This is the reason for distinguishing the movement target from the movement goal.

The two fields need not refer to the same entity throughout the lifetime of the monster.

However, retaining the movement target does not by itself guarantee that the monster will successfully resume its patrol after an enemy has been defeated.

That depends on how subsequent behavior changes are implemented and how the movement goal is updated.

We will investigate this question in the chapter on running and chasing.

## A Complete Patrol

We have now examined the individual mechanisms responsible for walking and patrolling.

Let us bring them together using the example of a Knight following three patrol points, A, B, and C.

Assume that the Knight has completed initialization, entered its walking behavior, and successfully established patrol point A as its initial movement target and movement goal.

Also assume that the Knight does not acquire an enemy, receive damage, or experience another event that interrupts its patrol.

The walking state functions repeatedly invoke `ai_walk()` with their associated movement distances.

Each invocation of `ai_walk()` attempts to acquire an enemy and, if unsuccessful, requests movement toward the current movement goal.

Eventually, an engine movement operation results in contact with patrol point A.

The engine invokes the patrol point's touch callback.

The callback confirms that the patrol point is the Knight's current movement target and that the Knight has no enemy.

It exchanges the entity context and looks up the next destination using patrol point A's `target` field.

Both the movement target and movement goal now refer to patrol point B.

The walking behavior sequence continues.

The same mechanism is repeated when the Knight contacts patrol point B, causing patrol point C to become its movement target and movement goal.

Finally, when the Knight contacts patrol point C, assume that the lookup fails to find a subsequent destination.

The touch callback establishes a distant pause deadline and invokes the standing behavior callback.

The Knight stops its walking behavior and begins standing.

The following table summarizes this illustrative execution trace.

| Event | Movement Target | Movement Goal | High-Level Behavior |
|---|---|---|---|
| Walking begins | A | A | Walking |
| Walking sequence repeats | A | A | Walking |
| Contact with A | B | B | Walking |
| Walking sequence repeats | B | B | Walking |
| Contact with B | C | C | Walking |
| Walking sequence repeats | C | C | Walking |
| Contact with C and unsuccessful next lookup | `world` | `world` | Standing |
| Standing sequence repeats | `world` | `world` | Standing |

Notice how little information the Knight's state functions need to know about the patrol route.

They do not need to know how many destinations exist, which destination was previously visited, or whether the route repeats.

They repeatedly execute a small amount of shared monster AI and request movement.

The movement goal supplies the current destination.

The patrol point supplies the name of the next destination.

The engine supplies movement operations and contact events.

Together, these mechanisms implement the patrol.

> **🔴 EDITORIAL — EXPERIMENT:** Replace or supplement this illustrative execution trace with an actual trace obtained from an instrumented test map. Repeat the experiment with a circular arrangement of patrol points and verify that the walking behavior sequence continues without being explicitly restarted at each destination.

## Implementation Observations

Before leaving the patrol mechanism, there are several interesting details worth noting.

### Patrol Routes Are Traversed Incrementally

There is no operation that constructs the entire route in advance.

During initialization, the monster resolves the name of its initial destination into an entity reference.

Subsequent destinations are resolved only when the monster contacts its current movement target.

The monster does not retain an explicit list of remaining destinations or a numerical index into a route.

Instead, the current movement target and the named relationships between entities provide sufficient information to advance the route.

### Patrol Points Do Not Perform Periodic Thinking

The `movetarget_f()` initialization function does not assign a think function or schedule a think time.

An ordinary patrol point does not need to repeatedly inspect the world to determine whether a monster has reached it.

Instead, it relies on the engine to invoke its touch callback when appropriate.

The monster performs scheduled thinking, while the patrol point responds to contact events.

The two entities therefore participate in the same high-level behavior using different execution mechanisms.

### The Implementation Assumes Well-Formed Routes

During walking monster initialization, `walkmonster_start_go()` checks whether the initially selected movement target has the classname `path_corner`.

The subsequent lookups performed by `t_movetarget()` do not perform an equivalent check.

The function accepts the entity returned by `find()` as the monster's next movement target and movement goal.

It also does not verify that only one entity has the requested `targetname`.

In the ordinary engine implementation, the first matching entity is returned.

These details reveal assumptions about how patrol routes are constructed.

The map author is expected to provide relationships that identify suitable destinations. The patrol mechanism does not independently validate the entire route.

### References to Standing and Bowing Patrol Points

The comments preceding `movetarget_f()` mention other possible kinds of movement targets.

For example:

```text
pausetime
The number of seconds to spend standing or bowing for path_stand or path_bow
```

The supplied game code does not contain corresponding `path_stand()` or `path_bow()` spawn functions.

Interestingly, `knight.qc` does contain a collection of state functions named `knight_bow1()` through `knight_bow10()`.

These state functions select animation frames representing kneeling and standing up. They invoke the shared function `ai_turn()` rather than `ai_walk()` or `ai_stand()`.

However, the ordinary patrol mechanism we examined does not select these functions.

The surviving comments and state functions suggest that other kinds of patrol-related behavior may have been considered during development.

Their existence does not establish when such behavior was implemented, whether it ever worked, or whether it appeared in a playable release.

> **🔴 EDITORIAL — HISTORY:** Investigate the development history of `path_stand`, `path_bow`, and the Knight's bowing state functions. Examine surviving development versions, historical QuakeC releases, model assets, and map-authoring documentation. Determine whether these references describe abandoned features, partially implemented behavior, or functionality present in an earlier version.

## Summary

In this chapter, we examined how the Knight walks and follows a patrol route.

The walking behavior sequence consists of fourteen state functions. Each state function selects an animation frame, establishes a default continuation, and invokes shared monster AI with a requested movement distance.

The shared function `ai_walk()` attempts to acquire an enemy before invoking the `movetogoal()` built-in to request movement.

Patrol routes are specified through relationships between entities placed in the map. The `target` and `targetname` fields describe these relationships using strings.

The monster's `movetarget` and `goalentity` fields retain references to its current movement target and movement goal.

Patrol points are implemented as `path_corner` entities. They are configured as triggers and register a touch callback that responds to contact with other entities.

When a monster contacts its current movement target, the callback can resolve the next destination and update the monster's runtime state without restarting its walking behavior sequence.

When no subsequent destination is found, the callback can invoke the standing behavior callback, replacing the scheduled walking continuation.

The important observation is that patrolling is not implemented by a single function or a dedicated patrol data structure.

Instead, the behavior emerges from the cooperation of several mechanisms:

- Monster-specific state functions.
- Shared monster AI.
- Engine movement operations.
- Map-defined entity relationships.
- Engine-generated contact events.
- Changes to the monster's runtime state.

The walking behavior sequence progresses through scheduled continuations, while the patrol route progresses through contact events.

These two mechanisms cooperate to produce the recognizable behavior of a Knight patrolling the environment.

Throughout both the standing and walking behavior sequences, we have encountered the same call to `FindTarget()`.

In the next chapter, we will examine this function and investigate how a monster becomes aware of an enemy.
