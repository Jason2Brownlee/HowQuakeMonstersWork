---
title: "Waking Up and Hunting"
weight: 110
---

# Waking Up and Hunting

A Knight stands at the end of a corridor. As the player approaches, the Knight notices the player, makes its distinctive sight sound, and begins to run toward them.

We have already examined how the Knight stands, walks along a patrol route, and attempts to acquire an enemy. We now turn our attention to what happens immediately after successful target acquisition.

What changes inside the Knight when it acquires an enemy? How does it leave its standing or walking behavior and begin running? How can its discovery of the player cause other monsters to become hostile?

These operations are implemented primarily by three ordinary functions in `ai.qc`:

| Function | Responsibility |
|---|---|
| `FoundTarget()` | Processes the acquisition of an enemy. |
| `SightSound()` | Plays a monster-specific sight sound. |
| `HuntTarget()` | Establishes the movement goal and schedules the running behavior. |

All three functions are part of the shared monster AI. The Knight does not implement a separate wake-up behavior sequence. Instead, waking up involves a series of immediate function calls that modify the monster's runtime state and establish a new scheduled function.

## Acquiring an Enemy

In the previous chapter, we examined the detection logic implemented by `FindTarget()`. The function selects a candidate entity and performs a series of tests to determine whether the monster should acquire an enemy.

At the end of the function, after the candidate entity has passed these tests, the following code is executed:

```c
//
// got one
//
	self.enemy = client;
	if (self.enemy.classname != "player")
	{
		self.enemy = self.enemy.enemy;
		if (self.enemy.classname != "player")
		{
			self.enemy = world;
			return FALSE;
		}
	}

	FoundTarget ();

	return TRUE;
```

The candidate entity is initially assigned to the Knight's `enemy` field. If the candidate is a player, no further resolution is required. This is direct enemy acquisition.

If the candidate is not a player, the function follows the candidate's `enemy` entity reference. If that entity is a player, the player becomes the Knight's enemy. This is indirect enemy acquisition.

In either successful case, the Knight now has a player as its enemy. The function then invokes `FoundTarget()`.

An important distinction is that `FindTarget()` establishes the enemy relationship, whereas `FoundTarget()` processes that relationship. Despite its name, `FoundTarget()` does not find an enemy. It assumes that its caller has already established one.

This separation allows other parts of the game code to initiate hunting without performing the detection operations implemented by `FindTarget()`.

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

*Figure 10.1: Execution order within `FoundTarget()`. The arrows represent progression through the function.*

All of these operations occur within the current invocation of `FoundTarget()`. There is no intervening engine callback. No new animation frame is selected, and no movement is requested.

The function modifies the runtime state of the Knight and establishes the conditions under which subsequent behavior will occur.

## Establishing Hostility

Consider the following assignment in `FoundTarget()`:

```c
self.show_hostile = time + 1;
```

The `show_hostile` entity field represents the hostility deadline. Despite its name, this field is not a Boolean value indicating whether an entity is hostile. It contains an absolute game-time value.

If the Knight acquires an enemy when `time` is 20.0, its hostility deadline is set to 21.0.

Recall the near-range detection test in `FindTarget()`:

```c
if (r == RANGE_NEAR)
	{
		if (client.show_hostile < time && !infront (client))
			return FALSE;
	}
```

At near range, a candidate entity whose hostility deadline has not expired can pass this test even if it is not in front of the detecting monster. The other applicable detection tests, including the line-of-sight visibility test, must still succeed.

The assignment in `FoundTarget()` therefore makes it easier for the newly alerted Knight to be detected by another monster. There are two different entities involved in this interpretation. The Knight establishes its own hostility deadline. Another monster may subsequently examine that deadline while considering the Knight as a candidate entity.

```mermaid
flowchart TD
    A["Knight A: FoundTarget() sets show_hostile = 21"]
    B["Knight B: FindTarget() examines A"]
    C["Near range: client.show_hostile >= time relaxes direction test"]
    B -->|"Reads A's entity field"| A
    B --> C
```

*Figure: One monster establishes a hostility deadline that another monster subsequently examines. The labeled arrow represents a read of another entity's field.*

The hostility deadline is distinct from the enemy relationship. The `enemy` field identifies the entity the Knight intends to fight. The `show_hostile` field influences how the Knight is considered by other monsters during target acquisition.

Expiration of the hostility deadline does not cause the Knight to forget its enemy or return to standing.

In fact, as we will see in the next chapter, the shared `ai_run()` function refreshes the hostility deadline while the monster continues hunting:

```c
self.show_hostile = time + 1; // wake up other monsters
```

