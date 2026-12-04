---
title: "Swinging a Sword"
weight: 170
---

# Swinging a Sword

In the previous chapter, we examined how a Knight decides to attack its enemy and how it chooses between two melee attacks. Now we will follow those attacks through to completion.

The Knight has two sword-swinging animation sequences, corresponding to its standing and running attacks. In both cases, the monster continues to respond to the position of its enemy while executing the attack. It turns, attempts movement, plays a sound, and checks whether it can inflict damage. The standing attack makes relatively small movement requests, while the running attack attempts to move past the enemy.

Although the player sees a sword being swung, the game code does not simulate contact between the sword and the enemy. Damage is determined by spatial tests performed at particular points in the behavior sequence. A single attack can invoke the damage-processing logic several times, and the conditions governing those invocations differ between the two attacks.

We will examine the state functions in `knight.qc`, the shared monster AI functions in `fight.qc`, and the spatial test in `combat.qc` used by the running attack. We will finish at the point where the Knight passes damage to the shared game logic. In the next chapter, we will examine what happens to the entity receiving that damage.

## Two Ways to Swing a Sword

Recall that `knight_attack()` in `fight.qc` selects one of two behavior entry points: `knight_atk1()` for the standing attack or `knight_runatk1()` for the running attack. It invokes the selected state function immediately. From this point on, the state functions of the selected behavior sequence determine what the Knight does.

The names *standing attack* and *running attack* describe the two recognizable behaviors rather than imposing restrictions on movement. The standing attack is not stationary, and the running attack is not simply the normal running sequence with an additional sword animation. Both have their own movement and damage logic.

> **🔴 EDITORIAL — SOURCE:** Insert a contact sheet of representative poses from the two attack animation sequences in `progs/knight.mdl`, arranged vertically in two rows (standing above running). Label each pose with its `$frame` name and mark the state functions that invoke the damage helpers. The model is not present in the supplied source archives. Verify the mapping from symbolic frame names to model frames, including the duplicate `attackb1` declaration, and confirm permission to reproduce the assets.

*Figure: Selected animation frames from the Knight's standing and running attacks. The two animation sequences accompany different movement and damage logic.*

## The Standing Attack Sequence

The standing attack is implemented by ten state functions in `knight.qc`. The complete sequence is shown below.

```c
void()	knight_atk1	=[	$attackb1,		knight_atk2	]
{
sound (self, CHAN_WEAPON, "knight/sword1.wav", 1, ATTN_NORM);
ai_charge(0);};
void()	knight_atk2	=[	$attackb2,		knight_atk3	] {ai_charge(7);};
void()	knight_atk3	=[	$attackb3,		knight_atk4	] {ai_charge(4);};
void()	knight_atk4	=[	$attackb4,		knight_atk5	] {ai_charge(0);};
void()	knight_atk5	=[	$attackb5,		knight_atk6	] {ai_charge(3);};
void()	knight_atk6	=[	$attackb6,		knight_atk7	] {ai_charge(4); ai_melee();};
void()	knight_atk7	=[	$attackb7,		knight_atk8	] {ai_charge(1); ai_melee();};
void()	knight_atk8	=[	$attackb8,		knight_atk9	] {ai_charge(3);
ai_melee();};
void()	knight_atk9	=[	$attackb9,		knight_atk10] {ai_charge(1);};
void()	knight_atk10=[	$attackb10,		knight_run1	] {ai_charge(5);};
```

The state functions select animation frames `$attackb1` through `$attackb10`. Each specifies the next state function as its default continuation, except the last, which specifies `knight_run1()`.

The function bodies reveal three kinds of operations. The first state function requests playback of `knight/sword1.wav` on `CHAN_WEAPON`. All ten state functions invoke `ai_charge()` with a requested movement distance. Three consecutive state functions, `knight_atk6()` through `knight_atk8()`, additionally invoke `ai_melee()`.

The sound is requested before any attempt to inflict damage. It is feedback associated with the attack, rather than confirmation that the sword has struck an enemy.

Assume that `knight_atk1()` executes at time zero relative to the start of the attack. With the usual 0.1-second state-function interval, the sequence has the following nominal timing. As in previous chapters, these are scheduled intervals, not measurements of rendered frames or observed execution times. We assume that no event replaces a scheduled continuation.

| Elapsed time (s) | State function | Requested movement distance | Additional action |
| ---: | --- | ---: | --- |
| 0.0 | `knight_atk1()` | 0 | Sword sound |
| 0.1 | `knight_atk2()` | 7 | — |
| 0.2 | `knight_atk3()` | 4 | — |
| 0.3 | `knight_atk4()` | 0 | — |
| 0.4 | `knight_atk5()` | 3 | — |
| 0.5 | `knight_atk6()` | 4 | `ai_melee()` |
| 0.6 | `knight_atk7()` | 1 | `ai_melee()` |
| 0.7 | `knight_atk8()` | 3 | `ai_melee()` |
| 0.8 | `knight_atk9()` | 1 | — |
| 0.9 | `knight_atk10()` | 5 | — |
| 1.0 | `knight_run1()` | — | Running logic resumes |

The ten requested movement distances sum to 28 game-world units. This does not mean that the Knight travels 28 units: the engine can prevent or redirect individual movement steps. Also note that the last attack state function executes at 0.9 seconds, but the return to running is scheduled for 1.0 seconds.

