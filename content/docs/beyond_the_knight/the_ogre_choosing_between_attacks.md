---
title: "The Ogre: Choosing Between Attacks"
weight: 30
---

# The Ogre: Choosing Between Attacks

The Ogre attacks nearby enemies with a chainsaw and more distant enemies with grenades. During pursuit, it can stop advancing, turn toward its enemy and then begin either attack. How does it choose which attack to perform, and how does it retain that decision while turning?

We examine `OgreCheckAttack()` in `fight.qc`, the `attack_state` entity field and the shared monster AI functions `ai_run_melee()`, `ai_run_missile()` and `FacingIdeal()`. We then follow the Ogre's two chainsaw behavior sequences to see how a selected attack becomes a series of movement requests and damage attempts.

## Attack Behavior Callbacks

The Ogre is a walking monster implemented in `ogre.qc`. Unlike monsters with only one type of attack, its spawn function, `monster_ogre()`, registers both attack behavior callbacks:

```c
	self.th_melee = ogre_melee;
	self.th_missile = ogre_nail1;
```

The melee behavior entry point, `ogre_melee()`, chooses between two chainsaw behavior sequences. The missile behavior entry point, `ogre_nail1()`, begins the grenade attack sequence despite its name.

| Monster | `th_melee` | `th_missile` |
|---|---|---|
| Knight | `knight_atk1` | Unassigned |
| Grunt | Unassigned | `army_atk1` |
| Ogre | `ogre_melee` | `ogre_nail1` |

Registering both callbacks makes both behaviors available to the game code. It does not determine which attack the Ogre will perform. That decision is made during its running behavior.

## Choosing an Attack

The Ogre's running state functions invoke `ai_run()`, which considers the current enemy and determines whether to attack or continue pursuit. We examined this shared function in *Running and Chasing*.

When no melee or missile attack is pending, `ai_run()` can invoke `CheckAnyAttack()`. In `ai.qc`, this function first checks the shared global `enemy_vis` and then dispatches to a monster-specific attack selector according to the monster's classname. For `monster_ogre`, it invokes `OgreCheckAttack()` in `fight.qc`.

The complete attack selector is as follows:

```c
float() OgreCheckAttack =
{
	local vector	spot1, spot2;
	local entity	targ;
	local float		chance;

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

	traceline (spot1, spot2, FALSE, self);

	if (trace_inopen && trace_inwater)
		return FALSE;			// sight line crossed contents

	if (trace_ent != targ)
	{
		return FALSE;	// don't have a clear shot
	}

// missile attack
	if (time < self.attack_finished)
		return FALSE;

	if (enemy_range == RANGE_FAR)
		return FALSE;

	else if (enemy_range == RANGE_NEAR)
		chance = 0.10;
	else if (enemy_range == RANGE_MID)
		chance = 0.05;
	else
		chance = 0;

	self.attack_state = AS_MISSILE;
	SUB_AttackFinished (1 + 2*random());
	return TRUE;
};
```

### Melee Attack Selection

The first branch considers a melee attack. The shared global `enemy_range`, calculated by `ai_run()`, must contain `RANGE_MELEE`. As described in *Finding an Enemy*, this range category corresponds to a distance of less than 120 game-world units between the entities' viewing positions.

The function also requires `CanDamage(self.enemy, self)` to succeed. For an ordinary player or monster, `CanDamage()` in `combat.qc` traces from the Ogre's origin to the enemy's origin and, if necessary, to four positions offset horizontally from it. These line traces ignore ordinary non-brush-model entities. At least one trace must reach its destination without obstruction. We examine the function more fully in *The Ogre: Throwing a Grenade*.

If both conditions hold, `OgreCheckAttack()` assigns `AS_MELEE` to `attack_state` and returns `TRUE`. It does not invoke `th_melee`. The selected attack has been recorded, but its behavior sequence has not begun.

