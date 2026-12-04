---
title: "Running and Chasing"
weight: 130
---

# Running and Chasing

A Knight has noticed the player and begun to hunt. It runs across the room, turns as the player retreats, and may continue pursuing after the player disappears around a corner. If it reaches the player, it can interrupt its running animation and begin swinging its sword.

In the previous chapter, we examined how `HuntTarget()` prepares a monster to hunt. Here we follow the execution of the Knight's running behavior itself. We will see how the running state functions repeatedly invoke shared monster AI, how the AI decides whether to continue pursuing an enemy, and how the engine attempts to move the monster through the physical game world.

The distinction between these responsibilities is important. The Knight's running animation is defined in `knight.qc`, the decision to continue pursuing is made primarily in `ai.qc`, and much of the actual movement is implemented in the engine.

## From Hunting to Running

Recall the shared `HuntTarget()` function in `ai.qc`:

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

The monster already has an enemy when this function is invoked. It assigns that enemy as its movement goal, calculates a desired yaw toward the enemy's current origin, and schedules its registered running behavior callback for execution. It does not call that callback immediately.

For the Knight, the callback was registered in `monster_knight()` in `knight.qc`:

```c
self.th_run = knight_run1;
```

When the scheduled function executes, the Knight begins its running behavior sequence. Its `enemy` and `goalentity` fields identify the same entity, whereas its `movetarget` may still identify a patrol point from earlier in the encounter.

Hunting is the high-level behavior of pursuing an established enemy. Running is the principal behavior sequence through which the Knight performs that activity. A running animation frame alone tells us very little about what the monster will actually do when the associated state function executes.

## The Running Behavior Sequence

### Running State Functions

The Knight's running behavior sequence consists of eight state functions in `knight.qc`:

```c
void()	knight_run1	=[	$runb1,		knight_run2	] {
if (random() < 0.2)
	sound (self, CHAN_VOICE, "knight/idle.wav", 1,  ATTN_IDLE);
ai_run(16);};
void()	knight_run2	=[	$runb2,		knight_run3	] {ai_run(20);};
void()	knight_run3	=[	$runb3,		knight_run4	] {ai_run(13);};
void()	knight_run4	=[	$runb4,		knight_run5	] {ai_run(7);};
void()	knight_run5	=[	$runb5,		knight_run6	] {ai_run(16);};
void()	knight_run6	=[	$runb6,		knight_run7	] {ai_run(20);};
void()	knight_run7	=[	$runb7,		knight_run8	] {ai_run(14);};
void()	knight_run8	=[	$runb8,		knight_run1	] {ai_run(6);};
```

Each state function selects one of the eight running animation frames, establishes a default continuation and invokes `ai_run()` with a requested movement distance. The final state function establishes `knight_run1()` as its default continuation, forming a loop.

The first state function additionally has an approximately 20 percent chance of requesting playback of `knight/idle.wav`. This is the same sound resource used in the walking behavior sequence. It is distinct from the sight sound played when an enemy is acquired.

```mermaid
flowchart TD
    R1["knight_run1(): ai_run(16)"] -.-> R2["knight_run2(): ai_run(20)"]
    R2 -.-> R3["knight_run3(): ai_run(13)"]
    R3 -.-> R4["knight_run4(): ai_run(7)"]
    R4 -.-> R5["knight_run5(): ai_run(16)"]
    R5 -.-> R6["knight_run6(): ai_run(20)"]
    R6 -.-> R7["knight_run7(): ai_run(14)"]
    R7 -.-> R8["knight_run8(): ai_run(6)"]
    R8 -.-> R1
```

*Figure 1: The Knight's running behavior sequence. Dashed arrows represent default continuations. Each state function selects its corresponding running animation frame and immediately invokes the shared running function. Possible interruptions are omitted.*

Notice that the Knight does not make a pursuit decision once per complete running animation sequence. It invokes the shared running function every time a running state function executes. Under the ordinary 0.1-second scheduling interval, this gives it approximately ten opportunities per second to reconsider its actions while running.

### Requested Movement Distances

The arguments supplied to `ai_run()` vary throughout the running behavior sequence.

![Bar chart of the eight requested running movement distances, with a mean of 14 units.](figures/running-distances.png)

*Figure 2: Requested movement distances associated with the eight running state functions. The dashed line indicates the mean distance of 14 game-world units.*

The requested movement distances sum to 112 game-world units. At the default scheduling interval, eight state functions occupy a nominal cycle of 0.8 seconds, giving a nominal movement rate of 140 units per second.

We can compare these values with those calculated for the walking behavior sequence.

| Property | Walking | Running |
|---|---:|---:|
| State functions | 14 | 8 |
| Nominal cycle duration (seconds) | 1.4 | 0.8 |
| Total requested distance (units) | 43 | 112 |
| Mean requested distance (units) | 3.07 | 14 |
| Nominal movement rate (units/second) | 30.71 | 140 |

On this basis, running is approximately 4.56 times faster than walking. These are nominal rates derived from the state functions, not measured movement speeds. They assume uninterrupted execution at the default interval, that each state function reaches its ordinary movement request, and that the requested movement is retained. Turning, obstacles and changes in behavior can reduce actual progress; changes in elevation can alter the magnitude of displacement.

The variation in movement distance within the sequence is also interesting. The values may have been chosen to coordinate movement through the game world with the apparent movement of the Knight's legs. We cannot establish that relationship from the state functions alone.

> **🔴 EDITORIAL — EXPERIMENT:** Measure the Knight's actual displacement over uninterrupted walking and running cycles on flat, unobstructed ground. Compare the movement requests with the positions of the feet in the original model frames to investigate whether the variation in distance corresponds to the running poses.

> **🔴 EDITORIAL — SOURCE:** Figure 3 is intentionally missing. Obtain `progs/knight.mdl` from an appropriate game asset source, render the eight `runb` poses at a consistent angle and scale, verify the correspondence with the QuakeC frame declarations, and check permission to reproduce the model artwork.

*Figure 3: The eight poses of the Knight's running animation sequence, with their corresponding requested movement distances of 16, 20, 13, 7, 16, 20, 14 and 6 units.*

## The Shared Running Function

The shared monster AI function `ai_run()` is defined in `ai.qc`. Its name might suggest that it simply moves a running monster, but it is responsible for much more. Here is the complete function:

```c
void(float dist) ai_run =
{
	local	vector	delta;
	local	float	axis;
	local	float	direct, ang_rint, ang_floor, ang_ceil;

	movedist = dist;
// see if the enemy is dead
	if (self.enemy.health <= 0)
	{
		self.enemy = world;
	// FIXME: look all around for other targets
		if (self.oldenemy.health > 0)
		{
			self.enemy = self.oldenemy;
			HuntTarget ();
		}
		else
		{
			if (self.movetarget)
				self.th_walk ();
			else
				self.th_stand ();
			return;
		}
	}

	self.show_hostile = time + 1;		// wake up other monsters

// check knowledge of enemy
	enemy_vis = visible(self.enemy);
	if (enemy_vis)
		self.search_time = time + 5;

// look for other coop players
	if (coop && self.search_time < time)
	{
		if (FindTarget ())
			return;
	}

	enemy_infront = infront(self.enemy);
	enemy_range = range(self.enemy);
	enemy_yaw = vectoyaw(self.enemy.origin - self.origin);

	if (self.attack_state == AS_MISSILE)
	{
//dprint ("ai_run_missile\n");
		ai_run_missile ();
		return;
	}
	if (self.attack_state == AS_MELEE)
	{
//dprint ("ai_run_melee\n");
		ai_run_melee ();
		return;
	}

	if (CheckAnyAttack ())
		return;					// beginning an attack

	if (self.attack_state == AS_SLIDING)
	{
		ai_run_slide ();
		return;
	}

// head straight in
	movetogoal (dist);		// done in C code...
};
```

