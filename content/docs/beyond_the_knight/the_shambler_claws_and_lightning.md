---
title: "The Shambler: Claws and Lightning"
weight: 110
---

# The Shambler: Claws and Lightning

At close range, a Shambler smashes or swipes at its enemy with its claws. At a distance, it prepares and discharges a bolt of lightning. Although the lightning appears to persist across several animation frames, it is not a projectile moving through the game world.

We examine how `ShamCheckAttack()` chooses between melee and missile behavior, how `sham_melee()` selects and chains claw attacks, and how `CastLightning()` and `LightningDamage()` coordinate visual effects and damage. We also examine how shared game logic reduces the damage a Shambler receives from explosions.

## Choosing Between Claws and Lightning

The Shambler is a walking monster implemented in `shambler.qc` in the GPL QuakeC source (v1.01). Its spawn function, `monster_shambler()`, establishes an initial health of 600 and registers two attack behavior callbacks. The following excerpt shows their assignments:

```c
	self.th_melee = sham_melee;
	self.th_missile = sham_magic1;
```

The melee callback references an ordinary function that selects one of three behavior sequences. The missile callback references the first state function of the lightning behavior sequence.

When the Shambler is hunting, its running state functions invoke `ai_run()`. If no attack is pending and its enemy is visible, the shared `CheckAnyAttack()` function dispatches to `ShamCheckAttack()` through a classname check in `ai.qc`:

```c
	if (self.classname == "monster_shambler")
		return ShamCheckAttack ();
```

The implementation of `ShamCheckAttack()` in `fight.qc` is similar to that of `OgreCheckAttack()`. It considers melee attacks before missile attacks, but imposes an additional distance restriction on lightning:

```c
float() ShamCheckAttack =
{
	local vector	spot1, spot2;
	local entity	targ;
	local float		chance;
	local float		enemy_yaw;

	if (enemy_range == RANGE_MELEE)
	{
		if (CanDamage (self.enemy, self))
		{
			self.attack_state = AS_MELEE;
			return TRUE;
		}
	}

	if (time < self.attack_finished)
		return FALSE;

	if (!enemy_vis)
		return FALSE;

	targ = self.enemy;

// see if any entities are in the way of the shot
	spot1 = self.origin + self.view_ofs;
	spot2 = targ.origin + targ.view_ofs;

	if (vlen(spot1 - spot2) > 600)
		return FALSE;

	traceline (spot1, spot2, FALSE, self);

	if (trace_inopen && trace_inwater)
		return FALSE;			// sight line crossed contents

	if (trace_ent != targ)
	{
		return FALSE;	// don't have a clear shot
	}

// missile attack
	if (enemy_range == RANGE_FAR)
		return FALSE;

	self.attack_state = AS_MISSILE;
	SUB_AttackFinished (2 + 2*random());
	return TRUE;
};
```

A melee attack is selected when the enemy is in the `RANGE_MELEE` range category and passes `CanDamage()`. Recall that the range category is calculated using the entities' viewing positions and includes distances less than 120 units. This is not the melee reach of the eventual damage attempt. The implementation of `CanDamage()` is examined in *The Ogre: Throwing a Grenade*.

If the melee conditions fail, the function considers lightning. The attack cooldown must have expired, the enemy must be visible, and the distance between the viewing positions must be no greater than 600 units. A line trace between these positions must hit the enemy and must not report both open space and water. The final `RANGE_FAR` check is redundant given the preceding distance restriction: `range()` returns that category for distances of at least 1000 units.

Unlike `SoldierCheckAttack()`, the Shambler's selector does not use a random probability to decide whether an eligible ranged attack should be selected. The random value instead determines the interval supplied to `SUB_AttackFinished()`, between two and four seconds. The function establishes the attack cooldown relative to the time of selection, except on Nightmare difficulty, when it does not assign a new deadline. Melee selection precedes the cooldown check and is therefore not restricted by it.

