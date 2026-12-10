---
title: "Taking Damage and Feeling Pain"
weight: 190
---

# Taking Damage and Feeling Pain

A hit can awaken an idle Knight, provoke it into attacking another monster, or interrupt a sword swing. On other occasions, the Knight continues its current behavior despite losing health.

These effects arise from three separate operations: applying damage, assigning an enemy, and responding to pain. We will trace the shared function `T_Damage()` in `combat.qc` and the Knight's pain callback, `knight_pain()` in `knight.qc`, concentrating on hits that the Knight survives. Fatal damage is examined in [*Dying*](dying.md).

## Receiving Damage

`T_Damage()` is the shared damage-processing function used by weapons, environmental hazards and other game logic. It accepts four arguments:

| Argument | Description |
| --- | --- |
| `targ` | The entity receiving damage. |
| `inflictor` | The entity directly responsible for delivering the damage. |
| `attacker` | The entity credited with causing the damage. |
| `damage` | The requested amount of damage, before adjustments made by this function. |

For a projectile, the attacker and inflictor can be distinct. For example, the touch callback `spike_touch()` in `weapons.qc` includes the following call when an ordinary nail hits a damageable entity:

```c
T_Damage (other, self, self.owner, 9);
```

If a player's nail hits a Knight, `other` is the Knight, `self` is the nail, and `self.owner` is the player. The requested damage is nine. The distinction matters because the Knight may become hostile toward the attacker (the player), not the inflictor (the nail).

## Applying Damage

The complete implementation of `T_Damage()` is presented in three consecutive portions in this chapter, beginning with the calculation and application of damage. The three listings together form the complete function.

```c
void(entity targ, entity inflictor, entity attacker, float damage) T_Damage=
{
    local vector dir;
    local entity oldself;
    local float  save;
    local float  take;

    if (!targ.takedamage)
        return;

// used by buttons and triggers to set activator for target firing
    damage_attacker = attacker;

// check for quad damage powerup on the attacker
    if (attacker.super_damage_finished > time)
        damage = damage * 4;

// save damage based on the target's armor level
    save = ceil(targ.armortype*damage);
    if (save >= targ.armorvalue)
    {
        save = targ.armorvalue;
        targ.armortype = 0; // lost all armor
        targ.items = targ.items - (targ.items & (IT_ARMOR1 | IT_ARMOR2 | IT_ARMOR3));
    }
    targ.armorvalue = targ.armorvalue - save;
    take = ceil(damage-save);

// add to the damage total for clients, which will be sent as a single
// message at the end of the frame
// FIXME: remove after combining shotgun blasts?
    if (targ.flags & FL_CLIENT)
    {
        targ.dmg_take = targ.dmg_take + take;
        targ.dmg_save = targ.dmg_save + save;
        targ.dmg_inflictor = inflictor;
    }

// figure momentum add
    if ( (inflictor != world) && (targ.movetype == MOVETYPE_WALK) )
    {
        dir = targ.origin - (inflictor.absmin + inflictor.absmax) * 0.5;
        dir = normalize(dir);
        targ.velocity = targ.velocity + dir*damage*8;
    }

// check for godmode or invincibility
    if (targ.flags & FL_GODMODE)
        return;
    if (targ.invincible_finished >= time)
    {
        if (self.invincible_sound < time)
        {
            sound (targ, CHAN_ITEM, "items/protect3.wav", 1, ATTN_NORM);
            self.invincible_sound = time + 2;
        }
        return;
    }

// team play damage avoidance
    if ( (teamplay == 1) && (targ.team > 0)&&(targ.team == attacker.team) )
        return;

// do the damage
    targ.health = targ.health - take;

    if (targ.health <= 0)
    {
        Killed (targ, attacker);
        return;
    }
```

The function serves multiple kinds of entities. The following table summarizes its operations in source order, focusing on the implications for an ordinary Knight.

| Operation | Effect on an ordinary Knight |
| --- | --- |
| Check `takedamage` | An initialized Knight has `DAMAGE_AIM`, so it passes the test. |
| Record `damage_attacker` | Establishes a shared global used by other game logic. |
| Check the attacker's Quad Damage deadline | Multiplies the requested damage by four if Quad Damage is active. |
| Calculate armor absorption (`save`) and update armor fields | An ordinary Knight has no armor to absorb damage. |
| Calculate `take` | Rounds up the remaining damage using `ceil(damage-save)`. |
| Accumulate client damage information | Skipped because the Knight does not have `FL_CLIENT`. |
| Add momentum | Skipped because the Knight uses `MOVETYPE_STEP`. |
| Check godmode and invincibility | Can return before health is reduced; these protections are not ordinarily present on the Knight. |
| Check teamplay damage avoidance | Can return for matching positive team numbers when `teamplay == 1`; not normally relevant to the Knight. |
| Subtract health | Subtracts `take` from `health`. |
| Check for death | Calls `Killed()` and returns if health is zero or less. |

