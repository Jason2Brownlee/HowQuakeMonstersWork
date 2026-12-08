---
title: "Difficulty, Infighting and Emergent Behaviour"
weight: 50
---

# Difficulty, Infighting and Emergent Behaviour

On Nightmare difficulty, a Grunt can fire its shotgun twice in quick succession, and a Shambler can deliver an additional burst of lightning. Monsters can also turn against one another. An Ogre's grenade may injure a Knight, causing the Knight to abandon the player and attack the Ogre instead. The surviving monster may eventually resume hunting the player.

We examine how difficulty affects entity placement and the execution of monster behavior, how `T_Damage()` can change a monster's enemy, and how these mechanisms interact with target acquisition, movement, attacks and scheduled thinking to produce encounters that are not explicitly scripted as a whole. The implementation examined here is the GPL QuakeC v1.01 source, with a brief examination of the GPL engine source for map loading.

## How Difficulty Works

Quake distinguishes four difficulty levels, represented by the values 0 through 3 of the `skill` console variable. Difficulty influences both the entities present in a level and the game code executed during play.

### Map Entity Placement

Map authors can specify which entities should be excluded at particular difficulty levels using the `spawnflags` entity field. The GPL engine source defines the relevant flags in `WinQuake/server.h`:

```c
#define	SPAWNFLAG_NOT_EASY			256
#define	SPAWNFLAG_NOT_MEDIUM		512
#define	SPAWNFLAG_NOT_HARD			1024
#define	SPAWNFLAG_NOT_DEATHMATCH	2048
```

When a server starts a map, `SV_SpawnServer()` in `sv_main.c` rounds and clamps the difficulty to an integer between 0 and 3, stores it in `current_skill`, and updates the `skill` console variable. In `pr_edict.c`, `ED_LoadFromFile()` parses the map entities and, outside deathmatch, applies the following exclusion test before looking up and invoking their spawn functions:

```c
		else if ((current_skill == 0 && ((int)ent->v.spawnflags & SPAWNFLAG_NOT_EASY))
				|| (current_skill == 1 && ((int)ent->v.spawnflags & SPAWNFLAG_NOT_MEDIUM))
				|| (current_skill >= 2 && ((int)ent->v.spawnflags & SPAWNFLAG_NOT_HARD)) )
		{
			ED_Free (ent);
			inhibit++;
			continue;
		}
```

An excluded entity does not execute its spawn function. The flags specify when an entity should be absent, not when it should be present.

| Difficulty | `current_skill` | Exclusion flag | Flag value |
|---|---:|---|---:|
| Easy | 0 | `SPAWNFLAG_NOT_EASY` | 256 |
| Normal | 1 | `SPAWNFLAG_NOT_MEDIUM` | 512 |
| Hard | 2 | `SPAWNFLAG_NOT_HARD` | 1024 |
| Nightmare | 3 | `SPAWNFLAG_NOT_HARD` | 1024 |

Hard and Nightmare therefore use the same difficulty-based entity filtering. A map may contain additional monsters, different types of monsters, or fewer resources on Hard than on Normal, but these differences are specified by the map author. The engine does not generate additional monsters merely because the difficulty increases.

For the relationship between map entities, classnames and spawn functions, refer to *Entities and the Game World*.

### Difficulty During Play

The game code maintains its own global variable, `skill`, declared in `defs.qc`. The ordinary QuakeC function `StartFrame()` in `world.qc` reads the console variable:

```c
void() StartFrame =
{
	teamplay = cvar("teamplay");
	skill = cvar("skill");
	framecount = framecount + 1;
};
```

The engine invokes this function at the beginning of `SV_Physics()` in `sv_phys.c`, before processing the individual entities. Difficulty is therefore available to the game code throughout play. For example, `trigger_skill_touch()` in `triggers.qc` can change the console variable using a value specified by the map author.

Changing the console variable during play can influence subsequent decisions in the game code. It does not repeat the map-load filtering or restore entities excluded when the map was loaded.

## How Difficulty Changes Monster Behavior

The direct difficulty checks affecting monsters in the GPL QuakeC source are listed below. Most occur only on Nightmare.

