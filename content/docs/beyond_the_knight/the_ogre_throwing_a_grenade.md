---
title: "The Ogre: Throwing a Grenade"
weight: 50
---

# The Ogre: Throwing a Grenade

An Ogre fires a grenade that travels through the air, bounces off surfaces, and explodes. Unlike the Grunt's shotgun pellets, the grenade remains in the game world after firing. The player can move away from it, and another monster can encounter it before it reaches the player.

We examine how `OgreFireGrenade()` creates and configures a projectile entity, how engine physics and `OgreGrenadeTouch()` determine its movement and collision response, and how `OgreGrenadeExplode()` uses the shared functions `T_RadiusDamage()` and `CanDamage()` to damage nearby entities before the projectile is removed. The implementation examined is the GPL QuakeC v1.01 source and the original GPL engine's WinQuake implementation.

## Firing a Projectile

In *The Grunt: Shooting at the Player*, we examined `FireBullets()`, which performs line traces to determine what the Grunt's shotgun pellets hit. Collision detection and damage processing occur during firing. This is a hitscan attack: there are no independently moving pellet entities.

An Ogre's grenade is different. Firing creates an entity that moves through the world under the control of the engine. The grenade has its own velocity, touch callback, and scheduled function. It can remain in the world while the Ogre performs other behaviors.

The Ogre registers `ogre_nail1()` as its missile behavior callback in `monster_ogre()`. We examined the selection and initiation of this behavior in *The Ogre: Choosing Between Attacks*. The firing behavior sequence in `ogre.qc` is as follows:

```c
void() ogre_nail1	=[	$shoot1,		ogre_nail2	] {ai_face();};
void() ogre_nail2	=[	$shoot2,		ogre_nail3	] {ai_face();};
void() ogre_nail3	=[	$shoot2,		ogre_nail4	] {ai_face();};
void() ogre_nail4	=[	$shoot3,		ogre_nail5	] {ai_face();OgreFireGrenade();};
void() ogre_nail5	=[	$shoot4,		ogre_nail6	] {ai_face();};
void() ogre_nail6	=[	$shoot5,		ogre_nail7	] {ai_face();};
void() ogre_nail7	=[	$shoot6,		ogre_run1	] {ai_face();};
```

Seven state functions select six distinct animation frames. Each invokes `ai_face()` to turn the Ogre toward its enemy. The second animation frame is selected twice, and the grenade is created by an immediate call to `OgreFireGrenade()` in `ogre_nail4()`. The final default continuation is `ogre_run1()`.

The grenade's scheduled explosion is established 2.5 seconds after firing. In an uninterrupted sequence, the Ogre can resume running about 0.4 seconds after firing, well before the grenade explodes by timeout.

```mermaid
flowchart TD
    A["ogre_nail1() to ogre_nail3()"] -.->|"0.3 s from entry"| B["ogre_nail4()"]
    B -.-> C["ogre_nail5() to ogre_nail7()"]
    C -.->|"0.7 s from entry"| D["ogre_run1()"]
    B --> E["OgreFireGrenade()"]
    E --> F["Create grenade entity"]
    F -.->|"2.5 s after firing"| G["OgreGrenadeExplode()"]
```

*Figure: The Ogre's firing behavior sequence and the independently scheduled grenade explosion. Solid arrows indicate immediate operations; dashed arrows indicate scheduled execution, with groups of successive state functions abbreviated. Timing assumes ordinary 0.1-second scheduling and no interruptions or earlier explosion.*

> **🔴 EDITORIAL — EXPERIMENT:** Capture the firing animation and the grenade remaining in flight as the Ogre resumes running. Verify the model pose at the invocation of `OgreFireGrenade()`.

*Figure: Intended gameplay capture showing the Ogre firing a grenade and returning to its running animation while the grenade remains in flight.*

## Creating the Grenade

The function `OgreFireGrenade()` in `ogre.qc` creates and configures the projectile:

