---
title: "Dying"
weight: 210
---

# Dying

In the preceding chapter, we followed damage through `T_Damage()` and examined how the Knight responds to an injury. If it survives, the Knight may acquire a new enemy, perform a pain behavior sequence, and eventually return to running. If it does not survive, a different part of the game code takes over.

The Knight can die in three visibly different ways. It can play either of two death animation sequences, leaving a corpse on the ground, or it can break apart into a head and several other body parts. The decision is made when fatal damage is processed, not by the Knight's ongoing AI logic.

Death also has consequences that are not visible in the animation. The game counts the monster as killed, disables further damage, and may activate other entities in the level. A normal corpse continues executing QuakeC state functions, whereas a gibbed Knight stops thinking but continues to move under the control of the engine.

In this chapter, we follow this process from the receipt of fatal damage to the remaining entities in the game world.

## Receiving Fatal Damage

Recall that `T_Damage()` in `combat.qc` calculates how much damage to apply to an entity and subtracts the result, represented by the local variable `take`, from its health. The relevant part of the function is reproduced below.

```c
// do the damage
	targ.health = targ.health - take;

	if (targ.health <= 0)
	{
		Killed (targ, attacker);
		return;
	}
```

If the resulting health is zero or negative, `T_Damage()` immediately calls `Killed()`, passing the damaged entity and the attacker. The function then returns. The remainder of `T_Damage()`, which handles changes of enemy and invokes the pain callback, is not executed.

For example, suppose a Knight has 12 health remaining and receives 15 points of damage after any applicable adjustments. Its health becomes -3. The shared damage-processing logic calls `Killed()` rather than `knight_pain()`.

This can occur while the Knight is standing, walking, pursuing an enemy, swinging its sword, or performing a pain behavior sequence. The Knight does not need to complete its current animation sequence or wait for a scheduled think function to check whether it is still alive. The event-driven execution of the damage-processing logic initiates death.

## Handling the Death of an Entity

The shared function `Killed()` in `combat.qc` handles several consequences of fatal damage before invoking the entity's registered death behavior callback.

```c
void(entity targ, entity attacker) Killed =
{
	local entity oself;

	oself = self;
	self = targ;

	if (self.health < -99)
		self.health = -99;		// don't let sbar look bad if a player

	if (self.movetype == MOVETYPE_PUSH || self.movetype == MOVETYPE_NONE)
	{	// doors, triggers, etc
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

The function begins by saving the current entity context in `oself` and assigning the damaged entity, `targ`, to `self`. The subsequent operations therefore concern the dying Knight, regardless of which entity initiated the damage. Before returning, `Killed()` restores the previous value of `self`.

The function also places a lower limit of -99 on the entity's health. The source comment explains this in terms of the player's status bar, but the condition is not restricted to players. It applies to the Knight as well. This is relevant later when we examine the velocity of the body parts produced by gibbing.

The next condition distinguishes entities with movement types `MOVETYPE_PUSH` and `MOVETYPE_NONE` from other entities. The former branch invokes the death behavior callback directly and returns, bypassing the rest of `Killed()`. The Knight has movement type `MOVETYPE_STEP`, so it follows the remaining code.

The assignment to `self.enemy` replaces the Knight's current enemy with the attacker responsible for the fatal damage. This is unconditional on this path. Unlike the damage-induced hostility logic we studied in the preceding chapter, it does not check the attacker's classname, compare it with the current enemy, or call `FoundTarget()`. The Knight is not preparing to hunt this enemy. The entity reference will instead be used in the processing of death-triggered map events.

```mermaid
flowchart TD
    A["T_Damage()"] --> B["Killed(targ, attacker)"]
    B --> C["monster_death_use()"]
    B --> D["self.th_die()"]
    D --> E["knight_die()"]
```

*Figure: Immediate function calls on the Knight's fatal-damage path. `Killed()` calls `monster_death_use()` first, then invokes the registered death behavior callback, which references `knight_die()`. Other calls within these functions are omitted.*

Recall from the Knight's spawn function in `knight.qc` that its death behavior callback is registered with the following assignment.

```c
	self.th_die = knight_die;
```

As with the other behavior callbacks, this assignment does not initiate a behavior. It establishes a function reference that the shared game logic can invoke when appropriate.

## Counting the Monster as Killed

Before the Knight plays a death animation or changes its model, `Killed()` checks whether the dying entity has the `FL_MONSTER` flag.

```c
// bump the monster counter
	if (self.flags & FL_MONSTER)
	{
		killed_monsters = killed_monsters + 1;
		WriteByte (MSG_ALL, SVC_KILLEDMONSTER);
	}
```

Recall from the chapter on monster initialization that `walkmonster_start()` increments `total_monsters` and `walkmonster_start_go()` establishes `FL_MONSTER`. These are separate operations. Once an ordinary Knight has been initialized, the test in `Killed()` succeeds, and the global `killed_monsters` counter is incremented.

The counter is incremented regardless of whether the attacker is a player or another monster. The test concerns the flag on the entity that died, not the identity of the attacker.

The next statement communicates the event to clients. `WriteByte()` is a built-in function, and `SVC_KILLEDMONSTER` identifies a server message. In the supplied engine source, the client-side message parser in `WinQuake/cl_parse.c` handles the corresponding message with the following code.

```c
		case svc_killedmonster:
			cl.stats[STAT_MONSTERS]++;
			break;
