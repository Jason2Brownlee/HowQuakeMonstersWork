---
title: "Thinking, Time and Animation"
weight: 70
---

# Thinking, Time and Animation

A monster standing in a room may appear to be doing very little. Its model changes poses, it looks for an enemy, and it may suddenly begin walking or attacking. Other monsters perform their own activities at the same time. How does the game code arrange for all of this to happen?

We examine how the engine invokes QuakeC functions, how entities schedule their own execution through `think` and `nextthink`, and how the special state-function syntax couples animation with game logic. The examples use the Grunt (`soldier.qc`) in the original QuakeC v1.01 source and the `WinQuake` implementation in the supplied GPL engine source.

## Executing Game Code

QuakeC functions execute when invoked by the engine or by other QuakeC functions. Three mechanisms are particularly relevant to monsters:

| Mechanism | Example |
| --- | --- |
| Immediate function call | A state function calls `ai_stand()`. |
| Deferred execution | The engine invokes a scheduled `think` function. |
| Event-driven execution | Contact with another entity causes a touch callback to execute. |

These are different ways of initiating execution, not different kinds of function definition. A function can be called immediately on one occasion and scheduled for deferred execution on another.

The engine executes compiled QuakeC through the virtual machine function `PR_ExecuteProgram()` in `pr_exec.c`. For example, `SV_Physics()` in `sv_phys.c` invokes the global `StartFrame()` function at the beginning of server physics processing. When processing individual entities, it also provides opportunities for their scheduled functions to execute. There is no corresponding global function that updates every monster's AI on every engine frame.

Events provide another way for game code to execute. The engine's `SV_Impact()` in `sv_phys.c` and `SV_TouchLinks()` in `world.c` can invoke touch callbacks, establishing `self` and `other` to identify the participating entities. Other callbacks are invoked by the game code itself. For example, `SUB_UseTargets()` in `subs.qc` can invoke a use callback, and `T_Damage()` in `combat.qc` can invoke a pain callback. Such calls need not wait for the affected entity's next scheduled think.

Once a QuakeC function begins executing, an ordinary call such as `ai_stand()` executes as part of that call chain. Assigning a function reference to an entity field, by contrast, does not invoke the referenced function.

## Thinking

Thinking is the mechanism through which an entity arranges for game logic to execute at a later time. It is used by monsters, projectiles, doors, and other entities. Three values are central to this mechanism. Their declarations in `defs.qc` are shown below, collected from separate locations in the file.

```c
float		time;
.void()		think;
.float		nextthink;
```

The global `time` contains the game-time value supplied to the executing code. The entity's `nextthink` field specifies an absolute execution time in seconds of game time, and its `think` field contains the function reference to invoke.

For example, the following illustrative statements arrange for the entity's registered running behavior callback to execute in 0.1 seconds:

```c
self.think = self.th_run;
self.nextthink = time + 0.1;
```

If `time` is 10.0, `nextthink` becomes approximately 10.1. The current function can finish without executing the running behavior. The function reference and execution time remain in the entity's fields until the engine processes them or other code changes them.

### How the Engine Invokes a Think Function

Ordinary walking monsters use the engine's `MOVETYPE_STEP` movement type. During server physics processing, `SV_Physics_Step()` calls `SV_RunThink()` in `sv_phys.c`. The latter determines whether the entity's scheduled function should execute.

```c
qboolean SV_RunThink (edict_t *ent)
{
	float	thinktime;

	thinktime = ent->v.nextthink;
	if (thinktime <= 0 || thinktime > sv.time + host_frametime)
		return true;

	if (thinktime < sv.time)
		thinktime = sv.time;	// don't let things stay in the past.
								// it is possible to start that way
								// by a trigger with a local time.
	ent->v.nextthink = 0;
	pr_global_struct->time = thinktime;
	pr_global_struct->self = EDICT_TO_PROG(ent);
	pr_global_struct->other = EDICT_TO_PROG(sv.edicts);
	PR_ExecuteProgram (ent->v.think);
	return !ent->free;
}
```

The engine compares the scheduled time against the end of the current server physics frame (`sv.time + host_frametime`). If `nextthink` is nonpositive or beyond that time, it returns without invoking the function. Otherwise, it uses the scheduled time, clamped to the current server time if it is already in the past, as the QuakeC global `time`.

