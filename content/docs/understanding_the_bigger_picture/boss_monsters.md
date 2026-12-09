---
title: "Boss Monsters"
weight: 30
---

# Boss Monsters

Chthon rises from the lava and repeatedly throws fireballs at the player, but shooting him does not kill him. Shub-Niggurath sits in the final chamber without attacking, yet defeating her requires the player to time a teleport. In both encounters, the solution depends on the operation of entities other than the monster itself.

We examine `monster_boss()` and the lightning event in `boss.qc`, then `monster_oldone()` and the finale in `oldone.qc`. We follow the target relationships, moving entities, touch callbacks and damage processing that connect each monster to its encounter. Neither monster invokes the shared monster startup functions or uses `ai_run()` to select attacks and pursue an enemy. Both nevertheless use the same entity system and thinking mechanism as the Knight.

## Chthon

Chthon is the boss encountered at the end of the first episode, in E1M7. His implementation divides naturally into two parts: the monster's own behavior and the machinery that the player uses to defeat him. Both are implemented in `boss.qc`, although the machinery also depends on shared game logic and map entities.

### Creating and Awakening Chthon

The spawn function `monster_boss()` removes the entity in deathmatch and precaches its resources. It concludes with these statements in `boss.qc`:

```c
total_monsters = total_monsters + 1;

self.use = boss_awake;
```

The monster is counted immediately, but the spawn function neither assigns its model nor schedules a think function. Instead, it registers `boss_awake()` as its use callback. Unlike the Knight's deferred initialization, described in [*Creating and Starting a Monster*](../anatomy_of_a_monster/creating_and_starting_a_monster.md), further initialization depends on activation by another entity rather than a scheduled think time.

In E1M7, Chthon is awakened when the player collects the episode's rune. The [released map source](https://rome.ro/news/2016/2/14/quake-map-sources-released) contains an `item_sigil` entity whose `target` is `t4`, and a `monster_boss` entity whose `targetname` is `t4`.[^maps]

The rune's touch callback, `sigil_touch()` in `items.qc`, records the acquisition of the rune in `serverflags`, assigns the collecting player to the global variable `activator`, and invokes `SUB_UseTargets()`.

The shared target-firing function locates Chthon through the matching target name and invokes his registered use callback, `boss_awake()`. Collecting the rune therefore both records its acquisition and initiates the boss encounter.

```mermaid
flowchart TD
    accTitle: Activation of Chthon in E1M7
    accDescr: Collecting the rune invokes sigil_touch, which fires target t4 and invokes Chthon's use callback. The rising behavior leads to the attack sequence.
    A["Player collects rune<br/>item_sigil — target: t4"] --> B["sigil_touch() — items.qc"]
    B --> C["SUB_UseTargets() — subs.qc"]
    C -->|"targetname: t4"| D["boss_awake() — boss.qc"]
    D --> E["boss_rise1()"]
    E -.-> F["boss_rise2() … boss_rise17()"]
    F -.-> G["boss_missile1()"]
```

*Figure: Activation of Chthon in E1M7, reconstructed from the map source and QuakeC implementation. Solid arrows represent immediate calls and dashed arrows represent scheduled continuations.*

The `boss_awake()` function in `boss.qc` completes initialization. Its first statements establish the monster's physical properties, health and enemy:

```c
self.solid = SOLID_SLIDEBOX;
self.movetype = MOVETYPE_STEP;
self.takedamage = DAMAGE_NO;

setmodel (self, "progs/boss.mdl");
setsize (self, '-128 -128 -24', '128 128 256');

if (skill == 0)
    self.health = 1;
else
    self.health = 3;

self.enemy = activator;
```

The assignment to `takedamage` prevents ordinary attacks from reducing Chthon's health. The values of one and three instead determine how many successful lightning events are required to kill him.

The monster obtains its enemy directly from `activator`. It does not call `FindTarget()` or perform the associated visibility and range tests. After producing a lava splash effect and setting `yaw_speed` to 20, `boss_awake()` immediately invokes `boss_rise1()`.

The 17 rising state functions play two sounds and advance the rising animation. The default continuation of `boss_rise17()` is `boss_missile1()`, which begins attacking without consulting the shared attack-selection logic.

### Attacking the Player

Chthon's attack behavior comprises 23 state functions, from `boss_missile1()` through `boss_missile23()`. The following declarations from `boss.qc` show the two launches and the continuation that repeats the sequence. Intervening state functions are omitted.

```c
void() boss_missile9    =[    $attack9, boss_missile10 ] {boss_missile('100 100 200');};
void() boss_missile20    =[    $attack20, boss_missile21 ] {boss_missile('100 -100 200');};
void() boss_missile23    =[    $attack23, boss_missile1 ] {boss_face();};
```