The function begins by copying its argument `dist` into the shared global variable `movedist`. This makes the requested movement distance available to other functions, such as `ai_run_slide()`, without passing it as an argument. The Knight's ordinary pursuit movement instead passes the original parameter `dist` directly to `movetogoal()`.

Most of the function is concerned with deciding whether that movement request should be made at all. It checks the enemy, updates information about the enemy, and processes attack-related decisions before reaching the final call.

```mermaid
flowchart TD
    A["ai_run(dist): movedist = dist"] --> B{"Enemy health is zero or less?"}
    B -->|Yes| C["enemy = world"]
    C --> D{"oldenemy.health > 0?"}
    D -->|Yes| E["Restore oldenemy; HuntTarget()"]
    D -->|No| F{"movetarget exists?"}
    F -->|Yes| G["th_walk(); return"]
    F -->|No| H["th_stand(); return"]
    B -->|No| I["Refresh show_hostile; evaluate enemy_vis"]
    E --> I
    I --> J{"Enemy visible?"}
    J -->|Yes| K["search_time = time + 5"]
    J -->|No| L{"coop and search deadline expired?"}
    K --> L
    L -->|Yes| M{"FindTarget() succeeds?"}
    M -->|Yes| N["Return"]
    L -->|No| O["Calculate enemy_infront, enemy_range, enemy_yaw"]
    M -->|No| O
    O --> P{"AS_MISSILE?"}
    P -->|Yes| Q["ai_run_missile(); return"]
    P -->|No| R{"AS_MELEE?"}
    R -->|Yes| S["ai_run_melee(); return"]
    R -->|No| T{"CheckAnyAttack() succeeds?"}
    T -->|Yes| N
    T -->|No| U{"AS_SLIDING?"}
    U -->|Yes| V["ai_run_slide(); return"]
    U -->|No| W["movetogoal(dist); return"]
    classDef other fill:#eeeeee,stroke:#888888,color:#333333
    class P,Q,R,S,U,V other
```

*Figure 4: Control flow through `ai_run()`. Solid arrows in this flowchart represent control flow, not scheduled continuations. Shaded branches are not ordinarily used by the Knight.*

We will examine the function in the order its statements execute, beginning with the condition of the current enemy.

## Checking the Enemy

The first decision in `ai_run()` examines the health of the monster's current enemy.

```c
if (self.enemy.health <= 0)
{
	self.enemy = world;
// FIXME: look all around for other targets
	if (self.oldenemy.health > 0)
	{
		self.enemy = self.oldenemy;
		HuntTarget ();
	}
	else
	{
		if (self.movetarget)
			self.th_walk ();
		else
			self.th_stand ();
		return;
	}
}
```

If the enemy has no remaining health, the monster clears its enemy reference by assigning `world` to `self.enemy`. This does not remove the former enemy entity from the game world. It changes which entity the monster identifies as its opponent.

The subsequent action depends on the previous enemy and movement target retained by the monster.

### Recovering a Previous Enemy

The monster's `oldenemy` entity field can retain a reference to a previous enemy. In `T_Damage()` in `combat.qc`, the damage-processing logic can save a current player enemy in this field before assigning a different enemy.

Imagine that a Knight is pursuing a player when another monster damages it. Under appropriate conditions, the Knight redirects its hostility toward the attacking monster. If that opponent subsequently dies, the Knight can resume hunting the player, provided the player still has positive health.

This is the purpose of the first branch of the enemy-death handling code. The monster copies `oldenemy` into `enemy` and immediately invokes `HuntTarget()`. It does not clear the `oldenemy` field after restoring the reference.

Notice that there is no return statement following the call to `HuntTarget()`. The function establishes a new movement goal and desired yaw, schedules the running behavior callback, and invokes `SUB_AttackFinished(1)`. The latter resets the refire counter and, outside nightmare difficulty, establishes an attack cooldown. This does not necessarily prevent an immediate melee attack, as we will see in the next chapter.

Control then returns to the current invocation of `ai_run()`, which continues examining the restored enemy. The monster does not have to wait for the newly scheduled running state function to execute before making another decision. That scheduled continuation may itself be replaced by subsequent operations.

We will examine the circumstances under which `oldenemy` is established when we study damage and pain.

### Returning to Walking or Standing

If there is no living previous enemy, `ai_run()` checks whether the monster has a movement target. It invokes either `self.th_walk()` or `self.th_stand()` and then returns.

For the Knight, these behavior callbacks identify `knight_walk1()` and `knight_stand1()` respectively. They are immediate function calls. The invoked state function selects a new animation frame, establishes a new default continuation and executes its associated shared monster AI before control returns to the running function.

The Knight does not need to complete its running animation sequence before changing to another high-level behavior. Furthermore, `ai_walk()` and `ai_stand()` both invoke `FindTarget()`, so the transition can itself lead to another enemy acquisition. Even a return to standing is not necessarily permanent, since `ai_stand()` also examines the pause deadline.

### Returning to a Patrol

The enemy-death branch appears to allow a previously patrolling Knight to resume its patrol. Indeed, a comment near the beginning of `ai.qc` describes this intended behavior. However, there is a distinction between initiating the walking behavior and restoring the movement goal required to follow a patrol route.

Recall that the `movetarget` field identifies the current movement target along a patrol route, while `goalentity` identifies the entity toward which movement is attempted. `HuntTarget()` assigns the enemy to `goalentity` without changing `movetarget`.

```mermaid
flowchart TD
    A["Before hunting: enemy = world; goalentity = patrol point; movetarget = patrol point"]
    B["During hunting: enemy = player; goalentity = player; movetarget = patrol point"]
    C["After enemy-death branch: enemy = world; goalentity = former enemy; movetarget = patrol point"]
    A -->|"HuntTarget()"| B
    B -->|"Clear enemy and select walking callback"| C
```

*Figure 5: The enemy, movement goal and movement target before hunting, during hunting and at entry to the walking behavior callback after enemy death. This illustrative sequence assumes no intervening operation changes these references. Solid arrows represent changes in runtime state.*

The enemy-death branch does not copy `movetarget` back into `goalentity`. Neither does the ordinary walking function `ai_walk()`, which attempts target acquisition and otherwise invokes `movetogoal()`. As we will see, the engine uses `goalentity`, not `movetarget`, when choosing a movement direction.

Consequently, the Knight can enter its walking behavior with a movement goal that still identifies its former enemy. Other events may subsequently change these references. For example, a contact with the appropriate patrol point can establish a new movement goal, now that the Knight no longer has an enemy.

The absence of an explicit restoration is a verified property of the source. Whether it prevents a monster from resuming a particular patrol route is a separate question about runtime behavior.