Melee selection takes priority over missile selection. In particular, the melee branch precedes the check of `attack_finished`, so the missile attack cooldown does not prevent the Ogre from selecting a chainsaw attack. If the melee checks fail, the function continues to consider a missile attack.

### Missile Attack Selection

The missile branch requires the attack cooldown to have expired and the enemy to be visible. It then performs a line trace between the entities' viewing positions, this time without ignoring other solid entities. The trace must encounter the enemy itself and must not report crossing both open space and water.

These are attack path checks, distinct from the line-of-sight visibility and `CanDamage()` tests. A visible enemy may have an intervening entity obstructing the attack path. The line trace is not a prediction of the grenade's curved trajectory.

After another cooldown check, `OgreCheckAttack()` rejects `RANGE_FAR`, corresponding to distances of 1,000 units or greater between viewing positions. The remaining range categories are accepted if the preceding conditions succeed.

### An Unused Attack Chance

The local variable `chance` is assigned 0.10 for `RANGE_NEAR`, 0.05 for `RANGE_MID`, and zero otherwise. Unlike `SoldierCheckAttack()`, examined in *The Grunt: Shooting at the Player*, this function never tests the calculated chance against a random value. In fact, it never reads the variable.

Instead, execution proceeds directly to the assignment of `AS_MISSILE`, the call to `SUB_AttackFinished()` and the return of `TRUE`. Thus, once all the preceding checks succeed, the Ogre selects a missile attack. The assigned values do not establish attack probabilities. Even the zero assignment does not prevent selection if the melee branch failed and the remaining checks passed.

The random value in `SUB_AttackFinished (1 + 2*random())` controls the cooldown duration, not whether the attack is selected. The unused variable is an observable property of the GPL QuakeC v1.01 implementation; its original purpose cannot be established from this function alone.

```mermaid
flowchart TD
    accTitle: Ogre attack selection
    accDescr: Melee has priority; missile selection requires cooldown, visibility, clear attack path and non-far range.
    A["CheckAnyAttack(): enemy visible?"] -->|No| N["No attack selected"]
    A -->|Yes| B["OgreCheckAttack()"]
    B --> C{"Melee range and CanDamage()?"}
    C -->|Yes| M["attack_state = AS_MELEE<br/>Return TRUE"]
    C -->|No| D{"Cooldown expired?"}
    D -->|No| N
    D -->|Yes| E{"Clear attack path?"}
    E -->|No| N
    E -->|Yes| F{"RANGE_FAR?"}
    F -->|Yes| N
    F -->|No| G["attack_state = AS_MISSILE<br/>Set cooldown; return TRUE"]
```

*Figure: The Ogre's attack selection decision flow. Arrows represent decision flow rather than scheduled continuations. Repeated visibility and cooldown checks and the unused assignments to `chance` are omitted. Neither successful outcome begins an attack behavior sequence.*

### The Missile Attack Cooldown

The field `attack_finished` contains an absolute game-time threshold. The selector rejects a missile attack while `time < self.attack_finished`. The shared function `SUB_AttackFinished()` in `subs.qc` establishes this threshold:

```c
void(float normal) SUB_AttackFinished =
{
	self.cnt = 0;		// refire count for nightmare
	if (skill != 3)
		self.attack_finished = time + normal;
};
```

Outside Nightmare difficulty (Nightmare corresponds to `skill == 3`), the Ogre's call with `1 + 2*random()` establishes a cooldown of approximately one to three seconds, measured from attack selection. On Nightmare, the function does not update `attack_finished`. It resets `cnt` regardless of difficulty; the Grunt's use of this field for refire is covered in *The Grunt: Shooting at the Player*.

The cooldown begins before the grenade attack sequence starts, not when the grenade is launched or the sequence finishes. Similarly, `HuntTarget()` calls `SUB_AttackFinished(1)` when preparing a monster to hunt, as discussed in *Waking Up and Hunting*. Neither cooldown prevents melee selection by `OgreCheckAttack()`.

## Retaining the Selected Attack