For an ordinary unarmored Knight, `take` is the rounded-up requested damage after any Quad Damage multiplication. A nail delivering nine points of damage reduces its initial health from 75 to 66, assuming no damage multiplier or protection applies.

Only if the health check is passed does execution reach the surviving-entity response. No ordinary pain callback is invoked on the fatal-damage path.

### Damage and Momentum

The momentum branch requires `MOVETYPE_WALK` and an inflictor other than `world`. Since `monster_knight()` assigns `MOVETYPE_STEP`, this branch does not add velocity to the Knight. Its movement during pain instead comes from explicit movement requests made by its state functions.

## Changing the Entity Context

Monster-specific functions normally operate on `self`, but the entity invoking `T_Damage()` is not necessarily the damaged entity. In the nail example, `self` initially refers to the nail. The next portion of `T_Damage()` saves `self` in `oldself` and temporarily assigns `targ` to `self`. It then considers assigning a new enemy:

```c
// react to the damage
oldself = self;
self = targ;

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

The final portion invokes the registered pain callback when one is present, applies a difficulty-dependent restriction, and restores the original entity context:

```c
if (self.th_pain)
{
    self.th_pain (attacker, take);
// nightmare mode monsters don't go into pain frames often
    if (skill == 3)
        self.pain_finished = time + 5;
}

self = oldself;
```

Recall the registration of the Knight's pain callback in `monster_knight()`:

```c
self.th_pain = knight_pain;
```

The call to `self.th_pain(attacker, take)` immediately invokes `knight_pain()` with the Knight as `self`, allowing it to inspect and modify the Knight's runtime state. Restoring `self` afterward allows the calling function, such as `spike_touch()`, to continue operating on the original entity. It does not undo changes to the Knight's health, enemy or scheduled continuation.

```mermaid
sequenceDiagram
    participant N as spike_touch()
    participant D as T_Damage()
    participant K as Knight entity
    participant P as knight_pain()

    Note over N,D: self = nail
    N->>D: other, self, self.owner, 9
    D->>K: Reduce health

    Note over D: Save self in oldself
    Note over D,K: Set self = targ

    D->>K: Consider enemy reassignment
    D->>P: Invoke pain callback
    Note over P,K: self = Knight
    P->>K: If permitted, invoke first pain state function
    P-->>D: Return

    Note over D: Restore self = oldself
    D-->>N: Return
    Note over N: self = nail
```

*Figure: Damage delivery, temporary change of entity context, and invocation of the Knight's pain callback. Solid arrows indicate immediate calls or entity updates as labeled; dashed return arrows indicate returns from calls, not deferred execution.*

## Becoming Hostile When Damaged

The enemy-selection logic in the second portion of `T_Damage()` provides an alternative route to target acquisition. The damaged entity must survive the hit, have `FL_MONSTER` set, and have an attacker other than `world`, itself or its current enemy. The attacker must also have a different classname, unless the damaged monster is a Grunt (`monster_army`), which is exempt from that restriction.

The following flowchart expands all of the conditions governing the assignment of an attacker as the new enemy, including the exception for Grunts and the preservation of a previous player enemy.

```mermaid
flowchart LR
    subgraph P["Enemy Reassignment Eligibility"]
        direction TB

        A["Surviving entity response"]
        B{"self.flags & FL_MONSTER?"}
        C{"attacker != world?"}
        D{"self != attacker?"}
        E{"attacker != self.enemy?"}
        P1["Proceed to pain<br/>callback check"]
        X(("1"))

        A --> B
        B -->|No| P1
        B -->|Yes| C
        C -->|No| P1
        C -->|Yes| D
        D -->|No| P1
        D -->|Yes| E
        E -->|No| P1
        E -->|Yes| X
    end

    subgraph Q["Enemy Selection and Reassignment"]
        direction TB

        Y(("1"))
        F{"self.classname !=<br/>attacker.classname?"}
        G{"self.classname ==<br/>#quot;monster_army#quot;?"}
        H{"self.enemy.classname ==<br/>#quot;player#quot;?"}
        I["self.oldenemy = self.enemy"]
        J["self.enemy = attacker"]
        K["FoundTarget()"]
        P2["Proceed to pain<br/>callback check"]

        Y --> F
        F -->|Yes| H
        F -->|No| G
        G -->|No| P2
        G -->|Yes| H
        H -->|Yes| I
        H -->|No| J
        I --> J
        J --> K
        K --> P2
    end

    P ~~~ Q

    classDef default fill:#edf4f8,stroke:#285b77,color:#20313d,stroke-width:1.3px;
    classDef decision fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef terminal fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef connector fill:#ffffff,stroke:#285b77,color:#20313d,stroke-width:1.5px;

    style P fill:none,stroke:#a5b4bf
    style Q fill:none,stroke:#a5b4bf

    linkStyle default stroke:#4c606e,stroke-width:1.5px;
    linkStyle 19 stroke:transparent,fill:none;

    class B,C,D,E,F,G,H decision;
    class P1,P2 terminal;
    class X,Y connector;
