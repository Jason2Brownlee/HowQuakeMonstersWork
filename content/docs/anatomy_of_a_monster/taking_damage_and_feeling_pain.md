---
title: "Taking Damage and Feeling Pain"
weight: 190
draft: true
---

# Taking Damage and Feeling Pain

So far, we have examined the Knight primarily as the initiator of actions. It finds an enemy, pursues that enemy, decides to attack, and attempts to inflict damage with its sword. Now consider the same encounter from the other direction. What happens when the player attacks the Knight?

A hit may interrupt the Knight's attack. It may play a pain sound, briefly stop moving, or stagger before returning to hunting. On other occasions, the Knight continues its current behavior despite losing health. A hit can also awaken an idle Knight or provoke it into attacking another monster.

These effects are not a single operation. Shared game logic applies damage and establishes enemy relationships, while monster-specific code decides how to respond to pain. In this chapter, we follow the connection between `T_Damage()` in `combat.qc` and `knight_pain()` in `knight.qc`. We concentrate on hits that the Knight survives. Fatal damage is the subject of the next chapter.

## Receiving Damage

In the previous chapter, we encountered `T_Damage()` at the end of a successful melee damage attempt. The same function receives damage from many other sources, including weapons and environmental hazards. It operates on entities rather than specifically on players or monsters.

The function declaration in `combat.qc` identifies four inputs:

```c
void(entity targ, entity inflictor, entity attacker, float damage) T_Damage=
```

The three entity arguments describe different roles in an interaction.

| Argument | Description |
| --- | --- |
| `targ` | The entity receiving damage. |
| `inflictor` | The entity directly responsible for delivering the damage. |
| `attacker` | The entity credited with causing the damage. |
| `damage` | The requested amount of damage, before adjustments made by this function. |

For a direct melee attack, the attacker and inflictor can be the same entity. For a projectile attack, they can be different. Consider an ordinary nail striking a Knight. The touch callback `spike_touch()` in `weapons.qc` includes the following call:

```c
T_Damage (other, self, self.owner, 9);
```

At this point, `self` refers to the nail, `other` refers to the contacted Knight, and `self.owner` identifies the entity that launched the nail. The fourth argument requests nine points of damage.

```mermaid
flowchart TD
    P["Player<br/>attacker"] -->|Launches| N["Nail<br/>inflictor"]
    N -->|Contacts| K["Knight<br/>targ"]
    N -->|owner field| P
```

*Figure: The entities involved when a player's nail damages a Knight. Arrows describe events or the entity reference identified by the `owner` field, as labeled.*

The distinction matters because different parts of `T_Damage()` use different entities. For example, the function uses the attacker when determining whether damage should provoke a monster. We want the Knight to become hostile toward the player, not toward the nail that delivered the damage.

Note that `targ` is a local parameter of `T_Damage()`. It is unrelated to the string-valued `target` entity field encountered when studying patrol routes.

## Applying Damage

The first part of `T_Damage()` is concerned with processing the requested damage. Its implementation serves multiple kinds of entities, so not every operation is relevant to an ordinary Knight.

The function first checks whether the receiving entity can take damage:

```c
if (!targ.takedamage)
	return;
```

Recall that `walkmonster_start_go()` in `monsters.qc` assigns `DAMAGE_AIM` to a walking monster's `takedamage` field. An initialized Knight therefore passes this test.

The remainder of the damage-processing operations precede the monster's response to pain. The following table summarizes them in source order.

| Operation | Effect on an ordinary Knight |
| --- | --- |
| Record `damage_attacker` | Establishes a shared global used by other game logic. |
| Check the attacker's Quad Damage deadline | May multiply the requested damage by four. |
| Calculate armor absorption and update armor fields | An ordinary Knight has no armor to absorb damage. |
| Calculate `take` | Determines how much health to subtract if damage is applied. |
| Accumulate client damage information | Skipped because the Knight does not have `FL_CLIENT`. |
| Add momentum | Skipped because the Knight uses `MOVETYPE_STEP`. |
| Check godmode and invincibility | May return before health is reduced; these protections are not ordinarily present on the Knight. |
| Check teamplay damage avoidance | May return under the specified team conditions; not normally relevant to a Knight. |
| Subtract health | Applies the calculated damage. |
| Check for death | Determines whether execution reaches the surviving-entity response. |

The armor calculation produces an amount named `save`, representing damage absorbed by armor. The remaining amount is rounded upward to obtain `take`:

```c
take = ceil(damage-save);
```

For an ordinary unarmored Knight, `take` is the rounded-up requested damage, after any Quad Damage multiplication. This value is subtracted from the Knight's health if execution reaches the following code in `combat.qc`:

```c
targ.health = targ.health - take;

if (targ.health <= 0)
{
	Killed (targ, attacker);
	return;
}
```

The distinction between fatal and nonfatal damage is important. If the Knight's health is reduced to zero or less, the function calls `Killed()` and returns. The surviving-entity response, including the ordinary pain callback, is not executed on this path.

The Knight begins with 75 health. Suppose an ordinary nail hits a previously undamaged Knight without Quad Damage or any applicable protection. The requested damage is nine, `take` is nine, and its health becomes 66. This reduction takes place before any decision about a pain sequence.

