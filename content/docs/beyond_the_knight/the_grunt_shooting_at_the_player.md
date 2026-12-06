---
title: "The Grunt: Shooting at the Player"
weight: 10
---

# The Grunt: Shooting at the Player

A Grunt pursuing the player can stop running, turn toward the player and fire its shotgun. The player may take damage immediately, without a visible projectile traveling between the two entities. A moving player may escape some or all of the shot. On Nightmare difficulty, the Grunt can fire again without resuming its pursuit.

We examine how `SoldierCheckAttack()` decides to shoot, how the shooting behavior sequence in `soldier.qc` executes that decision, and how `army_fire()` and `FireBullets()` calculate and apply damage at a distance. We also examine the shared functions that control attack cooldowns and refiring, and briefly consider the ammunition dropped when the Grunt dies.

## Introducing the Grunt

The Grunt is identified by the classname `monster_army`. Its implementation is in `soldier.qc`, where the spawn function `monster_army()` assigns the model `progs/soldier.mdl`, establishes 30 health and registers its behavior callbacks.

The following excerpt from `monster_army()` shows the callback assignments and the call that begins deferred initialization.

```c
self.th_stand = army_stand1;
self.th_walk = army_walk1;
self.th_run = army_run1;
self.th_missile = army_atk1;
self.th_pain = army_pain;
self.th_die = army_die;

walkmonster_start ();
```

As with the Knight, the Grunt uses the shared initialization, standing, walking and running logic. Its distinguishing feature is the assignment of `army_atk1` to `th_missile`, with no corresponding assignment to `th_melee`. Its only attack behavior is shooting, even when its enemy is close enough to fall within the melee range category.

A missile behavior callback need not launch a missile entity. The name identifies a category of attack supported by the shared monster AI; the implementation of that attack is the responsibility of the monster-specific code. For the Grunt, `army_atk1()` is the behavior entry point for a sequence that fires a shotgun.

## Deciding to Shoot

### Selecting the Attack Function

Each of the Grunt's eight running state functions invokes `ai_run()`. As described in *Running and Chasing*, this shared function examines the current enemy, calculates its visibility, range category and direction, and considers whether to begin an attack before requesting ordinary movement.

The function `CheckAnyAttack()` in `ai.qc` dispatches attack selection according to the monster's classname. The beginning of the function is particularly relevant to the Grunt:

```c
if (!enemy_vis)
    return;
if (self.classname == "monster_army")
    return SoldierCheckAttack ();
```

An enemy must be visible before the selector is invoked. For the Grunt, control passes to `SoldierCheckAttack()` in `fight.qc` rather than the generic `CheckAttack()` examined in *Deciding to Attack*. If the selector reports success, `ai_run()` returns without making its ordinary `movetogoal()` request. Otherwise, the running logic can continue.

### Conditions for Shooting

The complete implementation of `SoldierCheckAttack()` in `fight.qc` is short. It combines an attack path test, a timing restriction and a probabilistic decision.

```c
float() SoldierCheckAttack =
{
    local vector    spot1, spot2;
    local entity    targ;
    local float     chance;

    targ = self.enemy;

// see if any entities are in the way of the shot
    spot1 = self.origin + self.view_ofs;
    spot2 = targ.origin + targ.view_ofs;

    traceline (spot1, spot2, FALSE, self);

    if (trace_inopen && trace_inwater)
        return FALSE;           // sight line crossed contents

    if (trace_ent != targ)
        return FALSE;   // don't have a clear shot


// missile attack
    if (time < self.attack_finished)
        return FALSE;

    if (enemy_range == RANGE_FAR)
        return FALSE;

    if (enemy_range == RANGE_MELEE)
        chance = 0.9;
    else if (enemy_range == RANGE_NEAR)
        chance = 0.4;
    else if (enemy_range == RANGE_MID)
        chance = 0.05;
    else
        chance = 0;

    if (random () < chance)
    {
        self.th_missile ();
        SUB_AttackFinished (1 + random());
        if (random() < 0.3)
            self.lefty = !self.lefty;

        return TRUE;
    }

    return FALSE;
};
```

The first condition concerns the path between the Grunt's viewing position and its enemy's viewing position. The function uses a line trace that includes intervening solid entities. It rejects a trace that crosses both open space and water, or one that does not hit the enemy.

Recall the distinction established in *Finding an Enemy*: `visible()` uses a line trace that can ignore intervening monsters, whereas the attack path test can be obstructed by them. A Grunt may see its enemy without having a clear shot. This test is performed when deciding to shoot; it is not one of the line traces that will determine the actual shotgun impacts.

The next condition concerns the attack cooldown. The entity field `attack_finished` contains an absolute game-time value. If the current `time` is less than that value, the Grunt cannot initiate a shooting behavior sequence. The restriction ends when the deadline is reached, but that does not itself trigger an attack.

