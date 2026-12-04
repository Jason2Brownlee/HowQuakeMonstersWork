---
title: "The Complete Knight"
weight: 230
---

# The Complete Knight

In the preceding chapters, we have investigated the Knight one mechanism at a time. We have seen how a map entity becomes a monster, how state functions coordinate animation with game logic, how the Knight acquires an enemy and moves toward it, and how attacks, damage, pain and death are implemented.

We can now put these mechanisms together. Rather than investigate another function in isolation, we will follow a complete encounter between a Knight and a player. Along the way, we will see how the functions we have already studied cooperate, how one behavior gives way to another, and how the Knight's runtime state changes as the encounter progresses.

There is no single function in `knight.qc` that implements this encounter. It arises from the interaction between monster-specific code, shared monster AI, shared game logic and the engine.

By the end of this chapter, we will have a complete conceptual model of the Knight as an ordinary Quake monster.

## An Example Encounter

Consider a small room containing a single Knight. The Knight is initially standing still, and the player is somewhere outside its line of sight. The player enters the room, the Knight notices the player and begins running toward them. It swings its sword, damages the player, receives damage in return, briefly reacts in pain and resumes hunting. A subsequent player attack kills it.

This is a familiar encounter in Quake. To make it useful as an example, however, we need to establish the conditions under which it takes place.

### Initial Conditions

We will assume the following conditions.

| Property | Assumption |
|---|---|
| Game mode | Single-player, not deathmatch or cooperative play |
| Difficulty | Normal (`skill == 1`) |
| Monster | One `monster_knight`, initially at full health |
| Map configuration | No `target`, no death-triggered targets, no spawn flags |
| Environment | A flat, unobstructed combat area; the player initially out of sight |
| Player | Alive, eligible for target acquisition, no active power-ups |
| Other monsters | None |
| Movement | The necessary movement requests succeed sufficiently for the example |
| Outcome | The player survives; the Knight experiences short pain and dies normally |

We deliberately choose a standing Knight rather than a patrolling Knight. This lets us follow one uncomplicated path through the implementation before considering the alternatives.

The encounter below is an **illustrative source-derived trace**, not a trace recorded while running the game. The choice of state functions at which particular events occur, the positions, damage values and random outcomes are assumptions. The function calls and changes to entity fields that follow from those assumptions are derived from the source.

> **🔴 EDITORIAL — EXPERIMENT:** Build a minimal test map with a Knight and an initially concealed player. Record the engine and compiled game code used, the map configuration, player actions, and a trace of the functions and entity fields described below. Replace or supplement the illustrative trace with an observed trace. In particular, verify whether the selected running-attack state and interruption can be reproduced without modifying ordinary gameplay logic.

### A Note on the Trace

We will refer to game times relative to an arbitrary time `t`, when target acquisition succeeds. The ordinary state-function scheduling interval is 0.1 seconds in the engine's default implementation of `OP_STATE` (`pr_exec.c`). The engine also supports a conditional `FPS_20` build that uses 0.05 seconds; that is not assumed here.

The times in the example are nominal scheduled game times, not measured wall-clock times or a guarantee of when the engine will process them. As we saw in *Thinking, Time and Animation*, `SV_RunThink()` in `sv_phys.c` determines when a scheduled function is due and establishes the game time used for its execution.

Throughout the diagrams, solid directed arrows indicate immediate function calls, and dashed directed arrows indicate scheduled continuations or explicitly scheduled functions. Where an arrow instead denotes a conceptual relationship or an external event, it is labeled accordingly.

## Following the Knight From Creation to Death

### Creating the Knight

Our encounter begins before the player sees the Knight. While loading the map, the engine invokes the spawn function `monster_knight()` in `knight.qc` for the corresponding map entity.

Recall the behavior callback registration near the end of that function:

```c
self.th_stand = knight_stand1;
self.th_walk = knight_walk1;
self.th_run = knight_run1;
self.th_melee = knight_atk1;
self.th_pain = knight_pain;
self.th_die = knight_die;
```

These assignments establish the functions through which shared game logic can initiate the Knight's behaviors. The Knight also receives its model, bounding box, movement type, solidity and initial health of 75.

At the end of `monster_knight()`, the call to `walkmonster_start()` in `monsters.qc` schedules `walkmonster_start_go()` and increments `total_monsters`. The rest of initialization is deferred.

When `walkmonster_start_go()` executes, it attempts to place the Knight on the floor and checks its placement. It also establishes its view offset, turning properties, damage eligibility, monster flag and use callback. Because our Knight has no `target`, it assigns `99999999` to `pausetime` and immediately invokes `self.th_stand()`.

This calls `knight_stand1()`. Assuming the first target-acquisition attempt fails, the first standing animation frame is selected and `knight_stand2()` becomes the scheduled continuation. On returning from that call, startup adds a random think-time offset to `nextthink`.

```mermaid
flowchart TD
    A["monster_knight()"] --> B["walkmonster_start()"]
    B -. "Deferred initialization" .-> C["walkmonster_start_go()"]
    C -->|"No target: th_stand()"| D["knight_stand1()"]
    D --> E["ai_stand()"]
    E --> F["FindTarget(): unsuccessful"]
    D -. "Continuation; startup adds offset" .-> G["knight_stand2()"]
```

*Figure: Creation of the example Knight, followed by deferred initialization and the first standing state function. The call to `knight_stand1()` occurs during startup, not at a later scheduled think time.*

The important connection is that initialization establishes the Knight's behavior callbacks and initiates a behavior sequence. That behavior sequence takes over responsibility for scheduling further execution.

The details of this process were examined in *Creating and Starting a Monster*.

### Standing and Waiting

The Knight now appears to be standing still. Its model cycles through the nine standing animation frames, as described in *Standing Idle*.

Each standing state function calls `ai_stand()`. Each call to `ai_stand()` attempts target acquisition using `FindTarget()`. As long as the player is not acquired and the pause deadline has not expired, the default continuation remains in place.

For example, the definition of `knight_stand4()` establishes `$stand4` as the animation frame and `knight_stand5()` as the default continuation before calling `ai_stand()`.

The Knight is not executing a loop inside one QuakeC function. It is repeatedly returning control to the engine, which invokes the next scheduled state function when appropriate.

After an unsuccessful invocation of `knight_stand4()`, the relevant entity fields might be as follows:

| Entity field | Value |
|---|---|
| `health` | `75` |
| `enemy` | `world` |
| `movetarget` | `world` |
| `goalentity` | `world` |
| `pausetime` | `99999999` |
| `frame` | `$stand4` (numeric frame value) |
| `think` | `knight_stand5` |
| `nextthink` | Current game time + 0.1 |

Even when the Knight appears to be doing little, it is regularly examining the game world for an opportunity to change behavior.

### Discovering the Player

The player now enters the Knight's line of sight. Assume this occurs in front of the Knight, at a distance within `RANGE_NEAR`, and that the relevant successful target-acquisition attempt occurs during an invocation of `knight_stand4()` at time `t`.

`FindTarget()` obtains the player as its candidate entity through `checkclient()`. We assume the player's eligibility, range, visibility and direction tests all succeed. As examined in *Finding an Enemy*, the result is direct enemy acquisition: the candidate itself becomes the Knight's enemy.

`FindTarget()` assigns the player to `self.enemy` and immediately calls `FoundTarget()`.

`FoundTarget()` establishes the Knight as the sight entity, records the time in `sight_entity_time`, and sets `show_hostile` to `time + 1`. It calls `SightSound()` to request playback of the Knight's sight sound, `knight/ksight.wav`, and then calls `HuntTarget()`.

Recall the definition of `HuntTarget()` from `ai.qc`:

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

