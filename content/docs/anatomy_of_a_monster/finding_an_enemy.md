---
title: "Finding an Enemy"
weight: 90
---

# Finding an Enemy

A Knight stands at the end of a corridor. The player approaches from behind, passes through a doorway, or fires a weapon nearby. At some point, the Knight becomes aware of the player and abandons its standing behavior. What determines when this happens?

In the previous two chapters, we examined how the Knight stands and follows a patrol route. Both behaviors make use of the shared monster AI function `FindTarget()`. We left its implementation unexplored. We now follow that function to discover how a monster finds an enemy.

The process involves more than determining whether the player is in front of the monster. Quake combines a shared player-selection mechanism, information about recently alerted monsters, distance, line-of-sight visibility and viewing direction. The rules also change depending on how far away the entity being considered is and whether it has recently exhibited hostility.

By the end of the chapter, we will know how the Knight acquires an enemy, including how it can acquire a player that it cannot directly see.

## Looking for an Enemy

Recall the call to `FindTarget()` in both `ai_stand()` and `ai_walk()` in `ai.qc`:

```c
if (FindTarget ())
	return;
```

A standing Knight calls `ai_stand()` as part of its standing behavior sequence. A walking Knight similarly calls `ai_walk()` from its walking state functions. In both cases, `FindTarget()` is an ordinary function invoked through an immediate function call. There is no separately scheduled perception function running alongside these behavior sequences.

When `FindTarget()` returns `TRUE`, the calling function returns rather than continuing with its usual activity. A standing monster does not proceed to examine its pause deadline, and a walking monster does not proceed to request movement toward its movement goal.

The function contains two local variables:

```c
	local entity	client;
	local float		r;
```

The variable `client` is an entity reference. It identifies the entity that the monster is currently considering as a possible source of an enemy. We will call this the *candidate entity*. Despite its name, `client` need not refer to a player. The other variable, `r`, stores a range category calculated during the detection attempt.

Throughout the function, `self` represents the monster performing the detection attempt. Its `enemy` entity field identifies its currently assigned opponent, if any. The candidate entity and the resulting enemy are not necessarily the same entity.

The function considers one candidate entity per invocation at most. It selects that candidate, performs a series of rejection tests, and, if the candidate passes those tests, attempts to resolve an enemy. We will examine each of these operations in the order in which the function performs them.

## Selecting a Candidate Entity

The first decision in `FindTarget()` is where to obtain a candidate entity. The following portion of the function provides two alternatives:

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
			return FALSE;	// current check entity isn't in PVS
	}
```

The monster either considers the entity identified by `sight_entity` or obtains a player candidate from the `checkclient()` built-in function. These alternatives are mutually exclusive. If the first branch is selected and its candidate is rejected, the function does not fall back to the second branch during that invocation.

### The Shared Sight Entity

Near the beginning of `ai.qc`, two global variables are declared:

```c
entity	sight_entity;
float	sight_entity_time;
```

These are shared global variables, rather than entity fields. There is one sight entity and one associated time for the game code to consult, not one of each for every monster.

We can establish how they are populated by looking ahead briefly to `FoundTarget()`. When a monster acquires a player as its enemy, the function contains the following assignment:

```c
	if (self.enemy.classname == "player")
	{	// let other monsters see this monster for a while
		sight_entity = self;
		sight_entity_time = time;
	}
