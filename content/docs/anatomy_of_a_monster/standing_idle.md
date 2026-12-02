---
title: "Standing Idle"
weight: 50
---

# Standing Idle

In the previous chapter, we examined how a Knight is created and initialized, and how it enters its first behavior.

A Knight placed in a map without a patrol route typically begins by standing in one place. It remains there until something causes it to change its behavior, such as noticing the player.

Although the Knight appears to be doing very little, its game code continues to execute. It repeatedly advances through a standing animation sequence while looking for an enemy and determining whether it should begin walking.

In this chapter, we will examine how this apparently simple behavior is implemented.

## Entering the Standing Behavior

Recall that the Knight's spawn function, `monster_knight()` in `knight.qc`, registers a behavior callback for standing:

```c
self.th_stand = knight_stand1;
```

The function `knight_stand1()` is the behavior entry point for the Knight's standing sequence.

When a Knight is initialized without a target, the following branch of `walkmonster_start_go()` in `monsters.qc` is executed:

```c
else
{
	self.pausetime = 99999999;
	self.th_stand ();
}
```

The code establishes a distant time at which the monster may resume walking and immediately invokes the registered standing behavior callback.

For the Knight, this means executing `knight_stand1()`.

This begins a behavior sequence that may continue repeating for the remainder of the game, unless something causes the Knight to change its behavior.

## The Standing Behavior Sequence

The Knight's standing animation consists of nine animation frames. Their names are declared near the beginning of `knight.qc`:

```c
$frame stand1 stand2 stand3 stand4 stand5 stand6 stand7 stand8 stand9
```

These names identify animation frames in the Knight's model, `progs/knight.mdl`.

Each animation frame has a corresponding state function. The complete standing behavior sequence is defined in `knight.qc` as follows:

```c
void()	knight_stand1	=[	$stand1,	knight_stand2	] {ai_stand();};
void()	knight_stand2	=[	$stand2,	knight_stand3	] {ai_stand();};
void()	knight_stand3	=[	$stand3,	knight_stand4	] {ai_stand();};
void()	knight_stand4	=[	$stand4,	knight_stand5	] {ai_stand();};
void()	knight_stand5	=[	$stand5,	knight_stand6	] {ai_stand();};
void()	knight_stand6	=[	$stand6,	knight_stand7	] {ai_stand();};
void()	knight_stand7	=[	$stand7,	knight_stand8	] {ai_stand();};
void()	knight_stand8	=[	$stand8,	knight_stand9	] {ai_stand();};
void()	knight_stand9	=[	$stand9,	knight_stand1	] {ai_stand();};
```

Each state function selects an animation frame, establishes a default continuation and immediately calls `ai_stand()`.

The first state function selects `$stand1` and schedules `knight_stand2()`. The second selects `$stand2` and schedules `knight_stand3()`, and so on.

The final state function, `knight_stand9()`, schedules `knight_stand1()`, returning the Knight to the beginning of the sequence.

The nine state functions therefore form a repeating behavior sequence.

```mermaid
flowchart TD
    S1["knight_stand1()<br/>$stand1"]
    S2["knight_stand2()<br/>$stand2"]
    S3["knight_stand3()<br/>$stand3"]
    S4["knight_stand4()<br/>$stand4"]
    S5["knight_stand5()<br/>$stand5"]
    S6["knight_stand6()<br/>$stand6"]
    S7["knight_stand7()<br/>$stand7"]
    S8["knight_stand8()<br/>$stand8"]
    S9["knight_stand9()<br/>$stand9"]

    S1 -.-> S2
    S2 -.-> S3
    S3 -.-> S4
    S4 -.-> S5
    S5 -.-> S6
    S6 -.-> S7
    S7 -.-> S8
    S8 -.-> S9
    S9 -.-> S1
```

*Figure: The Knight's standing behavior sequence. Each node identifies a state function and its associated animation frame. Dashed arrows represent default continuations. Possible interruptions are omitted.*

Notice that the function bodies are identical. Although each state function selects a different animation frame and establishes a different default continuation, each performs the same AI operation.

The animation sequence is specific to the Knight, whereas the standing logic is implemented by the shared monster AI.

> **🔴 EDITORIAL — SOURCE:** Inspect the original `progs/knight.mdl` model and verify the correspondence between its animation frames and the QuakeC frame declarations. Subject to permission to reproduce the game artwork, insert a 3 × 3 contact sheet showing the nine standing animation frames from a consistent viewpoint. An animated GIF may accompany the contact sheet in the web edition.

## Executing a Standing State Function

Consider the first state function in the standing behavior sequence:

```c
void() knight_stand1 = [$stand1, knight_stand2] {ai_stand();};
```

There are three components to this definition:

| Component | Purpose |
|---|---|
| `$stand1` | The animation frame to select. |
| `knight_stand2` | The default continuation. |
| `ai_stand();` | The game logic to execute immediately. |

Recall that the special state-function syntax performs additional operations before executing the function body.

We can express the function conceptually using ordinary QuakeC statements:

```c
// Conceptual expansion of knight_stand1().
void() knight_stand1 =
{
    self.nextthink = time + 0.1;
    self.frame = $stand1;
    self.think = knight_stand2;

    ai_stand();
};
```

The assignments represent the operations performed by the engine when executing the state declaration, using the usual 0.1-second scheduling interval.

The entity field `frame` identifies the selected animation frame, `think` identifies the scheduled function, and `nextthink` specifies when that function is scheduled to execute.

Importantly, these properties are established before `ai_stand()` is called.

If `ai_stand()` returns without changing them, the engine will subsequently execute `knight_stand2()`. That function will select the next animation frame, establish another default continuation and call `ai_stand()` again.

There is no explicit loop statement in the QuakeC implementation. The repetition arises from the scheduled continuations of the nine state functions.

This also means that `ai_stand()` does not need to explicitly schedule the next standing state function. It only needs to intervene when the existing continuation is no longer appropriate.

## The Shared Standing Logic

The function `ai_stand()` is defined in `ai.qc` and forms part of the shared monster AI.

Its complete implementation is surprisingly small:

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

Here, `self` refers to the monster whose standing state function is executing.

The function performs two checks. First, it attempts to find an enemy. Second, if no enemy is found, it determines whether the monster should begin walking.

If neither check causes a change of behavior, the function returns without replacing the default continuation.

```mermaid
flowchart TD
    A["ai_stand()"]
    F["FindTarget()"]
    D{"Target found?"}
    P{"time > self.pausetime?"}
    W["self.th_walk()"]
    R1["Return"]
    R2["Return"]
    R3["Return"]

    A --> F
    F --> D
    D -->|Yes| R1
    D -->|No| P
    P -->|Yes| W
    W --> R2
    P -->|No| R3
```

*Figure: Control flow within `ai_stand()`. Solid arrows represent immediate execution and control flow. A successful call to `FindTarget()` has already initiated hunting before returning.*

Let's examine each of the possible outcomes.

### Finding an Enemy

The first operation performed by `ai_stand()` is a call to `FindTarget()`:

```c
if (FindTarget ())
	return;
```

The function `FindTarget()` attempts to identify an enemy for the monster.

For now, we are interested in two properties of this function.

First, it returns a value indicating whether an enemy has been successfully acquired.

Second, it has side effects. A successful call does not merely report that an enemy has been found. It also initiates a change in the monster's behavior.

Consequently, if `FindTarget()` succeeds, there is nothing further for `ai_stand()` to do. It returns immediately.

Notice that every standing state function calls `ai_stand()`, which in turn calls `FindTarget()`. The Knight therefore has an opportunity to acquire an enemy during the execution of every standing state function.

It does not need to complete the standing animation sequence before reacting to an enemy.

We will examine the implementation of `FindTarget()` in the chapter *Finding an Enemy*, including how the monster identifies potential enemies and determines whether they can be detected.

### Resuming Walking

If `FindTarget()` does not succeed, `ai_stand()` performs a second check:

```c
if (time > self.pausetime)
{
	self.th_walk ();
	return;
}
```

The entity field `pausetime` represents a deadline expressed in game time. We will refer to this as the monster's pause deadline.

Despite its name, `pausetime` does not represent the amount of time remaining before the monster resumes walking. It represents a point in game time against which the current value of `time` is compared.

The standing logic does not decrement `pausetime`. Instead, it repeatedly checks whether the current time has passed the deadline.

Notice that the comparison uses the greater-than operator. If `time` is exactly equal to `pausetime`, the condition is false.

Recall that a Knight initialized without a target is assigned the following value:

```c
self.pausetime = 99999999;
```

This establishes a deadline sufficiently distant that it effectively prevents the Knight from beginning to walk merely because game time has elapsed during ordinary play.

The same entity field is also used when monsters stop following a patrol route. We will examine this use of `pausetime` in the next chapter.

If the pause deadline has passed, `ai_stand()` immediately invokes the registered walking behavior callback, `self.th_walk()`.

Because the call to `FindTarget()` occurs first, acquiring an enemy takes precedence over resuming walking.

### Continuing to Stand