```

*Figure: Complete enemy-selection logic for a surviving entity in `T_Damage()`, read from the left column to the right column using the matching numbered connectors. The left column establishes eligibility for enemy reassignment; the right column evaluates classname restrictions, preserves the previous player enemy where applicable, and assigns the new enemy. Solid arrows indicate immediate control flow. Both pain callback check nodes represent the same continuation within `T_Damage()`. Every path proceeds to this check, whether or not the enemy is reassigned.*

### Acquiring or Changing an Enemy

An idle Knight may acquire the player simply by surviving a hit. This path bypasses `FindTarget()` and its ordinary candidate-eligibility, range, direction and visibility tests. An already hostile Knight may instead replace its current enemy with the attacker.

For example, suppose a Knight is pursuing the player when an Ogre's grenade damages it. If it survives and the conditions above are satisfied, the Ogre (the attacker), rather than the grenade (the inflictor), becomes its enemy. This is the basis of monster infighting: the Knight uses its ordinary hunting and attack behaviors against a different opponent.

In either case, `FoundTarget()` in `ai.qc` initiates the same preparations for hunting described in [*Waking Up and Hunting*](waking_up_and_hunting.md), including the call to `HuntTarget()`. Pain handling occurs afterward and may replace the newly scheduled running callback.

## Remembering the Previous Enemy

The enemy-selection code preserves a previous player enemy before assigning the attacker:

```c
if (self.enemy.classname == "player")
    self.oldenemy = self.enemy;
self.enemy = attacker;
```

In the Ogre example, `enemy` now refers to the Ogre and `oldenemy` retains the player. A later switch from one monster enemy to another does not replace this saved player reference. As described in [*Running and Chasing*](running_and_chasing.md), `ai_run()` can restore a living previous enemy when the current enemy dies.

## Deciding Whether to Feel Pain

The Knight's pain callback executes independently of whether damage caused a change of enemy. Its complete implementation in `knight.qc` is:

```c
void(entity attacker, float damage) knight_pain =
{
    local float r;

    if (self.pain_finished > time)
        return;

    r = random();

    sound (self, CHAN_VOICE, "knight/khurt.wav", 1, ATTN_NORM);
    if (r < 0.85)
    {
        knight_pain1 ();
        self.pain_finished = time + 1;
    }
    else
    {
        knight_painb1 ();
        self.pain_finished = time + 1;
    }

};
```

```mermaid
flowchart TD
    A["knight_pain(attacker, damage)"] --> B{"pain_finished > time?"}
    B -->|Yes| X["Return without pain sound<br/>or pain sequence"]
    B -->|No| C["r = random()"]
    C --> D["Request knight/khurt.wav"]
    D --> E{"r < 0.85?"}
    E -->|Yes: nominal 85%| F["Call knight_pain1()"]
    E -->|No: nominal 15%| G["Call knight_painb1()"]
    F --> H["pain_finished = time + 1"]
    G --> H
    H --> I[Return to T_Damage]