The engine clears `nextthink`, establishes `self` as the thinking entity and `other` as the world entity, and executes the function referenced by `think`. The final return value indicates whether the entity still exists.

Clearing `nextthink` is significant. Thinking does not automatically repeat. Unless game code establishes another positive think time, the engine will not invoke the entity's function through this mechanism again, even if `think` still contains a function reference.

The implementation also explains why a scheduled time is not a precise wall-clock invocation time. The engine processes scheduled functions within server physics frames. The value supplied through `time` can be the scheduled time within that frame, rather than the time at its beginning. Other entry points, such as touch handling, can set `time` to `sv.time` instead. It is a global, not a private clock belonging to the monster.

### Independent Thinking

Each monster has its own `think` and `nextthink` fields. Two monsters can perform the same activity but have different scheduled times. They need not advance their animation sequences together.

![Two monsters following offset schedules for standing and a third following a running schedule, with invocations nominally spaced one tenth of a second apart.](figures/independent-thinking.svg)

*Figure: Illustrative scheduled thinking for three monsters. Each dot represents a scheduled invocation, not continuous execution. The times are idealized game-time values, not measured engine execution times or CPU execution order.*

Independent scheduling does not mean that monsters execute on separate threads. `SV_Physics()` processes entities in turn. Between think invocations, an entity remains in the game world, and physics and game events may still affect it.

## Animation Frames

The `frame` entity field identifies the currently selected animation frame of the entity's model. An animation frame is an individual model pose, not a function. Selecting different frames in succession produces an animation sequence.

The beginning of `soldier.qc` contains the following declarations:

```c
$frame stand1 stand2 stand3 stand4 stand5 stand6 stand7 stand8

$frame death1 death2 death3 death4 death5 death6 death7 death8
$frame death9 death10
```

The `$frame` directive establishes names for model frame indices. The game code subsequently refers to these names using expressions such as `$stand1` and `$stand2`. The names must correspond to the frames expected in the model. The declarations do not themselves animate the model or cause functions to execute.

> **🔴 EDITORIAL — SOURCE:** Verify the compiler’s handling of `$frame` declarations and the correspondence with the original model before adding numeric frame indices or a model contact sheet. Neither the compiler source nor the model assets are included in the supplied archives.

A function can select a frame by assigning a value to `self.frame`. To animate a monster, the game code must arrange for these selections to change over time. QuakeC provides special syntax for doing this alongside scheduled execution.

## State Functions

Consider the first function in the Grunt's standing sequence in `soldier.qc`:

```c
void()	army_stand1	=[	$stand1,	army_stand2	] {ai_stand();};
```

This is a state function. In addition to the function body, its definition specifies an animation frame and a default continuation: the function to be scheduled for subsequent execution.

![Annotated Grunt state function showing the function name, animation frame, default continuation, and function body.](figures/state-function-syntax.svg)

*Figure: The components of a QuakeC state function. The bracketed declaration selects a model frame and establishes a default continuation before the body executes. Whitespace and line breaks have been adjusted for the illustration.*

When `army_stand1()` executes, it selects `$stand1`, schedules `army_stand2()` for execution in 0.1 seconds, and calls the shared monster AI function `ai_stand()`. The latter is an immediate function call. The reference to `army_stand2` in the brackets does not invoke it.

### Expanding the Syntax

We can express the effect of the state declaration using a conceptual ordinary function:

```c
void() army_stand1 =
{
    self.nextthink = time + 0.1;
    self.frame = $stand1;
    self.think = army_stand2;

    ai_stand();
};
```

This is an explanatory expansion, not the original source or a description of the compiler's transformation. The first three statements establish the frame and scheduling information. The remaining statement performs the game logic specified in the original function body.

Importantly, the default continuation is established *before* the body executes. Any function called from the body can therefore replace it.

### State Functions in the Virtual Machine

The special syntax is supported by a virtual machine instruction, `OP_STATE`. Its implementation in `PR_ExecuteProgram()` in `pr_exec.c` establishes the fields directly:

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

The instruction obtains the entity identified by `self`, sets `nextthink`, changes `frame` if necessary, and assigns the function reference to `think`. Execution then proceeds into the function body. The conceptual expansion above omits the redundant-assignment check for `frame`.

The normal branch schedules execution 0.1 seconds in the future. The supplied engine source also contains an alternative compile-time `FPS_20` branch using 0.05 seconds; the remainder of this chapter assumes the normal branch.