| File | Function | Condition | Effect |
|---|---|---|---|
| `subs.qc` | `SUB_AttackFinished()` | `skill != 3` | Establishes an attack cooldown outside Nightmare. |
| `subs.qc` | `SUB_CheckRefire()` | `skill != 3` (early return) | Permits conditional refire only on Nightmare. |
| `combat.qc` | `T_Damage()` | `skill == 3` | Sets a five-second pain deadline after the pain callback. |
| `shambler.qc` | `sham_magic11()` | `skill == 3` | Adds a lightning damage attempt. |
| `shalrath.qc` | `ShalHome()` | `skill == 3` | Increases homing projectile speed. |
| `boss.qc` | `boss_missile()` | `skill > 1` | Aims ahead of the moving enemy. |
| `boss.qc` | `boss_awake()` | `skill == 0` | Reduces the number of qualifying lightning strikes required. |

*Table: All seven direct conditional checks of `skill` in the GPL QuakeC monster-related game logic. The declaration, assignment and console-variable setting operations are omitted.*

There are no direct difficulty checks in `FindTarget()`, `visible()`, `infront()`, `range()` or `ai_run()`, nor in the ordinary attack-selection probability calculations. These functions can nevertheless produce different results because the conditions under which they execute have changed.

### Attack Cooldowns

The shared function `SUB_AttackFinished()` in `subs.qc` establishes an attack cooldown and resets the count used by the refire mechanism:

```c
void(float normal) SUB_AttackFinished =
{
	self.cnt = 0;		// refire count for nightmare
	if (skill != 3)
		self.attack_finished = time + normal;
};
```

Outside Nightmare, the function sets `attack_finished` to an absolute game-time value. On Nightmare it leaves the field unchanged. The distinction is important: although a comment preceding the function states that attack-finished times become zero, the function does not explicitly clear the field. In ordinary Nightmare initialization the field can remain at its initial zero value, but an existing deadline is not erased by this function.

The callers supply different durations:

| Calling function | Purpose | Duration outside Nightmare (seconds) |
|---|---|---:|
| `HuntTarget()` | Beginning to hunt | `1` |
| `CheckAttack()` | Generic missile attack | `2*random()` |
| `SoldierCheckAttack()` | Grunt missile attack | `1 + random()` |
| `OgreCheckAttack()` | Ogre missile attack | `1 + 2*random()` |
| `ShamCheckAttack()` | Shambler missile attack | `2 + 2*random()` |
| `wiz_fast10()` | Scrag, end of missile sequence | `2` |
| `CheckForCharge()` | Death Knight, beginning a charge | `2` |
| `CheckContinueCharge()` | Death Knight, ending a charge | `3` |

On Nightmare, omitting the assignment generally allows applicable attacks to become eligible sooner, including the first attack after `HuntTarget()`. It does not guarantee an attack. Range, visibility, attack paths, turning requirements and random choices still apply where the particular attack-selection function uses them. A cooldown can also elapse during an attack behavior sequence; it is not necessarily an additional wait after that sequence ends.

Nor does every attack consult the field. The Knight's generic melee branch in `CheckAttack()` is evaluated before the cooldown check, and the Knight has no missile behavior callback. Removing the assignment therefore does not directly accelerate the Knight's ordinary melee attack selection. See *Deciding to Attack* for the ordering of these tests.

The Death Knight provides a less obvious example. In `hknight.qc`, `CheckForCharge()` checks `attack_finished` before calling `SUB_AttackFinished(2)` and initiating a charge. `CheckContinueCharge()` uses the same field to determine when to leave the charge:

```c
	if (time > self.attack_finished)
	{
		SUB_AttackFinished (3);
		hknight_run1 ();
		return;		// done charging
	}
```

Outside Nightmare, the charge remains eligible to continue until the two-second deadline expires, subject to when the continuation test executes. On Nightmare, with an already expired deadline, the first execution of `CheckContinueCharge()` for which `time > self.attack_finished` can end the charge. The omitted assignment affects charge duration, not just attack eligibility. We examine the charge behavior itself in *Unusual Monsters*.