Different aspects of the monster's hostility are represented by different entity fields, rather than a single behavioral state or flag.

## Alerting Other Monsters

A familiar characteristic of Quake is that alerting one monster can cause nearby monsters to wake up. The player may enter a room, attract the attention of one monster, and hear several additional monsters become active in succession.

The implementation responsible for this behavior is remarkably small.

### Publishing a Shared Sight Signal

Near the beginning of `ai.qc`, two global variables are declared:

```c
entity	sight_entity;
float	sight_entity_time;
```

Unlike `enemy` and `show_hostile`, these are not entity fields. There is one sight entity reference and one associated timestamp shared by the game code.

The comment preceding their declarations describes their intended purpose:

```c
//
// when a monster becomes angry at a player, that monster will be used
// as the sight target the next frame so that monsters near that one
// will wake up even if they wouldn't have noticed the player
//
```

The first operation performed by `FoundTarget()` updates these variables:

```c
if (self.enemy.classname == "player")
{	// let other monsters see this monster for a while
	sight_entity = self;
	sight_entity_time = time;
}
```

If the Knight has acquired a player as its enemy, the Knight establishes itself as the sight entity and records the current game time. Notice that the sight entity is the Knight, not the player.

We will refer to the combination of these two global variables as the *shared sight signal*. The signal identifies a recently alerted entity that other monsters may consider during their own attempts at target acquisition.

Publishing the signal does not invoke a function on another monster. It does not change another monster's enemy, animation frame, or scheduled continuation. The information simply becomes available to other executing game code.

### Examining the Sight Entity

Recall the candidate-selection logic near the beginning of `FindTarget()`:

```c
	if (sight_entity_time >= time - 0.1 && !(self.spawnflags & 3) )
	{
		client = sight_entity;
		if (client.enemy == self.enemy)
			return;
	}
	else
	{
		client = checkclient ();
		if (!client)
			return FALSE;	// current check entity isn't in PVS
	}
```

Under the appropriate conditions, the function selects the sight entity instead of obtaining a player candidate through the `checkclient()` built-in function.

The timestamp determines whether the shared sight signal is sufficiently recent. Specifically, the signal is eligible for selection while:

```c
sight_entity_time >= time - 0.1
```

The signal therefore has a nominal freshness interval of 0.1 seconds. This is a game-time comparison, not necessarily a reference to the immediately preceding engine frame, despite the wording of the source comment.

The spawn-flag condition also prevents monsters with either of the lowest two spawn-flag bits set from taking this candidate-selection path.

Once selected, the sight entity is subjected to the remaining detection tests in `FindTarget()`. The receiving monster must perform its own detection operations. It does not automatically inherit the sight entity's enemy merely because the signal is recent.

If the candidate fails a subsequent test, that invocation of `FindTarget()` does not fall back to obtaining a player candidate through `checkclient()`.

### Propagating Hostility

Consider two Knights, Knight A and Knight B, and a player. Knight A can see the player and successfully acquires the player as its enemy. As part of `FoundTarget()`, Knight A establishes itself as the sight entity.

Knight B cannot see the player directly. However, it can see Knight A.

If Knight B executes `FindTarget()` while the shared sight signal is sufficiently recent, it may select Knight A as its candidate entity. Knight B then performs the applicable detection tests against Knight A.

If these tests succeed, Knight B resolves Knight A's `enemy` field to the player and establishes the player as its own enemy.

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

*Figure 10.2a: Indirect enemy acquisition. Knight B acquires the player by following the enemy reference of Knight A. The labeled arrows within each panel represent entity relationships.*

The detection tests performed by Knight B concern Knight A, not the player who ultimately becomes its enemy. This allows Knight B to acquire the player without establishing direct line-of-sight visibility to the player.

Knight B subsequently invokes `FoundTarget()`. Because its new enemy is a player, Knight B publishes a new shared sight signal identifying itself. Another monster may now consider Knight B as a candidate entity.

```mermaid
flowchart TD
    A["Knight A acquires player as enemy"] --> B["Shared globals: sight_entity = A; sight_entity_time = t"]
    B -->|"B selects recent sight entity"| C["Knight B tests A as candidate entity"]
    C -->|"Applicable tests pass"| D["B resolves A.enemy to player"]
    D --> E["B acquires player as enemy"]
    E --> F["Shared globals now identify B"]
```

*Figure 10.2b: Propagation of hostility through the shared sight signal. The arrows represent information flow and execution order across separate monster invocations.*

This mechanism allows hostility to propagate through a collection of monsters without requiring every monster to detect the player independently. The propagation is conditional, however. Each monster must execute `FindTarget()` at an appropriate time and successfully complete the applicable detection tests.

