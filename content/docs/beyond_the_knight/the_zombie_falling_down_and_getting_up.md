---
title: "The Zombie: Falling Down and Getting Up"
weight: 150
---

# The Zombie: Falling Down and Getting Up

A Zombie can withstand repeated shotgun blasts, collapse to the ground, and then get back up and continue attacking. A sufficiently powerful hit, however, can destroy it immediately. Falling down looks like dying, but the two behaviors have very different implementations.

We examine how `zombie_pain()` restores health and selects a pain behavior, how the state functions of the `zombie_paine*` sequence change the monster's solidity and schedule its recovery, and how `T_Damage()` determines whether the Zombie survives at all.

## Meet the Zombie

The Zombie is implemented in `zombie.qc`. Its spawn function, `monster_zombie()`, configures an ordinary walking monster with `MOVETYPE_STEP`, `SOLID_SLIDEBOX`, and an initial health of 60. The following excerpt establishes its bounding box, health, and behavior callbacks:

```c
	setsize (self, '-16 -16 -24', '16 16 40');
	self.health = 60;

	self.th_stand = zombie_stand1;
	self.th_walk = zombie_walk1;
	self.th_run = zombie_run1;
	self.th_pain = zombie_pain;
	self.th_die = zombie_die;
	self.th_missile = zombie_missile;
```

Unlike the monsters with both melee and missile attacks, the Zombie has no registered melee behavior callback. It throws pieces of flesh, even at close range. Its distinctive behavior is implemented primarily by its pain callback, `zombie_pain()`.

The spawn function also supports a crucified variant that uses `MOVETYPE_NONE` and executes the `zombie_cruc*` sequence instead of entering the ordinary walking monster initialization process. We consider only the ordinary, initialized Zombie in this chapter.

## Throwing Pieces of Flesh

The Zombie uses the generic `CheckAttack()` function in `fight.qc`, examined in *Deciding to Attack*. Without a melee behavior callback, it can select a missile attack even in the melee range category. Its missile behavior callback randomly selects one of three attack behavior sequences. From `zombie.qc`:

```c
void() zombie_missile =
{
	local float	r;

	r = random();

	if (r < 0.3)
		zombie_atta1 ();
	else if (r < 0.6)
		zombie_attb1 ();
	else
		zombie_attc1 ();
};
```

Each sequence repeatedly invokes `ai_face()` to turn toward the enemy and invokes `ZombieFireGrenade()` in its final state function before returning to running.

| Behavior entry point | Approximate probability | State functions | Projectile release |
|---|---:|---:|---|
| `zombie_atta1()` | 30% | 13 | `zombie_atta13()` |
| `zombie_attb1()` | 30% | 14 | `zombie_attb14()` |
| `zombie_attc1()` | 40% | 12 | `zombie_attc12()` |

`ZombieFireGrenade()` creates a projectile much like the Ogre's grenade. Both use a point-sized bounding box, `MOVETYPE_BOUNCE`, `SOLID_BBOX`, and a velocity initially calculated toward the enemy, scaled by 600, with its vertical component replaced by 200. The Zombie's projectile starts at an offset associated with the selected attack sequence and uses the `progs/zom_gib.mdl` model.

The principal difference is the response to contact. From `zombie.qc`:

```c
void() ZombieGrenadeTouch =
{
	if (other == self.owner)
		return;		// don't explode on owner
	if (other.takedamage)
	{
		T_Damage (other, self, self.owner, 10 );
		sound (self, CHAN_WEAPON, "zombie/z_hit.wav", 1, ATTN_NORM);
		remove (self);
		return;
	}
	sound (self, CHAN_WEAPON, "zombie/z_miss.wav", 1, ATTN_NORM);	// bounce sound
	self.velocity = '0 0 0';
	self.avelocity = '0 0 0';
	self.touch = SUB_Remove;
};
```

