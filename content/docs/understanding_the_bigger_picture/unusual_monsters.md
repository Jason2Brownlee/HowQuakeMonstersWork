---
title: "Unusual Monsters"
weight: 10
---

# Unusual Monsters

A Death Knight alternates sword attacks with volleys of magical projectiles. A Rotfish pursues its enemy underwater, while a Spawn leaps and ricochets around a room before exploding on death. The Enforcer fires moving laser projectiles, and the Rottweiler attacks by biting and leaping.

These monsters extend the familiar implementation of standing, walking, hunting and attacking in different ways. We examine the additional attack decisions in `hknight.qc`, swimming movement in `fish.qc` and the engine, bouncing movement in `tarbaby.qc`, laser projectiles in `enforcer.qc`, and leap recovery in `dog.qc`.

## The Death Knight

### Cycling Through Melee Attacks

The Death Knight (`monster_hell_knight`) uses the generic `CheckAttack()` function to select melee and missile attacks. Unlike the Knight, it has several melee behavior sequences and a separate charging attack.

The registered melee behavior callback references `hknight_melee()`. In `hknight.qc`, the function selects one of three behavior entry points using a global variable declared immediately above it.

```c
float    hknight_type;

void() hknight_melee =
{
    hknight_type = hknight_type + 1;

    sound (self, CHAN_WEAPON, "hknight/slash1.wav", 1, ATTN_NORM);
    if (hknight_type == 1)
        hknight_slice1 ();
    else if (hknight_type == 2)
        hknight_smash1 ();
    else if (hknight_type == 3)
    {
        hknight_watk1 ();
        hknight_type = 0;
    }
};
```

Each invocation increments `hknight_type`. The values 1, 2 and 3 select the slice, smash and walking attacks respectively, after which the counter returns to zero. All three behaviors use `ai_charge()` and `ai_melee()`, examined in [*Swinging a Sword*](../anatomy_of_a_monster/swinging_a_sword.md).

| Behavior entry point | State functions | Melee damage attempts |
| --- | ---: | ---: |
| `hknight_slice1()` | 10 | 5 |
| `hknight_smash1()` | 11 | 5 |
| `hknight_watk1()` | 22 | 9 |

The counter is not an entity field. If two Death Knights invoke `hknight_melee()` alternately, their combined invocations advance the same counter. For example, starting with a value of zero, the first monster slices, the second smashes, and the first performs the walking attack on its next invocation. The selection depends on the order of calls across monsters, not the attack history of an individual Death Knight.

```mermaid
flowchart TD
    accTitle: Shared melee attack counter
    accDescr: Two Death Knights access one global counter that selects one of three attacks.
    A["Death Knight A"] --- G["Global hknight_type"]
    B["Death Knight B"] --- G
    G --> C["1: Slice"]
    G --> D["2: Smash"]
    G --> E["3: Walking attack; reset to 0"]
```

*Figure: Both Death Knights access the same global counter. Undirected lines represent shared access; directed arrows represent selection, not function calls or scheduled continuations.*

### Selecting a Charge

The Death Knight supplements the generic attack selector with a decision in its running behavior. The first state function in `hknight.qc` calls `CheckForCharge()` after `ai_run()`.

```c
void()    hknight_run1    =[    $run1,        hknight_run2    ] {
hk_idle_sound();
ai_run (20); CheckForCharge (); };
```

The other seven running state functions do not call `CheckForCharge()`. During uninterrupted running, the additional decision is therefore made once per eight-state behavior sequence.

The function tests visibility, the attack cooldown and the relative positions of the two entities.

```c
void() CheckForCharge =
{
// check for mad charge
if (!enemy_vis)
    return;
if (time < self.attack_finished)
    return;
if ( fabs(self.origin_z - self.enemy.origin_z) > 20)
    return;        // too much height change
if ( vlen (self.origin - self.enemy.origin) < 80)
    return;        // use regular attack

// charge
    SUB_AttackFinished (2);
    hknight_char_a1 ();

};
```

The shared `enemy_vis` value must be true, the attack cooldown must have expired, the absolute difference in origin heights must be no greater than 20 units, and the origin-to-origin distance must be at least 80 units. There is no maximum distance test or additional attack-path line trace in this function.

If the conditions are satisfied, `SUB_AttackFinished(2)` establishes a two-second attack cooldown except on Nightmare difficulty, where the function does not assign `attack_finished`. The immediate call to `hknight_char_a1()` selects an animation frame and establishes the charging continuation.

