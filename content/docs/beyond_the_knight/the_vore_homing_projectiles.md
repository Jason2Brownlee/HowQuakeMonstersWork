---
title: "The Vore: Homing Projectiles"
weight: 130
---

# The Vore: Homing Projectiles

A Vore launches a spinning projectile that changes direction as the player moves. Unlike an Ogre's grenade, it does not simply follow the trajectory established at launch. It continues to pursue the player, even after the Vore has finished attacking. Killing the Vore does not necessarily end the pursuit.

The implementation in `shalrath.qc` consists of three principal functions: `ShalMissile()` creates the projectile, `ShalHome()` periodically changes its velocity, and `ShalMissileTouch()` responds to contact. We examine how the projectile retains an entity reference to its enemy, performs scheduled thinking independently of the Vore, and eventually explodes or removes itself.

## Launching and Creating the Projectile

The Vore is identified as `monster_shalrath` in the game code. Its spawn function, `monster_shalrath()` in `shalrath.qc`, registers `shal_attack1()` as its missile behavior callback and does not register a melee behavior callback. The Vore uses the generic `CheckAttack()` function examined in *Deciding to Attack*.

The attack behavior sequence consists of eleven state functions. The ninth, `shal_attack9()`, invokes `ShalMissile()` immediately. The Vore then completes its attack behavior sequence and returns to running.

> **🔴 EDITORIAL — EXPERIMENT:** Capture an in-game screenshot of a Vore launching its projectile and a second showing it in flight. Identify the two entities. Confirm that the visible launch corresponds to the execution of `shal_attack9()`.

*Figure: The Vore launching a projectile, followed by the projectile in flight as the monster completes its attack.*

The Ogre's grenade and the Vore's projectile are both separate entities created using `spawn()`. The difference is in how they are configured. In `shalrath.qc`, `ShalMissile()` establishes the projectile's initial movement and the information needed for subsequent homing:

```c
void() ShalMissile =
{
	local	entity 	missile;
	local	vector	dir;
	local	float	dist, flytime;

	dir = normalize((self.enemy.origin + '0 0 10') - self.origin);
	dist = vlen (self.enemy.origin - self.origin);
	flytime = dist * 0.002;
	if (flytime < 0.1)
		flytime = 0.1;

	self.effects = self.effects | EF_MUZZLEFLASH;
	sound (self, CHAN_WEAPON, "shalrath/attack2.wav", 1, ATTN_NORM);

	missile = spawn ();
	missile.owner = self;

	missile.solid = SOLID_BBOX;
	missile.movetype = MOVETYPE_FLYMISSILE;
	setmodel (missile, "progs/v_spike.mdl");

	setsize (missile, '0 0 0', '0 0 0');

	missile.origin = self.origin + '0 0 10';
	missile.velocity = dir * 400;
	missile.avelocity = '300 300 300';
	missile.nextthink = flytime + time;
	missile.think = ShalHome;
	missile.enemy = self.enemy;
	missile.touch = ShalMissileTouch;
};
```

The local variable `missile` refers to the new entity; `self` continues to represent the Vore throughout the function. The assignments to `missile.enemy`, `missile.think` and `missile.nextthink` establish the homing mechanism.

### Initial Movement

The initial direction is calculated from the Vore's origin toward the enemy's origin offset upward by 10 game-world units. Multiplying the normalized direction by 400 establishes the initial velocity in game-world units per second. The projectile itself starts 10 units above the Vore's origin, rather than at the point from which the direction is calculated.

![Side view showing the Vore origin, the launch position 10 units above it, the enemy origin and its 10-unit offset, and parallel direction and initial velocity vectors.](figures/vore-launch-geometry.svg)

*Figure: The initial direction is calculated from the Vore's origin to the enemy's origin plus a vertical offset. The projectile starts 10 units above the Vore's origin. The geometry is illustrative.*

The projectile uses `MOVETYPE_FLYMISSILE` rather than the grenade's `MOVETYPE_BOUNCE`.