```mermaid
flowchart TD
    accTitle: Shambler attack selection
    accDescr: Melee has priority. If it is unavailable, the cooldown, visibility, distance and attack path must permit lightning.
    A["ShamCheckAttack()"] --> B{"RANGE_MELEE and<br/>CanDamage()?"}
    B -->|Yes| C["AS_MELEE<br/>Return TRUE"]
    B -->|No| D{"Cooldown expired<br/>and enemy visible?"}
    D -->|No| N["Return FALSE"]
    D -->|Yes| E{"Viewing positions<br/>at most 600 units apart?"}
    E -->|No| N
    E -->|Yes| F["traceline()"]
    F --> G{"No open-water crossing<br/>and trace_ent is enemy?"}
    G -->|No| N
    G -->|Yes| H{"Not RANGE_FAR?"}
    H -->|No| N
    H -->|Yes| I["AS_MISSILE<br/>SUB_AttackFinished()<br/>Return TRUE"]
```

*Figure: Decision flow within `ShamCheckAttack()`. Arrows indicate control flow, not scheduled continuations. The caller has already checked `enemy_vis`.*

Selection does not begin either attack immediately. The selector assigns `AS_MELEE` or `AS_MISSILE` to `attack_state` and returns. On a subsequent invocation of `ai_run()`, `ai_run_melee()` or `ai_run_missile()` turns the monster toward its enemy. When `FacingIdeal()` succeeds, the applicable behavior callback is invoked and `attack_state` is restored to `AS_STRAIGHT`. Neither pending-attack helper repeats the selection tests. We examine this shared mechanism in *The Ogre: Choosing Between Attacks*.

## Attacking With Claws

### Choosing a Melee Variant

The Shambler can perform a two-handed smash, a left claw swipe or a right claw swipe. The `sham_melee()` function in `shambler.qc` chooses between them:

```c
void() sham_melee =
{
	local float chance;

	chance = random();
	if (chance > 0.6 || self.health == 600)
		sham_smash1 ();
	else if (chance > 0.3)
		sham_swingr1 ();
	else
		sham_swingl1 ();
};
```

A Shambler with exactly 600 health always begins the smash when this function is invoked. This is its initial health, not a flag identifying its first attack. An undamaged Shambler may perform the smash repeatedly.

At other health values, the approximate probabilities are 40% for a smash and 30% for each swipe. These probabilities describe the choice made by `sham_melee()`, not the overall frequency of attacks, because the claw swipes can schedule further swipes without invoking this function again.

### Smashing With Both Claws

The smash behavior sequence comprises `sham_smash1()` through `sham_smash12()`. These state functions invoke `ai_charge()` to turn toward the enemy and request movement. The tenth state function performs the only damage attempt:

```c
void() sham_smash10    =[      $smash10,      sham_smash11   ] {
local vector	delta;
local float 	ldmg;

	if (!self.enemy)
		return;
	ai_charge(0);

	delta = self.enemy.origin - self.origin;

	if (vlen(delta) > 100)
		return;
	if (!CanDamage (self.enemy, self))
		return;

	ldmg = (random() + random() + random()) * 40;
	T_Damage (self.enemy, self, self, ldmg);
	sound (self, CHAN_VOICE, "shambler/smack.wav", 1, ATTN_NORM);

	SpawnMeatSpray (self.origin + v_forward*16, crandom() * 100 * v_right);
	SpawnMeatSpray (self.origin + v_forward*16, crandom() * 100 * v_right);
};
```

The damage attempt checks that an enemy reference exists, invokes `ai_charge(0)` and calculates the distance between the entities' origins. Even with a requested movement distance of zero, `ai_charge()` invokes `ai_face()` and `movetogoal()`.

The enemy must be within 100 units and pass `CanDamage()`. The requested damage is the sum of three random values multiplied by 40, giving a nominal range of 0–120 and an expected value of approximately 60. The Shambler is both the attacker and inflictor in the call to `T_Damage()`. The impact sound and meat spray effects follow that call.

The damage attempt occurs nominally 0.9 seconds after the first state function. Whether it succeeds or returns early, its default continuation is `sham_smash11()`. The sequence subsequently returns to running at 1.2 seconds, assuming uninterrupted execution.