```c
void() OgreFireGrenade =
{
	local	entity missile, mpuff;

	self.effects = self.effects | EF_MUZZLEFLASH;

	sound (self, CHAN_WEAPON, "weapons/grenade.wav", 1, ATTN_NORM);

	missile = spawn ();
	missile.owner = self;
	missile.movetype = MOVETYPE_BOUNCE;
	missile.solid = SOLID_BBOX;

// set missile speed

	makevectors (self.angles);

	missile.velocity = normalize(self.enemy.origin - self.origin);
	missile.velocity = missile.velocity * 600;
	missile.velocity_z = 200;

	missile.avelocity = '300 300 300';

	missile.angles = vectoangles(missile.velocity);

	missile.touch = OgreGrenadeTouch;

// set missile duration
	missile.nextthink = time + 2.5;
	missile.think = OgreGrenadeExplode;

	setmodel (missile, "progs/grenade.mdl");
	setsize (missile, '0 0 0', '0 0 0');
	setorigin (missile, self.origin);
};
```

The function first establishes a muzzle-flash effect on the Ogre and requests playback of its firing sound. It then allocates a new entity using the `spawn()` built-in function. The engine implements this operation through `PF_Spawn()` in `pr_cmds.c` and `ED_Alloc()` in `pr_edict.c`.

The local variable `missile` holds an entity reference to the new grenade. The global `self` continues to refer to the Ogre. The new entity does not inherit the Ogre's fields; its configuration is established explicitly.

The assignment to `missile.owner` retains a reference to the Ogre after the firing function returns. This relationship serves two purposes: the engine can exclude the owner from ordinary projectile movement collision, and the game code can identify the attacker when the grenade explodes. The grenade does not retain the Ogre's `enemy` reference or attempt to follow it.

```mermaid
flowchart TD
    O["Ogre entity"] -->|"enemy"| P["Player entity"]
    G["Grenade entity"] -->|"owner"| O
    G --- F["velocity · movetype · solid"]
    G --- T["touch · think · nextthink"]
```

*Figure: Relationships between the Ogre, its enemy, and the grenade after firing. Directed arrows represent entity references; undirected lines associate selected entity fields with the grenade. The Ogre and grenade retain independent runtime state.*

The grenade's movement type is `MOVETYPE_BOUNCE`, which selects gravity-affected movement with bouncing collisions. Its solidity is `SOLID_BBOX`, allowing it to encounter solid entities during movement. These fields specify different properties: how the engine moves the entity and how the entity participates in collision-related operations.

The model `progs/grenade.mdl` is precached in `monster_ogre()`. After assigning the model, the firing function uses `setsize()` to replace the model-related bounds with zero extents. The grenade therefore has a point-sized bounding box for its ordinary movement traces, despite the dimensions of its visible model.

The initial position is established by `setorigin(missile, self.origin)`. The grenade starts at the Ogre's origin, not its viewing position or a position offset from the visible weapon. As we shall see, the owner relationship allows movement traces to exclude the Ogre even though the grenade begins inside it.

## Launching the Grenade

Three statements in `OgreFireGrenade()` calculate the grenade's initial velocity:

```c
	missile.velocity = normalize(self.enemy.origin - self.origin);
	missile.velocity = missile.velocity * 600;
	missile.velocity_z = 200;
```

The displacement from the Ogre's origin to its enemy's origin is normalized and scaled by 600. The vertical component is then replaced with 200. This replacement is important: 600 is the magnitude of the intermediate vector, not necessarily the magnitude of the final velocity.

For example, consider an enemy displaced by 300 game-world units along the positive X axis, at the same elevation as the Ogre.

| Operation | Vector |
|---|---|
| Displacement | `(300, 0, 0)` |
| Normalized displacement | `(1, 0, 0)` |
| Scaled displacement | `(600, 0, 0)` |
| Initial velocity | `(600, 0, 200)` |

The horizontal components depend on the original three-dimensional displacement. If the enemy is above or below the Ogre, some of the magnitude of the intermediate vector is allocated to its vertical component, reducing the resulting horizontal speed. In either case, the final vertical component is 200 game-world units per second.

Although the function invokes `makevectors(self.angles)`, the velocity calculation does not use the resulting forward, right, or up vectors. The Ogre's current yaw does not directly determine the grenade's launch direction. Nor does the calculation use the enemy's velocity or solve for a trajectory that will intersect its future position.