> **🔴 EDITORIAL — EXPERIMENT:** Have a patrolling Knight acquire and kill a player away from its patrol route. Trace `enemy`, `oldenemy`, `goalentity`, `movetarget`, `ideal_yaw`, `origin` and `think` across the enemy-death branch and subsequent walking state functions. Observe whether the Knight returns to its patrol, approaches the former enemy's position, or exhibits another behavior.

> **🔴 EDITORIAL — HISTORY:** Compare the enemy-death branch and walking logic across later releases to investigate whether the movement-goal restoration was subsequently changed.

## Keeping Track of an Enemy

If the monster still has a living enemy, or has restored a previous enemy, `ai_run()` refreshes its hostility deadline:

```c
self.show_hostile = time + 1;		// wake up other monsters
```

This makes the hunting monster continue to exhibit recent hostility for the purposes of the target-acquisition logic examined earlier. It does not establish a new shared sight signal or play another sight sound.

### Enemy Visibility

The function then updates information about the current enemy:

```c
enemy_vis = visible(self.enemy);
if (enemy_vis)
	self.search_time = time + 5;
```

The `visible()` function performs the same line-of-sight visibility test we examined in the target-acquisition chapter. Here, however, the monster is not evaluating a candidate entity to decide whether to acquire it. It already has an enemy and is determining whether that enemy is currently visible.

The result is stored in the shared global variable `enemy_vis`. If the test succeeds, the monster establishes a search deadline five seconds in the future using its `search_time` entity field. Each successful visibility test moves the deadline forward. An unsuccessful test leaves the deadline unchanged.

### Losing Sight of an Enemy

What happens if the player runs around a corner and is no longer visible to the Knight?

There is no general branch in `ai_run()` that clears an enemy because line-of-sight visibility is lost, because the enemy is behind the monster, or because the enemy has moved beyond the original detection range. Nor is there a check that abandons hunting after repeated unsuccessful movement attempts.

There is also no saved last-seen position used by this ordinary pursuit implementation. The monster retains an entity reference to its enemy, and `HuntTarget()` has established that entity as its movement goal. Even when the enemy is obscured, the monster and the engine can access its current position through those references.

This is an important difference between target acquisition and pursuit. Establishing an enemy relationship is subject to spatial and eligibility tests. Maintaining that relationship in ordinary single-player pursuit does not require those same tests to continue succeeding. An enemy who moves behind a wall is still the monster's enemy.

### Looking for Other Cooperative Players

The search deadline is examined immediately after the visibility test:

```c
if (coop && self.search_time < time)
{
	if (FindTarget ())
		return;
}
```

The condition requires cooperative play and a search deadline strictly earlier than the current game time. If both conditions are satisfied, the monster can attempt target acquisition again. This may allow it to acquire another player while its existing enemy remains alive.

If `FindTarget()` succeeds, the target-acquisition logic establishes the new hunting conditions and `ai_run()` returns without making its ordinary movement request. If it does not succeed, execution proceeds. In the usual failed-acquisition case the current enemy is retained, but there is a subtle exception: the indirect-enemy resolution branch of `FindTarget()` can assign `world` to `enemy` and return false. Thus a failed call is not a universal guarantee that the enemy reference was unchanged. Nor does `ai_run()` repeat its visibility test after that call.

```mermaid
flowchart TD
    A["Last successful visibility test: t = 10"] --> B["search_time = 15"]
    B --> C["Enemy becomes obscured; deadline unchanged"]
    C --> D{"Cooperative game?"}
    D -->|No| E["Deadline is not used to stop hunting"]
    D -->|Yes| F{"time > 15?"}
    F -->|No| G["Continue ordinary pursuit logic"]
    F -->|Yes| H["Attempt FindTarget()"]
    H -->|Success| I["Return from ai_run()"]
    H -->|Failure| G
```

*Figure 6: An illustrative search deadline following a successful visibility check at game time 10 seconds. Its expiration enables additional target-acquisition attempts in cooperative games, but does not itself terminate hunting. Solid arrows represent control flow.*

The five-second interval is therefore not a general pursuit timeout or a measure of how long the monster remembers the player. If the deadline expires in a single-player game, this branch does nothing.

> **🔴 EDITORIAL — EXPERIMENT:** Compare single-player and cooperative pursuit with an enemy obscured for longer than five seconds. Trace `enemy_vis`, `search_time`, `enemy` and calls to `FindTarget()`. In cooperative play, also investigate the indirect-enemy failure case and whether the visibility result can be stale for the remainder of that invocation.

### Describing the Current Enemy

The next three statements calculate further information about the enemy:

```c
enemy_infront = infront(self.enemy);
enemy_range = range(self.enemy);
enemy_yaw = vectoyaw(self.enemy.origin - self.origin);
```

Together with `enemy_vis`, these values are declared as shared globals in `fight.qc`:

```c
float	enemy_vis, enemy_infront, enemy_range;
float	enemy_yaw;
```

The variables represent the following information.

| Global variable | Meaning |
|---|---|
| `enemy_vis` | Whether the enemy passed the line-of-sight visibility test. |
| `enemy_infront` | Whether the enemy satisfies the forward cone test. |
| `enemy_range` | The enemy's range category. |
| `enemy_yaw` | The horizontal direction from the monster's origin toward the enemy's origin. |

These are shared global scratch variables, not entity fields. Successive invocations of the shared running function overwrite them as different monsters execute. They are used by the subsequent attack and movement-related functions, rather than forming a persistent per-monster record of observations.

We have already studied `infront()` and `range()`. The calculation of `enemy_yaw` deserves a closer look because of its relationship to movement and turning.

The expression `self.enemy.origin - self.origin` subtracts the monster's position from the enemy's position. The resulting vector points from the monster toward the enemy. For example, if the monster is at `(2, 3, 24)` and the enemy is at `(6, 6, 64)`, the displacement vector is `(4, 3, 40)`.

For horizontal orientation, only the first two components matter. The `vectoyaw()` built-in converts those components into an angle. A direction along the positive x-axis is 0 degrees, and a direction along the positive y-axis is 90 degrees.

![Top-down vector subtraction and turning geometry, showing current yaw, desired yaw and limited rotation.](figures/yaw-geometry.png)

*Figure 7: Horizontal direction and turning. (A) Subtracting the monster's origin from the enemy's origin gives a displacement vector whose horizontal components determine enemy yaw. (B) Given a current yaw of 0 degrees and a desired yaw of 60 degrees, a 20-degree turning limit allows only part of the rotation in a single operation. The two panels are independent examples.*

In `PF_vectoyaw()` in the engine's `pr_cmds.c`, the angle is calculated with `atan2(y, x)`, converted from radians to degrees, truncated to an integer and adjusted into the nonnegative angular range. If both horizontal components are zero, the function returns zero. In our example, the mathematical angle is approximately 36.87 degrees, so the built-in returns 36 degrees.

Calculating `enemy_yaw` does not rotate the monster. Nor does it automatically establish that angle as the desired yaw. These distinctions will be important when we follow ordinary movement into the engine.

## Interrupting Pursuit to Attack

The remaining decisions in `ai_run()` determine whether the monster should continue pursuing its enemy or perform attack-related behavior.

The first two branches examine the entity's `attack_state` field:

```c
if (self.attack_state == AS_MISSILE)
{
//dprint ("ai_run_missile\n");
	ai_run_missile ();
	return;
}
if (self.attack_state == AS_MELEE)
{
//dprint ("ai_run_melee\n");
	ai_run_melee ();
	return;
}
```