### Swiping With a Claw

The left and right claw behavior sequences each contain nine state functions. They use different animation frames and requested movement distances, but both invoke the same damage function in their seventh state function. These are the relevant declarations in `shambler.qc`:

```c
void() sham_swingl7 =[      $swingl7,      sham_swingl8   ] {ai_charge(5); ShamClaw(250);};
void() sham_swingr7 =[      $swingr7,      sham_swingr8   ] {ai_charge(6); ShamClaw(-250);};
```

The implementation of `ShamClaw()` is also in `shambler.qc`:

```c
void(float side) ShamClaw =
{
local vector	delta;
local float 	ldmg;

	if (!self.enemy)
		return;
	ai_charge(10);

	delta = self.enemy.origin - self.origin;

	if (vlen(delta) > 100)
		return;

	ldmg = (random() + random() + random()) * 20;
	T_Damage (self.enemy, self, self, ldmg);
	sound (self, CHAN_VOICE, "shambler/smack.wav", 1, ATTN_NORM);

	if (side)
	{
		makevectors (self.angles);
		SpawnMeatSpray (self.origin + v_forward*16, side * v_right);
	}
};
```

Each damage attempt requests a further 10 units of movement before measuring the distance to the enemy. The reach is again 100 units, but the damage calculation multiplies the sum of three random values by 20, giving a nominal range of 0–60 and an expected value of approximately 30.

The `side` argument determines the direction and magnitude of the initial velocity supplied to `SpawnMeatSpray()`, using the Shambler's right vector. It does not determine the damage or select an entity on that side of the monster. Like the smash, this attack attempts to damage `self.enemy`, not entities intersecting the animated claws.

An important difference is that `ShamClaw()` does not invoke `CanDamage()`. A swipe checks the enemy's distance when damage is attempted but does not explicitly check for an intervening obstruction. Although the initial melee selection included `CanDamage()`, the enemy or the surrounding geometry may have changed since then.

The following table compares the damage attempts in several melee implementations. The reach is measured between the entities' origins in each case.

| Function | Melee reach | Invokes `CanDamage()`? |
| --- | ---: | --- |
| `ai_melee()` | 60 | No |
| `chainsaw()` (Ogre) | 100 | Yes, before requesting movement |
| `Demon_Melee()` (Fiend) | 100 | Yes, after requesting movement |
| `sham_smash10()` | 100 | Yes |
| `ShamClaw()` | 100 | No |

The differences are in the damage attempts themselves, not merely the animation sequences. The absence of an obstruction test in `ShamClaw()` permits the code to call `T_Damage()` when a smash at the same positions would fail its `CanDamage()` test.

> **🔴 EDITORIAL — EXPERIMENT:** Arrange a thin obstruction between the Shambler and its enemy after melee selection, with their origins still within 100 units. Compare swipe and smash damage attempts; record the results of `CanDamage()` and the calls to `T_Damage()`.

### Alternating Claw Swipes

The last state function of each swipe sequence establishes `sham_run1()` as its default continuation. The function body may replace that continuation with the opposite swipe. In `shambler.qc`:

```c
void() sham_swingl9 =[      $swingl9,      sham_run1  ] {
ai_charge(8);
if (random()<0.5)
	self.think = sham_swingr1;
};

void() sham_swingr9 =[      $swingr9,      sham_run1  ] {ai_charge(1);
ai_charge(10);
if (random()<0.5)
	self.think = sham_swingl1;
};
```

Each replacement has an approximate probability of 50%. The assignment changes `think` without changing `nextthink`, so the other swipe begins through deferred execution rather than an immediate function call. The same decision is made at the end of the new sequence, allowing an uninterrupted series of alternating swipes.

```mermaid
flowchart TD
    accTitle: Alternating Shambler claw swipes
    accDescr: Each swipe may schedule the opposite swipe or running. The smash is not part of this continuation mechanism.
    L["sham_swingl1()"] -.-> LE["sham_swingl9()"]
    LE -. "50%" .-> R["sham_swingr1()"]
    R -.-> RE["sham_swingr9()"]
    RE -. "50%" .-> L
    LE -. "50%" .-> RUN["sham_run1()"]
    RE -. "50%" .-> RUN
```

