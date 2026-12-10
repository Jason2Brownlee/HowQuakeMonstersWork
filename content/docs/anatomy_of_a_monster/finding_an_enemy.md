---
title: "Finding an Enemy"
weight: 90
---

# Finding an Enemy

A Knight may notice a player approaching from the front, passing behind it, or attacking nearby. It may also acquire a player that it cannot directly see. What determines whether an enemy is acquired?

The shared monster AI function `FindTarget()` combines candidate selection, range, line-of-sight visibility, viewing direction, and recent hostility. We will examine these mechanisms to understand how Quake's monsters acquire enemies.

## Looking for an Enemy

Both `ai_stand()` and `ai_walk()` in `ai.qc` call `FindTarget()` during the Knight's existing standing and walking behavior sequences. Detection is an immediate function call, not a separately scheduled perception function. If `FindTarget()` returns `TRUE`, the caller returns without continuing its usual standing or walking logic.

## The `FindTarget()` Function

The complete implementation of `FindTarget()` in `ai.qc` is shown below. Throughout the function, `self` represents the detecting monster. The local variable `client` identifies the *candidate entity*, which may be a player or another monster. The variable `r` stores a range category. The candidate entity and the enemy ultimately assigned to `self.enemy` need not be the same.

The function selects at most one candidate per invocation, rejects candidates that fail its tests, and resolves a successful candidate to a player before calling `FoundTarget()`. We will follow these operations in source order.

```c
float() FindTarget =
{
    local entity client;
    local float  r;

// if the first spawnflag bit is set, the monster will only wake up on
// really seeing the player, not another monster getting angry

// spawnflags & 3 is a big hack, because zombie crucified used the first
// spawn flag prior to the ambush flag, and I forgot about it, so the second
// spawn flag works as well
    if (sight_entity_time >= time - 0.1 && !(self.spawnflags & 3) )
    {
        client = sight_entity;
        if (client.enemy == self.enemy)
            return;
    }
    else
    {
        client = checkclient ();
        if (!client)
            return FALSE;    // current check entity isn't in PVS
    }

    if (client == self.enemy)
        return FALSE;

    if (client.flags & FL_NOTARGET)
        return FALSE;
    if (client.items & IT_INVISIBILITY)
        return FALSE;

    r = range (client);
    if (r == RANGE_FAR)
        return FALSE;

    if (!visible (client))
        return FALSE;

    if (r == RANGE_NEAR)
    {
        if (client.show_hostile < time && !infront (client))
            return FALSE;
    }
    else if (r == RANGE_MID)
    {
        if ( /* client.show_hostile < time || */ !infront (client))
            return FALSE;
    }

//
// got one
//
    self.enemy = client;
    if (self.enemy.classname != "player")
    {
        self.enemy = self.enemy.enemy;
        if (self.enemy.classname != "player")
        {
            self.enemy = world;
            return FALSE;
        }
    }

    FoundTarget ();

    return TRUE;
};
```

```mermaid
flowchart TD
    accTitle: FindTarget candidate selection
    accDescr: Select either the recent sight entity when both low spawn flag bits are clear, or a player via checkclient. A rejected selection does not fall back to the other branch. The sight-entity equality test returns zero through a bare return.
    A["FindTarget()"] --> B{"Recent sight entity and<br/>both low spawnflag bits clear?"}
    B -->|Yes| C["client = sight_entity"]
    C --> D{"client.enemy ==<br/>self.enemy?"}
    D -->|Yes| E(["Return FALSE (bare return)"])
    B -->|No| F["client = checkclient()"]
    F --> G{"client is nonzero?"}
    G -->|No| R(["Return FALSE"])
    D -->|No| H(["Continue to<br/>candidate evaluation"])
    G -->|Yes| H

    classDef default fill:#edf4f8,stroke:#285b77,color:#20313d,stroke-width:1.3px;
    classDef decision fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef terminal fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef engine fill:#eaf4f0,stroke:#28665e,color:#20313d,stroke-width:1.3px;
    linkStyle default stroke:#4c606e,stroke-width:1.5px;
    class B,D,G decision;
    class E,R,H terminal;
    class F engine;
```

