---
title: "The Ogre: Choosing Between Attacks"
weight: 30
---

# The Ogre: Choosing Between Attacks

The Ogre attacks nearby enemies with a chainsaw and more distant enemies with grenades. During pursuit, it can stop advancing, turn toward its enemy and then begin either attack. How does it choose which attack to perform, and how does it retain that decision while turning?

We examine `OgreCheckAttack()` in `fight.qc`, the `attack_state` entity field and the shared monster AI functions `ai_run_melee()`, `ai_run_missile()` and `FacingIdeal()`. We focus on how an attack decision is retained across subsequent executions of `ai_run()` until the appropriate behavior callback is invoked. The Ogre's two chainsaw behavior sequences illustrate the execution of a selected attack.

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

The Ogre's running state functions invoke `ai_run()`, which considers the current enemy and determines whether to attack or continue pursuit. We examined this shared function in [*Running and Chasing*](../anatomy_of_a_monster/running_and_chasing.md).

When no melee or missile attack is pending, `ai_run()` can invoke `CheckAnyAttack()`. In `ai.qc`, this function first checks the shared global `enemy_vis` and then dispatches to a monster-specific attack selector according to the monster's classname. For `monster_ogre`, it invokes `OgreCheckAttack()` in `fight.qc`.

The complete attack selector is as follows:

```c
float() OgreCheckAttack =
{
    local vector spot1, spot2;
    local entity targ;
    local float  chance;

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
        return FALSE;            // sight line crossed contents

    if (trace_ent != targ)
    {
        return FALSE;    // don't have a clear shot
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

The first branch considers a melee attack. The shared global `enemy_range`, calculated by `ai_run()`, must contain `RANGE_MELEE`. As described in [*Finding an Enemy*](../anatomy_of_a_monster/finding_an_enemy.md), this range category corresponds to a distance of less than 120 game-world units between the entities' viewing positions.

The function also requires `CanDamage(self.enemy, self)` in `combat.qc` to succeed, establishing that damage is spatially possible. We examine the function more fully in [*The Ogre: Throwing a Grenade*](the_ogre_throwing_a_grenade.md).

If both conditions hold, `OgreCheckAttack()` assigns `AS_MELEE` to `attack_state` and returns `TRUE`. It does not invoke `th_melee`. The selected attack has been recorded, but its behavior sequence has not begun.

Melee selection takes priority over missile selection. In particular, the melee branch precedes the check of `attack_finished`, so the missile attack cooldown does not prevent the Ogre from selecting a chainsaw attack. If the melee checks fail, the function continues to consider a missile attack.

### Missile Attack Selection

The missile branch requires the attack cooldown to have expired and the enemy to be visible. It then performs a line trace between the entities' viewing positions, this time without ignoring other solid entities. The trace must encounter the enemy itself and must not report crossing both open space and water.

These are attack path checks, distinct from the line-of-sight visibility and `CanDamage()` tests. A visible enemy may have an intervening entity obstructing the attack path. The line trace is not a prediction of the grenade's curved trajectory.

After another cooldown check, `OgreCheckAttack()` rejects `RANGE_FAR`, corresponding to distances of 1,000 units or greater between viewing positions. The remaining range categories are accepted if the preceding conditions succeed.

Unlike `SoldierCheckAttack()`, examined in [*The Grunt: Shooting at the Player*](the_grunt_shooting_at_the_player.md), `OgreCheckAttack()` assigns values to `chance` but never reads the variable. No random attack-selection test occurs. Once all the preceding checks succeed, the Ogre assigns `AS_MISSILE` to `attack_state`, establishes the cooldown and returns `TRUE` without invoking `th_missile`. The random value in `SUB_AttackFinished (1 + 2*random())` controls the cooldown duration, not whether the attack is selected.

```mermaid
flowchart LR
    accTitle: Ogre attack selection
    accDescr: Two-column flowchart connected by matching numbered continuation markers. Melee has priority; missile selection requires cooldown, visibility, clear attack path and non-far range.

    subgraph P["Visibility and Melee Selection"]
        direction TB

        A["CheckAnyAttack():<br/>enemy visible?"]
        B["OgreCheckAttack()"]
        C{"Melee range and<br/>CanDamage()?"}
        M["attack_state = AS_MELEE<br/>Return TRUE"]
        N1["No attack selected"]
        X(("1"))

        A -->|No| N1
        A -->|Yes| B
        B --> C
        C -->|Yes| M
        C -->|No| X
    end

    subgraph Q["Missile Attack Selection"]
        direction TB

        Y(("1"))
        D{"Cooldown expired?"}
        E{"Clear attack path?"}
        F{"RANGE_FAR?"}
        G["attack_state = AS_MISSILE<br/>Set cooldown; return TRUE"]
        N2["No attack selected"]

        Y --> D
        D -->|No| N2
        D -->|Yes| E
        E -->|No| N2
        E -->|Yes| F
        F -->|Yes| N2
        F -->|No| G
    end

    P ~~~ Q

    classDef default fill:#edf4f8,stroke:#285b77,color:#20313d,stroke-width:1.3px;
    classDef decision fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef terminal fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef connector fill:#ffffff,stroke:#285b77,color:#20313d,stroke-width:1.5px;

    style P fill:none,stroke:#a5b4bf
    style Q fill:none,stroke:#a5b4bf

    linkStyle default stroke:#4c606e,stroke-width:1.5px;
    linkStyle 12 stroke:transparent,fill:none;

    class C,D,E,F decision;
    class M,G,N1,N2 terminal;
    class X,Y connector;