The function also establishes an angular velocity of `'300 300 300'` and derives the initial orientation from the velocity vector using `vectoangles()`. Angular velocity causes the model to rotate during flight; it does not steer the grenade.

## Moving and Bouncing

The Ogre has no game code for advancing the grenade through successive positions. Instead, the engine's `SV_Physics()` dispatches entities with `MOVETYPE_BOUNCE` to `SV_Physics_Toss()` in `sv_phys.c`.

The engine first calls `SV_RunThink()` to execute the entity's scheduled function if due. If the entity has `FL_ONGROUND` set, the ordinary Quake implementation then returns without moving it. Otherwise, the engine checks velocity, applies gravity, updates orientation, and attempts movement.

The relevant gravity operation in `SV_AddGravity()` is:

```c
	ent->v.velocity[2] -= ent_gravity * sv_gravity.value * host_frametime;
```

For the grenade's default gravity multiplier of 1 and the default `sv_gravity` of 800, the engine decreases the vertical velocity by 800 times the engine frame duration. The grenade initially rises, then descends if unobstructed.

The following lines from `SV_Physics_Toss()` calculate and attempt the displacement for the current engine frame:

```c
	VectorScale (ent->v.velocity, host_frametime, move);
	trace = SV_PushEntity (ent, move);
```

`SV_PushEntity()` performs a movement trace using `SV_Move()`, updates the entity's origin to the trace endpoint, and updates its spatial links. If the trace encounters an entity, it invokes `SV_Impact()`, which can execute the registered touch callbacks. Thus the actual displacement may be shorter than the requested displacement.

When a collision occurs and the grenade remains allocated, `SV_Physics_Toss()` can subsequently modify its velocity using `ClipVelocity()`. For `MOVETYPE_BOUNCE`, the bounce factor passed to this function is 1.5. Ignoring the rounding of small velocity components, the operation subtracts 1.5 times the component of the incoming velocity along the collision plane's normal. This reverses that component and reduces its magnitude by half, leaving the tangential component unchanged.

![Side view of the initial grenade trajectory under gravity and the incoming and outgoing velocity vectors at a horizontal floor collision.](figures/grenade-trajectory.svg)

*Figure: Illustrative grenade trajectory for equal-elevation aiming and the response to a horizontal floor collision. The upper panel uses a continuous approximation of gravity with an illustrative floor 24 units below the launch origin; it is not an engine-frame trace. Arrows in both panels represent vectors.*

After clipping the velocity, the engine tests whether the collision plane has a vertical normal component greater than 0.7. For a bouncing entity, if the resulting vertical velocity is less than 60, the engine sets `FL_ONGROUND`, records `groundentity`, and clears both linear and angular velocity.

The grenade can therefore come to rest without exploding. Because thinking is performed before the ground-state check in `SV_Physics_Toss()`, its scheduled explosion remains eligible to execute. Movement and thinking are independent engine responsibilities.

> **🔴 EDITORIAL — EXPERIMENT:** Record grenade origin and velocity on successive engine frames in an unobstructed test area, including the first bounce and transition to rest. Compare the recorded path with the illustrative trajectory.

## Responding to Contact

The grenade registers `OgreGrenadeTouch()` as its touch callback. When the engine invokes this function through `SV_Impact()`, `self` represents the grenade and `other` represents the contacted entity.

The complete callback in `ogre.qc` is short:

```c
void() OgreGrenadeTouch =
{
	if (other == self.owner)
		return;		// don't explode on owner
	if (other.takedamage == DAMAGE_AIM)
	{
		OgreGrenadeExplode();
		return;
	}
	sound (self, CHAN_VOICE, "weapons/bounce.wav", 1, ATTN_NORM);	// bounce sound
	if (self.velocity == '0 0 0')
		self.avelocity = '0 0 0';
};
```

The callback first excludes the grenade's owner. This is complemented by collision filtering in `SV_ClipToLinks()` in `world.c`:

```c
			if (PROG_TO_EDICT(clip->passedict->v.owner) == touch)
				continue;	// don't clip against owner
```

Ordinary movement traces exclude the moving entity's owner and, through the preceding condition in the engine function, entities owned by the moving entity. The grenade's owner check in the touch callback is therefore not its only protection against contact with the Ogre. Neither mechanism grants the Ogre immunity to explosion damage.