The projectile ignores contact with its owner. Contact with an entity eligible to receive damage invokes `T_Damage()` with a damage argument of 10, credits the Zombie as the attacker, and removes the projectile. Other contact clears the projectile's linear and angular velocity and replaces its touch callback with `SUB_Remove()`. Its scheduled removal 2.5 seconds after creation remains in place. The engine still handles its subsequent physics; clearing velocity is not a change of movement type.

Unlike the grenade in *The Ogre: Throwing a Grenade*, the Zombie's projectile does not explode or cause radius damage, either upon contact or when its scheduled lifetime expires. It is the same general projectile architecture with different contact handling and a different scheduled function.

## Taking Damage Without Losing Health

The Zombie uses the same damage-processing function as other monsters. As examined in *Taking Damage and Feeling Pain*, `T_Damage()` in `combat.qc` calculates `take`, the damage remaining after applicable adjustments, rounded upward. If damage processing proceeds, it reduces the recipient's health and tests whether the damage is fatal:

```c
	targ.health = targ.health - take;

	if (targ.health <= 0)
	{
		Killed (targ, attacker);
		return;
	}
```

If the monster survives, `T_Damage()` processes any applicable change of enemy and invokes the registered pain callback, with `self` representing the damaged monster. The first executable statement of `zombie_pain()` in `zombie.qc` is:

```c
	self.health = 60;		// allways reset health
```

Every invocation restores the Zombie's health to 60 before deciding whether to initiate a pain behavior. For example, a Zombie with 60 health that receives 20 points of effective damage temporarily has 40 health. Its pain callback immediately restores health to 60, regardless of whether it changes behavior.

```mermaid
flowchart TD
    accTitle: Damage processing and health restoration
    accDescr: Fatal damage leads to death; surviving damage reaches the pain callback and restores health.
    A["T_Damage(): subtract take from health"] --> B{"health <= 0?"}
    B -->|Yes| C["Killed()"]
    C --> D["zombie_die(): gibbing"]
    B -->|No| E["Process applicable change of enemy"]
    E --> F["zombie_pain(): health = 60"]
    F --> G["Select or preserve pain behavior"]
```

*Figure: Damage processing for an ordinary Zombie. Solid arrows between function invocations represent immediate calls; other arrows represent control flow. Fatal damage bypasses the pain callback. Early returns unrelated to the health test and intermediate shared death processing are omitted.*

There is no gradual regeneration or accumulation of nonfatal damage across ordinary invocations of `T_Damage()`. The reduction and restoration occur during the same invocation. What can persist across damage events is information about the Zombie's pain behavior.

## Deciding How to React to Damage

The Zombie records information about its pain behavior in an additional entity field declared in `zombie.qc`:

```c
.float inpain;
```

Each Zombie maintains its own value. The pain callback uses three values:

| `inpain` | Meaning during ordinary uninterrupted execution |
|---:|---|
| 0 | No pain behavior marked as underway |
| 1 | One of the four ordinary pain behavior sequences |
| 2 | The extended knockdown and recovery behavior sequence |

These are interpretations of the values used by the code, not named state constants. In particular, `inpain == 2` does not mean that the monster is necessarily lying on the ground. It also applies while falling and getting back up.

The pain callback also uses `pain_finished`, an existing entity field representing a pain deadline. The complete function from `zombie.qc` is:

```c
void(entity attacker, float take) zombie_pain =
{
	local float r;

	self.health = 60;		// allways reset health

	if (take < 9)
		return;				// totally ignore

	if (self.inpain == 2)
		return;			// down on ground, so don't reset any counters

// go down immediately if a big enough hit
	if (take >= 25)
	{
		self.inpain = 2;
		zombie_paine1 ();
		return;
	}

	if (self.inpain)
	{
// if hit again in next gre seconds while not in pain frames, definately drop
		self.pain_finished = time + 3;
		return;			// currently going through an animation, don't change
	}

	if (self.pain_finished > time)
	{
// hit again, so drop down
		self.inpain = 2;
		zombie_paine1 ();
		return;
	}

// gp into one of the fast pain animations
	self.inpain = 1;

	r = random();
	if (r < 0.25)
		zombie_paina1 ();
	else if (r <  0.5)
		zombie_painb1 ();
	else if (r <  0.75)
		zombie_painc1 ();
	else
		zombie_paind1 ();
};
```