```

*Figure: Pain response selection in `knight_pain()`. Arrows represent immediate control flow; the first state function of the chosen sequence establishes its own scheduled continuation.*

The first test compares the pain deadline (`pain_finished`) with the current game time. If the deadline is in the future, the callback returns without requesting a pain sound or initiating a pain sequence. Health reduction and any enemy reassignment have already occurred. The deadline restricts pain behavior, not damage reception or target acquisition.

When the deadline permits a response, the function obtains a random value and requests the sound `knight/khurt.wav` on `CHAN_VOICE`. It immediately invokes `knight_pain1()` with a nominal probability of 85%, or `knight_painb1()` with a nominal probability of 15%, conditional on a pain response being permitted. Neither the supplied damage amount nor the attacker is used in this choice.

Both branches set `pain_finished` to `time + 1`, ordinarily preventing a new pain response for one second. Despite its name, this field does not indicate when the selected animation sequence finishes.

## Performing the Pain Sequences

The two pain behavior sequences differ in duration and movement requests. The durations below assume the ordinary 0.1-second state-function interval and no interruption.

### The Short Pain Sequence

The short sequence consists of three state functions in `knight.qc`:

```c
void() knight_pain1 = [$pain1, knight_pain2 ] {};
void() knight_pain2 = [$pain2, knight_pain3 ] {};
void() knight_pain3 = [$pain3, knight_run1  ] {};
```

All three function bodies are empty. The state functions select animation frames and establish default continuations without making explicit movement requests. The sequence schedules `knight_run1()` to execute approximately 0.3 seconds after entry.

![Figure: The three animation frames of the Knight's short pain animation sequence, $pain1 through $pain3](/figures/knight/pain_sheet.png)

*Figure: The three animation frames of the Knight's short pain animation sequence, `$pain1` through `$pain3`.*

![Figure: Animated preview of the Knight's short pain animation sequence.](/figures/knight/pain.gif)

*Figure: Animated preview of the Knight's short pain animation sequence.*

### The Long Pain Sequence

The long sequence consists of eleven state functions:

```c
void() knight_painb1  = [$painb1,  knight_painb2 ] {ai_painforward(0);};
void() knight_painb2  = [$painb2,  knight_painb3 ] {ai_painforward(3);};
void() knight_painb3  = [$painb3,  knight_painb4 ] {};
void() knight_painb4  = [$painb4,  knight_painb5 ] {};
void() knight_painb5  = [$painb5,  knight_painb6 ] {ai_painforward(2);};
void() knight_painb6  = [$painb6,  knight_painb7 ] {ai_painforward(4);};
void() knight_painb7  = [$painb7,  knight_painb8 ] {ai_painforward(2);};
void() knight_painb8  = [$painb8,  knight_painb9 ] {ai_painforward(5);};
void() knight_painb9  = [$painb9,  knight_painb10] {ai_painforward(5);};
void() knight_painb10 = [$painb10, knight_painb11] {ai_painforward(0);};
void() knight_painb11 = [$painb11, knight_run1   ] {};
```

Eight state functions call `ai_painforward()`, including two calls with a distance of zero. The nonzero requested movement distances sum to 21 game-world units. This is not a guarantee of actual displacement: movement requests may fail, and the behavior sequence can be interrupted.

![Figure: The eleven animation frames of the Knight's long pain animation sequence, $painb1 through $painb11.](/figures/knight/painb_sheet.png)

*Figure: The eleven animation frames of the Knight's long pain animation sequence, `$painb1` through `$painb11`.*

![Figure: Animated preview of the Knight's long pain animation sequence.](/figures/knight/painb.gif)

*Figure: Animated preview of the Knight's long pain animation sequence.*

| Property | Short pain | Long pain |
| --- | --- | --- |
| State functions | 3 | 11 |
| Nominal time until running | 0.3 s | 1.1 s |
| Movement operations | None | 8 calls to `ai_painforward()` (21 units requested in total) |
| Final default continuation | `knight_run1()` | `knight_run1()` |

Neither sequence resumes the behavior it interrupted. Both have a default continuation back into running, and neither invokes the ordinary running logic while progressing through its own state functions.

### Moving During Pain

The shared monster AI function `ai_painforward()` in `ai.qc` consists of one statement:

```c
void(float dist) ai_painforward =
{
    walkmove (self.ideal_yaw, dist);
};
```

Despite the preceding source comment, "stagger back a bit," the function requests movement along the monster's desired yaw (`ideal_yaw`). It does not reverse the yaw, calculate a direction away from the attacker, or explicitly turn the monster. The requested movement direction need not match its current yaw.

![Top-down diagram of desired yaw, current yaw, and the horizontal displacement requested during pain](/figures/knight-pain-movement.png)

*Figure: A top-down view of the movement direction used by `ai_painforward()`. The orange arrow represents the requested horizontal displacement along the desired yaw. The gray-blue arrow represents the Knight's current yaw, which need not be the same. The illustrated angles are arbitrary; the requested position is not necessarily reached.*

As explained in [*Running and Chasing*](running_and_chasing.md), the engine determines whether the requested movement succeeds. Even a zero-distance call to `ai_painforward()` invokes the movement built-in.

## Interrupting an Ongoing Behavior

A pain response interrupts an ongoing behavior by replacing its scheduled continuation, without explicitly canceling or saving the preceding behavior.

Suppose a Knight has just executed `knight_atk5()` during its standing attack. Its scheduled continuation, `knight_atk6()`, would make the first of three melee damage attempts. Before that continuation executes, the current enemy delivers a nonfatal hit, the pain deadline permits a response, and `knight_pain()` selects the short pain sequence.

The immediate call to `knight_pain1()` changes the Knight's `frame` to `$pain1`, its `think` to `knight_pain2`, and its `nextthink` to `time + 0.1`. The previously scheduled `knight_atk6()` is replaced. The remaining damage attempts do not occur in this attack; the pain sequence instead leads back to `knight_run1()`.

## Reconciling Hunting and Pain

Damage-induced enemy reassignment and pain handling can both change the scheduled continuation. They occur in that order within `T_Damage()`.

When a Knight acquires a new enemy, `FoundTarget()` calls `HuntTarget()`, which schedules the registered running behavior callback, `knight_run1()`. If the subsequent pain callback initiates a pain sequence, the first pain state function replaces that continuation. The enemy, movement goal and desired yaw established during target acquisition are retained unless further game logic changes them.

```mermaid
flowchart TD
    A["T_Damage(): nonfatal hit"] --> B{"New enemy accepted?"}
    B -->|Yes| C["FoundTarget() → HuntTarget()<br/>schedule knight_run1"]
    B -->|No| D["Invoke knight_pain()"]
    C --> D
    D --> E{"Pain deadline reached?"}
    E -->|No| F["Return; leave continuation as currently scheduled"]
    E -->|Yes| G["Invoke first pain state function<br/>replace frame, think and nextthink"]
    G -.-> H["Next state function in pain sequence"]