Finally, the selector uses the range category calculated by `ai_run()` to determine whether to shoot. The `range()` function measures the distance between the viewing positions, not the distance along a path through the map.

| Range category | Distance (game-world units) | Chance of shooting |
| --- | --- | ---: |
| `RANGE_MELEE` | Less than 120 | 90% |
| `RANGE_NEAR` | 120 to less than 500 | 40% |
| `RANGE_MID` | 500 to less than 1,000 | 5% |
| `RANGE_FAR` | 1,000 or more | 0% |

These are nominal probabilities per eligible evaluation of the selector, not probabilities per second or probabilities of hitting the enemy. At near range, for example, each evaluation that reaches the random test has approximately a 40% chance of initiating the shooting behavior. A failed test allows the Grunt to continue hunting and reconsider attacking during a subsequent running state function.

```mermaid
flowchart TD
    accTitle: Grunt attack decision
    accDescr: Visibility, clear attack path, cooldown and range are tested before a random decision starts the shooting sequence. Failed tests return to the running logic.
    A["CheckAnyAttack()"] --> B{"Enemy visible?"}
    B -->|No| N["No attack selected"]
    B -->|Yes| C["SoldierCheckAttack()"]
    C --> D["Trace between viewing positions"]
    D --> E{"Crossed open space<br/>and water?"}
    E -->|Yes| N
    E -->|No| F{"Trace hit enemy?"}
    F -->|No| N
    F -->|Yes| G{"Cooldown expired?"}
    G -->|No| N
    G -->|Yes| H{"Far range?"}
    H -->|Yes| N
    H -->|No| I["Choose chance from range"]
    I --> J{"random() less<br/>than chance?"}
    J -->|No| N
    J -->|Yes| K["Invoke th_missile()"]
    K --> L["Set cooldown / reset refire count<br/>Possibly toggle lefty"]
    L --> M["Return TRUE"]
```

*Figure: The Grunt's attack-decision tree. Arrows represent control flow through tests and operations, not scheduled continuations.*

### Beginning the Attack

When the probability test succeeds, `self.th_missile()` invokes `army_atk1()` immediately. The call establishes the first animation frame and the first scheduled continuation of the shooting behavior sequence. `SoldierCheckAttack()` then calls `SUB_AttackFinished(1 + random())`, which establishes a cooldown on ordinary difficulty settings and resets the refire count. It also has a 30% chance of toggling `lefty`, a field used by the shared strafing logic, although the ordinary Grunt does not select the strafing attack state. The selector returns `TRUE`.

The Grunt does not establish a pending attack by assigning `AS_MISSILE` to `attack_state`. Nor does it wait until it has turned sufficiently far toward its enemy before entering the shooting sequence. We examine that alternative mechanism in *The Ogre: Choosing Between Attacks*.

The specialized selector resembles the missile branch of the generic `CheckAttack()`, but it does not test for a melee callback or the existence of a missile callback. Its near-range probability is the same as that of a generic monster with only a missile attack. Its mid-range probability is lower, and the normal cooldown interval has a longer minimum.

| Property | Grunt selector | Generic selector, missile-only monster |
| --- | ---: | ---: |
| Melee-range shooting chance | 90% | 90% |
| Near-range shooting chance | 40% | 40% |
| Mid-range shooting chance | 5% | 10% |
| Assigned normal cooldown interval | 1–2 seconds | 0–2 seconds |

The generic selector also clears `attack_finished` in its melee-range missile branch after passing the cooldown test. The Grunt's selector does not. These differences are enough to establish how the Grunt's decision differs from the generic behavior without assuming why the developers selected these values.

## The Shooting Behavior Sequence

The shooting behavior is implemented by nine state functions in `soldier.qc`. They select the animation frames `$shoot1` through `$shoot9` and coordinate turning, firing and the decision to refire.

```c
void()  army_atk1   =[  $shoot1,    army_atk2   ] {ai_face();};
void()  army_atk2   =[  $shoot2,    army_atk3   ] {ai_face();};
void()  army_atk3   =[  $shoot3,    army_atk4   ] {ai_face();};
void()  army_atk4   =[  $shoot4,    army_atk5   ] {ai_face();};
void()  army_atk5   =[  $shoot5,    army_atk6   ] {ai_face();army_fire();
self.effects = self.effects | EF_MUZZLEFLASH;};
void()  army_atk6   =[  $shoot6,    army_atk7   ] {ai_face();};
void()  army_atk7   =[  $shoot7,    army_atk8   ] {ai_face();SUB_CheckRefire (army_atk1);};
void()  army_atk8   =[  $shoot8,    army_atk9   ] {ai_face();};
void()  army_atk9   =[  $shoot9,    army_run1   ] {ai_face();};
```

