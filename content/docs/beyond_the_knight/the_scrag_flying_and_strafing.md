---
title: "The Scrag: Flying and Strafing"
weight: 90
---

# The Scrag: Flying and Strafing

A Scrag can hover above the floor, descend toward a player and move sideways while facing them. It pauses to attack, launching two projectiles in succession, before resuming its movement. These activities require neither a separate flying AI nor a new engine scheduling mechanism.

The GPL QuakeC v1.01 implementation in `wizard.qc` combines flying movement provided by the engine, strafing implemented by `ai_run_slide()`, and movement and attack decisions made by `WizardCheckAttack()` and `WizardAttackFinished()`. Its attack also demonstrates how `Wiz_StartFast()` and `Wiz_FastFire()` use additional entities to perform independently scheduled operations.

## Creating a Flying Monster

The Scrag is identified by the classname `monster_wizard`. Its spawn function, `monster_wizard()` in `wizard.qc`, assigns two familiar properties:

```c
self.solid = SOLID_SLIDEBOX;
self.movetype = MOVETYPE_STEP;
```

`MOVETYPE_STEP` is also used by walking monsters. The difference is established during deferred initialization. After registering the behavior callbacks, the spawn function invokes `flymonster_start()` in `monsters.qc`:

```c
void() flymonster_start =
{
// spread think times so they don't all happen at same time
	self.nextthink = self.nextthink + random()*0.5;
	self.think = flymonster_start_go;
	total_monsters = total_monsters + 1;
};
```

As with the initialization mechanism examined in *Creating and Starting a Monster*, this function schedules a second initialization function and increments the monster count. The important flying-specific operations occur in `flymonster_start_go()`:

```c
self.ideal_yaw = self.angles * '0 1 0';
if (!self.yaw_speed)
	self.yaw_speed = 10;
self.view_ofs = '0 0 25';
self.use = monster_use;

self.flags = self.flags | FL_FLY;
self.flags = self.flags | FL_MONSTER;
```

The function establishes the `FL_FLY` entity flag before attempting `walkmove(0,0)` to check placement. Unlike `walkmonster_start_go()`, it does not invoke `droptofloor()` or deliberately move the monster onto the floor. It also establishes a default yaw speed of 10 degrees per turning operation rather than 20.

The remaining initialization selects the standing or walking behavior using the familiar movement-target lookup and registered behavior callbacks. There is no flying behavior callback: flight changes the interpretation of the ordinary movement requests made by those behaviors.

## How Flying Movement Works

### Remaining Above the Floor

The `FL_FLY` flag affects both engine physics and movement steps. In the Quake implementation of `SV_Physics_Step()` in the GPL engine source (`WinQuake/sv_phys.c`, the non-`QUAKE2` branch), the freefall operations are guarded by the following condition:

```c
if ( ! ((int)ent->v.flags & (FL_ONGROUND | FL_FLY | FL_SWIM) ) )
```

A monster with `FL_FLY` set does not enter this freefall branch. It can remain suspended without floor support while its scheduled thinking continues. This differs from the Fiend's velocity-based airborne movement examined in *The Fiend: Leaping at the Player*.

### Moving Through the Air

The Scrag ordinarily changes position by requesting movement steps through `movetogoal()` or `walkmove()`, rather than by maintaining a flight velocity. Both built-in functions ultimately use `SV_movestep()` in `WinQuake/sv_move.c`, which we examined for grounded movement in *Running and Chasing*.

The following branch of `SV_movestep()` handles flying and swimming monsters before the ordinary grounded movement implementation:

```c
if ( (int)ent->v.flags & (FL_SWIM | FL_FLY) )
{
// try one move with vertical motion, then one without
	for (i=0 ; i<2 ; i++)
	{
		VectorAdd (ent->v.origin, move, neworg);
		enemy = PROG_TO_EDICT(ent->v.enemy);
		if (i == 0 && enemy != sv.edicts)
		{
			dz = ent->v.origin[2] - PROG_TO_EDICT(ent->v.enemy)->v.origin[2];
			if (dz > 40)
				neworg[2] -= 8;
			if (dz < 30)
				neworg[2] += 8;
		}
		trace = SV_Move (ent->v.origin, ent->v.mins, ent->v.maxs, neworg, false, ent);

		if (trace.fraction == 1)
		{
			if ( ((int)ent->v.flags & FL_SWIM) && SV_PointContents(trace.endpos) == CONTENTS_EMPTY )
				return false;	// swim monster left water

			VectorCopy (trace.endpos, ent->v.origin);
			if (relink)
				SV_LinkEdict (ent, true);
			return true;
		}

		if (enemy == sv.edicts)
			break;
	}

	return false;
}
```