The Knight's registered running behavior callback is `knight_run1`. Rather than invoking it, `HuntTarget()` assigns it to `think`. It also establishes the player as the movement goal and calculates the desired yaw toward the player.

In our normal-difficulty encounter, `SUB_AttackFinished(1)` establishes an attack cooldown of one second. Despite the comment in `HuntTarget()`, this does not prevent the Knight from beginning an ordinary melee attack sooner: the melee branch in `CheckAttack()` is evaluated before the cooldown check.

```mermaid
flowchart TD
    A["knight_stand4()"] --> B["ai_stand()"]
    B --> C["FindTarget()"]
    C -->|"Player acquired"| D["FoundTarget()"]
    D -->|"First"| E["SightSound()"]
    D -->|"Then"| F["HuntTarget()"]
    F --> G["SUB_AttackFinished(1)"]
    F -. "think = th_run; nextthink = t + 0.1" .-> H["knight_run1()"]
```

*Figure: Direct enemy acquisition during standing. `HuntTarget()` replaces the default standing continuation with the running behavior entry point; the running state function does not execute during this call chain.*

When the call chain completes, the Knight still displays `$stand4`. However, its enemy, movement goal, desired yaw and scheduled continuation have changed. The previously scheduled `knight_stand5()` will not execute on this path.

For the player, the audible sight sound may be the first indication that something has changed. For the game code, the Knight has already acquired an enemy and prepared to hunt, even though the first running state function has not yet executed.

### Pursuing the Player

At the next scheduled think time, nominally `t + 0.1`, the engine invokes `knight_run1()`.

The running behavior sequence contains eight state functions. Each invokes `ai_run()` with a requested movement distance associated with that state function. Recall the first three requests: 16, 20 and 13 units.

`ai_run()` checks the current enemy, calculates information about that enemy and considers whether an attack should begin. For our Knight, `CheckAnyAttack()` delegates to the generic `CheckAttack()` in `fight.qc` when the enemy is visible.

As long as the enemy is outside `RANGE_MELEE`, the Knight has no applicable attack in this situation. It has no registered missile behavior callback. The shared running logic therefore reaches `movetogoal(dist)`, requesting movement toward the player.

Assume the first two movement requests bring the Knight from approximately 136 units of horizontal separation to approximately 100 units. This is one convenient geometry consistent with successful requests of 16 and 20 units in the direction of the player, not a guarantee that `movetogoal()` will produce those displacements. For simplicity, assume the player remains in place during these two requests and that both entities are on level ground.

![Top-down schematic of the example Knight approaching the player](figures/knight-encounter-geometry.png)

*Figure: Illustrative top-down positions before and after the first two running movement requests. The boxes represent horizontal bounding-box extents, and the dots represent horizontal origin positions. The arrow is a hypothetical straight movement trajectory, not an observed path or a representation of the engine's full movement algorithm.*

In this example, `knight_run3()` is the first running state function during which the player is within `RANGE_MELEE`. At roughly 100 units of horizontal separation, the distance between viewing positions is also close to 100 units under our level-ground assumptions.

The player does not need to be within the Knight's melee reach yet. As described in *Deciding to Attack*, the range category is a condition for initiating an attack, not a guarantee that the eventual sword swing will inflict damage.

### Beginning a Running Attack

At nominal time `t + 0.3`, `knight_run3()` selects `$runb3`, establishes `knight_run4()` as its default continuation and calls `ai_run(13)`.

This time, `CheckAttack()` finds that the attack path is unobstructed, the range category is `RANGE_MELEE`, and the Knight has a melee behavior callback. Rather than immediately invoking `self.th_melee()`, however, the Knight-specific branch calls `knight_attack()`.

The following function is defined in `fight.qc`:

```c
void() knight_attack =
{
	local float		len;

// decide if now is a good swing time
	len = vlen(self.enemy.origin+self.enemy.view_ofs - (self.origin+self.view_ofs));

	if (len<80)
		knight_atk1 ();
	else
		knight_runatk1 ();
};
```

The Knight chooses between its two attack behavior sequences using the distance between the viewing positions. Our assumed distance is at least 80 but less than 120 units, so the running attack is selected.

```mermaid
flowchart TD
    A["knight_run3()"] --> B["ai_run(13)"]
    B --> C["CheckAnyAttack()"]
    C --> D["CheckAttack()"]
    D -->|"Knight; melee eligible"| E["knight_attack()"]
    E -->|"Distance at least 80"| F["knight_runatk1()"]
    F --> G["ai_charge(20)"]
    F -.-> H["knight_runatk2()"]
```

*Figure: Immediate initiation of the running attack. `knight_runatk1()` replaces the running animation frame and default continuation within the same call chain.*

This differs from the transition into hunting. Here the first state function of the new behavior executes immediately. By the time `ai_run(13)` returns, the selected frame is `$runattack1`, and `think` refers to `knight_runatk2` rather than `knight_run4`.

The ordinary running movement request of 13 units is not made: the successful attack check causes `ai_run()` to return. Movement associated with the attack itself is already underway.

### Performing the Attack

The first running-attack state function chooses a sword sound and calls `ai_charge(20)`. Subsequent state functions use the movement and melee helpers examined in *Swinging a Sword*.

For the example encounter, we need only follow the first five state functions.

| State function | Significant operation | Default continuation |
|---|---|---|
| `knight_runatk1()` | Sword sound; `ai_charge(20)` | `knight_runatk2` |
| `knight_runatk2()` | `ai_charge_side()` | `knight_runatk3` |
| `knight_runatk3()` | `ai_charge_side()` | `knight_runatk4` |
| `knight_runatk4()` | `ai_charge_side()` | `knight_runatk5` |
| `knight_runatk5()` | `ai_melee_side()` | `knight_runatk6` |

The call to `ai_melee_side()` is itself another movement request through `ai_charge_side()`, followed by a distance check and a call to `CanDamage()` if the enemy is within melee reach. Only if those checks succeed does it call `T_Damage()`.

Assume that at this point the Knight is within 60 units of the player's origin after the movement attempt, that `CanDamage()` succeeds, and that the resulting damage is not prevented. The player receives damage. `T_Damage()` receives the Knight as both attacker and inflictor, and the player as its target argument.

Notice how several kinds of geometry have been involved in one attack. The distances used to select the attack and to attempt damage are distinct, and the actual displacement during the attack can differ from its requested movement distances. The animated sword does not need to intersect the player's model for the damage attempt to succeed.

```mermaid
flowchart TD
    A["knight_runatk1()"] -.-> B["knight_runatk2()"]
    B -.-> C["knight_runatk3()"]
    C -.-> D["knight_runatk4()"]
    D -.-> E["knight_runatk5()"]
    E --> F["ai_melee_side()"]
    F -->|"First: movement"| G["ai_charge_side()"]
    F -->|"Within melee reach"| H["CanDamage()"]
    F -->|"Checks succeed"| I["T_Damage(player, Knight, Knight, ldmg)"]
    E -. "Default continuation" .-> J["knight_runatk6()"]
```

*Figure: The first five running-attack state functions. The successful damage attempt is an immediate call chain within the fifth state function; the sixth state function is only scheduled.*

Ordinarily, the remaining state functions would continue the attack. In our encounter, however, the player now shoots the Knight.

### Receiving Damage and Interrupting the Attack

Suppose the player inflicts 20 points of effective damage after `knight_runatk5()` has executed at nominal time `t + 0.7`, but before the next scheduled invocation at `t + 0.8`.

Let `p` denote the game time at which this damage is processed. In our illustrative trace, `p` lies between these two scheduled times.