> **🔴 EDITORIAL — EXPERIMENT:** Compare Death Knight charge durations on Hard and Nightmare, logging `attack_finished` and the execution of `CheckContinueCharge()`. In particular, inspect the movement and melee operations that follow this call in `hknight_char_b1()` even when the helper initiates running.

### Refire

Refire allows an attack behavior sequence to repeat without returning to ordinary attack selection. The implementation is shared between the Grunt and Enforcer. In `subs.qc`:

```c
void (void() thinkst) SUB_CheckRefire =
{
	if (skill != 3)
		return;
	if (self.cnt == 1)
		return;
	if (!visible (self.enemy))
		return;
	self.cnt = 1;
	self.think = thinkst;
};
```

Only on Nightmare, with the refire count not already equal to one and the current enemy visible, does the function replace the scheduled continuation with `thinkst`. It leaves `nextthink` unchanged. The count prevents another refire until it is reset, normally by `SUB_AttackFinished()`.

| Monster | Refire check | Replacement continuation | Firing calls with successful refire |
|---|---|---|---:|
| Grunt | `army_atk7()` | `army_atk1()` | 2 instead of 1 |
| Enforcer | `enf_atk14()` | `enf_atk1()` | 4 instead of 2 |

These totals assume the original and repeated behavior sequences execute without interruption. Unlike ordinary attack selection, `SUB_CheckRefire()` does not explicitly test enemy health, range, attack-path clearance or an attack probability. Visibility is not equivalent to an unobstructed attack path. The additional shots may therefore miss or hit something other than the intended enemy.

The distinction between refire and selecting another attack is important: a monster can benefit from both mechanisms on Nightmare. We trace the Grunt's scheduled continuations in *The Grunt: Shooting at the Player*.

### Pain Deadlines

The third shared difficulty mechanism occurs in `T_Damage()` in `combat.qc`, after nonfatal damage and any applicable change of enemy:

```c
	if (self.th_pain)
	{
		self.th_pain (attacker, take);
	// nightmare mode monsters don't go into pain frames often
		if (skill == 3)
			self.pain_finished = time + 5;
	}
```

The pain callback executes before the Nightmare assignment. A monster can therefore initiate a pain behavior sequence on the first eligible hit. The subsequent assignment replaces whatever deadline the callback may have established. The condition is the presence of a pain callback, not an explicit `FL_MONSTER` check.

Consider the Knight. Its `knight_pain()` callback returns if `pain_finished > time`; otherwise it initiates one of its pain behavior sequences and establishes a deadline one second in the future. On Nightmare, `T_Damage()` replaces that deadline with one five seconds in the future.

The assignment occurs even when the pain callback returns without initiating a pain behavior sequence. Repeated nonfatal hits at intervals shorter than five seconds can continually postpone the deadline, preventing another ordinary Knight pain response for the duration of that series of hits.

![Two aligned timelines compare Knight pain deadlines for five nonfatal hits at half-second intervals. Normal deadlines last one second after an eligible response; Nightmare deadlines extend to five seconds after every hit.](figures/knight-pain-deadlines.svg)

*Figure: Illustrative Knight pain deadlines under repeated damage. Time is relative to the first eligible hit; the initial pain deadline is assumed expired. Green markers indicate the initiation of a pain behavior sequence, and gray markers indicate damage without one. The Nightmare deadline is extended even when the callback returns early.*

Damage still reduces health, can change the monster's enemy, and can kill it. What is suppressed is the initiation of particular pain behavior sequences. This reduces one source of interruption to an ongoing attack. The underlying damage and pain mechanisms are examined in *Taking Damage and Feeling Pain*.

The effect depends on how a particular pain callback uses `pain_finished`. For example, `sham_pain()` plays a sound before checking the deadline. The Zombie uses the field differently still. In `zombie.qc`, one branch of `zombie_pain()` is:

```c
	if (self.pain_finished > time)
	{
// hit again, so drop down
		self.inpain = 2;
		zombie_paine1 ();
		return;
	}
```