The second condition tests the contacted entity's `takedamage` field for the specific value `DAMAGE_AIM`. The shared monster startup functions in `monsters.qc` assign this value to ordinary active monsters, and player initialization in `client.qc` assigns it to players. Contact with such an entity immediately invokes `OgreGrenadeExplode()`.

The grenade does not check whether the contacted entity is the Ogre's enemy. A different monster can initiate the explosion just as the player can. Also, the callback does not inflict a separate amount of direct-contact damage. Instead, the explosion performs radius damage processing.

For other contacts, including ordinary walls and floors, the callback requests a bounce sound. An entity configured with `DAMAGE_YES` rather than `DAMAGE_AIM` likewise does not initiate an explosion solely through contact. The callback clears angular velocity if linear velocity is already zero. The actual bouncing and ordinary stopping response occur in the engine, after the callback returns.

| Contacted entity | Callback response |
|---|---|
| Owner | Return without exploding |
| Entity with `DAMAGE_AIM`, other than owner | Invoke `OgreGrenadeExplode()` immediately |
| Other entity or world surface | Request bounce sound; clear angular velocity if velocity is zero |

> **🔴 EDITORIAL — EXPERIMENT:** Verify these contact responses using ordinary world geometry, a player, another monster, and a shootable entity configured with `DAMAGE_YES`.

## Exploding the Grenade

The grenade can explode without contacting a damageable entity. The firing function establishes the timeout using its `think` and `nextthink` fields:

```c
	missile.nextthink = time + 2.5;
	missile.think = OgreGrenadeExplode;
```

The same ordinary function is invoked either immediately by the touch callback or through deferred execution when the scheduled think time is due. The grenade can still be airborne or already resting when the latter occurs.

Here is the complete `OgreGrenadeExplode()` function in `ogre.qc`:

```c
void() OgreGrenadeExplode =
{
	T_RadiusDamage (self, self.owner, 40, world);
	sound (self, CHAN_VOICE, "weapons/r_exp3.wav", 1, ATTN_NORM);

	WriteByte (MSG_BROADCAST, SVC_TEMPENTITY);
	WriteByte (MSG_BROADCAST, TE_EXPLOSION);
	WriteCoord (MSG_BROADCAST, self.origin_x);
	WriteCoord (MSG_BROADCAST, self.origin_y);
	WriteCoord (MSG_BROADCAST, self.origin_z);

	self.velocity = '0 0 0';
	self.touch = SUB_Null;
	setmodel (self, "progs/s_explod.spr");
	self.solid = SOLID_NOT;
	s_explode1 ();
};
```

The function first performs radius damage processing, then requests sound and visual effects and transforms the grenade into an entity displaying the explosion animation. The initial call to `s_explode1()` establishes a new scheduled continuation, replacing the original timeout when the explosion was initiated by contact.

The arguments supplied to `T_RadiusDamage()` identify two different entities involved in the attack:

| Parameter | Argument | Meaning |
|---|---|---|
| `inflictor` | `self` | The grenade delivering damage |
| `attacker` | `self.owner` | The Ogre responsible for the attack |
| `damage` | `40` | Starting value for the damage calculation |
| `ignore` | `world` | Entity explicitly excluded from consideration |

We examined the distinction between attacker and inflictor in *Taking Damage and Feeling Pain*. Here it is essential: the grenade determines the position of the explosion, but the Ogre is credited with causing the damage. Neither the contacted entity nor the Ogre's enemy is passed to `T_RadiusDamage()`.

## Applying Radius Damage

The shared function `T_RadiusDamage()` in `combat.qc` finds nearby entities, calculates damage based on distance, checks whether damage can reach each recipient, and invokes `T_Damage()` independently for eligible entities.