```mermaid
flowchart TD
    A["T_Damage(targ, inflictor, attacker, damage)"] --> B{"targ.takedamage nonzero?"}
    B -->|No| X[Return]
    B -->|Yes| C["Record attacker, adjust damage,<br/>calculate armor absorption and take"]
    C --> D["Client damage and momentum handling<br/>when applicable"]
    D --> E{"Protection or teamplay<br/>causes early return?"}
    E -->|Yes| X
    E -->|No| F["targ.health = targ.health - take"]
    F --> G{"Health <= 0?"}
    G -->|Yes| H["Killed(targ, attacker)"]
    H --> X
    G -->|No| I["Process surviving entity's response"]
```

*Figure: Simplified execution flow of the damage-processing portion of `T_Damage()`. The boxes summarize source operations in order; the arrows show control flow rather than scheduled execution.*

### Damage and Momentum

Before subtracting health, `T_Damage()` contains a calculation that may add velocity to the receiving entity. Its condition is:

```c
if ( (inflictor != world) && (targ.movetype == MOVETYPE_WALK) )
```

Recall from the chapter on creating and starting a monster that `monster_knight()` configures the Knight with `MOVETYPE_STEP`, not `MOVETYPE_WALK`. The Knight does not receive this particular momentum addition when hit.

This is relevant to the longer of the Knight's two pain sequences. Although the Knight can move during that sequence, the movement is explicitly requested by its state functions. It is not a consequence of the momentum calculation above. This does not imply that the Knight can never be displaced by other game or engine mechanisms.

## Changing the Entity Context

The next portion of `T_Damage()` concerns the response of the entity that received damage and survived.

Most monster-specific functions operate on `self`. However, when a projectile invokes `T_Damage()`, `self` can still refer to that projectile. The shared function temporarily changes the entity context before invoking the monster's behavior callback:

```c
oldself = self;
self = targ;
```

The original value of `self` is preserved in the local variable `oldself`. From this point, the code can use `self` to refer to the damaged entity.

Recall the registration of the Knight's pain behavior callback in `monster_knight()`:

```c
self.th_pain = knight_pain;
```

After considering whether to assign a new enemy, `T_Damage()` invokes the registered behavior callback if one is present. The following excerpt includes the restoration of the original entity context:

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

For a Knight, `self.th_pain(attacker, take)` invokes `knight_pain()` with the attacker and the calculated health damage. The value of `self` during this invocation is the Knight, not the attacker or projectile.

This is an immediate function call. The callback may itself invoke a state function immediately, changing the Knight's animation frame and scheduled continuation before returning to `T_Damage()`. Subsequent state functions of the selected behavior sequence are executed later through the entity's thinking mechanism.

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

After the call returns, `spike_touch()` can continue its own execution and remove the nail. The Knight's modified health, enemy and scheduled continuation remain properties of the Knight. Restoring `self` does not undo those changes.

## Becoming Hostile When Damaged

In the chapter on finding an enemy, we examined the process by which `FindTarget()` selects and tests a candidate entity. Damage provides a different route to target acquisition.

Before invoking the pain behavior callback, `T_Damage()` executes the following code in `combat.qc`:

```c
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

This code is reached only after the damaged entity survives the health check. For a Knight, a change of enemy requires all of the following conditions:

- The damaged entity has the `FL_MONSTER` entity flag.
- The attacker is not `world`.
- The attacker is neither the Knight itself nor its current enemy.
- The attacker's classname differs from the Knight's classname.

The shared code contains an exception to the classname restriction for Grunts (`monster_army`). We will examine this and other cross-monster interactions in the later comparative chapter on difficulty and infighting.

If the conditions are satisfied, the code preserves a previous player enemy when applicable, assigns the attacker as the new enemy, and invokes `FoundTarget()`.

### Provoking an Idle Knight

Suppose the player shoots a Knight that is standing idle. It has no established enemy, so the player qualifies as a new enemy when the Knight survives the hit and the other conditions are met.

The assignment to `self.enemy` does not involve `FindTarget()`. Consequently, this path does not require the player to pass the ordinary range, direction, visibility, or candidate-eligibility checks of that function. The hit itself provides a route to assigning an enemy.

The subsequent call to `FoundTarget()` uses the same mechanisms studied in the chapter on waking up and hunting. In `ai.qc`, `FoundTarget()` establishes the shared sight signal when the new enemy is a player, updates the hostility deadline, requests the sight sound, and calls `HuntTarget()`.

```mermaid
flowchart TD
    A["T_Damage(): Knight survives hit"] --> B["self.enemy = attacker"]
    B -->|Immediate call| C["FoundTarget()"]
    C --> D["Update shared sight signal<br/>when enemy is a player"]
    D --> E["Update hostility deadline"]
    E --> F["SightSound()"]
    F -->|Then call| G["HuntTarget()"]
    G -.->|Schedules| H["knight_run1()"]
