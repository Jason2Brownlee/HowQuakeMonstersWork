---
title: "Waking Up and Hunting"
weight: 110
---

# Waking Up and Hunting

A Knight stands at the end of a corridor. As the player approaches, the Knight notices the player, makes its distinctive sight sound, and begins to run toward them.

Acquiring an enemy and initiating hunting are separate operations. Three ordinary functions in `ai.qc` implement the transition from an established enemy relationship to the running behavior.

| Function | Responsibility |
|---|---|
| `FoundTarget()` | Processes the acquisition of an enemy. |
| `SightSound()` | Plays a monster-specific sight sound. |
| `HuntTarget()` | Establishes the movement goal and schedules the running behavior. |

The Knight has no separate wake-up behavior sequence. Instead, shared monster AI modifies its runtime state and schedules its running behavior.

## Acquiring an Enemy

As we saw in [*Finding an Enemy*](finding_an_enemy.md), `FindTarget()` assigns a player to the monster's `enemy` field through direct or indirect enemy acquisition and then invokes `FoundTarget()`.

Assigning an enemy and initiating hunting are separate operations. Despite its name, `FoundTarget()` does not find an enemy. It assumes that its caller has already established the enemy relationship. Other parts of the game code can therefore reuse the same hunting machinery without invoking `FindTarget()`.

## Processing the Discovery

The `FoundTarget()` function is responsible for responding to the acquisition of an enemy. The complete function is defined in `ai.qc`:

```c
void() FoundTarget =
{
    if (self.enemy.classname == "player")
    {   // let other monsters see this monster for a while
        sight_entity = self;
        sight_entity_time = time;
    }

    self.show_hostile = time + 1;       // wake up other monsters

    SightSound ();
    HuntTarget ();
};
```

The function performs four operations. First, if the enemy is a player, it makes the Knight available as a candidate entity for other monsters. Second, it establishes a hostility deadline. Third, it plays the Knight's sight sound. Finally, it prepares the Knight to hunt its enemy.

```mermaid
flowchart TD
    accTitle: Processing an established enemy in FoundTarget
    accDescr: If the enemy is a player, publish the shared sight signal. In either case set the hostility deadline, call SightSound, then call HuntTarget after SightSound returns.
    A["FoundTarget()"] --> B{"self.enemy.classname<br/>is player?"}
    B -->|Yes| C["sight_entity = self<br/>sight_entity_time = time"]
    B -->|No| D["self.show_hostile = time + 1"]
    C --> D
    D --> E["SightSound()"]
    E -->|After return| F["HuntTarget()"]

    classDef default fill:#edf4f8,stroke:#285b77,color:#20313d,stroke-width:1.3px;
    classDef decision fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef terminal fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef deferred fill:#eaf4f0,stroke:#28665e,color:#20313d,stroke-width:1.3px;
    linkStyle default stroke:#4c606e,stroke-width:1.5px;
    class B decision;
```

*Figure: Execution order within `FoundTarget()`. Solid arrows represent control flow and immediate calls. Only a player enemy causes publication of the shared sight signal.*

These operations take place during the current invocation of `FoundTarget()`, with `self` representing the monster that acquired the enemy. Neither a new animation frame nor a movement request is produced by this function or the functions it calls.

## Establishing Hostility

The assignment `self.show_hostile = time + 1` establishes a hostility deadline one second into the future. The `show_hostile` field contains an absolute game-time value, not a Boolean flag.

When another monster considers the newly alerted Knight as a candidate entity, an unexpired hostility deadline allows it to pass the near-range direction test in `FindTarget()` even if the Knight is not in front of it. The other applicable detection tests must still succeed.

The deadline is independent of the enemy relationship: its expiration does not cause the Knight to abandon its enemy. As we will see in *Running and Chasing*, `ai_run()` also refreshes this deadline while hunting.

## Alerting Other Monsters

The hostility deadline works in conjunction with a mechanism that makes a recently alerted monster available as a candidate entity for other monsters.

### Publishing a Shared Sight Signal