```c
void(entity inflictor, entity attacker, float damage, entity ignore) T_RadiusDamage =
{
	local	float 	points;
	local	entity	head;
	local	vector	org;

	head = findradius(inflictor.origin, damage+40);

	while (head)
	{
		if (head != ignore)
		{
			if (head.takedamage)
			{
				org = head.origin + (head.mins + head.maxs)*0.5;
				points = 0.5*vlen (inflictor.origin - org);
				if (points < 0)
					points = 0;
				points = damage - points;
				if (head == attacker)
					points = points * 0.5;
				if (points > 0)
				{
					if (CanDamage (head, inflictor))
					{	// shambler takes half damage from all explosions
						if (head.classname == "monster_shambler")
							T_Damage (head, inflictor, attacker, points*0.5);
						else
							T_Damage (head, inflictor, attacker, points);
					}
				}
			}
		}
		head = head.chain;
	}
};
```

### Finding Nearby Entities

The `findradius()` built-in function is invoked with the inflictor's origin and a radius of `damage + 40`. For the Ogre's grenade this is 80 game-world units.

The implementation of `PF_findradius()` in `pr_cmds.c` iterates over server edicts, excluding the world edict, free edicts, and entities with `SOLID_NOT`. For each remaining entity, it calculates the distance from the query position to the center of the entity's bounding box. If the distance exceeds the specified radius, the entity is excluded.

The result is not an array. The built-in function constructs a chain using the existing `chain` entity fields and returns an entity reference to its first element. The chain terminates with a reference to `world`. The chain is constructed in reverse edict iteration order, not sorted by distance. It can include the grenade itself and entities that cannot receive damage.

```mermaid
flowchart TD
    A["findradius() returns head"] --> B["Entity A"]
    B -->|"chain"| C["Entity B"]
    C -->|"chain"| D["Entity C"]
    D -->|"chain"| E["world"]
```

*Figure: An illustrative chain of entities returned by `findradius()`. Arrows represent entity references, not function calls. Each invocation of the built-in function writes the `chain` fields of the matching entities.*

`T_RadiusDamage()` traverses the chain using `while (head)` and `head = head.chain`. It considers each entity except `ignore` and requires a nonzero `takedamage` value. Unlike `OgreGrenadeTouch()`, the function does not require the particular value `DAMAGE_AIM`.

### Calculating Damage

For each eligible entity, `T_RadiusDamage()` calculates the center of its bounding box:

```c
				org = head.origin + (head.mins + head.maxs)*0.5;
```

The average of `mins` and `maxs` is the offset from the entity's origin to the bounding-box center. The resulting position is not necessarily the entity's origin, viewing position, or nearest point to the explosion.

The function then subtracts half the distance to this position from the supplied damage value. The resulting `points` value for the Ogre's grenade is:

$$
\text{points} = 40 - \frac{d}{2}
$$

where $d$ is the distance from the grenade's origin to the center of the recipient's bounding box. Damage decreases by one point for each additional two game-world units of distance.

If the recipient is the attacker, the calculated damage is halved. The Ogre can therefore damage itself with its grenade, although the calculated amount is reduced. Only positive values of `points` are considered further.

![Graph of calculated grenade damage against distance, showing ordinary damage falling from 40 to zero and damage to the attacker falling from 20 to zero at 80 units.](figures/grenade-radius-damage.svg)

*Figure: Calculated radius damage for an Ogre grenade as a function of distance to the recipient's bounding-box center. The lines show values before obstruction testing, the Shambler-specific modifier, and subsequent processing by `T_Damage()`.*

At exactly 80 units an entity may be returned by `findradius()` but receives no damage because `points` is zero. The query radius and the distance at which calculated damage reaches zero coincide in this example. This is not generally the case: the query radius is `damage + 40`, whereas the calculated damage reaches zero at twice the initial damage value.

### Testing Whether Damage Can Reach an Entity

An entity within the calculated damage distance may be separated from the grenade by a wall. Before applying damage, `T_RadiusDamage()` invokes `CanDamage(head, inflictor)`.

The shared function `CanDamage()` in `combat.qc` is also used by melee attacks. Here it determines whether there is a sufficiently unobstructed path from the explosion to a potential recipient:

```c
float(entity targ, entity inflictor) CanDamage =
{
// bmodels need special checking because their origin is 0,0,0
	if (targ.movetype == MOVETYPE_PUSH)
	{
		traceline(inflictor.origin, 0.5 * (targ.absmin + targ.absmax), TRUE, self);
		if (trace_fraction == 1)
			return TRUE;
		if (trace_ent == targ)
			return TRUE;
		return FALSE;
	}

	traceline(inflictor.origin, targ.origin, TRUE, self);
	if (trace_fraction == 1)
		return TRUE;
	traceline(inflictor.origin, targ.origin + '15 15 0', TRUE, self);
	if (trace_fraction == 1)
		return TRUE;
	traceline(inflictor.origin, targ.origin + '-15 -15 0', TRUE, self);
	if (trace_fraction == 1)
		return TRUE;
	traceline(inflictor.origin, targ.origin + '-15 15 0', TRUE, self);
	if (trace_fraction == 1)
		return TRUE;
	traceline(inflictor.origin, targ.origin + '15 -15 0', TRUE, self);
	if (trace_fraction == 1)
		return TRUE;

	return FALSE;
};
```

For an ordinary entity, the function first traces from the inflictor's origin to the recipient's origin. If `trace_fraction` is 1, the trace reached its requested endpoint and the function returns `TRUE`.

If that test fails, the function tries up to four additional line traces, toward positions offset from the recipient's origin by 15 units along both horizontal axes. These offsets are fixed; they are not calculated from the recipient's bounding box or rotated with its orientation. The first successful trace is sufficient to permit the calculated damage. If all five traces fail, the function returns `FALSE`.

![Two overhead views of the five CanDamage sample positions: a partial wall leaves two possible traces clear, whereas a full wall obstructs all five.](figures/grenade-can-damage.svg)

*Figure: Possible line traces performed by `CanDamage()` for an ordinary entity. Solid teal lines represent unobstructed traces; dashed rust lines terminate at obstructions. The dashed bounding box is illustrative. All five possible paths are shown for comparison; the actual function stops at the first successful trace.*

Note that the damage calculation measures distance to the bounding-box center, whereas the ordinary obstruction test samples the recipient's origin and positions offset from it. These need not be the same positions.

The third argument to `traceline()` is `TRUE`. In the GPL engine, `PF_traceline()` passes this value to `SV_Move()` as `MOVE_NOMONSTERS`. The engine checks world geometry but excludes linked entities whose solidity is not `SOLID_BSP` from ordinary movement clipping in this mode. Consequently, an ordinary monster's bounding box does not shield another monster from the explosion. World geometry and solid brush-model entities can obstruct the traces.

The final argument to `traceline()` is `self`, which is the grenade in this invocation. This identifies the entity to exclude from the trace, rather than the recipient. The trace mode is different from the grenade's ordinary movement trace, which can collide with monster bounding boxes.

For a recipient with `MOVETYPE_PUSH`, such as a moving brush-model entity, `CanDamage()` uses a separate branch. It traces to the midpoint of the entity's absolute bounding box extents rather than its origin. The test succeeds if the trace reaches that point or encounters the recipient itself. This accommodates brush-model entities for which the origin is not a useful position to test.

> **🔴 EDITORIAL — EXPERIMENT:** Compare explosion damage with a monster fully behind a wall, partially exposed around a corner, and behind another monster. Log the attempted traces and their results to confirm the examples.

### Damaging Each Eligible Entity

After checking the distance and `CanDamage()`, `T_RadiusDamage()` invokes `T_Damage()` with the grenade as inflictor and the Ogre as attacker. A special case halves the damage again if the recipient's classname is `monster_shambler`. We examine this distinction in *The Shambler: Claws and Lightning*.

The following diagram summarizes the shared radius damage function.

```mermaid
flowchart TD
    A["findradius(inflictor.origin, damage + 40)"] --> B{"head is not world?"}
    B -->|No| Z["Return"]
    B -->|Yes| C{"head is not ignore and takedamage is nonzero?"}
    C -->|No| N["head = head.chain"]
    C -->|Yes| D["Calculate distance-based points"]
    D --> E{"head is attacker?"}
    E -->|Yes| F["Halve points"]
    E -->|No| G{"points > 0?"}
    F --> G
    G -->|No| N
    G -->|Yes| H{"CanDamage(head, inflictor)?"}
    H -->|No| N
    H -->|Yes| I{"head is monster_shambler?"}
    I -->|Yes| J["T_Damage() with points * 0.5"]
    I -->|No| K["T_Damage() with points"]
    J --> N
    K --> N
    N --> B
```