### Retaining the Enemy Reference

In addition to retaining its owner, the projectile retains a reference to the Vore's enemy at the time of launch through `missile.enemy = self.enemy`. This is an entity reference, not a copy of the enemy's position or a reference to the Vore's `enemy` field.

```mermaid
flowchart TD
    accTitle: Entity references retained by the projectile
    accDescr: The projectile references its owner, the Vore, and its enemy, the player. The Vore also references the player.
    V["Vore"] -->|"enemy"| E["Player"]
    M["Projectile"] -->|"owner"| V
    M -->|"enemy"| E
```

*Figure: Immediately after launch, the Vore and projectile have separate `enemy` fields referring to the same player entity. The projectile also retains its owner. Arrows represent entity references, not function calls.*

If the Vore subsequently acquires a different enemy, the projectile's `enemy` field is unaffected. Conversely, when the referenced player moves, the projectile can obtain the player's new position through that reference. It does not need to communicate with the Vore again.

The projectile schedules `ShalHome()` for deferred execution and registers `ShalMissileTouch()` as its touch callback.

## The First Direction Update

The projectile does not immediately begin changing direction. In `ShalMissile()`, `dist` is the distance between the origins of the Vore and its enemy. The variable `flytime` is calculated as this distance multiplied by 0.002, with a minimum value of 0.1 seconds. The first invocation of `ShalHome()` is scheduled for `time + flytime`.

For example, suppose the enemy is 300 units away when the projectile is launched. The initial delay is 0.6 seconds. At 400 units per second, the projectile would travel approximately 240 units before its first direction update under idealized, unobstructed conditions.

The actual travel distance depends on engine-frame timing and whether a collision ends the flight before the first direction update.

## Homing Toward the Enemy

When the first scheduled think time arrives, the engine invokes `ShalHome()` in `shalrath.qc`:

```c
void() ShalHome =
{
	local vector	dir, vtemp;
	vtemp = self.enemy.origin + '0 0 10';
	if (self.enemy.health < 1)
	{
		remove(self);
		return;
	}
	dir = normalize(vtemp - self.origin);
	if (skill == 3)
		self.velocity = dir * 350;
	else
		self.velocity = dir * 250;
	self.nextthink = time + 0.2;
	self.think = ShalHome;
};
```

The entity context is now different. During `ShalMissile()`, `self` represented the Vore. During `ShalHome()`, it represents the projectile. Consequently, `self.enemy` refers to the enemy retained by the projectile.

The function reads the enemy's current position, checks its health, calculates a new direction, replaces the projectile's velocity, and schedules another invocation of itself.

### Calculating and Applying a New Direction

The position stored in `vtemp` is the enemy's origin plus the same vertical offset of 10 units used at launch. This time, the direction is calculated from the projectile's current origin. Each invocation of `ShalHome()` therefore uses the current positions of both entities, not the positions at launch.

The new velocity is obtained by multiplying the normalized direction vector by a speed that depends on the difficulty setting:

| Phase | Easy, Normal, Hard | Nightmare |
| --- | ---: | ---: |
| Initial launch | 400 | 400 |
| Homing | 250 | 350 |

The speeds are in game-world units per second, assuming nonzero displacement. The first invocation of `ShalHome()` normally slows the projectile. Subsequent homing speed is 40% higher on Nightmare (`skill == 3`) than on the other difficulty settings. The initial speed is the same on all difficulties.

The velocity assignment replaces the previous vector entirely. There is no calculation of the angle between the current and desired movement directions and no restriction on how much the direction can change in one update. Unlike a monster turning toward its desired yaw, the projectile need not gradually turn before moving in the new direction. Its orientation and angular velocity are irrelevant to this calculation.

### Repeating the Calculation

The last two statements assign `time + 0.2` to `nextthink` and `ShalHome` to `think`. The function then returns. This is deferred execution, not recursion: the engine invokes `ShalHome()` again at a subsequent think time.