Every state function calls `ai_face()`, which recalculates the desired yaw from the current enemy position and invokes `ChangeYaw()` to adjust the Grunt's current yaw. The function is described in *Swinging a Sword*. The Grunt continues turning throughout the attack, including during recovery after the shot, without requesting ordinary movement toward the enemy.

The significant operation occurs in `army_atk5()`. It invokes `army_fire()` and sets the `EF_MUZZLEFLASH` effect flag. The fifth state function is the only one in this sequence that fires the weapon. The seventh, `army_atk7()`, invokes `SUB_CheckRefire()` to determine whether the sequence should repeat. If the default continuations are followed, `army_atk9()` schedules `army_run1()` and the Grunt resumes hunting.

The first state function executes as an immediate function call from the attack selector. Under the ordinary 0.1-second state-function scheduling interval, four intervals elapse before `army_atk5()` executes. The shot therefore occurs nominally 0.4 seconds after the decision to attack, and running resumes at 0.9 seconds if the sequence completes without refiring or interruption.

![Timeline showing all nine Grunt attack state functions, the shot at 0.4 seconds, the refire check at 0.6 seconds and the return to running at 0.9 seconds.](figures/grunt-firing-timeline.svg)

*Figure: The default shooting timeline. All attack state functions invoke `ai_face()`; `army_atk5()` fires and `army_atk7()` checks for refiring. Times are nominal, not measured, and assume no interruption or refire.*

> **🔴 EDITORIAL — EXPERIMENT:** Inspect `progs/soldier.mdl` and capture selected frames (`$shoot1`, `$shoot5`, `$shoot7`, `$shoot9`) in a controlled encounter. Verify the visual poses and muzzle flash before adding an animation contact sheet. Intended caption: *Figure: Selected Grunt shooting animation frames aligned with the corresponding state functions and the weapon-firing operation.*

The distinction between deciding to shoot and firing matters. During the intervening time, the player can move, another entity can obstruct the shot, or the Grunt can receive damage. A pain or death behavior that replaces the scheduled continuation before `army_atk5()` may prevent the weapon from firing, even though the attack cooldown has already been established. The interruption mechanism is the same as that examined in *Taking Damage and Feeling Pain*.

## Aiming the Weapon

### The Base Firing Direction

The ordinary function `army_fire()` in `soldier.qc` carries out the Grunt-specific part of the firing operation.

```c
void() army_fire =
{
    local   vector  dir;
    local   entity  en;

    ai_face();

    sound (self, CHAN_WEAPON, "soldier/sattck1.wav", 1, ATTN_NORM);

// fire somewhat behind the player, so a dodging player is harder to hit
    en = self.enemy;

    dir = en.origin - en.velocity*0.2;
    dir = normalize (dir - self.origin);

    FireBullets (4, dir, '0.1 0.1 0');
};
```

The function invokes `ai_face()` again, resulting in two turning operations during `army_atk5()`. It plays the firing sound, reads the enemy's position and velocity, calculates a direction and passes that direction to the shared bullet-firing function.

The direction is calculated independently of the Grunt's current yaw. Turning the monster toward the enemy changes its visible orientation, but the vector passed to `FireBullets()` is calculated from entity positions and the enemy's velocity. There is no requirement here that the monster has completed turning before shooting.

If the enemy is stationary, the velocity term is zero. The direction is simply the normalized displacement from the Grunt's origin to the enemy's origin. Notice that the calculation uses entity origins rather than the viewing positions used by the attack path test.

### Aiming Behind the Enemy

The term `en.velocity*0.2` represents the displacement that the enemy would undergo in 0.2 seconds if its current velocity remained constant. The function subtracts this displacement from the enemy's current origin. In mathematical notation, the position used to calculate the firing direction is

$$
P_{\mathrm{aim}} = P_{\mathrm{enemy}} - 0.2V_{\mathrm{enemy}}.
$$

The base direction is then calculated as

$$
D = \operatorname{normalize}(P_{\mathrm{aim}} - P_{\mathrm{grunt}}).
$$

The subtraction is important. Rather than extrapolating the enemy's position forward, as a conventional leading calculation might do, the function extrapolates backward. The source comment explicitly identifies the purpose: firing somewhat behind the player to make a dodging player harder to hit.

The function does not store or retrieve an earlier enemy position. The calculated position corresponds to the position 0.2 seconds earlier only if the enemy maintained the same velocity during that interval. Both the position and velocity are read at the moment of firing, not when the attack is selected.

For example, suppose the Grunt is at `(0, 0, 0)`, its enemy is at `(200, 0, 0)`, and the enemy has a velocity of `(0, 300, 0)` game-world units per second. The displacement `en.velocity*0.2` is `(0, 60, 0)`. Subtracting it produces an aiming position of `(200, -60, 0)`. The normalized firing direction is approximately `(0.958, -0.287, 0)`.