```

*Figure: Damage-induced target acquisition and preparation for hunting. Solid arrows represent immediate execution or operations within the call chain; the dashed arrow represents the running callback scheduled by `HuntTarget()`. Subsequent pain handling may replace it.*

We have now arrived at hunting without first going through the ordinary target-acquisition tests. The Knight may still perform a pain sequence before the running callback executes, as we will see shortly.

### Changing Enemies

A Knight does not need to be idle for damage to change its enemy. Consider a Knight already pursuing the player. An Ogre throws a grenade, and the explosion damages the Knight. If the Knight survives and the conditions in `T_Damage()` are satisfied, its enemy changes from the player to the Ogre.

The Ogre, rather than its grenade, is the attacker in this example. The distinction between the attacker and the inflictor therefore helps explain how one monster's attack can cause another monster to retaliate.

This is the beginning of monster infighting: monsters may attack one another because the ordinary damage-processing logic has changed their enemy relationships. The Knight can use its usual hunting and attack behaviors against its new enemy. There is no separate Knight-specific infighting sequence.

## Remembering the Previous Enemy

When the Knight changes enemies, it may retain a reference to its former opponent. The `oldenemy` field is declared in `defs.qc`:

```c
.entity		oldenemy;		// mad at this player before taking damage
```

The relevant portion of `T_Damage()` saves the current enemy only if its classname is `player`:

```c
if (self.enemy.classname == "player")
	self.oldenemy = self.enemy;
self.enemy = attacker;
```

The previous enemy is therefore not a general history or stack of opponents. It is a single entity reference. Changing from one monster enemy to another does not replace it with the first monster.

Consider the earlier example of a Knight pursuing a player when an Ogre damages it. Before the hit, `enemy` refers to the player. After the hit, `enemy` refers to the Ogre, and `oldenemy` refers to the player.

We encountered the corresponding recovery logic in `ai_run()` when studying pursuit. If the current enemy's health is zero or less, the function first assigns `world` to `self.enemy` and then checks the health of the previous enemy. If that entity is alive, it executes the following branch:

```c
if (self.oldenemy.health > 0)
{
	self.enemy = self.oldenemy;
	HuntTarget ();
}
```

The Knight can thus restore the player as its enemy and invoke `HuntTarget()` again. This code does not clear `oldenemy` when restoring the reference. If the previous enemy is not alive, the ordinary running logic instead returns the monster to walking or standing, as examined earlier.

```mermaid
flowchart TD
    subgraph A["Before damage"]
        direction TB
        K1[Knight] -->|enemy| P1[Player]
    end
```

```mermaid
flowchart TD
    subgraph B["After surviving damage from the Ogre"]
        direction TB
        K2[Knight] -->|enemy| O2[Ogre]
        K2 -->|oldenemy| P2[Player]
    end
```

```mermaid
flowchart TD
    subgraph C["After the Ogre dies and ai_run checks the enemy"]
        direction TB
        K3[Knight] -->|enemy and oldenemy| P3[Living player]
    end
```

*Figure: Changes to the Knight's enemy and previous-enemy references during an illustrative infighting encounter. The labeled arrows represent entity references. The panels show successive conditions of the same Knight.*

The temporary change of enemy and subsequent restoration are consequences of shared game logic. A separate collection of behaviors for fighting monsters rather than players is not needed.

## Deciding Whether to Feel Pain

Regardless of whether an enemy changes, a surviving Knight reaches the invocation of its registered pain behavior callback, provided the relevant execution path through `T_Damage()` completes. The implementation of `knight_pain()` in `knight.qc` is short enough to examine in full:

```c
void(entity attacker, float damage)	knight_pain =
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

The function does three things when a pain response is permitted: it selects a random number, requests playback of a pain sound, and immediately invokes the entry point of one of two pain behavior sequences. It then establishes a time restriction on subsequent pain responses.

### The Pain Deadline

The field `pain_finished` is declared as a float in `defs.qc`. The first test in `knight_pain()` compares it with the current game time:

```c
if (self.pain_finished > time)
	return;
```

We will refer to this field as the *pain deadline*, following the same terminology used for other absolute game-time values in the book. If the current game time is earlier than the deadline, the callback returns immediately. It does not request a pain sound or select a pain sequence.

The health reduction has already occurred. Any damage-induced change of enemy has also already occurred. The deadline restricts the Knight's response to pain, not its ability to receive damage or change enemies.

When the current time is equal to or later than the deadline, execution continues. Both branches that select a pain sequence subsequently assign `time + 1` to `self.pain_finished`. On difficulties other than Nightmare, this normally prevents another invocation of `knight_pain()` from initiating a pain sequence for one second.

Despite its name, `pain_finished` does not necessarily identify the time at which the animation sequence finishes. It is a deadline governing eligibility for another response.

### Selecting a Pain Sequence

The random number `r` is compared with 0.85. This results in the following nominal probabilities, conditional on the deadline permitting a response:

| Condition | Probability | Behavior entry point |
| --- | ---: | --- |
| `r < 0.85` | 85% | `knight_pain1()` |
| Otherwise | 15% | `knight_painb1()` |

The first is a short pain sequence containing three state functions. The second is a longer sequence containing eleven state functions. These probabilities describe which sequence is selected, not whether the Knight responds to any particular hit. The engine's `random()` built-in returns discrete floating-point values derived from the C random number generator, so the percentages are nominal rather than exact distribution guarantees.

Although the callback receives an attacker and a damage value, neither parameter is used in the function body. A larger nonfatal hit is not assigned a higher probability of selecting the long sequence. A smaller hit is not assigned a lower probability of producing pain. The identity of the attacker likewise does not affect this random choice.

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

### The Pain Sound

Both pain sequences use the same sound resource, `knight/khurt.wav`, requested through `sound()` on `CHAN_VOICE`. The request occurs before the first state function is invoked. A hit suppressed by the pain deadline does not make this request.

