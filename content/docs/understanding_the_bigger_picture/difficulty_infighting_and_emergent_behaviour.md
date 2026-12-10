---
title: "Difficulty, Infighting and Emergent Behavior"
weight: 50
---

# Difficulty, Infighting and Emergent Behavior

On Nightmare difficulty, a Grunt can fire its shotgun twice in quick succession, and a Shambler can deliver an additional burst of lightning. Monsters can also turn against one another. An Ogre's grenade may injure a Knight, causing the Knight to abandon the player and attack the Ogre instead. The surviving monster may eventually resume hunting the player.

We examine how difficulty affects entity placement and the execution of monster behavior, how `T_Damage()` can change a monster's enemy, and how these mechanisms interact with target acquisition, movement, attacks and scheduled thinking to produce encounters that are not explicitly scripted as a whole.

## How Difficulty Works

Quake distinguishes four difficulty levels, represented by the values 0 through 3 of the `skill` console variable. Difficulty influences both the entities present in a level and the game code executed during play.

### Map Entity Placement

Map authors can specify which entities should be excluded at particular difficulty levels using the `spawnflags` entity field. The engine source defines the relevant flags in `server.h`:

```c
#define SPAWNFLAG_NOT_EASY       256
#define SPAWNFLAG_NOT_MEDIUM     512
#define SPAWNFLAG_NOT_HARD       1024
#define SPAWNFLAG_NOT_DEATHMATCH 2048
```

When a server starts a map, `SV_SpawnServer()` in `sv_main.c` rounds and clamps the difficulty to an integer between 0 and 3, stores it in `current_skill`, and updates the `skill` console variable. In `pr_edict.c`, `ED_LoadFromFile()` parses the map entities and, outside deathmatch, applies the following exclusion test before looking up and invoking their spawn functions:

```c
else if ((current_skill == 0 && ((int)ent->v.spawnflags & SPAWNFLAG_NOT_EASY))
    ||   (current_skill == 1 && ((int)ent->v.spawnflags & SPAWNFLAG_NOT_MEDIUM))
    ||   (current_skill >= 2 && ((int)ent->v.spawnflags & SPAWNFLAG_NOT_HARD)) )
{
    ED_Free (ent);
    inhibit++;
    continue;
}
```

An excluded entity does not execute its spawn function. The flags specify when an entity should be absent, not when it should be present.

| Difficulty | `current_skill` | Exclusion flag | Flag value |
|---|---:|---|---:|
| Easy | 0 | `SPAWNFLAG_NOT_EASY` | 256 |
| Normal | 1 | `SPAWNFLAG_NOT_MEDIUM` | 512 |
| Hard | 2 | `SPAWNFLAG_NOT_HARD` | 1024 |
| Nightmare | 3 | `SPAWNFLAG_NOT_HARD` | 1024 |

Hard and Nightmare therefore use the same difficulty-based entity filtering. A map may contain additional monsters, different types of monsters, or fewer resources on Hard than on Normal, but these differences are specified by the map author. The engine does not generate additional monsters merely because the difficulty increases.

For the relationship between map entities, classnames and spawn functions, refer to [*Entities and the Game World*](../the_foundations/entities_and_the_game_world.md).

### Difficulty During Play

The game code maintains its own global variable, `skill`, declared in `defs.qc`. The ordinary QuakeC function `StartFrame()` in `world.qc` reads the console variable:

```c
void() StartFrame =
{
    teamplay = cvar("teamplay");
    skill = cvar("skill");
    framecount = framecount + 1;
};
```

The engine invokes this function at the beginning of `SV_Physics()` in `sv_phys.c`, before processing the individual entities. Difficulty is therefore available to the game code throughout play. For example, `trigger_skill_touch()` in `triggers.qc` can change the console variable using a value specified by the map author.

Changing the console variable during play can influence subsequent decisions in the game code. It does not repeat the map-load filtering or restore entities excluded when the map was loaded.

## How Difficulty Changes Monster Behavior

The direct difficulty checks affecting monsters in the QuakeC source are listed below. Most occur only on Nightmare.

| File | Function | Condition | Effect |
|---|---|---|---|
| `subs.qc` | `SUB_AttackFinished()` | `skill != 3` | Establishes an attack cooldown outside Nightmare. |
| `subs.qc` | `SUB_CheckRefire()` | `skill != 3` (early return) | Permits conditional refire only on Nightmare. |
| `combat.qc` | `T_Damage()` | `skill == 3` | Sets a five-second pain deadline after the pain callback. |
| `shambler.qc` | `sham_magic11()` | `skill == 3` | Adds a lightning damage attempt. |
| `shalrath.qc` | `ShalHome()` | `skill == 3` | Increases homing projectile speed. |
| `boss.qc` | `boss_missile()` | `skill > 1` | Aims ahead of the moving enemy. |
| `boss.qc` | `boss_awake()` | `skill == 0` | Reduces the number of qualifying lightning strikes required. |