![Overhead coordinate diagram with Grunt at the origin, enemy 200 units along positive X, enemy velocity along positive Y and the calculated aiming position 60 units along negative Y.](figures/grunt-backward-aim.svg)

*Figure: Backward extrapolation of the enemy's position in a numerical example. The base direction points behind the moving enemy. The actual firing origin and shot spread are omitted.*

Sideways movement can cause this calculation to direct the shot away from the enemy's current bounding box. Movement toward or away from the Grunt along the same line has a different effect: it changes the extrapolated position but may leave the normalized direction unchanged. The calculation is not a guarantee that a moving enemy will be missed; the actual hit depends on the firing origin, the individual pellet directions and the collision geometry at the time of firing.

> **🔴 EDITORIAL — EXPERIMENT:** Record `en.origin`, `en.velocity` and `dir` while firing at stationary and laterally moving players. Compare the calculated directions and actual pellet traces to verify the observable effect of dodging.

## Firing the Shotgun

### Hitscan Attacks

The final statement of `army_fire()` is `FireBullets (4, dir, '0.1 0.1 0');`. The first argument specifies the number of pellet traces, the second the base firing direction and the third the magnitudes of the directional offsets used for shot spread.

The shotgun is a hitscan weapon: its collisions are determined through immediate spatial queries rather than by simulating the movement of projectile entities. All four pellet traces occur during the same invocation of `FireBullets()`. There is no entity representing each pellet, no projectile flight time, and no subsequent pellet touch callback.

The shared function `FireBullets()` in `weapons.qc` implements this mechanism. It is also used by the player's shotgun and super shotgun.

```c
void(float shotcount, vector dir, vector spread) FireBullets =
{
    local   vector direction;
    local   vector  src;

    makevectors(self.v_angle);

    src = self.origin + v_forward*10;
    src_z = self.absmin_z + self.size_z * 0.7;

    ClearMultiDamage ();
    while (shotcount > 0)
    {
        direction = dir + crandom()*spread_x*v_right + crandom()*spread_y*v_up;

        traceline (src, src + direction*2048, FALSE, self);
        if (trace_fraction != 1.0)
            TraceAttack (4, direction);

        shotcount = shotcount - 1;
    }
    ApplyMultiDamage ();
};
```

The function calculates a firing origin, initializes the damage accumulator and iterates once for each pellet. Each iteration calculates a direction, requests a line trace and processes any obstruction encountered. After the loop, the function applies the remaining accumulated damage.

### The Firing Origin

The firing origin is not the Grunt's entity origin, its viewing position or the position of the muzzle in the animated model. The function initially offsets `self.origin` by ten units along `v_forward`, then replaces its vertical coordinate with `self.absmin_z + self.size_z * 0.7`. This places the firing origin at 70% of the nominal bounding-box height above the absolute lower bound.

The choice of orientation is significant. The first statement, `makevectors(self.v_angle)`, calculates the shared forward, right and up vectors from `v_angle`, which `defs.qc` describes as the view or targeting angle for players. It does not use the firing entity's `angles` or the `dir` argument.

The Grunt's ordinary behavior does not assign `v_angle`. In the GPL engine source, `ED_ClearEdict()` in `pr_edict.c` initializes entity fields to zero, and `PF_makevectors()` in `pr_cmds.c` calls `AngleVectors()` in `mathlib.c`. For a Grunt whose `v_angle` remains zero, the resulting vectors are:

| Global | Value |
| --- | --- |
| `v_forward` | `(1, 0, 0)` |
| `v_right` | `(0, -1, 0)` |
| `v_up` | `(0, 0, 1)` |

The horizontal offset of ten units is therefore along positive world X, regardless of the Grunt's current yaw. The right and up vectors used to perturb the pellet directions are likewise not necessarily aligned with the base direction.

The nominal bounding-box height established by `monster_army()` is 64 units, from `mins_z = -24` to `maxs_z = 40`. The firing origin is consequently 44.8 units above `absmin_z`. The GPL engine's `SV_LinkEdict()` in `world.c` expands the absolute bounds of an ordinary non-item entity by one unit on each side. For a normally linked Grunt, `absmin_z` is therefore `origin_z - 25`, giving a firing height 19.8 units above its origin. Its viewing position, by comparison, is 25 units above the origin, as established by `walkmonster_start_go()`.