`T_Damage()` in `combat.qc` reduces the Knight's health from 75 to 55. Because the damage is nonfatal, it continues into the damage-reaction logic, changes the entity context so that `self` refers to the Knight, and eventually invokes the pain callback.

The player is already the Knight's enemy, so there is no need to establish a new enemy or call `FoundTarget()` in this instance.

The relevant behavior callback invocation is:

```c
self.th_pain (attacker, take);
```

For the Knight this calls `knight_pain()`. Assume its pain deadline permits a response and `random()` returns a value less than 0.85. The function plays the pain sound, immediately calls `knight_pain1()` and establishes a new pain deadline of `p + 1`.

The effect is to replace `$runattack5` with `$pain1`, and the scheduled continuation `knight_runatk6` with `knight_pain2`. The new scheduled think time is `p + 0.1`.

```mermaid
flowchart TD
    A["knight_runatk5()<br/>think = knight_runatk6"]
    A -. "Original schedule; replaced" .-> B["knight_runatk6()<br/>Not executed on this path"]
    A -- "External event: player damages Knight" --> C["T_Damage()"]
    C -->|"th_pain()"| D["knight_pain()"]
    D --> E["knight_pain1()"]
    E -. "Replacement continuation" .-> F["knight_pain2()"]
    F -.-> G["knight_pain3()"]
    G -.-> H["knight_run1()"]
    style B stroke-dasharray: 5 4
```

*Figure: Event-driven execution replaces the scheduled continuation of the running attack with the short pain sequence. The arrow labeled external event denotes chronology, not a call from the running-attack state function into the player's damage logic.*

The interruption does not merely skip a few animation frames. It also prevents the remaining damage attempts associated with `knight_runatk6()` through `knight_runatk9()` from occurring as part of this attack sequence.

This is an important connection between the mechanisms discussed in *Taking Damage and Feeling Pain* and the earlier chapters on scheduled thinking. A monster does not have to complete its behavior sequence before reacting to a game event.

Of course, not all nonfatal damage produces this result. If the pain deadline prevents a response, `knight_pain()` returns without initiating a pain sequence. Assuming no change of enemy or other scheduling change, the attack can continue despite the reduction in health.

### Recovering From Pain

The short pain sequence contains three state functions. Their default continuations progress through the sequence and then return to the first running state function.

The final state function is defined in `knight.qc` as follows:

```c
void()	knight_pain3	=[	$pain3,		knight_run1	] {};
```

The Knight does not resume the interrupted attack. There is no saved attack continuation to restore. The final pain state function schedules `knight_run1()` instead.

At nominal time `p + 0.3`, `knight_run1()` executes again. The Knight still has the player as its enemy and movement goal, and its health is still 55. There is no need to acquire the player again or call `HuntTarget()` simply to recover from pain.

Assume that the player has moved outside `RANGE_MELEE` by this point, so that the running logic resumes ordinary pursuit rather than immediately beginning another attack. The exact movement and attack outcome will depend on the situation when the function executes.

### Receiving Fatal Damage

The player now inflicts another 60 points of effective damage while the Knight is hunting. Its health decreases from 55 to -5.

This time, `T_Damage()` invokes `Killed()` and returns before the ordinary pain callback processing. `Killed()` switches the entity context to the Knight, assigns the attacker to `enemy`, increments `killed_monsters`, sends the killed-monster message, calls `ClientObituary()`, disables further damage and replaces the touch callback with `SUB_Null`.

It then calls `monster_death_use()`, which processes any applicable death-triggered map events. There are no such targets in our example. Finally, it invokes the registered death callback, `self.th_die()`.

The death callback is the behavior callback used by shared death processing to initiate the entity's particular death behavior. For our Knight, it refers to `knight_die()`.

The Knight's health is not less than -40, so `knight_die()` takes the normal death branch. Assume its random selection is less than 0.5, causing it to invoke `knight_die1()`.

```mermaid
flowchart TD
    A["T_Damage(): health becomes -5"] --> B["Killed()"]
    B -->|"First"| C["ClientObituary()"]
    B -->|"Then; after damage disabled"| D["monster_death_use()"]
    B -->|"th_die()"| E["knight_die()"]
    E -->|"Normal death; random below 0.5"| F["knight_die1()"]
    F -.-> G["knight_die2()"]
    G -.-> H["knight_die3()<br/>solid = SOLID_NOT"]
    H -.-> I["knight_die4() ... knight_die9()"]
    I -.-> J["knight_die10()"]
    J -. "Self-repeating continuation" .-> J
```

*Figure: Fatal damage initiates the first normal death sequence. Intermediate death state functions are grouped for readability. The Knight no longer executes its ordinary combat behavior.*

The immediate invocation of the first death state function replaces the running animation frame and continuation. As with pain, the transition does not have to wait for the current behavior sequence to finish.

### Remaining as a Corpse

The first normal death sequence contains ten state functions. At `knight_die3()`, the Knight changes its solidity to `SOLID_NOT`. At the final state function it reaches its persistent final pose.

The definition of that final state function is particularly interesting:

```c
void()	knight_die10=[	$death10,	knight_die10] {};
```

The default continuation is the same function. Every invocation establishes the final animation frame and schedules another invocation. The Knight no longer acquires enemies, moves toward them through the shared monster AI, or initiates attacks. Nevertheless, in the absence of another mechanism changing or removing the entity, scheduled thinking continues.

We will refer to the dead monster entity left by a normal death sequence as a corpse. This is a description of its condition, not a separate entity type or a new behavioral state variable. Its original entity still exists, but its properties and scheduled function have changed.

The alternative death mechanism, gibbing, does not follow this pattern. We will return to it shortly.

## The Complete Encounter Trace

We can now combine the individual stages of the example into a single trace. This table records the state of the Knight after each selected call chain has completed. A state function shown in the execution column may have been called immediately from another function rather than directly by the engine.

| Nominal game time | Function or call chain | `frame` afterward | `think` afterward | Health |
|---|---|---|---|---:|
| Map load | `monster_knight()` → `walkmonster_start()` | Not selected by a Knight state function yet | `walkmonster_start_go` | 75 |
| Deferred startup | `walkmonster_start_go()` → `knight_stand1()` | `$stand1` | `knight_stand2` | 75 |
| Before `t` | Standing state functions | Standing frame | Next standing state | 75 |
| `t` | `knight_stand4()` → `FindTarget()` → `FoundTarget()` → `HuntTarget()` | `$stand4` | `knight_run1` | 75 |
| `t + 0.1` | `knight_run1()` | `$runb1` | `knight_run2` | 75 |
| `t + 0.2` | `knight_run2()` | `$runb2` | `knight_run3` | 75 |
| `t + 0.3` | `knight_run3()` → attack selection → `knight_runatk1()` | `$runattack1` | `knight_runatk2` | 75 |
| `t + 0.4` | `knight_runatk2()` | `$runattack2` | `knight_runatk3` | 75 |
| `t + 0.5` | `knight_runatk3()` | `$runattack3` | `knight_runatk4` | 75 |
| `t + 0.6` | `knight_runatk4()` | `$runattack4` | `knight_runatk5` | 75 |
| `t + 0.7` | `knight_runatk5()` → damage attempt against player | `$runattack5` | `knight_runatk6` | 75 |
| `p` | Player's damage → `knight_pain()` → `knight_pain1()` | `$pain1` | `knight_pain2` | 55 |
| `p + 0.1` | `knight_pain2()` | `$pain2` | `knight_pain3` | 55 |
| `p + 0.2` | `knight_pain3()` | `$pain3` | `knight_run1` | 55 |
| `p + 0.3` | `knight_run1()` | `$runb1` | `knight_run2` | 55 |
| `d` | Fatal damage → `Killed()` → `knight_die()` → `knight_die1()` | `$death1` | `knight_die2` | -5 |
| `d + 0.2` | `knight_die3()` | `$death3` | `knight_die4` | -5 |
| `d + 0.9` | `knight_die10()` | `$death10` | `knight_die10` | -5 |