### The Attack State Field

The declarations in `defs.qc` introduce four named values associated with the `attack_state` entity field:

```c
.float	attack_state;

float	AS_STRAIGHT		= 1;
float	AS_SLIDING		= 2;
float	AS_MELEE		= 3;float	AS_MISSILE		= 4;
```

`attack_state` belongs to the individual monster, unlike shared globals such as `enemy_range` and `enemy_yaw`. This allows an attack decision to survive beyond the current execution of `ai_run()`.

| Value | Use in shared monster AI |
|---|---|
| `AS_STRAIGHT` | No pending melee or missile attack; no sliding movement |
| `AS_SLIDING` | Requests sideways movement; examined in *The Scrag: Flying and Strafing* |
| `AS_MELEE` | A selected melee attack awaiting initiation |
| `AS_MISSILE` | A selected missile attack awaiting initiation |

The Ogre does not explicitly initialize `attack_state` to `AS_STRAIGHT`. The GPL engine source clears the QuakeC field storage of newly allocated entities in `ED_ClearEdict()` in `WinQuake/pr_edict.c`. An Ogre with an otherwise unassigned attack state therefore initially has zero in this field. Zero also permits the ordinary attack-selection and movement path through `ai_run()`.

The field is not a complete representation of the Ogre's high-level behavior. In particular, `AS_MELEE` and `AS_MISSILE` identify an attack that has been selected, not an attack behavior sequence that is currently executing.

### Returning to the Running Sequence

The relevant portion of `ai_run()` in `ai.qc` handles previously selected attacks before considering a new one:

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

	if (CheckAnyAttack ())
		return;					// beginning an attack
```

When `OgreCheckAttack()` returns `TRUE`, execution returns through `CheckAnyAttack()` and `ai_run()`. No attack callback is invoked and the default continuation established by the running state function remains scheduled. The ordinary movement request at the end of `ai_run()` is also skipped.

The branches that handle `AS_MELEE` and `AS_MISSILE` have already been passed during this invocation. The earliest opportunity to act on the selected attack is therefore a subsequent invocation of `ai_run()`, ordinarily about 0.1 seconds later. This is true even if the Ogre was already facing its enemy when the attack was selected.

This differs from the Grunt's selector, which invokes its missile behavior callback immediately when its probability test succeeds.

```mermaid
flowchart TD
    accTitle: Selecting and initiating a melee attack
    accDescr: A running state function selects a melee attack, and a later running state function initiates the attack when sufficiently aligned.
    R2["ogre_run2()"] --> A2["ai_run(12)"]
    A2 --> C["CheckAnyAttack()"]
    C --> O["OgreCheckAttack()<br/>Assign AS_MELEE; return TRUE"]
    R2 -.->|"Default continuation retained"| R3["ogre_run3()"]
    R3 --> A3["ai_run(8)"]
    A3 --> M["ai_run_melee()"]
    M -->|"If sufficiently aligned"| CB["ogre_melee()"]
    CB --> S["ogre_swing1() (example)"]
    S -.->|"New continuation"| S2["ogre_swing2()"]
    R3 -.->|"If not sufficiently aligned"| R4["ogre_run4()"]