*Table: All seven direct conditional checks of `skill` in the QuakeC monster-related game logic. The declaration, assignment and console-variable setting operations are omitted.*

There are no direct difficulty checks in `FindTarget()`, `visible()`, `infront()`, `range()` or `ai_run()`, nor in the ordinary attack-selection probability calculations. These functions can nevertheless produce different results because the conditions under which they execute have changed.

### Attack Cooldowns

The shared helper `SUB_AttackFinished()`, examined in [*Waking Up and Hunting*](../anatomy_of_a_monster/waking_up_and_hunting.md), resets the refire count and establishes an attack cooldown outside Nightmare difficulty. On Nightmare it leaves any existing attack deadline unchanged.

The significance of this mechanism becomes apparent when we compare how different monsters use it.

| Calling function | Purpose | Duration outside Nightmare (seconds) |
|---|---|---:|
| `HuntTarget()` | Beginning to hunt | `1` |
| `CheckAttack()` | Generic missile attack | `2*random()` |
| `SoldierCheckAttack()` | Grunt missile attack | `1 + random()` |
| `OgreCheckAttack()` | Ogre missile attack | `1 + 2*random()` |
| `ShamCheckAttack()` | Shambler missile attack | `2 + 2*random()` |
| `wiz_fast10()` | Scrag, end of missile sequence | `2` |
| `CheckForCharge()` | Death Knight, beginning a charge | `2` |

On Nightmare, omitting the assignment generally allows applicable attacks to become eligible sooner, including the first attack after `HuntTarget()`. It does not guarantee an attack. Range, visibility, attack paths, turning requirements and random choices still apply where the particular attack-selection function uses them. A cooldown can also elapse during an attack behavior sequence; it is not necessarily an additional wait after that sequence ends.

Nor does every attack consult the field. The Knight's generic melee branch in `CheckAttack()` is evaluated before the cooldown check, and the Knight has no missile behavior callback. Removing the assignment therefore does not directly accelerate the Knight's ordinary melee attack selection. See [*Deciding to Attack*](../anatomy_of_a_monster/deciding_to_attack.md) for the ordering of these tests.

The Death Knight illustrates the difference between attack eligibility and attack duration. In `hknight.qc`, `CheckForCharge()` checks `attack_finished`, calls `SUB_AttackFinished(2)`, and immediately invokes `hknight_char_a1()`. Outside Nightmare, the deadline can prevent another charge from being selected until it expires. On Nightmare, the helper leaves the existing deadline unchanged, which can allow another charge to be selected sooner.

The active A charge comprises sixteen state functions with a nominal uninterrupted duration of 1.6 seconds. Its last state function schedules running; none of its states invokes `CheckContinueCharge()`. The latter function is used only by the separate, unentered B charge sequence. It therefore provides no evidence of a difficulty-dependent duration for the active charge. See [*Unusual Monsters*](unusual_monsters.md) for the charge sequence and the ordering of the selection calls.

### Refire

Nightmare difficulty also permits selected attack behavior sequences to repeat without returning to ordinary attack selection.

The implementation of `SUB_CheckRefire()` is examined in [*The Grunt: Shooting at the Player*](../beyond_the_knight/the_grunt_shooting_at_the_player.md). Both the Grunt and the Enforcer use this shared function, but their attack behavior sequences differ in the number of firing operations they perform.

| Monster | Refire check | Replacement continuation | Firing calls with successful refire |
|---|---|---|---:|
| Grunt | `army_atk7()` | `army_atk1()` | 2 instead of 1 |
| Enforcer | `enf_atk14()` | `enf_atk1()` | 4 instead of 2 |

These totals assume that both the original and repeated behavior sequences execute without interruption.

Together, the removal of ordinary attack cooldown assignments and the opportunity to refire can increase the frequency of attacks on Nightmare difficulty. These are separate mechanisms.

### Pain Deadlines

On Nightmare difficulty, shared damage processing establishes a five-second pain deadline after each applicable invocation of a pain callback.