These branches support monsters that have selected an attack but have not yet initiated the associated attack behavior sequence. The shared helper functions turn the monster toward its enemy and invoke the appropriate behavior callback if the orientation test succeeds. Neither branch performs ordinary goal-directed movement.

The Knight's normal attack-selection logic does not establish these pending attack states. We will examine the mechanism in detail when we study the Ogre.

The next decision is directly relevant to the Knight:

```c
if (CheckAnyAttack ())
	return;					// beginning an attack
```

The `CheckAnyAttack()` function in `ai.qc` first examines `enemy_vis` and then dispatches attack-selection logic according to the monster's classname. For the Knight it reaches the generic `CheckAttack()` function in `fight.qc`, which can in turn immediately invoke `knight_attack()`.

```mermaid
flowchart TD
    A["Running state function"] --> B["ai_run(dist)"]
    B --> C["CheckAnyAttack()"]
    C --> D["CheckAttack()"]
    D --> E["knight_attack()"]
    E --> F["knight_atk1()"]
    E --> G["knight_runatk1()"]
```

*Figure 8: The immediate function calls through which a Knight's running state function can initiate an attack. Solid arrows represent immediate function calls; the conditional tests are omitted.*

We will study the conditions governing these calls in the next chapter. For now, the important detail is that the attack-selection logic can invoke an attack state function before returning to `ai_run()`. This can replace the running animation frame and its default continuation, and can perform attack-specific operations during the current invocation.

When `CheckAnyAttack()` reports success, `ai_run()` returns, preventing an additional ordinary pursuit movement request from being made. The Knight does not have to finish a running cycle before beginning an attack.

One more branch checks for the `AS_SLIDING` attack state and invokes `ai_run_slide()` if appropriate. This branch supports strafing behavior, which we will examine when studying the Scrag. The Knight ordinarily proceeds to the final statement:

```c
movetogoal (dist);		// done in C code...
```

If none of the preceding decisions takes control away from pursuit, the shared running function requests goal-directed movement. The details of turning and attempting that movement are implemented in the engine.

## Turning Toward a Direction

### Current Yaw and Desired Yaw

Yaw describes the horizontal orientation of an entity. We need to distinguish three angles:

| Value | Meaning |
|---|---|
| `self.angles_y` | The monster's current yaw. |
| `self.ideal_yaw` | The monster's desired yaw. |
| `enemy_yaw` | The calculated horizontal direction toward the enemy. |

The first two are entity fields (with `angles_y` being a component of the vector field `angles`). The third is the shared global we just examined. They need not be equal.

Recall the initialization of a walking monster in `walkmonster_start_go()` in `monsters.qc`:

```c
self.ideal_yaw = self.angles * '0 1 0';
if (!self.yaw_speed)
	self.yaw_speed = 20;
```

The dot product with the vector `(0, 1, 0)` extracts the yaw component from the entity's angles. The default yaw speed is then established as 20 if it has not already been set to a nonzero value. This limits the magnitude of rotation in an individual turning operation.

Assigning a desired yaw does not itself turn the monster. The turning operation must subsequently be performed.

### The ChangeYaw Built-In Function

The file `ai.qc` contains a QuakeC implementation of a function called `ChangeYaw()`. On closer examination, we find that the implementation is enclosed within a block comment. It is not the code that executes.

The active declaration is in `defs.qc`:

```c
void() ChangeYaw = #49;
```

Following built-in function number 49 through the engine's function table in `WinQuake/pr_cmds.c` leads to `PF_changeyaw()`:

```c
void PF_changeyaw (void)
{
	edict_t		*ent;
	float		ideal, current, move, speed;

	ent = PROG_TO_EDICT(pr_global_struct->self);
	current = anglemod( ent->v.angles[1] );
	ideal = ent->v.ideal_yaw;
	speed = ent->v.yaw_speed;

	if (current == ideal)
		return;
	move = ideal - current;
	if (ideal > current)
	{
		if (move >= 180)
			move = move - 360;
	}
	else
	{
		if (move <= -180)
			move = move + 360;
	}
	if (move > 0)
	{
		if (move > speed)
			move = speed;
	}
	else
	{
		if (move < -speed)
			move = -speed;
	}

	ent->v.angles[1] = anglemod (current + move);
}
```

The comment preceding the engine function describes the earlier implementation as a significant performance cost in the game code and says it was converted to C. This is the rationale recorded in the source; we have not independently measured the performance difference.

The active implementation differs slightly from the commented-out QuakeC implementation. It uses inclusive comparisons at the 180-degree boundary and does not update the QuakeC global `current_yaw`. The latter variable should not be confused with the entity's current yaw, `angles_y`.

### Limited Rotation

The function obtains the current yaw, desired yaw and yaw speed from the entity. It normalizes the current angle using the engine's `anglemod()` function, calculates the angular difference, and adjusts that difference so the monster can take a shortest direction of rotation for ordinary normalized angles.

For example, consider a current yaw of 350 degrees and a desired yaw of 10 degrees. Simply subtracting the two angles produces a difference of -340 degrees. However, angles wrap around at 360 degrees, so the desired orientation can be reached by rotating 20 degrees in the positive direction instead.

![Current yaw of 350 degrees and desired yaw of 10 degrees, with the short positive rotation crossing zero degrees.](figures/yaw-wraparound.png)

*Figure 9: Angular wraparound. Turning from 350 degrees toward 10 degrees requires a nominal positive rotation of 20 degrees rather than a negative rotation of 340 degrees.*

The function then limits the magnitude of the rotation to `yaw_speed` and applies the result to the entity's current yaw.

For a Knight with the default yaw speed of 20, an idealized turn from 0 to 60 degrees requires three turning operations of 20 degrees each. The engine's actual `anglemod()` function in `mathlib.c` uses a 16-bit representation of an angle, with a resolution of approximately 0.00549 degrees. Repeated operations can therefore produce slightly different numerical results from the idealized examples, including an additional small final correction.

Yaw speed is not directly a rate expressed in degrees per second. If the monster performed exactly one turning operation every 0.1 seconds, the default limit would correspond to a nominal 200 degrees per second. As we will see, a single movement request may lead to several turning operations, so this is not a strict overall rotation-rate limit.

The pending attack helpers explicitly call `ChangeYaw()`. The ordinary pursuit branch of `ai_run()` does not. Instead, the engine performs turning as part of goal-directed movement.

## Moving Toward a Goal

### Crossing Into the Engine

The `movetogoal()` built-in function was introduced when we examined walking and patrolling. Its declaration in `defs.qc` is:

```c
void(float step) movetogoal				= #67;
```

Built-in function number 67 maps to `SV_MoveToGoal()` in the engine's `WinQuake/sv_move.c`. We will follow the ordinary Quake compilation branch of the supplied GPL engine source, rather than the conditional Quake II code or the QuakeWorld implementation.

```mermaid
flowchart TD
    subgraph QC["QuakeC game code"]
        A["knight_runN()"] --> B["ai_run(dist)"]
        B --> C["movetogoal(dist), built-in 67"]
    end
    subgraph ENG["Engine"]
        D["SV_MoveToGoal()"] --> E["SV_CloseEnough()"]
        D --> F["SV_StepDirection()"]
        D --> G["SV_NewChaseDir()"]
        G --> F
        F --> H["PF_changeyaw()"]
        F --> I["SV_movestep()"]
        I --> J["SV_Move()"]
        I --> K["SV_CheckBottom()"]
        K --> J
        F --> L["SV_LinkEdict()"]
    end
    C --> D
```