```

The game code increments its global counter, and the client increments its own monster statistic upon processing the message. The latter is used in the display of level statistics. The implementation does not wait until the Knight's death animation has reached its final frame before recording the kill.

`Killed()` also calls `ClientObituary()` in `client.qc`. The function draws a random value and then checks whether the target's classname is `player`. The player-specific obituary and frag-handling logic is not applicable to the ordinary death of a Knight. The initial random draw is nevertheless executed; this is worth remembering if instrumenting or attempting to reproduce a particular sequence of random choices.

## Disabling Damage and Touch Handling

The next two assignments in `Killed()` change the ways in which the Knight responds to subsequent interactions.

```c
	self.takedamage = DAMAGE_NO;
	self.touch = SUB_Null;
```

The first assignment prevents subsequent invocations of `T_Damage()` from applying additional damage. Recall the guard at the beginning of that function.

```c
	if (!targ.takedamage)
		return;
```

Because `DAMAGE_NO` is zero, the guard succeeds and the function returns without modifying health. An ordinary Knight corpse cannot subsequently be gibbed by damaging it through this function. The fatal hit has already determined whether normal death or gibbing occurs.

The second assignment replaces the touch callback with `SUB_Null()`, a shared function defined in `subs.qc` with an empty body.

```c
void() SUB_Null = {};
```

Neither assignment changes the Knight's `solid` field. Its movement type, model, animation frame, and scheduled continuation have not yet been changed by these statements either. A monster can be non-damageable while still acting as a solid obstruction. We will see the distinction in the first few frames of the Knight's normal death animation.

## Activating Targets on Death

After disabling damage and replacing the touch callback, `Killed()` immediately calls `monster_death_use()` in `monsters.qc`.

```c
void() monster_death_use =
{
	local entity 	ent, otemp, stemp;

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

The first two conditions remove the `FL_FLY` and `FL_SWIM` flags if they are present. For monsters using step movement, these flags can prevent freefall in the engine's physics implementation. Removing them permits the applicable entities to fall when unsupported. Neither flag is ordinarily set on the Knight.

The remainder of the function concerns the monster's `target` field. If it has no target, the function returns. Otherwise, the function assigns the monster's enemy to the global `activator` and calls `SUB_UseTargets()`.

Recall that `Killed()` has just assigned the attacker to `self.enemy`. Thus, it is the attacker responsible for the fatal damage, rather than necessarily the Knight's previous opponent, that becomes the activator.

In the chapter on walking and patrolling, we used the `target` and `targetname` fields to link patrol points. Here, the same named relationship is used to activate entities. For example, a map author could configure a Knight with `target` set to `exit_door` and a door with `targetname` set to `exit_door`. Upon the Knight's death, the shared game logic can invoke the door's use callback.

```mermaid
flowchart TD
    P["Player: attacker"] -->|"Fatal damage"| K["Knight: target = exit_door"]
    K -->|"Sets activator to attacker"| U["SUB_UseTargets()"]
    U -->|"Finds matching targetname"| D["Door: targetname = exit_door"]
    D -->|"Invokes registered callback"| C["Door use callback"]
```

*Figure: A hypothetical death-triggered map event. The player is the attacker and becomes the activator; the Knight supplies the target name. Labeled arrows describe the relationships and operations, rather than a graph consisting exclusively of immediate function calls.*

### Invoking Use Callbacks

`SUB_UseTargets()` in `subs.qc` supports a number of map-event mechanisms. We are interested in the portion that locates matching entities and invokes their use callbacks. The relevant portion of the function is shown below.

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

The `find()` built-in function searches for an entity with a matching `targetname`. The loop starts with `world` and can find multiple entities with the same name. Before invoking a use callback, the function changes the entity context: `self` becomes the entity being activated and `other` becomes the entity firing the target. The original context and activator are restored after the callback.

In our door example, `self` represents the door during its use callback, `other` represents the Knight, and `activator` initially represents the player. The precise action taken by the door depends on its own implementation.

There are two subtleties worth noting. First, `monster_death_use()` requires a nonempty `target` before invoking `SUB_UseTargets()` at all. Second, the latter function can also process a message, a delay, and a `killtarget`. Its `killtarget` branch returns after exhausting matching entities, rather than proceeding to the target-firing loop shown here. Our example assumes no `killtarget` and no delay. We do not need to investigate the complete map-event mechanism in this chapter.

### Delaying Activation

If the Knight has a nonzero `delay` field, the beginning of `SUB_UseTargets()` creates a temporary entity with classname `DelayedUse` instead of immediately processing the targets. It copies the activator into the new entity's `enemy` field, copies the message and target fields, and schedules `DelayThink()` for `time + self.delay`.

```c
void() DelayThink =
{
	activator = self.enemy;
	SUB_UseTargets ();
	remove(self);
};
```

When the temporary entity thinks, it restores the saved activator, calls `SUB_UseTargets()` and removes itself. The entity firing the targets at that point is the temporary entity, not the Knight.

```mermaid
flowchart TD
    K["Killed()"] --> M["monster_death_use()"]
    M --> U["SUB_UseTargets()"]
    U -->|"Creates and configures"| T["DelayedUse entity"]
    T -.->|"At time + delay"| D["DelayThink()"]
    D --> S["SUB_UseTargets()"]
    D --> R["remove(self)"]
    K -->|"After monster_death_use returns"| N["knight_die()"]
```

*Figure: Deferred target activation. The temporary entity has its own scheduled think function, shown with a dashed arrow. The Knight begins its death behavior during the original call to `Killed()`; the deferred event proceeds independently.*

The important point is that the call to `monster_death_use()` occurs before `knight_die()` regardless of which kind of death is selected. Immediate target callbacks execute before the death behavior begins; delayed activation can execute afterward. This assumes ordinary map events that do not themselves remove or reconfigure the dying entity.

> **🔴 EDITORIAL — EXPERIMENT:** Build a controlled map containing a Knight with a named door target. Verify activation on normal and gibbing deaths, and repeat with a positive delay. Trace `self`, `other`, and `activator` inside the door's use callback. The example above describes the source-derived mechanism, not an observed game session.

## Choosing How to Die

After `monster_death_use()` returns, `Killed()` invokes `self.th_die()`. For the Knight, this is the ordinary function `knight_die()` in `knight.qc`.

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

The function first examines the Knight's remaining health. If it is strictly less than -40, the Knight is gibbed. The game plays a shared death sound, transforms the Knight into a head, and creates three additional body-part entities. The function returns without selecting either normal death animation sequence.

Otherwise, the game plays the Knight's normal death sound and uses `random()` to select between two behavior entry points, `knight_die1()` and `knight_dieb1()`. Each has a nominal probability of one half. The selected state function is called immediately, selecting the first animation frame and scheduling its default continuation.

The following figure summarizes the decisions in the ordinary fatal-damage path. It omits the branch in `Killed()` for non-monster entities with movement types that do not apply to the Knight.

```mermaid
flowchart TD
    A["T_Damage(): subtract take from health"] --> B{"Health at most zero?"}
    B -->|No| C["Continue nonfatal damage handling"]
    B -->|Yes| D["Killed(): shared death handling"]
    D --> E["Count kill; disable damage and touch; process death targets"]
    E --> F["Invoke knight_die()"]
    F --> G{"Health less than -40?"}
    G -->|Yes| H["Play gibbing sound"]
    H --> I["ThrowHead(); ThrowGib() three times"]
    G -->|No| J["Play normal death sound"]
    J --> L{"random() less than 0.5?"}
    L -->|Yes| M["Call knight_die1()"]
    L -->|No| N["Call knight_dieb1()"]
```

*Figure: Death decision tree for an ordinary Knight. Arrows show control flow in execution order, not exclusively immediate function calls. Both normal death and gibbing occur after shared death handling.*

The threshold is based on health after damage has been applied and the lower limit in `Killed()` enforced. It is not a test of the weapon used, nor a test of the damage argument in isolation.

| Health after damage processing | Outcome |
|---:|---|
| 1 | Survives |
| 0 | Normal death |
| -10 | Normal death |
| -40 | Normal death |
| -41 | Gibbing |
| -99 | Gibbing |

For example, a Knight with 20 health remaining that receives 60 points of applied damage reaches -40 and dies normally. The same Knight receiving 61 points of applied damage reaches -41 and is gibbed. A Knight with more health remaining can survive an equally powerful attack or die without gibbing. It is the amount of health remaining after the hit that matters.

We will examine normal death first.

## Playing the Death Animations

The Knight model contains two sets of animation frames used for normal death. The corresponding frame declarations in `knight.qc` are shown below.

```c
$frame death1 death2 death3 death4 death5 death6 death7 death8
$frame death9 death10

$frame deathb1 deathb2 deathb3 deathb4 deathb5 deathb6 deathb7 deathb8
$frame deathb9 deathb10 deathb11
```

The first animation sequence consists of ten frames, `death1` through `death10`. The second consists of eleven frames, `deathb1` through `deathb11`.

As in the previous chapters, we must distinguish the animation sequence from the behavior sequence. The animation frames represent model poses. The state functions select those poses, schedule their continuations, and in this case also change an entity field concerned with collision.

### The First Death Sequence

The first behavior sequence consists of the following ten state functions.

```c
void()	knight_die1	=[	$death1,	knight_die2	] {};
void()	knight_die2	=[	$death2,	knight_die3	] {};
void()	knight_die3	=[	$death3,	knight_die4	]
{self.solid = SOLID_NOT;};
void()	knight_die4	=[	$death4,	knight_die5	] {};
void()	knight_die5	=[	$death5,	knight_die6	] {};
void()	knight_die6	=[	$death6,	knight_die7	] {};
void()	knight_die7	=[	$death7,	knight_die8	] {};
void()	knight_die8	=[	$death8,	knight_die9	] {};
void()	knight_die9	=[	$death9,	knight_die10] {};
void()	knight_die10=[	$death10,	knight_die10] {};
```

The implementation is very simple compared with the Knight's walking, running, or attacking sequences. Nine function bodies are empty. The third state function sets `self.solid` to `SOLID_NOT`. The final state function has itself as its default continuation.

```mermaid
flowchart TD
    D1["knight_die1()"] -.-> D2["knight_die2()"]
    D2 -.-> D3["knight_die3(): solid = SOLID_NOT"]
    D3 -.-> D4["knight_die4()"]
    D4 -.-> D5["knight_die5()"]
    D5 -.-> D6["knight_die6()"]
    D6 -.-> D7["knight_die7()"]
    D7 -.-> D8["knight_die8()"]
    D8 -.-> D9["knight_die9()"]
    D9 -.-> D10["knight_die10()"]
    D10 -.-> D10
```

*Figure: Default continuations of the first death behavior sequence. The third state function changes solidity. The final state function schedules itself. Dashed arrows represent scheduled continuations.*

### The Second Death Sequence

The second behavior sequence has almost the same structure, but selects different animation frames and contains one additional state function.

```c
void()	knight_dieb1	=[	$deathb1,	knight_dieb2	] {};
void()	knight_dieb2	=[	$deathb2,	knight_dieb3	] {};
void()	knight_dieb3	=[	$deathb3,	knight_dieb4	]
{self.solid = SOLID_NOT;};
void()	knight_dieb4	=[	$deathb4,	knight_dieb5	] {};
void()	knight_dieb5	=[	$deathb5,	knight_dieb6	] {};
void()	knight_dieb6	=[	$deathb6,	knight_dieb7	] {};
void()	knight_dieb7	=[	$deathb7,	knight_dieb8	] {};
void()	knight_dieb8	=[	$deathb8,	knight_dieb9	] {};
void()	knight_dieb9	=[	$deathb9,	knight_dieb10] {};
void()	knight_dieb10 = [	$deathb10,	knight_dieb11] {};
void()	knight_dieb11 = [	$deathb11,	knight_dieb11] {};
```

Again, the third state function changes solidity, and the final state function schedules itself. There are no calls to the shared monster AI functions that govern living behaviors, such as `ai_stand()` or `ai_run()`. Neither sequence schedules a return to a living behavior.

```mermaid
flowchart TD
    D1["knight_dieb1()"] -.-> D2["knight_dieb2()"]
    D2 -.-> D3["knight_dieb3(): solid = SOLID_NOT"]
    D3 -.-> D4["knight_dieb4()"]
    D4 -.-> D5["knight_dieb5()"]
    D5 -.-> D6["knight_dieb6()"]
    D6 -.-> D7["knight_dieb7()"]
    D7 -.-> D8["knight_dieb8()"]
    D8 -.-> D9["knight_dieb9()"]
    D9 -.-> D10["knight_dieb10()"]
    D10 -.-> D11["knight_dieb11()"]
    D11 -.-> D11
```

*Figure: Default continuations of the second death behavior sequence. It differs from the first in its animation frames and length, but changes solidity at the same relative step and repeatedly schedules its final state function.*

The source establishes which frames are selected but does not describe their poses. The two sequences implement essentially the same game logic, leaving the model animation to provide visual variety.

> **🔴 EDITORIAL — EXPERIMENT:** Missing figure. Extract the corresponding Knight model frames from the game assets, or capture both sequences in a controlled game session. Arrange the contact sheets one above the other, with animation frame names beneath each pose. Confirm how the motions and final poses differ, and verify asset publication permissions.

*Figure: The two normal Knight death animation sequences, showing the ten `death` frames and the eleven `deathb` frames. The third frame and final frame of each sequence should be identified.*

## Becoming Non-Solid

Both death behavior sequences contain exactly one explicit operation other than the operations associated with state-function syntax: they set the Knight's solidity to `SOLID_NOT` in their third state function.

This change does not occur when fatal damage is first applied. `Killed()` has already disabled damage and replaced the touch callback, but the Knight ordinarily retains the `SOLID_SLIDEBOX` value established in its spawn function through the first two death state functions.

Suppose the first state function is invoked at game time 20.0. With the nominal 0.1-second state-function interval, the second is scheduled for 20.1 and the third for 20.2. Thus, the Knight becomes non-solid approximately 0.2 seconds after the normal death behavior begins. The actual invocation times depend on the engine's processing of scheduled thinks. The supplied engine also contains an optional `FPS_20` compilation branch with a 0.05-second interval; here and in the figure we use the ordinary 0.1-second interval established earlier in the book.

| Nominal elapsed time | First sequence | Second sequence | Solidity |
|---:|---|---|---|
| 0.0 s | `knight_die1()` | `knight_dieb1()` | `SOLID_SLIDEBOX` |
| 0.1 s | `knight_die2()` | `knight_dieb2()` | `SOLID_SLIDEBOX` |
| 0.2 s | `knight_die3()` | `knight_dieb3()` | `SOLID_NOT` |
| 0.9 s | `knight_die10()` | `knight_dieb10()` | `SOLID_NOT` |
| 1.0 s | `knight_die10()` | `knight_dieb11()` | `SOLID_NOT` |
| Thereafter | `knight_die10()` | `knight_dieb11()` | `SOLID_NOT` |

![Normal death timeline showing both sequences, damage handling, and solidity](figures/normal-death-timeline.png)

*Figure: Nominal normal-death timeline. Numbers identify the state functions within each sequence. Damage is disabled immediately before the first state function, and solidity changes when the third executes. The final state functions continue to execute after their first invocation, indicated by arrows extending the final animation frames.*

The change in solidity is deliberately associated in the implementation with a particular state function. It is not computed from the shape of the animated model. Once `SOLID_NOT` is in effect, the corpse is not treated as an ordinary solid obstruction by other moving entities. Its original bounding box dimensions have not been replaced by a smaller, prone bounding box in either death behavior sequence.

> **🔴 EDITORIAL — EXPERIMENT:** Verify the collision transition in a controlled map. Instrument the first and third death state functions with their execution times, `solid` values, and animation frames. Compare the visible pose at the transition and test whether the player can move through the dying Knight before and after it. Do not assume the third frame coincides with the body reaching the floor until the animation has been examined.

## Remaining as a Corpse

The final state functions are unusual. Let us examine them together.

```c
void()	knight_die10=[	$death10,	knight_die10] {};
void()	knight_dieb11 = [	$deathb11,	knight_dieb11] {};
```

In each case, the animation frame remains the same and the default continuation is the same function. The fact that the function body is empty does not mean that executing the function has no effect.

Recall the expansion of state-function syntax discussed in the chapter on thinking, time, and animation. Conceptually, the first sequence's final state function behaves like the following ordinary function. This is an explanatory expansion, not original source code.

```c
void() knight_die10 =
{
    self.frame = $death10;
    self.think = knight_die10;
    self.nextthink = time + 0.1;
};
```

The scheduled continuation therefore keeps the corpse in the same pose while arranging another invocation of the same state function.

### Does a Corpse Continue Thinking?

The engine source confirms that the state-function instruction does not stop scheduling simply because the animation frame has not changed. In `WinQuake/pr_exec.c`, the interpreter handles `OP_STATE` with the following code.

```c
	case OP_STATE:
		ed = PROG_TO_EDICT(pr_global_struct->self);
#ifdef FPS_20
		ed->v.nextthink = pr_global_struct->time + 0.05;
#else
		ed->v.nextthink = pr_global_struct->time + 0.1;
#endif
		if (a->_float != ed->v.frame)
		{
			ed->v.frame = a->_float;
		}
		ed->v.think = b->function;
		break;
```

The test for a changed frame controls only the assignment to the entity's `frame` field. The assignments to `nextthink` and `think` occur whether the new frame differs from the previous one or not.

The engine's `SV_Physics_Step()` function in `WinQuake/sv_phys.c` invokes `SV_RunThink()` for an entity with the Knight's movement type. When the scheduled time is due, `SV_RunThink()` clears `nextthink`, establishes the entity context, and executes the registered think function. The final death state function then establishes another scheduled continuation.

```mermaid
flowchart TD
    A["Engine invokes final death state function"] --> B["OP_STATE: retain final animation frame"]
    B --> C["Set think to same state function"]
    C --> D["Set nextthink to time + 0.1"]
    D -.->|"Next scheduled invocation"| A
```

*Figure: Repeated execution of a final death state function. Solid arrows describe operations during an invocation; the dashed arrow denotes deferred execution. The loop does not represent recursion or an infinite loop inside a single invocation.*

A normal Knight corpse is visually static, but it has not stopped thinking. Under ordinary conditions, it continues to execute the final state function approximately ten times per second for as long as the entity remains present and its scheduling is not changed by another mechanism. Neither death sequence contains a request to remove the corpse.

The source does not establish that this repeated execution is a significant performance problem. It establishes that corpses have a continuing computational cost associated with scheduled thinking.

> **🔴 EDITORIAL — EXPERIMENT:** Instrument `knight_die10()` and `knight_dieb11()` and record their invocation times after the corpse has become visually static. Confirm the continuing execution at the nominal interval in the selected engine build.

### The Runtime State of a Corpse

At the end of an ordinary death sequence, the Knight is still the original entity. Selected fields are summarized below, assuming no independent map event has modified it.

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
| `flags` | Retains `FL_MONSTER` |
| `enemy` | Attacker assigned by `Killed()` |
| `th_die` | `knight_die` |

Although the QuakeC entity fields include `deadflag`, the normal Knight death path does not assign it. For the Knight, death is reflected in its health, damage handling, solidity, and scheduled continuation rather than a single explicit death-state assignment. The registered behavior callbacks still exist. In particular, `monster_use()` remains registered as the use callback, but it contains a guard that returns when health is zero or negative (as well as an earlier guard checking for an existing enemy).

Nor does the normal death path change the entity's movement type. The engine may still process step physics, including freefall when unsupported. A static animation frame does not imply an immovable entity.

## Gibbing the Knight

The alternative branch in `knight_die()` produces a different result. Rather than playing either normal death animation sequence, it calls `ThrowHead()` once and `ThrowGib()` three times. A gib is a representation of a separated body part in the game world. In this chapter we distinguish the head from the three additional gibs because the implementation manages them differently.

The models supplied to these functions are the Knight-specific `progs/h_knight.mdl` and the shared models `progs/gib1.mdl`, `progs/gib2.mdl`, and `progs/gib3.mdl`. The head model is precached in `monster_knight()`. The three shared gib models and the sound `player/udeath.wav` are precached in `world.qc`.

Both functions are shared game logic defined in `player.qc`, despite being used here for a monster. The first modifies the original entity; the second creates a new entity.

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

This is not a process that removes one monster and creates four new entities. There are four entities representing body parts afterward, of which only three have been newly created.

### Throwing the Head

The shared function `ThrowHead()` modifies `self`, which still represents the Knight.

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

The first two statements replace the Knight's model and select frame zero of the new model. The next statement sets `nextthink` to -1, disabling scheduled thinking. The function does not explicitly clear the `think` field; a previously registered function reference can remain there, but `SV_RunThink()` ignores a nonpositive scheduled time. This is a different outcome from normal death, in which the first state function replaces the scheduled continuation and the last state function continues scheduling itself.

The function then changes the movement type to `MOVETYPE_BOUNCE`, disables damage and solidity, changes the view offset, and establishes a different bounding box. The original Knight's bounding box extends 24 units below its origin and 40 units above it. The head configuration uses a box extending from zero to 56 units above its origin, with the same horizontal extents. `ThrowHead()` also lowers the origin by 24 units. These are physical parameters, not a measurement of the head model's visible size.

Next, `ThrowHead()` assigns an initial velocity using `VelocityForDamage()`, clears `FL_ONGROUND`, and assigns angular velocity. Clearing `FL_ONGROUND` is important because the ordinary engine implementation for bouncing entities returns without moving an entity that has this flag set. Angular velocity describes rotation rather than displacement. The assignment `crandom() * '0 600 0'` produces a random yaw-axis rotation rate between -600 and 600 degrees per second, with zero rates in the other two components.

There is no call to `spawn()` or `remove()` in this function. The original Knight entity retains its classname, the `FL_MONSTER` flag, and its registered behavior callbacks unless something else changes them. There is no scheduled removal established for the head. It is the same entity configured with a different model, movement type, and other physical properties.

### Throwing the Gibs

The function `ThrowGib()` takes the same two kinds of arguments, a model name and a numeric value used to determine velocity, but operates on a newly created entity.

```c
void(string gibname, float dm) ThrowGib =
{
	local	entity new;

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

The function calls the `spawn()` built-in function and stores the returned entity reference in the local variable `new`. The entity fields of a newly allocated entity are initially zeroed by the supplied engine's `ED_Alloc()` and `ED_ClearEdict()` implementation in `WinQuake/pr_edict.c`. Therefore, unlike the original head entity, each new gib starts without the Knight's registered behavior callbacks, damage-handling setting, or monster flag.

The gib is given the current position of `self`, the specified model, a zero-sized bounding box, and a randomized velocity. Like the head, it uses `MOVETYPE_BOUNCE` and `SOLID_NOT`. Its angular velocity is assigned separately for all three components, each using `random()*600`. The gib's movement is independent of the other body parts.

The order of operations in `knight_die()` is relevant here. `ThrowHead()` lowers the original entity's origin before `ThrowGib()` copies it. Thus the three additional entities are initialized at the already-adjusted origin, not at the original living Knight's origin.

Each additional gib has a limited lifetime. The function sets `think` to `SUB_Remove` and `nextthink` to `time + 10 + random()*10`. This schedules removal approximately 10 to 20 seconds after the gib is created. The scheduled function is defined in `subs.qc`.

```c
void() SUB_Remove = {remove(self);};
```

When the engine invokes this function, `self` represents the gib entity and `remove()` removes that entity. There is no equivalent removal schedule for the head in `ThrowHead()`.

| Property | Head | Additional gib |
|---|---|---|
| Entity | Original Knight | Newly created |
| Number produced | 1 | 3 |
| Model | Knight-specific head | Shared body-part model |
| Bounding box | Nonzero | Zero-sized |
| Movement type | `MOVETYPE_BOUNCE` | `MOVETYPE_BOUNCE` |
| Solidity | `SOLID_NOT` | `SOLID_NOT` |
| Scheduled thinking | Disabled | `SUB_Remove()` |
| Scheduled removal | None | 10–20 seconds after creation |

## Giving the Body Parts Velocity

Both `ThrowHead()` and `ThrowGib()` call `VelocityForDamage()`, a shared function in `player.qc`. Its argument is the remaining health of the entity, passed from `knight_die()` through the parameter `dm`.

```c
vector(float dm) VelocityForDamage =
{
	local vector v;

	v_x = 100 * crandom();
	v_y = 100 * crandom();
	v_z = 200 + 100 * random();

	if (dm > -50)
	{
//		dprint ("level 1\n");
		v = v * 0.7;
	}
	else if (dm > -200)
	{
//		dprint ("level 3\n");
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

![Top-down and side views of an example gib velocity vector and its scaled alternatives](figures/gib-velocity-scaling.png)

*Figure: Scaling a single illustrative velocity vector. The top-down view shows its x and y components, and the side view shows the magnitude of its horizontal component and its z component. All three arrows in each view share a direction. Positive scalar multiplication changes speed, not direction. Actual body parts receive independently generated vectors.*

The function contains three possible velocity multipliers, but the input to this function has already passed through `Killed()`. In the ordinary Knight death path, the health is no lower than -99 and gibbing only occurs below -40. Combining these conditions yields the following table.

| Argument `dm` | Multiplier | Reachable through Knight gibbing? |
|---|---:|---|
| Greater than -50 | 0.7 | Yes, when -50 < health < -40 |
| At most -50 and greater than -200 | 2 | Yes, when -99 ≤ health ≤ -50 |
| At most -200 | 10 | No |

For example, a Knight reduced to -45 health is gibbed using the 0.7 multiplier, while one reduced to -65 uses the multiplier of 2. Even if a single attack would reduce health to -250, `Killed()` limits it to -99 before the Knight's death behavior callback is invoked. The multiplier of 10 is therefore unreachable through this path.

```mermaid
flowchart TD
    A["Health after applied damage"] --> B["Killed(): clamp lower bound to -99"]
    B --> C{"Health less than -40?"}
    C -->|No| N["Normal death"]
    C -->|Yes| G["Generate randomized velocity vector"]
    G --> D{"Health greater than -50?"}
    D -->|Yes| E["Multiply vector by 0.7"]
    D -->|No| F["Multiply vector by 2"]
```

*Figure: The velocity-scaling decisions reachable through ordinary Knight gibbing. The third multiplier in the shared function is omitted because the preceding health limit prevents this path from reaching it. Arrows show conceptual control flow.*

The function's name suggests a relationship with damage, but it is important to follow the value actually supplied by the caller. In this case it is negative remaining health, not the amount of applied damage. The four body parts each receive a separately generated velocity, all scaled using the same remaining health. We do not need to assume why the shared function contains its third branch or characterize that branch as a bug.

## Moving and Bouncing After Death

Once the head and additional gibs have been configured, the QuakeC functions return. There is no Knight-specific sequence of state functions responsible for animating their flight. The engine takes over their physical movement.

The engine's `SV_Physics()` function in `WinQuake/sv_phys.c` selects `SV_Physics_Toss()` for entities with `MOVETYPE_BOUNCE`. That function first processes any scheduled thinking, then, for the ordinary non-`QUAKE2` implementation, returns without movement if `FL_ONGROUND` is set. Otherwise, it checks velocity, applies gravity, updates the angles using angular velocity, and attempts a displacement based on velocity and the engine frame time.

The movement operation is performed through `SV_PushEntity()`. If the resulting trace encounters a surface, `SV_Physics_Toss()` uses `ClipVelocity()` to modify velocity according to the surface normal. For `MOVETYPE_BOUNCE`, it supplies a backoff value of 1.5. On a sufficiently upward-facing surface (normal z component greater than 0.7), if the resulting vertical velocity is less than 60, the engine sets `FL_ONGROUND`, records the ground entity, and clears both velocity and angular velocity. Thus the bouncing entity can come to rest without any new monster-specific function being invoked.

```mermaid
flowchart TD
    A["SV_Physics(): MOVETYPE_BOUNCE"] --> B["SV_Physics_Toss()"]
    B --> C["SV_RunThink(): execute due callback if any"]
    C --> D{"Entity removed?"}
    D -->|Yes| X["Return"]
    D -->|No| E{"FL_ONGROUND set?"}
    E -->|Yes| X
    E -->|No| F["Check velocity; apply gravity; update angles"]
    F --> G["SV_PushEntity(): attempt displacement"]
    G --> H{"Collision?"}
    H -->|No| X
    H -->|Yes| I["ClipVelocity(): modify velocity"]
    I --> J{"Suitable surface and low vertical velocity?"}
    J -->|Yes| K["Set FL_ONGROUND; clear velocities"]
    J -->|No| L["Retain modified velocity"]
```

*Figure: Selected control flow in the engine's ordinary bouncing-entity physics. The arrows show execution order, not necessarily direct calls. Water transitions, entity removal during collision processing, and other details are omitted. The engine repeats physics processing on subsequent server frames.*

### Why Do Non-Solid Body Parts Bounce?

At first glance, the combination of `MOVETYPE_BOUNCE` and `SOLID_NOT` might appear contradictory. If an entity is non-solid, why does it not fall through the floor?

The answer lies in the movement trace used by the engine. The relevant selection logic in `SV_PushEntity()` is reproduced below.

```c
	if (ent->v.movetype == MOVETYPE_FLYMISSILE)
		trace = SV_Move (ent->v.origin, ent->v.mins, ent->v.maxs, end, MOVE_MISSILE, ent);
	else if (ent->v.solid == SOLID_TRIGGER || ent->v.solid == SOLID_NOT)
	// only clip against bmodels
		trace = SV_Move (ent->v.origin, ent->v.mins, ent->v.maxs, end, MOVE_NOMONSTERS, ent);
	else
		trace = SV_Move (ent->v.origin, ent->v.mins, ent->v.maxs, end, MOVE_NORMAL, ent);
```

For non-solid moving entities, the engine uses `MOVE_NOMONSTERS` when testing the proposed movement. In `WinQuake/world.c`, `SV_ClipToLinks()` excludes linked entities whose solidity is not `SOLID_BSP` for this trace type. The movement trace also considers the world geometry itself. A non-solid gib can therefore collide with the floor and other suitable solid brush geometry during its own movement without acting as an ordinary solid obstacle to players and monsters.

Finally, notice that `SV_RunThink()` occurs before the on-ground check in `SV_Physics_Toss()`. An additional gib can be removed by its scheduled `SUB_Remove()` even after it has come to rest. Conversely, the head can continue undergoing physical movement with its scheduled thinking disabled. The engine's thinking and physics mechanisms are distinct.

> **🔴 EDITORIAL — EXPERIMENT:** Missing figure. Capture a gibbing death in a controlled level with a flat floor. Trace the original entity reference and the three additional entities, their velocities, `FL_ONGROUND`, and removal times. Verify the head's persistence and each additional gib's disappearance after its scheduled lifetime. Use the resulting images to illustrate the transition from flight to rest and eventual removal of the additional gibs.

*Figure: A gibbed Knight's head and three additional body-part entities during flight, after landing, and after the additional gibs have been removed.*

## Comparing the Outcomes

We can now trace the principal changes to the original Knight entity through the death-processing logic and either outcome. Notice that kill accounting and target activation are shared between both paths, whereas the changes to animation, movement type, and scheduling are determined by the Knight-specific death behavior and its helpers.

```mermaid
flowchart TD
    A["Living Knight: positive health; DAMAGE_AIM; SOLID_SLIDEBOX; MOVETYPE_STEP"] --> B["T_Damage(): health becomes zero or negative"]
    B --> C["Killed(): clamp health; enemy = attacker; increment kill counter"]
    C --> D["takedamage = DAMAGE_NO; touch = SUB_Null"]
    D --> E["monster_death_use(): process applicable death targets"]
    E --> F["knight_die(): choose death behavior"]
    F -->|"Normal death"| G["Select and immediately invoke first death state function"]
    G -.->|"Scheduled continuations"| H["Third state function: SOLID_NOT"]
    H -.->|"Remaining scheduled continuations"| I["Final state function: same frame; schedule itself"]
    I -.-> I
    F -->|"Gibbing"| J["ThrowHead(): change model, frame, solidity, movement type and velocity; disable thinking"]
    J --> K["ThrowGib() three times: create additional entities"]
```

*Figure: Selected entity-field changes during the Knight's death. Solid arrows show immediate progression through shared and monster-specific game logic. Dashed arrows identify subsequent scheduled execution; several intermediate state functions are omitted. The kill counter is global rather than an entity field.*

The following table compares the original entity after normal death, the original entity after gibbing, and one of the additional gib entities. The comparison assumes that the normal death animation sequence has reached its final frame and that no external game event has modified or removed the entities.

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

All three types of entities can remain in the game world after the Knight has been counted as killed. What differs is how they are configured, how they move, and how their subsequent existence is managed.

## Summary

In this chapter, we examined how fatal damage ends the Knight's living behaviors. `T_Damage()` invokes `Killed()` immediately when the Knight's health reaches zero or becomes negative. The shared game logic records the kill, disables damage, replaces the touch callback, and processes applicable death-triggered map events before invoking the Knight's death behavior callback.

The Knight chooses between two normal death behavior sequences and gibbing based on its remaining health. Both normal sequences change solidity in their third state function and repeatedly schedule their final state function, leaving the original entity as a corpse. Gibbing instead transforms the original entity into a head, disables its scheduled thinking, and creates three additional entities with scheduled removal.

The initial velocities and physical properties of the body parts are configured by shared QuakeC functions. Their subsequent movement and collisions are simulated by the engine. In either case, death does not automatically remove the monster entity or clear every callback associated with it.

We have now investigated the individual behaviors of the Knight from initialization through death. In the next chapter, we will combine these mechanisms into a complete account of how a Knight encounter unfolds.