```

*Figure: The Ogre's attack selection decision flow, read from the left column to the right column using the matching numbered connectors. The left column establishes visibility and evaluates melee attack eligibility; the right column evaluates missile attack eligibility when melee is not selected. Solid arrows represent decision flow rather than scheduled continuations. Repeated visibility and cooldown checks are omitted. Both rejection nodes represent the same outcome. Neither successful outcome begins an attack behavior sequence.*

### The Missile Attack Cooldown

The Ogre establishes a normal missile attack cooldown of one to three seconds when selecting the attack, using `SUB_AttackFinished (1 + 2*random())`. As with the Grunt, this cooldown is not assigned on Nightmare. The earlier melee branch is unaffected.

## Retaining the Selected Attack

### The Attack State Field

The declarations in `defs.qc` introduce four named values associated with the `attack_state` entity field:

```c
.float attack_state;

float  AS_STRAIGHT = 1;
float  AS_SLIDING  = 2;
float  AS_MELEE    = 3;
float  AS_MISSILE  = 4;
```

`attack_state` belongs to the individual monster, unlike shared globals such as `enemy_range` and `enemy_yaw`. This allows an attack decision to survive beyond the current execution of `ai_run()`.

| Value | Use in shared monster AI |
|---|---|
| `AS_STRAIGHT` | No pending melee or missile attack; no sliding movement |
| `AS_SLIDING` | Requests sideways movement; examined in [*The Scrag: Flying and Strafing*](the_scrag_flying_and_strafing.md) |
| `AS_MELEE` | A selected melee attack awaiting initiation |
| `AS_MISSILE` | A selected missile attack awaiting initiation |

The Ogre does not explicitly initialize `attack_state` to `AS_STRAIGHT`. The engine source clears the QuakeC field storage of newly allocated entities in `ED_ClearEdict()` in `pr_edict.c`. An Ogre with an otherwise unassigned attack state therefore initially has zero in this field. Zero also permits the ordinary attack-selection and movement path through `ai_run()`.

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
    return;                    // beginning an attack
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
    local float delta;

    delta = anglemod(self.angles_y - self.ideal_yaw);
    if (delta > 45 && delta < 315)
        return FALSE;
    return TRUE;
};
```

The ordinary QuakeC function `anglemod()` normalizes the difference between the current yaw and the desired yaw to the interval from zero to less than 360 degrees. `FacingIdeal()` rejects differences strictly between 45 and 315 degrees, accepting both endpoints and values near zero or 360 degrees.

Equivalently, the current yaw must be within 45 degrees of the desired yaw. This is a horizontal orientation test, not a test of line-of-sight visibility, melee reach or the forward cone used by `infront()`.

![Top-down diagram of current and desired yaw with a 45-degree tolerance on either side of the desired direction.](/figures/facing-ideal.svg)