If no enemy is found and the pause deadline has not passed, execution reaches the end of `ai_stand()`.

No additional scheduling is performed.

The animation frame and default continuation established by the calling state function remain in place. The Knight continues its standing behavior when the next scheduled state function executes.

Interestingly, the comment preceding the implementation of `ai_stand()` describes the behavior as follows:

```c
The monster is staying in one place for a while, with slight angle turns
```

The body of the function also contains the following comment:

```c
// change angle slightly
```

However, there is no corresponding executable code.

When neither conditional causes a change of behavior, `ai_stand()` does not explicitly change the monster's orientation, request movement or play a sound.

The changing animation frames may give the appearance of movement, but this is distinct from changing the entity's position or orientation in the game world.

This is a small example of a discrepancy between the source code and its comments. The comments describe a behavior that the implementation does not perform on this execution path.

## Timing the Standing Behavior

Under the usual state-function scheduling interval of 0.1 seconds, each standing state function schedules the next to execute one tenth of a second later.

Assuming that the sequence is not interrupted and that no other code modifies its scheduling, its execution proceeds as follows:

| Relative Game Time | State Function | Selected Animation Frame |
|---:|---|---|
| 0.0 | `knight_stand1()` | `$stand1` |
| 0.1 | `knight_stand2()` | `$stand2` |
| 0.2 | `knight_stand3()` | `$stand3` |
| 0.3 | `knight_stand4()` | `$stand4` |
| 0.4 | `knight_stand5()` | `$stand5` |
| 0.5 | `knight_stand6()` | `$stand6` |
| 0.6 | `knight_stand7()` | `$stand7` |
| 0.7 | `knight_stand8()` | `$stand8` |
| 0.8 | `knight_stand9()` | `$stand9` |
| 0.9 | `knight_stand1()` | `$stand1` |

*Table: Illustrative timing of an uninterrupted standing behavior sequence.*

One complete repetition of the standing behavior sequence therefore has a nominal duration of 0.9 seconds.

During this period, `ai_stand()` is executed nine times, giving the Knight nine opportunities to acquire an enemy or resume walking.

Expressed another way, the Knight ordinarily executes its standing logic approximately ten times per second.

This is the frequency at which the standing state functions are scheduled to execute. It is not necessarily the frequency at which the game is rendered or the engine updates the game world.

### The First Standing Frame

There is a small exception to this timing when the Knight first enters its standing behavior during initialization.

Recall the final statement in `walkmonster_start_go()`:

```c
self.nextthink = self.nextthink + random()*0.5;
```

This think-time offset is applied after the initial behavior callback has been invoked.

Assuming `knight_stand1()` does not initiate a change of behavior, it establishes `knight_stand2()` as its continuation and schedules it to execute 0.1 seconds later.

The initialization function then adds a random interval of up to approximately half a second to the scheduled time.

As a result, the first standing animation frame may remain selected for longer than the subsequent frames.

Once `knight_stand2()` executes, the usual state-function scheduling interval is established again.

> **🔴 EDITORIAL — EXPERIMENT:** Instrument the first few standing state-function executions after initialization. Record `time`, `frame` and `nextthink` to verify the extended initial interval and the subsequent 0.1-second scheduling intervals. Use a Knight without a patrol route or a detectable enemy.

## Leaving the Standing Behavior

We have seen that the standing state functions establish a repeating sequence of default continuations.

We have also seen that `ai_stand()` provides two opportunities to leave this sequence.

The mechanisms used to initiate these changes of behavior are different. Resuming walking involves an immediate function call, whereas acquiring an enemy involves scheduling a function for deferred execution.

This distinction is worth examining in more detail.

### Switching to Walking

Recall that the Knight's spawn function registers its walking behavior callback as follows:

```c
self.th_walk = knight_walk1;
```

When the pause deadline has passed, `ai_stand()` executes:

```c
self.th_walk ();
```

For the Knight, this is an immediate call to `knight_walk1()`.

Suppose that the Knight is currently executing `knight_stand4()`. Its state declaration has selected `$stand4` and established `knight_stand5()` as its default continuation.

The subsequent call to `knight_walk1()` selects `$walk1` and establishes `knight_walk2()` as a new default continuation.

It also executes the body of `knight_walk1()`, which includes a call to `ai_walk(3)`.

These operations occur before the original invocation of `knight_stand4()` has finished.

The standing continuation is replaced, and the walking behavior begins immediately.

```mermaid
flowchart TD
    S["knight_stand4()"]
    A["ai_stand()"]
    W1["knight_walk1()"]
    W2["knight_walk2()"]

    S --> A
    A -->|"self.th_walk()"| W1
    W1 -.->|0.1 seconds| W2
```