The sequence contains an initial period in which no damage is attempted, three successive opportunities to inflict damage, and two further state functions before returning to running. These intervals arise from the placement of ordinary function calls within state functions, not from a separate attack timer.

## Facing and Approaching the Enemy

Every state function of the standing attack invokes `ai_charge()`. To understand this function, we first need to examine the operation that turns the Knight toward its enemy.

### Facing the Enemy

The shared monster AI function `ai_face()` is defined in `fight.qc`.

```c
void() ai_face =
{
	self.ideal_yaw = vectoyaw(self.enemy.origin - self.origin);
	ChangeYaw ();
};
```

Throughout this investigation, `self` represents the Knight. Subtracting its origin from the enemy's origin produces a displacement vector pointing from the Knight to the enemy. The `vectoyaw()` built-in function converts the horizontal components of that vector into an angle. The resulting value is stored in `self.ideal_yaw`, the desired yaw.

The next statement invokes `ChangeYaw()` to adjust the current yaw toward the desired yaw. As we saw in *Running and Chasing*, a turning operation is limited by the monster's yaw speed. The walking-monster initialization function in `monsters.qc` sets `yaw_speed` to 20 if it has not already been set. `ai_face()` therefore does not necessarily make the Knight face its enemy exactly in a single invocation.

For example, if the Knight has a current yaw of 0 degrees and a desired yaw of 90 degrees, one ordinary turning operation with yaw speed 20 changes the current yaw to approximately 20 degrees, not 90. Subsequent calls can continue to turn the Knight. Since `ai_face()` calculates the desired yaw each time it executes, a moving enemy can cause the desired yaw to change between attack state functions.

### Approaching the Enemy

The definition of `ai_charge()` immediately follows the facing logic in `fight.qc`.

```c
void(float d) ai_charge =
{
	ai_face ();
	movetogoal (d);		// done in C code...
};
```

The function combines two previously studied operations. It first attempts to turn the monster toward its enemy and then invokes the `movetogoal()` built-in function with the supplied requested movement distance.

There is a subtle distinction between the entities used by these operations. `ai_face()` calculates its desired yaw from `self.enemy`, whereas `movetogoal()` uses the movement goal represented by `self.goalentity`. Ordinarily, `HuntTarget()` has already made the enemy the movement goal. `ai_charge()` does not establish that relationship itself.

The engine function `SV_MoveToGoal()` in `WinQuake/sv_move.c` may return without attempting movement, for example when the required movement flags are absent or the movement goal is sufficiently close. It may also perform local directional search if its initial movement attempt fails or the random branch selects that search. A call to `movetogoal()` may therefore have effects on orientation and position beyond those suggested by the name `ai_charge()`.

Even a call to `ai_charge(0)` performs the facing operation and invokes `movetogoal()`. It is not equivalent to omitting the function call. A zero requested horizontal movement distance does not establish that the entire operation has no effect on the entity's runtime state.

### Moving Before Inflicting Damage

In the three standing attack state functions that invoke `ai_melee()`, `ai_charge()` executes first. Consider `knight_atk6()`.

```c
void()	knight_atk6	=[	$attackb6,		knight_atk7	] {ai_charge(4); ai_melee();};
```

The state declaration selects `$attackb6` and establishes `knight_atk7()` as the default continuation. The function body then invokes `ai_charge(4)`, allowing the Knight to turn and attempt movement, and only afterward invokes `ai_melee()`.

```mermaid
flowchart TD
    A["knight_atk6()"] -->|"1. Immediate call"| B["ai_charge(4)"]
    B -->|"First"| C["ai_face()"]
    C --> D["vectoyaw()"]
    C --> E["ChangeYaw()"]
    B -->|"Then"| F["movetogoal(4)"]
    A -->|"2. After ai_charge returns"| G["ai_melee()"]
    A -.->|"Default continuation"| H["knight_atk7()"]
```

*Figure: Immediate function calls made during `knight_atk6()`. The solid directed arrows represent immediate calls; the dashed directed arrow represents its default continuation.*

The order matters because the spatial test in `ai_melee()` uses the monster's current position. If the movement operation changes that position, it is the new position that is used to determine whether the enemy is within reach.

## Inflicting Damage With `ai_melee()`

The sword animation does not determine whether the Knight hits its enemy. That responsibility belongs to the shared monster AI function `ai_melee()`, also defined in `fight.qc`.

```c
void() ai_melee =
{
	local vector	delta;
	local float 	ldmg;

	if (!self.enemy)
		return;		// removed before stroke

	delta = self.enemy.origin - self.origin;

	if (vlen(delta) > 60)
		return;

	ldmg = (random() + random() + random()) * 3;
	T_Damage (self.enemy, self, self, ldmg);
};
```

The function first checks whether the monster has an enemy entity reference other than `world`, which is represented by the zero entity reference. If not, it returns. This is not a test of the enemy's health and does not by itself establish that a nonzero reference identifies a living or damageable enemy.

Next, the function subtracts the Knight's origin from the enemy's origin and stores the resulting displacement vector in `delta`. The `vlen()` built-in function returns the magnitude of that vector. If this distance exceeds 60 units, the function returns without calculating damage.