As examined in [*Taking Damage and Feeling Pain*](../anatomy_of_a_monster/taking_damage_and_feeling_pain.md), repeated damage can continually postpone the Knight's next eligible pain response. The monster continues to receive damage, but its behavior is less frequently interrupted by pain sequences.

The effect depends on how a particular monster uses `pain_finished`.

| Monster | Effect of an Unexpired Pain Deadline |
|---|---|
| Knight | Suppresses the initiation of another pain behavior sequence. |
| Shambler | Can suppress the pain behavior sequence after the pain sound has played. |
| Zombie | Can cause a qualifying hit to initiate a knockdown. |

The Zombie is a particularly interesting exception. Nightmare's shared pain deadline can make it more susceptible to certain knockdowns rather than simply suppressing its pain behavior. We examine this interaction in [*The Zombie: Falling Down and Getting Up*](../beyond_the_knight/the_zombie_falling_down_and_getting_up.md).

Nightmare therefore changes a shared timing mechanism, but its consequences depend on the monster-specific pain implementation.

### Monster-Specific Changes

In addition to the shared mechanisms described above, a small number of monsters implement their own difficulty-dependent behavior.

| Monster | Difficulty | Effect |
|---|---|---|
| Shambler | Nightmare | Four lightning discharges instead of three. |
| Vore | Nightmare | Homing projectile speed increases from 250 to 350 units per second. |
| Chthon | Hard and Nightmare | Projectile aiming incorporates the enemy's horizontal velocity. |
| Chthon | Easy | Requires one qualifying lightning strike rather than three. |

The implementations are examined in [*The Shambler: Claws and Lightning*](../beyond_the_knight/the_shambler_claws_and_lightning.md), [*The Vore: Homing Projectiles*](../beyond_the_knight/the_vore_homing_projectiles.md), and [*Boss Monsters*](boss_monsters.md).

These changes affect particular attacks and encounters rather than establishing a general mechanism for scaling monster intelligence.

Ordinary monster health, movement distances, perception rules and attack-selection probabilities are not generally scaled by difficulty. Most of the runtime differences arise from attack eligibility, refire, pain deadlines and the particular monster-specific changes summarized above.


## Monster Infighting

Monster infighting occurs when monsters become enemies of one another through damage processing. It does not require a separate attack implementation. An Ogre and a Knight, for example, can use the same hunting and attack behaviors against one another that they ordinarily use against the player.

### An Accidental Hit

Several monster attacks can damage entities other than the intended enemy. A Grunt's pellet trace can hit another monster, an Enforcer's laser can be intercepted, and an Ogre's grenade can damage nearby entities when it explodes.

Consider an Ogre and a Knight both hunting the player. The Ogre launches a grenade toward the player, but the explosion damages the Knight. In `OgreGrenadeExplode()` in `ogre.qc`, the following call applies radius damage:

```c
T_RadiusDamage (self, self.owner, 40, world);
```

Here `self` is the grenade, while `self.owner` is the Ogre. For an ordinary Knight, `T_RadiusDamage()` calculates damage from the distance between the explosion and the center of the Knight's bounding box, checks that damage is positive, and calls `CanDamage()` before invoking `T_Damage()`.

![Overhead view of an Ogre launching a grenade toward the player. The grenade explodes near a Knight whose bounding box center is 40 units from the explosion; a dashed circle shows the distance of 80 units at which the nominal damage becomes zero.](/figures/ogre-grenade-infighting.svg)

*Figure: An illustrative grenade explosion near a Knight. The dashed circle marks the zero-damage distance for the unmodified 40-point radius-damage calculation, not an unconditional damage boundary. Candidate selection and `CanDamage()` still apply; the geometry is a horizontal slice assuming equal elevations.*

In this example, the corresponding damage call can be expressed as the following conceptual expansion (not original QuakeC):

```c
T_Damage(knight, grenade, ogre, points);
```

The distinction between inflictor and attacker matters here. The grenade delivers the damage, but the Ogre is the attacker and can become the Knight's enemy. See [*The Ogre: Throwing a Grenade*](../beyond_the_knight/the_ogre_throwing_a_grenade.md) for the projectile and radius-damage implementation.

### Changing the Enemy

The enemy reassignment logic in `T_Damage()` was examined in [*Taking Damage and Feeling Pain*](../anatomy_of_a_monster/taking_damage_and_feeling_pain.md).

In this example, the Knight survives the explosion and the Ogre satisfies the conditions for becoming its new enemy. Because the Knight was previously hunting the player, the player is retained in `oldenemy`.