Here, `p` is the assumed time of nonfatal damage, with `t + 0.7 < p < t + 0.8`, and `d` is the later time of fatal damage, after hunting has resumed. Intermediate invocations are omitted where they do not illustrate a new transition. The `frame` column uses symbolic frame names rather than their numeric values.

The trace reveals three different forms of behavioral transition:

- Acquiring the player replaces the current continuation with a scheduled behavior entry point.
- Selecting an attack immediately invokes the first state function of a different behavior sequence.
- Receiving damage invokes an event handler that can replace an already scheduled continuation.

The same mechanisms also appear in other transitions. Recovering from pain, for example, is represented directly by the default continuation of its final state function.

```mermaid
sequenceDiagram
    participant P as Player / player game code
    participant K as Knight state functions
    participant S as Shared game logic
    participant E as Engine
    E->>K: monster_knight()
    K->>S: walkmonster_start()
    Note over S,E: Deferred startup scheduled
    E->>S: walkmonster_start_go()
    S->>K: th_stand()
    E->>K: Standing state functions
    Note over P,K: Player enters view
    K->>S: ai_stand() → FindTarget()
    Note over S: FoundTarget() → HuntTarget()
    Note over K,E: Running scheduled for t + 0.1
    E->>K: Running state functions
    K->>S: ai_run() → attack selection
    S->>K: knight_runatk1()
    E->>K: Running-attack states 2–5
    K->>S: ai_melee_side() → T_Damage()
    Note over P,S: Player receives damage
    P->>S: T_Damage() targeting Knight
    S->>K: knight_pain() → knight_pain1()
    Note over K,E: Attack continuation replaced
    E->>K: Pain states 2–3
    E->>K: knight_run1()
    P->>S: T_Damage() targeting Knight
    S->>K: knight_die() → knight_die1()
    E->>K: Remaining death state functions
    loop Normal corpse
        E->>K: knight_die10()
    end
```

*Figure: The encounter viewed as an execution sequence. Solid arrows represent immediate function calls, including the engine's invocation of game code when a scheduled think time is due. Notes identify scheduling and external events; calls grouped with an arrow inside a label omit intermediate invocations. Time progresses from top to bottom.*

> **🔴 EDITORIAL — EXPERIMENT:** Produce a corresponding observed trace, recording `time`, entity identity, function name, `frame`, `think`, `nextthink`, `enemy`, `goalentity` and `health` at the significant transitions. Capture fields after the full immediate call chain, not just on entry to the outer state function. Verify the interruption of `knight_runatk6()` and the repeated execution of the final death state function.

> **🔴 EDITORIAL — EXPERIMENT:** Capture a series of in-game screenshots showing standing, hunting, the running attack, the pain response and the final corpse from the same test encounter. Arrange the screenshots vertically or as a small contact sheet with legible labels. Check the asset-use permissions before publication.

*Figure: Selected poses from the observed Knight encounter, to be captured during the controlled experiment. The corresponding state functions should be identified beneath each screenshot.*

## Alternative Paths Through the Encounter

Our example followed a single path through the Knight's implementation. The other paths are assembled from the same mechanisms.

### Beginning With a Patrol

When a map entity identifies a `path_corner` through its `target` field, `walkmonster_start_go()` establishes the patrol point as both the movement target and the movement goal and invokes the walking behavior callback.

Recall from *Walking and Patrolling* that `t_movetarget()` changes these entity references when the Knight contacts its movement target without an enemy. When the patrol route terminates, it establishes a distant pause deadline and invokes the standing behavior callback. Standing logic can also initiate walking when the pause deadline expires, provided target acquisition has not succeeded.

Like the standing state functions, the walking state functions attempt target acquisition. Once the Knight acquires a player, `FoundTarget()` and `HuntTarget()` prepare the same running behavior that we examined in the example encounter.

The patrol route explains where the Knight was moving before it noticed the player, not a fundamentally different form of combat behavior.

### Acquiring an Enemy in Other Ways

The example used direct enemy acquisition through `FindTarget()`. The Knight can also acquire an enemy indirectly through the shared sight signal, respond to activation by another entity, or acquire a new enemy through damage processing.

| Mechanism | Connection to hunting |
|---|---|
| Direct or indirect enemy acquisition | Successful `FindTarget()` immediately invokes `FoundTarget()`. |
| Activation | Eligible `monster_use()` assigns `enemy` and schedules `FoundTarget()` for `time + 0.1`. |
| Nonfatal damage | Under applicable conditions, `T_Damage()` changes `enemy` and immediately invokes `FoundTarget()`. |

All three paths converge on `HuntTarget()`, but their timing differs. Activation involves another scheduled function before hunting is scheduled. Damage-induced hostility can establish a running continuation and then immediately replace it with a pain continuation during the same `T_Damage()` invocation.

In other words, enemy assignment and the initiation of a behavior sequence are related but distinct operations.

### Losing an Enemy

Our player survives, but consider what happens if the Knight's current enemy dies instead.

At the beginning of `ai_run()`, shared running logic checks whether `self.enemy.health` is less than or equal to zero. If so, it first assigns `world` to `enemy`.

If `oldenemy` identifies a living previous enemy, the function restores that enemy and calls `HuntTarget()`. Importantly, execution then continues within the same `ai_run()` invocation. The function can still consider an attack or request movement; a subsequent operation may replace the running continuation that `HuntTarget()` established.

Otherwise, `ai_run()` invokes the walking behavior callback when a movement target exists, or the standing behavior callback when it does not, and returns.

There is a qualification here: the walking branch does not explicitly restore `goalentity` from `movetarget`. The Knight can therefore begin executing walking state functions without necessarily restoring the patrol route as its movement goal. In addition, the first walking or standing state function can itself attempt target acquisition immediately.

> **🔴 EDITORIAL — EXPERIMENT:** Let a patrolling Knight acquire and then kill its player enemy in a controlled single-player test. Record `enemy`, `oldenemy`, `movetarget`, `goalentity`, `think` and actual displacement during the transition. Establish whether the original patrol resumes and under what conditions. The absence of an explicit goal restoration in `ai_run()` is source-verified; the observed movement outcome is not.

### Alternative Attack, Pain and Death Sequences

The example encounter included a running attack, short pain and the first normal death sequence. Their alternatives are already familiar from the earlier chapters.

| Activity | Possible outcomes |
|---|---|
| Attack selection | Standing attack for eligible distance below 80; running attack otherwise within `RANGE_MELEE` |
| Nonfatal damage | No pain sequence if the pain deadline prevents it; otherwise short or long pain |
| Fatal damage | Gibbing if health is below -40; otherwise one of the two normal death sequences |

Both attack sequences and both pain sequences default to `knight_run1()` on completion. Each normal death sequence reaches a self-repeating final state function.

Gibbing, in contrast, is the destruction of the monster's ordinary body representation through the head and gib effects. For the Knight, `knight_die()` calls `ThrowHead()` and calls `ThrowGib()` three times. `ThrowHead()` in `player.qc` changes the original entity into a bouncing head and sets its `nextthink` to -1, preventing its previous monster continuation from being invoked through ordinary scheduled thinking. The three gib entities have their own physics and scheduled removal functions.

This does not represent another sequence of Knight animation state functions. It is an alternative consequence of fatal damage.

## The Complete Conceptual State Diagram

We have now seen the main paths through the Knight's implementation. We can bring them together in a conceptual finite state machine, using the high-level behaviors as its states.