The engine constructs a proposed position, performs a collision query using the monster's bounding box, and accepts the resulting position when the trace fraction is 1. No floor-support check is required. The swimming-specific condition is not relevant to the Scrag.

Notice that the first attempt modifies the proposed vertical position when the monster has an enemy. The variable `dz` represents the difference between the monster's and enemy's origins along the vertical axis. The adjustment is based on these origins, not their viewing positions.

| Monster's origin relative to enemy | Vertical adjustment |
|---|---:|
| Less than 30 units above | +8 units |
| 30 to 40 units above, inclusive | None |
| More than 40 units above | −8 units |

![Three side views of a Scrag moving horizontally and rising, remaining level or descending according to the difference between its origin and the enemy's origin.](figures/flying-vertical-adjustment.svg)

*Figure: Vertical adjustment during the first flying movement attempt. The horizontal request is combined with an adjustment of up to eight units along the vertical axis. The diagrams are conceptual, not recorded trajectories.*

If the first attempt fails and the monster has an enemy, the engine attempts the original displacement without the vertical adjustment. If this also fails, the movement step fails. Without an enemy, only the original displacement is attempted.

The adjustment is based on `enemy`, not `goalentity`, and applies even when the horizontal movement request is sideways. It is a fixed displacement per movement attempt, not a vertical velocity or a calculation of an exact flight path. The monster-specific code need not calculate how to rise or descend toward the enemy.

> **🔴 EDITORIAL — EXPERIMENT:** Record the requested and actual displacement of a Scrag with an enemy at different heights. Repeat near a ceiling to demonstrate the second, unadjusted movement attempt.

## Pursuing and Strafing

The Scrag has two movement behavior sequences used while hunting. The following representative state functions from `wizard.qc` use the forward-flight and hovering animation frames, respectively:

```c
void()	wiz_run2	=[	$fly2,		wiz_run3	] {ai_run(16);};
void()	wiz_side2	=[	$hover2,		wiz_side3	] {ai_run(8);};
```

| Behavior sequence | Animation frames | Requested movement distance |
|---|---|---:|
| `wiz_run1()`–`wiz_run14()` | `fly1`–`fly14` | 16 |
| `wiz_side1()`–`wiz_side8()` | `hover1`–`hover8` | 8 |

Both sequences invoke `ai_run()`. The animation frames differ, as does the requested movement distance, but neither sequence explicitly specifies whether the monster should move toward its enemy or sideways. That decision depends on the `attack_state` entity field.

The field was introduced in *The Ogre: Choosing Between Attacks* as a means of retaining a selected attack while turning toward an enemy. For the Scrag, it also distinguishes ordinary goal-directed movement (`AS_STRAIGHT`) from strafing (`AS_SLIDING`). The relevant part of `ai_run()` in `ai.qc`, after pending attack handling, is:

```c
	if (CheckAnyAttack ())
		return;					// beginning an attack

	if (self.attack_state == AS_SLIDING)
	{
		ai_run_slide ();
		return;
	}

// head straight in
	movetogoal (dist);		// done in C code...
```

The shared monster AI first considers selecting an attack. If `CheckAnyAttack()` returns false, it invokes `ai_run_slide()` when `attack_state` is `AS_SLIDING`. Otherwise it invokes `movetogoal()`.

The name `AS_STRAIGHT` does not imply a geometrically straight trajectory: the engine's goal-directed movement may attempt other directions to avoid obstructions. Similarly, an animation frame associated with hovering does not itself cause strafing. The movement decision and the animation sequence are distinct parts of the monster's runtime state.

## Moving Sideways While Facing the Enemy

The shared monster AI function `ai_run_slide()` in `ai.qc` implements strafing:

```c
void() ai_run_slide =
{
	local float	ofs;

	self.ideal_yaw = enemy_yaw;
	ChangeYaw ();
	if (self.lefty)
		ofs = 90;
	else
		ofs = -90;

	if (walkmove (self.ideal_yaw + ofs, movedist))
		return;

	self.lefty = 1 - self.lefty;

	walkmove (self.ideal_yaw - ofs, movedist);
};
```

The first two statements establish the desired yaw toward the enemy and turn the monster toward it. The current yaw can still differ from the desired yaw when `ChangeYaw()` returns. The movement direction is calculated independently by adding or subtracting 90 degrees from the desired yaw.

The `lefty` entity field retains the preferred side: a nonzero value selects the positive offset and zero selects the negative offset. The distance is taken from `movedist`, a shared global assigned by `ai_run()` from its argument. This is ordinarily 8 units during the Scrag's strafing behavior sequence.

![Top view showing an enemy ahead, the desired yaw toward the enemy, a different current yaw and perpendicular movement directions selected by lefty.](figures/facing-and-strafe-vectors.svg)

*Figure: Strafing separates orientation from movement direction. The two horizontal movement directions are perpendicular to enemy yaw, even if the Scrag has not yet turned to face its enemy.*

The separation is possible because `walkmove()` accepts a movement yaw without assigning it as the entity's orientation. Its engine implementation, `PF_walkmove()` in `WinQuake/pr_cmds.c`, constructs the displacement as follows:

```c
yaw = yaw*M_PI*2 / 360;

move[0] = cos(yaw)*dist;
move[1] = sin(yaw)*dist;
move[2] = 0;
```

It passes the vector to `SV_movestep()`. Unlike the goal-directed movement path through `SV_StepDirection()`, this operation does not turn the monster toward the requested movement direction. The flying branch can still add vertical displacement.

If the first `walkmove()` succeeds, `ai_run_slide()` returns. Otherwise it reverses `lefty` and attempts movement in the opposite direction. The new preference is retained even if the second attempt fails. There is no random choice of side in this function.

![Two overhead panels showing a failed strafe toward a wall, followed by reversal of the preferred side and a movement attempt in the opposite direction.](figures/strafe-direction-reversal.svg)

*Figure: Reversing the preferred strafing direction after a failed movement step. The example assumes that the opposite direction is unobstructed.*

Because enemy yaw is recalculated during `ai_run()`, successive sideways movement requests can produce approximately circling movement around a stationary enemy. However, the code does not maintain an exact radius. An unobstructed finite perpendicular step increases horizontal distance from a stationary enemy, and both collision checks and movement of the enemy can change the resulting trajectory.

> **🔴 EDITORIAL — EXPERIMENT:** Trace the Scrag's origins, enemy yaw and `lefty` during strafing in an open area, then repeat beside a wall. Plot the actual trajectory and compare it with the conceptual movement directions.

## Deciding Whether to Pursue, Strafe or Attack

`CheckAnyAttack()` in `ai.qc` dispatches to `WizardCheckAttack()` for the classname `monster_wizard`. Unlike an attack selector that only decides whether to begin an attack, this function also changes the movement behavior. Here is its implementation in `wizard.qc`:

```c
float()	WizardCheckAttack =
{
	local vector	spot1, spot2;
	local entity	targ;
	local float		chance;

	if (time < self.attack_finished)
		return FALSE;
	if (!enemy_vis)
		return FALSE;

	if (enemy_range == RANGE_FAR)
	{
		if (self.attack_state != AS_STRAIGHT)
		{
			self.attack_state = AS_STRAIGHT;
			wiz_run1 ();
		}
		return FALSE;
	}

	targ = self.enemy;

// see if any entities are in the way of the shot
	spot1 = self.origin + self.view_ofs;
	spot2 = targ.origin + targ.view_ofs;

	traceline (spot1, spot2, FALSE, self);

	if (trace_ent != targ)
	{	// don't have a clear shot, so move to a side
		if (self.attack_state != AS_STRAIGHT)
		{
			self.attack_state = AS_STRAIGHT;
			wiz_run1 ();
		}
		return FALSE;
	}

	if (enemy_range == RANGE_MELEE)
		chance = 0.9;
	else if (enemy_range == RANGE_NEAR)
		chance = 0.6;
	else if (enemy_range == RANGE_MID)
		chance = 0.2;
	else
		chance = 0;

	if (random () < chance)
	{
		self.attack_state = AS_MISSILE;
		return TRUE;
	}

	if (enemy_range == RANGE_MID)
	{
		if (self.attack_state != AS_STRAIGHT)
		{
			self.attack_state = AS_STRAIGHT;
			wiz_run1 ();
		}
	}
	else
	{
		if (self.attack_state != AS_SLIDING)
		{
			self.attack_state = AS_SLIDING;
			wiz_side1 ();
		}
	}

	return FALSE;
};
```

The function first checks the attack cooldown and line-of-sight visibility. If either check fails, it returns without explicitly changing the attack state. An already strafing Scrag can therefore continue to strafe during its cooldown. `CheckAnyAttack()` also checks visibility before dispatching to this function.

If the enemy is at far range, the selector changes the attack state to `AS_STRAIGHT` if necessary and immediately invokes `wiz_run1()`. It does the same when the attack path trace fails to hit the enemy. Despite the comment about moving to a side, this branch selects ordinary goal-directed movement, not `AS_SLIDING`.

If these checks pass, the selector uses the range category to determine the chance of choosing a missile attack:

| Range category | Viewing-position distance | Chance per eligible random test |
|---|---:|---:|
| `RANGE_MELEE` | Less than 120 | 90% |
| `RANGE_NEAR` | 120 to less than 500 | 60% |
| `RANGE_MID` | 500 to less than 1,000 | 20% |
| `RANGE_FAR` | 1,000 or more | Not tested |

A successful random test establishes `AS_MISSILE` and returns true. This selects a pending missile attack rather than invoking the missile behavior callback immediately. If the random test fails at mid range, the selector establishes ordinary pursuit; at melee or near range, it establishes strafing. In either case, the corresponding behavior entry point is invoked only if the attack state changes.

```mermaid
flowchart TD
    accTitle: Scrag attack selection
    accDescr: Cooldown and visibility are checked first. Far range or a blocked attack path selects straight movement. A successful random test selects a pending missile attack; otherwise mid range selects straight movement and closer ranges select strafing.
    A[WizardCheckAttack] --> B{Cooldown active<br/>or enemy not visible?}
    B -->|Yes| R[Return FALSE]
    B -->|No| C{Far range or<br/>trace_ent != enemy?}
    C -->|Yes| S[Select AS_STRAIGHT]
    C -->|No| D[Determine range-based chance]
    D --> E{Random test succeeds?}
    E -->|Yes| M[Set AS_MISSILE<br/>Return TRUE]
    E -->|No| F{Mid range?}
    F -->|Yes| S
    F -->|No| L[Select AS_SLIDING]
    S --> G[If changed: assign state<br/>and call wiz_run1]
    L --> H[If changed: assign state<br/>and call wiz_side1]
    G --> R
    H --> R
```

*Figure: Control flow in `WizardCheckAttack()`, combining the far-range and obstructed-path branches. Solid arrows denote the order of operations within the function, not scheduled continuations. Nested calls are not expanded.*

These decisions explain why the Scrag tends to approach from a distance, then either attack or move sideways at closer range. There is no explicit calculation of a preferred distance to maintain. The probabilities apply to individual eligible evaluations, not to an entire encounter or a fixed time interval.

### Changing Behavior Immediately

The calls to `wiz_run1()` and `wiz_side1()` in the selector are immediate function calls. Each selects an animation frame, establishes a default continuation and calls `ai_run()` again. For example, the transition from the running behavior sequence to strafing can produce the following call sequence:

```mermaid
flowchart TD
    accTitle: Nested running logic during a transition to strafing
    accDescr: A running state invokes shared AI, which invokes the Scrag attack selector. The selector immediately calls the first strafing state, which invokes shared AI again.
    A["wiz_run2()"] --> B["ai_run(16)"]
    B --> C["CheckAnyAttack()"]
    C --> D["WizardCheckAttack()"]
    D -->|Assign AS_SLIDING| E["wiz_side1()"]
    E --> F["ai_run(8)"]
    E -.-> G["wiz_side2()"]
```

*Figure: Illustrative immediate call chain during a transition to strafing. The solid arrows denote immediate calls; the dashed arrow denotes the default scheduled continuation of `wiz_side1()`, which further logic can replace.*

The nested invocation may perform another attack-selection evaluation and movement attempt before the original invocation returns. It also overwrites the shared global `movedist`. When the original invocation resumes, it can make another movement request according to the now-current attack state. This is another reason not to equate one invocation of a state function with one movement step.

> **🔴 EDITORIAL — EXPERIMENT:** Trace nested invocations of `ai_run()` during movement behavior changes and record the resulting movement attempts. Determine when multiple attempts occur in a single think invocation.

## Beginning a Missile Attack

When the attack state is `AS_MISSILE`, `ai_run()` invokes `ai_run_missile()` instead of performing ordinary movement. As examined in *The Ogre: Choosing Between Attacks*, that function turns toward the enemy, tests `FacingIdeal()` and, when sufficiently aligned, calls the registered missile behavior callback. It then assigns `AS_STRAIGHT` to `attack_state`.

The Scrag registers `Wiz_Missile()` as its missile behavior callback. The function in `wizard.qc` immediately invokes `wiz_fast1()`. The ten state functions forming the attack behavior sequence are:

```c
void()	wiz_fast1	=[	$magatt1,		wiz_fast2	] {ai_face();Wiz_StartFast();};
void()	wiz_fast2	=[	$magatt2,		wiz_fast3	] {ai_face();};
void()	wiz_fast3	=[	$magatt3,		wiz_fast4	] {ai_face();};
void()	wiz_fast4	=[	$magatt4,		wiz_fast5	] {ai_face();};
void()	wiz_fast5	=[	$magatt5,		wiz_fast6	] {ai_face();};
void()	wiz_fast6	=[	$magatt6,		wiz_fast7	] {ai_face();};
void()	wiz_fast7	=[	$magatt5,		wiz_fast8	] {ai_face();};
void()	wiz_fast8	=[	$magatt4,		wiz_fast9	] {ai_face();};
void()	wiz_fast9	=[	$magatt3,		wiz_fast10	] {ai_face();};
void()	wiz_fast10	=[	$magatt2,		wiz_run1	] {ai_face();SUB_AttackFinished(2);WizardAttackFinished ();};
```

The sequence selects six distinct animation frames, progressing from `magatt1` to `magatt6` and then back to `magatt2`. Each state function invokes `ai_face()` to turn toward the enemy. None requests ordinary pursuit or strafing movement.

Notice that none directly fires a projectile. Instead, the first state function invokes `Wiz_StartFast()`, which schedules both firing operations. The final state function establishes an attack cooldown and selects the continuation.

## Scheduling Delayed Shots

A monster has one `think` field and one `nextthink` field. During its attack behavior sequence, the Scrag uses them to advance its animation and turn toward the enemy. How can it also schedule two separate firing operations?

The function `Wiz_StartFast()` in `wizard.qc` creates two additional entities:

```c
void() Wiz_StartFast =
{
	local	entity	missile;

	sound (self, CHAN_WEAPON, "wizard/wattack.wav", 1, ATTN_NORM);
	self.v_angle = self.angles;
	makevectors (self.angles);

	missile = spawn ();
	missile.owner = self;
	missile.nextthink = time + 0.6;
	setsize (missile, '0 0 0', '0 0 0');
	setorigin (missile, self.origin + '0 0 30' + v_forward*14 + v_right*14);
	missile.enemy = self.enemy;
	missile.nextthink = time + 0.8;
	missile.think = Wiz_FastFire;
	missile.movedir = v_right;

	missile = spawn ();
	missile.owner = self;
	missile.nextthink = time + 1;
	setsize (missile, '0 0 0', '0 0 0');
	setorigin (missile, self.origin + '0 0 30' + v_forward*14 + v_right* -14);
	missile.enemy = self.enemy;
	missile.nextthink = time + 0.3;
	missile.think = Wiz_FastFire;
	missile.movedir = VEC_ORIGIN - v_right;
};
```

Despite the local variable name `missile`, neither of these entities is a projectile. Each stores information for a future firing operation:

| Entity field | Retained information |
|---|---|
| `owner` | Reference to the Scrag |
| `enemy` | Reference to the enemy at attack initiation |
| `origin` | Position from which to fire |
| `movedir` | Sideways direction associated with that position |
| `think` | Function to execute (`Wiz_FastFire`) |
| `nextthink` | Scheduled execution time |

The first entity is positioned using the Scrag's forward vector and right vector; the second is positioned on the opposite side. Both positions are offset 30 units upward in world coordinates and 14 units along the forward vector. The lateral offsets are 14 units in opposite directions.

![Overhead geometry of two delayed firing entities offset fourteen units forward and fourteen units to either side, with a side view showing the thirty-unit vertical offset.](figures/delayed-firing-positions.svg)

*Figure: Positions of the two entities at attack initiation, illustrated for a level Scrag. The left-side entity is scheduled to fire first, at 0.3 seconds, and the right-side entity at 0.8 seconds.*

Both entities receive two assignments to `nextthink`, but only the final assignment to each field is retained. The entity created first is scheduled for 0.8 seconds after attack initiation; the entity created second is scheduled for 0.3 seconds afterward. Creation order therefore differs from the nominal scheduled execution order.

The entities have no assigned model or velocity. The engine clears the entity fields of newly allocated edicts (`ED_ClearEdict()` in `WinQuake/pr_edict.c`), so these entities retain the zero-valued movement type `MOVETYPE_NONE` and solidity `SOLID_NOT`. The implementation of `SV_Physics_None()` in `WinQuake/sv_phys.c` nevertheless invokes `SV_RunThink()`. An entity need not move, be visible or be solid to perform scheduled thinking.

## Firing the Projectiles

The engine invokes `Wiz_FastFire()` when one of the additional entities reaches its scheduled think time. The complete function in `wizard.qc` is:

```c
void() Wiz_FastFire =
{
	local vector		vec;
	local vector		dst;

	if (self.owner.health > 0)
	{
		self.owner.effects = self.owner.effects | EF_MUZZLEFLASH;

		makevectors (self.enemy.angles);
		dst = self.enemy.origin - 13*self.movedir;

		vec = normalize(dst - self.origin);
		sound (self, CHAN_WEAPON, "wizard/wattack.wav", 1, ATTN_NORM);
		launch_spike (self.origin, vec);
		newmis.velocity = vec*600;
		newmis.owner = self.owner;
		newmis.classname = "wizspike";
		setmodel (newmis, "progs/w_spike.mdl");
		setsize (newmis, VEC_ORIGIN, VEC_ORIGIN);
	}

	remove (self);
};
```

### Entity Context

During `Wiz_StartFast()`, `self` represents the Scrag. Calling `spawn()` does not change that context. During `Wiz_FastFire()`, however, `self` represents the additional entity whose scheduled function is being executed. The engine establishes this context in `SV_RunThink()`.

The first condition in `Wiz_FastFire()` therefore tests the health of `self.owner`, the Scrag. If the owner is alive, the function plays the firing effects and creates a projectile. Regardless of the outcome, it removes the additional entity at the end of the function.

### Aiming From a Retained Position

The destination of the shot is calculated at firing time as `self.enemy.origin - 13*self.movedir`. The firing position and sideways direction were established at attack initiation, but the origin of the retained enemy is read when the shot is fired. The two projectiles can therefore aim toward different enemy positions.

The destination is offset 13 units in the direction opposite the stored sideways direction. The normalized direction from the retained firing position to this destination is passed to `launch_spike()`. The code does not predict where the enemy will be when the projectile arrives. Although it invokes `makevectors(self.enemy.angles)`, none of the resulting orientation vectors is used in this direction calculation.

![Top view of the two firing positions and the opposite lateral offsets from a stationary enemy's origin, producing crossing projectile directions.](figures/projectile-aiming.svg)

*Figure: The offset firing destinations for a stationary enemy directly ahead at both firing times. The arrows represent projectile directions, not simultaneous shots or guaranteed impacts. The vertical dimension is omitted.*

### Creating the Actual Projectile

The shared function `launch_spike()` in `weapons.qc` creates a separate projectile entity and stores its reference in the shared global `newmis`. It establishes `MOVETYPE_FLYMISSILE`, `SOLID_BBOX`, `spike_touch()` as the touch callback, an initial velocity and scheduled removal after six seconds. `Wiz_FastFire()` then changes its speed from 1,000 to 600 units per second, assigns the Scrag-specific model and classname, and replaces the projectile's owner.

The owner assignment is significant. Inside `launch_spike()`, the original assignment is:

```c
newmis.owner = self;
```

Here, `self` is the additional entity rather than the Scrag. `Wiz_FastFire()` corrects the owner reference with `newmis.owner = self.owner`. The projectile can then ignore contact with the Scrag, and `spike_touch()` can attribute damage to it:

```c
T_Damage (other, self, self.owner, 9);
```

The projectile is the inflictor, and its owner is the attacker. The shared collision and damage mechanisms work as examined in *The Ogre: Throwing a Grenade* and *Taking Damage and Feeling Pain*.

```mermaid
flowchart TD
    accTitle: Entity relationships during a delayed firing operation
    accDescr: The thinking entity references the Scrag as owner and its retained enemy. The newmis global refers to the newly created projectile. The projectile owner is corrected to refer to the Scrag before the thinking entity removes itself.
    A["Additional entity<br/>self in Wiz_FastFire"] -->|owner| W[Scrag]
    A -->|enemy| E[Retained enemy]
    N["newmis global"] --> P[Projectile]
    P -->|owner after correction| W
```

*Figure: Entity references during `Wiz_FastFire()`, after the projectile owner is corrected and before the thinking entity removes itself. Arrows denote references, not function calls.*

| Function | Entity represented by `self` |
|---|---|
| `wiz_fast1()`, `Wiz_StartFast()` | Scrag |
| `Wiz_FastFire()`, `launch_spike()` | Additional entity |
| `spike_touch()` | Projectile |

The firing entity removes itself after performing its only operation. The projectile and the Scrag remain separate entities with their own runtime state.

## Coordinating Animation and Delayed Firing

The three thinking entities now operate independently. Assuming an uninterrupted attack with nominal 0.1-second state-function intervals, the following operations are scheduled relative to the invocation of `wiz_fast1()`:

| Relative time (seconds) | Operation |
|---:|---|
| 0.0 | Begin attack; create both additional entities |
| 0.1–0.8 | Continue through `wiz_fast2()`–`wiz_fast9()` |
| 0.3 | Left-side entity fires and removes itself |
| 0.8 | Right-side entity fires and removes itself |
| 0.9 | `wiz_fast10()` establishes cooldown and selects continuation |
| 1.0 | Selected movement behavior resumes |

```mermaid
sequenceDiagram
    accTitle: Independently scheduled firing operations
    accDescr: The Scrag starts an attack and creates two additional entities. The engine invokes the firing functions at nominal times 0.3 and 0.8 seconds while the Scrag continues its attack sequence.
    participant E as Engine
    participant W as Scrag
    participant L as Left entity
    participant R as Right entity
    E-->>W: t = 0: wiz_fast1()
    W->>W: Wiz_StartFast()
    W->>R: Create, think = Wiz_FastFire<br/>nextthink = t + 0.8
    W->>L: Create, think = Wiz_FastFire<br/>nextthink = t + 0.3
    E-->>W: wiz_fast2(), wiz_fast3()
    E-->>L: t + 0.3: Wiz_FastFire()
    L->>L: launch_spike() then remove(self)
    E-->>W: wiz_fast4() … wiz_fast8()
    E-->>R: t + 0.8: Wiz_FastFire()
    R->>R: launch_spike() then remove(self)
    E-->>W: wiz_fast9(), wiz_fast10()
    E-->>W: t + 1.0: selected continuation
```

*Figure: Nominal delayed firing sequence. Solid arrows denote immediate execution, including entity creation and field assignment; dashed arrows denote engine invocation of scheduled functions. Calls at coincident times are grouped for clarity, not shown in a guaranteed engine processing order. Firing assumes a living owner.*

The monster does not count animation frames to decide when to fire. The additional entities retain their own scheduled functions even if the monster's continuation is replaced. For example, if a pain callback interrupts the attack behavior sequence, an already scheduled shot can still be fired provided the owner remains alive. If the owner is killed, the health check ordinarily prevents any remaining scheduled shots from being fired.

> **🔴 EDITORIAL — EXPERIMENT:** Interrupt an attack between the firing times with nonfatal damage that invokes the pain behavior, and again with fatal damage. Record which scheduled functions execute and whether they create projectiles. Confirm the nominal timing against actual engine processing.

## Finishing the Attack

The final state function, `wiz_fast10()`, invokes `SUB_AttackFinished(2)`. As examined in *The Grunt: Shooting at the Player*, this shared function establishes the ordinary attack cooldown, here two seconds after the final state function executes (except on Nightmare difficulty, when it does not update `attack_finished`).

The state function then calls `WizardAttackFinished()` in `wizard.qc`:

```c
float()	WizardAttackFinished =
{
	if (enemy_range >= RANGE_MID || !enemy_vis)
	{
		self.attack_state = AS_STRAIGHT;
		self.think = wiz_run1;
	}
	else
	{
		self.attack_state = AS_SLIDING;
		self.think = wiz_side1;
	}
};
```

The function selects ordinary pursuit when the range category is mid or far, or when the enemy is not visible. Otherwise it selects strafing. Unlike `WizardCheckAttack()`, it does not immediately invoke the movement behavior entry point. It establishes the attack state and assigns the continuation to `think`, retaining the scheduled time established by `wiz_fast10()`.

There is an important qualification: `enemy_range` and `enemy_vis` are shared globals ordinarily calculated by `ai_run()`. The attack state functions call `ai_face()`, which does not update those globals. `WizardAttackFinished()` therefore uses values that may no longer describe this Scrag's enemy, including values established by another monster. This is a source-level limitation, not evidence by itself of a particular observed gameplay problem.

> **🔴 EDITORIAL — EXPERIMENT:** Record `enemy_range` and `enemy_vis` at attack completion and compare them with fresh calculations for the Scrag. Repeat with other active monsters to determine how often their AI changes the selected continuation.

## Attack and Movement Behaviors

The relationship between movement decisions and the attack behavior can be summarized using a conceptual state machine. The nodes pair high-level behavior with relevant attack-state values rather than representing one explicit enumeration.

```mermaid
flowchart TD
    accTitle: Scrag movement and attack behavior transitions
    accDescr: Pursuing and strafing can each select a pending missile attack. The missile callback begins the attack behavior when facing is sufficient. Finishing the attack schedules either pursuing or strafing.
    P["Pursuing<br/>AS_STRAIGHT<br/>wiz_run states"]
    S["Strafing<br/>AS_SLIDING<br/>wiz_side states"]
    M["Pending missile attack<br/>AS_MISSILE"]
    A["Executing attack<br/>wiz_fast states"]
    P -->|Near or melee, random test fails| S
    S -->|Far, blocked path or mid-range failure| P
    P -->|Attack selected| M
    S -->|Attack selected| M
    M -->|FacingIdeal succeeds| A
    A -.->|Straight continuation| P
    A -.->|Sliding continuation| S
```

*Figure: Conceptual hunting and attack transitions. Solid arrows represent immediate decisions or behavior changes; dashed arrows represent continuations selected by `WizardAttackFinished()`. Cooldown and visibility eligibility, nested calls, pain and death interruptions are omitted. This is not a complete runtime state-transition graph.*

`AS_MISSILE` represents a pending attack, not the executing attack behavior sequence: `ai_run_missile()` resets it to `AS_STRAIGHT` after invoking the missile behavior callback. Likewise, the registered running behavior callback remains `wiz_run1()` even while the Scrag is strafing. The state functions, attack state and registered callbacks describe different aspects of the implementation.

## Summary

The Scrag uses the ordinary monster movement interface with `FL_FLY` to move without floor support and adjust its height relative to an enemy. Shared monster AI implements strafing by turning toward enemy yaw while requesting movement perpendicular to it. The Scrag-specific attack selector coordinates these movement choices with its attack state and behavior sequences.

Its missile attack demonstrates another use of the entity architecture: additional entities can retain information and perform independently scheduled operations without representing visible objects. In *The Vore: Homing Projectiles*, we will examine a projectile that uses its own scheduled thinking not merely to initiate an operation, but to repeatedly adjust its movement.