There is a subtle interaction with damage-induced target acquisition. `FoundTarget()` calls `SightSound()` before the pain callback executes. For the Knight, the sight sound and pain sound both use `CHAN_VOICE` on the same entity. The engine's `SND_PickChannel()` in `WinQuake/snd_dma.c` permits a nonzero sound channel to replace a sound on the same channel of the same entity. This supports the expectation that the subsequent pain sound can replace the sight sound; it does not by itself establish what the player hears in a particular encounter.

> **🔴 EDITORIAL — EXPERIMENT:** Record the audio when a previously idle Knight first receives nonfatal damage with an expired pain deadline. Verify the audible result of the sight and pain sound requests occurring in the same call to `T_Damage()`.

## Performing the Pain Sequences

As with walking, running, and attacking, the Knight's pain behavior is implemented by state functions. The two behavior sequences differ in their animation frames, duration, and movement requests.

All durations in the following sections are nominal and assume the ordinary 0.1-second state-function interval established earlier in the book, with no interruption. Actual execution times depend on engine scheduling.

### The Short Pain Sequence

The three state functions in the short sequence are defined in `knight.qc`:

```c
void()	knight_pain1	=[	$pain1,		knight_pain2	] {};
void()	knight_pain2	=[	$pain2,		knight_pain3	] {};
void()	knight_pain3	=[	$pain3,		knight_run1	] {};
```

All three function bodies are empty. Invoking a state function selects its animation frame and establishes its default continuation, without making an explicit movement request or invoking the shared target-acquisition or attack-selection logic.

```mermaid
flowchart TD
    A["knight_pain1()<br/>$pain1"] -.-> B["knight_pain2()<br/>$pain2"]
    B -.-> C["knight_pain3()<br/>$pain3"]
    C -.-> D["knight_run1()<br/>$runb1"]
```

*Figure: Default continuations of the Knight's short pain sequence. Dashed arrows represent scheduled continuations.*

If `knight_pain1()` is called at time `t`, the nominal execution times of the next two state functions are `t + 0.1` and `t + 0.2`. The running entry point executes at approximately `t + 0.3`, assuming none of the continuations are replaced.

This produces a short interruption to the Knight's preceding behavior. It does not mean that the engine freezes the entity or that all possible external influences on its position are disabled. Rather, these state functions do not explicitly request movement.

### The Long Pain Sequence

The second pain sequence contains eleven state functions:

```c
void()	knight_painb1	=[	$painb1,	knight_painb2	] {ai_painforward(0);};
void()	knight_painb2	=[	$painb2,	knight_painb3	] {ai_painforward(3);};
void()	knight_painb3	=[	$painb3,	knight_painb4	] {};
void()	knight_painb4	=[	$painb4,	knight_painb5	] {};
void()	knight_painb5	=[	$painb5,	knight_painb6	] {ai_painforward(2);};
void()	knight_painb6	=[	$painb6,	knight_painb7	] {ai_painforward(4);};
void()	knight_painb7	=[	$painb7,	knight_painb8	] {ai_painforward(2);};
void()	knight_painb8	=[	$painb8,	knight_painb9	] {ai_painforward(5);};
void()	knight_painb9	=[	$painb9,	knight_painb10	] {ai_painforward(5);};
void()	knight_painb10	=[	$painb10,	knight_painb11	] {ai_painforward(0);};
void()	knight_painb11	=[	$painb11,	knight_run1	] {};
```

Several function bodies invoke `ai_painforward()` with a requested movement distance. Unlike the short sequence, this sequence coordinates the display of animation frames with movement requests.

| State function | Animation frame | Nominal time after entry | Requested movement distance |
| --- | --- | ---: | ---: |
| `knight_painb1()` | `$painb1` | 0.0 s | 0 |
| `knight_painb2()` | `$painb2` | 0.1 s | 3 |
| `knight_painb3()` | `$painb3` | 0.2 s | — |
| `knight_painb4()` | `$painb4` | 0.3 s | — |
| `knight_painb5()` | `$painb5` | 0.4 s | 2 |
| `knight_painb6()` | `$painb6` | 0.5 s | 4 |
| `knight_painb7()` | `$painb7` | 0.6 s | 2 |
| `knight_painb8()` | `$painb8` | 0.7 s | 5 |
| `knight_painb9()` | `$painb9` | 0.8 s | 5 |
| `knight_painb10()` | `$painb10` | 0.9 s | 0 |
| `knight_painb11()` | `$painb11` | 1.0 s | — |
| `knight_run1()` | `$runb1` | 1.1 s | Return to running behavior |

A zero denotes a call to `ai_painforward(0)`. A dash denotes no call. This distinction is worth preserving because a zero-distance movement request is still a call to the engine's movement logic.

```mermaid
flowchart TD
    P1["painb1 · 0 units"] -.-> P2["painb2 · 3 units"]
    P2 -.-> P3["painb3 · no request"]
    P3 -.-> P4["painb4 · no request"]
    P4 -.-> P5["painb5 · 2 units"]
    P5 -.-> P6["painb6 · 4 units"]
    P6 -.-> P7["painb7 · 2 units"]
    P7 -.-> P8["painb8 · 5 units"]
    P8 -.-> P9["painb9 · 5 units"]
    P9 -.-> P10["painb10 · 0 units"]
    P10 -.-> P11["painb11 · no request"]
    P11 -.-> R["knight_run1()"]
```

*Figure: Default continuations and movement requests of the long pain sequence. The abbreviated state-function names have the prefix `knight_`. Dashed arrows represent scheduled continuations.*