The Knight now has the information necessary to pursue the Ogre using its ordinary monster AI. No separate infighting behavior or successful invocation of `FindTarget()` is required.

### Hunting the Attacker

The enemy reassignment causes `T_Damage()` to invoke `FoundTarget()`, initiating the hunting machinery examined in [*Waking Up and Hunting*](../anatomy_of_a_monster/waking_up_and_hunting.md). Because the new enemy is not a player, no new shared sight signal is published.

The relevant changes to the Knight's entity fields are summarized below.

| Knight entity field | Before the hit | After `HuntTarget()` |
|---|---|---|
| `enemy` | Player | Ogre |
| `oldenemy` | `world` (assumed) | Player |
| `goalentity` | Player | Ogre |
| `think` | Existing continuation | `knight_run1` |
| `nextthink` | Existing scheduled time | `time + 0.1` |

When `FoundTarget()` returns, `T_Damage()` invokes the pain callback if one is registered. If `knight_pain()` initiates a pain behavior sequence, it replaces the continuation established by `HuntTarget()`. The Knight retains the Ogre as its enemy, however, and can hunt it upon returning to running. If the pain callback returns without initiating a sequence, the newly scheduled running behavior remains in place.

Pain suppression on Nightmare does not prevent a change of enemy. Conversely, the absence of a pain response does not mean an existing attack sequence remains uninterrupted: `HuntTarget()` has already changed the continuation.

### Same-Class Exceptions

The classname condition in the retaliation branch prevents monsters of the same classname from selecting one another as enemies through this mechanism, with one explicit exception: the Grunt (`monster_army`).

| Attacker | Damaged monster | Enemy assignment permitted? |
|---|---|---|
| Ogre | Knight | Yes |
| Ogre | Ogre | No |
| Grunt | Grunt | Yes |
| Enforcer | Enforcer | No |
| Death Knight | Knight | Yes |
| Grunt | Enforcer | Yes |

The table assumes the other retaliation conditions are satisfied. The comparison is between classname strings rather than a separate representation of monster factions. Knights and Death Knights have different classnames; the Grunt exception does not extend to the Enforcer.

The classname condition applies after damage has been inflicted. If an Ogre's grenade damages another Ogre, the damaged Ogre may lose health, initiate a pain behavior sequence or die, even though it cannot select the other Ogre as its enemy through this branch. Attack-specific restrictions on damage delivery remain separate from this rule.

### Mutual Infighting and Recovery

An Ogre that damages a Knight does not automatically begin hunting the Knight. Only the damaged entity's enemy is changed by the retaliation branch. If the Knight reaches and damages the Ogre, the Ogre can then process a separate change of enemy, retaining its own player enemy in `oldenemy`.

```mermaid
flowchart TB
    accTitle: Independent enemy assignments during infighting
    accDescr: Both monsters initially hunt the player. The Knight changes its enemy to the Ogre after receiving damage. The Ogre changes its enemy to the Knight only after receiving a separate hit.
    subgraph A["Initially"]
        direction TB
        P1[Player]
        O1[Ogre] --> P1
        K1[Knight] --> P1
    end
    subgraph B["After Ogre damages Knight"]
        direction TB
        P2[Player]
        O2[Ogre] --> P2
        K2[Knight] --> O2
    end
    subgraph C["After Knight damages Ogre"]
        direction TB
        P3[Player]
        O3[Ogre] --> K3[Knight]
        K3 --> O3
    end
    A ~~~ B
    B ~~~ C
```

*Figure: Independent enemy assignment during monster infighting. Directed arrows represent `enemy` entity references, not function calls. The Knight retains the player in `oldenemy` after the first hit, and the Ogre does likewise after the second hit. Previous enemy references are omitted from the diagram.*

The monsters continue to use their ordinary attack-selection and damage mechanisms. There is no requirement that the Knight successfully reaches the Ogre or that either monster survives long enough for retaliation to become mutual.

If the Knight eventually kills the Ogre, it can resume hunting the player through the previous-enemy recovery mechanism in `ai_run()`, examined in [*Running and Chasing*](../anatomy_of_a_monster/running_and_chasing.md).

This recovery occurs when the Knight subsequently executes its running logic, rather than at the instant the Ogre dies. The player must still be alive.

From the player's perspective, the Knight has temporarily abandoned its pursuit to fight another monster before returning to its original opponent.

The entire interaction can now be traced across the entities involved:

```mermaid
flowchart LR
    accTitle: Ogre and Knight infighting execution trace
    accDescr: Two-column execution trace connected by matching numbered continuation markers. The Ogre creates a grenade, whose later explosion damages the Knight. Damage processing assigns the Ogre as enemy, schedules hunting, and invokes the pain callback. Later combat may kill the Ogre, after which ai_run can restore the player.

    subgraph P["Grenade Damage and Enemy Reassignment"]
        direction TB

        A["Ogre: OgreFireGrenade()<br/>owner = Ogre"]
        B["Grenade: OgreGrenadeExplode()"]
        C["T_RadiusDamage()"]
        D["T_Damage()<br/>self = Knight after context switch"]
        E["oldenemy = Player<br/>enemy = Ogre"]
        F["FoundTarget()"]
        G["HuntTarget()<br/>goalentity = Ogre<br/>schedule th_run"]
        X(("1"))

        A -->|Later touch or timeout| B
        B --> C
        C --> D
        D -->|Survives and attacker is eligible| E
        E --> F
        F --> G
        G -->|Return to T_Damage| X
    end

    subgraph Q["Infighting and Previous Enemy Recovery"]
        direction TB

        Y(("1"))
        H["T_Damage(): th_pain()<br/>may replace continuation"]
        I["Knight: later running and attacks"]
        J["Ogre dies (assumed outcome)"]
        K["Knight: ai_run()<br/>enemy = oldenemy"]
        L["HuntTarget()<br/>goalentity = Player"]

        Y --> H
        H -.->|Later running, possibly after pain| I
        I -->|Successful combat| J
        J -->|Later enemy-health check| K
        K --> L
    end

    P ~~~ Q

    classDef default fill:#edf4f8,stroke:#285b77,color:#20313d,stroke-width:1.3px;
    classDef connector fill:#ffffff,stroke:#285b77,color:#20313d,stroke-width:1.5px;

    style P fill:none,stroke:#a5b4bf
    style Q fill:none,stroke:#a5b4bf

    linkStyle default stroke:#4c606e,stroke-width:1.5px;
    linkStyle 0,3,6,7,9,10 stroke:#4c606e,stroke-width:3px;
    linkStyle 12 stroke:transparent,fill:none;

    class X,Y connector;
```

*Figure: Illustrative cross-monster interaction trace from an Ogre grenade to recovery of the Knight's previous enemy, read from the left column to the right column using the matching numbered connectors. The left column traces grenade damage and enemy reassignment; the right column traces the pain response, subsequent infighting, and recovery of the previous enemy. Solid thin arrows denote immediate function calls, dashed arrows denote deferred execution through scheduled continuations (intermediate state functions omitted), and thick arrows denote other labeled events, assignments or returns, including the return to `T_Damage()` across the numbered connectors. The trace assumes the Knight survives and eventually kills the Ogre while the player remains alive.*

The retaliation and recovery branches contain no difficulty checks. Difficulty can still affect the participants, frequency of attacks, damage delivered and interruptions to attack behavior sequences. The same infighting rules can therefore produce different outcomes on Hard and Nightmare.

## Emergent Monster Behavior

The Ogre and Knight example is not implemented as a complete encounter in the game code. It arises from the interaction of several independently executing entities. The same mechanisms can involve additional monsters, redirect attacks and change the order in which subsequent events occur.

### Shared Sight Signals

Suppose a Grunt notices the player while the Ogre and Knight are still standing. `FoundTarget()` establishes the Grunt as `sight_entity` and records the current time in `sight_entity_time`. As examined in [*Finding an Enemy*](../anatomy_of_a_monster/finding_an_enemy.md) and [*Waking Up and Hunting*](../anatomy_of_a_monster/waking_up_and_hunting.md), another monster executing `FindTarget()` can consider this sight entity rather than obtaining a candidate through `checkclient()`.

The signal must satisfy the test `sight_entity_time >= time - 0.1`, the receiving monster's spawn flags must permit its use, and the candidate must satisfy the applicable eligibility and spatial tests. If the Knight thereby acquires the player, it becomes the new sight entity. The Ogre can then consider the Knight. One monster's acquisition of an enemy can thus contribute to another's, without a function explicitly alerting the entire room.

The shared sight signal is a single global entity reference and timestamp. A new signal replaces the old one. Which signal a monster examines depends on when it executes `FindTarget()`. Nor does the signal propagate monster infighting in the same way: `FoundTarget()` does not establish a new signal for a monster enemy, and `FindTarget()` requires a non-player candidate to resolve to a player through its `enemy` field. A monster may instead become involved in an existing fight by receiving damage from one of the participants.

### Geometry and Timing

