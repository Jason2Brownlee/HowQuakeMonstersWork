---
title: "The Fiend: Leaping at the Player"
weight: 70
---

# The Fiend: Leaping at the Player

A Fiend can close the distance to its enemy by leaping through the air. Unlike a claw attack, which attempts damage at particular points in an animation, a leap can cause damage whenever the moving monster collides with a damageable entity.

The implementation in `demon.qc` combines attack selection in `DemonCheckAttack()`, the state functions of the leap behavior sequence, and the touch callback `Demon_JumpTouch()`. The engine moves the airborne monster and reports collisions, while QuakeC determines whether those collisions cause damage and when the monster should resume running.

## A Missile Attack Without a Projectile

The Fiend is implemented as a walking monster with the classname `monster_demon1`. Its spawn function in the GPL QuakeC source (v1.01), `monster_demon1()`, establishes the familiar movement type and solidity:

```c
self.solid = SOLID_SLIDEBOX;
self.movetype = MOVETYPE_STEP;
```

It also registers the following attack behavior callbacks:

```c
self.th_melee = Demon_MeleeAttack;		// one of two attacks
self.th_missile = demon1_jump1;			// jump attack
```

The melee behavior callback initiates the claw attack. The missile behavior callback initiates the leap. Neither creates a projectile entity.

The term missile in `th_missile` describes an interface used by shared monster AI, not a requirement to launch a separate entity. A Grunt uses this interface to perform a hitscan attack; an Ogre uses it to create a grenade. A Fiend uses it to launch its own entity into the air. Its movement type remains `MOVETYPE_STEP` throughout the ordinary leap.

## Choosing an Attack

When hunting, the Fiend's running state functions invoke `ai_run()`. The shared monster AI calculates information about the enemy and, when no pending attack takes precedence, invokes `CheckAnyAttack()`.

This function in `ai.qc` requires `enemy_vis` to be true before dispatching to a monster-specific attack selector. The relevant branch for the Fiend is:

```c
if (self.classname == "monster_demon1")
	return DemonCheckAttack ();
```

`DemonCheckAttack()` in `demon.qc` considers two possible attacks in order:

```c
float()	DemonCheckAttack =
{
	local	vector	vec;

// if close enough for slashing, go for it
	if (CheckDemonMelee ())
	{
		self.attack_state = AS_MELEE;
		return TRUE;
	}

	if (CheckDemonJump ())
	{
		self.attack_state = AS_MISSILE;
        sound (self, CHAN_VOICE, "demon/djump.wav", 1, ATTN_NORM);
		return TRUE;
	}

	return FALSE;
};
```

The Fiend prefers a claw attack whenever `CheckDemonMelee()` succeeds. Otherwise, it considers a leap. If neither succeeds, `ai_run()` can continue ordinary pursuit.

Selecting an attack assigns `AS_MELEE` or `AS_MISSILE` to `attack_state`; it does not immediately invoke the corresponding behavior callback. Notice also that the leap sound is requested when the leap is selected, rather than when the monster leaves the ground.

The Fiend-specific selector does not examine `attack_finished`, require `enemy_infront`, or perform the attack-path trace used by the generic `CheckAttack()`. Its initial selection is subject to line-of-sight visibility, but it does not test the proposed leap trajectory for obstructions.

### Selecting a Claw Attack

`CheckDemonMelee()` uses the range category calculated by shared monster AI:

```c
float()	CheckDemonMelee =
{
	if (enemy_range == RANGE_MELEE)
	{	// FIXME: check canreach
		self.attack_state = AS_MELEE;
		return TRUE;
	}
	return FALSE;
};
```

As described in *Finding an Enemy*, `RANGE_MELEE` indicates a distance of less than 120 game-world units between viewing positions. It does not establish that a claw attack will hit. The actual damage attempt performs its own spatial checks.

### Selecting a Leap

`CheckDemonJump()` uses the vertical extents of the two entities and their horizontal separation:

```c
float()	CheckDemonJump =
{
	local	vector	dist;
	local	float	d;

	if (self.origin_z + self.mins_z > self.enemy.origin_z + self.enemy.mins_z
	+ 0.75 * self.enemy.size_z)
		return FALSE;

	if (self.origin_z + self.maxs_z < self.enemy.origin_z + self.enemy.mins_z
	+ 0.25 * self.enemy.size_z)
		return FALSE;

	dist = self.enemy.origin - self.origin;
	dist_z = 0;

	d = vlen(dist);

	if (d < 100)
		return FALSE;

	if (d > 200)
	{
		if (random() < 0.9)
			return FALSE;
	}

	return TRUE;
};
```