An uninterrupted series of state functions retaining this schedule executes at a nominal rate of ten invocations per second. This does not mean that the engine renders ten frames per second, that physics runs at this rate, or even that every invocation selects a different model frame. It is the default interval established by a state function, and the game code can change it.

## Behavior Sequences

Related state functions are organized into behavior sequences. For example, the Grunt's standing sequence consists of eight functions in `soldier.qc`:

```c
void()	army_stand1	=[	$stand1,	army_stand2	] {ai_stand();};
void()	army_stand2	=[	$stand2,	army_stand3	] {ai_stand();};
void()	army_stand3	=[	$stand3,	army_stand4	] {ai_stand();};
void()	army_stand4	=[	$stand4,	army_stand5	] {ai_stand();};
void()	army_stand5	=[	$stand5,	army_stand6	] {ai_stand();};
void()	army_stand6	=[	$stand6,	army_stand7	] {ai_stand();};
void()	army_stand7	=[	$stand7,	army_stand8	] {ai_stand();};
void()	army_stand8	=[	$stand8,	army_stand1	] {ai_stand();};
```

Each function selects the corresponding standing animation frame and invokes `ai_stand()`. The default continuation of each function is the next function in the sequence. The final function schedules the first, forming a repeating sequence.

```mermaid
flowchart TD
    accTitle: Grunt standing default continuations
    accDescr: Eight standing state functions form a scheduled loop. The middle four functions are represented by a single abbreviated node.
    A["army_stand1()<br/>$stand1"] -.-> B["army_stand2()<br/>$stand2"]
    B -.-> C["army_stand3()<br/>$stand3"]
    C -.-> D["army_stand4() through army_stand7()<br/>$stand4 through $stand7"]
    D -.-> E["army_stand8()<br/>$stand8"]
    E -.-> A
```

*Figure: Default continuation graph for the Grunt's standing behavior sequence. Dashed arrows represent scheduled continuations, normally 0.1 seconds apart. Four intermediate functions are abbreviated, and possible interruptions are omitted.*

There is no explicit loop executing these functions continuously. For a sequence progressing entirely through scheduled thinking, each invocation returns to the engine. The engine invokes the next scheduled function when its think time falls within an applicable server physics frame.

Assuming the sequence begins at time 10.0 and no game logic changes the default schedule, the fields evolve as follows. The values are idealized and are shown after each invocation completes.

| Invocation time | Function executed | `frame` | `think` | `nextthink` |
| ---: | --- | --- | --- | ---: |
| 10.0 | `army_stand1()` | `$stand1` | `army_stand2` | 10.1 |
| 10.1 | `army_stand2()` | `$stand2` | `army_stand3` | 10.2 |
| 10.2 | `army_stand3()` | `$stand3` | `army_stand4` | 10.3 |
| ... | ... | ... | ... | ... |
| 10.7 | `army_stand8()` | `$stand8` | `army_stand1` | 10.8 |
| 10.8 | `army_stand1()` | `$stand1` | `army_stand2` | 10.9 |

Notice that while `$stand1` is selected, `think` already references `army_stand2`. The currently selected animation frame and the scheduled continuation describe different aspects of the monster's runtime state.

The standing animation sequence consists of the eight model poses. The standing behavior sequence encompasses the functions that select those poses, invoke shared monster AI, and schedule subsequent execution. A behavior sequence is an organizational pattern in the game code, not a separate QuakeC language construct.

Not all sequences form loops. Consider two state functions from separate locations in `soldier.qc`:

```c
void()	army_atk9	=[	$shoot9,	army_run1	] {ai_face();};
void()	army_die10	=[	$death10,	army_die10	] {};
```

The final attack state function schedules the beginning of the running behavior. The final state function of one death sequence schedules itself, leaving the same animation frame selected while continuing to think. The default continuation determines how a sequence proceeds in the absence of other changes to its schedule.

## Changing the Continuation

The standing sequence would continue indefinitely if each default continuation were retained. However, `ai_stand()` can initiate a different behavior. The default continuation is merely a function reference stored in an entity field, and game logic operating on the entity can replace it.

### Scheduling a Different Function

Suppose `army_stand3()` has just executed its state declaration. Its selected frame is `$stand3`, and its default continuation is `army_stand4`. Its body then calls `ai_stand()`, which in turn calls `FindTarget()`.

