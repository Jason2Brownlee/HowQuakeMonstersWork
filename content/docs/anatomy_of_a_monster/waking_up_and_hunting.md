---
title: "Waking Up and Hunting"
weight: 110
---

# Waking Up and Hunting

A Knight stands at the end of a corridor. As the player approaches, the Knight notices the player, makes its distinctive sight sound, and begins to run toward them.

We have already examined how the Knight stands, walks along a patrol route, and attempts to acquire an enemy. We now examine what happens after successful target acquisition.

Three ordinary functions in `ai.qc` implement the transition:

| Function | Responsibility |
|---|---|
| `FoundTarget()` | Processes the acquisition of an enemy. |
| `SightSound()` | Plays a monster-specific sight sound. |
| `HuntTarget()` | Establishes the movement goal and schedules the running behavior. |

The Knight has no separate wake-up behavior sequence. Instead, shared monster AI modifies its runtime state and schedules its running behavior.

## Acquiring an Enemy

As we saw in *Finding an Enemy*, `FindTarget()` assigns a player to the monster's `enemy` field through direct or indirect enemy acquisition and then invokes `FoundTarget()`.

Assigning an enemy and initiating hunting are separate operations. Despite its name, `FoundTarget()` does not find an enemy. It assumes that its caller has already established the enemy relationship. Other parts of the game code can therefore reuse the same hunting machinery without invoking `FindTarget()`.

## Processing the Discovery

The `FoundTarget()` function is responsible for responding to the acquisition of an enemy. The complete function is defined in `ai.qc`:

```c
void() FoundTarget =
{
	if (self.enemy.classname == "player")
	{	// let other monsters see this monster for a while
		sight_entity = self;
		sight_entity_time = time;
	}

	self.show_hostile = time + 1;		// wake up other monsters

	SightSound ();
	HuntTarget ();
};
```

The function performs four operations. First, if the enemy is a player, it makes the Knight available as a candidate entity for other monsters. Second, it establishes a hostility deadline. Third, it plays the Knight's sight sound. Finally, it prepares the Knight to hunt its enemy.

```mermaid
flowchart TD
    A["FoundTarget()"] --> B{"Enemy is a player?"}
    B -->|Yes| C["Set sight_entity and sight_entity_time"]
    B -->|No| D["Set show_hostile to time + 1"]
    C --> D
    D --> E["SightSound()"]
    E -->|"After return"| F["HuntTarget()"]
```

*Figure: Execution order within `FoundTarget()`. The arrows represent progression through the function.*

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
entity	sight_entity;
float	sight_entity_time;
```

If the monster's enemy is a player, `FoundTarget()` assigns `self` to `sight_entity` and the current game time to `sight_entity_time`. Notice that the sight entity is the alerted monster, not its player enemy.

We refer to these two global variables collectively as the *shared sight signal*. Unlike `enemy` and `show_hostile`, they are shared by the game code rather than stored separately for each entity. Publishing the signal makes information available to other monsters; it does not invoke their functions or directly modify their runtime state.

### Examining the Sight Entity

As described in *Finding an Enemy*, `FindTarget()` may select the sight entity instead of obtaining a player candidate through `checkclient()`. This path is subject to the spawn-flag and timestamp conditions, including a nominal freshness interval of 0.1 seconds. The receiving monster must still perform its applicable detection tests against the sight entity. A recent signal alone is not sufficient to acquire an enemy.

### Propagating Hostility

Consider two Knights, Knight A and Knight B, and a player. Knight A can see the player and successfully acquires the player as its enemy. As part of `FoundTarget()`, Knight A establishes itself as the sight entity.

Knight B cannot see the player directly, but it can see Knight A. If Knight B executes `FindTarget()` while the shared sight signal is sufficiently recent, it may select Knight A as its candidate entity. If the applicable detection tests succeed, Knight B follows Knight A's `enemy` reference to the player and establishes the player as its own enemy.

```mermaid
flowchart TD
    subgraph First["1. Direct enemy acquisition"]
        A1["Knight A"] -->|enemy| P1["Player"]
        B1["Knight B"]
    end
    subgraph Second["2. Sight entity examined"]
        B2["Knight B"] -->|candidate| A2["Knight A"]
        A2 -->|enemy| P2["Player"]
    end
    subgraph Third["3. Indirect enemy acquisition"]
        A3["Knight A"] -->|enemy| P3["Player"]
        B3["Knight B"] -->|enemy| P3
    end
    First -->|"sight_entity = A"| Second
    Second -->|"Tests pass; B.enemy = A.enemy"| Third
```

*Figure: Indirect enemy acquisition. Knight B acquires the player by following the enemy reference of Knight A. The labeled arrows within each panel represent entity relationships.*

The detection tests concern Knight A, not the player who ultimately becomes Knight B's enemy. This is how Knight B can acquire the player without establishing direct line-of-sight visibility to the player.

Knight B then invokes `FoundTarget()` and publishes a new shared sight signal identifying itself. Other monsters may now consider Knight B as a candidate entity. Hostility can propagate in this way without every monster having to detect the player independently.

### A Single Shared Signal

Each publication overwrites the previous values of `sight_entity` and `sight_entity_time`. There is no list of recently alerted monsters or queue of pending alerts. Once Knight B publishes its signal, Knight A is no longer available through the earlier signal.

Execution order therefore matters: the success of indirect enemy acquisition may depend on which monster is identified by the shared sight signal when another monster executes `FindTarget()`.

> **🔴 EDITORIAL — EXPERIMENT:** Construct a controlled map in which Knight A can see the player and Knight B can see Knight A, but Knight B cannot see the player. Instrument `FindTarget()` and `FoundTarget()` to verify indirect enemy acquisition. Add a third monster to investigate the effect of execution order on propagation.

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
	SUB_AttackFinished (1);	// wait a while before first attack
};
```