*Figure 10: Selected immediate function calls involved in goal-directed movement. Solid arrows represent immediate function calls, including the transition through the built-in function interface. Calls are not necessarily made in every invocation; some secondary calls are omitted.*

The game code decides whether to request movement, which entity is the movement goal and how far movement is requested. The engine decides how to attempt that movement. We will examine only the parts of the engine needed to understand the behavior of the ordinary grounded Knight.

### Checking Movement Eligibility

Here is the engine implementation of `SV_MoveToGoal()` in `sv_move.c`:

```c
void SV_MoveToGoal (void)
{
	edict_t		*ent, *goal;
	float		dist;
#ifdef QUAKE2
	edict_t		*enemy;
#endif

	ent = PROG_TO_EDICT(pr_global_struct->self);
	goal = PROG_TO_EDICT(ent->v.goalentity);
	dist = G_FLOAT(OFS_PARM0);

	if ( !( (int)ent->v.flags & (FL_ONGROUND|FL_FLY|FL_SWIM) ) )
	{
		G_FLOAT(OFS_RETURN) = 0;
		return;
	}

// if the next step hits the enemy, return immediately
#ifdef QUAKE2
	enemy = PROG_TO_EDICT(ent->v.enemy);
	if (enemy != sv.edicts &&  SV_CloseEnough (ent, enemy, dist) )
#else
	if ( PROG_TO_EDICT(ent->v.enemy) != sv.edicts &&  SV_CloseEnough (ent, goal, dist) )
#endif
		return;

// bump around...
	if ( (rand()&3)==1 ||
	!SV_StepDirection (ent, ent->v.ideal_yaw, dist))
	{
		SV_NewChaseDir (ent, goal, dist);
	}
}
```

The function obtains the moving entity from the QuakeC entity context, the movement goal from the entity's `goalentity` field, and the requested movement distance from the argument supplied to the built-in.

The first conditional examines three entity flags: `FL_ONGROUND`, `FL_FLY` and `FL_SWIM`. At least one must be set for goal-directed movement to proceed. For the ordinary walking Knight, the relevant flag is `FL_ONGROUND`, which is established as part of its placement on the floor during initialization. If the monster is no longer on the ground and is neither flying nor swimming, this function does not attempt movement.

### Checking Proximity

Next, in the ordinary Quake branch, the function checks whether the monster has an enemy and whether its movement goal is already sufficiently close. It uses the following helper:

```c
qboolean SV_CloseEnough (edict_t *ent, edict_t *goal, float dist)
{
	int		i;

	for (i=0 ; i<3 ; i++)
	{
		if (goal->v.absmin[i] > ent->v.absmax[i] + dist)
			return false;
		if (goal->v.absmax[i] < ent->v.absmin[i] - dist)
			return false;
	}
	return true;
}
```

The function examines the absolute bounding box extents along each of the three coordinate axes. Conceptually, it expands the moving entity's absolute bounds by the requested movement distance in every direction and checks whether the goal's absolute bounds overlap that expanded region on all three axes.

![A top-down projection of the Knight's absolute bounds expanded by the requested distance and overlapping the goal's bounds.](figures/goal-proximity.png)

*Figure 11: Bounding-box proximity as evaluated by `SV_CloseEnough()`. The dashed rectangle represents the Knight's absolute bounds expanded by the requested movement distance. The engine performs the corresponding interval tests on all three axes, including the vertical axis.*

The test uses `absmin` and `absmax`, which are the engine's absolute bounds, including the small expansion applied during ordinary entity relinking. This is not a Euclidean distance test between entity origins, nor is it an attack range or line-of-sight test.

If the monster has an enemy and the goal passes this proximity test, the engine returns without attempting the movement step. The proximity check is a separate mechanism from the attack decision that has already taken place in the game code.

### Reusing the Desired Yaw

The final conditional in `SV_MoveToGoal()` reveals the basic approach used for pursuing a movement goal:

```c
if ( (rand()&3)==1 ||
!SV_StepDirection (ent, ent->v.ideal_yaw, dist))
{
	SV_NewChaseDir (ent, goal, dist);
}
```

Ordinarily, the engine attempts to move using the entity's existing desired yaw. It selects a new direction if the random condition succeeds or if the attempt in the existing direction fails.

The random condition tests the lowest two bits of the value returned by `rand()`. It has a nominal one-in-four probability, assuming those bit patterns are uniformly distributed. Because of short-circuit evaluation, a successful random condition skips the attempt in the existing direction altogether and immediately invokes `SV_NewChaseDir()`.

Notice that the engine does not recalculate the exact direction toward the movement goal on every movement request. The desired yaw also retains information about the direction in which movement is currently being attempted. When the engine does reconsider the direction, it accesses the current origin of the movement goal, regardless of the visibility result calculated earlier in `ai_run()`.

## Attempting a Movement Direction

### Turning and Constructing a Movement Vector

The engine uses `SV_StepDirection()` in `sv_move.c` to attempt movement in a proposed direction:

```c
qboolean SV_StepDirection (edict_t *ent, float yaw, float dist)
{
	vec3_t		move, oldorigin;
	float		delta;

	ent->v.ideal_yaw = yaw;
	PF_changeyaw();

	yaw = yaw*M_PI*2 / 360;
	move[0] = cos(yaw)*dist;
	move[1] = sin(yaw)*dist;
	move[2] = 0;

	VectorCopy (ent->v.origin, oldorigin);
	if (SV_movestep (ent, move, false))
	{
		delta = ent->v.angles[YAW] - ent->v.ideal_yaw;
		if (delta > 45 && delta < 315)
		{		// not turned far enough, so don't take the step
			VectorCopy (oldorigin, ent->v.origin);
		}
		SV_LinkEdict (ent, true);
		return true;
	}
	SV_LinkEdict (ent, true);

	return false;
}
```

The function assigns the proposed yaw to the entity's desired yaw and calls `PF_changeyaw()`. It then constructs a horizontal movement vector from the proposed yaw and requested movement distance.

For a requested distance `d` and a proposed yaw `θ`, the vector is conceptually:

```text
move.x = d * cos(θ)
move.y = d * sin(θ)
move.z = 0
```

The C implementation converts the angle from degrees to radians before invoking the trigonometric functions. For example, at a proposed yaw of 90 degrees, a requested distance of 20 units produces a movement vector approximately equal to `(0, 20, 0)`. At 45 degrees, the same request produces approximately `(14.14, 14.14, 0)`. The length of the horizontal vector is still 20 units.

![A horizontal movement vector at 45 degrees with x and y components of approximately 14.14 units and length 20 units.](figures/movement-vector.png)

*Figure 12: Constructing a movement vector from a proposed yaw and requested movement distance. The horizontal components are projections of the 20-unit vector onto the coordinate axes.*

Importantly, the movement vector is based on the proposed yaw, not on the monster's current yaw after turning. These directions can differ when the turning operation is limited by `yaw_speed`.

The engine copies the monster's original position and passes the movement vector to `SV_movestep()`, which attempts to find a physically acceptable destination.

### Waiting Until the Monster Has Turned Far Enough

If `SV_movestep()` succeeds, the engine performs another check:

```c
delta = ent->v.angles[YAW] - ent->v.ideal_yaw;
if (delta > 45 && delta < 315)
{		// not turned far enough, so don't take the step
	VectorCopy (oldorigin, ent->v.origin);
}
```

The apparent purpose is to prevent the monster from moving along a proposed direction before it has turned sufficiently toward that direction. If the condition succeeds, the original position is restored. The change to the monster's yaw is retained.

Curiously, the function returns true even when the positional change is undone. This means a successful result from `SV_StepDirection()` does not necessarily imply actual displacement. It can indicate that a direction has been accepted even though the monster has only turned toward it. Also note that this rollback restores the origin, not a snapshot of every entity field modified by `SV_movestep()`.

There is another subtle detail: the difference between the current and desired yaw is not normalized before the comparison. A raw difference of +90 degrees satisfies the condition, whereas a raw difference of -90 degrees does not, despite the same magnitude of angular separation. In contrast, QuakeC's `FacingIdeal()` normalizes its angular difference before making the corresponding comparison.

This is a source-level asymmetry in the condition. Its effect on the visible movement of monsters depends on the angles and movement attempts that actually occur.

> **🔴 EDITORIAL — EXPERIMENT:** Instrument `SV_StepDirection()` to record current yaw, desired yaw, the raw difference, the result from `SV_movestep()` and the final origin. Test positive and negative angular differences, including wraparound, to investigate asymmetric movement while turning.

## Moving Through the Physical Game World

### Attempting a Movement Step

The function `SV_movestep()` in `sv_move.c` is responsible for attempting movement of an entity by a supplied displacement vector. It handles grounded, flying and swimming monsters. We are interested in the grounded branch used by the Knight.

The function begins by saving the entity's original position and adding the movement vector to its origin to obtain a proposed destination:

```c
VectorCopy (ent->v.origin, oldorg);
VectorAdd (ent->v.origin, move, neworg);
```

Adding a horizontal movement vector alone does not account for the presence of slopes, stairs, walls or gaps in the floor. The engine must determine whether the entity can occupy a suitable position at the proposed horizontal destination.

For grounded movement, the engine raises that proposed destination and performs a downward collision query:

```c
neworg[2] += STEPSIZE;
VectorCopy (neworg, end);
end[2] -= STEPSIZE*2;

trace = SV_Move (neworg, ent->v.mins, ent->v.maxs, end, false, ent);
```

The constant `STEPSIZE` is defined as 18. The start of the query is therefore 18 units above the proposed destination, and its end is 36 units below that raised position, or 18 units below the original height. The query includes the entity's bounding box extents (`mins` and `maxs`).

![Side view of a grounded monster movement request, a destination raised by 18 units, a 36-unit downward query, and an accepted position on a step.](figures/grounded-step.png)

*Figure 13: Conceptual side view of a walking monster negotiating a step. The horizontal request establishes a destination, which is raised by 18 units before a 36-unit downward collision query is attempted. The query encounters the step and produces an adjusted position. The illustrated bounding boxes are schematic, not the exact dimensions of the Knight.*

This is not an ordinary continuous horizontal sweep of the monster's bounding box from its old position to the new position. The principal collision query in this grounded branch runs vertically at the proposed horizontal destination. As a result, the implementation should not be described as testing every point along the requested horizontal movement segment.

If the initial query remains within solid geometry (`allsolid`), the movement attempt fails. If it begins within solid geometry (`startsolid`) but is not already rejected, the engine retries with the start lowered by the step height. If that query also begins or remains in solid geometry, the attempt fails.

If the query does not hit anything (`fraction == 1`), there is no acceptable floor within the tested interval under ordinary conditions, and the movement is rejected. There is an exception for an entity marked with `FL_PARTIALGROUND`, which may be allowed to move and fall.

When a suitable collision endpoint is found, the engine tentatively assigns it to the entity's origin before checking floor support.

### Collision Checking

The engine's `SV_Move()` function in `world.c` performs the collision-related query. It clips the requested movement against the world, constructs bounds covering the query, and checks potentially intersecting solid entities. It returns a `trace_t` structure describing the result.

For our purposes, the relevant members are:

| Member | Meaning in the movement query |
|---|---|
| `allsolid` | The trace remains within solid geometry. |
| `startsolid` | The trace begins within solid geometry. |
| `fraction` | The fraction of the requested trace completed. |
| `endpos` | The resulting trace endpoint. |
| `ent` | The entity associated with the collision result, when applicable. |

These are members of an engine-local trace result, not necessarily the shared QuakeC trace globals used by the `traceline()` built-in. The movement code consumes this information directly. We do not need to study the internal representation of collision hulls or the recursive collision algorithms to understand how the Knight uses it.

### Checking Floor Support

A collision endpoint alone does not establish that a monster has adequate support beneath its bounding box. For example, a proposed position may leave part of the monster extending over a ledge.

The grounded branch of `SV_movestep()` checks the tentative position:

```c
if (!SV_CheckBottom (ent))
{
	if ( (int)ent->v.flags & FL_PARTIALGROUND )
	{	// entity had floor mostly pulled out from underneath it
		// and is trying to correct
		if (relink)
			SV_LinkEdict (ent, true);
		return true;
	}
	VectorCopy (oldorg, ent->v.origin);
	return false;
}
```

The helper `SV_CheckBottom()` first calculates the world-space extents of the entity's bounding box. It checks the four corners at a height one unit below the bottom of the box. If all four points are in solid world contents, it immediately returns true.

Otherwise, the function performs downward point traces at the midpoint and the four corners of the bottom of the box. Each extends 36 units downward. The midpoint must find a surface, and every corner must also find a surface. A corner's surface must not be more than `STEPSIZE` (18 units) below the midpoint's surface. The code's actual threshold is 18, despite nearby comments referring to 16 units. The condition is directional: it rejects corners that are too far *below* the midpoint, not corners whose absolute height difference exceeds 18.

![A top-down diagram of the five support sample locations under a bounding box, and a side view comparing the midpoint support height and a lower corner.](figures/floor-support.png)

*Figure 14: Floor support checks. The inexpensive test uses the four bottom corners. If necessary, the more detailed test performs downward point traces at those corners and the midpoint, checking the relative support heights.*

For an ordinarily grounded monster, a failed support test restores its original position and causes the movement attempt to fail. This is why the Knight generally refuses steps that would take it onto insufficiently supported positions.

The `FL_PARTIALGROUND` entity flag provides special handling for an entity whose existing position may already have inadequate support, such as after a floor has been removed. Such an entity can be allowed to move without passing the usual support check. Successful ordinary support checks clear this flag and record the entity beneath the monster in `groundentity`.

> **🔴 EDITORIAL — EXPERIMENT:** Test the Knight on slopes, stairs of varying height, narrow platforms and ledges. Compare the observed boundaries of successful movement with `STEPSIZE` and the support checks. The constant alone does not guarantee that every 18-unit stair is traversable in every configuration.

### Updating the Entity's Position

`SV_StepDirection()` invokes `SV_movestep()` with its `relink` argument set to false. It performs its orientation check before calling `SV_LinkEdict()` itself. The relinking call is made both when the movement attempt succeeds and when it fails.

The `SV_LinkEdict()` function updates the entity's absolute bounds and spatial links. With its second argument set to true, as here, it also checks for contacts with trigger volumes. These checks can invoke QuakeC touch callbacks during the original movement operation.