First, consider the behavior sequences defined in `knight.qc` that participate in ordinary encounters.

| Behavior sequence | Behavior entry point | State functions | Default outcome on completion |
|---|---|---:|---|
| Standing | `knight_stand1()` | 9 | Repeat standing |
| Walking | `knight_walk1()` | 14 | Repeat walking |
| Running | `knight_run1()` | 8 | Repeat running |
| Standing attack | `knight_atk1()` | 10 | Begin running |
| Running attack | `knight_runatk1()` | 11 | Begin running |
| Short pain | `knight_pain1()` | 3 | Begin running |
| Long pain | `knight_painb1()` | 11 | Begin running |
| First normal death | `knight_die1()` | 10 | Repeat `knight_die10()` |
| Second normal death | `knight_dieb1()` | 11 | Repeat `knight_dieb11()` |

These nine behavior sequences account for 87 state functions. We will use hunting to describe the high-level behavior that encompasses ordinary running and pursuit logic, rather than treating hunting as another animation sequence.

The diagram is divided into several panels so that each part remains readable. Together, they describe the ordinary behavioral paths available to the Knight, including externally initiated transitions. They do not attempt to represent every possible value of every entity field or every immediate call chain.

### Initialization, Standing and Patrolling

The first part of the model describes how the Knight begins behaving and how it acquires an enemy.

```mermaid
flowchart TD
    S["Creation: monster_knight()"] -. "walkmonster_start() schedules startup" .-> I["Deferred initialization"]
    I -->|"No patrol point: th_stand()"| A["Standing"]
    I -->|"Path corner found: th_walk()"| B["Walking"]
    A -. "Default sequence repeats" .-> A
    B -. "Default sequence repeats" .-> B
    A -->|"No enemy acquired; pause expires: th_walk()"| B
    B -- "Touch event at route end: t_movetarget() calls th_stand()" --> A
    A -->|"Successful FindTarget()"| F["FoundTarget()"]
    B -->|"Successful FindTarget()"| F
    U["Eligible monster_use()"] -. "Schedules FoundTarget()" .-> F
    F --> T["HuntTarget()"]
    T -. "Schedules th_run" .-> H["Hunting"]
```

*Figure: Initialization, standing, patrolling and acquisition of an enemy. Each high-level behavior represents a collection of state functions. The route-end transition is initiated through a touch event during movement; the activation path can replace an existing continuation of an eligible living Knight.*

The diagram also distinguishes the successful target-acquisition path from the use callback path. Both eventually reach `HuntTarget()`, but activation schedules `FoundTarget()` rather than calling it immediately.

Damage-induced enemy acquisition is included in the damage panel below because a pain response can replace the resulting running continuation.

### Hunting and Attacking

The next part of the model describes the decisions made while hunting.

```mermaid
flowchart TD
    H["Hunting: running state function calls ai_run()"]
    H --> E{"Current enemy dead or absent?"}
    E -- "Yes" --> O{"Living previous enemy?"}
    O -- "Yes" --> R["Restore enemy; immediately call HuntTarget()"]
    O -- "No" --> M{"Movement target exists?"}
    M -->|"Yes: th_walk()"| W["Walking"]
    M -->|"No: th_stand()"| S["Standing"]
    E -- "No" --> A{"Ordinary attack selection succeeds?"}
    R -- "Continue the same ai_run() invocation" --> A
    A -- "No" --> G["Request goal-directed movement"]
    G -. "Ordinary running continuation; may be reset by HuntTarget()" .-> H
    A -- "Yes" --> K["knight_attack()"]
    K -->|"Viewing-position distance below 80"| X["Standing attack"]
    K -->|"Viewing-position distance at least 80"| Y["Running attack"]
    X -. "Final default continuation" .-> H
    Y -. "Final default continuation" .-> H
```

*Figure: Conceptual hunting and attack transitions for an ordinary single-player Knight. Arrows into decision nodes represent control flow within shared game logic; named function calls and dashed scheduled continuations retain their usual meanings. The attack-selection decision includes visibility, the attack path and `RANGE_MELEE`. Walking and standing entry points can themselves immediately attempt target acquisition.*

The running behavior sequence contains the principal decisions associated with an established enemy. The attack behavior sequences then carry out the selected attack and ordinarily return to running.

The distinction is important. The running state functions repeatedly consider whether an attack should begin, but the attack state functions do not repeatedly invoke `CheckAttack()`. They execute the movement and damage attempts associated with the attack already selected.

The shared running logic also contains branches for cooperative target acquisition and pending attack or sliding states, which are not part of the ordinary single-player Knight path shown here. The former can invoke `FindTarget()` and replace the enemy and schedule; the latter are shared branches that the Knight does not explicitly select in its ordinary implementation.

### Transitions Caused by Nonfatal Damage

Nonfatal damage can affect a Knight during any applicable living behavior. It does not belong exclusively to the hunting or attacking part of the model.

```mermaid
flowchart TD
    A["Damage applied to living Knight: health remains above zero"]
    A -- "Control flow within T_Damage()" --> B{"Change of enemy permitted?"}
    B -- "Yes" --> C["Assign enemy; retain previous player enemy if applicable"]
    C --> D["FoundTarget()"]
    D --> E["HuntTarget()"]
    E -. "Establishes running continuation, subject to replacement" .-> R["Hunting"]
    E -- "Return to T_Damage()" --> P["knight_pain() via th_pain"]
    B -->|"No: existing enemy unchanged"| P
    P -- "Pain deadline not reached" --> N["No pain-induced scheduling change"]
    P -->|"Deadline permits; random below 0.85"| S["Short pain"]
    P -->|"Deadline permits; random at least 0.85"| L["Long pain"]
    S -. "Final default continuation" .-> R
    L -. "Final default continuation" .-> R
```

*Figure: Nonfatal damage can cause both a change of enemy and a change of behavior. The pain callback executes after applicable enemy reassignment, so an immediate pain state function can replace the continuation established by `HuntTarget()`. The no-pain outcome leaves whatever continuation exists at that point intact.*

A pain response can interrupt standing, walking, running or attacking, and under applicable timing conditions can interrupt a pain sequence already in progress. The two pain sequences are not necessarily followed by a return to the behavior that was interrupted. Their default outcome is the first running state function.

This can lead to another decision when the running logic resumes. If the Knight does not have a living enemy, for example, `ai_run()` examines whether it should restore a previous enemy, walk or stand.

### Transitions Caused by Fatal Damage

Fatal damage follows a different path through the shared damage-processing logic.

```mermaid
flowchart TD
    A["Damage applied to living Knight: health at or below zero"] --> B["Killed()"]
    B -->|"Before death callback"| U["monster_death_use()"]
    B -->|"th_die()"| C["knight_die()"]
    C -->|"Health below -40"| G["ThrowHead() and ThrowGib() calls"]
    C -->|"Normal death; random below 0.5"| D["First death sequence"]
    C -->|"Normal death; random at least 0.5"| E["Second death sequence"]
    G -- "Resulting entity configuration" --> H["Bouncing head; separate gib entities"]
    D -. "Default sequence progresses" .-> I["knight_die10(): corpse"]
    E -. "Default sequence progresses" .-> J["knight_dieb11(): corpse"]
    I -. "Self-repeating continuation" .-> I
    J -. "Self-repeating continuation" .-> J
```

*Figure: Fatal damage can interrupt any damageable living behavior. Both normal death sequences reach a self-repeating final state function. Gibbing instead replaces the original monster's ordinary body representation and disables its previous think schedule.*

These are the final outcomes of the ordinary Knight encounter. Neither normal death nor gibbing returns to hunting through its ordinary continuation.