The nonzero requested distances sum to 21 game-world units. This is the sum of the movement requests associated with the sequence, not a guarantee of actual displacement. Individual movement requests can fail, and the sequence itself can be interrupted.

### Moving During Pain

The implementation of `ai_painforward()` in `ai.qc` consists of one statement:

```c
void(float dist) ai_painforward =
{
	walkmove (self.ideal_yaw, dist);
};
```

The comment preceding the function says "stagger back a bit," but the implementation is more precise: it requests movement along the monster's desired yaw, using the supplied distance. It does not reverse the yaw, calculate a direction away from the attacker, or explicitly turn the monster toward its enemy. The movement direction need not match the Knight's current yaw.

The distinction is particularly clear in the engine implementation of `walkmove()`. In `WinQuake/pr_cmds.c`, `PF_walkmove()` converts the supplied yaw from degrees to radians and calculates a horizontal displacement using sine and cosine. The following excerpt shows that calculation:

```c
yaw = yaw*M_PI*2 / 360;

move[0] = cos(yaw)*dist;
move[1] = sin(yaw)*dist;
move[2] = 0;
```

For a requested movement distance `d` and a desired yaw `θ`, the requested horizontal displacement has an X component of `d cos θ` and a Y component of `d sin θ`. The initial Z component is zero. The engine subsequently uses `SV_movestep()` to attempt movement, which can include floor and collision checks.

![Top-down diagram of desired yaw, current yaw, and the horizontal displacement requested during pain](figures/knight-pain-movement.png)

*Figure: A top-down view of the movement direction used by `ai_painforward()`. The orange arrow represents the requested horizontal displacement along the desired yaw. The gray-blue arrow represents the Knight's current yaw, which need not be the same. The illustrated angles are arbitrary; the requested position is not necessarily reached.*

For example, if `ideal_yaw` is 90 degrees, a request of five units describes a horizontal displacement of approximately `(0, 5, 0)`, even if the Knight is currently facing along the positive X axis. The engine still determines whether the movement succeeds.

The long pain sequence thus differs from the short sequence in more than its visual presentation. It also includes movement logic. Neither sequence invokes the ordinary running logic while progressing through its own default continuations.

### Comparing the Pain Sequences

Both sequences finish by scheduling the same running behavior entry point, `knight_run1()`. Neither remembers which behavior was interrupted before the pain sequence began.

| Property | Short pain | Long pain |
| --- | --- | --- |
| Entry point | `knight_pain1()` | `knight_painb1()` |
| Animation frames | `$pain1`–`$pain3` | `$painb1`–`$painb11` |
| Nominal selection probability | 85% | 15% |
| State functions | 3 | 11 |
| Nominal time until running | 0.3 s | 1.1 s |
| Sum of requested movement distances | No requests | 21 units |
| Sound requested by callback | `knight/khurt.wav` | `knight/khurt.wav` |
| Final default continuation | `knight_run1()` | `knight_run1()` |
| Pain deadline set by callback | `time + 1` | `time + 1` |

The names of the animation frames tell us little about the actual poses stored in the model. To connect these sequences to what the player sees, we need to examine the original Knight model.

> **🔴 EDITORIAL — SOURCE:** Missing illustration. Extract the corresponding animation frames from the original `progs/knight.mdl` using a model viewer or model parser. Produce the short and long pain contact sheets one above the other, using a consistent viewing angle and frame labels. The supplied source archives do not contain this model.

*Figure: Contact sheets of the Knight's short and long pain animation sequences, showing the poses associated with each successive state function.*

## Interrupting an Ongoing Behavior

One of the most important consequences of taking damage is that an ongoing behavior may be interrupted. There is no separate function for canceling the Knight's attack or saving its current continuation before starting a pain sequence. Instead, the interruption follows from the way state functions change the entity's runtime state.

Recall the standing attack studied in the previous chapter. The three state functions that attempt melee damage are shown here, together with the state function that precedes them:

```c
void()	knight_atk5	=[	$attackb5,		knight_atk6	] {ai_charge(3);};
void()	knight_atk6	=[	$attackb6,		knight_atk7	] {ai_charge(4); ai_melee();};
void()	knight_atk7	=[	$attackb7,		knight_atk8	] {ai_charge(1); ai_melee();};
void()	knight_atk8	=[	$attackb8,		knight_atk9	] {ai_charge(3);
ai_melee();};
```

Suppose the Knight has just executed `knight_atk5()`. Its animation frame is `$attackb5`, and its default continuation is `knight_atk6()`. If the attack proceeds normally, the next three state functions attempt melee damage.

```mermaid
flowchart TD
    A["knight_atk5()<br/>t = 0.00"] -.-> B["knight_atk6()<br/>t = 0.10 · damage attempt"]
    B -.-> C["knight_atk7()<br/>t = 0.20 · damage attempt"]
    C -.-> D["knight_atk8()<br/>t = 0.30 · damage attempt"]
    D -.-> E["Remaining attack states"]
```

*Figure: Illustrative nominal execution times for part of an uninterrupted standing attack. Dashed arrows represent default continuations.*

Now suppose that the current enemy damages the Knight after `knight_atk5()` executes but before `knight_atk6()` executes. Assume that the hit is nonfatal, the pain deadline has expired, and the random choice selects the short pain sequence.