Here an unexpired deadline causes a knockdown rather than suppressing a pain behavior sequence. To reach the branch, the Zombie must have received damage of at least 9 but less than 25 and have `inpain` equal to zero. On Nightmare, even an earlier hit below the threshold of 9 can establish the shared five-second deadline, making a subsequent qualifying hit cause a knockdown. A comment preceding `zombie_pain()` explicitly notes its interaction with the Nightmare mechanism.

See *The Zombie: Falling Down and Getting Up* for the complete response to damage.

> **🔴 EDITORIAL — EXPERIMENT:** Give a standing Zombie a nonfatal hit below 9 damage, followed by a hit between 9 and 24 damage within five seconds. Compare Hard and Nightmare with the initial pain deadline expired and `inpain` equal to zero. Log the damage received, `inpain`, and `pain_finished`.

### Monster-Specific Changes

The remaining difficulty checks modify particular attacks or encounters.

The Shambler's lightning behavior sequence invokes `CastLightning()` from `sham_magic6()`, `sham_magic9()` and `sham_magic10()`. The following state function in `shambler.qc` adds a fourth invocation on Nightmare:

```c
void() sham_magic11    =[      $magic11,      sham_magic12   ]
{
if (skill == 3)
	CastLightning();
};
```

Each invocation passes a damage value of 10 to `LightningDamage()`. The nominal damage to a single recipient successfully hit by each invocation increases from 30 to 40, before applicable adjustments by damage processing. No additional state function or animation frame is introduced. See *The Shambler: Claws and Lightning* for the damage traces.

The Vore's projectile changes speed on Nightmare. In `ShalHome()` in `shalrath.qc`, where `self` represents the projectile:

```c
	if (skill == 3)
		self.velocity = dir * 350;
	else
		self.velocity = dir * 250;
	self.nextthink = time + 0.2;
	self.think = ShalHome;
```

The speed established by a homing update is 250 units per second outside Nightmare and 350 on Nightmare, an increase of 40 percent. The initial launch speed of 400 units per second and the scheduled interval of 0.2 seconds between subsequent homing updates are unchanged. See *The Vore: Homing Projectiles*.

Chthon has two difficulty checks in `boss.qc`. In `boss_missile()`, the destination of a projectile is calculated differently on Hard and Nightmare:

```c
// lead the player on hard mode
	if (skill > 1)
	{
		t = vlen(self.enemy.origin - org) / 300;
		vec = self.enemy.velocity;
		vec_z = 0;
		d = self.enemy.origin + t * vec;
	}
	else
	{
		d = self.enemy.origin;
	}
```

The function estimates travel time from the distance to the enemy and the projectile speed of 300 units per second. It then offsets the destination using the enemy's horizontal velocity. On Easy and Normal it uses the enemy's current origin. The projectile speed itself is unchanged.

Chthon's activation function, `boss_awake()`, also initializes `health` according to difficulty:

```c
	if (skill == 0)
		self.health = 1;
	else
		self.health = 3;
```

As examined in *Boss Monsters*, `lightning_use()` decrements this field under the appropriate encounter conditions. One qualifying lightning strike is required on Easy and three on the remaining difficulty levels. This is not an ordinary monster health adjustment: Chthon is configured with `takedamage = DAMAGE_NO`.

Difficulty therefore changes relatively little of the AI implementation. Ordinary monster health, movement distances, perception rules and attack-selection probabilities are not generally scaled by `skill`. The most substantial runtime changes are to attack eligibility, refire, pain deadlines and the particular attacks described above.

## Monster Infighting

Monster infighting occurs when monsters become enemies of one another through damage processing. It does not require a separate attack implementation. An Ogre and a Knight, for example, can use the same hunting and attack behaviors against one another that they ordinarily use against the player.

### An Accidental Hit

Several monster attacks can damage entities other than the intended enemy. A Grunt's pellet trace can hit another monster, an Enforcer's laser can be intercepted, and an Ogre's grenade can damage nearby entities when it explodes. The relevant attack implementations are examined in *The Grunt: Shooting at the Player*, *Unusual Monsters* and *The Ogre: Throwing a Grenade*.

