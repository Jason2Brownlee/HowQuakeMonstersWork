---
title: "Dying"
weight: 210
---

# Dying

A Knight that receives fatal damage can perform either of two normal death animation sequences or break apart into a head and three additional body parts.

Both outcomes begin with shared death processing in `Killed()`. We will examine how the game records the death, changes the monster's physical properties, invokes its death callback, and establishes the behavior of the resulting corpse or gibs.

## Receiving Fatal Damage

In `combat.qc`, `T_Damage()` subtracts the calculated damage, `take`, from the recipient's health.

```c
// do the damage
targ.health = targ.health - take;

if (targ.health <= 0)
{
    Killed (targ, attacker);
    return;
}
```

If the resulting health is zero or negative, `T_Damage()` immediately calls `Killed()` and returns. The remaining damage-processing logic for changing enemies and invoking the pain callback is bypassed. Death can therefore interrupt any living behavior without waiting for its scheduled continuation.

## Handling the Death of an Entity

The shared function `Killed()` in `combat.qc` handles fatal damage before invoking the entity's registered death callback.

```c
void(entity targ, entity attacker) Killed =
{
    local entity oself;

    oself = self;
    self = targ;

    if (self.health < -99)
        self.health = -99;        // don't let sbar look bad if a player

    if (self.movetype == MOVETYPE_PUSH || self.movetype == MOVETYPE_NONE)
    {    // doors, triggers, etc
        self.th_die ();
        self = oself;
        return;
    }

    self.enemy = attacker;

// bump the monster counter
    if (self.flags & FL_MONSTER)
    {
        killed_monsters = killed_monsters + 1;
        WriteByte (MSG_ALL, SVC_KILLEDMONSTER);
    }

    ClientObituary(self, attacker);

    self.takedamage = DAMAGE_NO;
    self.touch = SUB_Null;

    monster_death_use();
    self.th_die ();

    self = oself;
};
```

The function saves the current entity context in `oself` and assigns `targ` to `self`, so the following operations concern the dying entity. It restores the previous value of `self` before returning.

Health is clamped to a minimum of -99. Although the source comment concerns the player's status bar, the limit applies to monsters as well.

Entities with movement types `MOVETYPE_PUSH` or `MOVETYPE_NONE` take an early branch that invokes their death callback directly. The Knight uses `MOVETYPE_STEP`, so it follows the remaining code. Its `enemy` field is assigned the attacker responsible for the fatal damage, which will be used when activating death targets.

```mermaid
flowchart TD
    A["Killed(targ, attacker)"] --> B["Save self; set self = targ"]
    B --> C["Clamp health to a minimum of -99"]
    C --> D{"MOVETYPE_PUSH or MOVETYPE_NONE?"}
    D -->|Yes| E["Invoke self.th_die()"]
    E --> R["Restore self; return"]
    D -->|No| F["Set enemy = attacker"]
    F --> G{"FL_MONSTER set?"}
    G -->|Yes| H["Increment killed_monsters; notify clients"]
    G -->|No| I["ClientObituary()"]
    H --> I
    I --> J["Disable damage and touch handling"]
    J --> K["monster_death_use()"]
    K --> L["Invoke self.th_die()"]
    L --> R
```

*Figure: Control flow within `Killed()`. Solid arrows show execution order, including immediate calls. The early return bypasses the common death-processing path followed by the Knight.*

The Knight's spawn function in `knight.qc` registers its death callback as follows.

```c
self.th_die = knight_die;
```

The assignment establishes the function reference that `Killed()` invokes after shared death processing.

## Counting the Monster as Killed

`Killed()` checks the dying entity's `FL_MONSTER` flag:

```c
// bump the monster counter
if (self.flags & FL_MONSTER)
{
    killed_monsters = killed_monsters + 1;
    WriteByte (MSG_ALL, SVC_KILLEDMONSTER);
}
```