*Figure: `FacingIdeal()` accepts current yaw values within 45 degrees of `ideal_yaw`. A normalized difference of 315 degrees is equivalent to a signed difference of minus 45 degrees. The shaded sector represents acceptable orientations, not a spatial detection or damage region.*

As an example, suppose the Ogre selects a missile attack while its current yaw is zero and the enemy yaw is 100 degrees. With the default walking-monster `yaw_speed` of 20, subsequent turning operations produce approximately the following results:

| Time After Selection | Current Yaw | Angular Difference | Result |
|---:|---:|---:|---|
| 0.0 s | 0° | 100° | Attack selected; no turning here |
| 0.1 s | 20° | 80° | Still pending |
| 0.2 s | 40° | 60° | Still pending |
| 0.3 s | 60° | 40° | Invoke `th_missile` |

This is an illustrative trace assuming a stationary enemy, no interruptions, nominal state-function scheduling and rounded angles. The Ogre need not turn through the full 100 degrees before beginning its attack. We examined the implementation and limits of `ChangeYaw()` in [*Running and Chasing*](../anatomy_of_a_monster/running_and_chasing.md).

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

This function makes a second decision. Rather than choosing between melee and missile attacks, it chooses between two melee behavior sequences: smash and swing. Each is selected with approximately equal probability.

The decision is followed by an immediate call to the first state function of the chosen sequence. There is no additional entity field storing the choice. The state function establishes the animation frame and scheduled continuation for the chosen sequence.

## Chainsaw Attack Sequences

Both chainsaw behavior sequences contain 14 state functions. They request movement, play a chainsaw sound, make repeated damage attempts and eventually schedule a return to running. The associated animation sequences are named `$swing1` through `$swing14` and `$smash1` through `$smash14`.