### The Bowing Sequences

There is one more part of `knight.qc` that does not fit into the ordinary encounter diagram.

The file contains ten additional state functions named `knight_bow1()` through `knight_bow10()`. The first five select kneeling animation frames and the fifth schedules itself. The remaining five reverse through the kneeling frames, select a walking frame and eventually schedule `knight_walk1()`.

The following diagram shows their default continuations.

```mermaid
flowchart TD
    A["knight_bow1()"] -.-> B["knight_bow2() ... knight_bow4()"]
    B -.-> C["knight_bow5()"]
    C -. "Self-repeating continuation" .-> C
```

```mermaid
flowchart TD
    A["knight_bow6()"] -.-> B["knight_bow7() ... knight_bow9()"]
    B -.-> C["knight_bow10()"]
    C -.-> D["knight_walk1()"]
```

*Figure: Default continuations of the Knight's two bowing sequences. The two panels are separate because no default continuation connects the first sequence to the second. Every bowing state function calls `ai_turn()`, which can initiate hunting if target acquisition succeeds.*

These state functions are not merely animation data. They contain executable game logic. However, neither sequence is registered as a behavior callback in `monster_knight()`, and a search of the supplied QuakeC source finds no call site or function-reference assignment that initiates either sequence outside its own definitions. The forward declarations of `knight_bow1()` and `knight_bow6()` in `ai.qc` are not invocations.

We therefore exclude the bowing sequences from the ordinary encounter model while including them in our inventory of the Knight's source code. In total, `knight.qc` defines 97 state functions, of which 87 belong to the ordinary behavior sequences listed above.

> **🔴 EDITORIAL — HISTORY:** Investigate earlier source releases, map entity definitions and development material for evidence of the intended use of the Knight's bowing sequences. The absence of an ordinary initiation path in the supplied source is verified; their original purpose and development history have not been established.

### A Conceptual Model, Not a Literal State Machine

The preceding diagrams describe the Knight as a finite state machine at the level of high-level behaviors. They help us reason about the Knight, but they do not correspond to a centralized state-dispatch function or a set of explicit high-level state constants in the source.

A state in the conceptual diagram may encompass several state functions. A transition may correspond to an immediate call, a scheduled continuation, or a decision made in response to an external event. In some cases, a transition modifies the scheduled function without immediately changing the animation frame. In others, an entire new state function executes before the original call chain returns.

We have seen all of these possibilities in the example encounter. The next question is where the information needed to implement this conceptual state machine actually resides.

## Where the Knight's Behavioral State Resides

Suppose we could inspect the Knight at some point during an encounter. Which entity field would tell us what it was doing?

There is no single field that answers this question completely.

### The Different Levels of State

After an uninterrupted call to `knight_run3()`, the Knight displays `$runb3` and has scheduled `knight_run4()`. We can describe its high-level behavior as hunting. However, the terms animation frame, scheduled continuation and high-level behavior refer to different things.

The distinction becomes clear when we compare the execution of two invocations of `knight_stand4()`: one in which target acquisition fails, and one in which it succeeds.

```mermaid
flowchart TD
    A["knight_stand4() begins"] -->|"Immediate call"| B["ai_stand()"]
    B --> C["FindTarget()"]
    C -- "Unsuccessful; call returns" --> D["After call chain:<br/>frame = $stand4<br/>think = knight_stand5<br/>enemy = world<br/>goalentity = world"]
    C -->|"Successful"| E["FoundTarget()"]
    E --> F["HuntTarget()"]
    F -- "Result after call chain" --> G["frame = $stand4<br/>think = knight_run1<br/>enemy = player<br/>goalentity = player"]
    D -.-> H["knight_stand5()"]
    G -.-> I["knight_run1()"]
```

*Figure: Two possible outcomes of the same standing state function, under the initial conditions of our encounter. The rectangles containing entity fields are snapshots after the immediate call chain, not executable functions. The animation frame is the same, but the enemy, movement goal and continuation differ.*

The Knight can therefore display a standing animation frame while already having acquired an enemy and prepared to hunt. Observing its animation frame alone would not tell us which behavior will execute next.

Similarly, observing `think` alone would tell us which function is scheduled, but not necessarily the currently selected pose or whether another event will replace that scheduled function before it executes.

### Behavior Callbacks and Scheduled Functions

Recall the behavior callback assignments from the spawn function at the beginning of our encounter. Those assignments establish the entry points for the Knight's behaviors. They do not identify its currently active behavior.

For example, `th_run` refers to `knight_run1` while the Knight stands, walks, attacks, reacts in pain or dies normally. This reference remains available even when the Knight is not hunting.

The `think` field is different. It identifies the function currently scheduled for subsequent execution, with its associated time stored in `nextthink`. During ordinary behavior sequences, the value of `think` changes with each state function. It can also be replaced by another function or event handler.

```mermaid
flowchart TD
    subgraph R["Registered behavior callbacks"]
        direction TB
        S["th_stand = knight_stand1"]
        W["th_walk = knight_walk1"]
        T["th_run = knight_run1"]
        M["th_melee = knight_atk1"]
        P["th_pain = knight_pain"]
        D["th_die = knight_die"]
    end
    subgraph Q["Scheduled functions at selected points in the encounter"]
        direction TB
        A["Standing: think = knight_stand5"]
        B["Enemy acquired: think = knight_run1"]
        C["Attack started: think = knight_runatk2"]
        E["Pain initiated: think = knight_pain2"]
        F["Corpse: think = knight_die10"]
        A -- "Later snapshot" --> B
        B -- "Later snapshot" --> C
        C -- "Later snapshot" --> E
        E -- "Later snapshot" --> F
    end
    R -- "Same entity; independent sets of fields" --> Q
```

*Figure: Registered behavior callbacks remain unchanged during the example encounter, whereas the scheduled function changes repeatedly. Arrows between the lower snapshots represent chronology, not calls or continuations. The relationship between the two groups is structural.*

The separation of these fields allows shared game logic to initiate a behavior through a stable function reference without needing to know which state function the monster last executed.

### Runtime State Within the Entity

The Knight's runtime state is distributed across many entity fields. The following table groups the most relevant ones according to their roles in our encounter.

| Role | Representative entity fields |
|---|---|
| Appearance and selected animation frame | `model`, `frame` |
| Scheduled execution | `think`, `nextthink` |
| Registered behavior callbacks | `th_stand`, `th_walk`, `th_run`, `th_melee`, `th_missile`, `th_pain`, `th_die` |
| Enemy relationships | `enemy`, `oldenemy` |
| Movement goals and targets | `goalentity`, `movetarget` |
| Map-defined relationships | `target`, `targetname`, `spawnflags` |
| Position and orientation | `origin`, `angles`, `ideal_yaw`, `yaw_speed`, `view_ofs` |
| Physical condition | `mins`, `maxs`, `solid`, `movetype`, `flags`, `velocity` |
| Damage and health | `health`, `takedamage` |
| Timing information | `pausetime`, `pain_finished`, `attack_finished`, `search_time`, `show_hostile` |
| Engine-facing event callbacks | `touch`, `use` |

Some of these fields remain relatively stable throughout the encounter, while others change continually. The registered behavior callbacks, model and bounding box are generally established during initialization. The scheduled function, animation frame, position and orientation can change repeatedly. Health and enemy relationships change in response to particular events or decisions.

Many of the values also depend on other entities. `enemy` identifies another entity rather than containing a copy of that entity's position or health. `ai_run()` examines the current properties of the referenced entity each time it executes its decisions.

The Knight's behavior thus depends both on the information stored in its own entity and on its relationships with the rest of the game world.