`T_Damage()` invokes the pain callback, which immediately calls `knight_pain1()`. The special state-function declaration selects `$pain1`, assigns `knight_pain2()` to `think`, and sets `nextthink` to the current time plus 0.1 seconds. The previously scheduled `knight_atk6()` is replaced.

```mermaid
flowchart TD
    A["knight_atk5()<br/>t = 0.00"] -.-> B["knight_atk6()<br/>originally due at 0.10"]
    A -->|External damage event at t = 0.04| D["T_Damage()"]
    D --> P["knight_pain()"]
    P --> Q["knight_pain1()<br/>t = 0.04"]
    Q -.-> R["knight_pain2()<br/>t = 0.14"]
    R -.-> S["knight_pain3()<br/>t = 0.24"]
    S -.-> T["knight_run1()<br/>t = 0.34"]
    classDef canceled fill:#eeeeee,stroke:#888888,color:#555555,stroke-dasharray: 5 5;
    class B canceled;
```

*Figure: Illustrative interruption of a standing attack by nonfatal damage. The grayed-out state is the replaced continuation and does not execute in this example. Solid arrows represent immediate calls except for the labeled external damage event; dashed arrows represent scheduled continuations. Times are nominal.*

The changes can also be expressed directly in terms of the Knight's entity fields. The times in this table are illustrative offsets from the execution of `knight_atk5()`.

| Entity field | Before the hit | Immediately after `knight_pain1()` |
| --- | --- | --- |
| `frame` | `$attackb5` | `$pain1` |
| `think` | `knight_atk6` | `knight_pain2` |
| `nextthink` | 0.10 s | 0.14 s |

The remaining attack state functions are not saved for later execution. In this example, none of the three remaining melee damage attempts occur. On completing the short pain sequence, the Knight enters `knight_run1()` rather than returning to `knight_atk6()`. The ordinary attack-selection logic must initiate another attack if appropriate.

This explains why a hit can prevent a Knight from completing a sword swing. It is not necessary for the Knight's pain callback to know anything about the behavior it interrupts.

> **🔴 EDITORIAL — EXPERIMENT:** Instrument `knight_atk5()`, `knight_atk6()`, `knight_pain()`, and the first pain state function. Apply a controlled nonfatal hit between the first two attack states and record `time`, `think`, `nextthink`, and the damage attempts. Confirm the illustrative trace under the engine's actual scheduling.

## Reconciling Hunting and Pain

Damage-induced target acquisition introduces another opportunity to change the scheduled continuation. Recall that `T_Damage()` handles the assignment of a new enemy before it invokes the pain callback.

The relevant function in `ai.qc` is `HuntTarget()`:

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

When invoked through `FoundTarget()`, this function sets the enemy as the movement goal, calculates the desired yaw toward it, schedules the registered running behavior callback, and invokes `SUB_AttackFinished()`. These are the same operations we studied in the chapter on hunting. The call to `SUB_AttackFinished()` has its previously discussed difficulty-dependent effect on the attack cooldown.

Suppose an idle Knight is hit and acquires the player. `HuntTarget()` schedules `knight_run1()`. If the subsequent invocation of `knight_pain()` accepts a pain response, it immediately invokes the first pain state function, replacing the running callback with the next pain state function. The enemy, movement goal, and desired yaw established by `HuntTarget()` remain in effect unless further game logic changes them.

```mermaid
flowchart TD
    A["T_Damage(): nonfatal hit"] --> B{"New enemy accepted?"}
    B -->|Yes| C["FoundTarget() → HuntTarget()<br/>schedule knight_run1"]
    B -->|No| D["Invoke knight_pain()"]
    C --> D
    D --> E{"Pain deadline expired?"}
    E -->|No| F["Return; leave current continuation intact"]
    E -->|Yes| G["Invoke first pain state function<br/>replace frame, think and nextthink"]
    G -.-> H["Next state function in pain sequence"]
```

*Figure: The two opportunities for damage to replace the Knight's scheduled continuation. Solid arrows indicate immediate control flow; the dashed arrow represents the newly scheduled pain continuation. The running callback scheduled in the new-enemy branch is not necessarily executed.*

A more subtle case occurs when the Knight is already performing a pain sequence and damage provokes a change of enemy. The call to `HuntTarget()` can replace the current pain continuation with `knight_run1()`. If the pain callback then returns because of its deadline, the newly scheduled running callback remains in place.

The two decisions give rise to four possible outcomes for an ordinary surviving Knight:

| Enemy reassigned by damage | Pain response permitted | Scheduled continuation after processing |
| --- | --- | --- |
| No | No | Existing continuation remains. |
| No | Yes | Next state function of the selected pain sequence. |
| Yes | No | Running behavior callback scheduled by `HuntTarget()`. |
| Yes | Yes | Next state function of the selected pain sequence replaces the running callback. |

This table assumes no other event or reentrant game logic changes the scheduling during these operations. It illustrates why suppressing the pain response does not necessarily mean that damage leaves the current behavior uninterrupted.

## Taking Repeated Damage

The Knight's two pain sequences have different nominal durations, but `knight_pain()` establishes the same one-second pain deadline for both. This is independent of the scheduled time of any state function.

For a short pain sequence beginning at time zero, the Knight returns to the running behavior at approximately 0.3 seconds, whereas another pain response first becomes eligible at one second. During the intervening period, a further hit can reduce health without initiating a pain sequence.