When `FindTarget()` successfully acquires an enemy, it calls `FoundTarget()`, which calls `HuntTarget()`. The following excerpt from `HuntTarget()` in `ai.qc` shows how the schedule is changed:

```c
	self.think = self.th_run;
	self.ideal_yaw = vectoyaw(self.enemy.origin - self.origin);
	self.nextthink = time + 0.1;
```

The Grunt's spawn function registers `army_run1` as its running behavior callback. Consequently, the assignment to `think` replaces the default continuation with `army_run1`. The assignment to `nextthink` establishes its execution time. Neither assignment invokes `army_run1()` or changes the selected animation frame.

```mermaid
flowchart TD
    accTitle: Scheduled replacement of the standing continuation
    accDescr: The third standing function calls shared AI functions that replace army_stand4 with army_run1 as the scheduled function.
    A["army_stand3()"] --> B["ai_stand()"]
    B --> C["FindTarget()"]
    C -->|"Enemy acquired"| D["FoundTarget()"]
    D --> E["HuntTarget()"]
    E -.-> F["army_run1()"]
    A -.->|"Default, replaced"| G["army_stand4()"]
    classDef replaced fill:#f3f4f6,stroke:#9ca3af,color:#475569,stroke-dasharray:4 3
    class G replaced
```

*Figure: Successful enemy acquisition replaces the standing state's default continuation. Solid arrows represent immediate function calls; dashed arrows represent scheduled continuations. The gray branch is the replaced default, not an additional pending invocation. Unrelated operations are omitted.*

There is no queue of pending state functions. The new assignment overwrites the single function reference in `think`. Unless some other operation schedules `army_stand4` again, the engine will not invoke it as the continuation of this state.

We examine the enemy acquisition and hunting logic itself in *Finding an Enemy* and *Waking Up and Hunting*.

### Calling a State Function Immediately

A different way of changing behavior is to call another state function during the current execution. In `ai_stand()` in `ai.qc`, the following branch can execute when `FindTarget()` has not succeeded:

```c
	if (time > self.pausetime)
	{
		self.th_walk ();
		return;
	}
```

The Grunt's walking behavior callback, `th_walk`, references `army_walk1`. Its definition in `soldier.qc` is:

```c
void()	army_walk1	=[	$prowl_1,	army_walk2	] {
if (random() < 0.2)
	sound (self, CHAN_VOICE, "soldier/idle.wav", 1, ATTN_IDLE);
ai_walk(1);};
```

The call to `self.th_walk()` immediately executes this function, selecting `$prowl_1` and establishing `army_walk2` as the default continuation before invoking the walking logic. If the body does not change the schedule further, the next think executes `army_walk2()`, not `army_stand4()` or `army_walk1()`.

Two state functions have now executed as part of the same immediate call chain. The standing frame has been replaced by the first walking frame without waiting for another scheduled think. The standing frame selection may never have been presented to the player.

```mermaid
flowchart TD
    accTitle: Standing loop interrupted by an immediate walking call
    accDescr: The first three standing functions execute in sequence. The third calls ai_stand, which invokes army_walk1 immediately and replaces the default fourth standing function with army_walk2.
    A["army_stand1()"] -.-> B["army_stand2()"]
    B -.-> C["army_stand3()"]
    C --> D["ai_stand()"]
    D -->|"self.th_walk()"| E["army_walk1()"]
    E -.-> F["army_walk2()"]
    C -.->|"Default, replaced"| G["army_stand4()"]
    classDef replaced fill:#f3f4f6,stroke:#9ca3af,color:#475569,stroke-dasharray:4 3
    class G replaced
```

*Figure: A standing behavior sequence interrupted by an immediate call to a walking state function. Solid arrows are immediate calls and dashed arrows are scheduled continuations. The replaced standing continuation does not execute in this illustrative path; additional operations and possible interruptions are omitted.*

### Calling Versus Scheduling

Compare these two illustrative alternatives for beginning the walking behavior:

```c
self.think = army_walk1;
self.nextthink = time + 0.1;
```

```c
army_walk1();
```

The first schedules the initial walking state function. The second executes it immediately, selecting its animation frame and establishing its own continuation. Assuming the current time is 10.0 and nothing else changes the schedule, the outcomes differ:

| | Scheduling | Immediate call |
| --- | --- | --- |
| `army_walk1()` executes | 10.1 | 10.0 |
| First walking frame selected | 10.1 | 10.0 |
| Next scheduled function after current execution | `army_walk1` | `army_walk2` |
| Next think time | 10.1 | 10.1 |