### A Single Shared Signal

The shared sight signal is not a collection of recently alerted monsters. There is no list of sight entities and no queue of pending alerts.

When Knight B publishes its signal, it overwrites the signal previously published by Knight A. Subsequent monsters may therefore examine Knight B instead of Knight A.

```mermaid
flowchart TD
    A["20.00: sight_entity = Knight A; sight_entity_time = 20.00"]
    B["20.04: sight_entity = Knight B; sight_entity_time = 20.04"]
    C["20.08: sight_entity = Knight C; sight_entity_time = 20.08"]
    A -->|Overwritten| B
    B -->|Overwritten| C
```

*Figure: Illustrative sequence of three successful acquisitions. Each publication replaces the previous values of the two shared global variables.*

This makes the order in which monsters execute their detection logic potentially significant. For example, a monster might have successfully detected Knight A had it examined the earlier signal. By the time it executes `FindTarget()`, however, the signal may identify Knight B, which is not visible to it.

The implementation does not retain Knight A as an alternative candidate. This is a compact communication mechanism with limited memory, rather than a reliable means of notifying every nearby monster.

> **🔴 EDITORIAL — EXPERIMENT:** Construct a controlled map in which Knight A can see the player and Knight B can see Knight A, but Knight B cannot see the player. Instrument `FindTarget()` and `FoundTarget()` to verify indirect enemy acquisition. Extend the arrangement to three or more monsters to investigate how hostility propagates and how execution order affects the propagation.

## Do Monsters Hear Each Other?

From the perspective of the player, it may appear that monsters hear one another becoming hostile. One monster makes its sight sound, followed by another monster making its sight sound elsewhere in the room.

However, the mechanism we have just examined is not an explicit simulation of hearing.

The shared sight signal consists of an entity reference and a timestamp. A receiving monster applies the existing detection logic to the referenced entity. In particular, the receiving monster performs a line-of-sight visibility test against the sight entity.

The mechanism does not calculate sound propagation, examine sound playback events, or determine whether the receiving monster is within the audible range of a sound. The sight sound and the shared sight signal are separate effects of acquiring an enemy.

```mermaid
flowchart TD
    A["FoundTarget() with player enemy"] --> B["Sight sound: sound()"]
    A --> C["Shared sight signal: sight_entity and sight_entity_time"]
    B --> D["Audible feedback"]
    C --> E["Information available to other monsters"]
```

*Figure: Two independent effects of enemy acquisition. The arrows represent responsibilities rather than function calls.*

The two effects occur together because they originate from the same function. This creates the appearance that the sound produced by one monster causes other monsters to react. In the implementation examined here, the sound itself is not the cause of that reaction.

This is an example of how the appearance of a more elaborate perceptual mechanism can emerge from relatively simple game logic.

## Playing the Sight Sound

After the conditional update of the shared sight signal and establishment of the hostility deadline, `FoundTarget()` invokes `SightSound()`.

The `SightSound()` function is defined in `ai.qc`. It contains a series of conditional branches that select a sound according to the classname of the monster. The branch relevant to the Knight is shown below:

```c
else if (self.classname == "monster_knight")
	sound (self, CHAN_VOICE, "knight/ksight.wav", 1, ATTN_NORM);
```

Recall that the corresponding sound resource was precached by the Knight's spawn function in `knight.qc`:

```c
precache_sound ("knight/ksight.wav");
```

The call to the `sound()` built-in function supplies five arguments:

| Argument | Description |
|---|---|
| `self` | The entity emitting the sound. |
| `CHAN_VOICE` | The sound channel. |
| `"knight/ksight.wav"` | The sound resource to play. |
| `1` | Full volume. |
| `ATTN_NORM` | Normal distance attenuation. |

The sound channel identifies a channel of sound associated with the entity. Attenuation controls how the sound diminishes with distance. The engine is responsible for handling the sound request.

The corresponding built-in implementation, `PF_sound()` in the engine's `WinQuake/pr_cmds.c` file, retrieves the arguments supplied by QuakeC and passes them to `SV_StartSound()`.

The shared monster AI does not use the playback of this sound to communicate the discovery to other monsters.

There is also an architectural detail in `SightSound()`. Many monster-specific operations are selected through registered behavior callbacks. For example, shared monster AI can initiate running through `self.th_run` without needing to know which type of monster is running.

Sight sound selection is implemented differently. `SightSound()` examines `self.classname` and performs the appropriate monster-specific operation directly. The Knight-specific implementation is therefore located within shared game logic rather than within `knight.qc`. No dedicated sight-sound callback is registered by the Knight's spawn function.