```

*Figure: The two opportunities for damage to replace the Knight's scheduled continuation. Solid arrows indicate immediate control flow; the dashed arrow represents the newly scheduled pain continuation. The running callback scheduled in the new-enemy branch is not necessarily executed.*

A Knight already performing a pain sequence may also acquire a new enemy as a result of damage. In this case `HuntTarget()` can replace the pain continuation with `knight_run1()`. If the pain callback then returns because of its deadline, the running callback remains scheduled.

The two decisions produce four possible outcomes for an ordinary surviving Knight:

| Enemy reassigned by damage | Pain response permitted | Scheduled continuation after processing |
| --- | --- | --- |
| No | No | Existing continuation remains. |
| No | Yes | Next state function of the selected pain sequence. |
| Yes | No | Running behavior callback scheduled by `HuntTarget()`. |
| Yes | Yes | Next state function of the selected pain sequence replaces the running callback. |

Assuming no other event changes the scheduling during these operations, suppressing pain does not necessarily leave the preceding behavior uninterrupted.

## Taking Repeated Damage

The pain deadline and the duration of a pain behavior sequence are independent. On difficulties other than Nightmare, the pain callback establishes a one-second deadline for either sequence.

If uninterrupted, the short sequence returns to running after approximately 0.3 seconds. Further hits can reduce health during the remaining 0.7 seconds without initiating another pain sequence. The long sequence has a nominal duration of 1.1 seconds, so the deadline may expire before the sequence completes. A further hit may then initiate another pain sequence, replacing the existing continuation.

### Pain on Nightmare Difficulty

The final portion of `T_Damage()` applies an additional restriction when `skill == 3` (Nightmare). After the pain callback returns, the shared code assigns `time + 5` to `self.pain_finished`.

This overwrites the Knight's ordinary one-second deadline. Importantly, the assignment takes place even if `knight_pain()` returns without initiating a pain sequence because the existing deadline has not expired.

Consider four nonfatal hits at one-second intervals, with the initial deadline already reached and no other changes to the deadline:

| Hit time | Deadline before hit | Pain response? | Deadline after `T_Damage()` |
| ---: | ---: | --- | ---: |
| 0 s | 0 s or earlier | Yes | 5 s |
| 1 s | 5 s | No | 6 s |
| 2 s | 6 s | No | 7 s |
| 3 s | 7 s | No | 8 s |

Each applicable hit postpones eligibility for another pain response until five seconds after that hit. Thus, sustained nonfatal damage on Nightmare can continually postpone a new pain response, rather than merely limiting responses to one every five seconds. This restriction is implemented in shared game logic; its effect on other monsters depends on how their pain callbacks use `pain_finished`.

## Summary

`T_Damage()` applies health damage before considering enemy reassignment and invoking the pain callback. Damage-induced target acquisition can initiate hunting without `FindTarget()`, while `knight_pain()` independently decides whether to initiate a pain behavior sequence. Either operation can replace the Knight's scheduled continuation, even though the pain deadline restricts only pain behavior.

When the recipient's health becomes nonpositive, `T_Damage()` instead invokes `Killed()`, beginning the death-processing mechanism.