*Figure: Candidate selection. Neither branch falls back to the other if its candidate is rejected.*

## Selecting a Candidate Entity

The first decision in `FindTarget()` is whether to use the shared sight entity or obtain a player candidate from the `checkclient()` built-in function:

```c
if (sight_entity_time >= time - 0.1 && !(self.spawnflags & 3) )
{
    client = sight_entity;
    if (client.enemy == self.enemy)
        return;
}
else
{
    client = checkclient ();
    if (!client)
        return FALSE;    // current check entity isn't in PVS
}
```

### The Shared Sight Entity

The global variables `sight_entity` and `sight_entity_time` in `ai.qc` together form the *shared sight signal*. There is one shared sight entity and timestamp, not one per monster. When `FoundTarget()` processes the acquisition of a player as an enemy, it establishes the acquiring monster as the sight entity and records the current game time. We will examine publication and propagation of this signal in [*Waking Up and Hunting*](waking_up_and_hunting.md).

The condition `sight_entity_time >= time - 0.1` makes the sight entity eligible for approximately one tenth of a second after its assignment, provided both of the lowest spawn flag bits are clear. This is a game-time comparison, not an explicit engine-frame test.

If `client.enemy == self.enemy`, the function terminates with a bare `return` rather than an explicit `return FALSE`. The two selection paths are mutually exclusive: if the sight entity is selected and rejected at this or any later test, `FindTarget()` does not fall back to `checkclient()` during the current invocation.

The original QCC compiler emits an `OP_RETURN` instruction with its source operand set to zero for a bare `return;`. In the normal compiled program, global slot zero (`OFS_NULL`) contains zero. The engine copies that value into the return storage. For this float-valued function, the bare return therefore yields zero, equivalent to `FALSE`. This also explains the visibility guard in `CheckAnyAttack()`.

### Ambush Monsters

The Knight's map editor declaration in `knight.qc` identifies an `Ambush` spawn flag. The executable test in `FindTarget()`, however, uses `self.spawnflags & 3`, where the decimal value 3 has the binary representation `11`. It tests both of the lowest two bits, not just a single bit suggested by the map editor label.

| Lowest two bits | Shared sight entity eligible? |
| --- | --- |
| `00` | Yes, subject to the time test |
| `01` | No |
| `10` | No |
| `11` | No |

If either bit is set, the function bypasses the shared sight entity and calls `checkclient()`. This does not disable enemy acquisition or impose an additional forward-direction test. An ambush-configured Knight may still detect a nearby player behind itself under the ordinary detection rules.

### Selecting a Player

When the shared sight entity is not eligible, `FindTarget()` invokes `checkclient()`, declared as a built-in function in `defs.qc`:

```c
entity() checkclient                = #17;    // returns a client to look for
```

If the engine returns `world`, which is false in the entity-reference test `!client`, `FindTarget()` returns `FALSE`. Otherwise, the returned player becomes the candidate. This establishes potential visibility, not line-of-sight visibility.

## Inside `checkclient()`

The engine implementation of `checkclient()` is `PF_checkclient()` in `pr_cmds.c`. It works with `PF_newcheckclient()` to select a shared player candidate and perform a coarse visibility test.

### Sharing the Player Candidate

The engine does not search through the players separately for every monster. The beginning of `PF_checkclient()` after its local declarations shows when the shared candidate is refreshed:

```c
if (sv.time - sv.lastchecktime >= 0.1)
{
    sv.lastcheck = PF_newcheckclient (sv.lastcheck);
    sv.lastchecktime = sv.time;
}
```

When at least 0.1 seconds have elapsed since the previous selection, the engine calls `PF_newcheckclient()` and records the current server time. Otherwise, it retains the existing candidate. The refresh occurs on a call to `checkclient()`, not through an independent timer.