Most of the state functions invoke `boss_face()`. The ninth and twentieth instead launch a projectile. The last schedules the first state function again. There is no separate attack cooldown, range check or call to `CheckAnyAttack()` between repetitions.

![The twenty-three animation frames of Chthon's attack animation sequence.](/figures/boss/attack_sheet.png)

*Figure: The twenty-three animation frames of Chthon's attack animation sequence, `$attack1` through `$attack23`. The corresponding ninth and twentieth state functions launch projectiles from opposite lateral offsets.*

![Animated preview of Chthon's repeating attack animation sequence.](/figures/boss/attack.gif)

*Figure: Animated preview of Chthon's repeating attack animation sequence. The behavior sequence launches two projectiles per uninterrupted cycle without returning to a separate attack-selection function.*


![A timeline of 23 attack state functions with projectile launches at positions 9 and 20, followed by a continuation to the first function.](/figures/chthon-attack-timeline.svg)

*Figure: Chthon's repeating attack behavior sequence. Relative times follow the default 0.1-second scheduling interval, not measured game time. An immediate call to an idle or shock state function can replace a scheduled continuation.*

The `boss_face()` function in `boss.qc` combines a simple form of enemy selection with the shared facing operation:

```c
void() boss_face =
{

// go for another player if multi player
    if (self.enemy.health <= 0 || random() < 0.02)
    {
        self.enemy = find(self.enemy, classname, "player");
        if (!self.enemy)
            self.enemy = find(self.enemy, classname, "player");
    }
    ai_face();
};
```

If the current enemy has nonpositive health, or a random test succeeds with probability 0.02, the function searches for the next entity with classname `player`, wrapping to the beginning of the entity list if necessary. The search itself does not test whether the selected player is alive or visible. The shared `ai_face()` then calculates the desired yaw and invokes `ChangeYaw()`, as described in [*Swinging a Sword*](../anatomy_of_a_monster/swinging_a_sword.md) and [*Running and Chasing*](../anatomy_of_a_monster/running_and_chasing.md).

The `boss_missile()` function calculates a launch position using vectors derived from the direction toward the enemy. The relevant statements in `boss.qc` are:

```c
offang = vectoangles (self.enemy.origin - self.origin);
makevectors (offang);

org = self.origin + p_x*v_forward + p_y*v_right + p_z*'0 0 1';
```

The argument `p` is either `'100 100 200'` or `'100 -100 200'`. The two launches therefore use opposite lateral offsets. The forward and right vectors are derived from the enemy direction rather than Chthon's current yaw; the vertical offset of 200 units is along the world z-axis.

The function also predicts the enemy's movement on hard and nightmare difficulty:

```c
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

vec = normalize (d - org);
```

The calculation estimates travel time from the current distance to the enemy and the projectile speed of 300 units per second. It extrapolates the enemy's horizontal position over that interval, then calculates a direction toward the predicted position. This is an approximation rather than an exact interception calculation. The Grunt uses a different velocity-dependent aiming calculation, examined in [*The Grunt: Shooting at the Player*](../beyond_the_knight/the_grunt_shooting_at_the_player.md).

Rather than implementing a new projectile from scratch, `boss_missile()` calls `launch_spike()` in `weapons.qc` and reconfigures the resulting entity. The following statements are from `boss.qc`:

```c
launch_spike (org, vec);
setmodel (newmis, "progs/lavaball.mdl");
newmis.avelocity = '200 100 300';
setsize (newmis, VEC_ORIGIN, VEC_ORIGIN);
newmis.velocity = vec*300;
newmis.touch = T_MissileTouch; // rocket explosion
```

The projectile retains its owner, `MOVETYPE_FLYMISSILE`, `SOLID_BBOX` and the six-second scheduled removal established by `launch_spike()`. Its new touch callback, `T_MissileTouch()`, is the one used by rockets. It calculates impact damage from `100 + random()*20` (with applicable exceptions), applies radius damage with a base argument of 120, and produces an explosion. See [*The Ogre: Throwing a Grenade*](../beyond_the_knight/the_ogre_throwing_a_grenade.md) for the shared projectile damage mechanisms.

At the end of `boss_missile()`, the monster checks its enemy's health. If it is nonpositive, the function immediately calls `boss_idle1()`, replacing the attack state function's default continuation. The resulting 31-state idle behavior sequence uses animation frames named `$walk1` through `$walk31`, but requests no walking movement. Most states call `boss_face()` and the final state schedules the first. There is no internal transition from this sequence back to attacking, even if `boss_face()` finds a different player.

### The Lightning Apparatus

Chthon is immune to ordinary damage because `T_Damage()` returns immediately when the recipient's `takedamage` field is zero. The level instead provides two moving electrodes and an activation mechanism. The source implements the electrical discharge as an entity with classname `event_lightning`.

The entire spawn function in `boss.qc` is:

```c
void() event_lightning =
{
    self.use = lightning_use;
};
```

Like Chthon before awakening, the entity waits for activation. A button can fire the event through `SUB_UseTargets()`: `button_fire()` in `buttons.qc` initiates movement, and `button_wait()` runs when that movement completes, assigns `activator` from the button's `enemy` and fires its targets. The exact arrangement of buttons and other entities is supplied by the map.

#### Finding and Positioning the Electrodes

The first test in `lightning_use()` rejects activation if `lightning_end >= time + 1`. This is not a test for the entire duration of an existing discharge. The function then searches for the electrodes using the following code in `boss.qc`:

```c
le1 = find( world, target, "lightning");
le2 = find( le1, target, "lightning");
if (!le1 || !le2)
{
    dprint ("missing lightning targets\n");
    return;
}
```

Notice that the search examines `target`, not `targetname`. It expects two entities whose `target` field contains the string `lightning` and stores their entity references in the globals `le1` and `le2`.

The following condition establishes whether a discharge is allowed:

```c
if (
 (le1.state != STATE_TOP && le1.state != STATE_BOTTOM)
|| (le2.state != STATE_TOP && le2.state != STATE_BOTTOM)
|| (le1.state != le2.state) )
{
//        dprint ("not aligned\n");
    return;
}
```

Both electrodes must be at the same endpoint, either `STATE_TOP` or `STATE_BOTTOM`. If either is moving (`STATE_UP` or `STATE_DOWN`), or the endpoints differ, the function returns. These constants describe the movement states used by `doors.qc`, not necessarily the physical heights of the electrodes. In that file, `door_go_up()` moves toward `pos2`, while `door_go_down()` moves toward `pos1`.

The two electrodes in the released E1M7 map source are `func_door` brush entities with target names `t12` and `t13`. Both have their `target` set to `lightning`, allowing `lightning_use()` to locate them.

Both electrodes specify an angle of -1, which `SetMovedir()` in `subs.qc` interprets as upward movement. However, both also specify the `DOOR_START_OPEN` spawn flag. During initialization, `func_door()` moves each electrode upward and exchanges its two endpoint positions.

Consequently, the logical endpoint states have the opposite physical interpretation from their names:

| State | Physical position |
| --- | --- |
| `STATE_BOTTOM` | Raised electrode at its initial position. |
| `STATE_TOP` | Lowered electrode after activation. |

Each electrode has a nominal brush height of 336 units and a lip of 64 units, giving a nominal travel distance of 272 units before accounting for padding of the compiled model bounds. Both use the default door speed of 100 units per second and specify a wait of 20 seconds.

The map provides separate buttons that fire targets `t12` and `t13`, with alternative button placements selected by the difficulty setting. A third control fires target `t14`, identifying the `event_lightning` entity.

The player must lower both electrodes and activate the discharge before either electrode returns to its raised position. The logical endpoint checks in `lightning_use()` coordinate these independently moving entities.

#### Producing the Lightning

After the alignment test, `lightning_use()` sets both electrodes' `nextthink` fields to -1, preventing their pending return operations. It sets `lightning_end` to `time + 1`, plays the power sound and immediately calls `lightning_fire()`.

The `lightning_fire()` function calculates two positions from the electrode bounds, adjusts the second position to shorten the bolt by 100 units, and sends a `TE_LIGHTNING3` temporary entity message to the clients. It schedules itself to run again at `time + 0.1`. When `time` reaches `lightning_end`, the function changes `self` to each electrode in turn and calls `door_go_down()`, without scheduling another lightning update.

The visible bolt is not a damaging projectile. There is no line trace or contact test between the bolt and the monster, and `lightning_fire()` does not alter Chthon's health. The health change occurs separately, in the remainder of `lightning_use()`.

#### Applying a Shock

After initiating the lightning effect, `lightning_use()` locates the first entity with classname `monster_boss`. If found, it changes `self` to that entity and assigns `activator` as the boss's enemy. It then executes the following code from `boss.qc`:

```c
if (le1.state == STATE_TOP && self.health > 0)
{
    sound (self, CHAN_VOICE, "boss1/pain.wav", 1, ATTN_NORM);
    self.health = self.health - 1;
    if (self.health >= 2)
        boss_shocka1();
    else if (self.health == 1)
        boss_shockb1();
    else if (self.health == 0)
        boss_shockc1();
}
```

Only `STATE_TOP` permits a health reduction. The map configuration explains why: this is the physically lowered configuration of both electrodes. A discharge with both electrodes raised (`STATE_BOTTOM`) is permitted by the alignment test and produces the lightning effect, but does not injure Chthon. The function reduces health directly, bypassing `T_Damage()` and `Killed()`.

The game code does not determine whether the visible bolt intersects the monster. The map establishes the spatial arrangement of the apparatus, and the logical states of the electrodes determine whether the discharge is effective.

Each health value selects a different shock behavior sequence. Each sequence contains ten state functions, although the second reuses some of its six animation frames. The first two sequences return to `boss_missile1()`; the third continues to `boss_death1()`.

| Health before shock | Health after shock | Immediate call | Eventual default continuation |
| --- | --- | --- | --- |
| 3 | 2 | `boss_shocka1()` | `boss_missile1()` |
| 2 | 1 | `boss_shockb1()` | `boss_missile1()` |
| 1 | 0 | `boss_shockc1()` | `boss_death1()` |

On easy difficulty, Chthon starts with one health, so the first successful shock initiates the final sequence. The immediate invocation of a shock state function replaces the monster's current scheduled continuation, interrupting an attack without any cooperation from the attack state functions.

```mermaid
flowchart TD
    accTitle: Lightning event and Chthon's shock response
    accDescr: An aligned pair of electrodes allows lightning_use to start a recurring visual effect and independently decrement Chthon's health if at STATE_TOP.
    A["lightning_use() — event_lightning"] -->|find and inspect| B{"Both electrodes at the same endpoint?"}
    B -->|No| X["Return"]
    B -->|Yes| C["Hold electrodes; set lightning_end"]
    C --> D["lightning_fire() — immediate call"]
    D -.-> E["lightning_fire() — scheduled updates"]
    E -.->|at expiry| F["Final lightning_fire()"]
    F --> G["door_go_down() — each electrode"]
    D -->|return to caller| H["lightning_use(): find monster_boss"]
    H --> I{"Boss exists, STATE_TOP, health > 0?"}
    I -->|No| Y["No health change"]
    I -->|Yes| J["health = health - 1"]
    J -->|Immediate call selected by health| K["boss_shocka1(), boss_shockb1() or boss_shockc1()"]
```

*Figure: A permitted lightning activation schedules a visual effect on the event entity and can initiate a shock behavior on the monster. Solid arrows within an ordinary function show control flow; call and return edges are labeled or identify a function. Dashed arrows show scheduled execution. The initial time guard and missing-electrode check are omitted.*

### Dying

The final shock sequence continues into `boss_death1()`. The death behavior sequence plays a death sound, advances the animation and produces another lava splash. Its last state function is `boss_death10()` in `boss.qc`:

```c
void() boss_death10 = [$death9, boss_death10]
{
    killed_monsters = killed_monsters + 1;
    WriteByte (MSG_ALL, SVC_KILLEDMONSTER);    // FIXME: reliable broadcast
    SUB_UseTargets ();
    remove (self);
};
```

Since the monster does not use the ordinary fatal-damage path, this function explicitly performs two of the operations examined in [*Dying*](../anatomy_of_a_monster/dying.md): kill accounting and target activation. It increments `killed_monsters`, notifies clients of the kill and calls `SUB_UseTargets()` to fire the boss's map targets. Unlike the Knight, whose kill is counted by `Killed()` before its death callback executes, Chthon is counted at the end of the death sequence.

The function then removes the entity. Although its default continuation references itself, that continuation never executes once the entity has been removed. There is no persistent corpse.

The released E1M7 map source establishes what happens when Chthon's targets are fired. The `monster_boss` entity specifies `t10` as its target. A `trigger_relay` entity has `t10` as its target name and `t9` as its own target.

The spawn function `trigger_relay()` in `triggers.qc` registers `SUB_UseTargets()` as its use callback. The relay therefore forwards the activation to the entities named `t9`.

Three `func_door` entities share this target name. Two are horizontally moving doors, while the third moves downward. All three specify a wait of -1, preventing the ordinary automatic return to their previous positions.

```mermaid
flowchart TD
    A["boss_death10()"] --> B["SUB_UseTargets()"]
    B -->|"t10"| C["trigger_relay<br/>target: t9"]
    C --> D["SUB_UseTargets()"]
    D -->|"t9"| E["Door use callbacks"]
    E --> F["Initiate exit-door movement"]
```

*Figure: Chthon's death activates the exit doors through a map-defined relay. Solid arrows indicate immediate calls and target activation; the resulting door movement takes place over time.*

The boss implementation does not contain explicit instructions for opening the exit or ending the episode. Instead, it fires its targets, and the map defines the consequences of that event. The monster's death and the level's progression mechanism are connected through ordinary target relationships.

## Shub-Niggurath

Shub-Niggurath is the monster in the final level, END. In contrast to Chthon, she can receive ordinary damage but begins with an exceptionally large amount of health. The encounter makes use of a moving teleport destination and the damage mechanism that handles entities occupying a teleport destination.

### Creating and Animating Shub-Niggurath

The spawn function `monster_oldone()` in `oldone.qc` removes the entity in deathmatch, precaches resources, assigns `SOLID_SLIDEBOX` and `MOVETYPE_STEP`, and establishes a large bounding box. It concludes with the following statements:

```c
self.health = 40000;        // kill by telefrag
self.think = old_idle1;
self.nextthink = time + 0.1;
self.takedamage = DAMAGE_YES;
self.th_die = finale_1;
shub = self;

total_monsters = total_monsters + 1;
```

The monster begins with 40,000 health and can receive damage. The function directly schedules the first idle state function instead of invoking the shared monster startup logic. It registers `finale_1()` as its death callback and stores an entity reference to the monster in the global `shub`, allowing the finale to access the monster from another entity's context.

The idle behavior sequence contains 46 state functions, all with empty function bodies. The following declarations from `oldone.qc` show its structure, with intervening state functions omitted:

```c
void() old_idle1        =[      $old1,  old_idle2       ] {};
void() old_idle2        =[      $old2,  old_idle3       ] {};
void() old_idle46       =[      $old46, old_idle1       ] {};
```

The monster selects animation frames and schedules continuations without performing any shared monster AI. Unlike the Knight's idle behavior in [*Standing Idle*](../anatomy_of_a_monster/standing_idle.md), this sequence does not search for enemies. There is no attack behavior or registered pain callback. Although the monster can be injured, nonfatal damage does not initiate a pain behavior sequence or ordinary hunting.

### The Moving Teleport Destination

The moving object in the final chamber is implemented by `misc_teleporttrain()` in `plats.qc`. This spawn function establishes the entity as a non-solid pusher (`SOLID_NOT` and `MOVETYPE_PUSH`), assigns the model `progs/teleport.mdl` and registers `train_use()` as its use callback. The default speed is 100 units per second unless the map specifies a different value.

The function concludes by scheduling `func_train_find()` in the context of the moving entity:

```c
self.nextthink = self.ltime + 0.1;
self.think = func_train_find;
```

The train functions use the entity's local time, `ltime`, which the engine advances as part of pusher physics. `func_train_find()` locates the initial route entity by target name, places the train at that entity's origin minus the train's `mins`, and assigns its next `target`. A train without a target name automatically schedules `train_next()`; a named train waits for activation through `train_use()` after initialization.

The `train_next()` function in `plats.qc` resolves the next route entity and calculates movement to its position:

```c
void() train_next =
{
    local entity    targ;

    targ = find (world, targetname, self.target);
    self.target = targ.target;
    if (!self.target)
        objerror ("train_next: no next target");
    if (targ.wait)
        self.wait = targ.wait;
    else
        self.wait = 0;
    sound (self, CHAN_VOICE, self.noise1, 1, ATTN_NORM);
    SUB_CalcMove (targ.origin - self.mins, self.speed, train_wait);
};
```

`SUB_CalcMove()` in `subs.qc` establishes velocity and a scheduled function that completes the movement, then invokes `train_wait()`. After the applicable wait, `train_wait()` schedules `train_next()` again. This is a different form of movement along a map-defined route from the Knight's patrol behavior in [*Walking and Patrolling*](../anatomy_of_a_monster/walking_and_patrolling.md): the moving destination does not call `movetogoal()` or depend on touching patrol points.

The player's teleporter is a `trigger_teleport` entity. Its touch callback, `teleport_touch()` in `triggers.qc`, resolves the destination using these statements:

```c
t = find (world, targetname, self.target);
if (!t)
    objerror ("couldn't find target");
```

The lookup does not require the destination to have the classname `info_teleport_destination`. The moving train can therefore be identified through its target name and used as the destination. The destination's current origin determines where teleportation takes place, so entering the same teleporter at different times can produce different results. As we will see, teleportation creates a temporary trigger at that position to damage overlapping entities.

The released END map source contains a `misc_teleporttrain` entity with target name `t33`, initial target `t32` and a speed of 200 units per second.

A `trigger_once` entity targets `t33`, allowing the player to initiate the train's movement. A separate `trigger_teleport` entity also targets `t33`, but uses the train as its teleport destination.

The train follows a route defined by `path_corner` entities. It begins at `t32`, proceeds through `t3` to `t12`, and then enters a repeating circuit from `t13` through `t31`. The final route point, `t31`, targets `t13`.

One segment of this circuit passes through Shub-Niggurath's nominal bounding box:

| Entity | Map origin |
| --- | --- |
| `t20` | `'-784 2344 136'` |
| `t21` | `'-728 1816 136'` |
| `monster_oldone` | `'-752 2032 80'` |

The train functions position the entity at each route point's origin minus the train's minimum bounds. In the engine, the default bounds assigned to alias models have minimum components of -16, producing an offset of `'16 16 16'` from the route coordinates.

Taking this offset into account, the segment from `t20` to `t21` still passes through the monster's nominal bounding box in all three dimensions.

The route therefore supplies the spatial arrangement needed to defeat the boss. By entering the teleporter while its destination is sufficiently close to Shub-Niggurath, the player can cause a temporary teleport damage trigger to overlap the monster. The following illustration remains conceptual rather than a measured plan of END.

![Two overhead views comparing a teleport destination outside Shub-Niggurath's bounding box with one inside it, showing the size and position of the teledeath trigger.](/figures/shub-telefrag-geometry.svg)

*Figure: The same teleporter can place its temporary damage trigger outside or inside the monster's bounding box as the destination moves. The nominal horizontal bounds use the QuakeC values; positions are illustrative, and vertical overlap is assumed. This is not a plan of END.*

### Killing Shub-Niggurath by Teleportation

Telefragging is the damage mechanism used when another entity occupies a teleport destination. Shub-Niggurath has no special function for detecting teleportation. Instead, the encounter uses the implementation in `triggers.qc` to inflict damage through the shared combat logic.

#### Creating a Temporary Trigger

When a living player contacts an eligible teleporter, `teleport_touch()` fires its targets, resolves the destination and produces teleportation effects. It then calls `spawn_tdeath()` before moving the player to the destination with `setorigin()`.

The `spawn_tdeath()` function in `triggers.qc` creates the entity responsible for inflicting damage:

```c
void(vector org, entity death_owner) spawn_tdeath =
{
local entity    death;

    death = spawn();
    death.classname = "teledeath";
    death.movetype = MOVETYPE_NONE;
    death.solid = SOLID_TRIGGER;
    death.angles = '0 0 0';
    setsize (death, death_owner.mins - '1 1 1', death_owner.maxs + '1 1 1');
    setorigin (death, org);
    death.touch = tdeath_touch;
    death.nextthink = time + 0.2;
    death.think = SUB_Remove;
    death.owner = death_owner;

    force_retouch = 2;        // make sure even still objects get hit
};
```

The temporary entity has a bounding box derived from the teleporting entity's bounds, expanded by one unit in each direction. For a player using the standard hull (`VEC_HULL_MIN` and `VEC_HULL_MAX` in `defs.qc`), this gives horizontal dimensions of 34 by 34 units. It is positioned at the destination, registers `tdeath_touch()` as its touch callback, and retains a reference to the teleporting entity as its owner. It schedules removal after 0.2 seconds.

This entity is a trigger, not a projectile. It does not travel toward the boss. Instead, its touch callback is invoked if another entity's bounds overlap its trigger volume.

#### Detecting Contact

The final assignment, `force_retouch = 2`, is important because the destination may already be occupied by a stationary entity. Merely creating the trigger does not immediately invoke its touch callback: the engine's `PF_setorigin()` in `pr_cmds.c` relinks an entity with trigger contact testing disabled.

In the engine source, `SV_Physics()` in `sv_phys.c` checks `force_retouch` while iterating through the entities:

```c
if (pr_global_struct->force_retouch)
{
    SV_LinkEdict (ent, true);    // force retouch even for stationary
}
```

`SV_LinkEdict()` in `world.c` updates the entity's spatial links and, with trigger testing enabled, calls `SV_TouchLinks()` to examine overlapping triggers. The latter function checks absolute bounding box extents and invokes the trigger's touch callback, with `self` identifying the trigger and `other` identifying the contacting entity. The engine expands ordinary absolute bounds by an additional unit in each direction, so actual contact testing uses slightly larger bounds than the nominal volumes shown in the illustration. `SV_Physics()` decrements `force_retouch` at the end of a physics pass.

This allows the temporary trigger to detect Shub-Niggurath even if she does not move. The exact physics pass in which the callback executes depends on the order of entity processing and other contact events.

#### Applying Fatal Damage

The first condition in `tdeath_touch()` prevents the trigger from damaging its own owner. There are additional branches for contact with players, but Shub-Niggurath is handled by the final condition in the function, shown here from `triggers.qc`:

```c
if (other.health)
{
    T_Damage (other, self, self, 50000);
}
```

Both the attacker and inflictor arguments identify the temporary trigger, not the teleporting player. The requested damage of 50,000 exceeds the boss's initial health of 40,000. Under the ordinary initialization conditions, the shared damage-processing function therefore invokes `Killed()`.

Shub-Niggurath has `MOVETYPE_STEP`, so `Killed()` in `combat.qc` follows its ordinary death path rather than the early branch for pushers and nonmoving entities. It clamps the remaining health to no less than -99, sets `enemy` to the attacker, disables further damage, replaces the touch callback with `SUB_Null`, invokes `monster_death_use()`, and calls the registered death callback. See [*Dying*](../anatomy_of_a_monster/dying.md) for the shared implementation. Here, the callback is `finale_1()`.

```mermaid
flowchart TD
    accTitle: Fatal damage at the teleport destination
    accDescr: Teleportation creates a temporary trigger. A subsequent engine contact event calls tdeath_touch, which invokes T_Damage, Killed and finale_1.
    A["teleport_touch() — triggers.qc"] --> B["spawn_tdeath()"]
    B --> C["Create teledeath; set force_retouch = 2"]
    C ==>|Subsequent engine contact event| D["SV_TouchLinks() — world.c"]
    D -->|touch callback| E["tdeath_touch() — triggers.qc"]
    E --> F["T_Damage() — 50000 damage"]
    F --> G["Killed() — combat.qc"]
    G -->|th_die| H["finale_1() — oldone.qc"]
```

*Figure: The telefrag execution path when the temporary trigger overlaps Shub-Niggurath. Thin solid arrows denote immediate calls or in-function operations; the thick arrow denotes a subsequent engine contact event. The player relocation and other branches are omitted.*

There is no condition in `T_Damage()` or `finale_1()` requiring a telefrag. Sufficient ordinary damage would enter the same fatal-damage path. The encounter uses an existing mechanism with a damage value large enough to kill the monster in one operation.

### The Finale

Shub-Niggurath's death callback initiates a sequence involving the monster, the player entities and a newly created timer entity. Four ordinary functions in `oldone.qc` coordinate the finale: `finale_1()` through `finale_4()`.

#### Beginning the Finale

The first function, `finale_1()`, establishes an intermission and sets `intermission_exittime` to `time + 10000000`, effectively preventing normal exit. It locates an `info_intermission` entity, removes the `misc_teleporttrain`, and sends a `SVC_FINALE` message with an empty string to the clients.

The function moves each player to the intermission position, establishes their viewing orientation, hides their model, and disables damage, solidity and movement. `PlayerPreThink()` in `client.qc` now invokes `IntermissionThink()` and returns; `PlayerPostThink()` returns because the view offset is zero. The client handles `svc_finale` in the engine's `cl_parse.c` by entering its finale presentation mode and displaying the supplied string.

At the end of `finale_1()`, the function creates a separate entity to schedule the next operation. The following statements are from `oldone.qc`:

```c
timer = spawn();
timer.nextthink = time + 1;
timer.think = finale_2;
```

One second later, the engine invokes `finale_2()` with the timer as `self`. The function uses `shub.origin` to position a teleportation effect, plays a sound on the monster, and schedules `finale_3()` on the timer two seconds later. This is a presentation effect, not a second teleportation of the player.

#### Initiating the Death Behavior

The `finale_3()` function in `oldone.qc` transfers control of the death presentation back to the monster:

```c
void() finale_3 =
{
    // start shub thrashing wildly
    shub.think = old_thrash1;
    sound (shub, CHAN_VOICE, "boss2/death.wav", 1, ATTN_NORM);
    lightstyle(0, "abcdefghijklmlkjihgfedcb");
};
```

The assignment changes `shub.think`, not the timer's `think`. It also leaves `shub.nextthink` unchanged. Shub-Niggurath has continued executing the idle sequence during the intervening interval, so the next scheduled invocation on the monster will execute `old_thrash1()` instead of the previously scheduled idle state function. No immediate call to `old_thrash1()` occurs here.

The resulting behavior sequence contains 20 state functions. In addition to advancing the animation, most modify light style zero, changing the brightness of the surfaces associated with that style. The fifteenth state function, shown below from `oldone.qc`, controls repetition:

```c
void() old_thrash15       =[      $shake15, old_thrash16      ] {lightstyle(0, "m");
self.cnt = self.cnt + 1;
if (self.cnt != 3)
    self.think = old_thrash1;
};
```

Assuming `cnt` is initially zero, the first 15 state functions execute three times. On the third visit to `old_thrash15()`, its default continuation is retained, allowing the sequence to continue through state functions 16–20. The final state function immediately calls `finale_4()` with Shub-Niggurath as `self`.

![The twenty animation frames of Shub-Niggurath's thrashing animation sequence.](/figures/oldone/shake_sheet.png)

*Figure: The twenty animation frames of Shub-Niggurath's thrashing animation sequence. The corresponding behavior sequence executes its first fifteen state functions three times before continuing through the remaining five.*

![Animated preview of Shub-Niggurath's thrashing animation sequence.](/figures/oldone/shake.gif)

*Figure: Animated preview of Shub-Niggurath's thrashing animation sequence. This preview shows the complete model animation sequence without the repetitions, lighting changes and gibbing effects implemented by the finale.*


```mermaid
flowchart TD
    accTitle: Scheduled stages of Shub-Niggurath's finale
    accDescr: The death callback creates a timer, which executes finale_2 and finale_3, then changes the boss's scheduled continuation to the thrashing sequence. The final state calls finale_4.
    A["finale_1() — boss context"] -->|creates| B["Timer entity"]
    B -.->|1 second| C["finale_2() — timer context"]
    C -.->|2 seconds| D["finale_3() — timer context"]
    D -->|assign shub.think| E["Boss continuation replaced"]
    E -.->|existing nextthink| F["old_thrash1() — boss context"]
    F -.-> G["old_thrash15(): increment cnt"]
    G -.->|cnt != 3| F
    G -.->|cnt == 3; via states 16–19| H["old_thrash20()"]
    H --> I["finale_4() — boss context"]
```

*Figure: The finale progresses through scheduled functions belonging to two entities. Dashed arrows indicate scheduled execution; solid arrows indicate immediate calls or the labeled entity creation and field assignment. The intermediate idle states and most visual operations are omitted.*

#### Completing the Finale

The last function, `finale_4()`, plays the final death sound and produces a large number of gibs. It saves the monster's origin and iterates over x and y offsets from -64 to 64 in increments of 32, at two z offsets (16 and 112). At each of the 50 positions, it temporarily changes `self.origin` and calls `ThrowGib()` with one of three randomly selected models. The shared function uses the current origin to establish each new gib's position.

The function sends another `SVC_FINALE` message, this time containing the concluding game text. It creates a separate entity using the player model, positions it relative to the saved boss origin, removes Shub-Niggurath, changes the music track and restores the normal light style. The visible player model is not a player-controlled entity.

### Monster Kill Accounting

Although `monster_oldone()` increments `total_monsters`, it does not set `FL_MONSTER`. The shared `Killed()` function increments `killed_monsters` only for entities with this flag, and none of the four finale functions explicitly increments the counter. Consequently, in the traced death path with the normal initialization fields, Shub-Niggurath contributes to the total monster count without a corresponding kill increment. Chthon, by comparison, counts his own death explicitly in `boss_death10()`.

The engine transmits the counters during client sign-on and increments the client’s killed-monster statistic on receipt of `svc_killedmonster`. The status bar and intermission statistic code read these client values. Shub-Niggurath’s death path sends no such kill notification, so it does not add a kill to the normal client statistic either. This does not imply that the ordinary monster-count display is visible during the special finale.

This omission was previously reported by the Quake Done Quick Team and documented in the [Quake Info Pool bug list](https://www.quake-info-pool.net/q1/qcfix.htm). A community fix published in 1998 adds the monster counter increment and client notification to `finale_1()`, restoring the operations that are otherwise absent from the boss's death path.[^shub-count]

## Comparing the Boss Monsters

The Knight provides a useful reference for comparing the mechanisms that the two bosses reuse or replace.

| Mechanism | Knight | Chthon | Shub-Niggurath |
| --- | --- | --- | --- |
| Initial behavior | Shared startup functions | External use callback | Scheduled idle sequence |
| Enemy acquisition | Shared monster AI and other events | Activator and player searches | None during idle |
| Attack behavior | Shared attack selection | Repeating attack sequence | None |
| Initial health | 75 | 1 or 3 | 40,000 |
| Ordinary damage | Enabled | Disabled | Enabled |
| Fatal-damage processing | `T_Damage()`, `Killed()` | Direct health reduction | `T_Damage()`, `Killed()` |
| Death behavior | `knight_die()` | Final shock and death sequence | `finale_1()` and subsequent functions |
| Kill accounting | Shared | Explicit at end of death | No increment in traced path |

Neither boss sets `FL_MONSTER` or registers the ordinary collection of behavior callbacks. The absence of these properties does not prevent either entity from using state functions, engine built-in functions or other shared game logic. Chthon replaces ordinary damage processing entirely, whereas Shub-Niggurath uses it to invoke an unconventional death callback.

## Summary

Quake's boss encounters derive much of their behavior from interactions between entities rather than from the shared monster AI. Chthon's repeating attack behavior is interrupted by the lightning event, which directly modifies his health and initiates shock and death behavior sequences. Shub-Niggurath's simple idle behavior is interrupted by a finale that begins when a temporary teleport trigger inflicts fatal damage.

Both encounters use the same entity fields, callbacks and scheduling mechanism examined in the ordinary monsters. Their distinctive behavior comes from how these mechanisms are combined with map-supplied relationships and shared game logic, rather than from more elaborate target acquisition, movement or attack-selection algorithms.


[^maps]: John Romero, *Quake Map Sources Released!*, October 11, 2006 — <https://rome.ro/news/2016/2/14/quake-map-sources-released>.

[^shub-count]: Maddes, *Quake Bugs & Suggestions* — <https://www.quake-info-pool.net/q1/bugs.htm>. See also *QuakeC Fixes*, section "Shub kill count fix" — <https://www.quake-info-pool.net/q1/qcfix.htm>.