*Figure: Alternative scheduled continuations of the claw behavior sequences. Dashed arrows represent deferred execution; intermediate state functions and interruptions are omitted. Probabilities are approximate.*

These continuations bypass `ai_run()`, `ShamCheckAttack()` and `sham_melee()`. Neither the original melee range category nor the initial `CanDamage()` test is reexamined. The decision to continue also does not depend on whether the preceding damage attempt succeeded. Each new swipe nevertheless performs its own distance check in `ShamClaw()`.

This resembles the Grunt's refire mechanism described in *The Grunt: Shooting at the Player*. Here, the continuation replacement is implemented directly and alternates between different behavior sequences rather than repeating the same one.

| Property | Smash | Claw swipe |
| --- | ---: | ---: |
| State functions | 12 | 9 |
| Nominal duration | 1.2 s | 0.9 s |
| Damage attempt | 0.9 s | 0.6 s |
| Nominal requested damage | 0–120 | 0–60 |
| Expected requested damage | 60 | 30 |
| May schedule another swipe | No | Yes |

The smash attempts more damage in a single sequence. The swipes attempt damage sooner and may sustain melee behavior without another attack-selection decision.

## Preparing and Discharging Lightning

The missile behavior begins with `sham_magic1()`. It initially turns the Shambler toward its enemy and plays a preparation sound. No damage is attempted during the first five state functions.

The third state function in `shambler.qc` extends the preparation interval and creates a separate entity:

```c
void() sham_magic3     =[      $magic3,       sham_magic4    ] {ai_face();self.nextthink = self.nextthink + 0.2;
local entity o;

self.effects = self.effects | EF_MUZZLEFLASH;
ai_face();
self.owner = spawn();
o = self.owner;
setmodel (o, "progs/s_light.mdl");
setorigin (o, self.origin);
o.angles = self.angles;
o.nextthink = time + 0.7;
o.think = SUB_Remove;
};
```

The state declaration schedules `sham_magic4()` 0.1 seconds later. Adding 0.2 to `nextthink` extends this interval to 0.3 seconds without adding another state function.

The function also creates an entity using `spawn()`, retains a reference in the Shambler's `owner` field and assigns the model `progs/s_light.mdl`. Its origin and orientation are copied from the Shambler. The effect entity is not configured as a damaging projectile; its scheduled function is `SUB_Remove()`, which removes it 0.7 seconds after creation.

The following state functions control the effect's animation and begin the discharge:

```c
void() sham_magic4     =[      $magic4,       sham_magic5    ]
{
self.effects = self.effects | EF_MUZZLEFLASH;
self.owner.frame = 1;
};
void() sham_magic5     =[      $magic5,       sham_magic6    ]
{
self.effects = self.effects | EF_MUZZLEFLASH;
self.owner.frame = 2;
};
void() sham_magic6     =[      $magic6,       sham_magic9    ]
{
remove (self.owner);
CastLightning();
sound (self, CHAN_WEAPON, "shambler/sboom.wav", 1, ATTN_NORM);
};
```

Notice that the state declarations select animation frames for the Shambler, while the assignments to `self.owner.frame` select animation frames for the separate entity. The entity does not advance its own animation sequence. The Shambler also sets `EF_MUZZLEFLASH` to request a transient lighting effect.

In `sham_magic6()`, the Shambler removes the effect entity explicitly, invokes `CastLightning()` and plays the discharge sound. If the Shambler enters a pain or death behavior before reaching this function, the effect still has its independently scheduled removal.

The remaining state functions are:

```c
void() sham_magic9     =[      $magic9,       sham_magic10   ]
{CastLightning();};
void() sham_magic10    =[      $magic10,      sham_magic11   ]
{CastLightning();};
void() sham_magic11    =[      $magic11,      sham_magic12   ]
{
if (skill == 3)
	CastLightning();
};
void() sham_magic12    =[      $magic12,      sham_run1	   ] {};
```