`PF_newcheckclient()` advances through the client entity slots in order, wrapping around after the last. It normally skips free slots, entities with nonpositive health, and entities with `FL_NOTARGET` set. If the search returns to the original slot, it stops before applying those checks to that slot. `PF_checkclient()` subsequently rejects a free or nonliving candidate, while `FindTarget()` separately checks `FL_NOTARGET`.

In a single-player game there is only one player to consider. In multiplayer, successive selections can supply different players. Several monsters may evaluate the same candidate between refreshes, so a monster does not necessarily consider the closest player or evaluate every player before acquiring an enemy.

```mermaid
flowchart TD
    accTitle: Shared player candidate selection
    accDescr: Client slots supply a shared candidate and cached player PVS, reused for individual monster leaf tests. Arrows represent candidate data flow, not calls.
    A["Client entity slots"] --> B["PF_newcheckclient()<br/>Select player slot and cache PVS"]
    B --> C["Shared candidate index<br/>Cached player PVS"]
    C --> D["Knight A<br/>Test own leaf"]
    C --> E["Knight B<br/>Test own leaf"]
    C --> F["Knight C<br/>Test own leaf"]

    classDef default fill:#eaf4f0,stroke:#28665e,color:#20313d,stroke-width:1.3px;
    classDef shared fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    class A,C shared;
    linkStyle default stroke:#4c606e,stroke-width:1.5px;
```

*Figure: Conceptual data flow in shared player candidate selection. Arrows indicate the flow of candidate information, not immediate function calls or scheduled continuations.*

### Potential Visibility

Quake represents the spatial structure of a map using a binary space partitioning (BSP) tree. Its terminal regions are called leaves. A map contains precomputed information identifying the leaves that may be visible from a particular leaf. This is the potentially visible set, or PVS.

When `PF_newcheckclient()` selects a player, it calculates the player's viewing position (`origin + view_ofs`), locates its leaf using `Mod_PointInLeaf()`, and obtains that leaf's PVS using `Mod_LeafPVS()`. The engine caches this information along with the shared player candidate.

On each call to `PF_checkclient()`, the engine identifies the leaf containing the detecting monster's viewing position. If that leaf is not in the cached PVS, or its index is invalid, the function returns `world`. Otherwise, it returns the selected player, provided the free-slot and health checks passed.

Notice the direction of the test: the engine looks up the monster's current leaf in the cached PVS of the player's leaf at the time of selection. The player's PVS is not refreshed on every call, even if the player has moved.

![A player and two Knights in conceptual BSP leaves, one inside the cached PVS and one outside it.](/figures/pvs.svg)

*Figure: Potential visibility is a coarse rejection test. Teal shading identifies the cached PVS of the selected player's leaf. Knight A passes the PVS test, but a closed door can obstruct its actual line of sight (red line). Knight B is outside the cached PVS. The regions are illustrative, not a literal BSP decomposition of a map.*

A successful PVS test does not establish actual line-of-sight visibility or account for a closed door between the entities. Nor does it test either entity's orientation. Those questions are left to later tests in the game code.