> **🔴 EDITORIAL — EXPERIMENT:** Record a Knight acquiring a player and beginning to run. Compare the audible sight sound with the first visible change in its animation. The source establishes the ordering of the sound request and scheduled function, but not the precise timing of their presentation to the player.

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

Although the function is short, it performs several important operations. It establishes a movement goal, selects the behavior entry point responsible for running, calculates a desired yaw, schedules deferred execution, and invokes a shared attack-related helper.

Let us examine each operation in turn.

### Establishing the Movement Goal

The first assignment establishes the enemy as the movement goal:

```c
self.goalentity = self.enemy;
```

We previously encountered the `goalentity` field when examining the Knight's walking behavior. A Knight following a patrol route normally has a patrol point as its movement goal. When it acquires an enemy, the enemy replaces the patrol point as the movement goal.

Notice that `HuntTarget()` does not modify `movetarget`. The movement target is retained independently of the movement goal.

```mermaid
flowchart TD
    subgraph Before["Before: patrolling"]
        K1["Knight"] -->|goalentity| P1["Patrol point"]
        K1 -->|movetarget| P1
        K1 -->|enemy| W["world"]
    end
    subgraph After["After: hunting"]
        K2["Knight"] -->|goalentity| E["Player"]
        K2 -->|enemy| E
        K2 -->|movetarget| P2["Patrol point"]
    end
    Before --> After
```

*Figure: The movement goal changes from a patrol point to the enemy. The movement target remains unchanged. Labeled arrows within each panel represent entity references.*

This distinction allows the Knight to retain information about its patrol route while pursuing an enemy. As we will see in the next chapter, that retained information may be used when the Knight no longer has a living enemy to pursue.

### Selecting the Running Behavior

The next assignment selects the function responsible for initiating running:

```c
self.think = self.th_run;
```

Recall that the Knight's spawn function registers the following behavior callback:

```c
self.th_run = knight_run1;
```

For a Knight, the assignment in `HuntTarget()` is therefore equivalent to the following Knight-specific expansion:

```c
self.think = knight_run1;
```

The registered behavior callback and the scheduled function serve different purposes. The `th_run` field identifies the behavior entry point responsible for running. The `think` field identifies the function that the engine is scheduled to invoke.

Assigning the value of `th_run` to `think` connects the registered running behavior to the entity thinking mechanism. Importantly, the assignment does not invoke `knight_run1()`.

Compare the actual assignment:

```c
self.think = self.th_run;
```

With the following hypothetical immediate function call:

```c
self.th_run ();
```

The two operations have different effects. The immediate function call would execute the running state function during the current sequence of function calls. The assignment instead establishes the running state function as the scheduled function for deferred execution.

```mermaid
flowchart TD
    A["HuntTarget()"]
    B["self.think = self.th_run"]
    C["self.nextthink = time + 0.1"]
    D["knight_run1()"]

    A --> B
    B --> C
    C -.->|"Subsequent engine callback"| D
```

*(a) Deferred execution. The behavior callback is assigned to `think`, and the engine invokes the scheduled function when the scheduled think time is reached.*

```mermaid
flowchart TD
    A["HuntTarget()"]
    B["self.th_run()"]
    C["knight_run1()"]

    A --> B
    B -->|"Immediate call"| C
```

*(b) Immediate execution. In this hypothetical alternative, the behavior callback is invoked directly during the current execution of `HuntTarget()`.*

*Figure: Two mechanisms for initiating the Knight's running behavior. The actual implementation uses deferred execution (a) rather than an immediate function call (b).*

This is another example of shared monster AI initiating a monster-specific behavior without directly referring to a monster-specific function.

### Establishing the Desired Yaw

The next assignment calculates the desired yaw of the Knight:

```c
self.ideal_yaw = vectoyaw(self.enemy.origin - self.origin);
```

Subtracting the Knight's origin from the enemy's origin produces a vector directed from the Knight toward the enemy. The `vectoyaw()` built-in function converts this vector into a horizontal angle. The resulting angle is assigned to `ideal_yaw`.

Recall that the desired yaw is distinct from the actual yaw of the monster, represented by `angles_y`.

![Top-down conceptual view of actual facing and desired direction.](ch10_figures/10-s7-desired-yaw.png)

*Figure: The Knight's actual facing and its newly established desired direction.*

Assigning a value to `ideal_yaw` does not turn the Knight. The `HuntTarget()` function does not modify `angles_y` or invoke `ChangeYaw()`. It establishes the desired direction for subsequent operations.

We will examine the relationship between actual yaw, desired yaw, turning, and movement in the next chapter.

### Scheduling Execution

The next assignment establishes the time at which the running state function should execute:

```c
self.nextthink = time + 0.1;
```