![The fourteen animation frames of the Ogre's chainsaw swing animation sequence.](/figures/ogre/swing_sheet.png)

*Figure: The fourteen animation frames of the Ogre's chainsaw swing animation sequence, `$swing1` through `$swing14`. The corresponding behavior sequence makes seven chainsaw damage attempts.*

![Animated preview of the Ogre's chainsaw swing animation sequence.](/figures/ogre/swing.gif)

*Figure: Animated preview of the Ogre's chainsaw swing animation sequence.*

![The fourteen animation frames of the Ogre's chainsaw smash animation sequence.](/figures/ogre/smash_sheet.png)

*Figure: The fourteen animation frames of the Ogre's chainsaw smash animation sequence, `$smash1` through `$smash14`. The corresponding behavior sequence makes six chainsaw damage attempts and introduces an additional scheduling delay.*

![Animated preview of the Ogre's chainsaw smash animation sequence.](/figures/ogre/smash.gif)

*Figure: Animated preview of the Ogre's chainsaw smash animation sequence.*

The swing invokes `chainsaw()` in `ogre_swing5()` through `ogre_swing11()`, while the smash invokes it in `ogre_smash6()` through `ogre_smash11()`, one fewer damage attempt than the swing. Several smash state functions explicitly invoke `ai_charge()` before calling `chainsaw()`. The timeline compares these operations, the direct yaw changes in the swing and the extra scheduling delay in the smash.

![Two vertically stacked chainsaw behavior timelines showing the fourteen swing and smash state functions, explicit movement requests, damage attempts, meat spray arguments, yaw changes and the extra smash delay.](/figures/chainsaw-timelines.svg)

*Figure: Operations associated with the Ogre's swing and smash behavior sequences. Columns correspond to state functions and their associated animation frames, not engine frames. Values in the `ai_charge()` row show only explicit requests in the state-function body; each `chainsaw()` call can request another 10 units. Damage markers identify attempts, not confirmed hits. The added delay after smash state function 11 is shown symbolically, not to scale.*

## Chainsaw Damage Attempts

Both behavior sequences invoke the monster-specific `chainsaw()` function in `ogre.qc`:

```c
void(float side) chainsaw =
{
    local vector delta;
    local float  ldmg;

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

If the initial checks succeed, `chainsaw()` invokes `ai_charge(10)`. As described in [*Swinging a Sword*](../anatomy_of_a_monster/swinging_a_sword.md), `ai_charge()` invokes `ai_face()` and requests goal-directed movement through the `movetogoal()` built-in function. The requested movement distance does not necessarily correspond to the actual displacement.

Some state functions already invoke `ai_charge()` explicitly. These can make a second movement request through `chainsaw()` if its initial checks succeed. Other state functions rely on `chainsaw()` for their movement request.

After the internal movement request, `chainsaw()` calculates the distance between the Ogre's origin and its enemy's origin. If it exceeds 100 units, the function returns. The Ogre's chainsaw has a different melee reach from the 60-unit reach used by `ai_melee()` and `ai_melee_side()`.

![Two side-view panels contrasting the range-category distance between viewing positions with the chainsaw melee reach between entity origins after movement.](/figures/chainsaw-reach.svg)

*Figure: The distance used to select a melee attack differs from the distance used to attempt chainsaw damage. The first is measured between viewing positions and must be less than 120 units. The second is measured between entity origins after an internal movement request and must be no greater than 100 units. Positions and offsets are schematic, and the figure does not represent the collision volume of the animated chainsaw.*

The ordering matters: `CanDamage()` is checked before the internal movement request, while melee reach is checked afterward. There is no collision query using the animated chainsaw blade itself.

### Repeated Damage

Each successful progression through the checks calculates a damage value by summing three calls to `random()` and multiplying by four. The nominal damage argument is between zero and 12, with an expected value of approximately six under the usual uniform-random model. `T_Damage()` receives the enemy as the target and the Ogre as both inflictor and attacker.

The chainsaw is thus implemented as several discrete damage attempts distributed across the behavior sequence. An enemy can be close enough for one attempt and too far away for the next, producing different outcomes without changing the selected animation sequence.

The `side` argument controls an optional meat spray effect after the call to `T_Damage()`. It does not perform another damage operation, and its invocation does not establish that the enemy actually lost health.

Both chainsaw behavior sequences eventually schedule `ogre_run1()`.

### Technical Note: An Omitted Argument

The following state function invokes `ai_charge()` without specifying its distance argument:

```c
void() ogre_smash12 = [$smash12, ogre_smash13] {ai_charge();};
```

The source does not establish an explicit requested movement distance for that call.

In the original QCC compiler, an empty argument list bypasses the parameter-count check and produces a zero-argument call without writing the first shared parameter slot. The engine nevertheless copies the number of parameters declared by the called QuakeC function into its local storage (`PR_EnterFunction()` in `pr_exec.c`). Consequently, `ai_charge()` receives whatever value remains in the first parameter slot from earlier execution. This is not a default argument of zero, and it need not equal the distance used by the preceding state function. Calls made by other entities or by shared game logic may have changed that slot. The movement distance is therefore not fixed by this state function.

This omitted argument was previously identified by the Quake modding community and is documented in Maddes's [Quake Info Pool bug list](https://www.quake-info-pool.net/q1/bugs.htm).[^omitted-argument] The historical explanation suggests that QCC supplies a zero argument. However, inspection of the original compiler and virtual machine indicates that the value is obtained from existing parameter storage rather than being explicitly initialized to zero.

## Summary

The Ogre separates attack selection from the initiation of an attack behavior sequence. `OgreCheckAttack()` gives melee attacks priority and uses the attack cooldown and spatial checks to determine missile eligibility. It records the selected attack in `attack_state`. Subsequent executions of `ai_run_melee()` or `ai_run_missile()` turn the Ogre toward its enemy and invoke the appropriate behavior callback when `FacingIdeal()` succeeds. At that point, the scheduled state functions maintain the attack behavior sequence and `attack_state` is reset.

The two chainsaw behavior sequences illustrate how repeated movement requests and damage attempts implement a single attack. The missile branch uses the same shared mechanism to invoke `ogre_nail1()`. We follow that behavior sequence into `OgreFireGrenade()` in [*The Ogre: Throwing a Grenade*](the_ogre_throwing_a_grenade.md).



[^omitted-argument]: Maddes, *Quake Bugs & Suggestions*, entry concerning missing function parameters, including the call to `ai_charge()` in `ogre.qc` — <https://www.quake-info-pool.net/q1/bugs.htm>.