```mermaid
flowchart LR
    accTitle: FindTarget candidate evaluation
    accDescr: Two-column flowchart connected by matching numbered continuation markers. The candidate must pass the enemy, notarget, invisibility, range, and visibility checks. Melee needs no directional test. Near evaluates both the hostility deadline and infront, rejecting the candidate only if the deadline has expired and the candidate is outside the forward cone. Mid requires infront. Far has already been rejected.

    subgraph P["Candidate Eligibility and Visibility"]
        direction TB

        A(["From candidate selection"])
        B{"client == self.enemy?"}
        C{"client.flags & FL_NOTARGET?"}
        D{"client.items & IT_INVISIBILITY?"}
        E["r = range(client)"]
        F{"r == RANGE_FAR?"}
        G{"visible(client)?"}
        R1(["Return FALSE"])
        X(("1"))

        A --> B
        B -->|Yes| R1
        B -->|No| C
        C -->|Yes| R1
        C -->|No| D
        D -->|Yes| R1
        D -->|No| E
        E --> F
        F -->|Yes| R1
        F -->|No| G
        G -->|No| R1
        G -->|Yes| X
    end

    subgraph Q["Range-Dependent Evaluation"]
        direction TB

        Y(("1"))
        H{"Range category?"}
        I{"client.show_hostile &lt; time<br/>and !infront(client)?"}
        J{"infront(client)?"}
        R2(["Return FALSE"])
        N(["Continue to<br/>enemy resolution"])

        Y --> H
        H -->|Melee| N
        H -->|Near| I
        I -->|Yes| R2
        I -->|No| N
        H -->|Mid| J
        J -->|No| R2
        J -->|Yes| N
    end

    P ~~~ Q

    classDef default fill:#edf4f8,stroke:#285b77,color:#20313d,stroke-width:1.3px;
    classDef decision fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef terminal fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef engine fill:#eaf4f0,stroke:#28665e,color:#20313d,stroke-width:1.3px;
    classDef connector fill:#ffffff,stroke:#285b77,color:#20313d,stroke-width:1.5px;

    style P fill:none,stroke:#a5b4bf
    style Q fill:none,stroke:#a5b4bf

    linkStyle default stroke:#4c606e,stroke-width:1.5px;
    linkStyle 20 stroke:transparent,fill:none;

    class B,C,D,F,G,H,I,J decision;
    class A,R1,R2,N terminal;
    class X,Y connector;
```

*Figure: Candidate evaluation, read from the left column to the right column using the matching numbered connectors. The left column establishes candidate eligibility and visibility; the right column applies range-dependent tests. At near range, both the hostility deadline and the direction test are evaluated. The candidate is rejected only if the deadline has expired and the direction test fails. The far range is rejected before visibility is tested. Both return nodes represent the same outcome: `FindTarget()` returns `FALSE`.*

## Rejecting Unsuitable Candidates

Before performing spatial tests, `FindTarget()` rejects candidates under three conditions:

| Guard clause | Reason for rejection |
| --- | --- |
| `client == self.enemy` | The candidate is already the monster's enemy. This is distinct from comparing `client.enemy` with `self.enemy` during sight entity selection. |
| `client.flags & FL_NOTARGET` | The candidate has the notarget flag, associated with the notarget cheat. This is an acquisition rule, not a rule for abandoning an existing enemy. |
| `client.items & IT_INVISIBILITY` | The candidate has the invisibility item bit, associated with the player's Ring of Shadows. The test does not examine rendering properties. |

Each guard explicitly returns `FALSE`. All three examine the candidate entity itself, not the player that another monster may be pursuing.

## Determining Range

The first geometric operation in `FindTarget()` is a call to `range()`:

```c
r = range (client);
if (r == RANGE_FAR)
    return FALSE;
```

The function `range()` is an ordinary QuakeC function defined earlier in `ai.qc`. Its complete implementation is:

```c
float(entity targ) range =
{
    local vector spot1, spot2;
    local float  r;
    spot1 = self.origin + self.view_ofs;
    spot2 = targ.origin + targ.view_ofs;

    r = vlen (spot1 - spot2);
    if (r < 120)
        return RANGE_MELEE;
    if (r < 500)
        return RANGE_NEAR;
    if (r < 1000)
        return RANGE_MID;
    return RANGE_FAR;
};
```

It calculates the distance between two positions in the game world and converts that distance into a discrete range category. The parameter `targ` represents the entity whose range is being determined relative to `self`.

### Viewing Positions

The two positions used by the function are not simply the origins of the entities. Each position is calculated by adding the entity's view offset to its origin.

Recall from [*Creating and Starting a Monster*](creating_and_starting_a_monster.md) that `walkmonster_start_go()` assigns the Knight the view offset `'0 0 25'`. A player initialized by `PutClientInServer()` in `client.qc` receives the view offset `'0 0 22'`. These values establish positions above the respective origins of the entities.