### Runtime State Outside the Entity

The Knight's entity does not contain all the information used by its behavior.

For example, `ai_run()` calculates `enemy_vis`, `enemy_infront`, `enemy_range` and `enemy_yaw`, which are shared global variables declared in `fight.qc`. It also establishes `movedist`, a global declared in `defs.qc`. These values provide information for subsequent operations within the running logic and associated attack or movement helpers.

They should not be interpreted as independent, persistent fields belonging to each Knight. Another invocation of shared monster AI may assign different values to them.

The shared sight signal is also represented by global variables, but has a different role. `sight_entity` and `sight_entity_time`, declared in `ai.qc`, remain available across monster invocations so that another monster may consider the recently alerted entity during target acquisition.

Other relevant information resides in the engine and elsewhere in the game code: the current game time, map geometry, positions and properties of other entities, collision conditions, and the results of random-number generation.

```mermaid
flowchart TD
    subgraph K["Knight entity"]
        direction TB
        A["Frame, think, nextthink"]
        B["Enemy and movement references"]
        C["Health, deadlines, position, flags"]
        D["Registered behavior callbacks"]
    end
    subgraph G["Other game state"]
        direction TB
        E["Shared AI globals and sight signal"]
        F["Player and other entity properties"]
        H["Time, skill, game mode, random values"]
    end
    subgraph W["Engine and world"]
        direction TB
        J["Map geometry and collision conditions"]
        L["Movement and spatial-query results"]
    end
    K -- "Entity fields and callbacks" --> X["Executing monster-specific code and shared game logic"]
    G -- "Shared information and entity context" --> X
    W -- "Built-in results and events" --> X
    X -- "Reads and modifies runtime state" --> Y["Knight's subsequent condition and scheduled behavior"]
```

*Figure: Information affecting the Knight's behavior is distributed across the monster entity, other game state and the engine. Arrows denote information dependencies and effects, not function calls. The executing code is not a centralized behavioral controller.*

Inspecting all the fields of a Knight provides a great deal of information about its current condition, but it does not in itself establish everything that will happen when its next function executes.

### What About `attack_state`?

The shared monster AI contains an entity field named `attack_state` and constants such as `AS_STRAIGHT`, `AS_SLIDING`, `AS_MELEE` and `AS_MISSILE`.

It is tempting to interpret this field as the monster's current behavioral state. For the Knight, however, this would be misleading.

The Knight's spawn function does not initialize `attack_state`, and its ordinary behavior sequences do not assign these constants. Its usual attack-selection path calls `knight_attack()`, which immediately invokes an attack state function. It does not assign `AS_MELEE` to indicate that a sword swing is underway.

The shared running logic does examine `attack_state`. Other monsters use it to represent conditions relevant to attack execution and movement. We will investigate these mechanisms when studying those monsters, rather than treating the field as a general state enumeration for the Knight.

### Comparing Snapshots of the Knight

We can summarize several important points in the example encounter by comparing their runtime state. The following snapshots are taken after the relevant immediate call chain has completed.

| Condition | `frame` | `think` | `enemy` | `goalentity` | Health |
|---|---|---|---|---|---:|
| Standing, no enemy acquired | `$stand4` | `knight_stand5` | `world` | `world` | 75 |
| Player just acquired | `$stand4` | `knight_run1` | Player | Player | 75 |
| First running state executed | `$runb1` | `knight_run2` | Player | Player | 75 |
| Attack initiated from running | `$runattack1` | `knight_runatk2` | Player | Player | 75 |
| Damage interrupts attack | `$pain1` | `knight_pain2` | Player | Player | 55 |
| Hunting resumes | `$runb1` | `knight_run2` | Player | Player | 55 |
| Final normal death state | `$death10` | `knight_die10` | Player | Player | -5 |

Notice that the first and second rows share an animation frame but have different scheduled functions and enemy relationships. The third and sixth rows share an animation frame and continuation, but have different health values and potentially different positions, timing restrictions and other properties.

In the final row, the Knight still has entity references identifying the player as its enemy and movement goal. That does not mean it is still hunting. Its scheduled function and physical condition are now very different.

These fields acquire meaning through the code that examines and modifies them. There is no need for a separate high-level behavioral state value to describe the Knight to the implementation.

## A Map of the Knight's Implementation

The example encounter has taken us through several source files, sometimes crossing between them several times in a single call chain. We can now organize these files according to their role in implementing the Knight.

### Monster-Specific Code

The natural starting point remains `knight.qc`. It contains the spawn function, behavior callback assignments, state functions, pain callback and death callback. It establishes the Knight's physical properties, selects its animation frames, specifies movement requests and the timing of damage attempts, and selects its pain and death sequences.

It does not independently implement the mechanisms responsible for interpreting a map patrol route, acquiring an enemy, navigating the world, processing damage or scheduling thinking. It makes use of other game code and engine built-in functions for these operations.

The following table provides a map of the most important QuakeC functions encountered in our study.

| Source file | Important functions or definitions | Responsibility in the Knight encounter |
|---|---|---|
| `knight.qc` | `monster_knight()`, `knight_stand*`, `knight_walk*`, `knight_run*`, `knight_atk*`, `knight_runatk*`, `knight_pain*`, `knight_die*` | Monster configuration, state functions, pain and death handling |
| `monsters.qc` | `walkmonster_start()`, `walkmonster_start_go()`, `monster_use()`, `monster_death_use()` | Shared initialization, activation and death-triggered events |
| `ai.qc` | `path_corner()`, `movetarget_f()`, `t_movetarget()`, `ai_stand()`, `ai_walk()` | Standing, patrolling and changes of movement target |
| `ai.qc` | `FindTarget()`, `range()`, `visible()`, `infront()`, `FoundTarget()`, `SightSound()`, `HuntTarget()` | Enemy acquisition and preparation for hunting |
| `ai.qc` | `ai_run()`, `CheckAnyAttack()`, `ai_painforward()`, `ai_turn()` | Running decisions, attack dispatch and common movement-related operations |
| `fight.qc` | `CheckAttack()`, `knight_attack()`, `ai_face()`, `ai_charge()`, `ai_charge_side()`, `ai_melee()`, `ai_melee_side()` | Attack eligibility, selection, movement and damage attempts |
| `combat.qc` | `T_Damage()`, `Killed()`, `CanDamage()` | Damage eligibility, health changes, reaction and death processing |
| `subs.qc` | `SUB_AttackFinished()`, `SUB_UseTargets()`, `SUB_Null()`, `SUB_Remove()` | Shared utility functions, timing and target activation |
| `player.qc` | `ThrowHead()`, `ThrowGib()` | Head and gib effects |
| `client.qc` | `ClientObituary()` | Shared obituary and death-related processing |
| `defs.qc` | Entity fields, constants, built-in function declarations | Shared definitions used across the implementation |

The file containing a function is not always the best indication of how specific its logic is to a particular monster. `knight_attack()`, for example, is defined in `fight.qc`, while the Knight's sight sound is selected in `SightSound()` in `ai.qc`.

### The Role of the Engine

We have also followed selected operations into the engine source. The engine provides the execution environment and implements the built-in functions used by the game code.

| Operation | Engine source file | Relevant implementation |
|---|---|---|
| Load map entities and invoke spawn functions | `pr_edict.c` | `ED_LoadFromFile()` |
| Execute QuakeC state functions | `pr_exec.c` | `PR_ExecuteProgram()`, `OP_STATE` |
| Execute scheduled thinking | `sv_phys.c` | `SV_RunThink()` |
| Supply a player candidate | `pr_cmds.c` | `PF_checkclient()` |
| Perform line traces | `pr_cmds.c` | `PF_traceline()` |
| Turn toward a desired yaw | `pr_cmds.c` | `PF_changeyaw()` |
| Attempt direct movement | `pr_cmds.c` | `PF_walkmove()` |
| Attempt goal-directed movement | `sv_move.c` | `SV_MoveToGoal()` |
| Attempt movement steps | `sv_move.c` | `SV_movestep()` |
| Examine floor support and candidate directions | `sv_move.c` | `SV_CheckBottom()`, `SV_NewChaseDir()` |