For an initialized Knight, the test succeeds and increments the global `killed_monsters` counter. The `WriteByte()` built-in function sends the `SVC_KILLEDMONSTER` notification to all clients. The kill is recorded before any death animation begins, regardless of whether the attacker is a player or another monster.

## Disabling Damage and Touch Handling

Two assignments in `Killed()` change how the dying entity responds to subsequent interactions.

```c
self.takedamage = DAMAGE_NO;
self.touch = SUB_Null;
```

Setting `takedamage` to `DAMAGE_NO` prevents subsequent calls to `T_Damage()` from applying further damage. A normal Knight corpse cannot later be gibbed through this function.

Replacing the touch callback with `SUB_Null()`, an empty shared function in `subs.qc`, disables the entity's previous touch handling.

Neither assignment changes `solid`. A monster can be non-damageable while still acting as a solid obstruction, as the Knight does during the beginning of its normal death animation.

## Activating Targets on Death

Before invoking the death callback, `Killed()` calls the shared function `monster_death_use()` in `monsters.qc`.

```c
void() monster_death_use =
{
    local entity     ent, otemp, stemp;

// fall to ground
    if (self.flags & FL_FLY)
        self.flags = self.flags - FL_FLY;
    if (self.flags & FL_SWIM)
        self.flags = self.flags - FL_SWIM;

    if (!self.target)
        return;

    activator = self.enemy;
    SUB_UseTargets ();
};
```

The function removes `FL_FLY` and `FL_SWIM` if present, allowing applicable monsters using step movement to fall when unsupported. Neither flag is ordinarily set on the Knight.

If the monster has no `target`, the function returns. Otherwise, it assigns `self.enemy` to the global `activator` and calls `SUB_UseTargets()`. Because `Killed()` has already assigned the attacker to `enemy`, the entity credited with causing the death becomes the activator.

This allows a monster's death to activate other entities in the map, using the same named relationship between `target` and `targetname` that we encountered when studying patrol routes.

### Invoking Use Callbacks

The relevant portion of `SUB_UseTargets()` in `subs.qc` locates entities by target name and invokes their registered use callbacks.

```c
// fire targets
//
if (self.target)
{
    act = activator;
    t = world;
    do
    {
        t = find (t, targetname, self.target);
        if (!t)
        {
            return;
        }
        stemp = self;
        otemp = other;
        self = t;
        other = stemp;
        if (self.use != SUB_Null)
        {
            if (self.use)
                self.use ();
        }
        self = stemp;
        other = otemp;
        activator = act;
    } while ( 1 );
}
```

Starting with `world`, the `find()` built-in function searches for each entity whose `targetname` matches the dying monster's `target`. The loop can activate multiple entities with the same name. During each use callback, `self` identifies the entity being activated, `other` identifies the entity firing the target, and `activator` initially identifies the attacker. The entity context and activator are restored after each callback.

For example, a Knight with `target` set to `exit_door` can activate a door whose `targetname` is `exit_door` when killed by a player.

```mermaid
flowchart TD
    P["Player: attacker"] -->|"Fatal damage"| K["Knight: target = exit_door"]
    K -->|"Sets activator to attacker"| U["SUB_UseTargets()"]
    U -->|"Finds matching targetname"| D["Door: targetname = exit_door"]
    D -->|"Invokes registered callback"| C["Door use callback"]
```

*Figure: A hypothetical death-triggered map event. The player is the attacker and becomes the activator; the Knight supplies the target name. Labeled arrows describe the relationships and operations, rather than a graph consisting exclusively of immediate function calls.*

This example assumes no delay or `killtarget`. If `killtarget` is set, `SUB_UseTargets()` processes that branch and returns rather than reaching this target-firing loop.

### Delaying Activation

If the monster has a nonzero `delay`, `SUB_UseTargets()` creates a temporary entity with classname `DelayedUse` and copies the activator and relevant map-event fields to it. The temporary entity schedules `DelayThink()` for `time + self.delay`.

```c
void() DelayThink =
{
    activator = self.enemy;
    SUB_UseTargets ();
    remove(self);
};
```