If the enemy passes the two checks, the function calculates a damage value and calls `T_Damage()`. We will examine the damage calculation shortly.

### Measuring Melee Reach

The distance used by `ai_melee()` is not the distance used to decide whether the Knight should attack. Recall the three thresholds encountered across these chapters.

| Function | Positions compared | Condition |
| --- | --- | --- |
| `range()` | Viewing positions | Distance < 120 for `RANGE_MELEE` |
| `knight_attack()` | Viewing positions | Distance < 80 for the standing attack |
| `ai_melee()` | Entity origins | Distance <= 60 for a damage calculation |

These thresholds answer different questions. The first classifies the enemy's range, the second selects an attack, and the third determines whether the enemy is within melee reach at a particular point in the attack. They need not produce equivalent results, both because the thresholds differ and because the positions used by the calculations differ.

For a concrete example, consider a Knight at origin `(0, 0, 0)` and an enemy at `(45, 0, 0)`. The displacement is `(45, 0, 0)`, with a magnitude of 45 units, so the distance test passes. If the enemy is instead at `(45, 0, 45)`, the displacement has the same horizontal magnitude, but its three-dimensional magnitude is approximately 63.6 units. The distance test fails.

The distance condition describes a sphere of radius 60 centered on the Knight's origin. An overhead cross-section of that sphere is a circle. However, this is not an area-of-effect attack: the function checks only the entity referenced by `self.enemy`, rather than examining all nearby entities.

![Overhead and side views of the melee reach distance test](figures/melee-reach.png)

*Figure: The melee distance test shown from above and from the side. The enemy's origin must lie at most 60 units from the Knight's origin. The test is independent of the Knight's facing direction; vertical separation contributes to the measured distance. Bounding boxes are schematic.*

The function does not inspect the Knight's animation frame, the positions of the vertices in its model, the position of its sword, the enemy's bounding box, or the Knight's forward vector. The enemy can pass the distance test while behind the Knight. Conversely, visible parts of the enemy's model might appear to be touched by the sword even when its origin fails the distance test.

The state functions determine when the test is performed. The spatial test determines whether damage may be inflicted. The selected animation frame does not itself participate in that test.

### The Absence of an Obstruction Check

Another property of `ai_melee()` is what it does not do. There is no line trace, visibility check, or call to `CanDamage()` in the function. This matters because the earlier attack-selection logic in `CheckAttack()` performed an attack path test, but the state functions that invoke `ai_melee()` do not repeat that test.

The positions of entities and intervening obstructions may change after an attack has begun. A door might close between the Knight and its enemy, for example. If their origins remain within 60 units, `ai_melee()` has no separate obstruction check that would prevent the call to `T_Damage()`.

This is a property of the source implementation; it is not evidence that such an encounter occurs frequently in normal play, nor does it establish the developers' intention.

> **🔴 EDITORIAL — EXPERIMENT:** Arrange a thin obstruction that separates the Knight from its enemy after the standing attack has been selected, keeping their origins within 60 units. Log the state function, origin distance, invocation of `T_Damage()`, and resulting health change. Confirm whether the standing attack can inflict damage through the obstruction under controlled conditions.

## Calculating Melee Damage

Both Knight attack behaviors use the same damage expression, found in `ai_melee()` and, as we will see later, `ai_melee_side()`.

```c
ldmg = (random() + random() + random()) * 3;
```

The expression invokes the `random()` built-in function three times, sums the results, and multiplies the sum by three. In the supplied engine source, `PF_random()` in `WinQuake/pr_cmds.c` returns `(rand ()&0x7fff) / ((float)0x7fff)`. Its output lies in the inclusive interval from zero to one and is discrete, though we can use a continuous uniform distribution as a simple mathematical approximation.

Under the assumption of three independent, uniformly distributed values, each has an expected value of 0.5. The expected calculated damage is therefore `(0.5 + 0.5 + 0.5) * 3`, or 4.5. The nominal range is 0 to 9.

Adding three random values has a different effect from multiplying one random value by nine. Both expressions have the same nominal range and expected value, but the sum of three values is more likely to fall near the middle of its range. For example, obtaining a value close to nine requires all three values to be close to one.

![Theoretical probability density of calculated melee damage](figures/damage-distribution.png)

*Figure: The theoretical distribution of the calculated damage from one eligible invocation of a melee helper, compared with a single uniformly distributed random value multiplied by nine. The curves assume independent continuous uniform random values and are not measured engine output.*

The source establishes the calculation, but does not establish why this particular distribution was chosen.

The value is calculated anew whenever `ai_melee()` passes its checks. There is no field recording whether a particular sword swing has already hit the enemy. Consequently, each of the three calls to `ai_melee()` in the standing attack may independently reach `T_Damage()`. If all three do so, their calculated damage amounts sum to at most 27, with an expected sum of 13.5 under the idealized random model when all three rolls are taken independently of their outcomes.

These amounts are calculated damage before processing by `T_Damage()`, not necessarily the reduction in the enemy's health.

## The Running Attack Sequence

The second attack behavior is implemented by eleven state functions in `knight.qc`.