Together with the earlier assignment to `think`, this schedules the running behavior entry point for execution 0.1 seconds into the future.

For a Knight acquiring an enemy at game time 20.0, the relevant entity fields will contain the following values:

| Entity field | Value |
|---|---|
| `th_run` | `knight_run1` |
| `think` | `knight_run1` |
| `nextthink` | `20.1` |

The running state function has not yet executed. The current invocation of `HuntTarget()` continues executing, after which its caller resumes execution. Eventually, control returns to the engine.

When the scheduled think time is reached, the engine can invoke `knight_run1()`. As with other scheduled continuations, this invocation is conditional on the scheduled function not being replaced by an intervening operation or event.

### Establishing an Attack Cooldown

The final operation in `HuntTarget()` is an immediate function call:

```c
SUB_AttackFinished (1);	// wait a while before first attack
```

The corresponding function is defined in `subs.qc`:

```c
void(float normal) SUB_AttackFinished =
{
	self.cnt = 0;		// refire count for nightmare
	if (skill != 3)
		self.attack_finished = time + normal;
};
```

The function resets the `cnt` entity field and, unless the game is being played on Nightmare difficulty, assigns a new value to `attack_finished`.

The latter field is used by attack-selection logic to impose a time-based restriction on certain attacks. We will refer to this restriction as an *attack cooldown*.

Calling `SUB_AttackFinished(1)` establishes an attack cooldown ending one second into the future on difficulties other than Nightmare. On Nightmare difficulty, the assignment to `attack_finished` is omitted. The existing value of the field is left unchanged.

The source comment in `HuntTarget()` suggests that this operation delays the monster's first attack. However, there is an interesting qualification in the case of the Knight.

In the shared `CheckAttack()` function in `fight.qc`, the melee attack branch is evaluated before the condition that examines `attack_finished`. Furthermore, the Knight does not register a missile attack callback.

Consequently, establishing the initial attack cooldown does not impose a one-second restriction on the Knight's melee attack eligibility. A Knight that acquires an enemy already within melee range may therefore begin an attack when it first executes its running behavior entry point, provided the other attack conditions are satisfied.

This is an example of why the effect of an entity field assignment cannot always be understood by examining the assignment alone. We must also examine the code that subsequently reads the field.

The attack-selection logic will be investigated in Chapter 12.

> **🔴 EDITORIAL — EXPERIMENT:** Arrange for a Knight to acquire a player already within melee range. Record the acquisition time, the value of `attack_finished`, and the time at which the first attack state function executes. Verify that the initial cooldown does not delay an otherwise eligible melee attack.

## Leaving the Standing Sequence

We can now trace the complete transition from standing to running. Recall the first state function of the Knight's standing sequence, defined in `knight.qc`:

```c
void()	knight_stand1	=[	$stand1,	knight_stand2	] {ai_stand();};
```

When the engine invokes this state function, the state-function declaration establishes the `$stand1` animation frame and schedules `knight_stand2()` as the default continuation. The function body then invokes `ai_stand()`.

The implementation of `ai_stand()` in `ai.qc` is reproduced below:

```c
void() ai_stand =
{
	if (FindTarget ())
		return;

	if (time > self.pausetime)
	{
		self.th_walk ();
		return;
	}

// change angle slightly

};
```

The first operation is an immediate call to `FindTarget()`. If the Knight successfully acquires an enemy, `FindTarget()` invokes `FoundTarget()`, which in turn invokes `SightSound()` and `HuntTarget()`.

As we have seen, `HuntTarget()` replaces the currently scheduled function with the registered running behavior callback. For the Knight, this changes the scheduled function from `knight_stand2()` to `knight_run1()`.

When `HuntTarget()` returns, execution resumes in `FoundTarget()`. That function returns to `FindTarget()`, which returns `TRUE` to `ai_stand()`. The successful return value causes `ai_stand()` to return without examining the pause deadline.

Finally, `knight_stand1()` completes its execution, and control returns to the engine. The Knight's next scheduled function is now the first state function of the running sequence rather than the next state function of the standing sequence.

```mermaid
flowchart TD
    subgraph NOW["Current engine callback at t"]
        A["knight_stand1()"] --> B["ai_stand()"]
        B --> C["FindTarget()"]
        C -->|"Enemy assigned"| D["FoundTarget()"]
        D -->|"First"| E["SightSound()"]
        D -->|"After SightSound returns"| F["HuntTarget()"]
    end
    A -.->|"Default continuation; replaced"| G["knight_stand2() (not executed)"]
    subgraph LATER["Subsequent engine callback"]
        H["knight_run1()"]
    end
    F -.->|"Scheduled for t + 0.1"| H
```