The next think time can be identical even though the selected frame, executed game logic, and scheduled function differ. The comparison assumes the walking logic does not alter the global `time` during execution. An immediate call does not suspend the previous behavior sequence so that the engine can resume it later. Resuming it requires game logic to establish the appropriate continuation.

A game event can also replace a continuation after the original think function has returned. For example, shared damage processing can invoke a monster's pain callback, which may initiate a pain behavior sequence. The original scheduled function need not execute first.

## Changing the Scheduled Time

The default interval established by a state function is not mandatory. Game code can modify `nextthink` independently of `think`.

The following illustrative assignment postpones the next invocation relative to the normal state-function interval without changing the function to be executed:

```c
self.nextthink = time + 0.5;
```

Conversely, `SUB_CheckRefire()` in `subs.qc` contains the following assignment, where `thinkst` is a function supplied as an argument:

```c
	self.think = thinkst;
```

When the conditions for this assignment are met, the function replaces the scheduled function without changing `nextthink`. We examine refiring in *The Grunt: Shooting at the Player*.

Setting `nextthink` to zero prevents invocation through `SV_RunThink()` until a positive think time is established again. A function that neither establishes a new think time nor calls something that does will ordinarily stop scheduled thinking when it returns, because the engine cleared `nextthink` before invoking it.

The game code can therefore vary the intervals between think invocations, replace a continuation while preserving its timing, or stop scheduled thinking altogether. We examine the use of think-time offsets during monster initialization in *Creating and Starting a Monster*.

## State at Different Levels

The term *state* can refer to several different aspects of a monster. Quake does not represent all of them through a single universal state variable.

| Aspect | Representation | Meaning |
| --- | --- | --- |
| Animation frame | `frame` | Currently selected model pose. |
| Scheduled continuation | `think`, `nextthink` | Function scheduled for execution and its scheduled time. |
| High-level behavior | Conceptual grouping | Activity such as standing, walking, or attacking. |
| Attack mode | `attack_state` | Explicit value examined by applicable shared monster AI. |
| Other runtime state | `health`, `enemy`, `origin`, `pausetime`, and other fields | Properties and conditions that influence execution. |

A behavior callback such as `th_run` identifies a function that can initiate a behavior, not necessarily one that is currently active. Likewise, `think` identifies the scheduled function, not the function currently executing. Inside an immediate call chain, several state functions may execute before the next scheduled invocation.

Some aspects of behavior do have an explicit representation. For example, `defs.qc` contains the `attack_state` field and the associated constants:

```c
.float	attack_state;

float	AS_STRAIGHT		= 1;
float	AS_SLIDING		= 2;
float	AS_MELEE		= 3;
float	AS_MISSILE		= 4;
```

Shared running logic in `ai_run()` examines `attack_state` to determine whether to perform certain operations, including preparing to execute a selected attack or sliding sideways. These values do not enumerate all possible monster behaviors. A monster can be executing any of many state functions while retaining an attack mode. We examine the use of this field in *The Ogre: Choosing Between Attacks*.

The complete runtime state also includes ordinary entity fields such as the current enemy, position, health, and timing-related fields. These values influence the decisions made by state functions and the shared monster AI they invoke.

Behavior sequences and transitions can usefully be understood using a finite state machine model. The literal implementation, however, combines function references, scheduled execution, immediate calls, event handlers, and entity fields. The diagrams in this book distinguish default continuations from possible runtime state transitions rather than assuming a centralized state-dispatch function.

## Summary

Entities arrange deferred execution by assigning a function reference to `think` and an execution time to `nextthink`. The engine processes this schedule and invokes the function with the appropriate entity context. State functions combine this mechanism with animation by selecting a model frame and establishing a default continuation before executing their bodies.

A behavior sequence progresses through scheduled functions until game logic replaces a continuation, changes its timing, or invokes another state function immediately. This mechanism allows monsters to coordinate animation with movement, perception, combat, and responses to game events without maintaining a continuously executing behavior function.

Having established how the game code is organized, how monsters are represented, and how their functions execute, we are now ready to investigate the implementation of a complete monster. In the next part of the book, *Anatomy of a Monster*, we follow the Knight throughout its lifecycle, examining both its monster-specific code and the shared game logic that implements much of its behavior.