```

*Figure: Selecting a melee attack during one running state function and acting upon it during a subsequent one. Solid arrows denote immediate function calls; dashed arrows denote scheduled continuations. The two possible continuations from the second running invocation are alternatives, and other execution paths and interruptions are omitted.*

## Turning Before Attacking

The shared functions `ai_run_melee()` and `ai_run_missile()` act on an attack that has already been selected. The melee implementation in `ai.qc` is:

```c
void() ai_run_melee =
{
	self.ideal_yaw = enemy_yaw;
	ChangeYaw ();

	if (FacingIdeal())
	{
		self.th_melee ();
		self.attack_state = AS_STRAIGHT;
	}
};
```

`ai_run_melee()` copies the enemy yaw calculated by `ai_run()` into `ideal_yaw`. It then invokes the `ChangeYaw()` built-in function to turn toward that desired yaw. If `FacingIdeal()` succeeds, it invokes the melee behavior callback and resets `attack_state` to `AS_STRAIGHT` after that call returns.

If the orientation check fails, neither of those operations occurs. The attack remains pending and the running state function's default continuation remains scheduled. Despite the source comment describing turning and closing, `ai_run_melee()` contains no movement request of its own. The Ogre may approach its enemy once the melee behavior sequence begins.

The corresponding missile function differs in the callback it invokes:

```c
void() ai_run_missile =
{
	self.ideal_yaw = enemy_yaw;
	ChangeYaw ();
	if (FacingIdeal())
	{
		self.th_missile ();
		self.attack_state = AS_STRAIGHT;
	}
};
```

Both functions are part of the shared monster AI rather than Ogre-specific code. For the Ogre, the calls resolve to `ogre_melee()` and `ogre_nail1()`, respectively.

### Facing the Desired Yaw

The orientation check is implemented by `FacingIdeal()` in `ai.qc`:

```c
float() FacingIdeal =
{
	local	float	delta;

	delta = anglemod(self.angles_y - self.ideal_yaw);
	if (delta > 45 && delta < 315)
		return FALSE;
	return TRUE;
};
```

The ordinary QuakeC function `anglemod()` normalizes the difference between the current yaw and the desired yaw to the interval from zero to less than 360 degrees. `FacingIdeal()` rejects differences strictly between 45 and 315 degrees, accepting both endpoints and values near zero or 360 degrees.

Equivalently, the current yaw must be within 45 degrees of the desired yaw. This is a horizontal orientation test, not a test of line-of-sight visibility, melee reach or the forward cone used by `infront()`.

![Top-down diagram of current and desired yaw with a 45-degree tolerance on either side of the desired direction.](figures/facing-ideal.svg)

*Figure: `FacingIdeal()` accepts current yaw values within 45 degrees of `ideal_yaw`. A normalized difference of 315 degrees is equivalent to a signed difference of minus 45 degrees. The shaded sector represents acceptable orientations, not a spatial detection or damage region.*

As an example, suppose the Ogre selects a missile attack while its current yaw is zero and the enemy yaw is 100 degrees. With the default walking-monster `yaw_speed` of 20, subsequent turning operations produce approximately the following results:

| Time After Selection | Current Yaw | Angular Difference | Result |
|---:|---:|---:|---|
| 0.0 s | 0° | 100° | Attack selected; no turning here |
| 0.1 s | 20° | 80° | Still pending |
| 0.2 s | 40° | 60° | Still pending |
| 0.3 s | 60° | 40° | Invoke `th_missile` |

This is an illustrative trace assuming a stationary enemy, no interruptions, nominal state-function scheduling and rounded angles. The Ogre need not turn through the full 100 degrees before beginning its attack. We examined the implementation and limits of `ChangeYaw()` in *Running and Chasing*.

## Pending and Executing Attacks

The distinction between attack selection and execution can be seen by examining the Ogre's entity fields at several points in an illustrative encounter. Suppose it selects a melee attack in `ogre_run2()`, requires another turning operation, and then chooses its swing behavior sequence.

| After Execution Of | `attack_state` | `frame` | `think` |
|---|---|---|---|
| `ogre_run1()` (ordinary pursuit) | `AS_STRAIGHT` or 0 | `$run1` | `ogre_run2` |
| `ogre_run2()` (selection) | `AS_MELEE` | `$run2` | `ogre_run3` |
| `ogre_run3()` (turning) | `AS_MELEE` | `$run3` | `ogre_run4` |
| `ogre_run4()` (attack begins) | `AS_STRAIGHT` | `$swing1` | `ogre_swing2` |
| `ogre_swing2()` | `AS_STRAIGHT` | `$swing2` | `ogre_swing3` |
| `ogre_swing14()` | `AS_STRAIGHT` | `$swing14` | `ogre_run1` |

Notice that the running animation frames continue to be selected while the Ogre turns, even though the ordinary running movement request is skipped. When `ogre_melee()` invokes the first swing state function, that function selects a new animation frame and replaces the scheduled running continuation. After the callback returns, `ai_run_melee()` resets `attack_state`.

The Ogre is now executing its melee attack with `attack_state` set to `AS_STRAIGHT`. Its attack behavior is maintained by the scheduled state functions, not by repeatedly dispatching on `AS_MELEE`.

### Changes to the Enemy During Turning

Each subsequent execution of `ai_run()` that reaches the attack-state branches recalculates the enemy's visibility, range category and yaw. Nevertheless, `ai_run_melee()` and `ai_run_missile()` use the new enemy yaw without rechecking the original attack selection conditions. The branches handling pending attacks precede `CheckAnyAttack()`.

An enemy that moves beyond melee range while the Ogre turns may therefore still cause the Ogre to begin its chainsaw sequence. Similarly, a missile attack may begin after the enemy moves behind an obstruction. Neither case implies that the attack will inflict damage.

Other paths through `ai_run()`, such as dead-enemy handling or successful cooperative target acquisition, and external interruptions may alter the execution. The selected attack is not guaranteed to begin on the originally anticipated enemy or at a particular time.

> **🔴 EDITORIAL — EXPERIMENT:** In a controlled encounter, move the enemy out of melee range or behind an obstruction after attack selection but before `FacingIdeal()` succeeds. Log `attack_state`, `enemy_range`, `enemy_vis`, `frame` and `think` to confirm the behavior and its visible presentation.

## Choosing a Chainsaw Behavior Sequence

Once the Ogre is sufficiently aligned for a melee attack, its registered callback invokes `ogre_melee()` in `ogre.qc`:

```c
void() ogre_melee =
{
	if (random() > 0.5)
		ogre_smash1 ();
	else
		ogre_swing1 ();
};
```

This function makes a second decision. Rather than choosing between melee and missile attacks, it chooses between two melee behavior sequences: smash and swing. Each is selected with approximately equal probability. Unlike the unused `chance` variable in `OgreCheckAttack()`, the random value is actually tested here.

The decision is followed by an immediate call to the first state function of the chosen sequence. There is no additional entity field storing the choice. The state function establishes the animation frame and scheduled continuation for the chosen sequence.

## Chainsaw Attack Sequences

Both chainsaw behavior sequences contain 14 state functions. They request movement, play a chainsaw sound, make repeated damage attempts and eventually schedule a return to running. The associated animation sequences are named `$swing1` through `$swing14` and `$smash1` through `$smash14`.

The first swing state function in `ogre.qc` requests movement and plays the attack sound:

```c
void() ogre_swing1	=[	$swing1,		ogre_swing2	] {ai_charge(11);
sound (self, CHAN_WEAPON, "ogre/ogsawatk.wav", 1, ATTN_NORM);
};
```

In `ogre_swing5()` through `ogre_swing11()`, the state functions invoke `chainsaw()` and then add a random amount of up to 25 degrees directly to `angles_y`. For example:

```c
void() ogre_swing6	=[	$swing6,		ogre_swing7	] {chainsaw(200);self.angles_y = self.angles_y + random()* 25;};
```

The smash sequence plays the same sound in its first state function, but invokes `chainsaw()` in `ogre_smash6()` through `ogre_smash11()`, one fewer damage attempt than the swing. Several smash state functions explicitly invoke `ai_charge()` before calling `chainsaw()`. The smash sequence does not contain the equivalent direct randomized yaw changes.

The smash sequence also varies its timing. The following two consecutive state functions contain a scheduling adjustment and an unusual call to `ai_charge()`:

```c
void() ogre_smash11	=[	$smash11,		ogre_smash12 ] {ai_charge(2); chainsaw(0);
self.nextthink = self.nextthink + random()*0.2;};	// slight variation
void() ogre_smash12	=[	$smash12,		ogre_smash13 ] {ai_charge();};
```

The body of `ogre_smash11()` adds `random()*0.2` to its already established `nextthink`, increasing the interval before `ogre_smash12()` executes by up to approximately 0.2 seconds. The following state function invokes `ai_charge()` without specifying its distance argument. The source does not establish an explicit requested movement distance for that call.

> **🔴 EDITORIAL — SOURCE:** Inspect the GPL QuakeC compiler and generated instructions for the argument omitted in `ogre_smash12()`. Verify the resulting argument in the virtual machine before assigning a movement distance to this state function. Do not treat the omitted argument as zero.

![Two vertically stacked chainsaw behavior timelines showing the fourteen swing and smash state functions, explicit movement requests, damage attempts, meat spray arguments, yaw changes and the extra smash delay.](figures/chainsaw-timelines.svg)

*Figure: Operations associated with the Ogre's swing and smash behavior sequences. Columns correspond to state functions and their associated animation frames, not engine frames. Values in the `ai_charge()` row show only explicit requests in the state-function body; each `chainsaw()` call can request another 10 units. Damage markers identify attempts, not confirmed hits. The added delay after smash state function 11 is shown symbolically, not to scale.*

With the ordinary 0.1-second interval between state functions and no interruptions, the first swing damage attempt occurs about 0.4 seconds after the attack begins, and the last about 1.0 seconds after it begins. The corresponding times for the smash are 0.5 and 1.0 seconds. Both sequences select the same number of animation frames, but the swing normally returns to running after approximately 1.4 seconds and the smash after approximately 1.4–1.6 seconds. These times describe the scheduling implied by the source, not measurements from the game.

> **🔴 EDITORIAL — EXPERIMENT:** Generate contact sheets of the original Ogre model's swing and smash animation frames, aligned with the state-function timeline. Verify the physical motions in-game and confirm the asset publication permissions before including the contact sheets.

*Figure: Selected animation frames from the Ogre's swing and smash sequences, aligned with their movement requests and damage attempts.*

## Chainsaw Damage Attempts

Both behavior sequences invoke the monster-specific `chainsaw()` function in `ogre.qc`:

```c
void(float side) chainsaw =
{
local vector	delta;
local float 	ldmg;

	if (!self.enemy)
		return;
	if (!CanDamage (self.enemy, self))
		return;

	ai_charge(10);

	delta = self.enemy.origin - self.origin;

	if (vlen(delta) > 100)
		return;

	ldmg = (random() + random() + random()) * 4;
	T_Damage (self.enemy, self, self, ldmg);

	if (side)
	{
		makevectors (self.angles);
		if (side == 1)
			SpawnMeatSpray (self.origin + v_forward*16, crandom() * 100 * v_right);
		else
			SpawnMeatSpray (self.origin + v_forward*16, side * v_right);
	}
};
```

The function first checks for an enemy reference and invokes `CanDamage()` to determine whether damage is spatially possible. If either check fails, it returns without its internal movement request or damage calculation. These checks occur anew on each damage attempt, rather than relying on the original attack selection.

### Movement and Melee Reach

If the initial checks succeed, `chainsaw()` invokes `ai_charge(10)`. As described in *Swinging a Sword*, `ai_charge()` invokes `ai_face()` and requests goal-directed movement through the `movetogoal()` built-in function. The requested movement distance does not necessarily correspond to the actual displacement.

Some state functions already invoke `ai_charge()` explicitly. For example, `ogre_smash8()` in `ogre.qc` performs both operations:

```c
void() ogre_smash8	=[	$smash8,		ogre_smash9	] {ai_charge(10); chainsaw(0);};
```

This requests 10 units of movement directly and, if the checks in `chainsaw()` succeed, a further 10 units. Other state functions rely on `chainsaw()` for their movement request.

After the internal movement request, `chainsaw()` calculates the distance between the Ogre's origin and its enemy's origin. If it exceeds 100 units, the function returns. The Ogre's chainsaw has a different melee reach from the 60-unit reach used by `ai_melee()` and `ai_melee_side()`.

![Two side-view panels contrasting the range-category distance between viewing positions with the chainsaw melee reach between entity origins after movement.](figures/chainsaw-reach.svg)

*Figure: The distance used to select a melee attack differs from the distance used to attempt chainsaw damage. The first is measured between viewing positions and must be less than 120 units. The second is measured between entity origins after an internal movement request and must be no greater than 100 units. Positions and offsets are schematic, and the figure does not represent the collision volume of the animated chainsaw.*

The ordering matters: `CanDamage()` is checked before the internal movement request, while melee reach is checked afterward. There is no collision query using the animated chainsaw blade itself.

### Repeated Damage

Each successful progression through the checks calculates a damage value by summing three calls to `random()` and multiplying by four. The nominal damage argument is between zero and 12, with an expected value of approximately six under the usual uniform-random model. `T_Damage()` receives the enemy as the target and the Ogre as both inflictor and attacker.

The number of damage attempts differs between the two behavior sequences:

| | Swing | Smash |
|---|---:|---:|
| Calls to `chainsaw()` | 7 | 6 |
| Expected total damage argument if every call reaches `T_Damage()` | 42 | 36 |
| Upper bound on the total damage argument | 84 | 72 |

These are nominal values for an uninterrupted sequence, assuming the specified damage calculations occur. They are not predictions of health lost; armor, damage processing, failed reach checks, interruptions and the target's death can change the outcome. See *Taking Damage and Feeling Pain* for the shared damage-processing logic.

The chainsaw is thus implemented as several discrete damage attempts distributed across the behavior sequence. An enemy can be close enough for one attempt and too far away for the next, producing different outcomes without changing the selected animation sequence.

### Meat Spray Effects

The `side` argument controls an optional visual effect after the call to `T_Damage()`. A zero argument produces no meat spray. A value of `1` supplies a randomized velocity component along `v_right`; other nonzero values supply `side * v_right`.

The swing requests these effects in `ogre_swing6()` and `ogre_swing10()` with opposite signs, while the smash requests a randomized effect in `ogre_smash10()`. `SpawnMeatSpray()` in `weapons.qc` creates a temporary non-solid entity for the effect. It does not perform another damage operation, and its invocation does not establish that the enemy actually lost health.

## Returning to Running

The final state functions of the chainsaw sequences in `ogre.qc` establish the same default continuation:

```c
void() ogre_swing14	=[	$swing14,		ogre_run1	] {ai_charge(9);};