Near the beginning of `ai.qc`, two global variables are declared:

```c
entity  sight_entity;
float   sight_entity_time;
```

If the monster's enemy is a player, `FoundTarget()` assigns `self` to `sight_entity` and the current game time to `sight_entity_time`. Notice that the sight entity is the alerted monster, not its player enemy.

We refer to these two global variables collectively as the *shared sight signal*. Unlike `enemy` and `show_hostile`, they are shared by the game code rather than stored separately for each entity. Publishing the signal makes information available to other monsters; it does not invoke their functions or directly modify their runtime state.

### Examining the Sight Entity

`FindTarget()` may select the sight entity instead of obtaining a player candidate through `checkclient()`. This path is subject to the spawn-flag and timestamp conditions, including a nominal freshness interval of 0.1 seconds. The receiving monster must still perform its applicable detection tests against the sight entity. A recent signal alone is not sufficient to acquire an enemy.

### Propagating Hostility

Consider two Knights, Knight A and Knight B, and a player. Knight A can see the player and successfully acquires the player as its enemy. As part of `FoundTarget()`, Knight A establishes itself as the sight entity.

Knight B cannot see the player directly, but it can see Knight A. If Knight B executes `FindTarget()` while the shared sight signal is sufficiently recent, it may select Knight A as its candidate entity. If the applicable detection tests succeed, Knight B follows Knight A's `enemy` reference to the player and establishes the player as its own enemy.

![Three successive snapshots of the shared sight signal. Knight A acquires the player, Knight B tests A as its candidate, and Knight B acquires the player indirectly and publishes a replacement signal.](/figures/knight-shared-sight-signal.svg)

*Figure: Propagation of the shared sight signal through indirect enemy acquisition. Teal arrows represent entity references, and the dashed blue line represents Knight B's candidate test, not a scheduled continuation. Each panel shows a successive snapshot of the same entities and shared globals. The symbolic publication times `tA` and `tB` need not be different. Knight B replaces the signal when its call to `FoundTarget()` publishes it; the earlier enemy reference of Knight A remains unchanged. This is an illustrative successful sequence, not a measured execution trace.*

The detection tests concern Knight A, not the player who ultimately becomes Knight B's enemy. This is how Knight B can acquire the player without establishing direct line-of-sight visibility to the player.

Knight B then invokes `FoundTarget()` and publishes a new shared sight signal identifying itself. Other monsters may now consider Knight B as a candidate entity. Hostility can propagate in this way without every monster having to detect the player independently.

### A Single Shared Signal

Each publication overwrites the previous values of `sight_entity` and `sight_entity_time`. There is no list of recently alerted monsters or queue of pending alerts. Once Knight B publishes its signal, Knight A is no longer available through the earlier signal.

Execution order therefore matters: the success of indirect enemy acquisition may depend on which monster is identified by the shared sight signal when another monster executes `FindTarget()`.

## Do Monsters Hear Each Other?

To the player, it may appear that monsters hear one another becoming hostile. One monster makes its sight sound and other monsters respond with their own sight sounds.

However, the shared sight signal is not a simulation of hearing. A receiving monster performs detection tests, including a line-of-sight visibility test, against the sight entity. It does not examine sound playback events, calculate sound propagation, or determine whether a sound is audible.

The sight sound and the shared sight signal are separate effects of `FoundTarget()`. Their association creates the appearance of hearing, but the sound itself does not cause this propagation of hostility.

## Playing the Sight Sound

After publishing the shared sight signal when applicable and establishing the hostility deadline, `FoundTarget()` invokes `SightSound()`. This shared function in `ai.qc` selects a monster-specific sound through a series of classname checks. The branch for the Knight is:

```c
else if (self.classname == "monster_knight")
    sound (self, CHAN_VOICE, "knight/ksight.wav", 1, ATTN_NORM);
```

The `sound()` built-in function requests playback of `knight/ksight.wav` on the Knight's voice channel at full volume with normal distance attenuation.

Unlike running or attacking, sight sound selection does not use a registered behavior callback. `SightSound()` contains the monster-specific branches directly in the shared monster AI.