We will call the sum of an origin and a view offset the *viewing position*. It is a point in the game world used in spatial computations. It need not coincide precisely with the location of the eyes depicted in the entity's model.

![Side view of origins, view offsets, viewing positions and the two different displacement vectors.](/figures/viewing-positions.svg)

*Figure: Range and visibility use viewing positions (hollow circles), while the direction test uses entity origins (filled circles). Teal arrows represent view offsets; the blue and gray arrows show the respective displacements from the Knight to the player. Range uses the length of the viewing-position displacement, irrespective of its sign. Entity dimensions and relative positions are schematic.*

### Calculating Distance

Subtracting the two viewing positions produces a displacement vector. The `vlen()` built-in function calculates the Euclidean length of this vector. If the difference between two positions has components `dx`, `dy` and `dz`, the distance is the square root of the sum of their squares.

For example, a displacement vector of `'300 400 0'` has length 500. Vertical separation also contributes to the length: the calculation is three-dimensional rather than restricted to the horizontal plane on which the Knight ordinarily walks.

This is straight-line distance between points, not distance between the surfaces of bounding boxes or the length of a route through the map. A wall between two entities does not change the result of `range()`.

### Range Categories

The result of `vlen()` is classified using three thresholds. The range constants returned by the function are defined in `defs.qc`:

| Range category | Constant value | Distance in game-world units |
| --- | ---: | --- |
| `RANGE_MELEE` | 0 | Less than 120 |
| `RANGE_NEAR` | 1 | 120 to less than 500 |
| `RANGE_MID` | 2 | 500 to less than 1,000 |
| `RANGE_FAR` | 3 | 1,000 or greater |

The comparisons use strictly less-than operators. At exactly 120 units, the result is `RANGE_NEAR`. At exactly 500 units, it is `RANGE_MID`. At exactly 1,000 units, it is `RANGE_FAR`.

![Four range bands around a Knight, with boundaries at 120, 500 and 1,000 units.](/figures/range-bands.svg)

*Figure: A horizontal cross-section through the range bands centered on the Knight's viewing position. Threshold radii are drawn proportionally. In three dimensions the boundaries are spherical. The inequalities identify the category at each boundary; the far category extends beyond the drawing.*

These categories are used by shared monster AI to express rules that differ according to distance. The name `RANGE_MELEE` should not be taken as a guarantee that an attack can reach an enemy. We will examine actual attack reach in [*Swinging a Sword*](swinging_a_sword.md).

Returning to `FindTarget()`, we see that a candidate in `RANGE_FAR` is immediately rejected. This establishes a maximum candidate detection distance of less than 1,000 units, subject to the remaining tests. It does not establish a maximum distance at which a monster can pursue an existing enemy, or even the maximum distance to a player acquired indirectly through another monster.

## Determining Visibility

After rejecting candidates in `RANGE_FAR`, `FindTarget()` calls `visible()` and returns `FALSE` if the result is false. The complete implementation in `ai.qc` is:

```c
float (entity targ) visible =
{
    local vector spot1, spot2;

    spot1 = self.origin + self.view_ofs;
    spot2 = targ.origin + targ.view_ofs;
    traceline (spot1, spot2, TRUE, self);    // see through other monsters

    if (trace_inopen && trace_inwater)
        return FALSE;            // sight line crossed contents

    if (trace_fraction == 1)
        return TRUE;
    return FALSE;
};
```

### Performing a Line Trace

Like `range()`, `visible()` uses the viewing positions of the two entities. Instead of calculating their distance, it performs a collision-related query using the `traceline()` built-in function declared in `defs.qc`:

```c
void(vector v1, vector v2, float nomonsters, entity forent) traceline = #16;
```

The first two arguments specify the endpoints of a line segment. The engine implementation, `PF_traceline()` in `pr_cmds.c`, calls `SV_Move()` with zero minimum and maximum extents, effectively moving a point along the segment rather than sweeping a bounding box. The third argument selects the collision mode and the fourth excludes an entity from entity clipping, in this case `self`.