*Figure: Switching from standing to walking. Solid arrows represent immediate function calls, and the dashed arrow represents the new default continuation.*

There is no requirement to finish the remaining five standing state functions before beginning the walking behavior.

The walking continuation shown in the figure is itself a default continuation. As we will see in the next chapter, `ai_walk()` may also initiate a further change of behavior.

### Switching to Hunting

A successful call to `FindTarget()` uses a different mechanism to interrupt the standing behavior sequence.

Near the end of `FindTarget()` in `ai.qc`, we find the following statements:

```c
FoundTarget ();

return TRUE;
```

The function `FoundTarget()` performs several operations associated with acquiring an enemy, including calling `HuntTarget()`.

Within `HuntTarget()`, two assignments are particularly relevant to our discussion:

```c
self.think = self.th_run;
```

And:

```c
self.nextthink = time + 0.1;
```

Rather than immediately invoking the running behavior callback, `HuntTarget()` assigns the function reference to the entity's `think` field and establishes its scheduled execution time.

Recall that the Knight's running behavior callback is registered as follows:

```c
self.th_run = knight_run1;
```

Consequently, `HuntTarget()` replaces the standing continuation with `knight_run1()`.

Unlike the transition to walking, the first running state function does not execute immediately.

The currently selected standing animation frame remains selected until another operation changes it. Under ordinary execution, this happens when the engine subsequently invokes `knight_run1()`.

```mermaid
flowchart TD
    S["knight_stand4()"]
    A["ai_stand()"]
    F["FindTarget()"]
    FT["FoundTarget()"]
    H["HuntTarget()"]
    R["knight_run1()"]

    S --> A
    A --> F
    F --> FT
    FT --> H
    H -.->|0.1 seconds| R
```

*Figure: Switching from standing to hunting. The immediate function calls establish a new scheduled continuation. The first running state function executes later.*

Other operations associated with acquiring an enemy, such as playing the Knight's sight sound, occur during the immediate function calls.

We will examine these operations in detail in the chapter *Waking Up and Hunting*.

### Comparing the Transitions

We can compare the three possible outcomes of the standing logic by examining the resulting entity fields.

Suppose `knight_stand4()` executes at game time 10.0 seconds.

The following table shows the values of `frame`, `think` and `nextthink` after the current sequence of function calls has completed.

| Entity Field | Continue Standing | Switch to Walking | Begin Hunting |
|---|---|---|---|
| `frame` | `$stand4` | `$walk1` | `$stand4` |
| `think` | `knight_stand5` | `knight_walk2` | `knight_run1` |
| `nextthink` | 10.1 | 10.1 | 10.1 |

*Table: Illustrative entity-field values following three possible outcomes of the standing logic, assuming no further interruptions or scheduling adjustments.*

In each case, the next state function is scheduled to execute at the same time.

However, the selected animation frame and the scheduled function differ.

When the Knight continues standing, the original default continuation remains in place.

When the Knight switches to walking, both the animation frame and the scheduled continuation are replaced by the immediate call to `knight_walk1()`.

When the Knight begins hunting, the scheduled continuation is replaced, but the standing animation frame remains selected.

This illustrates why the runtime state of a monster cannot be determined solely from its currently selected animation frame. A Knight displaying a standing animation frame may already have acquired an enemy and scheduled the beginning of its running behavior.

There are also ways to interrupt the standing behavior sequence from outside `ai_stand()`, such as activation through the monster's use callback or receiving damage.

We will examine these mechanisms separately. The transitions described here are those initiated by the standing logic itself.

## Summary

In this chapter, we examined how the Knight implements its standing behavior.

The behavior consists of nine state functions, each of which selects an animation frame, establishes a default continuation and immediately calls the shared function `ai_stand()`.

The default continuations form a repeating sequence. Under ordinary scheduling conditions, the sequence repeats approximately every 0.9 seconds.

The shared standing logic attempts to acquire an enemy and checks whether the monster's pause deadline has passed. If neither operation causes a change of behavior, the default continuation remains in place.

We also examined two mechanisms for changing behavior: immediately invoking another state function and replacing the scheduled continuation for deferred execution.

These mechanisms are used extensively throughout the implementation of Quake's monsters.

Although the Knight may appear to be doing nothing while standing idle, it is repeatedly executing game logic and providing opportunities to respond to changes in the game world.

In the next chapter, we will examine the Knight's walking behavior, which extends this pattern to include movement through the game world and the ability to follow predefined patrol routes.