The order of the tests is significant. Health is restored before any early return, and the damage thresholds are evaluated only for damage that the monster survived.

### Ignoring Damage

When `take` is less than 9, the pain callback returns without initiating a pain behavior. The monster can continue attacking or pursuing its enemy. The damage is ignored for the purposes of pain behavior, not necessarily for shared damage processing, which may already have changed its enemy.

If `inpain` is 2, the callback also returns. Once the extended knockdown and recovery sequence has begun, no further nonfatal damage can restart or replace that sequence through this callback. This applies even to damage that would otherwise cause the Zombie to fall down.

### Falling Down After a Large Hit

If neither early return applies and `take` is at least 25, the callback sets `inpain` to 2 and immediately invokes `zombie_paine1()`. The state function selects the first animation frame of the knockdown sequence and schedules its continuation, replacing the continuation of the previously active behavior.

Because this test precedes the test for ordinary pain, a large hit can interrupt an ordinary pain behavior as well as an attack or pursuit.

### Responding to Repeated Damage

Damage between 9 and 24 points reaches the next two tests. If an ordinary pain behavior is underway (`inpain == 1`), the callback establishes a pain deadline three seconds in the future:

```c
self.pain_finished = time + 3;
```

It then returns without invoking another state function. Repeated qualifying damage during ordinary pain can extend the deadline.

When the Zombie is no longer marked as performing a pain behavior, a qualifying hit before that deadline initiates the extended knockdown sequence. At the deadline itself, the comparison `self.pain_finished > time` is false.

If neither condition applies, the callback sets `inpain` to 1 and selects one of four ordinary pain behavior sequences with approximately equal probability. This branch does not establish a pain deadline.

```mermaid
flowchart TD
    accTitle: Pain callback decision flow
    accDescr: Health is restored before ordered tests select an ordinary pain sequence, knockdown, deadline extension, or return.
    A["zombie_pain(): health = 60"] --> B{"take < 9?"}
    B -->|Yes| R["Return"]
    B -->|No| C{"inpain == 2?"}
    C -->|Yes| R
    C -->|No| D{"take >= 25?"}
    D -->|No| E{"inpain != 0?"}
    E -->|Yes| F["pain_finished = time + 3"]
    F --> R
    E -->|No| G{"pain_finished > time?"}
    G -->|No| H["inpain = 1; randomly select pain sequence"]
    H --> I["zombie_paina1(), painb1(), painc1(), or paind1()"]
    D -->|Yes| J["inpain = 2"]
    G -->|Yes| J
    J --> K["zombie_paine1()"]
```

*Figure: Decision flow within `zombie_pain()`. Arrows represent control flow except the arrows to behavior entry points, which represent immediate function calls. The order of tests determines which response takes precedence.*

The following table summarizes the damage thresholds, assuming the Zombie begins damage processing with 60 health and the damage is applied.

| Effective damage (`take`) | Response |
|---:|---|
| Less than 9 | No new pain behavior |
| 9–24 | Ordinary pain, extension of the pain deadline, knockdown, or no new pain behavior, depending on runtime state |
| 25–59 | Knockdown unless `inpain` is already 2 |
| 60 or more | Fatal damage; the pain callback is not invoked |

## Recovering From Ordinary Pain

The four ordinary pain behavior sequences are named `zombie_paina*` through `zombie_paind*`. Their state functions select animation frames, play sounds, and in some cases request movement using `ai_pain()` and `ai_painforward()`.

In `ai.qc`, `ai_pain()` invokes `ai_back()`, which requests movement opposite the monster's current yaw. `ai_painforward()` requests movement along its desired yaw. Neither guarantees actual displacement.

| Sequence | State functions | Nominal time until `zombie_run1()` |
|---|---:|---:|
| A | 12 | 1.2 seconds |
| B | 28 | 2.8 seconds |
| C | 18 | 1.8 seconds |
| D | 13 | 1.3 seconds |