The default continuation of `sham_magic6()` is `sham_magic9()`. Although the model frame declarations include `$magic7` and `$magic8`, neither has an associated state function in this sequence. They are skipped.

The discharge begins nominally 0.7 seconds after the attack starts. Three invocations of `CastLightning()` occur at intervals of 0.1 seconds, with a fourth on Nightmare (`skill == 3`). The Shambler returns to running at 1.2 seconds if the sequence is not interrupted.

![Vertical timeline showing ten lightning state functions, the extended preparation interval, the preparation effect's lifetime and three discharges plus a fourth on Nightmare.](figures/lightning-timeline.svg)

*Figure: Nominal execution of the lightning behavior sequence, relative to entry into `sham_magic1()`. The preparation effect is normally removed at 0.7 seconds; its independently scheduled removal would occur at 0.9 seconds if not already removed. The timeline assumes uninterrupted execution and is not a measured runtime trace.*

> **🔴 EDITORIAL — EXPERIMENT:** Capture the preparation effect and lightning sequence in a controlled encounter. Add an optional contact sheet showing `$magic1`, `$magic3`, `$magic4`, `$magic5`, `$magic6`, `$magic9`, `$magic10`, `$magic11` and `$magic12`, with the preparation model frames distinguished from the Shambler's frames. Verify asset permissions before publication.
>
> *Figure: Selected animation frames from the Shambler's lightning attack, showing the preparation effect, discharge and recovery.*

## Casting Lightning

Each invocation of `CastLightning()` produces a visible lightning effect and attempts damage. The complete function in `shambler.qc` is:

```c
void() CastLightning =
{
	local	vector	org, dir;

	self.effects = self.effects | EF_MUZZLEFLASH;

	ai_face ();

	org = self.origin + '0 0 40';

	dir = self.enemy.origin + '0 0 16' - org;
	dir = normalize (dir);

	traceline (org, self.origin + dir*600, TRUE, self);

	WriteByte (MSG_BROADCAST, SVC_TEMPENTITY);
	WriteByte (MSG_BROADCAST, TE_LIGHTNING1);
	WriteEntity (MSG_BROADCAST, self);
	WriteCoord (MSG_BROADCAST, org_x);
	WriteCoord (MSG_BROADCAST, org_y);
	WriteCoord (MSG_BROADCAST, org_z);
	WriteCoord (MSG_BROADCAST, trace_endpos_x);
	WriteCoord (MSG_BROADCAST, trace_endpos_y);
	WriteCoord (MSG_BROADCAST, trace_endpos_z);

	LightningDamage (org, trace_endpos, self, 10);
};
```

The function turns the Shambler toward its enemy with `ai_face()` and calculates the lightning starting position, `org`, 40 units above the Shambler's origin. It computes a normalized direction, `dir`, toward a point 16 units above the enemy's origin. This is recalculated at each discharge; it does not use the enemy's earlier position or predict its movement. The lightning direction is calculated independently of the Shambler's current yaw.

The initial line trace begins at `org` and requests an endpoint of `self.origin + dir*600`. Note the difference between this expression and `org + dir*600`. The endpoint is calculated from the unadjusted origin, whereas the aiming direction is calculated from the elevated starting position. The requested endpoint is therefore 40 units below the endpoint that would result from extending the calculated direction 600 units from `org`. The requested segment generally does not point precisely at the selected aiming position, and its length is not necessarily 600 units.

![Side view showing the lightning origin 40 units above the Shambler's origin, an aim point 16 units above the enemy's origin, and the requested trace endpoint 40 units below the extrapolated aiming endpoint.](figures/lightning-aim-geometry.svg)

*Figure: Geometry of the initial line trace before clipping against the game world. The dashed line extends the calculated direction from `org`; the solid blue line connects `org` to the actual requested endpoint. Entity outlines are illustrative.*

The third argument to `traceline()` is `TRUE`. As implemented in `PF_traceline()` in `pr_cmds.c` and `SV_ClipToLinks()` in `world.c` of the GPL engine source, this excludes non-BSP entities from the collision query. Ordinary players and monsters therefore do not terminate this initial trace, but world geometry and solid brush entities can. The resulting `trace_endpos` is used for both the visual message and the subsequent damage function.

Contrast this with the line trace in `ShamCheckAttack()`. That earlier query uses viewing positions and includes ordinary solid entities. Its purpose is to establish a clear attack path before beginning the attack. The trace in `CastLightning()` defines a lightning segment at the time of discharge. It does not repeat the earlier range, water or enemy-hit tests.

## Displaying the Lightning

The calls to `WriteByte()`, `WriteEntity()` and `WriteCoord()` construct a `TE_LIGHTNING1` temporary entity message. The message contains an entity identifier for the Shambler and the two endpoints of the lightning segment. `MSG_BROADCAST` places the message in the server's unreliable datagram for transmission to clients.

Unlike the preparation effect created with `spawn()`, the lightning beam is not a separate server-side entity. The client constructs the visible effect from the message. A short examination of the GPL engine source explains why repeated discharges appear as continuous lightning.

In `WinQuake/cl_tent.c`, `CL_ParseTEnt()` handles this message using the lightning bolt model:

```c
	case TE_LIGHTNING1:				// lightning bolts
		CL_ParseBeam (Mod_ForName("progs/bolt.mdl", true));
		break;
```

`CL_ParseBeam()` searches for an existing beam associated with the supplied entity identifier. When it finds one, it updates the beam's model, endpoints and expiration time. The following excerpt shows the timing and position updates:

```c
			b->endtime = cl.time + 0.2;
			VectorCopy (start, b->start);
			VectorCopy (end, b->end);
```

A new beam is also initialized with a lifetime of 0.2 seconds. While the beam remains active, `CL_UpdateTEnts()` constructs temporary client-side model segments along the line. Successive Shambler discharges occur nominally 0.1 seconds apart, so timely receipt of their messages can keep the visible beam active across multiple updates. The beam may remain visible briefly after the final damage attempt.

The message does not describe which entities are hit or how much damage they receive. Those decisions occur in the game code, through the last statement of `CastLightning()`.

## Damaging Entities With Lightning

### Three Damage Traces

`CastLightning()` invokes `LightningDamage()` with the lightning starting and ending positions, the Shambler as the responsible entity, and a requested damage value of 10. This shared function in `weapons.qc` is also used by `W_FireLightning()`, the player's Lightning Gun implementation:

```c
void(vector p1, vector p2, entity from, float damage) LightningDamage =
{
	local entity		e1, e2;
	local vector		f;

	f = p2 - p1;
	normalize (f);
	f_x = 0 - f_y;
	f_y = f_x;
	f_z = 0;
	f = f*16;

	e1 = e2 = world;

	traceline (p1, p2, FALSE, self);
	if (trace_ent.takedamage)
	{
		particle (trace_endpos, '0 0 100', 225, damage*4);
		T_Damage (trace_ent, from, from, damage);
		if (self.classname == "player")
		{
			if (other.classname == "player")
				trace_ent.velocity_z = trace_ent.velocity_z + 400;
		}
	}
	e1 = trace_ent;

	traceline (p1 + f, p2 + f, FALSE, self);
	if (trace_ent != e1 && trace_ent.takedamage)
	{
		particle (trace_endpos, '0 0 100', 225, damage*4);
		T_Damage (trace_ent, from, from, damage);
	}
	e2 = trace_ent;

	traceline (p1 - f, p2 - f, FALSE, self);
	if (trace_ent != e1 && trace_ent != e2 && trace_ent.takedamage)
	{
		particle (trace_endpos, '0 0 100', 225, damage*4);
		T_Damage (trace_ent, from, from, damage);
	}
};
```

The function performs three line traces. The first uses the supplied endpoints, `p1` and `p2`. The second translates both endpoints by `f`, and the third translates them by `-f`. Unlike the initial trace in `CastLightning()`, each uses `FALSE` for the third argument, allowing ordinary solid entities to obstruct the query.

If the entity hit by the first trace is damageable, the function generates particles at the hit position and invokes `T_Damage()`. For the second and third traces, it additionally compares the reported hit entity against `e1` or `e2`, which are used to avoid repeated damage calls to the same entity. The player-specific velocity adjustment in the first branch does not apply to a Shambler invocation.

The function is not restricted to the Shambler's enemy. Another monster in a damage trace's path can receive damage instead. The traces may terminate before the displayed lightning endpoint. If the three traces hit different damageable entities, each can receive its own damage call.

There is a subtle qualification to the duplicate-hit checks: `e1` and `e2` are assigned from the shared global `trace_ent` *after* the preceding calls to `T_Damage()`. Damage processing can invoke other game logic, including death callbacks and map target activation. The saved entity reference is therefore not guaranteed to remain the original trace result if that logic performs another line trace. The code should not be described as guaranteeing exactly one damage call per entity per discharge under all circumstances.

### The Offset Calculation

The three traces are parallel, but their separation deserves closer examination. The original code is not equivalent to calculating a perpendicular unit vector and multiplying it by 16:

```c
	f = p2 - p1;
	normalize (f);
	f_x = 0 - f_y;
	f_y = f_x;
	f_z = 0;
	f = f*16;
```

The call to `normalize(f)` does not modify `f`. In the GPL engine source, `PF_normalize()` in `pr_cmds.c` calculates a new vector and copies it into the QuakeC return-value storage:

```c
	VectorCopy (newvalue, G_VECTOR(OFS_RETURN));
```

The return value is discarded in `LightningDamage()`. Furthermore, the assignments to `f_x` and `f_y` are sequential. The second assignment reads the newly assigned x component, not the original one.

Let the displacement `p2 - p1` have components `(dx, dy, dz)`. After the first component assignment, `f` is `(-dy, dy, dz)`. After the second and third assignments, it is `(-dy, -dy, 0)`. Scaling by 16 yields:

```text
f = (-16 * dy, -16 * dy, 0)
```

The offset lies in the horizontal plane and depends on the y component of the central trace's displacement. It is not generally perpendicular to the trace and can be far greater than 16 units. When `dy` is zero, all three requested line segments coincide.

![Schematic of three parallel damage traces terminating at separate entities, followed by two scaled overhead examples showing coincident traces and traces displaced by 1600 units in both horizontal coordinates.](figures/lightning-damage-traces.svg)

*Figure: The three damage traces and the actual offset calculation. The upper panel illustrates possible independent hit results without implying a particular offset geometry. The lower panels show the calculated requested segments for two example displacements, using equal x and y scales within each panel. They do not predict collision results.*

This implementation permits additional line traces far from the central lightning segment. Whether these traces reach damageable entities depends on the map geometry and the collision queries. The calculation itself is established by the source; its practical consequences are not established merely by the arithmetic.

> **🔴 EDITORIAL — EXPERIMENT:** Instrument `LightningDamage()` to record `p1`, `p2`, `f`, each trace's endpoints and hit entity, and each call to `T_Damage()`. Vary the central displacement and position damageable entities along the calculated offset segments. Also record `trace_ent` immediately before and after `T_Damage()` when damage invokes other game logic. Determine which cases produce distant hits or altered duplicate-hit results.

### Damage Across the Sequence

For each invocation of `CastLightning()`, the game code recalculates the lightning direction, performs the initial trace, writes the temporary effect message and immediately invokes `LightningDamage()`. The latter performs its three line traces and any applicable damage calls before the invocation returns.

```mermaid
flowchart TD
    accTitle: Immediate lightning calls and scheduled continuation
    accDescr: The magic six state immediately calls CastLightning, which performs an initial trace, writes the effect and calls LightningDamage. The next attack state is scheduled separately.
    A["sham_magic6()"] --> B["CastLightning()"]
    A -. "0.1 s" .-> C["sham_magic9()"]
    B --> D["ai_face()"]
    B --> E["traceline()"]
    B --> F["WriteByte(), WriteEntity(),<br/>WriteCoord()"]
    B --> G["LightningDamage()"]
    G --> H["traceline() × 3"]
    G --> I["T_Damage() for qualifying hits"]
```

*Figure: Immediate function calls (solid arrows) within a discharge and the default scheduled continuation (dashed arrow) to the next state function. Sibling call nodes summarize operations, not concurrent execution. The three damage traces and associated damage calls execute sequentially; other effects are omitted.*

Each qualifying hit supplies 10 to `T_Damage()`. Assuming the enemy receives one such call per discharge and the sequence completes uninterrupted, the nominal total is 30 on Easy, Normal and Hard, or 40 on Nightmare. These values are requested damage, not necessarily the reduction in health after shared damage processing.

The lightning can be interrupted by pain or death. In `sham_pain()`, a living Shambler may enter `sham_pain1()` if the random damage-dependent test and pain deadline permit it. That immediate state-function call replaces the lightning continuation. Even when no further discharge occurs, the last visual beam update may remain visible until its client-side expiration time.

The apparently sustained attack is thus a sequence of discrete hitscan damage attempts. The visible lightning's lifetime, direction and endpoints are not a complete description of the damage inflicted.

## Resisting Explosive Damage

The Shambler's initial health of 600 is not its only protection against damage. Its classname is examined at several call sites in shared game logic, where certain damage values are reduced before being supplied to `T_Damage()`.

The principal exception occurs in `T_RadiusDamage()` in `combat.qc`. After computing the damage appropriate to a candidate entity and checking `CanDamage()`, the function executes the following branch:

```c
						if (head.classname == "monster_shambler")
							T_Damage (head, inflictor, attacker, points*0.5);
						else
							T_Damage (head, inflictor, attacker, points);
```

A Shambler receives half the calculated damage. The reduction does not alter the radius of the explosion or the obstruction tests. For example, if the radius damage calculation produces 80 points for an eligible Shambler, the requested damage supplied to `T_Damage()` is 40. The general radius damage mechanism is examined in *The Ogre: Throwing a Grenade*.

A rocket also attempts direct impact damage. The impacted entity is excluded from the subsequent radius damage call, so the resistance must be implemented separately in this path. The relevant excerpt from `T_MissileTouch()` in `weapons.qc` is:

```c
	damg = 100 + random()*20;

	if (other.health)
	{
		if (other.classname == "monster_shambler")
			damg = damg * 0.5;	// mostly immune
		T_Damage (other, self, self.owner, damg );
	}

	// don't do radius damage to the other, because all the damage
	// was done in the impact
	T_RadiusDamage (self, self.owner, 120, other);
```

The nominal direct impact damage is 100–120, reduced to 50–60 if `other` is a Shambler and the direct damage branch executes. The subsequent call to `T_RadiusDamage()` excludes `other`. A Shambler struck directly does not receive both direct and radius damage from this rocket impact.

There is also an equivalent classname check in `T_BeamDamage()` in `combat.qc`. Despite its name, this function uses `findradius()` and `CanDamage()`, rather than the three line traces of `LightningDamage()`. No call sites for `T_BeamDamage()` occur in the GPL QuakeC source.

The resistance is not a general modifier in `T_Damage()`. Neither ordinary shotgun damage nor the `LightningDamage()` path applies this Shambler-specific reduction. Its resistance is a property implemented at particular damage-producing call sites, rather than through a dedicated field on the monster entity.

## Summary

The Shambler prioritizes melee attacks and can alternate claw swipes by replacing scheduled continuations, without repeating the ordinary attack-selection logic. Its ranged attack uses state functions to coordinate a preparation effect entity and a series of lightning discharges. Each discharge sends a visual effect message and performs three separate damage traces through shared game logic. The displayed beam is not a damaging projectile, and the geometry of the damage attempts need not match the displayed effect.

The Shambler also demonstrates how monster-specific behavior can be implemented outside the monster's own source file: the shared radius damage and rocket impact functions explicitly reduce damage to entities with its classname. In *The Vore: Homing Projectiles*, we examine a missile behavior that instead creates an independently thinking projectile entity.