```mermaid
flowchart TD
    accTitle: Charge selection
    accDescr: Four tests must pass before the attack cooldown is established and the charge begins.
    A["CheckForCharge()"] --> B{"enemy_vis?"}
    B -- Yes --> C{"time >= attack_finished?"}
    C -- Yes --> D{"Absolute origin height difference <= 20?"}
    D -- Yes --> E{"Origin distance >= 80?"}
    E -- Yes --> F["SUB_AttackFinished(2)"]
    F --> G["hknight_char_a1()"]
    B -- No --> R[Return]
    C -- No --> R
    D -- No --> R
    E -- No --> R
```

*Figure: Control flow within `CheckForCharge()`. Solid arrows represent the order of tests and operations, including the two immediate function calls; no scheduled continuations are shown.*

The order of calls in `hknight_run1()` matters. As described in [*Running and Chasing*](../anatomy_of_a_monster/running_and_chasing.md), `ai_run()` can initiate an attack or another behavior before returning. The return does not terminate `hknight_run1()`: `CheckForCharge()` still executes and can replace the continuation established by the preceding call.

On ordinary difficulty, a newly selected missile attack establishes an attack cooldown that can prevent the charge. On Nightmare, that protection is not necessarily present. An early return from `ai_run()` can also leave `enemy_vis` unchanged; it is a shared global, not a visibility field belonging to the Death Knight.

### Performing the Charge

The active charging behavior consists of 16 state functions, `hknight_char_a1()` through `hknight_char_a16()`. All invoke `ai_charge()`; states 6 through 11 additionally invoke `ai_melee()`. The last state schedules `hknight_run1()`.

For example, the transition into the damage-attempt portion and the final state are defined as follows in `hknight.qc` (nonconsecutive excerpts):

```c
void()    hknight_char_a5    =[    $char_a5,    hknight_char_a6    ] {ai_charge(14);};
void()    hknight_char_a6    =[    $char_a6,    hknight_char_a7    ] {ai_charge(20); ai_melee();};
void()    hknight_char_a11=[    $char_a11,    hknight_char_a12    ] {ai_charge(18); ai_melee();};
void()    hknight_char_a16=[    $char_a16,    hknight_run1    ] {ai_charge(13);};
```

The nominal uninterrupted duration is 1.6 seconds, from the entry function to the scheduled return to running. The two-second attack cooldown is separate from the continuation schedule. It does not determine how long the charge lasts. Actual movement depends on whether the engine accepts the requested movement steps.

![Sixteen charging states with requested movement distances and six melee damage attempts highlighted.](/figures/death-knight-charge.svg)

*Figure: Nominal timing of the uninterrupted charge. Each cell identifies the requested movement distance passed to `ai_charge()`; the highlighted cells also call `ai_melee()`. Damage attempts are not guaranteed hits.*

The source also contains a `hknight_char_b*` sequence and `CheckContinueCharge()`. There is no entry into that sequence from the active charge or the registered behaviors in this source. The active charge is the finite A sequence described here.

The six B charge state functions form a closed loop: `hknight_char_b6()` schedules `hknight_char_b1()`, and no function outside that sequence invokes or schedules any of its members. `CheckContinueCharge()` is called only from `hknight_char_b1()`. Neither the sequence nor its continuation test has an ordinary entry path in the game code. The active A charge returns to running after its sixteenth state function regardless of the attack cooldown, unless another operation interrupts it.

### Launching Magical Projectiles

The missile behavior callback references `hknight_magicc1()`. The first five state functions call `ai_face()`; the remaining six call `hknight_shot()` with successive offsets. The firing states in `hknight.qc` are:

```c
void()    hknight_magicc6 =[    $magicc6,    hknight_magicc7    ] {hknight_shot(-2);};
void()    hknight_magicc7 =[    $magicc7,    hknight_magicc8    ] {hknight_shot(-1);};
void()    hknight_magicc8 =[    $magicc8,    hknight_magicc9    ] {hknight_shot(0);};
void()    hknight_magicc9 =[    $magicc9,    hknight_magicc10] {hknight_shot(1);};
void()    hknight_magicc10 =[    $magicc10,    hknight_magicc11] {hknight_shot(2);};
void()    hknight_magicc11 =[    $magicc11,    hknight_run1] {hknight_shot(3);};
```

Each invocation occurs at a different scheduled time, nominally 0.1 seconds apart. The projectiles are not launched simultaneously. The final state schedules a return to running.

The function `hknight_shot()` calculates both the projectile origin and direction before reusing the ordinary spike implementation.