*Figure 10.3: The transition from standing to running. Solid arrows represent immediate function calls. Dashed arrows represent scheduled continuations. Successful target acquisition replaces the default continuation of the standing state function. Possible intervening events are omitted.*

Notice that the transition does not require the Knight to complete its standing sequence. The standing sequence can be interrupted during any of its state functions that invoke `ai_stand()` and successfully acquire an enemy.

There is no requirement to return to the beginning or reach the end of the animation sequence. This is possible because the continuation specified by a state-function declaration is only a default continuation. The shared monster AI can replace it while the state function is executing.

### Leaving the Walking Sequence

A similar transition occurs when the Knight acquires an enemy while following a patrol route. Recall the implementation of `ai_walk()` in `ai.qc`:

```c
void(float dist) ai_walk =
{
	local vector		mtemp;

	movedist = dist;

	if (self.classname == "monster_dragon")
	{
		movetogoal (dist);
		return;
	}
	// check for noticing a player
	if (FindTarget ())
		return;

	movetogoal (dist);
};
```

When the Knight executes this function, it attempts to acquire an enemy before requesting movement toward its current movement goal. If `FindTarget()` succeeds, the function returns immediately.

The scheduled continuation has already been replaced by `HuntTarget()`, and the movement goal has been changed to the enemy. The final call to `movetogoal()` is not executed during this invocation.

Consequently, successful target acquisition interrupts both the continuation of the walking sequence and the remaining walking logic associated with the current state function. The Knight retains its movement target, but its subsequent behavior is now directed toward pursuing its enemy.

## Inspecting the Transition

It is useful to examine the Knight's runtime state immediately before and after successful target acquisition.

Consider a Knight that is standing at game time 20.0. The engine has just invoked `knight_stand1()`. The state-function declaration has selected the `$stand1` animation frame and established the default continuation. The Knight has not yet acquired an enemy.

Assume that its enemy, movement target, and movement goal initially reference `world`, and that its hostility deadline is zero.

The following table compares the Knight's runtime state before target acquisition with its runtime state after the successful execution of `FoundTarget()`.

| Entity field | Before acquisition | After acquisition |
|---|---|---|
| `enemy` | `world` | Player |
| `goalentity` | `world` | Player |
| `movetarget` | `world` | Unchanged |
| `show_hostile` | `0` | `21.0` |
| `ideal_yaw` | Previous desired yaw | Direction toward player |
| `angles_y` | Current yaw | Unchanged |
| `th_run` | `knight_run1` | Unchanged |
| `think` | `knight_stand2` | `knight_run1` |
| `nextthink` | `20.1` | `20.1` |
| `frame` | `$stand1` | Unchanged |
| `attack_finished` | Previous value | `21.0`, except on Nightmare |
| `cnt` | Previous value | `0` |

*Table: Illustrative entity-field values before and after target acquisition during the execution of `knight_stand1()`.*

The two global variables associated with the shared sight signal are also updated.

| Global variable | Value after acquisition |
|---|---|
| `sight_entity` | Reference to the Knight |
| `sight_entity_time` | `20.0` |

Several observations can be made from these changes.

First, the Knight's selected animation frame remains unchanged. The Knight has acquired an enemy and prepared to hunt, but its selected animation frame is still associated with standing.

Second, its actual orientation remains unchanged. The desired yaw now points toward the enemy, but the Knight has not yet turned to face that direction.

Third, although the scheduled function changes, the scheduled think time remains the same in this particular example. Both the default continuation established by `knight_stand1()` and the replacement established by `HuntTarget()` are scheduled for execution 0.1 seconds into the future.

Finally, the registered behavior callbacks remain unchanged. The transition does not require the Knight to modify its repertoire of behaviors. It selects a different behavior entry point from those already registered during initialization.

![Illustrative timeline of the transition from standing to running.](ch10_figures/10-4-transition-timeline.png)

*Figure 10.4: Illustrative timeline of the transition from standing to running, assuming no intervening interruption. The first running state function selects a running animation frame and establishes its own default continuation. Further execution may immediately change these values again.*

This example highlights the distinction between the Knight's animation frame, its scheduled function, and its high-level behavior. The Knight can establish an enemy relationship and schedule pursuit while still displaying a standing animation frame.

There is no single operation that changes every aspect of its runtime state simultaneously. Instead, the behavioral transition emerges from a collection of assignments and function calls.

> **🔴 EDITORIAL — EXPERIMENT:** Instrument the Knight's standing state functions, `FindTarget()`, `FoundTarget()`, `HuntTarget()`, and `knight_run1()`. Record the game time, animation frame, scheduled function, scheduled think time, enemy, movement goal, and desired yaw at the relevant points. Compare the resulting execution trace with the illustrative field values and timeline presented here.