For a long pain sequence, the timing is different. Its final pain state function executes at approximately one second and schedules the running entry point for approximately 1.1 seconds. Another pain response may therefore become eligible while the existing pain sequence has not yet completed.

```mermaid
flowchart TD
    S0["Short pain sequence<br/>0.0 s · pain begins<br/>deadline = 1.0 s"] -.-> S1["0.3 s · running resumes<br/>pain response still restricted"]
    S1 -->|Game time advances| S2["1.0 s · another pain response eligible"]
```

```mermaid
flowchart TD
    L0["Long pain sequence<br/>0.0 s · pain begins<br/>deadline = 1.0 s"] -.-> L1["1.0 s · final pain state nominally due<br/>another pain response eligible"]
    L1 -.-> L2["1.1 s · running resumes if uninterrupted"]
```

*Figure: Nominal durations of the pain sequences compared with the one-second pain deadline. Dashed arrows summarize scheduled progression through state functions; the solid arrow represents the passage of game time. The deadline is a field value, not a scheduled event.*

The pain callback does not test whether a particular pain state function is currently active or scheduled. It tests only the deadline. Thus, another permitted response can replace a continuation belonging to the existing pain sequence, subject to the actual timing of the hit and the engine's execution order.

> **🔴 EDITORIAL — EXPERIMENT:** Force selection of the long pain sequence in an instrumented build and apply a second nonfatal hit near its one-second deadline. Record the selected animation frame, `think`, `nextthink`, and `pain_finished` before and after the hit. Confirm the conditions under which a pain sequence interrupts another pain sequence.

### Pain on Nightmare Difficulty

There is a further modification of the pain deadline in `T_Damage()`. Recall the shared code that invokes the pain callback:

```c
if (self.th_pain)
{
	self.th_pain (attacker, take);
// nightmare mode monsters don't go into pain frames often
	if (skill == 3)
		self.pain_finished = time + 5;
}
```

On Nightmare difficulty (`skill == 3`), the assignment to `pain_finished` takes place *after* the callback returns. This ordering means that the deadline established by `knight_pain()` is overwritten with `time + 5`. It also means that even if the callback returns immediately because the existing deadline has not expired, the deadline is still extended to five seconds after the current hit.

Consider a sequence of four nonfatal hits at one-second intervals. Assume that the deadline initially permits a pain response, and that no other game logic changes it. The following table illustrates what happens on Nightmare difficulty.

| Hit time | Deadline before hit | Pain response? | Deadline after `T_Damage()` |
| ---: | ---: | --- | ---: |
| 0 s | 0 s or earlier | Yes | 5 s |
| 1 s | 5 s | No | 6 s |
| 2 s | 6 s | No | 7 s |
| 3 s | 7 s | No | 8 s |

```mermaid
flowchart TD
    A["Hit at 0 s<br/>Pain permitted<br/>New deadline: 5 s"] -->|1 second later| B["Hit at 1 s<br/>Pain suppressed<br/>New deadline: 6 s"]
    B -->|1 second later| C["Hit at 2 s<br/>Pain suppressed<br/>New deadline: 7 s"]
    C -->|1 second later| D["Hit at 3 s<br/>Pain suppressed<br/>New deadline: 8 s"]
    D -->|No further hits| E["At 8 s another hit could initiate pain"]
```

*Figure: An illustrative series of nonfatal hits on Nightmare difficulty. Each hit extends the pain deadline even when no new pain sequence is selected. Arrows indicate the passage of time, not scheduled function calls.*

This is more than a simple increase from a one-second to a five-second interval between responses. As long as subsequent applicable hits occur before the deadline expires, they can continue to postpone another pain response. A Knight receiving sustained damage on Nightmare can therefore continue its hunting and attacking behavior without repeatedly entering pain sequences, assuming that it survives and no other interruption occurs.

The difficulty-dependent assignment is part of shared game logic, not a special branch in `knight_pain()`. Different monsters may interpret `pain_finished` differently, so the effects across monsters are reserved for the comparative chapter on difficulty and infighting.

## The Unused Bow Sequences

There is one further group of animation-associated state functions in `knight.qc` that appears relevant to pain at first glance. The functions are named `knight_bow1()` through `knight_bow10()` and select animation frames named `$kneel1` through `$kneel5`, followed eventually by `$walk1`.

The first five state functions are:

```c
void()	knight_bow1	=[	$kneel1,		knight_bow2	] {ai_turn();};
void()	knight_bow2	=[	$kneel2,		knight_bow3	] {ai_turn();};
void()	knight_bow3	=[	$kneel3,		knight_bow4	] {ai_turn();};
void()	knight_bow4	=[	$kneel4,		knight_bow5	] {ai_turn();};

void()	knight_bow5	=[	$kneel5,		knight_bow5	] {ai_turn();};
```

The fifth state function schedules itself as its default continuation. If the sequence were entered and not interrupted, the Knight would continue displaying `$kneel5` while repeatedly invoking `ai_turn()`.

The second group of functions is separate:

```c
void()	knight_bow6	=[	$kneel4,		knight_bow7	] {ai_turn();};
void()	knight_bow7	=[	$kneel3,		knight_bow8	] {ai_turn();};
void()	knight_bow8	=[	$kneel2,		knight_bow9	] {ai_turn();};
void()	knight_bow9	=[	$kneel1,		knight_bow10	] {ai_turn();};
void()	knight_bow10	=[	$walk1,		knight_walk1	] {ai_turn();};
```