The durations assume uninterrupted execution at the default 0.1-second scheduling interval. Sequence B is notable because it plays the falling sound, `zombie/z_fall.wav`, but never changes the monster's solidity or establishes the additional delay of the extended knockdown sequence. A visual depiction of falling need not imply the same game behavior.

> **🔴 EDITORIAL — EXPERIMENT:** Inspect representative animation frames of the ordinary pain sequences, particularly sequence B, and confirm which poses depict falling or lying on the ground. If useful, include a small contact sheet using publication-cleared model assets.
>
> *Figure: Representative animation frames from the four ordinary pain sequences, contrasting their appearance with the extended knockdown sequence.*

Each sequence ends by scheduling `zombie_run1()`. This state function in `zombie.qc` is significant:

```c
void() zombie_run1		=[	$run1,		zombie_run2	] {ai_run(1);self.inpain = 0;};
```

It clears `inpain` after invoking `ai_run()`. Thus, the ordinary pain sequence has not cleared `inpain` merely because its last state function has executed. The assignment occurs when the running behavior entry point executes. The pain deadline is not cleared, allowing it to influence later damage responses.

### When Repeated Damage Causes Knockdown

Consider three hits of 15 points each, assuming pain sequence A is selected, the enemy remains unchanged, and the game is not on Nightmare difficulty.

The first hit, at relative time 0.0, begins an ordinary pain behavior. A second hit at 0.5 seconds establishes a pain deadline at 3.5 seconds, without restarting the sequence. At 1.2 seconds, `zombie_run1()` executes and clears `inpain`. A third hit at 2.0 seconds arrives when `inpain` is 0 but the pain deadline is still in the future, so it initiates knockdown.

![Two timelines comparing three 15-point hits, with the third hit occurring before or after the pain deadline.](figures/zombie-repeated-damage.svg)

*Figure: Repeated ordinary damage with different timing. In both illustrative sequences, the initial pain deadline has expired, each hit reaches the pain callback, and health is restored to 60. A third hit after ordinary pain ends but before the deadline causes knockdown; a third hit after the deadline selects another ordinary pain sequence instead. These are source-derived examples, not measured traces.*

If the second hit had arrived after the first pain sequence completed, it would not have established the deadline through the `inpain` branch. If a hit of 30 points had arrived during the first sequence, it would have initiated knockdown immediately. The code is not a simple counter of hits within a fixed interval, as the comment preceding `zombie_pain()` might suggest.

## Falling Down

The extended knockdown and recovery behavior is implemented by `zombie_paine1()` through `zombie_paine30()`. It begins with `inpain` already set to 2. The first state function plays a pain sound and restores health. The next eight state functions invoke `ai_pain()` with requested movement distances totaling 23 game-world units backward. This is animation-associated movement, not a separate physics mechanism for falling down.

The important change occurs in `zombie_paine10()`, in `zombie.qc`:

```c
void() zombie_paine10	=[	$paine10,	zombie_paine11	] {
sound (self, CHAN_BODY, "zombie/z_fall.wav", 1, ATTN_NORM);
self.solid = SOLID_NOT;
};
```

The Zombie plays the falling sound and changes its solidity to `SOLID_NOT`. Its original bounding box extents remain unchanged, as do its movement type, behavior callbacks, and `takedamage` field. It is alive and can continue scheduled thinking, but it no longer acts as an ordinary solid obstruction.

![Two side-view schematics comparing an upright solid Zombie and a non-solid downed Zombie, with identical nominal bounding box extents.](figures/zombie-solidity.svg)

*Figure: Changing solidity without changing bounding box extents. Both panels show the same 32-unit width and 64-unit height of the nominal bounding box; the model poses are schematic. The dashed boundary indicates extents that are retained but do not act as an ordinary solid obstruction.*

### Can a Downed Zombie Be Hit?

Although `T_Damage()` does not test solidity, most attacks depend on collision-related queries to identify the entity receiving damage. In the GPL engine source (`WinQuake/world.c`), `SV_ClipToLinks()` skips entities whose solidity is `SOLID_NOT`. When `SV_LinkEdict()` links a non-solid entity into the world, it also skips insertion into the ordinary solid and trigger collision lists.