When invoked, `DelayThink()` restores the saved activator, calls `SUB_UseTargets()`, and removes the temporary entity. In this case, the entity firing the targets is the temporary entity rather than the dying monster.

Thus, immediate target activation occurs before the death callback, whereas deferred activation with a positive delay occurs afterward. The death behavior does not wait for the delayed event. This assumes the map event does not itself remove or reconfigure the dying monster.

## Choosing How to Die

After `monster_death_use()` returns, `Killed()` invokes the registered death callback. For the Knight, this is `knight_die()` in `knight.qc`.

```c
void() knight_die =
{
// check for gib
    if (self.health < -40)
    {
        sound (self, CHAN_VOICE, "player/udeath.wav", 1, ATTN_NORM);
        ThrowHead ("progs/h_knight.mdl", self.health);
        ThrowGib ("progs/gib1.mdl", self.health);
        ThrowGib ("progs/gib2.mdl", self.health);
        ThrowGib ("progs/gib3.mdl", self.health);
        return;
    }

// regular death
    sound (self, CHAN_VOICE, "knight/kdeath.wav", 1, ATTN_NORM);
    if (random() < 0.5)
        knight_die1 ();
    else
        knight_dieb1 ();
};
```

The decision to gib the Knight depends on its remaining health being strictly below -40, not on the amount of damage exceeding 40. For example, a Knight with 20 health remaining dies normally after 60 points of applied damage, but is gibbed after 61.

In the gibbing branch, the function plays a shared death sound, calls `ThrowHead()` once and `ThrowGib()` three times, and returns. Otherwise, it plays the Knight's normal death sound and randomly selects one of two behavior entry points, each with a nominal probability of one half. The selected state function is invoked immediately.

```mermaid
flowchart TD
    A["knight_die()"] --> B{"Health less than -40?"}
    B -->|Yes| C["Play gibbing sound"]
    C --> D["ThrowHead()"]
    D --> E["ThrowGib() three times"]
    E --> F["Return"]
    B -->|No| G["Play normal death sound"]
    G --> H{"random() less than 0.5?"}
    H -->|Yes| I["Call knight_die1()"]
    H -->|No| J["Call knight_dieb1()"]
    I --> F
    J --> F
```

*Figure: Control flow within the Knight's death callback. Both normal death and gibbing follow the shared death processing in `Killed()`. Arrows show execution order.*

## Playing the Death Animations

The two normal death behavior sequences select ten and eleven animation frames, respectively. The first sequence consists of the following state functions.

```c
void()    knight_die1    =[    $death1,    knight_die2    ] {};
void()    knight_die2    =[    $death2,    knight_die3    ] {};
void()    knight_die3    =[    $death3,    knight_die4    ]
{self.solid = SOLID_NOT;};
void()    knight_die4    =[    $death4,    knight_die5    ] {};
void()    knight_die5    =[    $death5,    knight_die6    ] {};
void()    knight_die6    =[    $death6,    knight_die7    ] {};
void()    knight_die7    =[    $death7,    knight_die8    ] {};
void()    knight_die8    =[    $death8,    knight_die9    ] {};
void()    knight_die9    =[    $death9,    knight_die10] {};
void()    knight_die10=[    $death10,    knight_die10] {};
```