The built-in returns `void` and writes its results to shared QuakeC globals. Three are examined by `visible()`:

| Global | Meaning |
| --- | --- |
| `trace_fraction` | Fraction of the requested trace completed before obstruction |
| `trace_inopen` | Whether the reported trace encountered empty contents |
| `trace_inwater` | Whether the reported trace encountered non-solid contents other than empty contents |

For an ordinary trace between valid positions, a fraction of 1 means that the trace completed the requested segment without being stopped. `visible()` requires this result and rejects traces reporting both contents flags.

### Collision Mode and Contents

The third argument is `TRUE`, corresponding to `MOVE_NOMONSTERS` in the engine. Despite the comment about seeing through other monsters, the rule is broader: `SV_ClipToLinks()` in `world.c` skips entities whose solidity is not `SOLID_BSP` in this mode. Ordinary solid monsters do not obstruct the trace, but world geometry and applicable solid BSP entities, such as closed solid brush-model doors, still can.

The contents test is independent of the trace fraction. In `SV_RecursiveHullCheck()` in `world.c`, empty contents set `inopen`, and other non-solid contents set `inwater`. Despite its name, the latter is not restricted to ordinary water.

A trace reporting both flags is rejected even if its fraction is 1. For example, a clear line from open space into water can fail the visibility test, whereas a line entirely within water need not fail it. The function examines the contents encountered by the trace, not simply the contents at its endpoints. A line that enters and leaves a liquid volume can also report both flags.

![Four visibility cases: clear line, solid obstruction, intervening monster, and a line crossing from open space into liquid.](/figures/visibility-tests.svg)

*Figure: Illustrative results of the line-of-sight visibility test under ordinary map and entity conditions. Hollow circles represent viewing positions, blue arrows completed traces, and the red line a trace stopped by solid geometry; the dotted remainder is the uncompleted segment. An intervening ordinary monster is ignored by the visibility trace mode. A trace with both contents flags set is rejected even when no solid obstruction stops it.*

`visible()` does not examine the monster's orientation, so a candidate behind the Knight can be visible in this technical sense. Line-of-sight visibility also does not necessarily imply an unobstructed attack path, a distinction we will examine in [*Deciding to Attack*](deciding_to_attack.md).

## Determining Viewing Direction

The shared monster AI function `infront()` evaluates the direction of another entity relative to the current orientation of the monster:

```c
float(entity targ) infront =
{
    local vector vec;
    local float  dot;

    makevectors (self.angles);
    vec = normalize (targ.origin - self.origin);
    dot = vec * v_forward;

    if ( dot > 0.3)
    {
        return TRUE;
    }
    return FALSE;
};
```

This function performs no line trace. It compares two directions using vectors.

### The Forward Vector

The call to `makevectors()` supplies the monster's current orientation, represented by `self.angles`. The built-in function converts those angles into three directional vectors stored in the shared globals `v_forward`, `v_right` and `v_up`.

Only `v_forward` is used here. It is a unit vector representing the forward direction associated with the monster's current orientation. This is different from the desired yaw, `self.ideal_yaw`, which specifies a direction toward which the monster may subsequently turn.

The expression `targ.origin - self.origin` produces a displacement vector from the monster's origin to the candidate's origin. The `normalize()` built-in function converts a nonzero displacement vector into a unit vector pointing in the same direction. Normalization removes the distance component of the comparison: the vector now describes direction alone, whether the candidate is near or far. In the engine source, normalizing the zero vector instead returns the zero vector.

Notice that `infront()` uses the origins of the entities rather than their viewing positions. Although `range()`, `visible()` and `infront()` are all spatial tests, their geometric inputs are not identical.

### The Dot Product

The expression `vec * v_forward` multiplies two vectors in QuakeC. The result is their dot product, a scalar measure of directional alignment.