This excludes the downed Zombie from ordinary hitscan traces and projectile collisions. It also excludes the Zombie from radius damage: `PF_findradius()` in `WinQuake/pr_cmds.c` contains the following test when examining entities:

```c
		if (ent->v.solid == SOLID_NOT)
			continue;
```

Consequently, `T_RadiusDamage()` cannot discover the downed Zombie using its ordinary `findradius()` search. It is not simply immune to damage. If a game mechanism supplies its entity reference directly to `T_Damage()` and the damage is applied, the usual health test still determines whether it dies.

### Waiting on the Ground

The next state function in `zombie.qc` extends the scheduled think time:

```c
void() zombie_paine11	=[	$paine11,	zombie_paine12	] {self.nextthink = self.nextthink + 5;self.health = 60;};
```

The state declaration establishes `zombie_paine12()` as the default continuation, normally scheduled 0.1 seconds later. The function body adds five seconds to `nextthink`, producing a nominal delay of 5.1 seconds. Health is restored again.

No waiting loop is necessary. The selected animation frame persists and the monster does not repeatedly invoke ordinary monster AI while waiting. The engine continues to manage the entity and eventually invokes its scheduled function.

## Getting Back Up

While the Zombie is non-solid, another entity can occupy its position. Restoring solidity without checking the position could leave overlapping solid entities. The next state function, `zombie_paine12()` in `zombie.qc`, attempts to restore solidity:

```c
void() zombie_paine12	=[	$paine12,	zombie_paine13	]{
// see if ok to stand up
self.health = 60;
sound (self, CHAN_VOICE, "zombie/z_idle.wav", 1, ATTN_IDLE);
self.solid = SOLID_SLIDEBOX;
if (!walkmove (0, 0))
{
	self.think = zombie_paine11;
	self.solid = SOLID_NOT;
	return;
}
};
```

The state function selects the next animation frame and establishes `zombie_paine13()` as its default continuation. It restores health, plays a sound, sets `solid` to `SOLID_SLIDEBOX`, and invokes `walkmove(0, 0)`.

### Testing the Position

The two arguments to `walkmove()` specify a yaw and a requested movement distance. With a distance of zero, the Zombie is not attempting to travel horizontally. It is reusing the engine's ordinary movement validation mechanism to test whether it can occupy the position as a solid walking monster.

`PF_walkmove()` in `WinQuake/pr_cmds.c` first checks for one of the flags `FL_ONGROUND`, `FL_FLY`, or `FL_SWIM`. It then constructs a horizontal displacement vector and invokes `SV_movestep()` in `WinQuake/sv_move.c`. For an ordinary grounded Zombie, the displacement is zero, but the engine still performs its normal step-height collision trace and floor-support checks, as examined in *Running and Chasing*. The same bounding box is used throughout. A successful movement step may adjust the origin vertically and relink the entity.

![Two side views of a downed Zombie testing its existing bounding box, one clear and one blocked by another entity.](figures/zombie-recovery-clearance.svg)

*Figure: Reusing a movement step to test recovery. The clear position permits the nominal solid bounding box to be restored; the obstructed example depicts an overlap that prevents the movement step from succeeding. This is a conceptual illustration under ordinary grounded conditions, not a literal depiction of all the engine's traces.*

The operation is not a dedicated standing-clearance query. It can fail for reasons other than an overlapping entity, including unsuitable floor support. The return value of the movement operation determines what happens next.

### Retrying or Continuing

If `walkmove()` fails, the function replaces the scheduled continuation with `zombie_paine11()` and restores `SOLID_NOT`. The scheduled think time is unchanged. After the default 0.1-second interval, `zombie_paine11()` executes again, scheduling another attempt 5.1 seconds later. Thus, failed attempts are separated by a nominal 5.2 seconds, and there is no explicit retry limit.