It selects the earlier kneeling frames in reverse order, followed by `$walk1`, then schedules `knight_walk1()`. There is no default continuation connecting the end of the first sequence with the beginning of the second.

```mermaid
flowchart TD
    subgraph A["Bowing and remaining at the final frame"]
        direction TB
        B1["knight_bow1()<br/>$kneel1"] -.-> B2["knight_bow2()<br/>$kneel2"]
        B2 -.-> B3["knight_bow3()<br/>$kneel3"]
        B3 -.-> B4["knight_bow4()<br/>$kneel4"]
        B4 -.-> B5["knight_bow5()<br/>$kneel5"]
        B5 -.-> B5
    end
```

```mermaid
flowchart TD
    subgraph B["Rising and returning to walking"]
        direction TB
        B6["knight_bow6()<br/>$kneel4"] -.-> B7["knight_bow7()<br/>$kneel3"]
        B7 -.-> B8["knight_bow8()<br/>$kneel2"]
        B8 -.-> B9["knight_bow9()<br/>$kneel1"]
        B9 -.-> B10["knight_bow10()<br/>$walk1"]
        B10 -.-> W["knight_walk1()"]
    end
```

*Figure: Two separate default continuation chains using the Knight's kneeling frames. Dashed arrows represent scheduled continuations. There is no implemented default continuation from `knight_bow5()` to `knight_bow6()`.*

Every function in these sequences calls `ai_turn()`, defined in `ai.qc`:

```c
void() ai_turn =
{
	if (FindTarget ())
		return;

	ChangeYaw ();
};
```

This makes the bow sequences quite different from the two pain sequences. They would perform ordinary target-acquisition attempts and, if unsuccessful, turn toward the desired yaw. Successful target acquisition could replace the scheduled continuation through `FoundTarget()` and `HuntTarget()`.

The question is how the Knight enters either sequence. Near the beginning of `ai.qc`, we find two forward declarations:

```c
void() knight_bow6;
void() knight_bow1;
```

A search across the QuakeC source reveals no named references to these entry functions other than their declarations and definitions. References to the remaining bow functions occur only within the bow sequence definitions. Neither `monster_knight()` nor `knight_pain()` registers, invokes, or schedules either bow entry point.

The later v1.05 and v1.06 QuakeC releases retain the same bow sequences and forward declarations without connecting them to the Knight's pain handling. There is no evidence in the examined source releases of a later change that enabled bowing as a response to damage.

This does not establish why the functions were written or why the forward declarations remain. They may be remnants of an earlier implementation, but that is a historical hypothesis rather than a conclusion established by the source.

The apparently unused bow animation must also be distinguished from the longer pain animation. A player may remember seeing the Knight crouch, bend forward, or go down on one knee when hit. The source identifies which animation frames each state function selects; it does not show the corresponding model poses. In particular, the `$painb` and `$kneel` names alone cannot resolve whether the long pain animation resembles kneeling.

> **🔴 EDITORIAL — SOURCE:** Missing illustration. Inspect the original Knight model and compare the `$pain1`–`$pain3`, `$painb1`–`$painb11`, and `$kneel1`–`$kneel5` animation sequences, using the frame indices from the applicable compiled game code and checking them against the model. Also inspect the death poses if necessary. Produce a vertically arranged comparison of the long pain and kneeling contact sheets. The actual visual relationship between these animations remains unverified.

*Figure: Comparison of the Knight's long pain animation and the apparently unused kneeling animation, showing whether the visible poses could be confused during gameplay.*

> **🔴 EDITORIAL — EXPERIMENT:** Observe a controlled encounter using the unmodified game code and identify the animation frames selected when the Knight appears to kneel after damage. Compare the recorded frame sequence with the model contact sheets. If useful, invoke the bow entry points separately in an instrumented test to demonstrate their intended default continuations, clearly distinguishing that test from ordinary gameplay.

> **🔴 EDITORIAL — HISTORY:** Investigate earlier development material for evidence of an intended use of the bow functions. Do not describe their disconnected entry points as a confirmed bug or the later releases as a fix without supporting evidence.

## Summary

The Knight's response to damage is implemented through cooperation between shared game logic and monster-specific code. `T_Damage()` distinguishes the entity receiving damage, the inflictor, and the attacker. It calculates and applies health damage before temporarily changing the entity context to process the surviving entity's response.

Damage can provide an alternative route to target acquisition. A Knight may become hostile toward its attacker without performing the ordinary tests in `FindTarget()`. It may also retain a previous player enemy and resume hunting that enemy after its new opponent dies.

The Knight's pain callback independently determines whether a pain response is permitted. When the pain deadline allows a response, it randomly chooses between a short and a long behavior sequence. The long sequence includes explicit movement requests along the Knight's desired yaw. Both sequences have a default continuation back into the running behavior, rather than restoring the behavior that preceded the hit.

The interruption of an ongoing attack is a consequence of replacing the animation frame and scheduled continuation stored in the entity. Damage-induced target acquisition can also replace the continuation, independently of the pain callback. These mechanisms illustrate how the Knight responds to external events without an explicit stack of interrupted behaviors or a centralized state-dispatch function.

So far, we have considered hits the Knight survives. When its health reaches zero or less, `T_Damage()` follows a different path. In the next chapter, we examine how the Knight dies.