As long as the projectile continues homing, it schedules a direction update every 0.2 seconds, a nominal rate of five updates per second. Between updates, the projectile continues to move using its most recently assigned velocity. On difficulties other than Nightmare, this corresponds to a nominal 50 units of unobstructed travel per interval; on Nightmare, 70 units.

![Calculated overhead trajectory of a missile and a laterally moving enemy. The launch is followed by a 0.6-second delay, then successive 0.2-second direction updates, each aimed at the enemy's position at that time.](figures/vore-homing-trajectory.svg)

*Figure: An idealized, calculated trajectory on a difficulty below Nightmare. The initial flight uses 400 units per second; subsequent segments use 250 units per second. Dashed lines indicate the enemy position sampled at each update. The enemy and projectile are assumed to be at the same effective height; the vertical offset, entity extents, collisions and engine-frame timing are omitted.*

The projectile pursues the position sampled at the most recent direction update, even as the enemy continues moving. Under unobstructed conditions, its trajectory consists of successive straight segments rather than a continuous curve.

`ShalHome()` is an ordinary function, not a state function. It explicitly schedules subsequent thinking without selecting an animation frame. The projectile's homing mechanism illustrates that thinking is independent of model animation.

> **🔴 EDITORIAL — EXPERIMENT:** Record the time, projectile origin, enemy origin and velocity at launch and at each invocation of `ShalHome()`. Compare the measured trajectory with the idealized calculation and check the first-update timing and the interval between subsequent updates.

## Movement Between Direction Updates

`ShalHome()` changes the projectile's velocity but does not move it. As with the Ogre's grenade, movement is performed by `SV_Physics_Toss()` in the GPL engine source (`WinQuake/sv_phys.c`). Unlike the grenade, the projectile bypasses gravity because its movement type is `MOVETYPE_FLYMISSILE`. Between direction updates, the engine moves the projectile using its most recently assigned velocity.

`SV_Physics_Toss()` invokes `SV_RunThink()` before attempting movement. On a frame in which `ShalHome()` executes, the new velocity is therefore available to the movement operation on that same frame. The engine does not wait until the next think time to move the projectile, nor does it necessarily split movement at the exact scheduled think time. If `ShalHome()` removes the projectile, movement is skipped.

![Two lanes show scheduled homing updates at 0.2-second intervals and smaller engine movement operations using the latest velocity.](figures/vore-thinking-and-movement.svg)

*Figure: Scheduled direction updates and engine movement operate at different intervals. The example uses illustrative 0.05-second engine frames and assumes no collisions. Each arrow in the lower lane represents a movement operation, not a function call.*

## When the Enemy or Owner Dies

The first conditional in `ShalHome()` checks whether `self.enemy.health` is less than 1. If so, `remove(self)` removes the projectile without applying radius damage or initiating an explosion. This check occurs during scheduled thinking, not in response to the enemy's death event. The projectile may continue moving until its next direction update, unless it collides with something first.

The owner is treated differently. `ShalHome()` does not examine `self.owner.health`, and the Vore's death callback, `shalrath_die()`, does not cancel its outstanding projectiles. Killing the Vore does not, by itself, stop a projectile from pursuing its retained enemy.

The projectile does not perform target acquisition, check line-of-sight visibility, predict the enemy's movement, or calculate a route around an obstacle. There is no explicit flight timeout. The mechanism simply repeats its direction calculation until interrupted by contact or the health check (assuming the referenced entities remain valid).

> **🔴 EDITORIAL — EXPERIMENT:** Kill a Vore after it launches a projectile and observe whether the projectile continues pursuing its original enemy. Separately, kill the pursued entity during initial flight and during homing. Record when the projectile is removed, distinguishing removal by `ShalHome()` from intervening contact.

## Contact, Damage and Explosion

The movement type `MOVETYPE_FLYMISSILE` causes `SV_PushEntity()` in `sv_phys.c` to call `SV_Move()` using `MOVE_MISSILE`. This has a particular collision-related effect: `SV_Move()` in `world.c` establishes alternate bounding box extents of −15 and +15 units along each axis. `SV_ClipToLinks()` uses these extents when clipping movement against entities with `FL_MONSTER`. The projectile's nominal bounding box remains zero-sized. The alternate extents do not apply to world geometry or entities without that flag.

At entry to `ShalMissileTouch()`, `self` represents the projectile and `other` the contacted entity. The contacted entity need not be the projectile's enemy.

Here is the complete touch callback in `shalrath.qc`:

```c
void() ShalMissileTouch =
{
	if (other == self.owner)
		return;		// don't explode on owner

	if (other.classname == "monster_zombie")
		T_Damage (other, self, self, 110);
	T_RadiusDamage (self, self.owner, 40, world);
	sound (self, CHAN_WEAPON, "weapons/r_exp3.wav", 1, ATTN_NORM);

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

### Contact and Damage

The function returns immediately if `other` is the owner. For other contacts, the function proceeds to damage and explosion effects, irrespective of whether the contacted entity is damageable. Unlike the Ogre's grenade, the projectile explodes rather than bouncing on contact with the world.

The call to `T_RadiusDamage()` supplies the projectile as the inflictor, the Vore as the attacker, 40 as the initial damage value and `world` as the ignored entity. The shared radius damage logic is examined in *The Ogre: Throwing a Grenade*. The owner check does not make the Vore immune to its own explosion.

There is one special case: if `other.classname` is `monster_zombie`, the function first calls `T_Damage()` with a damage argument of 110. In this call, the projectile is both the attacker and the inflictor, unlike the subsequent radius damage call. The reason the Zombie requires special damage handling is explored in *The Zombie: Falling Down and Getting Up*.

### Replacing the Scheduled Function

After applying damage and requesting explosion effects, `ShalMissileTouch()` stops the projectile's movement, reconfigures the entity to represent an explosion and immediately invokes `s_explode1()` in `weapons.qc`. This state function replaces the scheduled invocation of `ShalHome()` with the first continuation of the shared explosion behavior sequence examined in the Ogre grenade chapter. The sequence eventually schedules `SUB_Remove()` to remove the entity.

The projectile's two termination paths differ: `ShalHome()` can remove it immediately when its enemy's health is less than 1, whereas `ShalMissileTouch()` can replace its scheduled thinking with a sequence that removes it later.

```mermaid
flowchart TD
    accTitle: Principal projectile execution paths
    accDescr: The projectile schedules ShalHome, which repeats or removes it. Contact during initial or homing flight invokes ShalMissileTouch, which can initiate damage and an explosion sequence ending in removal.
    L["ShalMissile(): create projectile"] -.->|"Distance-dependent delay"| H["ShalHome()"]
    H -.->|"Enemy alive: 0.2 s"| H
    H -->|"Enemy health below 1"| R["remove(self)"]
    L ---|"Initial flight: engine contact"| T["ShalMissileTouch()"]
    H ---|"Homing flight: engine contact"| T
    T -->|"Non-owner contact"| D["T_RadiusDamage()"]
    T -->|"After damage and effects"| X["s_explode1()"]
    X -.->|"Explosion continuations"| S["SUB_Remove()"]
    S --> R
```

*Figure: Principal execution paths of the projectile. Solid directed arrows represent immediate function calls, dashed directed arrows represent scheduled execution, and undirected lines labeled engine contact represent events occurring during flight rather than calls from the launch or homing function. Owner contact, special Zombie damage and intermediate explosion state functions are omitted.*

## Summary

The Vore implements homing by creating a projectile that retains an entity reference to its enemy. After an initial distance-dependent delay, `ShalHome()` repeatedly reads the enemy's current position and replaces the projectile's velocity. The engine moves the projectile between updates and invokes `ShalMissileTouch()` upon contact. Homing ends when the projectile detects that its enemy is dead or when a non-owner contact initiates an explosion.

An Ogre's grenade schedules a function to terminate its flight. A Vore's projectile schedules a function to control its ongoing flight.