Consider an Ogre and a Knight both hunting the player. The Ogre launches a grenade toward the player, but the explosion damages the Knight. In `OgreGrenadeExplode()` in `ogre.qc`, the following call applies radius damage:

```c
	T_RadiusDamage (self, self.owner, 40, world);
```

Here `self` is the grenade, while `self.owner` is the Ogre. For an ordinary Knight, `T_RadiusDamage()` calculates damage from the distance between the explosion and the center of the Knight's bounding box, checks that damage is positive, and calls `CanDamage()` before invoking `T_Damage()`.

![Overhead view of an Ogre launching a grenade toward the player. The grenade explodes near a Knight whose bounding box center is 40 units from the explosion; a dashed circle shows the distance of 80 units at which the nominal damage becomes zero.](figures/ogre-grenade-infighting.svg)

*Figure: An illustrative grenade explosion near a Knight. The dashed circle marks the zero-damage distance for the unmodified 40-point radius-damage calculation, not an unconditional damage boundary. Candidate selection and `CanDamage()` still apply; the geometry is a horizontal slice assuming equal elevations.*

In this example, the corresponding damage call can be expressed as the following conceptual expansion (not original QuakeC):

```c
T_Damage(knight, grenade, ogre, points);
```

The distinction between inflictor and attacker matters here. The grenade delivers the damage, but the Ogre is the attacker and can become the Knight's enemy. See *The Ogre: Throwing a Grenade* for the projectile and radius-damage implementation.

### Changing the Enemy

Once `T_Damage()` has applied damage and handled the possibility of death, it changes the entity context so that `self` represents the damaged entity. In `combat.qc`, the following branch precedes the invocation of the pain callback:

```c
	if ( (self.flags & FL_MONSTER) && attacker != world)
	{
	// get mad unless of the same class (except for soldiers)
		if (self != attacker && attacker != self.enemy)
		{
			if ( (self.classname != attacker.classname)
			|| (self.classname == "monster_army" ) )
			{
				if (self.enemy.classname == "player")
					self.oldenemy = self.enemy;
				self.enemy = attacker;
				FoundTarget ();
			}
		}
	}
```

The Knight must survive the damage to reach this branch. It must have `FL_MONSTER` set, and the attacker must be neither `world`, the Knight itself, nor its current enemy. The classname test must also permit the assignment.

Because an Ogre and a Knight have different classnames, the Knight replaces its player enemy with the Ogre. It retains the player in `oldenemy`. No call to `FindTarget()` is necessary, nor does this branch test distance, line-of-sight visibility or the direction of the attacker. There is no random decision about whether to assign a new enemy once the conditions are met.

The branch is more general than monster infighting: it does not require the attacker to have `FL_MONSTER` set.

The assignment to `oldenemy` is conditional on the current enemy being a player. If a Shambler subsequently damages the Knight, the Knight can replace the Ogre with the Shambler while retaining the player as its previous enemy. The field is a single entity reference, not a history of opponents.

### Hunting the Attacker

`T_Damage()` calls `FoundTarget()` immediately after assigning the new enemy. As described in *Waking Up and Hunting*, this function establishes a hostility deadline, calls `SightSound()`, and invokes `HuntTarget()`. Because the new enemy is not a player, `FoundTarget()` does not establish a new shared sight signal.

`HuntTarget()` assigns the Ogre as the Knight's movement goal, calculates the desired yaw toward it and schedules the Knight's running behavior callback for `time + 0.1`. It also invokes `SUB_AttackFinished(1)`, with the difficulty-dependent effect described earlier.

| Knight entity field | Before the hit | After `HuntTarget()` |
|---|---|---|
| `enemy` | Player | Ogre |
| `oldenemy` | `world` (assumed) | Player |
| `goalentity` | Player | Ogre |
| `think` | Existing continuation | `knight_run1` |
| `nextthink` | Existing scheduled time | `time + 0.1` |