*Figure: Control flow of `T_RadiusDamage()`. Each entity in the returned chain is considered separately. Arrows represent control flow within the function, including immediate calls to the indicated helpers; there is no deferred execution in the loop.*

Consider an illustrative explosion involving a player, a Grunt, the firing Ogre, and a monster behind a wall. Assume their bounding-box centers are at the following distances and that all four entities are returned by `findradius()` and have nonzero `takedamage` values.

| Recipient | Distance | `CanDamage()` | Damage passed to `T_Damage()` |
|---|---:|---|---:|
| Player | 20 | `TRUE` | 30 |
| Grunt | 40 | `TRUE` | 20 |
| Firing Ogre | 60 | `TRUE` | 5 |
| Monster behind wall | 30 | `FALSE` | None |

The initial damage value of 40 is not a budget divided among the recipients. Each recipient receives an independently calculated damage value. The amounts in the table are arguments to `T_Damage()`, not necessarily reductions in health, which depend on the shared damage processing examined in *Taking Damage and Feeling Pain*.

## Damaging Another Monster

The preceding example reveals how the Ogre can damage another monster without deliberately attacking it. Suppose both the Ogre and the Grunt are hunting the player. A grenade fired by the Ogre explodes near the Grunt, which survives the resulting damage.

The invocation of `T_Damage()` for the Grunt can be expressed as follows using illustrative entity variable names:

```c
T_Damage(grunt, grenade, ogre, 20);
```

The inflictor is the grenade, but the attacker is the Ogre. After reducing the Grunt's health, `T_Damage()` temporarily changes `self` to the Grunt to process its reaction to the damage. The Grunt and Ogre have different classnames, and the Ogre is neither the Grunt itself nor its current enemy. The relevant branch of `T_Damage()` therefore retains the player in the Grunt's `oldenemy` field, assigns the Ogre to `enemy`, and invokes `FoundTarget()`.

As examined in *Waking Up and Hunting*, `FoundTarget()` uses `HuntTarget()` to prepare the monster to hunt its newly established enemy. The Grunt's pain callback can subsequently affect its scheduled continuation. Once ordinary pursuit and attack behavior resume, these mechanisms can operate against the Ogre rather than the player.

```mermaid
sequenceDiagram
    participant O as Ogre
    participant G as Grenade
    participant E as Engine
    participant C as Shared game logic
    participant M as Grunt

    O->>G: OgreFireGrenade() creates entity
    Note over O,G: self = Ogre
    Note over G: owner = Ogre
    Note over G: Explosion scheduled at time + 2.5

    E->>G: Movement and collision
    E->>G: OgreGrenadeTouch()
    Note over G: self = grenade
    G->>G: OgreGrenadeExplode()
    G->>C: T_RadiusDamage(grenade, ogre, 40, world)
    C->>C: findradius() and CanDamage()
    C->>C: T_Damage(grunt, grenade, ogre, 20)
    Note over C,M: self temporarily becomes Grunt
    C->>M: Assign Ogre as enemy
    C->>C: FoundTarget() and pain callback
    Note over C,G: Restore self to grenade
    Note over C: Process any remaining recipients
    G->>G: s_explode1()
```

*Figure: Illustrative multi-entity sequence for a contact-initiated explosion that damages a Grunt. Solid arrows represent immediate calls or labeled engine and entity operations. Participants identify entities and code responsibilities, not object methods. Other recipients, intermediate calls, and returns are omitted.*

> **🔴 EDITORIAL — EXPERIMENT:** Arrange a nonfatal grenade explosion near a Grunt hunting the player. Record the target, attacker, inflictor, `enemy` and `oldenemy` in `T_Damage()` and capture the subsequent change of behavior.

*Figure: Intended gameplay capture showing a grenade damaging a Grunt, followed by the Grunt hunting the Ogre.*

## Presenting the Explosion and Removing the Entity

After `T_RadiusDamage()` returns, `OgreGrenadeExplode()` requests an explosion sound and sends a `TE_EXPLOSION` temporary entity message containing the grenade's origin. The client-side implementation in `CL_ParseTEnt()` in `cl_tent.c` uses this position to produce a particle explosion, dynamic light, and explosion sound. These effects do not themselves perform damage processing.