A monster can see the player through another monster because `visible()` uses a line trace with the second-to-last argument set to `TRUE`. The Ogre's attack path test in `OgreCheckAttack()` uses `FALSE`, allowing another monster to obstruct the attack path. Even when the path is clear during attack selection, an obstruction can move into it before the attack delivers damage. Movement attempts can also be obstructed, and a dying monster may eventually cease to obstruct movement when its solidity changes.

The relevant geometry is the geometry at the time of each test or collision, not the geometry when the encounter began.

Timing is equally important. Suppose a Knight already hunting an Ogre damages it during its grenade attack. If the hit initiates a pain behavior sequence before `ogre_nail4()` executes, the scheduled grenade launch can be interrupted. If the damage arrives after `OgreFireGrenade()` has executed, the grenade already exists as a separate entity. Its movement, touch callback and scheduled explosion do not depend on the Ogre completing the attack sequence.

![Two timelines compare an Ogre attack interrupted by a pain response before ogre_nail4 with an interruption after ogre_nail4. Only in the second case does a grenade exist and continue toward its explosion.](/figures/ogre-interruption-timing.svg)

*Figure: Two illustrative event orderings during an Ogre grenade attack. Both assume a nonfatal hit initiates a pain behavior sequence that replaces the attack's continuation. The horizontal axis represents relative event order, not measured time. In the second case, the grenade remains active independently of the Ogre's pain behavior.*

On Nightmare, an unexpired pain deadline may prevent that interruption, allowing the launch to occur. A change of enemy can also replace the scheduled continuation independently of the pain response. The timing mechanisms discussed in [*Thinking, Time and Animation*](../the_foundations/thinking_time_and_animation.md) therefore affect not just a monster's own behavior but also its interactions with other entities.

### Random Decisions

Random choices introduce additional variation. The Grunt's attack-selection probability and shot spread, the Knight's damage and pain sequence selection, and random choices made during local directional search can affect when and where monsters attack and which entities receive damage. A different pain behavior sequence may change a monster's position or the time at which it next attacks. Those differences can affect the movement or attack decisions of nearby monsters.

Randomness is not necessary for emergent behavior. The retaliation branch itself is deterministic given its inputs, but the events that cause it to execute can vary with geometry, timing and earlier decisions.

### An Encounter Across Difficulty Levels

We can extend the Ogre–Knight interaction with the Grunt's initial target acquisition. The following is one possible trace on Hard, assuming the player survives and the Knight eventually defeats the Ogre:

| Event | Relevant function | Consequence |
|---|---|---|
| Grunt notices player | `FindTarget()` | Player acquired. |
| Grunt becomes alerted | `FoundTarget()` | Shared sight signal established. |
| Knight and Ogre become alerted | `FindTarget()` | Player acquired indirectly, if tests succeed. |
| Ogre launches grenade | `OgreFireGrenade()` | Separate projectile entity created. |
| Knight receives explosion damage | `T_Damage()` | Ogre becomes enemy; player retained. |
| Knight damages Ogre | `T_Damage()` | Ogre may also change enemy. |
| Ogre dies | `Killed()` | Knight's current enemy is dead. |
| Knight resumes hunting | `ai_run()` | Player restored as enemy. |

On Nightmare, the map can have precisely the same entity placement. The Grunt may attack sooner and refire, the Ogre can become eligible to launch its grenade sooner, and either participant's pain response may be suppressed. A grenade may then explode in a different position or at a different time. The Knight may receive damage earlier, later, or not at all. The sequence of enemy assignments can change even though the rules governing those assignments have not changed.

The larger pattern of behavior is a consequence of the shared sight signal, scheduled thinking, movement and collision, attack selection, damage processing and recovery of a previous enemy. There is no dedicated function directing the group of monsters through this sequence. This differs from the explicitly scripted elements of Chthon's encounter examined in [*Boss Monsters*](boss_monsters.md), although scripted and emergent behavior can coexist within a map.

## Summary

Difficulty changes the entities that are present when a map is loaded and modifies a small number of operations in the game code. Most shared monster AI remains unchanged. Nightmare primarily affects attack cooldowns, refire, pain deadlines and selected monster-specific attacks.

Monster infighting arises when `T_Damage()` assigns an attacker as the damaged monster's enemy. The ordinary hunting and attack behaviors implement the resulting combat, and `ai_run()` can subsequently restore a living previous enemy. These mechanisms, together with shared sight signals, independently executing entities, geometry, timing and random choices, produce encounters that are not explicitly implemented as complete sequences of events.
