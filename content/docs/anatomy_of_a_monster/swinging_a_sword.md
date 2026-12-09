---
title: "Swinging a Sword"
weight: 170
---

# Swinging a Sword

Although the player sees a sword being swung, the game code does not simulate contact between the sword and the enemy. The state functions coordinate animation, sound, movement, and damage attempts. Shared monster AI functions perform the spatial tests that determine whether to request damage.

We will examine the attack sequences in `knight.qc`, the shared helpers in `fight.qc`, and the obstruction test in `combat.qc`.

## Two Ways to Swing a Sword

The standing attack begins with `knight_atk1()`, and the running attack begins with `knight_runatk1()`. The selector `knight_attack()` invokes the chosen behavior entry point immediately.

Both attacks attempt movement. The standing attack makes relatively small movement requests toward the movement goal, while the running attack mostly attempts to move past the enemy.

## The Standing Attack Sequence

The standing attack is implemented by ten state functions in `knight.qc`, selecting animation frames `$attackb1` through `$attackb10`.

```c
void()    knight_atk1    =[    $attackb1,        knight_atk2    ]
{
sound (self, CHAN_WEAPON, "knight/sword1.wav", 1, ATTN_NORM);
ai_charge(0);};
void()    knight_atk2    =[    $attackb2,        knight_atk3    ] {ai_charge(7);};
void()    knight_atk3    =[    $attackb3,        knight_atk4    ] {ai_charge(4);};
void()    knight_atk4    =[    $attackb4,        knight_atk5    ] {ai_charge(0);};
void()    knight_atk5    =[    $attackb5,        knight_atk6    ] {ai_charge(3);};
void()    knight_atk6    =[    $attackb6,        knight_atk7    ] {ai_charge(4); ai_melee();};
void()    knight_atk7    =[    $attackb7,        knight_atk8    ] {ai_charge(1); ai_melee();};
void()    knight_atk8    =[    $attackb8,        knight_atk9    ] {ai_charge(3);
ai_melee();};
void()    knight_atk9    =[    $attackb9,        knight_atk10] {ai_charge(1);};
void()    knight_atk10=[    $attackb10,        knight_run1    ] {ai_charge(5);};
```