```c
void()	knight_runatk1	=[	$runattack1,		knight_runatk2	]
{
if (random() > 0.5)
	sound (self, CHAN_WEAPON, "knight/sword2.wav", 1, ATTN_NORM);
else
	sound (self, CHAN_WEAPON, "knight/sword1.wav", 1, ATTN_NORM);
ai_charge(20);
};
void()	knight_runatk2	=[	$runattack2,	knight_runatk3	] {ai_charge_side();};
void()	knight_runatk3	=[	$runattack3,	knight_runatk4	] {ai_charge_side();};
void()	knight_runatk4	=[	$runattack4,	knight_runatk5	] {ai_charge_side();};
void()	knight_runatk5	=[	$runattack5,	knight_runatk6	] {ai_melee_side();};
void()	knight_runatk6	=[	$runattack6,	knight_runatk7	] {ai_melee_side();};
void()	knight_runatk7	=[	$runattack7,	knight_runatk8	] {ai_melee_side();};
void()	knight_runatk8	=[	$runattack8,	knight_runatk9	] {ai_melee_side();};
void()	knight_runatk9	=[	$runattack9,	knight_runatk10	] {ai_melee_side();};
void()	knight_runatk10	=[	$runattack10,	knight_runatk11	] {ai_charge_side();};
void()	knight_runatk11	=[	$runattack11,	knight_run1	] {ai_charge(10);};
```

Like the standing attack, this sequence requests a sword sound in its first state function and specifies `knight_run1()` as the default continuation of its last. It differs in the movement helpers it invokes, the number of damage attempts, and the nominal duration of the behavior sequence.

The first state function chooses between `knight/sword1.wav` and `knight/sword2.wav` using a random value. Both sounds are associated with the start of the attack; neither selection is conditional on the outcome of a subsequent damage attempt.

The first state function invokes `ai_charge(20)`. The next three invoke `ai_charge_side()`. Five state functions, `knight_runatk5()` through `knight_runatk9()`, invoke `ai_melee_side()`. As we will see, this function can invoke `ai_charge_side()` internally. The tenth state function invokes `ai_charge_side()` directly, and the last invokes `ai_charge(10)` before the scheduled return to running.

The following table summarizes the sequence, assuming that the enemy reference is present during all five calls to `ai_melee_side()` so that each reaches its internal movement request.

| Elapsed time (s) | State function | Helper invoked | Requested movement distance |
| ---: | --- | --- | ---: |
| 0.0 | `knight_runatk1()` | `ai_charge(20)`; sword sound first | 20 |
| 0.1 | `knight_runatk2()` | `ai_charge_side()` | 20 |
| 0.2 | `knight_runatk3()` | `ai_charge_side()` | 20 |
| 0.3 | `knight_runatk4()` | `ai_charge_side()` | 20 |
| 0.4 | `knight_runatk5()` | `ai_melee_side()` | 20 |
| 0.5 | `knight_runatk6()` | `ai_melee_side()` | 20 |
| 0.6 | `knight_runatk7()` | `ai_melee_side()` | 20 |
| 0.7 | `knight_runatk8()` | `ai_melee_side()` | 20 |
| 0.8 | `knight_runatk9()` | `ai_melee_side()` | 20 |
| 0.9 | `knight_runatk10()` | `ai_charge_side()` | 20 |
| 1.0 | `knight_runatk11()` | `ai_charge(10)` | 10 |
| 1.1 | `knight_run1()` | Running logic resumes | — |

The sequence can request movement distances totaling 210 units, compared with 28 units for the standing attack. The nominal time until returning to the running logic is 1.1 seconds, only 0.1 seconds longer than the standing attack.

Placing both sequences on a common timeline makes their differences particularly apparent.

![Stacked timelines comparing the standing and running attack](figures/attack-timelines.png)

*Figure: Nominal timelines for the standing and running attacks, using common scales for time and requested movement distance. Diamonds indicate invocations of the damage helpers, not confirmed hits. The running attack's movement requests through `ai_melee_side()` assume that the enemy-reference check succeeds. Dashed vertical lines mark the scheduled return to `knight_run1()`.*

The larger movement requests alone do not explain the running attack. Most of its movement is performed by a helper we have not yet examined.

## Running Past the Enemy

The shared monster AI function `ai_charge_side()` in `fight.qc` attempts to approach a position offset from the enemy rather than moving directly toward the movement goal.

```c
void() ai_charge_side =
{
	local	vector	dtemp;
	local	float	heading;

// aim to the left of the enemy for a flyby

	self.ideal_yaw = vectoyaw(self.enemy.origin - self.origin);
	ChangeYaw ();

	makevectors (self.angles);
	dtemp = self.enemy.origin - 30*v_right;
	heading = vectoyaw(dtemp - self.origin);

	walkmove(heading, 20);
};
```

The first two statements following the local variable declarations reproduce the operations performed by `ai_face()`. The function calculates a desired yaw from the displacement to the enemy and invokes `ChangeYaw()`. It does not invoke `ai_face()` itself.

The next statements calculate a position to one side of the enemy and a movement direction toward that position. Finally, the function calls `walkmove()` with the calculated direction and a requested movement distance of 20 units.

### Calculating a Position Beside the Enemy

The position calculation consists of two statements.

```c
makevectors (self.angles);
dtemp = self.enemy.origin - 30*v_right;
```