```

The sight entity is the monster that has acquired the player, not the player itself. Other monsters can subsequently consider this monster when looking for an enemy.

The test in `FindTarget()` requires the stored time to be greater than or equal to `time - 0.1`. In ordinary circumstances, the sight entity is therefore eligible for use for approximately one tenth of a second following its assignment. This is a comparison of game-time values, rather than an explicit test of whether the assignment occurred during a particular engine frame.

The second part of the condition, `!(self.spawnflags & 3)`, requires both of the lowest two spawn flag bits to be clear. We will return to this condition shortly.

If the sight entity is selected, the function first compares its enemy reference with the detecting monster's current enemy reference. When they are equal, the function terminates immediately. Notice that this branch contains a bare `return`, although `FindTarget()` is declared to return a `float`. Unlike the other rejection paths, it does not explicitly return `FALSE`.

> **🔴 EDITORIAL — SOURCE:** Inspect the original QuakeC compiler's code generation for a bare return in a value-returning function. The engine executes `OP_RETURN` using the operand encoded by the compiler, so the engine source alone does not establish what this particular statement returns. Verify before describing it as equivalent to `return FALSE`.

### Ambush Monsters

The Knight's map editor declaration in `knight.qc` identifies an `Ambush` spawn flag. Spawn flags allow a map author to configure particular properties of a monster when placing it in a map.

The expression `self.spawnflags & 3` tests the lowest two bits, since the decimal value 3 has the binary representation `11`. If either bit is set, the sight entity branch is bypassed and the function instead calls `checkclient()`.

| Lowest two bits | Shared sight entity eligible? |
| --- | --- |
| `00` | Yes, subject to the time test |
| `01` | No |
| `10` | No |
| `11` | No |

The source comment attributes this unusual mask to an earlier conflict with the spawn flag used by the crucified Zombie. That explains the reason given in the source for accepting either bit, although we have not independently investigated the development history.

The ambush flag does not disable enemy acquisition. Nor does it impose an additional forward-direction test. It changes the source of the candidate entity. An ambush-configured Knight may still detect a nearby player behind itself using the ordinary detection rules that we will examine later.

### Selecting a Player

When the shared sight entity is not eligible, `FindTarget()` invokes `checkclient()`.

The function is declared in `defs.qc`:

```c
entity() checkclient				= #17;	// returns a client to look for
```

The numeric function declaration tells us that this is a built-in function. Its implementation resides in the engine rather than in the QuakeC game code.

If the engine returns `world`, which is false in this entity-reference test, `FindTarget()` immediately returns `FALSE`. Otherwise, the returned entity becomes the candidate. At this point, the player has not necessarily been seen by the monster. The built-in function has merely supplied a potentially visible candidate.

To understand why that distinction matters, we will take a short detour into the engine.

## Inside `checkclient()`

The implementation of `checkclient()` in `WinQuake/pr_cmds.c` is named `PF_checkclient()`. It works in conjunction with `PF_newcheckclient()` and maintains shared information about the currently selected client entity.

### Sharing the Player Candidate

The engine does not perform a separate search through the players for every monster that calls `checkclient()`. Instead, it stores the index of the currently selected client in `sv.lastcheck` and the time of the last selection in `sv.lastchecktime`.

Consider the beginning of `PF_checkclient()` after its local declarations:

```c
	if (sv.time - sv.lastchecktime >= 0.1)
	{
		sv.lastcheck = PF_newcheckclient (sv.lastcheck);
		sv.lastchecktime = sv.time;
	}
```

When at least 0.1 seconds have elapsed since the previous selection, the engine calls `PF_newcheckclient()` and records the current server time. Otherwise, it retains the existing candidate. The update occurs when the built-in function is invoked, not through an independent timer.

`PF_newcheckclient()` advances through the client entity slots, wrapping around to the first slot after reaching the last. It normally skips free slots, entities whose health is nonpositive, and entities with `FL_NOTARGET` set. There is a small qualification: if the search returns to the original slot, the loop stops before applying those checks to that slot. The caller subsequently rejects a free or nonliving candidate, while `FindTarget()` separately checks `FL_NOTARGET`.

In a single-player game, there is only one player to consider. In a multiplayer game, different players can become the shared candidate over successive selections. Several monsters may evaluate the same candidate during the interval between updates. A monster does not necessarily consider the closest player, nor does it evaluate every player before deciding which to pursue.

```mermaid
flowchart TD
    A[Client entity slots] --> B[PF_newcheckclient selects a slot]
    B --> C[Shared candidate index and cached PVS]
    C --> D[Knight A: own PVS test]
    C --> E[Knight B: own PVS test]
    C --> F[Knight C: own PVS test]