The remaining statements transform the grenade itself:

```c
	self.velocity = '0 0 0';
	self.touch = SUB_Null;
	setmodel (self, "progs/s_explod.spr");
	self.solid = SOLID_NOT;
	s_explode1 ();
```

The function clears linear velocity, replaces the touch callback with `SUB_Null()`, assigns the explosion sprite model, changes solidity to `SOLID_NOT`, and immediately invokes `s_explode1()`. The entity is reused rather than replaced with another QuakeC entity.

Notice that the function does not change `movetype` or explicitly clear angular velocity. An explosion initiated while airborne can therefore still undergo subsequent engine physics. The position sent in the temporary entity message, however, is the grenade's position at the time of the explosion.

> **🔴 EDITORIAL — EXPERIMENT:** Observe an airborne timeout explosion and record the entity's subsequent positions. Verify whether the explosion sprite visibly moves after the temporary explosion effect appears.

The explosion animation is implemented by six shared state functions in `weapons.qc`:

```c
void()	s_explode1	=	[0,		s_explode2] {};
void()	s_explode2	=	[1,		s_explode3] {};
void()	s_explode3	=	[2,		s_explode4] {};
void()	s_explode4	=	[3,		s_explode5] {};
void()	s_explode5	=	[4,		s_explode6] {};
void()	s_explode6	=	[5,		SUB_Remove] {};
```

The immediate invocation of `s_explode1()` selects frame 0 and schedules `s_explode2()`. The empty function bodies and default continuations advance the sprite animation without performing any additional damage attempts. The final state function schedules `SUB_Remove()` rather than another animation frame.

The removal function is defined in `subs.qc`:

```c
void() SUB_Remove = {remove(self);};
```

The `remove()` built-in function ultimately invokes `ED_Free()` in `pr_edict.c`, which unlinks the entity, marks its edict as free, clears selected fields, and sets `nextthink` to -1. The edict is available for subsequent reuse according to the engine's allocation policy. Under uninterrupted execution with ordinary state-function scheduling, removal occurs approximately 0.6 seconds after the explosion begins.

```mermaid
flowchart TD
    A["OgreFireGrenade()"] --> B["Active grenade"]
    B -->|"Engine movement and non-exploding contact"| B
    B -->|"Engine stops bouncing"| C["Resting grenade"]
    B -->|"Touch callback calls on DAMAGE_AIM contact"| D["OgreGrenadeExplode()"]
    B -.->|"Timeout"| D
    C -.->|"Timeout"| D
    D --> R["T_RadiusDamage()"]
    D --> S["s_explode1() after damage and effects"]
    S -.-> T["s_explode2() to s_explode6()"]
    T -.-> U["SUB_Remove()"]
    U --> V["remove(self)"]
```

*Figure: Conceptual grenade lifecycle, from creation to removal. Solid arrows represent immediate calls or explicitly labeled changes in physical condition and engine events. Dashed arrows represent scheduled execution; successive explosion state functions are abbreviated. The timeout is established only once at firing and can be replaced by the explosion animation's scheduled continuation.*

The diagram shows the ordinary execution paths, rather than every possible interaction with other entities. The active, resting, and exploding conditions in the diagram are not explicit state values in QuakeC. They arise from the grenade's runtime state, including velocity, flags, solidity, model, and callbacks. The Ogre need not participate in any of these transitions after creating the grenade.

## Summary

The Ogre's missile attack creates an independent projectile entity. Its initial velocity and movement type determine how the engine moves it, while its touch callback and scheduled think function provide two paths to the same explosion function. The explosion reuses shared animation and entity removal mechanisms to complete the projectile's lifecycle.

The shared radius damage function determines recipients spatially, calculates damage based on distance, and tests for obstructions before invoking `T_Damage()`. By distinguishing the grenade as inflictor from the Ogre as attacker, the same mechanism supports accidental damage to other monsters and their subsequent reactions. In *The Fiend: Leaping at the Player*, we examine how velocity-based movement and touch callbacks can implement an attack using the monster's own entity instead of a separate projectile.