This connects the movement implementation with the event-driven execution examined in the patrol chapter. A movement request may cause additional game code to execute before the original running state function returns. The default continuation established by that state function is not insulated from such events.

## Choosing an Alternative Direction

What happens when a Knight's current desired direction leads to a wall, a ledge or another obstruction?

The engine does not calculate a complete route around the obstruction. Instead, it invokes `SV_NewChaseDir()` to examine alternative directions in which it might attempt the current movement step.

### Candidate Movement Directions

The function begins by quantizing the existing desired yaw to a multiple of 45 degrees and calculating the opposite direction:

```c
olddir = anglemod( (int)(actor->v.ideal_yaw/45)*45 );
turnaround = anglemod(olddir - 180);
```

For ordinary nonnegative desired yaw values, the integer conversion truncates toward the lower 45-degree increment, rather than rounding to the nearest increment. For example, a desired yaw of 70 degrees produces an `olddir` of 45 degrees and a turnaround direction of 225 degrees.

The function then calculates the horizontal differences between the actor's origin and the goal's origin. The parameter is named `enemy` in the C function, but the caller `SV_MoveToGoal()` passes the movement goal. This matters because the same mechanism is used for patrol movement as well as pursuit.

```c
deltax = enemy->v.origin[0] - actor->v.origin[0];
deltay = enemy->v.origin[1] - actor->v.origin[1];
if (deltax>10)
	d[1]= 0;
else if (deltax<-10)
	d[1]= 180;
else
	d[1]= DI_NODIR;
if (deltay<-10)
	d[2]= 270;
else if (deltay>10)
	d[2]= 90;
else
	d[2]= DI_NODIR;
```

The differences are compared against thresholds of +10 and -10 units. If the goal is more than 10 units to the positive x side, the first candidate is 0 degrees; if it is more than 10 units to the negative x side, the candidate is 180 degrees. Otherwise, no x-axis candidate is established. The same process selects a y-axis candidate of 90 or 270 degrees.

If both cardinal candidates exist, the function attempts a diagonal direction first:

```c
// try direct route
	if (d[1] != DI_NODIR && d[2] != DI_NODIR)
	{
		if (d[1] == 0)
			tdir = d[2] == 90 ? 45 : 315;
		else
			tdir = d[2] == 90 ? 135 : 215;

		if (tdir != turnaround && SV_StepDirection(actor, tdir, dist))
			return;
	}
```

![Eight standard compass directions at 45-degree intervals, with the special 215-degree southwest candidate distinguished.](figures/chase-directions.png)

*Figure 15: The standard cardinal and diagonal movement directions used by the engine's local directional search. The dashed arrow indicates the literal 215-degree southwest candidate in the direct-route branch.*

There is an unusual value in this code. When the goal is in the negative x and negative y directions, the initial diagonal candidate is 215 degrees, rather than the expected 225 degrees. The general fallback search does include 225 degrees. We will retain the actual value in our explanation rather than silently correcting it.

### Direction Selection

If the initial diagonal attempt fails or is unavailable, the engine attempts other directions. The remainder of `SV_NewChaseDir()` is:

```c
// try other directions
	if ( ((rand()&3) & 1) ||  abs(deltay)>abs(deltax))
	{
		tdir=d[1];
		d[1]=d[2];
		d[2]=tdir;
	}

	if (d[1]!=DI_NODIR && d[1]!=turnaround
	&& SV_StepDirection(actor, d[1], dist))
			return;

	if (d[2]!=DI_NODIR && d[2]!=turnaround
	&& SV_StepDirection(actor, d[2], dist))
			return;

/* there is no direct path to the player, so pick another direction */

	if (olddir!=DI_NODIR && SV_StepDirection(actor, olddir, dist))
			return;

	if (rand()&1) 	/*randomly determine direction of search*/
	{
		for (tdir=0 ; tdir<=315 ; tdir += 45)
			if (tdir!=turnaround && SV_StepDirection(actor, tdir, dist) )
					return;
	}
	else
	{
		for (tdir=315 ; tdir >=0 ; tdir -= 45)
			if (tdir!=turnaround && SV_StepDirection(actor, tdir, dist) )
					return;
	}

	if (turnaround != DI_NODIR && SV_StepDirection(actor, turnaround, dist) )
			return;

	actor->v.ideal_yaw = olddir;		// can't move

// if a bridge was pulled out from underneath a monster, it may not have
// a valid standing position at all

	if (!SV_CheckBottom (actor))
		SV_FixCheckBottom (actor);
```

The complete selection order can be summarized as follows:

```mermaid
flowchart TD
    A["Calculate olddir, turnaround and goal-oriented candidates"] --> B{"Usable diagonal succeeds?"}
    B -->|Yes| Z["Return"]
    B -->|No| C["Possibly swap cardinal candidate order"]
    C --> D{"First eligible cardinal succeeds?"}
    D -->|Yes| Z
    D -->|No| E{"Second eligible cardinal succeeds?"}
    E -->|Yes| Z
    E -->|No| F{"Previous quantized direction succeeds?"}
    F -->|Yes| Z
    F -->|No| G["Choose ascending or descending angular order"]
    G --> H{"Any 45-degree candidate except turnaround succeeds?"}
    H -->|Yes| Z
    H -->|No| I{"Turnaround succeeds?"}
    I -->|Yes| Z
    I -->|No| J["Restore olddir as desired yaw"]
    J --> K{"Adequate floor support?"}
    K -->|Yes| Z
    K -->|No| L["Mark FL_PARTIALGROUND"]
    L --> Z
```

*Figure 16: The local directional search performed by `SV_NewChaseDir()`. Solid arrows represent control flow. A successful direction means `SV_StepDirection()` returned true, not necessarily that actual displacement occurred.*

Randomness and the relative horizontal differences influence the order in which the cardinal directions are tried. The C code uses `abs()` in that comparison, so in the supplied implementation the floating-point differences are converted to integer arguments; it is not a floating-point absolute-value comparison. The fallback search then attempts angles at 45-degree intervals, in either ascending or descending order according to another random choice. The turnaround direction is excluded from the direct diagonal, cardinal and general fallback searches, and is normally considered last.

Each candidate is passed to `SV_StepDirection()`. That function assigns the proposed yaw, turns the monster, attempts movement and relinks the entity. The search returns as soon as a candidate returns true. If that candidate was physically acceptable but the positional change was undone by the orientation test, the search still stops.

This also means that several turning operations can occur in one invocation of `movetogoal()`. A failed movement attempt may still have changed the monster's yaw before the next candidate is tried. If every direction fails, the function restores the previous *quantized desired yaw*, not the original current yaw. It also checks whether the actor has inadequate floor support and, if necessary, marks it as having partial ground support.

### Moving Around an Obstacle

Consider a Knight pursuing a player with a solid obstacle between them. The existing desired yaw points toward the obstacle. The next proposed destination overlaps it, and the engine's movement attempt fails.

The engine can then select another direction. The goal-oriented candidates may still be obstructed, but another candidate could allow a step alongside the obstacle. On subsequent running state-function invocations, the engine may reuse that direction or select another one. Over time, a succession of such movements may take the Knight around the obstacle.

![Three top-down panels showing an obstructed eastward movement, an alternative southward movement, and subsequent movement around the obstacle.](figures/blocked-pursuit.png)