If the movement succeeds, the default continuation `zombie_paine13()` remains scheduled. The Zombie remains solid while the remaining state functions advance the animation sequence and request a few movement steps. The last state function, from `zombie.qc`, schedules running:

```c
void() zombie_paine30	=[	$paine30,	zombie_run1		] {};
```

The monster can be hit again as soon as solidity is restored and the entity participates in ordinary collision queries, even though `inpain` remains 2. Nonfatal damage still cannot initiate a new pain behavior through `zombie_pain()`. `zombie_run1()` eventually executes and clears `inpain`.

```mermaid
flowchart TD
    accTitle: Knockdown and recovery behavior sequence
    accDescr: The Zombie becomes non-solid, waits, tests movement, and either retries or completes recovery.
    A["zombie_pain(): inpain = 2"] --> B["zombie_paine1()"]
    B -.-> C["paine2–9: backward movement requests"]
    C -.-> D["paine10: SOLID_NOT"]
    D -.-> E["paine11: nextthink += 5"]
    E -.->|5.1 s| F["paine12: SOLID_SLIDEBOX"]
    F --> G["walkmove(0, 0)"]
    G --> H{"Movement succeeds?"}
    H -->|No| I["Restore SOLID_NOT; think = zombie_paine11"]
    I -.->|0.1 s| E
    H -.->|Yes: default continuation| J["paine13–30: recovery"]
    J -.-> K["zombie_run1(): clear inpain"]
```

*Figure: Knockdown and recovery behavior sequence. Dashed arrows represent scheduled continuations, including the replacement continuation after a failed movement step. Solid arrows represent immediate calls or control flow within a function. The intervening state functions are grouped, and interruptions from outside this sequence are omitted.*

![Timeline showing the knockdown, non-solid interval, recovery, and inpain values over eight nominal seconds.](figures/zombie-knockdown-timeline.svg)

*Figure: Nominal timing of an uninterrupted knockdown with a successful first recovery attempt. Solidity changes at 0.9 and 6.1 seconds, while `inpain` remains 2 until `zombie_run1()` executes at 8.0 seconds. Timing is derived from the standard 0.1-second state-function interval in the GPL engine source, not measured in the game.*

> **🔴 EDITORIAL — EXPERIMENT:** Instrument `zombie_paine10()`, `zombie_paine11()`, `zombie_paine12()`, and `zombie_run1()` to record time, origin, solidity, `inpain`, and the result of `walkmove()`. Compare an unobstructed recovery with one where a player occupies the Zombie's position and later moves away.

## Killing a Zombie

The Zombie normally has 60 health at the beginning of each damage event. Because `T_Damage()` tests for death before invoking the pain callback, a single invocation that applies at least 60 points of effective damage is fatal. The general condition is `take >= health`, where `health` is the value before subtraction. Damage must first reach the Zombie and pass the applicable checks in `T_Damage()`.

The source comment preceding `zombie_pain()` refers to 60 points of damage in a single frame. More precisely, it is the amount applied in a single invocation of `T_Damage()` that matters, not the amount delivered within one engine frame. Two invocations applying 30 points each both allow health to be restored. One invocation applying 60 points does not.

![Comparison of two separate 30-point damage invocations and one 60-point damage invocation, showing health before subtraction and after the pain callback or fatal test.](figures/zombie-fatal-damage.svg)

*Figure: Separate damage invocations versus one accumulated damage invocation. The horizontal axis represents execution order rather than elapsed game time. The examples assume each invocation reaches the health subtraction and the Zombie initially has 60 health.*

This distinction matters for shotgun attacks. As examined in *The Grunt: Shooting at the Player*, `FireBullets()` in `weapons.qc` uses `AddMultiDamage()` and `ApplyMultiDamage()` to combine damage contributions before invoking `T_Damage()`. Multiple pellets can therefore contribute to one fatal damage event.

| Attack | Nominal damage under stated assumptions |
|---|---:|
| Shotgun, all six pellets accumulated | 24 |
| Super shotgun, all 14 pellets accumulated | 56 |
| Quad shotgun, all six pellets accumulated | 96 |
| Direct player rocket impact | 100–120 before rounding |
| Ogre grenade radius damage | At most 40 |