We encountered `makevectors()` when studying the forward vector in `infront()`. The built-in function calculates three orientation vectors from the supplied angles and stores them in the shared global variables `v_forward`, `v_right`, and `v_up`. Here, the code uses the right vector, `v_right`, which points in the rightward direction associated with the Knight's current orientation.

Multiplying `v_right` by 30 produces a vector of length 30 pointing to the Knight's right. Subtracting this vector from the enemy's origin instead produces a position displaced to the Knight's left. The result is stored in the local vector `dtemp`.

Notice that `makevectors()` receives `self.angles`, not `self.enemy.angles` or `self.ideal_yaw`. The offset is relative to the Knight's current orientation after the call to `ChangeYaw()`. If the Knight has not yet finished turning toward its enemy, the offset direction may differ from the direction perpendicular to the line between their origins.

Consider a simplified overhead example on level ground, with the Knight at `(0, 0, 0)` facing in the positive y direction and the enemy at `(0, 80, 0)`. The Knight's yaw is 90 degrees, and its right vector is approximately `(1, 0, 0)`. The position calculation is therefore approximately `(0, 80, 0) - 30 * (1, 0, 0)`, which yields `(-30, 80, 0)`.

This position is not stored as a new entity or assigned to the monster's movement goal. It is an intermediate value used during this invocation of `ai_charge_side()`.

### Calculating the Movement Direction

The next two statements turn that position into a movement request.

```c
heading = vectoyaw(dtemp - self.origin);

walkmove(heading, 20);
```

Subtracting the Knight's origin from `dtemp` gives the displacement toward the offset position. The `vectoyaw()` built-in function converts this displacement into a horizontal direction. In our example, the displacement is `(-30, 80, 0)`, corresponding to an angle of approximately 110.6 degrees measured from positive x toward positive y. The supplied engine's `PF_vectoyaw()` converts the calculated angle to an integer, giving a heading of 110 degrees in this example.

![Top-down vector geometry of the running attack](figures/running-attack-geometry.png)

*Figure: One invocation of `ai_charge_side()` on level ground, assuming the Knight is already facing the enemy. Subtracting 30 times `v_right` from the enemy's origin yields the offset position `dtemp`. The direction to this position determines the requested 20-unit movement step, independently of the current yaw. Positions and arrows illustrate the calculation, not a recorded trajectory.*

The Knight is facing approximately 90 degrees but requests movement at 110 degrees. The request moves it forward and toward its left. It does not move the Knight directly to the offset position, which in this example is more than 20 units away.

The next invocation of `ai_charge_side()` calculates the desired yaw, right vector, offset position, and movement direction again using the entity positions and orientation at that time. The attack therefore does not follow a fixed path computed at its beginning.

### Separating Facing From Movement

The distinction between `movetogoal()` and `walkmove()` is important here. The former attempts goal-directed movement using the monster's movement goal and desired yaw. The latter accepts an explicit movement direction and distance.

The engine function `PF_walkmove()` in `WinQuake/pr_cmds.c` checks the monster's movement flags and then calculates a horizontal displacement from the supplied yaw and distance. It invokes `SV_movestep()` to attempt that displacement. It returns a value indicating whether the movement step succeeded, but does not assign the supplied yaw to the entity's current yaw. Other game logic invoked as a consequence of movement may still change the entity's runtime state.

This allows `ai_charge_side()` to turn the Knight toward the enemy while attempting movement toward a different position. The source comment describes the operation as aiming to the left of the enemy for a flyby. That describes the purpose suggested by the comment, not a guarantee of the resulting trajectory.

The return value of `walkmove()` is ignored by `ai_charge_side()`. The helper does not perform local directional search or cancel the attack if a movement step fails. Instead, the next scheduled state function ordinarily continues the behavior sequence. A nearby wall or the enemy's own bounding box can therefore affect the movement without directly stopping the sequence.

> **🔴 EDITORIAL — EXPERIMENT:** Record the Knight's origin, enemy origin, current yaw, desired yaw, `v_right`, `dtemp`, `heading`, and the actual displacement for every invocation of `ai_charge_side()`. Compare a stationary enemy on level ground with a moving enemy and an encounter beside a wall. Establish when the intended flyby occurs and when movement is obstructed or takes a different path.

## Inflicting Damage During the Running Attack

The five damage-related state functions of the running attack invoke `ai_melee_side()` instead of `ai_melee()`. Its implementation in `fight.qc` combines the offset movement operation with the damage calculation.

```c
void() ai_melee_side =
{
	local vector	delta;
	local float 	ldmg;

	if (!self.enemy)
		return;		// removed before stroke

	ai_charge_side();

	delta = self.enemy.origin - self.origin;

	if (vlen(delta) > 60)
		return;
	if (!CanDamage (self.enemy, self))
		return;
	ldmg = (random() + random() + random()) * 3;
	T_Damage (self.enemy, self, self, ldmg);
};
```

As in `ai_melee()`, the first check returns if there is no enemy reference other than `world`. Unlike `ai_melee()`, the function then invokes a movement helper itself: `ai_charge_side()`. This means the running attack's five calls to the damage helper also make movement requests when that initial check succeeds.

After the movement helper returns, the function calculates the displacement between the entity origins and checks its magnitude. The distance threshold is again 60 units. Successful movement is not a requirement: if the movement step fails but the origins are already sufficiently close, the function proceeds.