```c
void(float offset) hknight_shot =
{
    local    vector    offang;
    local    vector    org, vec;

    offang = vectoangles (self.enemy.origin - self.origin);
    offang_y = offang_y + offset * 6;

    makevectors (offang);

    org = self.origin + self.mins + self.size*0.5 + v_forward * 20;

// set missile speed
    vec = normalize (v_forward);
    vec_z = 0 - vec_z + (random() - 0.5)*0.1;

    launch_spike (org, vec);
    newmis.classname = "knightspike";
    setmodel (newmis, "progs/k_spike.mdl");
    setsize (newmis, VEC_ORIGIN, VEC_ORIGIN);
    newmis.velocity = vec*300;
    sound (self, CHAN_WEAPON, "hknight/attack1.wav", 1, ATTN_NORM);
};
```

The initial yaw comes from `vectoangles(self.enemy.origin - self.origin)`. Adding `offset * 6` produces six yaw offsets of −12, −6, 0, +6, +12 and +18 degrees. This spread is asymmetric around the calculated aiming direction. The aiming direction is recalculated for each shot, so movement by either entity can change the overall spread.

The launch position is the center of the Death Knight's bounding box plus 20 units along the calculated forward vector. The vertical component of the firing vector is then negated and perturbed by `(random() - 0.5)*0.1`. In the engine, `PF_vectoangles()` in `pr_cmds.c` calculates pitch from the vertical displacement, while `AngleVectors()` in `mathlib.c` negates its sine when calculating the forward vector. The negation in `hknight_shot()` thus restores the vertical sign for ordinary aiming, before adding the random variation. It occurs after calculation of the launch position.

![Overhead geometry of six projectile rays with yaw offsets from minus twelve to plus eighteen degrees, beginning twenty units along their respective forward vectors.](/figures/death-knight-spread.svg)

*Figure: Nominal horizontal spread for a stationary Death Knight and enemy at equal origin heights, with the central calculated yaw aligned to the positive x-axis. Each ray begins at its own offset launch position. Vertical variation is omitted.*

`launch_spike()` in `weapons.qc` creates an entity with `MOVETYPE_FLYMISSILE`, a point-sized nominal bounding box, `spike_touch()` as the touch callback, and removal scheduled six seconds later. The Death Knight replaces its classname, model and velocity, using `vec*300` instead of the ordinary spike velocity. Because the vertical perturbation follows normalization, the velocity magnitude need not be exactly 300 units per second.

The retained touch callback supplies a damage argument of 9 to `T_Damage()` on contact with a damageable entity, crediting the projectile's owner as the attacker. The `knightspike` classname selects the `TE_KNIGHTSPIKE` effect for a non-damageable impact. No steering function is scheduled. The projectile lifecycle is the same general arrangement examined in [*The Ogre: Throwing a Grenade*](../beyond_the_knight/the_ogre_throwing_a_grenade.md), but without the grenade's gravity or timed explosion.

## The Rotfish

### Starting a Swimming Monster

The Rotfish (`monster_fish`) is the ordinary swimming monster in Quake. Its spawn function in `fish.qc` assigns `MOVETYPE_STEP` and `SOLID_SLIDEBOX`, just as the Knight does. Rather than invoking `walkmonster_start()`, it invokes `swimmonster_start()`.

The function schedules `swimmonster_start_go()` in `monsters.qc`. The latter establishes the usual damage reception, use callback and monster flag, but also sets `FL_SWIM`:

```c
self.flags = self.flags | FL_SWIM;
self.flags = self.flags | FL_MONSTER;
```

There is no separate swimming movement type. The entity flag changes how the engine handles movement requests. The table compares the differences in startup with the walking and flying monsters described in [*Creating and Starting a Monster*](../anatomy_of_a_monster/creating_and_starting_a_monster.md) and [*The Scrag: Flying and Strafing*](../beyond_the_knight/the_scrag_flying_and_strafing.md).

| Startup operation or property | Walking | Flying | Swimming |
| --- | --- | --- | --- |
| Additional movement flag | None | `FL_FLY` | `FL_SWIM` |
| Drop to floor | Yes | No | No |
| Initial `walkmove(0,0)` check | Yes | Yes | No |
| Default yaw speed | 20 | 10 | 10 |
| Vertical view offset | 25 | 25 | 10 |
| Monster count increments | 1 | 1 | 2 |

When a map-supplied `target` is present, swimming initialization looks up the movement target and invokes `th_walk()` without checking whether the referenced entity is a `path_corner`. It reports a missing target but still proceeds to calculate the desired yaw and invoke the walking callback. Unlike flying startup, swimming startup also applies another random think-time offset after the initial behavior callback returns.

### Reusing the Swimming Animation Frames

The Rotfish's standing, walking and running behavior sequences reuse the same swimming animation frames. The distinction is in the state functions and the game logic they invoke, as these nonconsecutive excerpts from `fish.qc` demonstrate:

```c
void() f_stand2  =[      $swim2, f_stand3 ] {ai_stand();};
void() f_walk2  =[      $swim2, f_walk3 ] {ai_walk(8);};
void() f_run2  =[      $swim3, f_run3 ] {ai_run(12);};
```