When `FoundTarget()` returns, `T_Damage()` invokes the pain callback if one is registered. If `knight_pain()` initiates a pain behavior sequence, it replaces the continuation established by `HuntTarget()`. The Knight retains the Ogre as its enemy, however, and can hunt it upon returning to running. If the pain callback returns without initiating a sequence, the newly scheduled running behavior remains in place.

Pain suppression on Nightmare does not prevent a change of enemy. Conversely, the absence of a pain response does not mean an existing attack sequence remains uninterrupted: `HuntTarget()` has already changed the continuation.

### Same-Class Exceptions

The classname condition in the retaliation branch prevents monsters of the same classname from selecting one another as enemies through this mechanism, with one explicit exception: the Grunt (`monster_army`).

| Attacker | Damaged monster | Enemy assignment permitted? |
|---|---|---|
| Ogre | Knight | Yes |
| Ogre | Ogre | No |
| Grunt | Grunt | Yes |
| Enforcer | Enforcer | No |
| Death Knight | Knight | Yes |
| Grunt | Enforcer | Yes |

The table assumes the other retaliation conditions are satisfied. The comparison is between classname strings rather than a separate representation of monster factions. Knights and Death Knights have different classnames; the Grunt exception does not extend to the Enforcer.

The classname condition applies after damage has been inflicted. If an Ogre's grenade damages another Ogre, the damaged Ogre may lose health, initiate a pain behavior sequence or die, even though it cannot select the other Ogre as its enemy through this branch. Attack-specific restrictions on damage delivery remain separate from this rule.

### Mutual Infighting and Recovery

An Ogre that damages a Knight does not automatically begin hunting the Knight. Only the damaged entity's enemy is changed by the retaliation branch. If the Knight reaches and damages the Ogre, the Ogre can then process a separate change of enemy, retaining its own player enemy in `oldenemy`.

```mermaid
flowchart TB
    accTitle: Independent enemy assignments during infighting
    accDescr: Both monsters initially hunt the player. The Knight changes its enemy to the Ogre after receiving damage. The Ogre changes its enemy to the Knight only after receiving a separate hit.
    subgraph A["Initially"]
        direction TB
        P1[Player]
        O1[Ogre] --> P1
        K1[Knight] --> P1
    end
    subgraph B["After Ogre damages Knight"]
        direction TB
        P2[Player]
        O2[Ogre] --> P2
        K2[Knight] --> O2
    end
    subgraph C["After Knight damages Ogre"]
        direction TB
        P3[Player]
        O3[Ogre] --> K3[Knight]
        K3 --> O3
    end
    A ~~~ B
    B ~~~ C
```

*Figure: Independent enemy assignment during monster infighting. Directed arrows represent `enemy` entity references, not function calls. The Knight retains the player in `oldenemy` after the first hit, and the Ogre does likewise after the second hit. Previous enemy references are omitted from the diagram.*

The monsters continue to use their ordinary attack-selection and damage mechanisms. There is no requirement that the Knight successfully reaches the Ogre or that either monster survives long enough for retaliation to become mutual.

If the Knight eventually kills the Ogre, the Knight can recover its previous enemy. The opening branch of `ai_run()` in `ai.qc` performs this operation:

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

Recovery occurs when the Knight subsequently executes its running logic, not at the instant the Ogre dies. If the player is alive, the Knight restores the player as its enemy and invokes `HuntTarget()`. This branch neither calls `FindTarget()` nor `FoundTarget()` and does not clear `oldenemy`. After `HuntTarget()` returns, the remainder of `ai_run()` can still execute and change the scheduled continuation. If no living previous enemy exists, the Knight invokes its walking or standing behavior callback instead. See *Running and Chasing* for the remaining running logic.

The entire interaction can now be traced across the entities involved:

```mermaid
flowchart TB
    accTitle: Ogre and Knight infighting execution trace
    accDescr: The Ogre creates a grenade, whose later explosion damages the Knight. Damage processing assigns the Ogre as enemy, schedules hunting, and invokes the pain callback. Later combat may kill the Ogre, after which ai_run can restore the player.
    A["Ogre: OgreFireGrenade()<br/>owner = Ogre"]
    B["Grenade: OgreGrenadeExplode()"]
    C["T_RadiusDamage()"]
    D["T_Damage()<br/>self = Knight after context switch"]
    E["oldenemy = Player<br/>enemy = Ogre"]
    F["FoundTarget()"]
    G["HuntTarget()<br/>goalentity = Ogre<br/>schedule th_run"]
    H["T_Damage(): th_pain()<br/>may replace continuation"]
    I["Knight: later running and attacks"]
    J["Ogre dies (assumed outcome)"]
    K["Knight: ai_run()<br/>enemy = oldenemy"]
    L["HuntTarget()<br/>goalentity = Player"]
    A ==>|"later touch or timeout"| B
    B --> C
    C --> D
    D ==>|"survives; eligible attacker"| E
    E --> F
    F --> G
    G ==>|"return to T_Damage()"| H
    H -.->|"later running, possibly after pain"| I
    I ==>|"successful combat"| J
    J ==>|"later enemy-health check"| K
    K --> L
```

*Figure: Illustrative cross-monster interaction trace from an Ogre grenade to recovery of the Knight's previous enemy. Solid thin arrows denote immediate function calls, dashed arrows denote deferred execution through scheduled continuations (intermediate state functions omitted), and thick arrows denote other labeled events, assignments or returns. The trace assumes the Knight survives and eventually kills the Ogre while the player remains alive.*

The retaliation and recovery branches contain no difficulty checks. Difficulty can still affect the participants, frequency of attacks, damage delivered and interruptions to attack behavior sequences. The same infighting rules can therefore produce different outcomes on Hard and Nightmare.

## Emergent Monster Behavior

The Ogre and Knight example is not implemented as a complete encounter in the game code. It arises from the interaction of several independently executing entities. The same mechanisms can involve additional monsters, redirect attacks and change the order in which subsequent events occur.

### Shared Sight Signals

Suppose a Grunt notices the player while the Ogre and Knight are still standing. `FoundTarget()` establishes the Grunt as `sight_entity` and records the current time in `sight_entity_time`. As examined in *Finding an Enemy* and *Waking Up and Hunting*, another monster executing `FindTarget()` can consider this sight entity rather than obtaining a candidate through `checkclient()`.

The signal must satisfy the test `sight_entity_time >= time - 0.1`, the receiving monster's spawn flags must permit its use, and the candidate must satisfy the applicable eligibility and spatial tests. If the Knight thereby acquires the player, it becomes the new sight entity. The Ogre can then consider the Knight. One monster's acquisition of an enemy can thus contribute to another's, without a function explicitly alerting the entire room.

The shared sight signal is a single global entity reference and timestamp. A new signal replaces the old one. Which signal a monster examines depends on when it executes `FindTarget()`. Nor does the signal propagate monster infighting in the same way: `FoundTarget()` does not establish a new signal for a monster enemy, and `FindTarget()` requires a non-player candidate to resolve to a player through its `enemy` field. A monster may instead become involved in an existing fight by receiving damage from one of the participants.

### Geometry and Timing

A monster can see the player through another monster because `visible()` uses a line trace with the second-to-last argument set to `TRUE`. The Ogre's attack path test in `OgreCheckAttack()` uses `FALSE`, allowing another monster to obstruct the attack path. Even when the path is clear during attack selection, an obstruction can move into it before the attack delivers damage. Movement attempts can also be obstructed, and a dying monster may eventually cease to obstruct movement when its solidity changes.

The relevant geometry is the geometry at the time of each test or collision, not the geometry when the encounter began. See *Finding an Enemy*, *Running and Chasing* and *The Ogre: Throwing a Grenade* for the individual operations.

Timing is equally important. Suppose a Knight already hunting an Ogre damages it during its grenade attack. If the hit initiates a pain behavior sequence before `ogre_nail4()` executes, the scheduled grenade launch can be interrupted. If the damage arrives after `OgreFireGrenade()` has executed, the grenade already exists as a separate entity. Its movement, touch callback and scheduled explosion do not depend on the Ogre completing the attack sequence.