The next statement is the important difference between the two damage helpers. `ai_melee_side()` calls `CanDamage()` with the enemy as the intended recipient and the Knight as the inflictor. If this function returns false, `ai_melee_side()` returns without calculating damage.

If the check succeeds, the function performs the same random damage calculation and the same call to `T_Damage()` as `ai_melee()`.

```mermaid
flowchart TD
    subgraph S["Standing attack: ai_melee()"]
        S1{"Nonzero enemy reference?"} -->|"Yes"| S2{"Origin distance at most 60?"}
        S2 -->|"Yes"| S3["Calculate damage"]
        S3 --> S4["Call T_Damage()"]
        S1 -->|"No"| S5["Return without damage call"]
        S2 -->|"No"| S5
    end
```

```mermaid
flowchart TD
    subgraph R["Running attack: ai_melee_side()"]
        R1{"Nonzero enemy reference?"} -->|"Yes"| R2["Call ai_charge_side()"]
        R2 --> R3{"Origin distance at most 60?"}
        R3 -->|"Yes"| R4{"CanDamage() returns true?"}
        R4 -->|"Yes"| R5["Calculate damage"]
        R5 --> R6["Call T_Damage()"]
        R1 -->|"No"| R7["Return without damage call"]
        R3 -->|"No"| R7
        R4 -->|"No"| R7
    end
```

*Figure: Control flow within the standing and running attack damage helpers, shown one above the other. Solid arrows represent the order of operations or conditional branches, rather than scheduled continuations. Movement for the standing attack occurs in its calling state function before `ai_melee()` executes.*

## Checking Whether Damage Can Reach the Enemy

The function `CanDamage()` is defined in `combat.qc`. It is shared game logic used by several forms of attack, including explosions. Here we will restrict our examination to the part of the function relevant to the Knight attacking an ordinary player or monster.

It takes two entity arguments, `targ` and `inflictor`. For the running attack, the call `CanDamage (self.enemy, self)` supplies the enemy as `targ` and the Knight as `inflictor`.

The name can be misleading if interpreted as a complete test of whether an entity can receive damage. `CanDamage()` does not inspect the `takedamage` field. Its task is a spatial test: determine whether there is a suitable unobstructed line from the inflictor toward the intended recipient.

### Examining Five Positions

After a special branch for entities with `MOVETYPE_PUSH`, `CanDamage()` performs the following operations. The excerpt below contains the ordinary-entity branch; we will investigate the other branch if needed in a later chapter.

```c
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
```

The first call to `traceline()` requests a line trace from the Knight's origin to the enemy's origin. If its trace fraction is one, the function returns true immediately.

If the first trace is obstructed, the function tries a different position. It adds the vector `(15, 15, 0)` to the enemy's origin, producing a position offset 15 units along both the x and y axes. If this trace is also obstructed, the function tries the remaining three combinations of positive and negative offsets.

| Trace order | Position relative to enemy origin |
| ---: | --- |
| 1 | `(0, 0, 0)` |
| 2 | `(15, 15, 0)` |
| 3 | `(-15, -15, 0)` |
| 4 | `(-15, 15, 0)` |
| 5 | `(15, -15, 0)` |

The four offset positions are fixed relative to the world axes. They are not calculated from the enemy's orientation or bounding box. The same Knight origin is used as the starting position for all five traces. A successful trace to any one of these positions is sufficient; the function returns false only if all five traces fail the trace-fraction test.

![Five candidate line traces used by CanDamage](figures/can-damage-traces.png)

*Figure: An overhead example of the five candidate positions examined by the ordinary-entity branch of `CanDamage()`. The first two traces encounter a wall, while the third reaches its endpoint. The fourth and fifth traces are not executed because the function has already returned true. Entity boxes are schematic.*

### What Can Obstruct a Line Trace?

Recall the declaration of `traceline()` in `defs.qc`. Its third argument, `nomonsters`, influences the entities considered by the engine when performing the line trace. Here, every call supplies `TRUE`, and the fourth argument supplies `self` as the entity to ignore.

In the supplied engine, `PF_traceline()` in `WinQuake/pr_cmds.c` passes the third argument to `SV_Move()` as the movement query type. The value 1 corresponds to `MOVE_NOMONSTERS`, defined in `WinQuake/world.h`. In `SV_ClipToLinks()` in `WinQuake/world.c`, this mode skips entities whose solidity is not `SOLID_BSP`. The traces still consider world geometry and applicable solid BSP entities, such as solid brush-model doors. Ordinary player and monster bounding boxes are not considered obstructions by this mode.

The test is therefore different from the attack path test performed in `CheckAttack()`, which supplies `FALSE` to `traceline()` and requires `trace_ent` to identify the enemy. The ordinary-entity branch of `CanDamage()` instead checks only whether the trace fraction is one. It is also different from the line-of-sight visibility test in `visible()`, which uses viewing positions and examines the reported contents flags.

This is not a simulation of the sword's movement through space. Each trace starts at the Knight's origin, and its endpoint is one of the prescribed positions near the enemy's origin. None of those positions depends on the animation frame.

### Comparing the Obstruction Checks

The standing and running attacks are both ordinarily preceded by the attack path test in `CheckAttack()`. During the attack itself, however, `ai_melee()` does not test for an obstruction, whereas `ai_melee_side()` performs the additional spatial test through `CanDamage()`.