The standing and walking behaviors each use all 18 swimming animation frames. Standing invokes `ai_stand()`; walking invokes `ai_walk(8)`. Running uses only the nine odd-numbered swimming animation frames, with each state requesting `ai_run(12)`.

![The eighteen animation frames of the Rotfish's swimming animation sequence.](/figures/fish/swim_sheet.png)

*Figure: The eighteen animation frames of the Rotfish's swimming animation sequence, `$swim1` through `$swim18`. The standing and walking behavior sequences select all eighteen frames, whereas the running behavior sequence selects only the nine odd-numbered frames.*

![Animated preview of the Rotfish's complete swimming animation sequence.](/figures/fish/swim.gif)

*Figure: Animated preview of the Rotfish's complete swimming animation sequence. The same model animation frames are reused by three different behavior sequences.*

There is no `ai_swim()` function. The Rotfish uses the familiar shared monster AI even though it moves underwater. The engine interprets those movement requests differently.

### Moving Underwater

Swimming monsters use the same branch of `SV_movestep()` as flying monsters, examined in [*The Scrag: Flying and Strafing*](../beyond_the_knight/the_scrag_flying_and_strafing.md).

The Rotfish can therefore adjust its vertical position relative to its enemy during an ordinary movement step, without requiring a separate calculation in its monster-specific code.

The engine imposes an additional restriction when accepting a movement step for an entity with `FL_SWIM` set:

```c
if ( ((int)ent->v.flags & FL_SWIM) && SV_PointContents(trace.endpos) == CONTENTS_EMPTY )
    return false;    // swim monster left water
```

The check rejects a destination in `CONTENTS_EMPTY`. It does not require `CONTENTS_WATER`, nor does it verify that the entire bounding box is submerged. The test examines the contents at the destination origin. If it rejects the proposed destination, the function returns immediately rather than trying the second movement step.

![Two side-view water-boundary examples: a fish bounding box partly above water but with submerged origin, and a proposed origin in empty space.](/figures/rotfish-water-boundary.svg)

*Figure: The swimming-specific destination test. An origin underwater can pass this test even when part of the bounding box extends above the surface. An origin in empty space fails it. Other collision conditions are omitted.*

The water restrictions in `visible()` and `CheckAttack()` are separate tests on line traces, as examined in [*Finding an Enemy*](../anatomy_of_a_monster/finding_an_enemy.md) and [*Deciding to Attack*](../anatomy_of_a_monster/deciding_to_attack.md). Restricting movement does not itself determine whether an enemy can be seen or attacked.

The Rotfish uses the generic attack selector. Its `fish_melee()` function checks the same 60-unit origin-to-origin melee reach as `ai_melee()`, but plays a bite sound and calculates damage as `(random() + random()) * 3`. Three states in the attack sequence attempt this damage. The rest of the sequence uses `ai_charge()`, so the same movement rules apply when closing in to bite.

### Dying

The Rotfish registers `f_death1` directly as its death callback. It does not implement a separate gibbing decision based on its remaining health.

The death behavior sequence contains 21 state functions. Unlike the Knight, which becomes non-solid relatively early in its death behavior, the Rotfish changes its solidity only in the final state function in `fish.qc`:

```c
void() f_death21 =[      $death21,       f_death21       ] {self.solid = SOLID_NOT;};
```

The nominal uninterrupted interval between the first and final death state functions is two seconds. Until the final function executes, the dying fish can continue to obstruct movement.

Both the delayed change in solidity and the absence of gibbing were [previously documented by the Quake modding community](https://www.quake-info-pool.net/q1/qcfix.htm).[^fish-death]

### Counting Swimming Monsters

Swimming initialization increments `total_monsters` in both phases. The first increment occurs in `swimmonster_start()` in `monsters.qc`:

```c
void() swimmonster_start =
{
// spread think times so they don't all happen at same time
    self.nextthink = self.nextthink + random()*0.5;
    self.think = swimmonster_start_go;
    total_monsters = total_monsters + 1;
};
```

The second occurs in `swimmonster_start_go()` after the deathmatch check:

```c
self.takedamage = DAMAGE_AIM;
total_monsters = total_monsters + 1;
```

A Rotfish that completes initialization consequently contributes two increments to `total_monsters`. A walking or flying monster contributes one. On death, `Killed()` in `combat.qc` increments `killed_monsters` once for an entity marked with `FL_MONSTER`, including the Rotfish.

For a map containing one Knight and one Rotfish, with both fully initialized and subsequently killed, the two monsters contribute three to the total counter and two to the killed counter. The discrepancy is in the game code, not the swimming physics.

The engine sends the current total and killed counts as `STAT_TOTALMONSTERS` and `STAT_MONSTERS` during `Host_Spawn_f()` in `host_cmd.c`. The client also increments its killed count when processing `svc_killedmonster` in `cl_parse.c`. The displayed statistics therefore depend on the server values at sign-on and the subsequent messages received.

In the engine, `SV_SpawnServer()` in `sv_main.c` starts server time at 1.0 and runs two physics frames after loading map entities. With ordinary initial fields and a positive randomized think time, deferred swimming initialization is already due during the first of these frames. The second increment is therefore normally included in the total transmitted later by `Host_Spawn_f()`. For the illustrative one-Knight, one-Rotfish map, the expected client statistic after both are killed is two kills out of three, assuming both monsters completed startup and no other event changed the counters. This follows from the source, not from a recorded game session.

This double counting is a known bug in the original game and was documented by the Quake modding community in the [Quake Info Pool bug list](https://www.quake-info-pool.net/q1/bugs.htm).[^fish-count]

## The Spawn

### Turning and Launching

The Spawn (`monster_tarbaby`) begins as a walking monster but changes its movement type when attacking. Its melee and missile behavior callbacks both reference `tbaby_jump1()`. The generic `CheckAttack()` can therefore initiate the same behavior through either attack branch. No pain callback is registered.

The Spawn's walking and running sequences in `tarbaby.qc` contain 25 state functions each. The first ten walking states call `ai_turn()`, which attempts target acquisition before invoking `ChangeYaw()` if no enemy is acquired. The first ten running states call `ai_face()` instead, turning toward the established enemy. The remaining states call `ai_walk(2)` or `ai_run(2)` respectively. The ordinary movement and running attack decisions are thus concentrated in part of each sequence.

The first four jumping state functions call `ai_face()`. The fifth launches the Spawn:

```c
void()    tbaby_jump5        =[    $jump5,    tbaby_jump6        ]
{
    self.movetype = MOVETYPE_BOUNCE;
    self.touch = Tar_JumpTouch;
    makevectors (self.angles);
    self.origin_z = self.origin_z + 1;
    self.velocity = v_forward * 600 + '0 0 200';
    self.velocity_z = self.velocity_z + random()*150;
    if (self.flags & FL_ONGROUND)
        self.flags = self.flags - FL_ONGROUND;
    self.cnt = 0;
};
```

Unlike the Fiend, which retains `MOVETYPE_STEP` during its leap, the Spawn assigns `MOVETYPE_BOUNCE`. It registers `Tar_JumpTouch()` as its touch callback, raises its origin by one unit, and establishes a velocity with a forward component of 600 and an added upward component of 200 to 350 units per second. It clears `FL_ONGROUND` if set and resets `cnt` to zero.

The engine now moves the monster using its bouncing physics rather than ordinary goal-directed movement.

### Bouncing Through the World

The Spawn uses `MOVETYPE_BOUNCE`, the same movement type used by the Ogre's grenade.

Its movement is therefore governed by the bouncing physics implemented in `SV_Physics_Toss()`, examined in [*The Ogre: Throwing a Grenade*](../beyond_the_knight/the_ogre_throwing_a_grenade.md). Gravity and collision responses are handled by the engine rather than by the Spawn's state functions.

Unlike a grenade, the Spawn can repeatedly initiate new movement through its behavior functions. Even after it comes to rest, scheduled thinking allows another launch to restart its movement.

![Illustrative side-view trajectory showing a Spawn launching, bouncing off the floor, then rebounding from a wall.](/figures/spawn-bouncing.svg)

*Figure: Conceptual movement under bouncing physics. The trajectory is illustrative rather than simulated; scheduled launches, contact handling and additional collisions can change it.*

### Responding to Contact

The engine invokes `Tar_JumpTouch()` when the Spawn makes contact. This function combines a damage attempt with a decision about the subsequent behavior.

The damage portion of `Tar_JumpTouch()` in `tarbaby.qc` reads:

```c
if (other.takedamage && other.classname != self.classname)
{
    if ( vlen(self.velocity) > 400 )
    {
        ldmg = 10 + 10*random();
        T_Damage (other, self, self, ldmg);
        sound (self, CHAN_WEAPON, "blob/hit1.wav", 1, ATTN_NORM);
    }
}
else
    sound (self, CHAN_WEAPON, "blob/land1.wav", 1, ATTN_NORM);
```

The contacted entity must be damageable, have a different classname, and be struck while the Spawn's speed exceeds 400 units per second. The damage argument is `10 + 10*random()`. Contact is evaluated against `other`, not necessarily against the current enemy. The landing sound is selected by the outer `else`, not by a failed speed test.

The rest of the function examines floor support using `checkbottom(self)`. The three outcomes are:

| Floor support | `FL_ONGROUND` | Effect |
| --- | --- | --- |
| Insufficient | Clear | Return without changing the continuation |
| Insufficient | Set | Disable contact attack, restore `MOVETYPE_STEP`, schedule `tbaby_run1()` |
| Sufficient | Either | Disable contact attack, schedule `tbaby_jump1()` |

Both branches that schedule a new function assign `nextthink = time + 0.1` and replace the touch callback with `SUB_Null`. The sufficient-support branch leaves `MOVETYPE_BOUNCE` unchanged. The next jumping behavior can therefore begin without a return to ordinary walking physics.

The engine's ordering is important here. `SV_Physics_Toss()` calls `SV_PushEntity()`, which updates the origin and invokes `SV_Impact()` on contact. The touch callback can run before `SV_Physics_Toss()` performs the subsequent velocity adjustment and ground-state update. The contact speed and on-ground flag tested in `Tar_JumpTouch()` should not be interpreted as values necessarily resulting from the current bounce.

### Launching Again

The default continuation of `tbaby_jump5()` is `tbaby_jump6()`, which then schedules `tbaby_fly1()`. Four flying state functions form a loop. The fourth, in `tarbaby.qc`, contains additional game logic:

```c
void()    tbaby_fly4        =[    $fly4,    tbaby_fly1    ] {
self.cnt = self.cnt + 1;
if (self.cnt == 4)
{
//dprint ("spawn hop\n");
tbaby_jump5 ();
}
};
```

On the fourth execution of `tbaby_fly4()` since the launch, `cnt` reaches four. The immediate call to `tbaby_jump5()` replaces the default continuation, registers the touch callback again, raises the origin, and establishes a new velocity. It does not execute the four facing state functions that precede a normal launch. The renewed velocity uses the current orientation rather than a direction newly calculated toward the enemy.

```mermaid
flowchart TD
    accTitle: Spawn jumping and flying continuations
    accDescr: A flying loop can call the launch state again, or a touch callback can schedule jumping or running.
    A["tbaby_jump1 through tbaby_jump4: face enemy"] -.-> B["tbaby_jump5: launch"]
    B -.-> C["tbaby_jump6"]
    C -.-> D["tbaby_fly1 through tbaby_fly3"]
    D -.-> E["tbaby_fly4: increment cnt"]
    E -. "cnt != 4" .-> D
    E -- "cnt == 4" --> B
    T["Tar_JumpTouch()"] -. "Sufficient floor support" .-> A
    T -. "Insufficient support, on ground" .-> R["tbaby_run1: MOVETYPE_STEP restored"]
```

*Figure: Grouped default continuations of the jumping and flying behavior sequences and selected alternatives. Dashed arrows indicate scheduled continuations; the solid arrow is an immediate call. Engine invocation of the touch callback and other interruptions are omitted.*

The flying behavior can renew the launch without a landing event. Alternatively, the touch callback can schedule a return through the facing states or restore ordinary running. This combination of scheduled thinking, collision events and engine physics distinguishes the Spawn from the Fiend's leap in [*The Fiend: Leaping at the Player*](../beyond_the_knight/the_fiend_leaping_at_the_player.md).

### Exploding on Death

The Spawn's death can inflict damage on nearby entities. The shared `Killed()` function disables damage reception and contact attacks, then invokes the registered death callback, `tbaby_die1()`. The two death state functions in `tarbaby.qc` are:

```c
void()    tbaby_die1    =[    $exp,        tbaby_die2    ] {
self.takedamage = DAMAGE_NO;
};
void()    tbaby_die2    =[    $exp,        tbaby_run1    ]
{
    T_RadiusDamage (self, self, 120, world);

    sound (self, CHAN_VOICE, "blob/death1.wav", 1, ATTN_NORM);
    self.origin = self.origin - 8*normalize(self.velocity);

    WriteByte (MSG_BROADCAST, SVC_TEMPENTITY);
    WriteByte (MSG_BROADCAST, TE_TAREXPLOSION);
    WriteCoord (MSG_BROADCAST, self.origin_x);
    WriteCoord (MSG_BROADCAST, self.origin_y);
    WriteCoord (MSG_BROADCAST, self.origin_z);

    BecomeExplosion ();
};
```

The first state selects the explosion animation frame and schedules the second state. It does not clear velocity or change the movement type. A moving Spawn may therefore continue moving during the nominal 0.1-second interval before the second state executes.

`tbaby_die2()` invokes `T_RadiusDamage()` with a damage argument of 120. The Spawn is both attacker and inflictor. Damage decreases with distance and is subject to the shared radius-damage checks described in [*The Ogre: Throwing a Grenade*](../beyond_the_knight/the_ogre_throwing_a_grenade.md).

After applying radius damage, the function plays a sound and shifts the origin eight units backward along the normalized velocity vector. The shift affects the position of the subsequent visual explosion, not the center of the preceding damage calculation.

Finally, `BecomeExplosion()` in `weapons.qc` sets `MOVETYPE_NONE`, zeros velocity, disables solidity, assigns an explosion sprite and immediately invokes `s_explode1()`. That call replaces the default continuation to `tbaby_run1()` with the explosion sprite's continuation. The six sprite state functions eventually schedule `SUB_Remove()`.

```mermaid
flowchart TD
    accTitle: Spawn death and explosion
    accDescr: Fatal damage leads to two death states, radius damage, explosion sprite states, and eventual removal.
    K["Killed()"] --> D1["tbaby_die1()"]
    D1 -. "0.1 s" .-> D2["tbaby_die2()"]
    D2 --> R["T_RadiusDamage()"]
    D2 --> B["BecomeExplosion()"]
    B --> S["s_explode1()"]
    S -.-> L["s_explode2 through s_explode6"]
    L -.-> X["SUB_Remove()"]
```

*Figure: Selected calls and scheduled continuations during the Spawn's death. Within `tbaby_die2()`, radius damage precedes the visual effects and `BecomeExplosion()`. Other calls and interruptions are omitted.*

A dying Spawn can damage another Spawn through radius damage, despite the same-class exclusion in its jumping touch callback. If the damage is fatal, the second Spawn schedules its own explosion. We examine such interactions more broadly in [*Difficulty, Infighting and Emergent Behavior*](difficulty_infighting_and_emergent_behaviour.md).

## The Enforcer

### Firing Twice

The Enforcer (`monster_enforcer`) uses the generic attack selector instead of the Grunt's `SoldierCheckAttack()`. It registers only a missile attack behavior callback, `enf_atk1()`. In the absence of a melee callback, the generic selector uses the missile branch even at melee range and assigns higher near- and mid-range missile selection probabilities than for a monster with both callbacks.

The firing behavior contains 14 state functions but only ten distinct attack animation frames. In `enforcer.qc`, `enf_atk6()` and `enf_atk10()` both select `$attack6` and invoke `enforcer_fire()`. States 9–12 reuse the animation frames selected by states 5–8. The last state invokes `SUB_CheckRefire()` with `enf_atk1()` as the possible replacement continuation, as described in [*The Grunt: Shooting at the Player*](../beyond_the_knight/the_grunt_shooting_at_the_player.md).

### Creating the Laser

Unlike the Grunt's hitscan attack, the Enforcer's laser is a projectile entity. The firing function in `enforcer.qc` calculates an offset launch position and passes it to `LaunchLaser()`:

```c
void() enforcer_fire =
{
    local vector org;

    self.effects = self.effects | EF_MUZZLEFLASH;
    makevectors (self.angles);

    org = self.origin + v_forward * 30 + v_right * 8.5 + '0 0 16';

    LaunchLaser(org, self.enemy.origin - self.origin);
};
```

The launch position is 30 units forward, 8.5 units right and 16 units upward relative to the Enforcer's origin (the last offset is along the world vertical axis). The firing direction, however, is calculated between the Enforcer's origin and its enemy's origin. It is not calculated between the launch position and the enemy.

![Overhead view with the Enforcer origin, enemy origin, forward and right launch offsets, and parallel laser trajectory.](/figures/enforcer-aiming.svg)

*Figure: For aligned, level entities, the laser trajectory is parallel to the direction between their origins, displaced by the 8.5-unit rightward launch offset. The 16-unit vertical offset is omitted in this overhead view.*

`LaunchLaser()` normalizes the supplied direction and creates an entity with a velocity of 600 units per second, `MOVETYPE_FLY`, `SOLID_BBOX`, and a point-sized nominal bounding box. It registers `Laser_Touch()` and schedules `SUB_Remove()` five seconds later. There is no scheduled steering operation. The same function is used by laser traps in `misc.qc`.

### Flying Versus Missile Movement

The laser uses `MOVETYPE_FLY`, rather than the `MOVETYPE_FLYMISSILE` assigned to an ordinary spike. Both are handled by `SV_Physics_Toss()` without gravity in the engine. However, `SV_PushEntity()` selects `MOVE_MISSILE` for `MOVETYPE_FLYMISSILE` and `MOVE_NORMAL` for the solid laser.

In `world.c`, `SV_Move()` sets alternate collision extents for a missile query:

```c
if (type == MOVE_MISSILE)
{
    for (i=0 ; i<3 ; i++)
    {
        clip.mins2[i] = -15;
        clip.maxs2[i] = 15;
    }
}
```

`SV_ClipToLinks()` uses these alternate extents when testing against entities marked with `FL_MONSTER`. The effective extents of a point-sized flying missile are therefore −15 to +15 units along each axis for these collision tests. A point-sized laser instead uses its nominal extents. This distinction does not change the stored bounding box or expand the missile in the same way for collisions against the world.

![Two overhead panels showing the same point trajectory passing outside a monster bounding box, missing for MOVE_NORMAL but overlapping with the expanded missile collision extents.](/figures/laser-missile-collision.svg)

*Figure: Conceptual collision comparison against an entity carrying `FL_MONSTER`. The arrows represent proposed movement, not actual displacement. A point-sized laser misses in this example; a flying missile using alternate extents overlaps the monster's bounding box. Other collision conditions are omitted.*

On contact, `Laser_Touch()` ignores the owner and removes the projectile if it is in sky contents. Otherwise it plays an impact sound and selects a blood or surface impact effect based on `other.health`. In the blood branch, it calls `T_Damage(other, self, self.owner, 15)`. The damage call remains subject to shared damage-processing rules. The projectile is then removed.

The Enforcer illustrates how similar-looking ranged attacks can differ in their implementation. The Grunt uses immediate line traces, the Ogre's grenade follows gravity and bouncing physics, the Vore periodically steers its projectile, and the Enforcer relies on a straight-moving entity and contact handling.

## The Rottweiler

The Rottweiler (`monster_dog`) uses the same general leap mechanism as the Fiend. `DogCheckAttack()` in `dog.qc` first checks melee range and then calls `CheckDogJump()`, establishing `AS_MELEE` or `AS_MISSILE` respectively. The attack dispatch and vertical overlap tests are the same as those examined in [*The Fiend: Leaping at the Player*](../beyond_the_knight/the_fiend_leaping_at_the_player.md).

The horizontal distance conditions, launch parameters and recovery continuations differ:

| Property | Rottweiler | Fiend |
| --- | --- | --- |
| Minimum horizontal leap distance | 80 | 100 |
| Maximum horizontal leap distance | 150 | No explicit maximum |
| Beyond 200 units | Ineligible | Reduced selection probability |
| Forward launch component | 300 | 600 |
| Added upward launch component | 200 | 250 |
| Contact speed required for damage | Greater than 300 | Greater than 400 |
| Contact damage argument | `10 + 10*random()` | `40 + 10*random()` |
| Continuation after final airborne state | Repeat final state | Schedule another leap in 3 seconds |
| Continuation with sufficient floor support | Running | Landing sequence |

The distance conditions apply to the jump check, not to melee selection or guaranteed launch. The Rottweiler launches in `dog_leap2()`, and its touch callback, `Dog_JumpTouch()`, schedules `dog_run1()` when floor support is sufficient. If floor support is insufficient but `FL_ONGROUND` is set, the callback schedules another leap instead.

The final airborne state function in `dog.qc` has a self-referencing default continuation:

```c
void() dog_leap9    =[    $leap9,        dog_leap9    ] {};
```

The corresponding Fiend state, `demon1_jump10()`, schedules another leap after three seconds. The Rottweiler has no equivalent timed recovery in its airborne behavior sequence; its ordinary recovery depends on the contact handler replacing the continuation. An external event can also interrupt the behavior.

The biting attack differs from the Knight's shared melee implementation as well. `dog_bite()` calls `ai_charge(10)` before checking `CanDamage()` and an origin-to-origin melee reach of 100 units.

## Summary

These monsters reuse the same basic implementation while changing particular decisions, behavior sequences or movement properties. The Death Knight supplements shared attack selection and uses a global counter to select melee attacks. The Rotfish delegates swimming movement to the engine, while the Spawn combines scheduled thinking with bouncing physics and contact events. The Enforcer and Rottweiler illustrate smaller variations in projectile collision handling and leap recovery.

The distinctions arise from how ordinary functions, state functions, behavior callbacks, entity fields and engine services are combined, rather than from separate AI architectures. In [*Boss Monsters*](boss_monsters.md), we examine encounters whose implementations depend more heavily on activation, level logic and special death conditions.


[^fish-death]: Maddes, *QuakeC Fixes*, section "Fish death fix" — <https://www.quake-info-pool.net/q1/qcfix.htm>.

[^fish-count]: Maddes, *Quake Bugs & Suggestions*, entry concerning fish being counted twice toward the total number of monsters — <https://www.quake-info-pool.net/q1/bugs.htm>. See also *Quake Map Bugs* — <https://www.quake-info-pool.net/q1/bugsmap.htm>.