```mermaid
flowchart TD
    A["HuntTarget()"] --> B["Set goalentity = enemy"]
    B --> C["Set think = th_run"]
    C --> D["Calculate ideal_yaw toward enemy"]
    D --> E["Set nextthink = time + 0.1"]
    E --> F["SUB_AttackFinished(1)"]
    F -->|"After return"| G["HuntTarget() returns"]
    G -.->|"Scheduled for time + 0.1"| H["Registered running behavior entry point"]
```

*Figure: Operations performed by `HuntTarget()`. Solid arrows represent execution order, including the immediate call to `SUB_AttackFinished()`. The dashed arrow represents deferred execution of the running behavior entry point, assuming no intervening interruption.*

First, `HuntTarget()` assigns `enemy` to `goalentity`. The enemy identifies the opponent being hunted, whereas the movement goal identifies the entity toward which movement is attempted. For a patrolling monster, the enemy replaces the patrol point as the movement goal. The function does not modify `movetarget`, which retains the current movement target so that the monster can potentially resume its patrol later.

Next, the assignment to `think` selects the registered running behavior callback, `th_run`, as the scheduled function. For the Knight, `th_run` references `knight_run1()`. Assigning this reference does not invoke the function or select a running animation frame. Shared monster AI can thus initiate a monster-specific behavior without directly naming its entry point.

The function then establishes the desired yaw. Subtracting `self.origin` from `self.enemy.origin` produces a vector directed toward the enemy, and `vectoyaw()` converts this vector into a horizontal angle. Assigning the result to `ideal_yaw` does not change the monster's current yaw (`angles_y`) or turn the monster.

Finally, the assignment to `nextthink` establishes the scheduled think time 0.1 seconds into the future. Together, `think` and `nextthink` schedule deferred execution of the running behavior entry point. The last operation is an immediate call to `SUB_AttackFinished(1)` before `HuntTarget()` returns.

### Establishing an Attack Cooldown

The function `SUB_AttackFinished()` is defined in `subs.qc`:

```c
void(float normal) SUB_AttackFinished =
{
	self.cnt = 0;		// refire count for nightmare
	if (skill != 3)
		self.attack_finished = time + normal;
};
```

The function resets `cnt`, the refire count used on Nightmare difficulty. On all other difficulties (`skill != 3`), it sets `attack_finished` to the current game time plus the supplied interval. The call from `HuntTarget()` therefore establishes an attack cooldown ending one second into the future. On Nightmare, the existing value of `attack_finished` is left unchanged.

This deadline does not necessarily delay the monster's first attack. In particular, a Knight may begin an otherwise eligible melee attack during its first running state function. We will examine why in *Deciding to Attack*.

> **🔴 EDITORIAL — EXPERIMENT:** Arrange for a Knight to acquire a player within melee range. Record `attack_finished` and the time of the first attack state function to verify that the initial cooldown does not delay an otherwise eligible melee attack.

## Leaving the Standing or Walking Sequence

When `ai_stand()` or `ai_walk()` successfully acquires an enemy through `FindTarget()`, the call to `HuntTarget()` replaces the default continuation established by the current state function with the running behavior entry point. The shared standing or walking function then returns without performing its remaining logic. The monster need not complete its current behavior sequence before switching to running, and its selected animation frame remains unchanged until a subsequent operation selects another frame.

## Alternative Ways to Wake Up

Ordinary detection is only one way to establish an enemy relationship. Two other mechanisms reuse `FoundTarget()`:

- Map activation: `monster_use()` in `monsters.qc` assigns the player responsible for activation (`activator`) as the enemy and schedules `FoundTarget()` for `time + 0.1`. See *Creating and Starting a Monster*.
- Damage: under appropriate conditions, `T_Damage()` in `combat.qc` assigns the attacker as the enemy and immediately invokes `FoundTarget()`. The attacker may be another monster, in which case no new shared sight signal is published. A subsequent pain callback may also replace the scheduled running function. See *Taking Damage and Feeling Pain*.

Neither mechanism requires successful execution of `FindTarget()`. All three paths converge on the same shared hunting machinery:

```mermaid
flowchart TD
    A["FindTarget()"] -->|"Enemy assigned"| D["FoundTarget()"]
    B["monster_use()"] -.->|"Enemy assigned; t + 0.1"| D
    C["T_Damage()"] -->|"Eligible attacker assigned"| D
    D -->|"First"| E["SightSound()"]
    D -->|"After SightSound returns"| F["HuntTarget()"]
    F -.->|"Scheduled for time + 0.1"| G["knight_run1()"]
```

*Figure: Three mechanisms for initiating hunting. Solid arrows represent immediate function calls. Dashed arrows represent scheduled continuations. Eligibility checks and possible interruptions are omitted.*

The initial deferral of `FoundTarget()` during map activation adds a nominal 0.1-second interval before the usual 0.1-second scheduled delay for running. The delays are game-time intervals, not measurements of elapsed real-world time.

`FoundTarget()` can also process the replacement of an existing enemy, not just wake up an idle monster. `HuntTarget()` can be invoked independently, as we will see when a monster resumes hunting a previous enemy in *Running and Chasing*.

## Summary

Assigning an enemy and initiating hunting are separate responsibilities. Ordinary detection, map activation, and damage-induced enemy acquisition all converge on `FoundTarget()`, which processes the enemy relationship, may alert other monsters through the shared sight signal, and calls `HuntTarget()`.

`HuntTarget()` establishes the movement goal and desired yaw and schedules the registered running behavior callback. The engine subsequently invokes this callback (`knight_run1()` for the Knight) when its scheduled think time is reached, unless an intervening event replaces or reschedules it. In the next chapter, we examine how the monster pursues its enemy.