This difference can affect the outcome of attacks in the presence of intervening geometry. The source does not establish why the two helpers were implemented differently, so we should not assume that one is a deliberate correction of the other.

> **🔴 EDITORIAL — EXPERIMENT:** Repeat the standing attack obstruction experiment with the running attack, keeping the enemy within 60 units when `ai_melee_side()` executes. Log the trace fractions from `CanDamage()`. Compare a solid wall, a partially obstructing corner, and an ordinary monster between the Knight and its enemy. Distinguish obstruction of movement from obstruction of damage.

## Understanding the Outcome of an Attack

We can now bring together the animation, movement, and damage logic of the two attacks.

### One Attack, Multiple Damage Attempts

The standing attack invokes `ai_melee()` on three successive occasions, nominally 0.5, 0.6, and 0.7 seconds after its start. The running attack invokes `ai_melee_side()` on five successive occasions, nominally 0.4 through 0.8 seconds after its start.

Each invocation represents a separate opportunity to inflict damage. Neither helper records that the current attack has already succeeded. The enemy's position is evaluated anew, and the damage amount is recalculated whenever all the applicable checks pass.

| Property | Standing attack | Running attack |
| --- | ---: | ---: |
| Maximum damage-helper invocations | 3 | 5 |
| Nominal maximum calculated damage per invocation | 9 | 9 |
| Nominal maximum total calculated damage | 27 | 45 |
| Expected total with all rolls taken under the idealized random model | 13.5 | 22.5 |

These totals assume that the attack is uninterrupted, each damage attempt reaches `T_Damage()`, and each random roll can take its nominal range. For the expected values, assume the rolls are taken independently of the outcomes. They are not average gameplay damage or bounds on actual health changes after damage processing.

Although the running attack has more opportunities to inflict damage, it need not inflict more damage in an encounter. Movement can carry the Knight into or out of melee reach, and the extra obstruction check can prevent a damage call. The enemy can move between successive state functions. An attack may therefore produce no damage calls, one damage call, or several.

### When an Apparent Hit Misses

From the player's perspective, a sword may appear to pass through the enemy's model without inflicting damage. The underlying explanation need not involve an inaccurate sword collision test, because no such test is performed.

An enemy might be outside the origin-distance threshold when the helper executes, even if visible parts of the models overlap. The enemy might also pass through melee reach at a point in time when no damage helper executes. In the running attack, an intervening obstruction can cause `CanDamage()` to fail. Even if `T_Damage()` is called, the shared damage-processing logic may prevent a reduction in health.

Conversely, an enemy may receive damage even though the sword is not visibly touching it. The distance condition does not examine the direction of the swing or the Knight's current yaw. The animation and spatial tests are coordinated by the state functions, but they are not geometrically coupled to one another.

> **🔴 EDITORIAL — EXPERIMENT:** Capture the attack animation while logging each damage-helper invocation, origin distance, obstruction-check result where applicable, and health change. Examine the exact model pose selected at each damage attempt and compare the recorded execution with the nominal timelines. Do not infer the moment of visible sword contact from the names of the state functions.

### Continuing After a Miss

Both damage helpers may return without invoking `T_Damage()`. Neither return cancels the attack. A state function establishes its default continuation before executing its body; an early return from an ordinary function called by that body does not undo the scheduling already performed.

For example, suppose that the enemy is outside melee reach when `knight_atk6()` invokes `ai_melee()`. The helper returns, but `knight_atk7()` remains the default continuation unless some other operation or event replaces it. At that next state function, the Knight can attempt movement and damage again.

Similarly, there is no explicit logic in these sequences to finish the attack early after a successful damage call or to switch to a different attack after a missed attempt. The behavior ordinarily progresses through its state functions regardless of those outcomes. This is another example of how the execution model coordinates animation and game logic without requiring a separate attack-state dispatcher.

## Passing Damage to the Shared Game Logic

The final statement in both damage helpers is the same.

```c
T_Damage (self.enemy, self, self, ldmg);
```

The function is defined in `combat.qc` with the following signature (only the signature is shown).

```c
void(entity targ, entity inflictor, entity attacker, float damage) T_Damage=
```

The four arguments identify the entities involved and the calculated damage amount.

| Parameter | Argument | Meaning in this attack |
| --- | --- | --- |
| `targ` | `self.enemy` | Intended recipient of damage |
| `inflictor` | `self` | Entity directly delivering the damage |
| `attacker` | `self` | Entity responsible for the attack |
| `damage` | `ldmg` | Calculated damage amount |

The inflictor and attacker are the same entity for a Knight's melee attack. No separate projectile or sword entity is created to deliver damage. In later chapters, we will see attacks in which the inflictor and attacker are different entities.

`T_Damage()` is invoked immediately as part of the execution of the damage helper. Damage processing is not deferred until the end of the attack animation. Each eligible invocation enters that processing logic at its own point in game time.

```mermaid
flowchart TD
    A["knight_atk6()"] --> B["ai_melee()"]
    C["knight_runatk5()"] --> D["ai_melee_side()"]
    B -->|"If checks pass"| E["T_Damage(self.enemy, self, self, ldmg)"]
    D -->|"If checks pass"| E
    A -.-> F["knight_atk7()"]
    C -.-> G["knight_runatk6()"]
```