```

*Figure: Conceptual data flow in shared player candidate selection. Arrows indicate the flow of candidate information, not immediate function calls or scheduled continuations.*

### Potential Visibility

A second part of the optimization uses the map's potentially visible set, or PVS.

Quake represents the spatial structure of a map using a binary space partitioning (BSP) tree. The terminal regions of that structure are called leaves. A map contains precomputed information identifying which leaves may be visible from other leaves. The engine can use this information to reject many visibility queries without tracing a line through the game world.

When `PF_newcheckclient()` selects a client, it calculates the client's viewing position by adding its origin and view offset. It uses `Mod_PointInLeaf()` to identify the BSP leaf containing that point, and `Mod_LeafPVS()` to retrieve its potentially visible set. The resulting visibility information is copied into the shared `checkpvs` array.

Each invocation of `PF_checkclient()` calculates the viewing position of the entity represented by `self`, identifies its leaf, and checks that leaf against the cached PVS. If the leaf is not included, or its index is invalid, the built-in function returns the `world` entity. Otherwise, it returns the selected client, provided the preceding free-slot and health checks passed.

Notice the direction of the test. The PVS belongs to the selected player's leaf at the time of selection. The detecting monster's leaf is looked up in that cached information. The cache is not refreshed on every invocation, even if the player has moved in the meantime.

![A player and two Knights in conceptual BSP leaves, one inside the cached PVS and one outside it.](figures/pvs.svg)

*Figure: Potential visibility is a coarse rejection test. Knight A is in a potentially visible region, but a closed door may obstruct its actual line of sight. Knight B is outside the cached PVS. The regions are illustrative, not a literal BSP decomposition of a map.*

Being in the PVS does not mean that the player is actually visible. It does not establish whether the player is facing the monster or whether the monster is facing the player. It also does not perform a fresh collision query accounting for a closed door. Those questions require additional tests.

We now return to the QuakeC function. The engine has helped select a player candidate inexpensively, but the decision to acquire an enemy remains in the game code.

> **🔴 EDITORIAL — EXPERIMENT:** Instrument `PF_checkclient()` and `FindTarget()` with two clients and several idle Knights. Record candidate indices, selection times, PVS results and subsequent visibility results. Verify the effect of player movement between cache refreshes and of closing a door within a potentially visible region.

## Rejecting Unsuitable Candidates

Once a candidate has been selected, `FindTarget()` performs three inexpensive checks before examining the positions of the entities:

```c
	if (client == self.enemy)
		return FALSE;

	if (client.flags & FL_NOTARGET)
		return FALSE;
	if (client.items & IT_INVISIBILITY)
		return FALSE;
```

The first check prevents a monster from acquiring the entity already identified by its `enemy` field. This differs from the earlier test of `client.enemy`, which compares the candidate's enemy with the detecting monster's enemy.

The second check examines the `FL_NOTARGET` entity flag. This flag is associated with the notarget cheat. A candidate possessing this flag is rejected. This is a rule for acquiring an enemy, not a guarantee that enabling notarget will cause a monster to abandon an existing enemy.

The third check tests the `IT_INVISIBILITY` bit in the candidate's `items` field. A player possessing the Ring of Shadows is therefore normally rejected by the direct detection path. The function does not examine the player's model or rendering properties. It tests a bit identifying the item-related condition.

All three checks concern the candidate entity. When the candidate represents another monster, the fields examined belong to that monster rather than to the player it is pursuing. This distinction will become important when we examine the final part of `FindTarget()`.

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
local vector	spot1, spot2;
local float		r;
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

Recall from *Creating and Starting a Monster* that `walkmonster_start_go()` assigns the Knight the view offset `'0 0 25'`. A player initialized by `PutClientInServer()` in `client.qc` receives the view offset `'0 0 22'`. These values establish positions above the respective origins of the entities.

We will call the sum of an origin and a view offset the *viewing position*. It is a point in the game world used in spatial computations. It need not coincide precisely with the location of the eyes depicted in the entity's model.

![Side view of origins, view offsets, viewing positions and the two different displacement vectors.](figures/viewing-positions.svg)

*Figure: Range and visibility use viewing positions. The direction test introduced later instead uses the entity origins. Entity dimensions are schematic.*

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

![Four range bands around a Knight, with boundaries at 120, 500 and 1,000 units.](figures/range-bands.svg)

*Figure: A horizontal cross-section through the range bands, with threshold radii drawn proportionally. In three dimensions the boundaries are spherical. The far category extends beyond the drawing.*

These categories are used by shared monster AI to express rules that differ according to distance. The name `RANGE_MELEE` should not be taken as a guarantee that an attack can reach an enemy. We will examine actual attack reach in a later chapter.

Returning to `FindTarget()`, we see that a candidate in `RANGE_FAR` is immediately rejected. This establishes a maximum candidate detection distance of less than 1,000 units, subject to the remaining tests. It does not establish a maximum distance at which a monster can pursue an existing enemy, or even the maximum distance to a player acquired indirectly through another monster.

## Determining Visibility

The next test in `FindTarget()` is:

```c
	if (!visible (client))
		return FALSE;