The engine implements the operations that make the Knight's movement and interaction with the world possible, but it does not need a special engine routine for deciding when the Knight should swing its sword. That decision is implemented in QuakeC.

### The Complete Implementation Map

We can represent the major relationships between these parts of the implementation as follows.

```mermaid
flowchart TD
    subgraph QC["QuakeC game code"]
        direction TB
        K["knight.qc<br/>Spawn, callbacks, state functions"]
        M["monsters.qc<br/>Startup, use and death events"]
        A["ai.qc<br/>Patrol, perception, hunting"]
        F["fight.qc<br/>Attack selection and melee"]
        C["combat.qc<br/>Damage and death processing"]
        K -->|"walkmonster_start()"| M
        M -->|"Registered stand or walk callback"| K
        K -->|"ai_stand(), ai_walk(), ai_run()"| A
        A -->|"CheckAttack()"| F
        F -->|"Knight attack entry point"| K
        K -->|"Attack helpers"| F
        F -->|"T_Damage(), CanDamage()"| C
        C -->|"Pain and death callbacks"| K
        C -->|"monster_death_use()"| M
        C -->|"FoundTarget() on applicable damage"| A
    end
    S["subs.qc, player.qc, client.qc, defs.qc<br/>Shared utilities, death effects, declarations"]
    QC -- "Uses supporting code and definitions" --> S
    E["Quake engine<br/>Execution, thinking, physics, spatial queries, movement"]
    QC -- "Calls built-in functions" --> E
    E -- "Executes scheduled game code and invokes callbacks" --> QC
```

*Figure: Selected function-call relationships among the main source files used by the Knight. The named arrows between files represent immediate calls, including indirect calls through behavior callbacks. The labeled arrows to shared definitions and the engine represent broader dependencies and interaction. Deferred execution is not depicted as a direct call between files.*

This is a map of the implementation rather than a complete function call graph. Its purpose is to establish where the major operations reside and how the monster-specific code interacts with shared mechanisms.

It also demonstrates why reading `knight.qc` alone is insufficient for understanding the Knight completely. We need to follow the calls into shared code, understand the conditions under which control returns to the Knight, and understand when execution instead returns to the engine until another function is due.

## What Makes the Knight a Monster?

The Knight's model contains a collection of animation frames, and its source file defines state functions that select those frames. Neither a model nor its animation sequence, however, is sufficient to produce a monster that responds to a player.

Three properties of the implementation are particularly important.

### Animation With Associated Game Logic

Each state function coordinates the selection of an animation frame with scheduling and applicable game logic.

For the standing Knight, this means attempting target acquisition. For the walking Knight, it means attempting target acquisition and requesting movement. For the running Knight, it means evaluating an enemy, considering attacks and attempting goal-directed movement. For an attacking Knight, it means performing the movement and damage attempts associated with particular points in the attack sequence.

These operations give the visible activities of the Knight consequences in the game world. They also allow changes in the game world to influence which animation and behavior follow.

### Behavior That Depends on the Game World

The Knight can execute the same state function repeatedly without always producing the same outcome.

A particular running state function may request movement during one invocation, immediately initiate an attack during another, and initiate standing or walking during another if the enemy has died. A particular attack state function may cause damage when the enemy is within melee reach, but fail to do so when the enemy has moved away.

These differences are not represented by separate animation sequences for every possible encounter. They arise because the same functions examine different conditions in the game world at the time of execution.

### Interruptible Behavior and Shared Logic

The Knight's scheduled continuation is not a commitment to finish the current behavior sequence. Target acquisition, attack selection and damage processing can change what is scheduled next.

Much of the logic responsible for these changes resides outside `knight.qc`. Shared monster AI can acquire an enemy and initiate the Knight's registered running behavior. Shared damage processing can invoke its pain or death callback. The Knight-specific state functions, in turn, make use of shared functions for perception, movement and combat.

The monster is therefore the entity together with the behavior implemented by these cooperating functions, operating within the changing game world.

## What Would Another Melee Monster Require?

Our understanding of the Knight gives us a useful starting point for considering another ordinary walking melee monster.

We would not necessarily need to implement target acquisition, general pursuit, damage processing or engine movement again. Much of that behavior is already available through shared monster AI and shared game logic.

The monster-specific code would nevertheless need to establish the properties and behaviors that distinguish the new monster.

| Component | What might differ from the Knight |
|---|---|
| Resources | Model, animation frames and sounds |
| Physical properties | Bounding box, health and other entity properties |
| Standing, walking and running | Behavior sequences and requested movement distances |
| Melee attacks | Attack variants, movement, timing of damage attempts and damage calculation |
| Pain response | Available sequences, selection conditions and pain deadline |
| Death response | Death sequences, physical changes and effects |
| Spawn function | Classname-specific setup and behavior callback registration |

A new monster need not have the same number of state functions or the same attack variants. Its state functions can call appropriate shared helpers, or implement different operations when required.

The following table identifies some of the operations that can potentially be reused by a conventional walking melee monster.

| Shared operation | Representative functions |
|---|---|
| Two-phase initialization | `walkmonster_start()`, `walkmonster_start_go()` |
| Standing and patrolling | `ai_stand()`, `ai_walk()` |
| Enemy acquisition | `FindTarget()`, `FoundTarget()` |
| Hunting | `HuntTarget()`, `ai_run()` |
| Attack eligibility | `CheckAnyAttack()`, `CheckAttack()` |
| Applicable melee helpers | `ai_charge()`, `ai_melee()`, `ai_melee_side()` |
| Damage and death processing | `T_Damage()`, `Killed()` |

There are also places where adding or customizing a monster may require changes to shared code. The Knight illustrates this directly. Its sight sound is selected by a classname test in `SightSound()`, and its special choice between standing and running attacks is reached through a classname test in `CheckAttack()`.

A new monster using the generic melee branch may simply register its own `th_melee` callback, whereas one requiring a distinct selection policy may need additional logic. Registering a new monster's callbacks does not automatically supply all monster-specific decisions.

We are not going to implement another monster here. The point is that we now understand the responsibilities that such an implementation would need to fulfill, the mechanisms already available, and the places where additional code may be necessary.

## Summary

We began this part of the book with a tour of the Knight and its recognizable activities. We can now explain those activities as the consequences of a complete implementation.

The Knight is created from a map entity, configured with physical properties and behavior callbacks, and given an initial scheduled function. Its state functions coordinate animation frames, game logic and scheduled continuations. Shared monster AI allows it to acquire an enemy, pursue it and initiate attacks. Its attack sequences perform movement and damage attempts, while shared damage-processing logic allows external events to change its enemy, interrupt its behavior or initiate death.

Its high-level behaviors can be described using a conceptual state diagram, but its runtime state is distributed across entity fields, shared game state and its relationships with the world. There is no single function that executes an entire encounter and no single field that represents all of its behavioral state.

The Knight is a comparatively simple monster, yet understanding it has required us to investigate most of the mechanisms involved in implementing an ordinary Quake monster. We have now followed those mechanisms from the creation of the entity through its final death behavior.

This completes our study of the Knight. We have a reference against which the implementation of other monsters can be understood, and a way of investigating unfamiliar behaviors without needing to begin again from first principles.