*Figure: Two alternative immediate call paths into shared damage processing, alongside the respective default continuations of the calling state functions. Other calls within the state functions are omitted. Solid arrows denote immediate calls; dashed arrows denote scheduled default continuations.*

The first operation in `T_Damage()` checks `targ.takedamage` and can return immediately. Beyond this boundary lie the rules governing damage, health, pain, and death. We will examine those rules from the perspective of the recipient in the next two chapters.

## Returning to Running

Both attack sequences end by scheduling `knight_run1()`.

```c
void()	knight_atk10=[	$attackb10,		knight_run1	] {ai_charge(5);};
void()	knight_runatk11	=[	$runattack11,	knight_run1	] {ai_charge(10);};
```

These state functions make final movement requests and establish the same default continuation. Neither calls `knight_run1()` immediately. Neither uses the registered `th_run` behavior callback for this transition. Instead, the state declarations directly specify the state function that the engine should invoke subsequently.

```mermaid
flowchart TD
    A["knight_atk1()"] -.-> B["knight_atk2() through knight_atk9()"]
    B -.-> C["knight_atk10()"]
    C -.-> D["knight_run1()"]
    D -->|"Immediate call"| E["ai_run(16)"]
```

```mermaid
flowchart TD
    A["knight_runatk1()"] -.-> B["knight_runatk2() through knight_runatk10()"]
    B -.-> C["knight_runatk11()"]
    C -.-> D["knight_run1()"]
    D -->|"Immediate call"| E["ai_run(16)"]
```

*Figure: Default continuations of the two attack behavior sequences, shown separately. Intermediate state functions are condensed; possible interruptions and other calls are omitted. Dashed arrows represent scheduled continuations and solid arrows represent immediate function calls.*

Once `knight_run1()` executes, it selects its running animation frame and establishes its own default continuation. It also performs its usual sound-selection logic and calls `ai_run(16)`. The shared running logic again evaluates the current enemy and determines whether to move or attack. A new attack can begin immediately during this invocation of `ai_run()`; the Knight does not have to complete the entire running sequence first.

Neither damage helper explicitly checks the enemy's health, and the attack state functions do not invoke `ai_run()` while executing their sequences. In the absence of another operation or event that changes the continuation, the Knight can therefore continue attacking after its enemy dies, with the ordinary enemy-health check occurring when the running logic resumes.

Of course, neither attack's default continuations are guaranteed to execute. If the Knight itself receives damage, for example, its pain or death logic may replace the currently scheduled continuation. These interruptions are the subject of the following chapters.

## Comparing the Two Attacks

The following table brings together the principal properties of the Knight's attacks established in this chapter.

| Property | Standing attack | Running attack |
| --- | --- | --- |
| Behavior entry point | `knight_atk1()` | `knight_runatk1()` |
| State functions | 10 | 11 |
| Nominal duration until running | 1.0 s | 1.1 s |
| Opening sword sound | `sword1.wav` | Randomly selects `sword1.wav` or `sword2.wav` |
| Movement helpers | `ai_charge()` | `ai_charge()`, `ai_charge_side()` |
| Sum of requested distances | 28 units | Up to 210 units |
| Damage helper | `ai_melee()` | `ai_melee_side()` |
| Movement inside damage helper | No | Yes, if enemy reference is nonzero |
| Nominal damage-helper invocation times | 0.5–0.7 s | 0.4–0.8 s |
| Maximum number of damage calls | 3 | 5 |
| Origin-distance threshold | <= 60 units | <= 60 units |
| Obstruction check in damage helper | None | `CanDamage()` |
| Nominal calculated damage per eligible invocation | 0–9 | 0–9 |
| Final default continuation | `knight_run1()` | `knight_run1()` |

The timing assumes the ordinary 0.1-second scheduling interval and an uninterrupted sequence. Movement distances are requested distances rather than actual displacement, and calculated damage is not necessarily health loss.

## Summary

The Knight implements its two sword attacks through behavior sequences consisting of ten and eleven state functions respectively. Each state function coordinates an animation frame with ordinary function calls and a default continuation. Sound, movement, and damage attempts occur at particular points in the sequence.

The standing attack uses `ai_charge()` to turn toward the enemy and request goal-directed movement. It invokes `ai_melee()` three times. The running attack mostly uses `ai_charge_side()` to attempt movement toward a position offset to the left of the enemy relative to the Knight's current orientation. It invokes `ai_melee_side()` five times; this helper also attempts movement and performs an additional obstruction check through `CanDamage()`.

Both damage helpers measure the three-dimensional distance between entity origins and require that it be no greater than 60 game-world units. Each eligible invocation calculates damage from three random values and immediately passes that damage to `T_Damage()`. There is no physical simulation of sword contact and no restriction preventing several damage calls during the same attack.

The visible act of swinging a sword therefore arises from the coordination of animation, movement, and damage logic, not from the animation itself inflicting damage. Both attack behavior sequences ordinarily end by scheduling the first running state function, where the shared running logic again determines what the Knight should do.

We have now followed the Knight from selecting an attack to attempting to inflict damage on its enemy. In the next chapter, we will reverse the perspective and examine what happens when the Knight is the entity receiving damage.