## Preparing to Hunt

The final operation performed by `FoundTarget()` is an immediate call to `HuntTarget()`. This function prepares the monster to pursue its enemy. The complete function is defined in `ai.qc`:

```c
void() HuntTarget =
{
    self.goalentity = self.enemy;
    self.think = self.th_run;
    self.ideal_yaw = vectoyaw(self.enemy.origin - self.origin);
    self.nextthink = time + 0.1;
    SUB_AttackFinished (1); // wait a while before first attack
};
```

```mermaid
flowchart TD
    accTitle: Preparing to hunt and scheduling the running behavior
    accDescr: HuntTarget assigns the movement goal, copies the running callback into think, calculates desired yaw, sets nextthink, and immediately calls SUB_AttackFinished. The engine may later invoke the scheduled running state function.
    A["HuntTarget()"] --> B["self.goalentity = self.enemy"]
    B --> C["self.think = self.th_run"]
    C --> D["Calculate self.ideal_yaw<br/>with vectoyaw()"]
    D --> E["self.nextthink = time + 0.1"]
    E --> F["SUB_AttackFinished(1)"]
    F -->|After return| G["End of HuntTarget()"]
    G -.->|Engine invokes at scheduled time| H["Running behavior entry point<br/>Knight: knight_run1()"]

    classDef default fill:#edf4f8,stroke:#285b77,color:#20313d,stroke-width:1.3px;
    classDef decision fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef terminal fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef deferred fill:#eaf4f0,stroke:#28665e,color:#20313d,stroke-width:1.3px;
    linkStyle default stroke:#4c606e,stroke-width:1.5px;
    class G terminal;
    class H deferred;
```

*Figure: Operations performed by `HuntTarget()`. Solid arrows represent execution order, including the immediate call to `SUB_AttackFinished()`. The dashed arrow represents subsequent engine execution using the schedule established earlier in the function, assuming no intervening interruption. Returning from `HuntTarget()` does not itself invoke the running behavior.*

First, `HuntTarget()` assigns `enemy` to `goalentity`. The enemy identifies the opponent being hunted, whereas the movement goal identifies the entity toward which movement is attempted. For a patrolling monster, the enemy replaces the patrol point as the movement goal. The function does not modify `movetarget`, which retains the current movement target so that the monster can potentially resume its patrol later.

Next, the assignment to `think` selects the registered running behavior callback, `th_run`, as the scheduled function. For the Knight, `th_run` references `knight_run1()`. Assigning this reference does not invoke the function or select a running animation frame. Shared monster AI can thus initiate a monster-specific behavior without directly naming its entry point.

The function then establishes the desired yaw. Subtracting `self.origin` from `self.enemy.origin` produces a vector directed toward the enemy, and `vectoyaw()` converts this vector into a horizontal angle. Assigning the result to `ideal_yaw` does not change the monster's current yaw (`angles_y`) or turn the monster.

Finally, the assignment to `nextthink` establishes the scheduled think time 0.1 seconds into the future. Together, `think` and `nextthink` schedule deferred execution of the running behavior entry point. The last operation is an immediate call to `SUB_AttackFinished(1)` before `HuntTarget()` returns.

### Establishing an Attack Cooldown

The function `SUB_AttackFinished()` is defined in `subs.qc`:

```c
void(float normal) SUB_AttackFinished =
{
    self.cnt = 0;       // refire count for nightmare
    if (skill != 3)
        self.attack_finished = time + normal;
};
```

The function resets `cnt`, the refire count used on Nightmare difficulty. On all other difficulties (`skill != 3`), it sets `attack_finished` to the current game time plus the supplied interval. The call from `HuntTarget()` therefore establishes an attack cooldown ending one second into the future. On Nightmare, the existing value of `attack_finished` is left unchanged.

This deadline does not necessarily delay the monster's first attack. In particular, a Knight may begin an otherwise eligible melee attack during its first running state function. We will examine why in [*Deciding to Attack*](deciding_to_attack.md).