*Figure 17: An illustrative example of blocked pursuit followed by successful local obstacle avoidance. The dashed trajectory represents the cumulative result of several hypothetical movement requests, not a route planned in advance by the engine.*

Nothing in `SV_NewChaseDir()` constructs the trajectory shown in the final panel before the Knight starts moving. It examines the current position of the goal and candidate movement directions, looking for a direction in which it can attempt the current requested movement distance. The next invocation begins with the entity's resulting runtime state and may make a different decision.

> **🔴 EDITORIAL — EXPERIMENT:** Figure 17 is conceptual, not an observed execution trace. Create a test map with a stationary player and a rectangular obstacle. Record every candidate yaw, movement result, orientation change and final origin. Use the resulting coordinates to prepare a measured version of the trajectory.

> **🔴 EDITORIAL — EXPERIMENT:** Figure 18 is intentionally missing. Capture a sequence of screenshots of the Knight negotiating the obstacle in the controlled map, with a consistent camera position. Correlate the screenshots with the recorded movement attempts.

*Figure 18: In-game example of a Knight pursuing a player around an obstruction, showing successive local movement decisions.*

## Pursuit Without Global Pathfinding

We can now understand how the Knight moves through the game world without a navigation mesh or a global route-planning algorithm in its ordinary pursuit implementation.

The game code retains the enemy and movement goal as entity references. The engine retains the desired yaw as part of the entity's runtime state, and it can access the current positions of the moving entity and its goal. It tries to move in the existing desired direction, sometimes reconsidering that direction and sometimes reconsidering it because movement was unsuccessful.

When selecting a direction, it uses the relative position of the goal, a small set of candidate directions, random choices and immediate collision and floor-support checks. We can describe this as local directional search. The term is descriptive: there is no explicit route or search graph constructed by the code.

The patrol points examined earlier are predefined movement destinations. They are not a navigation mesh and are not searched to calculate a route toward an enemy during hunting.

The local nature of the pursuit mechanism suggests some limitations. A concave obstacle may require a monster to move away from its enemy before finding a route around it. A narrow passage may be unobstructed for a line-of-sight test while still being too narrow for the monster's bounding box. A vertically separated enemy may be inaccessible through ordinary grounded movement. In each case, the engine can repeatedly attempt directions without establishing a complete route or determining that the goal is globally unreachable.

The running function does not count such failures and use them as a reason to forget a living enemy. Nevertheless, the random choice of movement directions can allow a monster to escape some configurations that would defeat a completely deterministic local algorithm. We should not infer a particular trajectory or a guarantee of eventual success from the source alone.

> **🔴 EDITORIAL — EXPERIMENT:** Test pursuit against a concave barrier, a narrow passage and an inaccessible enemy on a raised platform. Distinguish persistent local movement failures from eventual successful movement around an obstruction, and determine whether the enemy relationship is retained throughout the experiment.

The mechanism is small, but it operates repeatedly in conjunction with animation, collision checking, attack decisions and other game events. Together these operations can produce purposeful-looking movement without an explicit plan for the entire encounter.

## Putting It All Together

Consider an invocation of `knight_run2()` during an ordinary pursuit. Assume that the current enemy is alive and visible, that no attack is selected, that the goal is not already sufficiently close, and that the movement operation succeeds without an interrupting event.

```mermaid
flowchart TD
    A["knight_run2(): select runb2"] -.-> B["knight_run3()"]
    A --> C["ai_run(20)"]
    C --> D["Check enemy; update enemy-related globals"]
    D --> E["CheckAnyAttack(): no attack"]
    E --> F["movetogoal(20)"]
    F --> G["SV_MoveToGoal(): attempt movement"]
```

*Figure 19: An illustrative invocation of a running state function without a behavior change. Dashed arrows represent scheduled continuations; solid arrows represent immediate function calls or, for the intermediate checks, control flow within `ai_run()`. The default continuation remains scheduled under the stated assumptions.*

The state function selects the running animation frame and schedules `knight_run3()`. Its body immediately invokes `ai_run(20)`, which checks the enemy, updates the enemy-related information, evaluates attack selection and requests a movement of 20 units. The engine attempts the movement. When the call chain completes, the running continuation remains scheduled.

Now consider the same state function when the Knight is close enough to initiate an attack. This time `CheckAnyAttack()` succeeds and the selected attack state function establishes a different animation frame and continuation.

```mermaid
flowchart TD
    A["knight_run2()"] -.-> B["knight_run3(): replaced"]
    A --> C["ai_run(20)"]
    C --> D["CheckAnyAttack()"]
    D --> E["CheckAttack()"]
    E --> F["knight_attack()"]
    F --> G["Selected attack state function"]
    G -.-> H["Next attack state function"]
    classDef replaced fill:#eeeeee,stroke:#888888,stroke-dasharray:4 4,color:#555555
    class B replaced
```

*Figure 20: An attack state function replacing the default running continuation. Solid arrows represent immediate function calls and dashed arrows represent scheduled continuations. The shaded running continuation is replaced before it executes.*

The attack begins within the current sequence of function calls. The shared running function returns without invoking `movetogoal(20)`. The attack can perform its own movement, which we will study separately.

Both Knight attack behavior sequences eventually establish `knight_run1()` as their final default continuation:

```c
void()	knight_runatk11	=[	$runattack11,	knight_run1	] {ai_charge(10);};
void()	knight_atk10=[	$attackb10,		knight_run1	] {ai_charge(5);};
```

If these continuations are not interrupted, the running behavior sequence resumes and the shared running logic once again examines the monster's enemy. The attack and running behavior sequences can therefore alternate as the Knight pursues and attacks its opponent.

## Summary

The Knight's eight running state functions select animation frames, establish default continuations and repeatedly invoke the shared running function with different requested movement distances.

The shared function `ai_run()` manages the current enemy, can recover a previous enemy or leave the running behavior, and updates information used in attack selection. Loss of visibility does not ordinarily terminate hunting. When no attack-related decision takes precedence, it requests goal-directed movement.

The engine attempts that movement using the monster's current and desired yaw, the requested movement distance, collision and floor-support checks, and local directional search. These mechanisms distinguish requested movement distance from actual displacement and allow the monster to turn, negotiate terrain and sometimes bypass obstacles without calculating a complete route toward its enemy.

The running function is thus a central point at which animation, enemy management, attack decisions and physical movement come together.

In the next chapter, we will examine the decision that can interrupt ordinary pursuit: how the Knight determines whether to continue approaching its enemy or begin swinging its sword.

<!-- Source note for editorial reproducibility: QuakeC excerpts are from the supplied game-code archive. Engine excerpts are from the supplied GPL q1source.zip, WinQuake directory, ordinary Quake compilation branches. Archive SHA-256: eb2f09f2432bcd4f5d64e7a29ae211c069c1110c7c5598fec135f6c3514ae39c. The repository commit has not been independently matched. Original code excerpts are reproduced verbatim apart from trimming common leading indentation for isolated excerpts and omitted surrounding lines. QuakeC snippets and engine C snippets are distinguished in the prose. Original source copyright (C) 1996-1997 Id Software, Inc., GPL version 2 or later; retain applicable notices and license text with the book. Figures and execution examples are conceptual unless otherwise identified. No gameplay execution or asset inspection was performed. -->