The first two conditions reject enemies whose bounding boxes are too high or too low relative to the Fiend. The Fiend's spawn function establishes its bounding box with `setsize (self, VEC_HULL2_MIN, VEC_HULL2_MAX);`. These constants in `defs.qc` are:

```c
vector	VEC_HULL2_MIN = '-32 -32 -24';
vector	VEC_HULL2_MAX = '32 32 64';
```

The bounding box measures 64 × 64 × 88 units. Its bottom is 24 units below the origin and its top is 64 units above it.

The jump test calculates two heights within the enemy's bounding box, one quarter and three quarters of the way from its bottom to its top. The Fiend's bottom must be no higher than the enemy's 75% height, and its top must be no lower than the enemy's 25% height. Equivalently, the Fiend's vertical bounding box interval must intersect the middle half of the enemy's vertical interval, including its boundaries.

![Three side views of bounding boxes showing an enemy above, intersecting, and below the Fiend's vertical interval. The middle half of the enemy is shaded.](figures/leap-vertical-geometry.svg)

*Figure: Vertical conditions tested by `CheckDemonJump()`. The shaded region represents the middle half of the enemy's bounding box height. Dots indicate origins. The horizontal separation and model shapes are not part of this test; the side views are schematic.*

If both vertical tests pass, the function calculates the displacement between the origins, sets its vertical component to zero, and calculates its length with `vlen()`. This is a horizontal distance, not the distance between viewing positions used by `range()`.

| Horizontal Distance | Result |
|---|---|
| Less than 100 units | Reject the leap. |
| 100 through 200 units, inclusive | Accept the leap. |
| Greater than 200 units | Accept with approximately 10% probability. |

![Step plot showing zero acceptance below 100 units, full acceptance from 100 to 200 inclusive, and approximately ten percent acceptance beyond 200.](figures/leap-horizontal-distance.svg)

*Figure: Horizontal distance conditions in `CheckDemonJump()`, conditional on the vertical tests passing. Filled markers indicate included endpoints; open markers indicate excluded endpoints.*

There is no hard maximum horizontal distance in this function. Beyond 200 units, the random test is performed on each eligible invocation, not once per encounter. These probabilities describe the distance test, not the probability of the Fiend leaping on an arbitrary engine frame. Other conditions, including visibility and the earlier melee test, govern whether the function is reached.

In particular, the melee selection and leap selection use different measurements. An enemy can satisfy the leap geometry but still be selected for a claw attack because `CheckDemonMelee()` is evaluated first.

```mermaid
flowchart TD
    accTitle: Fiend attack selection
    accDescr: Melee has priority; otherwise test vertical overlap, horizontal distance and the long-distance random condition before selecting a leap.
    A["DemonCheckAttack()"] --> B{"CheckDemonMelee() passes?"}
    B -->|Yes| M["Select AS_MELEE"]
    B -->|No| C{"Vertical tests pass?"}
    C -->|No| N["Return FALSE"]
    C -->|Yes| D{"Horizontal distance"}
    D -->|Below 100| N
    D -->|100–200| L["Select AS_MISSILE"]
    D -->|Above 200| E{"random() >= 0.9?"}
    E -->|No| N
    E -->|Yes| L
    L --> S["Play leap sound"]
    M --> T["Return TRUE"]
    S --> T
```

*Figure: Decision flow of `DemonCheckAttack()` and its two spatial tests. Arrows represent control flow, not scheduled continuations. The initial visibility test in `CheckAnyAttack()` is omitted.*

### Initiating the Selected Attack

The mechanism for initiating a pending attack is shared with the Ogre, as described in *The Ogre: Choosing Between Attacks*.

When a leap is selected, `ai_run()` returns without requesting its ordinary goal-directed movement. The running state function has already established its default continuation. On a subsequent invocation, `ai_run()` sees `AS_MISSILE` and invokes `ai_run_missile()`, which turns the monster toward its enemy. Once `FacingIdeal()` succeeds, the function immediately invokes `self.th_missile()` and resets `attack_state` to `AS_STRAIGHT`.

For the Fiend, this invokes `demon1_jump1()`. A claw attack is initiated through `ai_run_melee()` in the same manner. Neither pending-attack path repeats the original attack-selection tests. In particular, the Fiend can begin a leap after its enemy has moved out of the region in which the leap was selected.

## Attacking With Claws

The melee behavior entry point `Demon_MeleeAttack()` invokes `demon1_atta1()`. The 15 state functions of the claw behavior sequence use `ai_charge()` to request movement and include two damage attempts. The following nonconsecutive state functions in `demon.qc` identify those attempts:

```c
void()	demon1_atta5	=[	$attacka5,		demon1_atta6	] {ai_charge(2); Demon_Melee(200);};
void()	demon1_atta11	=[	$attacka11,		demon1_atta12] {Demon_Melee(-200);};
```

The fifth state function invokes `Demon_Melee(200)` and the eleventh invokes `Demon_Melee(-200)`, nominally 0.4 and 1.0 seconds after entering the sequence. The final state function schedules `demon1_run1()`.

Both damage attempts use the monster-specific function `Demon_Melee()`:

```c
void(float side)	Demon_Melee =
{
	local	float	ldmg;
	local vector	delta;

	ai_face ();
	walkmove (self.ideal_yaw, 12);	// allow a little closing

	delta = self.enemy.origin - self.origin;

	if (vlen(delta) > 100)
		return;
	if (!CanDamage (self.enemy, self))
		return;

    sound (self, CHAN_WEAPON, "demon/dhit2.wav", 1, ATTN_NORM);
	ldmg = 10 + 5*random();
	T_Damage (self.enemy, self, self, ldmg);

	makevectors (self.angles);
	SpawnMeatSpray (self.origin + v_forward*16, side * v_right);
};
```

The function turns toward the enemy and attempts a movement step of 12 units in the desired yaw direction before measuring the distance between origins. The step need not succeed. Damage requires a distance no greater than 100 units and a successful `CanDamage()` check, which tests whether damage can reach the enemy through the world. The latter function was examined in *The Ogre: Throwing a Grenade*.

If these tests pass, the Fiend requests a hit sound, calculates base damage of 10–15 points, and invokes `T_Damage()`. The `side` argument affects the lateral velocity passed to `SpawnMeatSpray()`, a visual effect. It does not select a different damage recipient or define the direction of a claw collision.

The mechanism resembles the melee attacks in *Swinging a Sword*, although the Fiend has a greater melee reach (100 rather than 60 units) and a different damage expression. Both approaches make damage attempts from scheduled state functions. The leap, by contrast, delivers damage through contact with the moving monster.

## Launching Into the Air

The leap behavior sequence contains twelve state functions, named `demon1_jump1()` through `demon1_jump12()`. Their default continuations do not form a single uninterrupted sequence. The tenth state function schedules a return to the first, while the eleventh and twelfth form a separate path back to running.

```mermaid
flowchart TD
    accTitle: Default leap continuations
    accDescr: The first ten jump state functions loop back to jump1 after a delay. Jump11 and jump12 form a separate path back to running.
    A["demon1_jump1–3()"] -.-> B["demon1_jump4(): launch"]
    B -.-> C["demon1_jump5–9()"]
    C -.-> D["demon1_jump10()"]
    D -.->|3 seconds| A
    E["demon1_jump11()"] -.-> F["demon1_jump12()"]
    F -.-> G["demon1_run1()"]
```

*Figure: Default continuation graph of the leap state functions, with consecutive functions grouped. The tenth state function overrides the default think time. No default continuation leads into `demon1_jump11()` from the first ten functions; the touch callback establishes that transition.*

The first three state functions in `demon.qc` prepare the Fiend for the leap:

```c
void()	demon1_jump1	=[	$leap1,		demon1_jump2	] {ai_face();};
void()	demon1_jump2	=[	$leap2,		demon1_jump3	] {ai_face();};
void()	demon1_jump3	=[	$leap3,		demon1_jump4	] {ai_face();};
```

Each selects an animation frame, schedules its continuation, and invokes `ai_face()` to turn toward the enemy. The fourth state function performs the launch, nominally 0.3 seconds after entering the behavior sequence:

```c
void()	demon1_jump4	=[	$leap4,		demon1_jump5	]
{
	ai_face();

	self.touch = Demon_JumpTouch;
	makevectors (self.angles);
	self.origin_z = self.origin_z + 1;
	self.velocity = v_forward * 600 + '0 0 250';
	if (self.flags & FL_ONGROUND)
		self.flags = self.flags - FL_ONGROUND;
};
```

The launch involves more than changing the animation frame. It configures the entity for airborne movement and collision-based damage:

- `self.touch` is assigned the function reference `Demon_JumpTouch` so the engine can invoke it on contact.
- `makevectors()` calculates the forward vector from the current orientation, following another call to `ai_face()`.
- The origin is raised by one unit and a velocity is assigned.
- `FL_ONGROUND` is cleared if present, permitting airborne physics processing.

The forward component of the launch velocity follows the current forward vector, not directly the displacement to the enemy. Although the preparation repeatedly turns toward the enemy, `ai_face()` does not guarantee exact alignment. The Fiend does not calculate a target-specific launch speed or launch angle.

For an upright Fiend with zero pitch, the assigned velocity has a horizontal component of 600 units per second and an upward component of 250 units per second. Its initial speed is therefore 650 units per second. These are movement rates, unlike the requested movement distances passed to `walkmove()` and `movetogoal()`.

## Moving Through the Air

During ordinary grounded movement, shared monster AI requests movement steps through engine built-in functions. After launching, the Fiend instead relies on the engine to advance its position according to velocity and gravity. No change to `movetype` is necessary.

### Stepping Physics

In the GPL engine source, `WinQuake/sv_phys.c` contains `SV_Physics()`, which dispatches entities according to their movement type. Entities configured with `MOVETYPE_STEP` are processed by `SV_Physics_Step()`.

The standard Quake implementation (the non-`QUAKE2` branch) is:

```c
void SV_Physics_Step (edict_t *ent)
{
	qboolean	hitsound;

// freefall if not onground
	if ( ! ((int)ent->v.flags & (FL_ONGROUND | FL_FLY | FL_SWIM) ) )
	{
		if (ent->v.velocity[2] < sv_gravity.value*-0.1)
			hitsound = true;
		else
			hitsound = false;

		SV_AddGravity (ent);
		SV_CheckVelocity (ent);
		SV_FlyMove (ent, host_frametime, NULL);
		SV_LinkEdict (ent, true);

		if ( (int)ent->v.flags & FL_ONGROUND )	// just hit ground
		{
			if (hitsound)
				SV_StartSound (ent, 0, "demon/dland2.wav", 255, 1);
		}
	}

// regular thinking
	SV_RunThink (ent);

	SV_CheckWaterTransition (ent);
}
```

The airborne branch executes if none of `FL_ONGROUND`, `FL_FLY`, or `FL_SWIM` is set. Clearing `FL_ONGROUND` at launch makes the Fiend eligible for this branch under its ordinary configuration.

`SV_AddGravity()` reduces vertical velocity, `SV_CheckVelocity()` validates and limits velocity components, and `SV_FlyMove()` attempts movement and handles collisions. The engine then updates the entity's spatial linking with `SV_LinkEdict()`. If the Fiend has reached the ground and its pre-gravity downward velocity met the threshold, the engine requests the landing sound.

The airborne branch precedes `SV_RunThink()`. When the launch state function executes through scheduled thinking, the engine does not process its newly assigned velocity in this branch until a subsequent physics update.

### The Leap Trajectory

The gravity operation in `SV_AddGravity()` is:

```c
ent->v.velocity[2] -= ent_gravity * sv_gravity.value * host_frametime;
```

Gravity changes the vertical velocity according to the engine frame time, `host_frametime`. With default gravity of 800 units/s² and the default entity gravity multiplier of 1, the Fiend's upward velocity gradually becomes negative. In unobstructed movement, gravity does not directly alter the horizontal velocity.

An idealized continuous-motion calculation for an upright Fiend gives the horizontal displacement and height above the launch position at time $t$:

$$
x(t) = 600t, \qquad z(t) = 250t - 400t^2
$$

The Fiend would reach a maximum height of about 39.1 units after 0.3125 seconds and return to its launch height after 0.625 seconds, with a horizontal displacement of 375 units. This is not an exact prediction of its in-game movement. The engine applies gravity before each discrete movement update, the launch raises the origin by one unit, and collisions and differences in floor height affect the trajectory.

![Velocity vector diagram showing forward and upward components and their resultant, followed by an idealized parabolic trajectory with its apex and return to launch height labeled.](figures/leap-launch-and-trajectory.svg)

*Figure: Launch velocity and an idealized continuous-motion trajectory. The upper panel shows vector addition for zero pitch. The lower panel assumes default gravity, no obstructions, and constant horizontal velocity. It is a mathematical illustration, not a recorded engine trajectory.*

> **🔴 EDITORIAL — EXPERIMENT:** Record the Fiend's origin, velocity and engine frame times during an unobstructed leap on level ground. Compare the observed trajectory with the continuous-motion approximation.

### Advancing the Animation

The next five state functions after launch have empty bodies. Here are two consecutive examples from `demon.qc`:

```c
void()	demon1_jump5	=[	$leap5,		demon1_jump6	] {};
void()	demon1_jump6	=[	$leap6,		demon1_jump7	] {};
```

They still select animation frames and establish scheduled continuations. They do not need to request movement or update the velocity because the engine performs airborne movement independently of those state functions. Multiple physics updates can occur between changes to the selected animation frame.

The tenth state function also does not request movement. Its longer think time, discussed below, allows the Fiend to wait for a collision to change the scheduled continuation.

## Colliding With Other Entities

`SV_FlyMove()` in `sv_phys.c` attempts to move an entity by calculating a proposed destination from its velocity and the remaining movement time. The following excerpt shows the movement query:

```c
for (i=0 ; i<3 ; i++)
	end[i] = ent->v.origin[i] + time_left * ent->v.velocity[i];

trace = SV_Move (ent->v.origin, ent->v.mins, ent->v.maxs, end, false, ent);
```

`SV_Move()` tests movement through the world using the entity's bounding box. Unlike the line traces used for perception and hitscan attacks, this query accounts for the physical extent of the Fiend. If the requested movement is obstructed, `SV_FlyMove()` processes the collision. It updates the origin to the permitted position when movement has occurred and invokes `SV_Impact()` for an ordinary obstructing impact.

The following excerpt from `SV_Impact()` shows how the engine invokes the moving entity's touch callback:

```c
if (e1->v.touch && e1->v.solid != SOLID_NOT)
{
	pr_global_struct->self = EDICT_TO_PROG(e1);
	pr_global_struct->other = EDICT_TO_PROG(e2);
	PR_ExecuteProgram (e1->v.touch);
}
```

The engine establishes the entity context before executing the callback through the virtual machine. For the Fiend's impact, `self` identifies the Fiend and `other` identifies the contacted entity. `SV_Impact()` also considers the contacted entity's touch callback using the reversed entity context, then restores the previous values of `self` and `other`.

The assignment to `self.touch` made during launch therefore connects the engine's general collision handling to `Demon_JumpTouch()` in monster-specific code. The engine has no special damage rule for the Fiend.

```mermaid
flowchart TD
    accTitle: Engine and QuakeC collision handoff
    accDescr: Launch configures the entity. A later engine physics update moves it and an impact invokes Demon_JumpTouch through the virtual machine.
    subgraph Q1["QuakeC: launch"]
        A["demon1_jump4()"]
        B["Assign velocity and touch<br/>Clear FL_ONGROUND"]
        A -->|Field assignments| B
    end
    subgraph E["Engine: physics update"]
        C["SV_Physics_Step()"]
        G["SV_AddGravity()"]
        D["SV_FlyMove()"]
        F["SV_Move()"]
        H["SV_Impact()"]
        I["PR_ExecuteProgram()"]
        C --> G
        C --> D
        D --> F
        D -->|Obstructing impact| H
        H --> I
    end
    subgraph Q2["QuakeC: collision response"]
        J["Demon_JumpTouch()"]
        K["T_Damage()"]
        J -->|If eligible| K
    end
    B -.->|Subsequent engine processing| C
    I --> J
```

*Figure: Handoff between QuakeC and engine physics. Solid arrows between functions represent immediate calls; the labeled field-assignment arrow describes configuration. The dashed arrow represents a later physics update, not a continuation stored in `think`. Other engine calls are omitted.*

## Causing Damage on Contact

The touch callback has two responsibilities: attempt damage and determine whether the leap should end. The following opening excerpt from `Demon_JumpTouch()` in `demon.qc` handles damage:

```c
void()	Demon_JumpTouch =
{
	local	float	ldmg;

	if (self.health <= 0)
		return;

	if (other.takedamage)
	{
		if ( vlen(self.velocity) > 400 )
		{
			ldmg = 40 + 10*random();
			T_Damage (other, self, self, ldmg);
		}
	}
```

The Fiend must be alive, the contacted entity must have a nonzero `takedamage` value, and the magnitude of the Fiend's velocity must be greater than 400 units per second. `vlen()` considers all three components of velocity, not just horizontal speed.

The timing of the callback is significant. `SV_FlyMove()` invokes `SV_Impact()` before clipping velocity against the current collision plane. Consequently, the damage test examines the incoming velocity for this impact. Gravity and earlier collisions may already have modified that velocity; it is not necessarily the launch velocity.

The speed threshold determines whether damage is attempted, not how much damage is inflicted. Once the threshold is exceeded, the expression `40 + 10*random()` produces base damage of 40–50 points, regardless of the actual speed. The GPL engine implementation of `random()` can return both zero and one.

In the call to `T_Damage()`, the Fiend is both the inflictor and the attacker. Unlike an Ogre's grenade, there is no separate projectile responsible for delivering damage. The existing shared damage-processing logic can also impart velocity to a player; it does not calculate a physical transfer of the Fiend's momentum.

The damage recipient is `other`, not `self.enemy`. A leap can therefore damage another monster or other damageable entity that obstructs the movement, even if it was not the intended enemy. This can contribute to monster infighting through the usual damage-processing mechanism.

There is no additional melee reach test, `CanDamage()` call, or record of entities already hit. More than one qualifying invocation of the touch callback can attempt damage during a leap. Whether that happens against the same entity in a particular encounter depends on collision processing and the resulting movement.

> **🔴 EDITORIAL — EXPERIMENT:** Place another monster between a Fiend and its enemy. Log `other`, velocity, damage attempts and callback replacement to establish whether incidental and repeated contacts cause damage in a controlled run.

## Landing and Resuming Running

The remainder of `Demon_JumpTouch()` determines whether the leap behavior should continue. It can execute even when no damage was attempted. Its decision is based on floor support and the ground flag rather than on which entity the Fiend contacted.

### Checking Floor Support

The built-in function `checkbottom()` is declared in `defs.qc`:

```c
float(entity e) checkbottom			= #40;		// true if self is on ground
```

The engine implements it in `PF_checkbottom()` in `WinQuake/pr_cmds.c`, which calls `SV_CheckBottom()` in `WinQuake/sv_move.c`. As examined in *Running and Chasing*, this function tests floor support beneath the bounding box.

If the points one unit below all four bottom corners are solid world, the check succeeds immediately. Otherwise, the engine traces down from the midpoint and four corners, using twice `STEPSIZE` as the trace distance (36 units in this engine). It rejects missing support or a corner support height more than `STEPSIZE` (18 units) below the midpoint's support height.

The query is distinct from `FL_ONGROUND`. During collision handling, `SV_FlyMove()` can set that flag and assign `groundentity` when a collision plane has a vertical normal component greater than 0.7 and belongs to a `SOLID_BSP` entity. This happens before `SV_Impact()` invokes the touch callback. The Fiend may have contacted a floor surface without having sufficient support across its bounding box.

Conversely, `checkbottom()` can succeed with the bottom of the bounding box still above a supporting surface, because its downward traces can reach that surface. Success does not establish that `FL_ONGROUND` has been set.

![Three side views showing a Fiend too far above the floor for its support traces to reach, contacting a platform edge with missing support, and slightly above a floor with sufficient support.](figures/leap-floor-support.svg)

*Figure: Illustrative floor-support arrangements. Dashed arrows represent downward support queries in side view, not movement. The actual engine checks all four corners and the midpoint in three dimensions; the figure simplifies these tests and does not depict a recorded collision.*

### Continuing or Completing the Leap

The remainder of the same function handles floor support and scheduling:

```c
	if (!checkbottom(self))
	{
		if (self.flags & FL_ONGROUND)
		{	// jump randomly to not get hung up
//dprint ("popjump\n");
	self.touch = SUB_Null;
	self.think = demon1_jump1;
	self.nextthink = time + 0.1;

//			self.velocity_x = (random() - 0.5) * 600;
//			self.velocity_y = (random() - 0.5) * 600;
//			self.velocity_z = 200;
//			self.flags = self.flags - FL_ONGROUND;
		}
		return;	// not on ground yet
	}

	self.touch = SUB_Null;
	self.think = demon1_jump11;
	self.nextthink = time + 0.1;
};
```

The callback can take three paths:

| Floor Support | `FL_ONGROUND` | Effect on the Behavior |
|---|---|---|
| Insufficient | Clear | Leave the touch callback and scheduled continuation unchanged. |
| Insufficient | Set | Replace the touch callback and schedule `demon1_jump1()`. |
| Sufficient | Either | Replace the touch callback and schedule `demon1_jump11()`. |

When support is insufficient and the Fiend is airborne, the callback returns. Engine collision processing may change velocity, but the current behavior sequence continues and the touch callback remains available for another collision.

When the ground flag is set but support is insufficient, the callback schedules another leap after 0.1 seconds. The Fiend does not immediately jump; it reenters the preparation sequence. Although the comment describes jumping randomly, the random velocity assignments are commented out. The active code restarts the normal enemy-facing sequence.

When support is sufficient, the callback schedules `demon1_jump11()` after 0.1 seconds. In both scheduling branches, assigning `SUB_Null` replaces the leap touch callback with an ordinary function that does nothing. This is a no-op callback rather than a null function reference.

Neither branch immediately invokes its scheduled state function. Neither explicitly clears velocity, sets the ground flag or changes the movement type. Physical collision handling remains the engine's responsibility.

```mermaid
flowchart TD
    accTitle: Leap touch callback decision
    accDescr: A living Fiend may damage a contacted entity at sufficient speed. Floor support and the ground flag then determine whether to continue, restart or complete the leap.
    A["Demon_JumpTouch()"] --> B{"self.health > 0?"}
    B -->|No| R["Return"]
    B -->|Yes| C{"other.takedamage?"}
    C -->|Yes| D{"Speed > 400?"}
    D -->|Yes| E["T_Damage(other, self, self, ldmg)"]
    C -->|No| F{"checkbottom(self)?"}
    D -->|No| F
    E --> F
    F -->|Yes| L["touch = SUB_Null<br/>Schedule demon1_jump11"]
    F -->|No| G{"FL_ONGROUND set?"}
    G -->|Yes| J["touch = SUB_Null<br/>Schedule demon1_jump1"]
    G -->|No| R
    L --> R
    J --> R
```

*Figure: Control flow of the complete leap touch callback. Arrows represent control flow. Damage and behavior completion are separate decisions: a collision can cause damage without ending the leap, end the leap without causing damage, do both, or do neither.*

> **🔴 EDITORIAL — EXPERIMENT:** Instrument `FL_ONGROUND`, `checkbottom()` and `think` when the Fiend contacts a platform edge. Confirm that a failed floor-support check with the ground flag set schedules another leap. Also test whether contact shortly above a floor can schedule completion before the ground flag is set.

### Finishing the Behavior Sequence

A successful support check provides the missing transition to the final two state functions in `demon.qc`:

```c
void()	demon1_jump11	=[ 	$leap11,	demon1_jump12	] {};
void()	demon1_jump12	=[ 	$leap12,	demon1_run1	] {};
```

These functions advance the last two animation frames and schedule a return to the ordinary running behavior. `demon1_run1()` invokes `ai_run()` and the Fiend can reconsider its enemy and select another attack or pursue it.

Returning to a running state function is distinct from physically returning to grounded movement. Both `walkmove()` and `movetogoal()` check for `FL_ONGROUND`, `FL_FLY`, or `FL_SWIM` in their engine implementations. If none is set, an ordinary movement request from an airborne Fiend cannot perform a movement step.

## Restarting an Incomplete Leap

A collision need not occur at a particular animation frame. It is possible for the Fiend to reach `demon1_jump10()` without a collision having changed its scheduled continuation. This state function in `demon.qc` provides a fallback:

```c
void()	demon1_jump10	=[ 	$leap10,	demon1_jump1	] {
self.nextthink = time + 3;
// if three seconds pass, assume demon is stuck and jump again
};
```

The default continuation is `demon1_jump1()`, but the body postpones execution until three seconds after this state function executes. The tenth animation frame remains selected in the meantime, unless another operation changes it. If the touch callback subsequently schedules the completion sequence or an earlier restart, that scheduling replaces the fallback.

There is no explicit stuck test here. If the timeout expires without an interruption, the Fiend enters the leap preparation sequence again, regardless of its physical position. The touch callback is not removed by `demon1_jump10()` and may remain registered during the restarted preparation sequence.

> **🔴 EDITORIAL — EXPERIMENT:** Construct an obstruction scenario in which the Fiend reaches `demon1_jump10()` without completing the leap. Log the registered touch callback and scheduled functions to confirm the delayed restart.

## Interrupting the Leap

The installed touch callback also influences how the Fiend responds to damage. The first condition of `demon1_pain()` in `demon.qc` is:

```c
if (self.touch == Demon_JumpTouch)
	return;
```

The function suppresses its ordinary pain response whenever the leap touch callback is registered. It does not test the animation frame, `attack_state`, or `FL_ONGROUND`. The guard therefore describes a period of callback registration, rather than every state function belonging to the leap behavior sequence.

This is not immunity to damage. Shared damage processing can reduce the Fiend's health, and under the applicable conditions can change its enemy and schedule other behavior before the pain callback is invoked. Fatal damage can end the leap. The ordinary monster path through `Killed()` in `combat.qc` replaces `touch` with `SUB_Null` before invoking the death callback. The death behavior can then replace the leap's scheduled continuation.

## Putting the Leap Together

Consider an illustrative encounter in which the Fiend selects a leap against a visible player. It turns toward the player, invokes the leap behavior entry point, prepares to jump and then assigns its launch velocity. Airborne movement begins during a subsequent engine physics update.

Suppose the Fiend contacts the player at sufficient speed while it lacks floor support and has not acquired the ground flag. The engine invokes `Demon_JumpTouch()`, which attempts damage and leaves the scheduled continuation unchanged. At a subsequent collision, the support check succeeds. The callback is replaced with `SUB_Null` and `demon1_jump11()` is scheduled. Two final leap state functions lead back to running.

![Timeline with separate lanes for scheduled state functions, engine physics updates, two collision callbacks, and the registered touch callback, showing launch and a later support check scheduling the final two leap states.](figures/leap-execution-timeline.svg)

*Figure: Illustrative execution timeline for a leap with separate damage and completion events. Dashed arrows indicate scheduled continuations; the dotted arrow from launch indicates subsequent physics processing. Solid downward arrows represent immediate callback execution on impact; the bottom arrow indicates time. The timing and number of physics updates are not measured, and external interruptions are omitted.*

The Fiend's leap is implemented across several parts of its runtime state. `attack_state` describes a pending attack before the behavior begins. `velocity` and `flags` influence airborne movement, `touch` identifies the collision response, and `think` and `nextthink` determine how the behavior sequence progresses. No single field identifies all aspects of the leap.

## Another Leaping Monster: The Rottweiler

The Rottweiler in `dog.qc` uses nearly the same mechanism. `DogCheckAttack()` prefers melee and otherwise uses `CheckDogJump()` to select a leap. The vertical conditions are identical, but the horizontal distance test accepts only distances from 80 through 150 units, inclusive.

The launch takes place in `dog_leap2()`, which registers `Dog_JumpTouch()`, raises the origin, assigns velocity, and clears `FL_ONGROUND`. The principal differences are in the values used by the two implementations:

| Property | Fiend | Rottweiler |
|---|---:|---:|
| Forward velocity component | 600 | 300 |
| Upward velocity component | 250 | 200 |
| Speed required for damage | Greater than 400 | Greater than 300 |
| Base leap damage | 40–50 | 10–20 |

The velocity and speed values are in game-world units per second. Both monsters use the same floor-support checks in their touch callbacks. When support is sufficient, however, `Dog_JumpTouch()` schedules `dog_run1()` directly rather than a separate completion sequence. The Rottweiler's final airborne state function is self-repeating:

```c
void() dog_leap9	=[	$leap9,		dog_leap9	] {};
```

There is no three-second fallback in this state function. The underlying approach is shared conceptually, although the leap-specific selection, launch, damage and recovery logic is duplicated in monster-specific code rather than implemented through a common jumping function.

## Summary

The Fiend's leap is a missile attack implemented without a projectile entity. Its state functions turn the monster toward its enemy, assign velocity, clear the ground flag and register a touch callback. The engine moves the airborne monster, applying gravity and detecting collisions. QuakeC responds to contact by attempting damage and checking for floor support.

The leap demonstrates how scheduled thinking and event-driven execution work together. A touch callback can replace the scheduled continuation and return the monster to its ordinary behavior without waiting for the original animation sequence to complete. The Fiend remains a stepping entity during its leap; *The Scrag: Flying and Strafing* examines a monster whose ordinary movement is configured for flight.