```

The `visible()` function tests whether the candidate is visible from the monster's viewing position. Its implementation in `ai.qc` is small:

```c
float (entity targ) visible =
{
	local vector	spot1, spot2;

	spot1 = self.origin + self.view_ofs;
	spot2 = targ.origin + targ.view_ofs;
	traceline (spot1, spot2, TRUE, self);	// see through other monsters

	if (trace_inopen && trace_inwater)
		return FALSE;			// sight line crossed contents

	if (trace_fraction == 1)
		return TRUE;
	return FALSE;
};
```

It uses the same two viewing positions as `range()`. Instead of calculating their distance, however, it performs a collision-related query between them.

### Performing a Line Trace

The `traceline()` built-in function is declared in `defs.qc`:

```c
void(vector v1, vector v2, float nomonsters, entity forent) traceline = #16;
```

A line trace tests a line segment through the game world. It does not render an image, test a collection of pixels or sweep the monster's entire bounding box through the environment.

The implementation, `PF_traceline()` in `WinQuake/pr_cmds.c`, calls `SV_Move()` with zero vectors for the minimum and maximum extents. In effect, the collision query moves a point from the supplied starting position to the supplied ending position.

The first two arguments identify the endpoints. The third argument specifies the collision mode, and the fourth identifies the entity to exclude from entity clipping. In this case, the game code uses `TRUE` for `nomonsters` and passes `self` as the excluded entity.

The function is declared to return `void`. Instead of returning a result directly, the engine writes its results into shared QuakeC global variables. Three of them are used by `visible()`:

| Global | Purpose |
| --- | --- |
| `trace_fraction` | Fraction of the requested trace completed before obstruction |
| `trace_inopen` | Whether the reported trace encountered empty contents |
| `trace_inwater` | Whether the reported trace encountered other non-solid contents |

Another result, `trace_ent`, identifies the entity associated with a collision (or `world` when there is no associated entity). It is not examined by `visible()`, but we will encounter it again when comparing visibility with an attack path test.

For ordinary traces between valid positions, a fraction of 1 indicates that the trace completed the requested segment without being stopped. The function requires this result, provided that the preceding contents test has also passed.

### Seeing Through Other Monsters

The comment accompanying the call to `traceline()` says that it can see through other monsters. The actual collision rule is a little broader.

In the engine, the third argument of `traceline()` is passed as the movement query type. The value `TRUE` corresponds to `MOVE_NOMONSTERS`. In `SV_ClipToLinks()` in `WinQuake/world.c`, the engine skips an entity when the following condition is satisfied:

```c
		if (clip->type == MOVE_NOMONSTERS && touch->v.solid != SOLID_BSP)
			continue;
```

Rather than examining the `FL_MONSTER` entity flag, the engine checks whether the entity's solidity is `SOLID_BSP`. Ordinary non-BSP solid entities are skipped in this mode. World geometry and applicable solid BSP entities, such as closed solid brush-model doors, can still obstruct the trace.

A Knight can therefore see a player through another ordinary solid monster. This does not mean that all intervening entities or obstacles are ignored. The collision mode determines which entities can obstruct the trace.

### Crossing Water Boundaries

Before checking the trace fraction, `visible()` evaluates another condition:

```c
	if (trace_inopen && trace_inwater)
		return FALSE;			// sight line crossed contents