![Two timelines compare an Ogre attack interrupted by a pain response before ogre_nail4 with an interruption after ogre_nail4. Only in the second case does a grenade exist and continue toward its explosion.](figures/ogre-interruption-timing.svg)

*Figure: Two illustrative event orderings during an Ogre grenade attack. Both assume a nonfatal hit initiates a pain behavior sequence that replaces the attack's continuation. The horizontal axis represents relative event order, not measured time. In the second case, the grenade remains active independently of the Ogre's pain behavior.*

On Nightmare, an unexpired pain deadline may prevent that interruption, allowing the launch to occur. A change of enemy can also replace the scheduled continuation independently of the pain response. The timing mechanisms discussed in *Thinking, Time and Animation* therefore affect not just a monster's own behavior but also its interactions with other entities.

### Random Decisions

Random choices introduce additional variation. The Grunt's attack-selection probability and shot spread, the Knight's damage and pain sequence selection, and random choices made during local directional search can affect when and where monsters attack and which entities receive damage. A different pain behavior sequence may change a monster's position or the time at which it next attacks. Those differences can affect the movement or attack decisions of nearby monsters.

Randomness is not necessary for emergent behavior. The retaliation branch itself is deterministic given its inputs, but the events that cause it to execute can vary with geometry, timing and earlier decisions.

### An Encounter Across Difficulty Levels

We can extend the Ogre–Knight interaction with the Grunt's initial target acquisition. The following is one possible trace on Hard, assuming the player survives and the Knight eventually defeats the Ogre:

| Event | Relevant function | Consequence |
|---|---|---|
| Grunt notices player | `FindTarget()` | Player acquired. |
| Grunt becomes alerted | `FoundTarget()` | Shared sight signal established. |
| Knight and Ogre become alerted | `FindTarget()` | Player acquired indirectly, if tests succeed. |
| Ogre launches grenade | `OgreFireGrenade()` | Separate projectile entity created. |
| Knight receives explosion damage | `T_Damage()` | Ogre becomes enemy; player retained. |
| Knight damages Ogre | `T_Damage()` | Ogre may also change enemy. |
| Ogre dies | `Killed()` | Knight's current enemy is dead. |
| Knight resumes hunting | `ai_run()` | Player restored as enemy. |

On Nightmare, the map can have precisely the same entity placement. The Grunt may attack sooner and refire, the Ogre can become eligible to launch its grenade sooner, and either participant's pain response may be suppressed. A grenade may then explode in a different position or at a different time. The Knight may receive damage earlier, later, or not at all. The sequence of enemy assignments can change even though the rules governing those assignments have not changed.

> **🔴 EDITORIAL — EXPERIMENT:** Construct a small test room with a Grunt, Knight and Ogre. Use identical placement and a repeatable player route on Hard and Nightmare. Log game time, entity identity, `enemy`, `oldenemy`, attack selection, launch, damage, pain responses and recovery. Repeat runs to distinguish systematic difficulty effects from random variation. The trace above is illustrative, not an observed execution trace.
>
> Intended caption: *Figure: Recorded encounter traces on Hard and Nightmare, showing how changes to attack eligibility and pain deadlines affect the order of damage events and enemy assignments.*

The larger pattern of behavior is a consequence of the shared sight signal, scheduled thinking, movement and collision, attack selection, damage processing and recovery of a previous enemy. There is no dedicated function directing the group of monsters through this sequence. This differs from the explicitly scripted elements of Chthon's encounter examined in *Boss Monsters*, although scripted and emergent behavior can coexist within a map.

## Summary

Difficulty changes the entities that are present when a map is loaded and modifies a small number of operations in the game code. Most shared monster AI remains unchanged. Nightmare primarily affects attack cooldowns, refire, pain deadlines and selected monster-specific attacks.

Monster infighting arises when `T_Damage()` assigns an attacker as the damaged monster's enemy. The ordinary hunting and attack behaviors implement the resulting combat, and `ai_run()` can subsequently restore a living previous enemy. These mechanisms, together with shared sight signals, independently executing entities, geometry, timing and random choices, produce encounters that are not explicitly implemented as complete sequences of events.