The examples follow the damage arguments in `weapons.qc` and `ogre.qc` and the quad multiplier in `T_Damage()`. They assume a Zombie that can be hit, with no other applicable damage adjustments or protections. The super shotgun can cause knockdown but cannot ordinarily kill a full-health Zombie in one shot without a damage multiplier. Explosive damage is not required; the implementation only requires sufficiently large effective damage.

When fatal damage occurs, `Killed()` performs shared death processing, including kill accounting and disabling `takedamage`, as examined in *Dying*. It then invokes the registered death callback. From `zombie.qc`:

```c
void() zombie_die =
{
	sound (self, CHAN_VOICE, "zombie/z_gib.wav", 1, ATTN_NORM);
	ThrowHead ("progs/h_zombie.mdl", self.health);
	ThrowGib ("progs/gib1.mdl", self.health);
	ThrowGib ("progs/gib2.mdl", self.health);
	ThrowGib ("progs/gib3.mdl", self.health);
};
```

There is no ordinary death behavior sequence or additional gibbing threshold. The Zombie's death callback always invokes the shared functions to create a head and gibs. Falling down, by contrast, does not invoke `Killed()` or the death callback, and does not increase the killed-monster counter. Getting back up is not resurrection.

## Interactions With Shared Game Logic

The preceding traces assume the Zombie's scheduled continuation is not replaced by another mechanism. Two interactions with shared damage processing qualify this description.

On Nightmare difficulty (`skill == 3`), `T_Damage()` assigns a new pain deadline after invoking the registered pain callback. From `combat.qc`:

```c
	if (self.th_pain)
	{
		self.th_pain (attacker, take);
	// nightmare mode monsters don't go into pain frames often
		if (skill == 3)
			self.pain_finished = time + 5;
	}
```

The five-second deadline replaces any three-second deadline established by `zombie_pain()`. It is also established when the pain callback returns without starting a new behavior. Thus, on Nightmare, an ordinary hit can establish a deadline without another hit arriving during ordinary pain. Even damage below 9 can establish it. A subsequent qualifying hit when `inpain` is 0 may therefore cause knockdown under different conditions than on other difficulties. The `FIXME` comment in `zombie.qc` acknowledges the interaction. We consider other difficulty-dependent behavior in *Difficulty, Infighting and Emergent Behaviour*.

A change of enemy can also affect the pain behavior. `T_Damage()` may invoke `FoundTarget()` before invoking the pain callback. `FoundTarget()` calls `HuntTarget()`, which schedules `self.th_run`, replacing the current continuation. If the Zombie's pain callback then returns without invoking a state function, the running continuation can remain scheduled. In particular, the callback's `inpain == 2` test does not protect the previously scheduled continuation against this change. If this occurs while non-solid, `zombie_run1()` clears `inpain` but does not explicitly restore solidity. Whether this combination occurs through ordinary gameplay requires verification, since ordinary attacks cannot discover a non-solid Zombie.

> **🔴 EDITORIAL — EXPERIMENT:** Cause an eligible change of enemy during the falling, waiting, or recovery portions of the extended pain sequence. Trace `enemy`, `think`, `nextthink`, `solid`, and `inpain`. Distinguish interruption possible through a direct diagnostic call to `T_Damage()` from interruption achievable through ordinary gameplay.

## Summary

The Zombie's apparent resistance to damage is a consequence of restoring health in its pain callback after the shared fatal damage test. Damage magnitude, `inpain`, and the pain deadline determine whether the monster continues its current behavior, performs ordinary pain, or begins knockdown. Fatal damage bypasses this callback and results in gibbing.

Knockdown and recovery use the familiar state-function mechanism to coordinate animation frames, changes to solidity, an extended scheduled think time, and a movement test that can be retried. The Zombie never needs to die and come back to life. Its distinctive behavior emerges from monster-specific code operating within the existing damage, thinking, and movement mechanisms.