void() ogre_smash14	=[	$smash14,		ogre_run1	] {ai_charge(12);};
```

After the final movement request, `ogre_run1()` is scheduled to execute. Its invocation of `ai_run()` resumes ordinary enemy handling and attack selection. The Ogre can select another chainsaw attack, choose a missile attack if its conditions permit, or continue pursuit. The attack-state field was already reset when the previous attack began, so the final melee state functions do not need to clear it.

This is the default continuation pattern. Pain, death or other events may replace a scheduled function before it executes.

## Summary

The Ogre separates attack selection from the initiation of an attack behavior sequence. `OgreCheckAttack()` gives melee attacks priority and uses the attack cooldown and spatial checks to determine missile eligibility. It records the selected attack in `attack_state`. Subsequent executions of `ai_run_melee()` or `ai_run_missile()` turn the Ogre toward its enemy and invoke the appropriate behavior callback when `FacingIdeal()` succeeds. At that point, the scheduled state functions maintain the attack behavior sequence and `attack_state` is reset.

The two chainsaw behavior sequences illustrate how repeated movement requests and damage attempts implement a single attack. The missile branch uses the same shared mechanism to invoke `ogre_nail1()`. We follow that behavior sequence into `OgreFireGrenade()` in *The Ogre: Throwing a Grenade*.