Despite the source comment preceding `SUB_AttackFinished()`, the function does not explicitly set `attack_finished` to zero on Nightmare difficulty. It leaves the existing value unchanged. The refire count, however, is reset on every call. We examine the use of this count in [*The Grunt: Shooting at the Player*](../beyond_the_knight/the_grunt_shooting_at_the_player.md).

## Leaving the Standing or Walking Sequence

When `ai_stand()` or `ai_walk()` successfully acquires an enemy through `FindTarget()`, the call to `HuntTarget()` replaces the default continuation established by the current state function with the running behavior entry point. The shared standing or walking function then returns without performing its remaining logic. The monster need not complete its current behavior sequence before switching to running, and its selected animation frame remains unchanged until a subsequent operation selects another frame.

## Alternative Ways to Wake Up

Ordinary detection is only one way to establish an enemy relationship. Two other mechanisms reuse `FoundTarget()`:

- Map activation: `monster_use()` in `monsters.qc` assigns the player responsible for activation (`activator`) as the enemy and schedules `FoundTarget()` for `time + 0.1`. See [*Creating and Starting a Monster*](creating_and_starting_a_monster.md).
- Damage: under appropriate conditions, `T_Damage()` in `combat.qc` assigns the attacker as the enemy and immediately invokes `FoundTarget()`. The attacker may be another monster, in which case no new shared sight signal is published. A subsequent pain callback may also replace the scheduled running function. See [*Taking Damage and Feeling Pain*](taking_damage_and_feeling_pain.md).

Neither mechanism requires successful execution of `FindTarget()`. All three paths converge on the same shared hunting machinery:

```mermaid
flowchart TD
    accTitle: Three paths to the shared hunting machinery
    accDescr: Successful detection and eligible damage immediately call FoundTarget. Map activation schedules it for time plus 0.1. FoundTarget calls SightSound first and HuntTarget second. HuntTarget schedules the running behavior, knight_run1 for a Knight.
    A["FindTarget()"] -->|Enemy assigned| D["FoundTarget()"]
    B["monster_use()"] -.->|Scheduled for time + 0.1| D
    C["T_Damage()"] -->|Attacker assigned| D
    D -->|First call| E["SightSound()"]
    D -->|Second call| F["HuntTarget()"]
    F -.->|Scheduled for time + 0.1| G["knight_run1()"]

    classDef default fill:#edf4f8,stroke:#285b77,color:#20313d,stroke-width:1.3px;
    classDef decision fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef terminal fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef deferred fill:#eaf4f0,stroke:#28665e,color:#20313d,stroke-width:1.3px;
    linkStyle default stroke:#4c606e,stroke-width:1.5px;
    class G deferred;
```

*Figure: Three mechanisms for initiating hunting after an enemy has been assigned. Solid arrows represent immediate function calls, and dashed arrows represent scheduled continuations invoked by the engine. `FoundTarget()` calls `SightSound()` first and calls `HuntTarget()` only after it returns. The two scheduled delays are relative to the game time of their respective scheduling operations. Eligibility checks and possible interruptions are omitted.*

The initial deferral of `FoundTarget()` during map activation adds a nominal 0.1-second interval before the usual 0.1-second scheduled delay for running. The delays are game-time intervals, not measurements of elapsed real-world time.

`FoundTarget()` can also process the replacement of an existing enemy, not just wake up an idle monster. `HuntTarget()` can be invoked independently, for example when a monster resumes hunting a previous enemy.

## Summary

Assigning an enemy and initiating hunting are separate responsibilities. Ordinary detection, map activation, and damage-induced enemy acquisition all converge on `FoundTarget()`, which processes the enemy relationship, may alert other monsters through the shared sight signal, and calls `HuntTarget()`.

`HuntTarget()` establishes the movement goal and desired yaw and schedules the registered running behavior callback. The engine subsequently invokes this callback (`knight_run1()` for the Knight) when its scheduled think time is reached, unless an intervening event replaces or reschedules it. The running behavior scheduled by `HuntTarget()` is examined in [*Running and Chasing*](running_and_chasing.md).