## Alternative Ways to Wake Up

So far, we have examined the transition into hunting following successful target acquisition through `FindTarget()`. However, ordinary detection is not the only mechanism through which a Knight can acquire an enemy.

Recall that `FoundTarget()` assumes that the enemy relationship has already been established by its caller. This allows the same function to be reused when an enemy is acquired through other mechanisms.

Two such mechanisms are activation through a map trigger and the receipt of damage.

### Activation Through a Map Trigger

In Chapter 6, we examined how walking monsters register `monster_use()` as their use callback. This function allows a monster to become hostile toward the player responsible for its activation.

After performing its eligibility checks, `monster_use()` executes the following code in `monsters.qc`:

```c
// delay reaction so if the monster is teleported, its sound is still
// heard
	self.enemy = activator;
	self.nextthink = time + 0.1;
	self.think = FoundTarget;
```

The function assigns the activator as the monster's enemy. However, unlike `FindTarget()`, it does not immediately invoke `FoundTarget()`. Instead, it schedules `FoundTarget()` for deferred execution.

This introduces an additional scheduled operation into the transition. When the scheduled think time is reached, the engine invokes `FoundTarget()`.

That function establishes the hostility deadline, publishes the shared sight signal, plays the sight sound, and invokes `HuntTarget()`. As before, `HuntTarget()` schedules the running behavior entry point for execution another 0.1 seconds into the future.

```mermaid
flowchart TD
    A["FindTarget()"]
    B["FoundTarget()"]
    C["HuntTarget()"]
    D["knight_run1()"]

    A --> B
    B --> C
    C -.->|"time + 0.1"| D
```

*(a) Ordinary detection. `FindTarget()` immediately calls `FoundTarget()`, which immediately calls `HuntTarget()`. The running behavior is then scheduled to begin 0.1 seconds later.*

```mermaid
flowchart TD
    E["monster_use()"]
    F["FoundTarget()"]
    G["HuntTarget()"]
    H["knight_run1()"]

    E -.->|"time + 0.1"| F
    F --> G
    G -.->|"time + 0.1"| H
```

*(b) Map activation. `monster_use()` does not call `FoundTarget()` immediately. Instead, it schedules `FoundTarget()` for 0.1 seconds later. `HuntTarget()` then schedules the running behavior for another 0.1 seconds later.*

*Figure: Comparison of the scheduled delays associated with ordinary detection and map activation. The call to `SightSound()` is omitted for clarity.*

When ordinary detection succeeds, the nominal scheduled delay before the running behavior begins is 0.1 seconds. When activation occurs through `monster_use()`, there are two successive intervals of 0.1 seconds, producing a nominal scheduled delay of 0.2 seconds.

These are intervals established by the game code, rather than measurements of elapsed real-world time.

The source comment attributes the initial delay to allowing the sight sound to be heard when the monster is teleported. The additional delay is therefore associated with processing the activation rather than with the execution of a distinct wake-up animation sequence.

> **🔴 EDITORIAL — EXPERIMENT:** Activate a Knight through a map trigger and record the execution times of `monster_use()`, `FoundTarget()`, and `knight_run1()`. Examine a teleporting monster arrangement to investigate the behavior described by the original source comment.

### Activation Through Damage

A monster can also acquire an enemy in response to damage. The shared `T_Damage()` function in `combat.qc` is responsible for processing damage inflicted on entities.

Under appropriate conditions, it assigns the attacker as the damaged monster's enemy and immediately invokes `FoundTarget()`:

```c
self.enemy = attacker;
FoundTarget ();
```

Unlike ordinary detection, this mechanism does not require the monster to successfully execute `FindTarget()`. The attacker may become the monster's enemy without satisfying the detection tests we examined in the previous chapter.

Furthermore, the attacker need not be a player. Another monster may become the Knight's enemy as a result of damage.

In this case, the player-classname condition in `FoundTarget()` prevents the Knight from publishing a new shared sight signal. The remaining operations still occur. The Knight establishes its hostility deadline, plays its sight sound, and prepares to hunt the attacker.

There is one further complication. After processing the enemy relationship, `T_Damage()` may invoke the monster's registered pain behavior callback. For the Knight, this callback can initiate a pain behavior sequence and replace the continuation established by `HuntTarget()`.

Consequently, although damage processing can schedule the running behavior, the running state function is not necessarily the next function that will execute. We will investigate these interactions in Chapter 14.

### Comparing the Activation Mechanisms