![Figure: The ten animation frames of the Knight's first normal death animation sequence, $death1 through $death10.](/figures/knight/death_sheet.png)

*Figure: The ten animation frames of the Knight's first normal death animation sequence, `$death1` through `$death10`.*

![Figure: Animated preview of the Knight's first normal death animation sequence.](/figures/knight/death.gif)

*Figure: Animated preview of the Knight's first normal death animation sequence.*

The second sequence selects a different set of model poses and contains one additional state function.

```c
void()    knight_dieb1    =[    $deathb1,    knight_dieb2    ] {};
void()    knight_dieb2    =[    $deathb2,    knight_dieb3    ] {};
void()    knight_dieb3    =[    $deathb3,    knight_dieb4    ]
{self.solid = SOLID_NOT;};
void()    knight_dieb4    =[    $deathb4,    knight_dieb5    ] {};
void()    knight_dieb5    =[    $deathb5,    knight_dieb6    ] {};
void()    knight_dieb6    =[    $deathb6,    knight_dieb7    ] {};
void()    knight_dieb7    =[    $deathb7,    knight_dieb8    ] {};
void()    knight_dieb8    =[    $deathb8,    knight_dieb9    ] {};
void()    knight_dieb9    =[    $deathb9,    knight_dieb10] {};
void()    knight_dieb10 = [    $deathb10,    knight_dieb11] {};
void()    knight_dieb11 = [    $deathb11,    knight_dieb11] {};
```

![Figure: The eleven animation frames of the Knight's second normal death animation sequence, $deathb1 through $deathb11.](/figures/knight/deathb_sheet.png)

*Figure: The eleven animation frames of the Knight's second normal death animation sequence, `$deathb1` through `$deathb11`.*

![Figure: Animated preview of the Knight's second normal death animation sequence.](/figures/knight/deathb.gif)

*Figure: Animated preview of the Knight's second normal death animation sequence.*

Both sequences have the same structure: their state functions select animation frames and schedule default continuations, without invoking the shared monster AI functions used by living behaviors. In both sequences, the third state function sets `self.solid` to `SOLID_NOT`, and the final state function schedules itself.

The change in solidity is separate from the earlier change in damage eligibility. Although `Killed()` has already disabled damage and touch handling, the Knight retains its original `SOLID_SLIDEBOX` value through the first two state functions. At the ordinary engine build's nominal 0.1-second state-function interval, the corpse becomes non-solid approximately 0.2 seconds after the first state function executes. Actual invocation times depend on the engine's processing of scheduled thinks.

The collision transition is associated with the third state function, not computed from the model's pose. The Knight ceases to act as an ordinary solid obstruction without changing its original bounding box dimensions.

![Normal death timeline showing both sequences, damage handling, and solidity](/figures/normal-death-timeline.png)

*Figure: Nominal normal-death timeline. Numbers identify the state functions within each sequence. Damage is disabled immediately before the first state function, and solidity changes when the third executes. The final state functions continue to execute after their first invocation, indicated by arrows extending the final animation frames.*

## Remaining as a Corpse

The final state functions have themselves as their default continuations. Rather than terminating scheduled thinking, each repeatedly selects the same animation frame and schedules another invocation of itself. The corpse remains in its final pose, and neither sequence schedules its removal.

### Does a Corpse Continue Thinking?

Recall the state-function implementation from [*Thinking, Time and Animation*](../the_foundations/thinking_time_and_animation.md). The engine's `OP_STATE` instruction updates `think` and `nextthink` even when the animation frame is unchanged. Under ordinary conditions, the final death state function therefore continues to execute at the nominal state-function interval for as long as the corpse remains present and its scheduling is unchanged. These are separate scheduled invocations, not recursive calls.

### The Runtime State of a Corpse

The corpse is still the original Knight entity. Its relevant fields after the final state function has executed are summarized below, assuming no other game logic has modified it.

| Entity field | Value or meaning |
|---|---|
| `health` | Between -40 and zero, inclusive |
| `takedamage` | `DAMAGE_NO` |
| `touch` | `SUB_Null` |
| `solid` | `SOLID_NOT` |
| `movetype` | `MOVETYPE_STEP` |
| `model` | `progs/knight.mdl` |
| `frame` | Final frame of selected death animation sequence |
| `think` | `knight_die10` or `knight_dieb11` |
| `nextthink` | Repeatedly scheduled |

The unchanged movement type means that the engine can still process step physics, including freefall when unsupported. A static animation frame does not imply an immovable entity.

## Gibbing the Knight

Instead of playing either normal death animation sequence, the gibbing branch calls two shared functions defined in `player.qc`: `ThrowHead()` and `ThrowGib()`. A gib represents a separated body part. Here we distinguish the head from the three additional gibs because the functions manage their entities differently.

`ThrowHead()` transforms the original Knight entity into a head. `ThrowGib()` allocates a new entity on each of its three invocations. The result is four body-part entities, only three of which are newly created.

The head uses the Knight-specific model `progs/h_knight.mdl`, precached in `monster_knight()`. The additional gibs use the shared models `progs/gib1.mdl`, `progs/gib2.mdl`, and `progs/gib3.mdl`, precached in `world.qc`.

```mermaid
flowchart TD
    A["Original Knight entity"] -->|"ThrowHead(): modifies existing entity"| B["Original entity now displays head"]
    B -->|"First ThrowGib(): creates entity"| G1["New gib1 entity"]
    B -->|"Second ThrowGib(): creates entity"| G2["New gib2 entity"]
    B -->|"Third ThrowGib(): creates entity"| G3["New gib3 entity"]
    G1 -.->|"Scheduled removal"| R1["SUB_Remove()"]
    G2 -.->|"Scheduled removal"| R2["SUB_Remove()"]
    G3 -.->|"Scheduled removal"| R3["SUB_Remove()"]
```

*Figure: Entity reuse and creation during gibbing. The original Knight entity becomes the head, and three additional entities are created. Labeled solid arrows represent entity modification or creation; dashed arrows represent each new entity's scheduled removal.*

### Throwing the Head

`ThrowHead()` operates on `self`, which still represents the Knight.

```c
void(string gibname, float dm) ThrowHead =
{
    setmodel (self, gibname);
    self.frame = 0;
    self.nextthink = -1;
    self.movetype = MOVETYPE_BOUNCE;
    self.takedamage = DAMAGE_NO;
    self.solid = SOLID_NOT;
    self.view_ofs = '0 0 8';
    setsize (self, '-16 -16 0', '16 16 56');
    self.velocity = VelocityForDamage (dm);
    self.origin_z = self.origin_z - 24;
    self.flags = self.flags - (self.flags & FL_ONGROUND);
    self.avelocity = crandom() * '0 600 0';
};
```

The function replaces the model and selects frame zero. Setting `nextthink` to -1 disables scheduled thinking without clearing the function reference in `think`. Unlike normal death, no subsequent state function is scheduled.

The head uses `MOVETYPE_BOUNCE` and `SOLID_NOT`, and `takedamage` is explicitly set to `DAMAGE_NO`. The function also changes the view offset and bounding box. The original Knight's box extends from -24 to 40 units vertically relative to its origin; the head's box extends from 0 to 56 units, retaining the original horizontal extents. Its origin is lowered by 24 units. These dimensions describe the collision geometry rather than the visible size of the head.

`VelocityForDamage()` supplies the initial velocity. Clearing `FL_ONGROUND` allows the engine to move the head even if the Knight was previously standing on the floor. Angular velocity is set to a random yaw rotation rate between -600 and 600 degrees per second.

There is no call to `spawn()` or `remove()`. The head remains the original entity, with no scheduled removal established by `ThrowHead()`.

### Throwing the Gibs

`ThrowGib()` accepts the same arguments but configures a newly allocated entity.

```c
void(string gibname, float dm) ThrowGib =
{
    local    entity new;

    new = spawn();
    new.origin = self.origin;
    setmodel (new, gibname);
    setsize (new, '0 0 0', '0 0 0');
    new.velocity = VelocityForDamage (dm);
    new.movetype = MOVETYPE_BOUNCE;
    new.solid = SOLID_NOT;
    new.avelocity_x = random()*600;
    new.avelocity_y = random()*600;
    new.avelocity_z = random()*600;
    new.think = SUB_Remove;
    new.ltime = time;
    new.nextthink = time + 10 + random()*10;
    new.frame = 0;
    new.flags = 0;
};
```

The `spawn()` built-in function allocates a new entity with initially zeroed fields (see `ED_Alloc()` and `ED_ClearEdict()` in `pr_edict.c`). Unlike the head, the new gib does not inherit the Knight's behavior callbacks or monster flags. Its `takedamage` field remains zero (`DAMAGE_NO`).

The function assigns the specified model, selects frame zero, and sets a zero-sized bounding box. Like the head, the gib uses `MOVETYPE_BOUNCE` and `SOLID_NOT` and receives an initial velocity from `VelocityForDamage()`. Its angular velocity is randomized independently along all three components.

The gib starts at the current origin of `self`. Since `ThrowHead()` is called first and lowers the original entity's origin, all three additional gibs start at the adjusted origin.

Unlike the head, each additional gib has a scheduled lifetime. Its `think` field references `SUB_Remove()` and its `nextthink` is set to `time + 10 + random()*10`. The scheduled function in `subs.qc` is:

```c
void() SUB_Remove = {remove(self);};
```

When invoked approximately 10 to 20 seconds after creation, the function removes the gib entity. The final comparison table in this chapter summarizes how the head and additional gibs differ from a normal corpse.

## Giving the Body Parts Velocity

Both `ThrowHead()` and `ThrowGib()` call `VelocityForDamage()`, a shared function in `player.qc`. The parameter `dm` receives the Knight's remaining health, not the amount of applied damage.

```c
vector(float dm) VelocityForDamage =
{
    local vector v;

    v_x = 100 * crandom();
    v_y = 100 * crandom();
    v_z = 200 + 100 * random();

    if (dm > -50)
    {
//        dprint ("level 1\n");
        v = v * 0.7;
    }
    else if (dm > -200)
    {
//        dprint ("level 3\n");
        v = v * 2;
    }
    else
        v = v * 10;

    return v;
};
```

The function first constructs a three-dimensional velocity vector. The helper `crandom()` is defined in `weapons.qc`.

```c
float() crandom =
{
    return 2*(random() - 0.5);
};
```

It converts a value from `random()` to a value between -1 and 1. Consequently, the unscaled horizontal components of the velocity vector can range from -100 to 100 game-world units per second, whereas the vertical component ranges from 200 to 300 units per second. The positive vertical component gives the body part an initial upward velocity. Horizontal movement can be in any quadrant of the horizontal plane, though independently sampling the two Cartesian components does not produce a uniformly distributed horizontal direction.

The conditional statements then scale the entire vector. Multiplying a vector by a positive scalar changes its length, and therefore the speed, without changing its direction. Suppose, for illustration, that the random operations produce the vector `(60, -40, 250)`. Multiplying by 0.7 produces `(42, -28, 175)`, whereas multiplying by 2 produces `(120, -80, 500)`.

![Top-down and side views of an example gib velocity vector and its scaled alternatives](/figures/gib-velocity-scaling.png)

*Figure: Scaling a single illustrative velocity vector. The top-down view shows its x and y components, and the side view shows the magnitude of its horizontal component and its z component. All three arrows in each view share a direction. Positive scalar multiplication changes speed, not direction. Actual body parts receive independently generated vectors.*

The function contains three possible velocity multipliers, but the input to this function has already passed through `Killed()`. In the ordinary Knight death path, the health is no lower than -99 and gibbing only occurs below -40. Combining these conditions yields the following table.

| Argument `dm` | Multiplier | Reachable through Knight gibbing? |
|---|---:|---|
| Greater than -50 | 0.7 | Yes, when -50 < health < -40 |
| At most -50 and greater than -200 | 2 | Yes, when -99 ≤ health ≤ -50 |
| At most -200 | 10 | No |

Because `Killed()` clamps health to a minimum of -99, the multiplier of 10 cannot be reached through the ordinary Knight gibbing path.

```mermaid
flowchart TD
    A["VelocityForDamage(dm)"] --> B["Generate randomized velocity vector v"]
    B --> C{"dm greater than -50?"}
    C -->|Yes| D["Multiply v by 0.7"]
    C -->|No| E{"dm greater than -200?"}
    E -->|Yes| F["Multiply v by 2"]
    E -->|No| G["Multiply v by 10 (unreachable through ordinary Knight gibbing)"]
    D --> H["Return v"]
    F --> H
    G --> H
```

*Figure: Control flow of the complete shared `VelocityForDamage()` function. Arrows show execution order. All three branches are shown, with the third marked as unreachable through the ordinary Knight gibbing path.*

## Moving and Bouncing After Death

Once `ThrowHead()` and `ThrowGib()` have configured the body parts, the engine controls their movement. There is no Knight-specific behavior sequence for their flight.

In `sv_phys.c`, `SV_Physics()` dispatches entities with `MOVETYPE_BOUNCE` to `SV_Physics_Toss()`. The engine applies gravity, updates orientation using angular velocity, tests movement for collisions, and adjusts velocity when the body parts strike surfaces. In the ordinary non-`QUAKE2` implementation, a body part can eventually come to rest with `FL_ONGROUND` set.

Scheduled thinking is processed separately from movement. `SV_RunThink()` executes before the on-ground check in `SV_Physics_Toss()`, allowing an additional gib to be removed even after it has come to rest. Conversely, the head can move without a scheduled think function.

### Why Do Non-Solid Body Parts Bounce?

The combination of `MOVETYPE_BOUNCE` and `SOLID_NOT` may seem contradictory. The relevant movement-trace selection in `SV_PushEntity()` is:

```c
if (ent->v.movetype == MOVETYPE_FLYMISSILE)
    trace = SV_Move (ent->v.origin, ent->v.mins, ent->v.maxs, end, MOVE_MISSILE, ent);
else if (ent->v.solid == SOLID_TRIGGER || ent->v.solid == SOLID_NOT)
// only clip against bmodels
    trace = SV_Move (ent->v.origin, ent->v.mins, ent->v.maxs, end, MOVE_NOMONSTERS, ent);
else
    trace = SV_Move (ent->v.origin, ent->v.mins, ent->v.maxs, end, MOVE_NORMAL, ent);
```

For the head and gibs, the engine uses `MOVE_NOMONSTERS` to test their own movement. `SV_ClipToLinks()` in `world.c` excludes linked entities whose solidity is not `SOLID_BSP` from this type of trace, while the trace still considers world geometry.

Thus, a non-solid body part can collide with the floor and suitable solid brush geometry during its own movement without obstructing the movement of players or monsters. Solidity and collision during an entity's own movement are distinct concerns.

## Comparing the Outcomes

The following table compares the original Knight entity after normal death or gibbing with one of the newly created gib entities. It assumes the normal death sequence has reached its final frame and no other game logic has modified or removed the entities.

| Property | Normal corpse | Head | Additional gib |
|---|---|---|---|
| Original entity | Yes | Yes | No |
| Damageable through `T_Damage()` | No | No | No |
| Solidity | `SOLID_NOT` | `SOLID_NOT` | `SOLID_NOT` |
| Movement type | `MOVETYPE_STEP` | `MOVETYPE_BOUNCE` | `MOVETYPE_BOUNCE` |
| Model | Knight | Knight head | Shared gib |
| Animation frame | Final death frame | 0 | 0 |
| Scheduled thinking | Repeats final state function | Disabled | Removal |
| Scheduled removal | None | None | Approximately 10–20 seconds |

## Summary

`Killed()` performs shared death processing: it records the monster's death, disables damage and touch handling, activates applicable map targets, and invokes the registered death callback.

The Knight's death callback either initiates a normal death behavior sequence that leaves a non-solid corpse or uses shared functions to transform the original entity into a head and create three additional gibs. The corpse continues scheduled thinking, the head stops thinking, and the additional gibs schedule their removal. The engine controls their subsequent physical movement.

These death behaviors complete our investigation of the individual mechanisms of the Knight. We bring them together into a model of the complete monster in [*The Complete Knight*](the_complete_knight.md).