For two unit vectors, the dot product is the cosine of the angle between them. When the directions are the same, the result is 1. When they are perpendicular, it is 0. When they point in opposite directions, it is -1.

| Angle from forward | Dot product (approximately) |
| ---: | ---: |
| 0° | 1.000 |
| 45° | 0.707 |
| 72.54° | 0.300 |
| 90° | 0.000 |
| 180° | -1.000 |

The test `dot > 0.3` therefore succeeds when the angle is smaller than the inverse cosine of 0.3, approximately 72.54 degrees. The full opening angle is approximately 145.08 degrees. Because the comparison is strict, the mathematical boundary is not included; computed values near it are subject to floating-point precision.

In three dimensions, the accepted directions form a forward cone. The cone is determined by the full orientation and the three-dimensional displacement vector, not solely by horizontal yaw. When the entities are at the same height and the Knight is upright, we can illustrate the calculation in a top-down view (panel A of the figure in the next section).

However, this is not the monster's complete field of view. As we will now see, `FindTarget()` requires the forward direction test only in certain circumstances.

## Range, Direction and Hostility

The following portion of `FindTarget()` combines the geometric tests with a time-dependent condition:

```c
if (r == RANGE_NEAR)
{
    if (client.show_hostile < time && !infront (client))
        return FALSE;
}
else if (r == RANGE_MID)
{
    if ( /* client.show_hostile < time || */ !infront (client))
        return FALSE;
}
```

At this point, the candidate has passed the eligibility, range and visibility checks. Whether it must also pass `infront()` depends on its range category and hostility deadline.

The original QuakeC compiler does not implement short-circuit evaluation. At near range, `infront()` executes even if the hostility deadline is current and its result cannot affect the decision. This also means that the call to `makevectors()` within `infront()` replaces the shared direction vectors regardless of the hostility deadline.

### The Hostility Deadline

The candidate's `show_hostile` entity field is an absolute game-time value, which we call the *hostility deadline*. In `weapons.qc`, the player attack function `W_Attack()` establishes this deadline after checking that the player can use the weapon:

```c
self.show_hostile = time + 1;    // wake monsters up
```

Here, `self` represents the player. The assignment establishes a deadline one second in the future. In `FindTarget()`, the deadline is expired when `client.show_hostile < time`; equality is sufficient for the deadline to remain current. The player does not need to be attacking at the moment of detection.

### Combining the Rules

The table shows the remaining direction and hostility rules, assuming the candidate has been selected and passed the eligibility and visibility checks. The far-range rejection is included for completeness, although it occurs before visibility is tested.

| Range category | In front, deadline expired | In front, deadline current | Outside cone, deadline expired | Outside cone, deadline current |
| --- | --- | --- | --- | --- |
| `RANGE_MELEE` | Pass | Pass | Pass | Pass |
| `RANGE_NEAR` | Pass | Pass | Fail | Pass |
| `RANGE_MID` | Pass | Pass | Fail | Fail |
| `RANGE_FAR` | Fail | Fail | Fail | Fail |

![Forward cone and two effective detection regions, with and without recent hostility.](/figures/forward-and-detection.svg)

*Figure: The forward cone used by `infront()` (A) and the effective range and direction rules for candidates with an expired hostility deadline (B) and a current deadline (C). Teal shading indicates directions or positions permitted by these particular rules; blue arrows indicate forward orientation and dashed lines indicate angular or range boundaries. The detection regions assume level geometry with negligible differences between origin-based and viewing-position-based displacement, and successful candidate eligibility and visibility checks. The circle in A is illustrative, not a distance limit imposed by `infront()`; the radii in B and C are proportional.*

At melee range there is no explicit direction or hostility test. At near range, a current hostility deadline allows an otherwise eligible and visible candidate to be detected outside the forward cone. For example, a player 300 units behind a Knight can become detectable after attacking, provided the line-of-sight visibility test passes. This can resemble hearing an attack, but the hostility deadline does not allow the candidate to bypass visibility through an obstructing wall.