```

In `SV_RecursiveHullCheck()` in `WinQuake/world.c`, the engine sets `inopen` when the trace visits `CONTENTS_EMPTY`, and sets `inwater` when it visits a non-solid leaf with other contents. Despite its name, the latter flag is not limited to ordinary water.

Consider an unobstructed trace that starts in open space and ends underwater. If its reported results include both flags, `visible()` returns `FALSE`, even if its fraction is 1. Conversely, a trace that remains entirely submerged need not fail the contents test. Neither flag is itself sufficient to cause rejection; it is the combination of the two that matters.

The function examines the contents encountered by the trace, rather than merely comparing whether the two entities are submerged. A trace that passes through a liquid volume and returns to open space can also report both kinds of contents.

![Four visibility cases: clear line, solid obstruction, intervening monster, and a line crossing from open space into liquid.](figures/visibility-tests.svg)

*Figure: Illustrative results of the line-of-sight visibility test under ordinary map and entity conditions. An intervening ordinary monster is ignored by the visibility trace mode. A trace with both contents flags set is rejected even when no solid obstruction stops it.*

> **🔴 EDITORIAL — EXPERIMENT:** Test visibility with a water volume, using viewing positions on either side of the surface, two submerged positions, and two open positions with liquid in between. Record the trace fraction and both contents flags rather than inferring the result from rendered images alone.

The function `visible()` does not examine the monster's orientation. A candidate behind the Knight can be visible in this technical sense. The next function addresses a different question: whether the candidate is in front of the monster.

## Determining Viewing Direction

The shared monster AI function `infront()` evaluates the direction of another entity relative to the current orientation of the monster:

```c
float(entity targ) infront =
{
	local vector	vec;
	local float		dot;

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

The expression `targ.origin - self.origin` produces a displacement vector from the monster's origin to the candidate's origin. The `normalize()` built-in function converts a nonzero displacement vector into a unit vector pointing in the same direction. In the supplied engine, normalizing the zero vector instead returns the zero vector.

Notice that `infront()` uses the origins of the entities rather than their viewing positions. Although `range()`, `visible()` and `infront()` are all spatial tests, their geometric inputs are not identical.

### The Dot Product

The expression `vec * v_forward` multiplies two vectors in QuakeC. The result is their dot product, a scalar value.

For two unit vectors, the dot product is the cosine of the angle between them. When the directions are the same, the result is 1. When they are perpendicular, it is 0. When they point in opposite directions, it is -1.

| Angle from forward | Dot product (approximately) |
| ---: | ---: |
| 0° | 1.000 |
| 45° | 0.707 |
| 72.54° | 0.300 |
| 90° | 0.000 |
| 180° | -1.000 |

The test `dot > 0.3` therefore succeeds when the angle is smaller than the inverse cosine of 0.3, approximately 72.54 degrees. The full opening angle is approximately 145.08 degrees. Because the comparison is strict, the mathematical boundary is not included; computed values near it are subject to floating-point precision.

In three dimensions, the accepted directions form a forward cone. The cone is determined by the full orientation and the three-dimensional displacement vector, not solely by horizontal yaw. When the entities are at the same height and the Knight is upright, we can illustrate the calculation in a top-down view.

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

At this point, the candidate has already passed eligibility, range and visibility checks. The remaining conditions differ according to the range category stored in `r`.

### The Hostility Deadline

The candidate's `show_hostile` entity field is compared with the current game time. We will call this field the *hostility deadline*. It represents a point in game time, rather than a Boolean indicating that an entity has become hostile or a countdown recording how much time remains.

The player attack function `W_Attack()` in `weapons.qc` performs the following assignment after checking that the player can use the weapon:

```c
	self.show_hostile = time + 1;	// wake monsters up
```

Here, `self` represents the player. The assignment establishes a deadline one second after the current game time. The functions `FoundTarget()` and `ai_run()` also assign `time + 1` to this field, in those cases with a monster represented by `self`.

For the test in `FindTarget()`, a deadline has expired when `show_hostile < time`. Equality is sufficient to be treated as recently hostile. The comment in `defs.qc` describes an interval of 0.2 seconds, but the executable assignments we have just examined use one second.

The player need not actually be performing an attack when the Knight examines this field. It is enough that the stored deadline has not expired. In this way, an event can influence a subsequent detection attempt without the monster needing to know when, how or where the attack occurred.

### Melee Range

There is no explicit `RANGE_MELEE` branch in this portion of the function. If the candidate is less than 120 units away, neither `infront()` nor the hostility deadline needs to be tested.

An eligible and visible player at melee range can therefore be detected from any direction, even if the player has not recently attacked. The effect resembles close-range awareness, but no separate proximity sensor is involved.

### Near Range

At near range, the candidate is rejected only when its hostility deadline has expired and it is not in front of the monster. If either the candidate is in front of the monster or its deadline has not expired, it passes this stage.

For example, a visible player standing 300 units behind a Knight will ordinarily fail this test if the player's hostility deadline has expired. If that player attacks, the assignment in `W_Attack()` can allow the player to pass subsequent detection attempts while the deadline remains current.

This can give the impression that the Knight hears an attack. The mechanism does not simulate the propagation or attenuation of sound. Moreover, `visible()` has already been called. A weapon attack behind an obstructing wall does not, merely by updating `show_hostile`, allow the player to bypass that visibility check.

### Mid Range

At mid range, the executable condition requires only `infront()`. The portion of the expression involving `show_hostile` is commented out.

A visible player 700 units in front of the Knight can pass this stage without attacking. A visible player 700 units behind the Knight fails it, even after attacking.

The comment above `range()` describes the mid-range rule as requiring both forward positioning and hostility. That does not describe the executable condition in `FindTarget()`. We must follow the code rather than the comment.

### Combining the Rules

We can now summarize the effect of range and direction on detection. The following table assumes that the candidate has already been selected and has passed the eligibility and visibility tests. The far-range rejection is included for completeness, although it actually occurs before the visibility test.

| Range category | In front, deadline expired | In front, deadline current | Outside cone, deadline expired | Outside cone, deadline current |
| --- | --- | --- | --- | --- |
| `RANGE_MELEE` | Pass | Pass | Pass | Pass |
| `RANGE_NEAR` | Pass | Pass | Fail | Pass |
| `RANGE_MID` | Pass | Pass | Fail | Fail |
| `RANGE_FAR` | Fail | Fail | Fail | Fail |

![Forward cone and two effective detection regions, with and without recent hostility.](figures/forward-and-detection.svg)

*Figure: The forward cone used by `infront()` (A) and the effective range and direction rules for candidates with an expired hostility deadline (B) and a current deadline (C). Shading indicates directions or positions permitted by these particular rules. The detection regions assume level geometry with negligible differences between origin-based and viewing-position-based displacement, and successful candidate eligibility and visibility checks. The circle in A is illustrative, not a distance limit imposed by `infront()`.*

The shape of the effective detection region changes depending on the candidate's hostility deadline. At melee range it extends in every direction. At near range it extends in every direction only for a candidate whose hostility deadline is current. At mid range it is restricted to the forward cone regardless of hostility. This is why it would be misleading to describe the Knight as having a single fixed field of view.

> **🔴 EDITORIAL — EXPERIMENT:** Use a stationary Knight and a player at measured ranges and angles. Record the selected candidate, range category, visibility result, dot product and hostility deadline. Test both sides of each range boundary and the angular threshold, including an attack made outside the cone at near range and at mid range. Prevent unrelated sight entities from influencing the results.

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

The function assigns the candidate to `self.enemy` and then examines its classname. There are two distinct cases.

### Direct Enemy Acquisition

When the candidate is a player, its classname is `"player"`. The first assignment is sufficient. The monster's enemy is the very entity against which the range, visibility, direction and hostility tests were performed.

The function then calls `FoundTarget()` and returns `TRUE`. We will call this *direct enemy acquisition*.

### Indirect Enemy Acquisition

Suppose that the candidate is another monster, obtained from the shared `sight_entity` variable. The candidate is initially assigned to `self.enemy`, just as before. However, its classname is not `"player"`, and the function performs another assignment:

```c
		self.enemy = self.enemy.enemy;
```

The right-hand side follows two entity references: the detecting monster's current enemy reference, which at this point identifies the candidate, and the candidate's enemy reference. The effect is to assign the candidate's enemy to the detecting monster.

If the resulting entity is a player, enemy acquisition succeeds. Otherwise, `self.enemy` is reset to `world` and the function returns `FALSE`. The implementation performs one additional lookup, not a recursive search through a chain of enemy references.

![Direct and indirect enemy acquisition with a second monster and an obstructing wall.](figures/enemy-acquisition.svg)

*Figure: Direct acquisition tests the player itself. Indirect acquisition tests another monster and resolves its enemy reference to a player. Dashed green arrows indicate the candidate detection relationship; solid arrows indicate entity references or their resulting assignment. A dotted red line indicates the obstructed direct sight line.*

We will call the second case *indirect enemy acquisition*. The distinction is important because the candidate that passed the detection tests is not the player ultimately assigned as the enemy.

Consider a Knight that can see an already alerted monster but cannot see the player it is pursuing. The Knight can consider that monster through the shared sight entity mechanism. The distance and visibility tests concern the other monster, as do the direction, hostility, notarget and invisibility tests. Once the Knight resolves the other monster's enemy to a player, the function does not repeat those tests against that player.

It follows that the player need not be directly visible to the Knight, need not be within its ordinary detection range, and need not have passed the candidate's item and entity flag checks. Even the player's health is not checked again during resolution. These are consequences of the control flow, not assertions that every such combination occurs readily during ordinary gameplay.

The shared sight entity provides a small mechanism for transferring information about a player from one monster to another. We will examine how a successful acquisition publishes this information for other monsters in the next chapter.

> **🔴 EDITORIAL — EXPERIMENT:** Construct a map in which Monster B can detect the player and Knight A can detect Monster B but not the player. Instrument `FindTarget()` to record the selected candidate and resulting `enemy`. Repeat with the ambush flag set on Knight A. Separately investigate whether indirect acquisition can bypass the player's invisibility, notarget or ordinary range limit under reproducible conditions.

## The Complete Detection Algorithm

We have examined each operation in `FindTarget()`. We can now read the complete original function from `ai.qc`:

```c
float() FindTarget =
{
	local entity	client;
	local float		r;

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
			return FALSE;	// current check entity isn't in PVS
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

The early returns are central to understanding the algorithm. The function does not accumulate evidence or assign a confidence score to candidates. A failed condition usually terminates the current attempt immediately. In particular, a rejected sight entity does not cause a second attempt using the shared player candidate.

The following two diagrams describe the control flow in the same order as the source. They are divided into candidate selection and eligibility, followed by spatial tests and enemy resolution, to keep the diagrams readable.

```mermaid
flowchart TD
    A([FindTarget]) --> B{Recent sight entity and<br/>both spawnflag bits clear?}
    B -->|Yes| C[client = sight_entity]
    C --> D{client.enemy equals self.enemy?}
    D -->|Yes| E([Bare return])
    B -->|No| F[client = checkclient]
    F --> G{Candidate exists?}
    G -->|No| R1([Return FALSE])
    D -->|No| H{client equals self.enemy?}
    G -->|Yes| H
    H -->|Yes| R1
    H -->|No| I{FL_NOTARGET set?}
    I -->|Yes| R1
    I -->|No| J{IT_INVISIBILITY set?}
    J -->|Yes| R1
    J -->|No| K([Continue to spatial tests])
```

*Figure: Candidate selection and eligibility in `FindTarget()`. The arrows represent control flow within the ordinary function, not scheduled continuations.*

```mermaid
flowchart TD
    A([From candidate eligibility]) --> B[Calculate range category]
    B --> C{Far range?}
    C -->|Yes| R([Return FALSE])
    C -->|No| D{visible client?}
    D -->|No| R
    D -->|Yes| E{Range category?}
    E -->|Melee| H[self.enemy = client]
    E -->|Near| F{Deadline current or infront?}
    F -->|No| R
    F -->|Yes| H
    E -->|Mid| G{infront?}
    G -->|No| R
    G -->|Yes| H
    H --> I{Enemy is a player?}
    I -->|No| J[self.enemy = self.enemy.enemy]
    J --> K{Enemy is a player?}
    K -->|No| L[self.enemy = world]
    L --> R
    I -->|Yes| M[Call FoundTarget]
    K -->|Yes| M
    M --> N([Return TRUE])
```

*Figure: Spatial detection and enemy resolution. The arrows represent control flow, including the immediate call to `FoundTarget()`. The near-range decision is expressed using its equivalent acceptance condition.*

A successful invocation performs more than a test. It modifies the `enemy` entity field and calls `FoundTarget()` before returning `TRUE`. Consequently, the caller receives the result after the game code responsible for responding to acquisition has already executed.

Most rejection paths leave the enemy reference unchanged. An important exception occurs when indirect enemy resolution fails after the assignment to `self.enemy`: the field is explicitly reset to `world`. This is another reason to treat `FindTarget()` as an operation that can modify runtime state, rather than simply as a visibility predicate.

The introductory comment above the function mentions a `fakeplayer` mechanism associated with missile impacts. The executable function does not implement such a mechanism, and the ordinary engine candidate search we examined iterates client slots. We should not infer a missile-impact detection mechanism from that comment alone.

## Visibility and Attack Paths

Before concluding the chapter, we should establish one distinction that will be useful when we investigate the Knight's attacks.

A monster may consider its enemy visible without having an unobstructed attack path to that enemy. We can see why by comparing the trace used by `visible()` with the trace used by `CheckAttack()` in `fight.qc`.

The visibility function performs this trace:

```c
	traceline (spot1, spot2, TRUE, self);	// see through other monsters
```

The generic attack-selection function instead performs the following operations:

```c
	traceline (spot1, spot2, FALSE, self);

	if (trace_ent != targ)
		return FALSE;		// don't have a clear shot
```

Both functions calculate the endpoints from the viewing positions. Unlike `visible()`, however, `CheckAttack()` supplies `FALSE` as the third argument to `traceline()`. This enables the ordinary trace mode in which applicable non-BSP solid entities can obstruct the trace.

The test of the result is also different. Rather than requiring the fraction to be 1, `CheckAttack()` requires `trace_ent` to identify the intended enemy. The trace must hit that entity rather than another obstruction. Both functions reject the combination of open and liquid contents flags.

| Property | `visible()` | `CheckAttack()` path test |
| --- | --- | --- |
| Endpoints | Viewing positions | Viewing positions |
| `nomonsters` | `TRUE` | `FALSE` |
| Intervening ordinary solid monster | Ignored | May obstruct |
| Required trace result | `trace_fraction == 1` | `trace_ent == targ` |
| Both contents flags set | Rejected | Rejected |

![An intervening monster ignored by the visibility trace but hit by the attack path trace.](figures/visibility-vs-attack.svg)

*Figure: Two collision queries between the same viewing positions can produce different results because of their trace modes. The visibility query reaches the requested endpoint; the generic attack path query hits an intervening ordinary solid monster instead of the intended enemy.*

These functions answer different questions. Visibility establishes whether another entity satisfies the game's simplified line-of-sight rules. The attack path test is a prerequisite for certain attack decisions. Neither, by itself, establishes that an attack will occur or successfully apply damage.

We will return to `CheckAttack()` in *Deciding to Attack*, where we can examine how the path test contributes to the Knight's attack selection.

> **🔴 EDITORIAL — EXPERIMENT:** Arrange two Knights and a player along a common line. Compare `visible()` with the trace and entity checks from `CheckAttack()` while an ordinary solid Knight lies between the detecting Knight and the player. Record the collision entity as well as the trace fraction.

## Summary

The Knight finds an enemy through shared monster AI invoked during its existing behavior sequences. `FindTarget()` first obtains a candidate from either the recently established sight entity or the engine's shared player-selection mechanism. The engine uses a cached potentially visible set to reduce the number of player candidates that require further investigation.

The game code then rejects unsuitable candidates, classifies their range and tests line-of-sight visibility. Depending on the range category, it may also require the candidate to be in front of the monster or to have a current hostility deadline. At close range, an otherwise eligible candidate can be detected from any direction.

Finally, the function resolves the candidate to a player and assigns that player as the monster's enemy. Because the candidate may be another monster, the enemy need not be directly visible to the detecting Knight. Nor does line-of-sight visibility guarantee an unobstructed attack path.

This relatively small function combines per-entity runtime state, shared game state and engine queries to produce a variety of apparent forms of awareness. The Knight does not need to maintain a detailed representation of its surroundings, nor does it need an explicit simulation of hearing to react to nearby activity.

The successful path ends with an immediate function call:

```c
	FoundTarget ();
```

The Knight has acquired an enemy. What happens next? In the next chapter, we will follow this call to understand how the Knight responds to its discovery and begins hunting the player.