![The ten animation frames of the Knight's standing attack animation sequence, $attackb1 through $attackb10.](/figures/knight/attackb_sheet.png)

*Figure: The ten animation frames of the Knight's standing attack animation sequence, `$attackb1` through `$attackb10`.*

![Figure: Animated preview of the Knight's standing attack animation sequence.](/figures/knight/attackb.gif)

*Figure: Animated preview of the Knight's standing attack animation sequence.*

The first state function requests playback of `knight/sword1.wav` on `CHAN_WEAPON`, before any damage attempt. All ten state functions invoke `ai_charge()` with a requested movement distance, including zero in the first and fourth. Three consecutive state functions, `knight_atk6()` through `knight_atk8()`, additionally invoke `ai_melee()`.

The sequence thus contains three damage attempts, rather than a single hit associated with the entire sword animation.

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

The next statement invokes `ChangeYaw()` to adjust the current yaw toward the desired yaw. As we saw in [*Running and Chasing*](running_and_chasing.md), a turning operation is limited by the monster's yaw speed. The walking-monster initialization function in `monsters.qc` sets `yaw_speed` to 20 if it has not already been set. `ai_face()` therefore does not necessarily make the Knight face its enemy exactly in a single invocation.

The desired yaw is recalculated on each invocation, allowing the Knight to respond to a moving enemy.

### Approaching the Enemy

The definition of `ai_charge()` immediately follows the facing logic in `fight.qc`.

```c
void(float d) ai_charge =
{
    ai_face ();
    movetogoal (d);        // done in C code...
};
```

The function combines two previously studied operations. It first attempts to turn the monster toward its enemy and then invokes the `movetogoal()` built-in function with the supplied requested movement distance.

There is a subtle distinction between the entities used by these operations. `ai_face()` calculates its desired yaw from `self.enemy`, whereas `movetogoal()` uses the movement goal represented by `self.goalentity`. Ordinarily, `HuntTarget()` has already made the enemy the movement goal. `ai_charge()` does not establish that relationship itself.

`movetogoal()` may decline to attempt movement or perform local directional search. Even `ai_charge(0)` is not a no-op: it still calls both `ai_face()` and `movetogoal()`.

### Moving Before Inflicting Damage

In `knight_atk6()` through `knight_atk8()`, `ai_charge()` executes before `ai_melee()`. The distance test in `ai_melee()` therefore uses the Knight's position after the movement request, which can bring the enemy within or outside melee reach.

## Inflicting Damage With `ai_melee()`

The sword animation does not determine whether the Knight hits its enemy. That responsibility belongs to the shared monster AI function `ai_melee()`, also defined in `fight.qc`.

```c
void() ai_melee =
{
    local vector    delta;
    local float     ldmg;

    if (!self.enemy)
        return;        // removed before stroke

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

```mermaid
flowchart TD
    S1{"Nonzero enemy reference?"} -->|"Yes"| S2{"Origin distance at most 60?"}
    S2 -->|"Yes"| S3["Calculate damage"]
    S3 --> S4["Call T_Damage()"]
    S1 -->|"No"| S5["Return without damage call"]
    S2 -->|"No"| S5
```

*Figure: Control flow within `ai_melee()`. Movement is performed by the calling state function before this helper executes. Arrows represent the order of operations and conditional branches.*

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

![Overhead and side views of the melee reach distance test](/figures/melee-reach.png)

*Figure: The melee distance test shown from above and from the side. The enemy's origin must lie at most 60 units from the Knight's origin. The test is independent of the Knight's facing direction; vertical separation contributes to the measured distance. Bounding boxes are schematic.*

The function does not inspect the Knight's animation frame, the positions of the vertices in its model, the position of its sword, the enemy's bounding box, or the Knight's forward vector. The enemy can pass the distance test while behind the Knight. Conversely, visible parts of the enemy's model might appear to be touched by the sword even when its origin fails the distance test.

The state functions determine when the test is performed. The spatial test determines whether damage may be inflicted. The selected animation frame does not itself participate in that test.

### The Absence of an Obstruction Check

Unlike the earlier attack path test in `CheckAttack()`, `ai_melee()` performs no visibility or obstruction test. If the enemy reference is nonzero and the enemy's origin is within 60 units of the monster's origin, the function proceeds to the damage calculation regardless of the enemy's direction or intervening geometry.

## Calculating Melee Damage

Both Knight attack behaviors use the same damage expression, found in `ai_melee()` and `ai_melee_side()`.

```c
ldmg = (random() + random() + random()) * 3;
```

The expression invokes the `random()` built-in function three times, sums the results, and multiplies the sum by three. For the following mathematical model, approximate the results as independent continuous uniform values between zero and one.

Each random value has an expected value of 0.5. The expected calculated damage is therefore `(0.5 + 0.5 + 0.5) * 3`, or 4.5. The nominal range is 0 to 9.

Adding three random values has a different effect from multiplying one random value by nine. Both expressions have the same nominal range and expected value, but the sum of three values is more likely to fall near the middle of its range. For example, obtaining a value close to nine requires all three values to be close to one.

![Theoretical probability density of calculated melee damage](/figures/damage-distribution.png)

*Figure: The theoretical distribution of the calculated damage from one eligible invocation of a melee helper, compared with a single uniformly distributed random value multiplied by nine. The curves assume independent continuous uniform random values and are not measured engine output.*

## The Running Attack Sequence

The running attack is implemented by eleven state functions in `knight.qc`, selecting animation frames `$runattack1` through `$runattack11`.

```c
void()    knight_runatk1    =[    $runattack1,        knight_runatk2    ]
{
if (random() > 0.5)
    sound (self, CHAN_WEAPON, "knight/sword2.wav", 1, ATTN_NORM);
else
    sound (self, CHAN_WEAPON, "knight/sword1.wav", 1, ATTN_NORM);
ai_charge(20);
};
void()    knight_runatk2    =[    $runattack2,    knight_runatk3    ] {ai_charge_side();};
void()    knight_runatk3    =[    $runattack3,    knight_runatk4    ] {ai_charge_side();};
void()    knight_runatk4    =[    $runattack4,    knight_runatk5    ] {ai_charge_side();};
void()    knight_runatk5    =[    $runattack5,    knight_runatk6    ] {ai_melee_side();};
void()    knight_runatk6    =[    $runattack6,    knight_runatk7    ] {ai_melee_side();};
void()    knight_runatk7    =[    $runattack7,    knight_runatk8    ] {ai_melee_side();};
void()    knight_runatk8    =[    $runattack8,    knight_runatk9    ] {ai_melee_side();};
void()    knight_runatk9    =[    $runattack9,    knight_runatk10    ] {ai_melee_side();};
void()    knight_runatk10    =[    $runattack10,    knight_runatk11    ] {ai_charge_side();};
void()    knight_runatk11    =[    $runattack11,    knight_run1    ] {ai_charge(10);};
```

![Figure: The eleven animation frames of the Knight's running attack animation sequence, $runattack1 through $runattack11.](/figures/knight/runattack_sheet.png)

*Figure: The eleven animation frames of the Knight's running attack animation sequence, `$runattack1` through `$runattack11`.*

![Figure: Animated preview of the Knight's running attack animation sequence.](/figures/knight/runattack.gif)

*Figure: Animated preview of the Knight's running attack animation sequence.*

The first state function randomly selects one of two sword sounds and invokes `ai_charge(20)`. State functions `knight_runatk2()` through `knight_runatk4()` and `knight_runatk10()` invoke `ai_charge_side()` directly. The five state functions `knight_runatk5()` through `knight_runatk9()` invoke `ai_melee_side()`, which also calls `ai_charge_side()` if its initial enemy-reference check succeeds. The final state function invokes `ai_charge(10)`.

Most of the movement in this sequence is requested through `ai_charge_side()`.

## Running Past the Enemy

The shared monster AI function `ai_charge_side()` in `fight.qc` attempts to approach a position offset from the enemy rather than moving directly toward the movement goal.

```c
void() ai_charge_side =
{
    local    vector    dtemp;
    local    float    heading;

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

Subtracting the Knight's origin from `dtemp` gives the displacement toward the offset position. The `vectoyaw()` built-in function converts this displacement into a horizontal direction. In our example, the displacement is `(-30, 80, 0)`, corresponding to an angle of approximately 110.6 degrees measured from positive x toward positive y. The engine's `PF_vectoyaw()` converts the calculated angle to an integer, giving a heading of 110 degrees in this example.

![Top-down vector geometry of the running attack](/figures/running-attack-geometry.png)

*Figure: One invocation of `ai_charge_side()` on level ground, assuming the Knight is already facing the enemy. Subtracting 30 times `v_right` from the enemy's origin yields the offset position `dtemp`. The direction to this position determines the requested 20-unit movement step, independently of the current yaw. Positions and arrows illustrate the calculation, not a recorded trajectory.*

The Knight is facing approximately 90 degrees but requests movement at 110 degrees. The request moves it forward and toward its left. It does not move the Knight directly to the offset position, which in this example is more than 20 units away.

The next invocation of `ai_charge_side()` calculates the desired yaw, right vector, offset position, and movement direction again using the entity positions and orientation at that time. The attack therefore does not follow a fixed path computed at its beginning.

### Separating Facing From Movement

Unlike `movetogoal()`, which attempts goal-directed movement, `walkmove()` accepts an explicit movement direction and requested movement distance. Its engine implementation is `PF_walkmove()` in `pr_cmds.c`.

```c
void PF_walkmove (void)
{
    edict_t        *ent;
    float        yaw, dist;
    vec3_t        move;
    dfunction_t    *oldf;
    int            oldself;

    ent = PROG_TO_EDICT(pr_global_struct->self);
    yaw = G_FLOAT(OFS_PARM0);
    dist = G_FLOAT(OFS_PARM1);

    if ( !( (int)ent->v.flags & (FL_ONGROUND|FL_FLY|FL_SWIM) ) )
    {
        G_FLOAT(OFS_RETURN) = 0;
        return;
    }

    yaw = yaw*M_PI*2 / 360;
    move[0] = cos(yaw)*dist;
    move[1] = sin(yaw)*dist;
    move[2] = 0;

// save program state, because SV_movestep may call other progs
    oldf = pr_xfunction;
    oldself = pr_global_struct->self;

    G_FLOAT(OFS_RETURN) = SV_movestep(ent, move, true);


// restore program state
    pr_xfunction = oldf;
    pr_global_struct->self = oldself;
}
```

The function obtains the entity represented by `self` and reads the two QuakeC arguments, `yaw` and `dist`. It returns zero without attempting movement if none of the flags `FL_ONGROUND`, `FL_FLY`, and `FL_SWIM` is set.

The next four statements convert the supplied yaw from degrees to radians and construct a horizontal displacement. For a heading of `theta` radians and a requested distance of `d`, the displacement is `(d * cos(theta), d * sin(theta), 0)`. The requested displacement has no vertical component; the engine can still adjust the entity's height during the movement step.

The function passes this vector to `SV_movestep()`, and returns its success or failure result to QuakeC. The final argument, `true`, requests relinking after successful movement. The surrounding statements save and restore the current QuakeC function and `self`, because movement may invoke other game code, such as touch callbacks.

Notice that `PF_walkmove()` does not assign the supplied yaw to the entity's current yaw or desired yaw. The heading determines the requested displacement, not the direction in which the monster faces. Other game logic invoked during movement may still change the entity's runtime state.

This separation allows `ai_charge_side()` to turn the Knight toward its enemy while requesting movement toward the offset position. It ignores the return value of `walkmove()`, so a failed movement step does not itself trigger local directional search or cancel the attack. The flyby described by the source comment is an intended movement pattern, not a guaranteed trajectory.

## Inflicting Damage During the Running Attack

The five damage-related state functions of the running attack invoke `ai_melee_side()`, defined in `fight.qc`.

```c
void() ai_melee_side =
{
    local vector    delta;
    local float     ldmg;

    if (!self.enemy)
        return;        // removed before stroke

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

Like `ai_melee()`, the function checks for a nonzero enemy reference. It then differs from the standing attack helper in three respects:

- It invokes `ai_charge_side()` itself, requesting offset movement.
- It tests the distance between entity origins after this internal movement request. Successful movement is not required if the enemy is already within 60 units.
- It invokes `CanDamage()` to perform an additional obstruction check before calculating damage.

If all checks pass, the function uses the same damage expression and calls `T_Damage()` with the same arguments as `ai_melee()`.

```mermaid
flowchart TD
    R1{"Nonzero enemy reference?"} -->|"Yes"| R2["Call ai_charge_side()"]
    R2 --> R3{"Origin distance at most 60?"}
    R3 -->|"Yes"| R4{"CanDamage() returns true?"}
    R4 -->|"Yes"| R5["Calculate damage"]
    R5 --> R6["Call T_Damage()"]
    R1 -->|"No"| R7["Return without damage call"]
    R3 -->|"No"| R7
    R4 -->|"No"| R7
```

*Figure: Control flow within `ai_melee_side()`. Arrows represent the order of operations and conditional branches. The helper requests movement before testing melee reach and obstruction.*

## Checking Whether Damage Can Reach the Enemy

The function `CanDamage()` is defined in `combat.qc`. It is shared game logic used by several forms of attack, including explosions. It takes two entity arguments, `targ` and `inflictor`. For the running attack, `CanDamage (self.enemy, self)` supplies the enemy as the intended recipient and the Knight as the inflictor.

The name can be misleading if interpreted as a complete test of whether an entity can receive damage. `CanDamage()` does not inspect the `takedamage` field. It performs a spatial test to determine whether damage can reach the intended recipient.

The complete function is shown below.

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

The first branch handles entities with `MOVETYPE_PUSH`, such as brush-model doors. It traces toward the midpoint of their absolute bounding box and accepts either a complete trace or one that hits the target entity. This branch is outside the ordinary player or monster case examined here.

### Examining Five Positions

For an ordinary entity, `CanDamage()` first traces from the inflictor's origin to the target's origin. If the trace fraction is one, the function immediately returns true. Otherwise, it tries up to four additional positions, offset by 15 units along both horizontal world axes in the combinations shown in the code.

The offset positions do not depend on the target's orientation or bounding box. All five traces start at the inflictor's origin, and a complete trace to any one of the candidate positions is sufficient.

![Five candidate line traces used by CanDamage](/figures/can-damage-traces.png)

*Figure: An overhead example of the five candidate positions examined by the ordinary-entity branch of `CanDamage()`. The first two traces encounter a wall, while the third reaches its endpoint. The fourth and fifth traces are not executed because the function has already returned true. Entity boxes are schematic.*

### What Can Obstruct a Line Trace?

As explained in [*Finding an Enemy*](finding_an_enemy.md), supplying `TRUE` as the third argument to `traceline()` selects the engine's `MOVE_NOMONSTERS` mode. World geometry and applicable solid BSP entities can obstruct the trace, but ordinary player and monster bounding boxes do not. The fourth argument identifies `self` as the entity to ignore.

The ordinary-entity branch of `CanDamage()` differs from `CheckAttack()`, which supplies `FALSE` and checks whether `trace_ent` identifies the enemy. It also differs from `visible()`, which traces between viewing positions and examines the reported contents flags as well as the trace fraction. Here, the traces start at the inflictor's origin, end at positions near the target's origin, and succeed when `trace_fraction == 1`.

None of these endpoints depends on the selected sword animation frame.

## Understanding the Outcome of an Attack

Damage is evaluated independently at particular points in the behavior sequence. Neither helper records whether the sword swing has already inflicted damage. An enemy may move into or out of melee reach between attempts, and a visible overlap between the sword and the enemy's model may occur when no damage helper executes. Conversely, a damage attempt can reach `T_Damage()` without visible sword contact.

An unsuccessful damage attempt does not ordinarily cancel the remaining attack sequence. Returning from a damage helper does not undo the scheduling performed by the calling state function's state declaration. Unless another operation or event replaces the default continuation, the next state function can attempt movement and damage again.

## Passing Damage to the Shared Game Logic

Both damage helpers pass the calculated damage to `T_Damage()` in `combat.qc` using the same immediate function call.

```c
T_Damage (self.enemy, self, self, ldmg);
```

The arguments identify `self.enemy` as the intended recipient, `self` as both the inflictor and the attacker, and `ldmg` as the calculated damage amount. No separate sword or projectile entity delivers the damage. The next chapter, [*Taking Damage and Feeling Pain*](taking_damage_and_feeling_pain.md), examines what happens when `T_Damage()` processes this request.

## Returning to Running

The final state function of each attack sequence specifies `knight_run1()` as its default continuation.

## Comparing the Two Attacks

The differences between the two attacks are most apparent when their behavior sequences are placed on a common timeline. The running attack requests substantially more movement and provides more opportunities to inflict damage, but it also performs additional obstruction checks.

![Stacked timelines comparing the standing and running attack](/figures/attack-timelines.png)

*Figure: Nominal timelines for the standing and running attacks, using common scales for time and requested movement distance. Diamonds indicate invocations of the damage helpers, not confirmed hits. The running attack's movement requests through `ai_melee_side()` assume that the enemy-reference check succeeds. Dashed vertical lines mark the scheduled return to `knight_run1()`.*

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
| Maximum number of damage attempts | 3 | 5 |
| Origin-distance threshold | <= 60 units | <= 60 units |
| Obstruction check in damage helper | None | `CanDamage()` |
| Nominal calculated damage per eligible invocation | 0–9 | 0–9 |
| Nominal maximum total calculated damage | 27 | 45 |
| Expected total calculated damage (all rolls taken) | 13.5 | 22.5 |
| Final default continuation | `knight_run1()` | `knight_run1()` |

The timing assumes the ordinary 0.1-second scheduling interval and an uninterrupted sequence. Movement distances are requested distances, not actual displacement. The running attack's maximum total includes the movement requests inside all five calls to `ai_melee_side()`.

Both attacks are ordinarily preceded by the attack path test in `CheckAttack()`. During the sequences, only the running attack repeats an obstruction test, and it uses `CanDamage()` rather than `CheckAttack()`.

The maximum and expected total calculated damage values assume that every damage attempt reaches `T_Damage()`, with all damage rolls taken under the mathematical model described earlier. They are neither estimates of average gameplay damage nor bounds on the actual reduction in health. The running attack can make more damage attempts, but its movement and additional obstruction check mean that it need not inflict more damage in a particular encounter.

## Summary

The sword animation does not itself inflict damage. The state functions determine when to select animation frames, request movement, and invoke shared melee helpers. Those helpers evaluate spatial conditions and calculate damage, passing each eligible request immediately to `T_Damage()`.