At mid range, `infront()` is required regardless of hostility. The part of the condition involving `show_hostile` is commented out. An attack by a player 700 units behind the Knight therefore does not make that player pass the mid-range direction test.

The effective detection region is not a single fixed field of view. Its geometry depends on range and, at near range, on the candidate's hostility deadline.

```mermaid
flowchart TD
    accTitle: FindTarget enemy resolution
    accDescr: Assign client to enemy. If it is not a player, follow exactly one enemy reference. Clear enemy and return false if that entity is not a player. On success call FoundTarget immediately and return true.
    A(["From candidate evaluation"]) --> B["self.enemy = client"]
    B --> C{"Enemy is a player?"}
    C -->|No| D["self.enemy = self.enemy.enemy"]
    D --> E{"Enemy is a player?"}
    E -->|No| F["self.enemy = world"]
    F --> R(["Return FALSE"])
    C -->|Yes| G["FoundTarget()"]
    E -->|Yes| G
    G --> H(["Return TRUE"])

    classDef default fill:#edf4f8,stroke:#285b77,color:#20313d,stroke-width:1.3px;
    classDef decision fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef terminal fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef engine fill:#eaf4f0,stroke:#28665e,color:#20313d,stroke-width:1.3px;
    linkStyle default stroke:#4c606e,stroke-width:1.5px;
    class C,E decision;
    class A,R,H terminal;
```

*Figure: Enemy resolution and the immediate call to `FoundTarget()`.*

## Resolving the Enemy

If the candidate passes the preceding tests, `FindTarget()` reaches its final section:

```c
//
// got one
//
self.enemy = client;
if (self.enemy.classname != "player")
{
    self.enemy = self.enemy.enemy;
    if (self.enemy.classname != "player")
    {
        self.enemy = world;
        return FALSE;
    }
}

FoundTarget ();

return TRUE;
```

### Direct Enemy Acquisition

If the candidate's classname is `"player"`, the assignment `self.enemy = client` is sufficient. The player that passed the detection tests becomes the monster's enemy. We call this *direct enemy acquisition*.

### Indirect Enemy Acquisition

If the candidate is another monster, its classname is not `"player"`. The assignment `self.enemy = self.enemy.enemy` follows the candidate's enemy reference. If that entity is a player, it becomes the detecting monster's enemy; otherwise, `self.enemy` is reset to `world` and the function returns `FALSE`. The implementation follows just one additional reference, not a recursive chain of enemies.

![Direct and indirect enemy acquisition with a second monster and an obstructing wall.](/figures/enemy-acquisition.svg)

*Figure: Direct acquisition tests the player itself. Indirect acquisition tests another monster and resolves its enemy reference to a player. Dashed blue lines indicate the candidate detection relationship; solid teal arrows indicate entity references or their resulting assignment, not function calls. A dotted red line indicates the obstructed direct sight line. Entity positions are illustrative.*

We call this *indirect enemy acquisition*. A Knight that can detect an alerted monster may acquire a player it cannot directly see. The eligibility, range and visibility tests, along with any applicable direction and hostility tests, concern the candidate, not its enemy. They are not repeated against the player during resolution. Nor is the player's health checked at this point. Consequently, the resolved player need not be visible, within the ordinary detection range, or have passed notarget and invisibility checks itself. These are consequences of the control flow, not claims that every such combination occurs readily in ordinary gameplay.

In either successful case, `FindTarget()` immediately calls `FoundTarget()` before returning `TRUE`.

## Summary

`FindTarget()` selects a candidate through the shared sight signal or the engine's PVS-filtered player-selection mechanism. It tests eligibility, range and line-of-sight visibility, with additional direction and hostility rules that depend on the range category.

The candidate may be a player or another monster. In either successful case, the function resolves the enemy to a player and calls `FoundTarget()`. The immediate call to `FoundTarget()` connects successful enemy acquisition to the hunting machinery.