![Side view of the Grunt bounding box with its origin, viewing position, absolute lower bound and calculated firing origin, plus an overhead view showing the world X offset independent of the Grunt's yaw.](figures/grunt-firing-origin.svg)

*Figure: The calculated firing origin for an ordinary Grunt with zero `v_angle` and the GPL engine's expanded absolute bounds. The bounding boxes are schematic; the field values and offsets are derived from the source.*

These are consequences of the actual implementation of `FireBullets()`, which is shared with player weapons. They should not be taken as evidence that the developers intended a particular world-axis-dependent firing pattern.

> **🔴 EDITORIAL — EXPERIMENT:** Instrument `FireBullets()` to record the Grunt's `angles`, `v_angle`, `absmin`, `size`, `src` and orientation vectors in encounters at different yaws. Confirm the predicted firing origin and initial spread basis in the running game.

### Shot Spread

Each iteration of `FireBullets()` constructs a new pellet direction using two random offsets. The function `crandom()` in `weapons.qc` supplies the signed random values.

```c
float() crandom =
{
    return 2*(random() - 0.5);
};
```

It transforms the result of `random()` into a value between -1 and 1 (inclusive in the GPL engine's `PF_random()` implementation). For the Grunt, the direction calculation is equivalent to

$$
D_i = D + 0.1r_iR + 0.1u_iU,
$$

where `D` is the normalized base direction, `R` and `U` are `v_right` and `v_up`, and `r_i` and `u_i` are the values obtained from separate calls to `crandom()` for pellet `i`.

The offsets are vector components, not angles in degrees. The third component of the spread argument is unused. Because the orientation vectors are derived from `v_angle` rather than from `dir`, this calculation need not produce a symmetric cone centered on the base firing direction. The perturbed vector is not normalized again.

### Tracing Each Pellet

The line trace requests a segment from `src` to `src + direction*2048`. A unit direction would give a segment of 2,048 game-world units, but the actual requested length varies because of the directional offsets. The `FALSE` argument allows collisions with intervening solid entities, and `self` identifies the firing entity to exclude from the query.

The GPL engine implements the built-in through `PF_traceline()` in `pr_cmds.c`. It calls `SV_Move()` with zero-sized extents and returns the result through the shared trace globals. We examined those globals in *Finding an Enemy*. Here, `trace_fraction != 1.0` indicates that the trace encountered an obstruction before completing its requested segment, and `trace_ent` identifies the entity involved. The function invokes `TraceAttack(4, direction)` for such an impact.

The attack selector tested a line between viewing positions before the shooting sequence began. The actual pellet traces start at a different position, follow individually perturbed directions and occur later. They can hit the enemy, another entity or a surface, or encounter no obstruction before the requested endpoint. The enemy need not be the entity that receives damage.

![Conceptual overhead view of four pellet traces from a single firing origin: two hit the player's bounding box, one hits a wall and one encounters no obstruction.](figures/grunt-shotgun-traces.svg)

*Figure: Four illustrative pellet traces in one shotgun blast, shown in an overhead projection. Two hit the player, one hits a wall and one completes without an obstruction. Directions and lengths are schematic rather than measured.*

### Processing Impacts

The function `TraceAttack()` in `weapons.qc` interprets the shared trace results from the preceding line trace.

```c
void(float damage, vector dir) TraceAttack =
{
    local   vector  vel, org;

    vel = normalize(dir + v_up*crandom() + v_right*crandom());
    vel = vel + 2*trace_plane_normal;
    vel = vel * 200;

    org = trace_endpos - dir*4;

    if (trace_ent.takedamage)
    {
        SpawnBlood (org, vel*0.2, damage);
        AddMultiDamage (trace_ent, damage);
    }
    else
    {
        WriteByte (MSG_BROADCAST, SVC_TEMPENTITY);
        WriteByte (MSG_BROADCAST, TE_GUNSHOT);
        WriteCoord (MSG_BROADCAST, org_x);
        WriteCoord (MSG_BROADCAST, org_y);
        WriteCoord (MSG_BROADCAST, org_z);
    }
};
```

The function calculates a position for the impact effect by subtracting `dir*4` from the trace endpoint. It also calculates a randomized effect velocity influenced by the collision plane normal. This is used for the blood effect, not the movement of a pellet entity.

If the entity identified by `trace_ent` is damageable, `TraceAttack()` requests a blood effect and calls `AddMultiDamage()` with the entity and the damage contribution. Otherwise, it emits a temporary gunshot effect message at the calculated impact position. A trace that encounters no obstruction never reaches this function.

The blood effect is distinct from the application of damage. `TraceAttack()` does not call `T_Damage()` directly, and the appearance of blood does not establish that the entity has lost health. The damage accumulation functions determine when damage is submitted to the shared damage-processing logic.

### Accumulating Pellet Damage

A shotgun blast can hit one entity with several pellets. Applying each pellet's damage independently would invoke `T_Damage()` separately for every hit. Instead, the weapon code combines multiple contributions into fewer damage calls.

The following shared globals and functions in `weapons.qc` implement the accumulator.

```c
entity  multi_ent;
float   multi_damage;

void() ClearMultiDamage =
{
    multi_ent = world;
    multi_damage = 0;
};

void() ApplyMultiDamage =
{
    if (!multi_ent)
        return;
    T_Damage (multi_ent, self, self, multi_damage);
};

void(entity hit, float damage) AddMultiDamage =
{
    if (!hit)
        return;

    if (hit != multi_ent)
    {
        ApplyMultiDamage ();
        multi_damage = damage;
        multi_ent = hit;
    }
    else
        multi_damage = multi_damage + damage;
};
```

The accumulator contains an entity reference, `multi_ent`, and a damage total, `multi_damage`. These are shared global variables, not entity fields. `ClearMultiDamage()` initializes the entity reference to `world` (entity zero, which tests false in these conditions) and the damage total to zero.

When a pellet hits a damageable entity, `AddMultiDamage()` ignores a null entity reference. If the hit entity is already represented by `multi_ent`, the function adds the pellet's damage to the total. Otherwise, it calls `ApplyMultiDamage()` to apply the previous accumulation, then replaces the entity reference and total with the new contribution. `ApplyMultiDamage()` does nothing if no entity is accumulated; otherwise it invokes `T_Damage()`, passing the firing entity as both attacker and inflictor. It does not clear the accumulator.

After the pellet loop, `FireBullets()` calls `ApplyMultiDamage()` once more to submit any remaining damage.

Consider the four traces illustrated above. Suppose the first pellet hits the player, the second hits a wall, the third hits the player and the fourth encounters no obstruction. The accumulator evolves as follows:

| Operation | `multi_ent` | `multi_damage` | Damage submitted |
| --- | --- | ---: | --- |
| Initialization | `world` | 0 | — |
| Pellet 1: player | Player | 4 | — |
| Pellet 2: wall | Player | 4 | — |
| Pellet 3: player | Player | 8 | — |
| Pellet 4: miss | Player | 8 | — |
| Final application | Player | 8 | Player: 8 |

The player receives one call to `T_Damage()` with eight damage. Two separate blood effects were requested, but only one damage call was needed. A nondamageable impact or a miss does not itself flush the accumulator.

If the shot hits more than one damageable entity, the behavior differs. The accumulator tracks only one entity at a time; it is not a table indexed by entity. Consider the sequence of hits A, B, A, A:

| Operation | Accumulated damage applied | New accumulation |
| --- | --- | --- |
| Pellet 1: A | — | A: 4 |
| Pellet 2: B | A: 4 | B: 4 |
| Pellet 3: A | B: 4 | A: 4 |
| Pellet 4: A | — | A: 8 |
| Final application | A: 8 | A: 8 (unchanged) |

Entity A receives two damage calls, and entity B receives one. The implementation combines successive damageable hits on the same entity rather than guaranteeing a single damage call per entity per blast. When the hit entity changes, damage processing occurs during the pellet loop, so it can affect the game world before the remaining traces execute.

The shared damage-processing logic in `combat.qc` then handles armor, health, pain, death and changes of enemy as described in *Taking Damage and Feeling Pain*. If another monster is hit, the attack can also provoke monster infighting. We examine the specific retaliation rules in *Difficulty, Infighting and Emergent Behaviour*.

### Damage and Weapon Reuse

Each of the Grunt's four pellets can contribute four damage, giving a maximum of 16 nominal damage per shot. An individual player can receive contributions of 0, 4, 8, 12 or 16, depending on how many pellets hit. These are the amounts submitted to damage processing, not necessarily the health lost after armor and other applicable adjustments.

The player's shotgun and super shotgun call the same `FireBullets()` function with different arguments. The comparison below follows the calls in `army_fire()` in `soldier.qc` and `W_FireShotgun()` and `W_FireSuperShotgun()` in `weapons.qc` (the super shotgun's ordinary two-shell firing path).

| Caller | Pellets | Spread X | Spread Y | Maximum nominal damage |
| --- | ---: | ---: | ---: | ---: |
| `army_fire()` | 4 | 0.10 | 0.10 | 16 |
| `W_FireShotgun()` | 6 | 0.04 | 0.04 | 24 |
| `W_FireSuperShotgun()` | 14 | 0.14 | 0.08 | 56 |

The Grunt does not use the player's weapon-selection or ammunition-consumption functions. It supplies its own firing direction and shot parameters, then delegates collision queries, impact effects and damage accumulation to the shared weapon code.

## Shooting Again

### Establishing the Attack Cooldown

After `SoldierCheckAttack()` invokes the missile behavior callback, it calls `SUB_AttackFinished(1 + random())`. The helper is defined in `subs.qc`:

```c
void(float normal) SUB_AttackFinished =
{
    self.cnt = 0;       // refire count for nightmare
    if (skill != 3)
        self.attack_finished = time + normal;
};
```

It performs two distinct operations. It resets `cnt`, the entity field used to count refires, and on difficulty settings other than Nightmare (`skill != 3`), it assigns a future value to `attack_finished`. The argument supplied by the Grunt gives a normal interval of one to two seconds.

The interval begins when the attack is selected, not when the shot is fired or when the behavior sequence ends. Consequently the cooldown overlaps the shooting behavior. When the Grunt returns to running after a nominal 0.9 seconds, the cooldown ordinarily still prevents another attack from being selected. Once it expires, the selector must still pass its other tests.

![Timeline of a normal Grunt attack with shooting behavior from 0 to 0.9 seconds, shot at 0.4 seconds and an illustrative cooldown lasting 1.6 seconds from attack selection.](figures/grunt-attack-cooldown.svg)

*Figure: An illustrative 1.6-second attack cooldown overlaps the shooting behavior and extends into the following running behavior. Expiration makes a new attack eligible, not inevitable.*

The first attack after acquiring an enemy is also subject to this mechanism. As described in *Waking Up and Hunting*, `HuntTarget()` calls `SUB_AttackFinished(1)` when preparing the hunting behavior. This normally imposes a one-second initial cooldown, distinct from the randomized interval assigned after selecting an attack.

On Nightmare, `SUB_AttackFinished()` resets `cnt` but does not assign `attack_finished`. Despite the comment preceding the function stating that attack-finished times become zero, the code does not explicitly clear that field. An ordinary Grunt initialized and operated on Nightmare has no future attack cooldown imposed by these calls. The selector still checks the field, however, and the attack behavior sequence still consumes time.

### Refiring on Nightmare

The seventh attack state function calls `SUB_CheckRefire(army_atk1)`. The function in `subs.qc` receives a function reference as its argument:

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

The helper returns without changing the continuation unless Nightmare is active, `cnt` does not equal one and the enemy remains visible. On success, it assigns one to `cnt` and replaces the scheduled continuation with the function supplied by the caller. For the Grunt, that is the first attack state function, `army_atk1()`.

The helper does not invoke the state function immediately and does not change `nextthink`. The scheduled time established by `army_atk7()` remains in effect, but the function that executes at that time changes. Instead of executing `army_atk8()`, the monster begins another shooting behavior sequence. The final two states of the first sequence are skipped.

```mermaid
flowchart TD
    accTitle: Default continuation and refire
    accDescr: The seventh attack state calls SUB_CheckRefire. If successful, the helper replaces the scheduled eighth state with the first attack state, without changing nextthink.
    A["army_atk1()"] -.-> B["army_atk2() through army_atk6()"]
    B -.-> C["army_atk7()"]
    C --> D["SUB_CheckRefire(army_atk1)"]
    C -.->|Default continuation| E["army_atk8()"]
    D -.->|Successful refire replaces continuation| A
    E -.-> F["army_atk9()"]
    F -.-> G["army_run1()"]
```

*Figure: The default continuations of the shooting behavior sequence and the alternative continuation established by a successful refire. Solid arrows are immediate function calls; dashed arrows are scheduled continuations. Intermediate states are grouped and interruptions omitted.*

When the repeated sequence reaches `army_atk5()`, the Grunt fires again. The refire count remains one because the second sequence was entered without calling `SoldierCheckAttack()` or `SUB_AttackFinished()`. Its second invocation of `SUB_CheckRefire()` therefore returns without replacing the default continuation. Assuming uninterrupted execution, a single successful attack selection produces at most two shots through this mechanism.

![Two firing timelines comparing an ordinary attack ending at 0.9 seconds with a Nightmare refire that repeats the sequence at 0.7 seconds, fires at 1.1 seconds and returns to running at 1.6 seconds.](figures/grunt-refire-timeline.svg)

*Figure: Ordinary shooting and a successful Nightmare refire compared on the same nominal time axis. The second sequence begins without returning to the attack selector, and its refire check fails because `cnt` is one. Interruptions are omitted.*

The first shot occurs at a nominal 0.4 seconds, the successful refire check at 0.6 seconds, and the repeated first state function at 0.7 seconds. The second shot occurs at 1.1 seconds, giving a nominal interval of 0.7 seconds between shots. Running resumes at 1.6 seconds. These values follow the state-function scheduling interval and are not measurements of engine frame timing.

### Refiring Is Not a New Attack Decision

`SUB_CheckRefire()` does not repeat all the checks in `SoldierCheckAttack()`. It uses the shared `visible()` function rather than the stricter attack path trace. It does not check the range category, attack cooldown or random attack probability, and it does not test the enemy's health separately.

A refire can therefore be scheduled when the enemy has moved to a range that would prevent a new attack from being selected, or when another monster obstructs the actual attack path. The second call to `army_fire()` still uses the enemy's position and velocity at the time of firing and calculates new pellet directions.

The effects of these two shared helpers can be summarized as follows:

| Property | Easy, Normal, Hard | Nightmare |
| --- | --- | --- |
| Initial hunting cooldown assigned | 1 second | Not assigned |
| Cooldown assigned after attack selection | 1–2 seconds | Not assigned |
| Refire count reset | Yes | Yes |
| Automatic refire | No | Conditional on visibility and count |
| Shots per selected attack, uninterrupted | 1 | 1 or 2 |

The attack probabilities, pellet count, damage per pellet and spread are unchanged by these helpers. Nightmare changes the timing and repetition of the attack rather than directly increasing the weapon's nominal damage or accuracy. Difficulty also influences pain handling in shared damage-processing logic, which we examine comparatively in *Difficulty, Infighting and Emergent Behaviour*.

> **🔴 EDITORIAL — EXPERIMENT:** Compare a controlled Normal encounter with a Nightmare encounter. Log `time`, `attack_finished`, `cnt`, `think` and `nextthink` at attack selection, firing and refire checks. Verify the nominal timelines, including a refire rejected because the enemy is no longer visible.

## Dropping Ammunition

The Grunt's death introduces a small additional mechanism. A normal death can create a collectible backpack containing shotgun ammunition. Both normal death behavior sequences in `soldier.qc` perform the drop at their third state function:

```c
void()  army_die3   =[  $death3,    army_die4   ]
{self.solid = SOLID_NOT;self.ammo_shells = 5;DropBackpack();};
```

```c
void()  army_cdie3  =[  $deathc3,   army_cdie4  ]
{self.solid = SOLID_NOT;self.ammo_shells = 5;DropBackpack();ai_back(4);};
```

Each function makes the corpse non-solid, assigns five shells to `ammo_shells` and calls `DropBackpack()`. The ammunition quantity is fixed by the death behavior, not calculated from how many times the monster fired. The drop normally occurs 0.2 seconds after entering the death sequence. The gibbing branch of `army_die()` returns without entering either sequence, and therefore does not perform this drop.

The function `DropBackpack()` in `items.qc` creates and configures a separate entity:

```c
void() DropBackpack =
{
    local entity    item;

    if (!(self.ammo_shells + self.ammo_nails + self.ammo_rockets + self.ammo_cells))
        return; // nothing in it

    item = spawn();
    item.origin = self.origin - '0 0 24';

    item.items = self.weapon;

    item.ammo_shells = self.ammo_shells;
    item.ammo_nails = self.ammo_nails;
    item.ammo_rockets = self.ammo_rockets;
    item.ammo_cells = self.ammo_cells;

    item.velocity_z = 300;
    item.velocity_x = -100 + (random() * 200);
    item.velocity_y = -100 + (random() * 200);

    item.flags = FL_ITEM;
    item.solid = SOLID_TRIGGER;
    item.movetype = MOVETYPE_TOSS;
    setmodel (item, "progs/backpack.mdl");
    setsize (item, '-16 -16 0', '16 16 56');
    item.touch = BackpackTouch;

    item.nextthink = time + 120;    // remove after 2 minutes
    item.think = SUB_Remove;
};
```

The new entity copies the ammunition and weapon information of the dying entity. Its initial position is 24 units below the Grunt's origin, with upward and randomized horizontal velocity. `MOVETYPE_TOSS` allows the engine to simulate its movement. Its solidity is `SOLID_TRIGGER`, and its touch callback is `BackpackTouch()`.

When a living player touches the backpack, `BackpackTouch()` adds its stored ammunition to the player's inventory, applies ammunition bounds and removes the backpack. If it is not collected, its scheduled function `SUB_Remove()` removes it after 120 seconds. The backpack and the corpse are independent entities with separate scheduled functions. The creation of the backpack does not replace the monster's remaining death behavior sequence.

The item handling is shared game logic. The monster-specific contribution is simply the decision to assign five shells and invoke the drop function during death.

## Summary

The Grunt's shooting behavior separates the decision to attack from the operation that produces damage. `SoldierCheckAttack()` tests the attack path, cooldown, range and probability before immediately invoking the missile behavior callback. The shooting sequence turns toward the enemy and later calls `army_fire()`, which aims behind a moving enemy. `FireBullets()` then performs four immediate line traces, processes their impacts and accumulates damage for submission to `T_Damage()`.

The shared cooldown and refire helpers control when shooting can begin again and, on Nightmare, whether an existing shooting sequence repeats without another attack decision. The Grunt has only one attack behavior; in *The Ogre: Choosing Between Attacks*, we examine how a monster chooses between multiple attack callbacks and waits to face its enemy before invoking one.