The three mechanisms establish an enemy relationship in different ways. They nevertheless reuse the same shared functions to process that relationship and prepare the monster to hunt.

```mermaid
flowchart TD
    A["FindTarget()"] -->|"Enemy assigned"| D["FoundTarget()"]
    B["monster_use()"] -.->|"Enemy assigned; t + 0.1"| D
    C["T_Damage()"] -->|"Eligible attacker assigned"| D
    D -->|"First"| E["SightSound()"]
    D -->|"After SightSound returns"| F["HuntTarget()"]
    F -.->|"Scheduled for time + 0.1"| G["knight_run1()"]
```

*Figure 10.5: Three mechanisms for initiating hunting. Solid arrows represent immediate function calls. Dashed arrows represent scheduled continuations. Eligibility checks and possible interruptions are omitted.*

The differences between the mechanisms can be summarized as follows:

| Property | Detection | Map activation | Damage |
|---|---|---|---|
| Entry function | `FindTarget()` | `monster_use()` | `T_Damage()` |
| Source of enemy | Directly or indirectly detected player | `activator` | `attacker` |
| Ordinary detection tests required | Yes | No | No |
| Enemy may be another monster | No | No | Yes |
| Execution of `FoundTarget()` | Immediate | Deferred | Immediate |
| Nominal scheduled delay before running | 0.1 seconds | 0.2 seconds | 0.1 seconds |
| Scheduled running may be interrupted | Yes | Yes | Yes |

The delays assume successful activation and no replacement of the scheduled function.

This comparison illustrates an important property of the shared monster AI. Acquiring an enemy and initiating pursuit are separate responsibilities. Different parts of the game code can establish an enemy relationship and then reuse the same functions to respond to that relationship.

It also demonstrates that `FoundTarget()` is not exclusively a function that wakes up a previously idle monster. It can be invoked again when an existing enemy relationship is replaced with a new one.

Similarly, `HuntTarget()` can be invoked independently of `FoundTarget()`. We will encounter such a call when examining how monsters resume hunting a previous enemy in the next chapter.

## Beginning the Running Behavior

We have now established how the Knight acquires an enemy and prepares to pursue it. The final step in the transition occurs when the engine invokes the scheduled running behavior entry point.

In the engine source, `SV_RunThink()` in `WinQuake/sv_phys.c` is responsible for executing scheduled think functions for applicable entities. When the scheduled think time falls within the relevant engine-frame interval, the function establishes the QuakeC execution context and invokes the function identified by the entity's `think` field.

For the Knight, this is now `knight_run1()`. The function is defined in `knight.qc`:

```c
void()	knight_run1	=[	$runb1,		knight_run2	] {
if (random() < 0.2)
	sound (self, CHAN_VOICE, "knight/idle.wav", 1,  ATTN_IDLE);
ai_run(16);};
```

The invocation of this state function selects the `$runb1` animation frame and establishes `knight_run2()` as the default continuation. Its function body may request playback of the Knight's idle sound and then invokes the shared `ai_run()` function with a requested movement distance of 16 game-world units.

This is where the execution of the running behavior begins. However, as with the standing sequence, the default continuation of the running state function is not guaranteed to execute.

The shared `ai_run()` function may determine that the enemy is no longer alive, that the monster should begin an attack, or that another operation is required. It may even initiate an attack state function immediately, replacing the running animation frame before it is presented to the player.

The invocation of `knight_run1()` therefore marks the beginning of the execution of the running behavior, but does not guarantee that the Knight will visibly complete any part of its running animation sequence.

We will examine these possibilities in the following chapters.

## Summary

The transition from standing or walking to hunting is implemented through a small collection of shared functions.

After an enemy has been assigned, `FoundTarget()` processes the enemy relationship. It may publish a shared sight signal, establishes a hostility deadline, plays the monster's sight sound, and invokes `HuntTarget()`.

The shared sight signal allows other monsters to consider a recently alerted monster as a candidate entity. Through indirect enemy acquisition, those monsters can acquire the player without directly detecting the player themselves. This mechanism is independent of sound playback, despite the appearance that monsters hear one another becoming hostile.

The `HuntTarget()` function establishes the enemy as the movement goal, calculates the desired yaw, and schedules the registered running behavior callback for deferred execution. These operations can replace the default continuation of a standing or walking state function without requiring the current animation sequence to finish.

There is no separate wake-up animation sequence and no centralized behavioral state variable that is assigned a value representing hunting. Instead, the transition is implemented through changes to the monster's runtime state and the replacement of its scheduled function.

The Knight now has an enemy, has established a movement goal, and, assuming no interruption, has entered its running behavior. In the next chapter, we will examine how it attempts to pursue that enemy.

