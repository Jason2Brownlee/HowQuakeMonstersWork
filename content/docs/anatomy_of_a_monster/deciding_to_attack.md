---
title: "Deciding to Attack"
weight: 150
---

# Deciding to Attack

In the previous chapter, we examined how the Knight pursues its enemy. Each state function in its running sequence calls `ai_run()`, which examines the monster's circumstances and, if appropriate, requests movement toward its movement goal. But the purpose of pursuing an enemy is eventually to attack it.

For the Knight, deciding to attack involves two related decisions. The first is whether it should begin an attack at all. The second is whether it should begin its standing attack or its running attack. Neither decision establishes whether the sword will actually strike the enemy. That depends on the game logic executed later in the selected behavior sequence.

In this chapter, we follow the shared monster AI from the running sequence into the Knight's attack-selection logic. We will see how the game uses line traces, range categories, behavior callbacks, and a monster-specific decision to begin an attack sequence.

## From Pursuing to Attacking

Recall the following excerpt from `ai_run()` in `ai.qc`:

```c
	if (CheckAnyAttack ())
		return;					// beginning an attack
```

The call to `CheckAnyAttack()` occurs after `ai_run()` has examined its enemy and calculated several properties describing the relationship between the monster and its enemy.

| Global variable | Calculation | Meaning |
| --- | --- | --- |
| `enemy_vis` | `visible(self.enemy)` | Whether the enemy is visible. |
| `enemy_infront` | `infront(self.enemy)` | Whether the enemy is in front of the monster. |
| `enemy_range` | `range(self.enemy)` | The enemy's range category. |
| `enemy_yaw` | `vectoyaw(self.enemy.origin - self.origin)` | The horizontal direction toward the enemy. |

These are shared global variables rather than fields belonging to individual monsters. They provide information to the shared attack-selection functions during the current execution of the game code.

If `CheckAnyAttack()` returns true, `ai_run()` returns without reaching the ordinary pursuit movement request at the end of the function. As we will see, the Knight's attack sequence has already begun by this point. Returning from `ai_run()` does not necessarily mean the monster has performed no movement: the first state function of the attack sequence may have requested movement itself.

If no attack is begun, the ordinary Knight continues through the running logic. Its default continuation remains available to execute later, when another attack decision can be made, provided that no intervening operation changes it.

The question we will investigate is what must happen inside `CheckAnyAttack()` for the Knight to begin an attack.

## Selecting an Attack-Selection Function

The shared monster AI does not use exactly the same attack-selection logic for every monster. The `CheckAnyAttack()` function in `ai.qc` determines which function to call:

```c
float() CheckAnyAttack =
{
	if (!enemy_vis)
		return;
	if (self.classname == "monster_army")
		return SoldierCheckAttack ();
	if (self.classname == "monster_ogre")
		return OgreCheckAttack ();
	if (self.classname == "monster_shambler")
		return ShamCheckAttack ();
	if (self.classname == "monster_demon1")
		return DemonCheckAttack ();
	if (self.classname == "monster_dog")
		return DogCheckAttack ();
	if (self.classname == "monster_wizard")
		return WizardCheckAttack ();
	return CheckAttack ();
};
```

The first condition examines `enemy_vis`, which was calculated earlier by `ai_run()`. Its purpose is to prevent an attack from being selected when the enemy is not visible. Notice that the source uses a bare `return;` rather than an explicit `return FALSE;` in this branch.

> **🔴 EDITORIAL — SOURCE:** Verify the compiled behavior of the bare `return;` in this float-valued function using the original QuakeC compiler or a disassembly of the compiled function. The decision diagrams in this chapter represent the intended no-attack path for this condition.

If the enemy is visible, the function examines the monster's classname. For certain monsters it calls a monster-specific attack-selection function, such as `SoldierCheckAttack()` or `OgreCheckAttack()`. Otherwise, it calls the generic `CheckAttack()` function.

The Knight's classname is `monster_knight`. It does not match any of the explicit cases, so it uses `CheckAttack()`.

```mermaid
flowchart TD
    A["ai_run()"] --> B["CheckAnyAttack()"]
    B -->|"Visible enemy; Knight or other default case"| C["CheckAttack()"]
    B -->|"Visible enemy; monster_army"| D["SoldierCheckAttack()"]
    B -->|"Visible enemy; monster_ogre"| E["OgreCheckAttack()"]
    B -->|"Visible enemy; other explicit cases"| F["Other monster-specific functions"]
```

*Figure: Immediate function calls through `CheckAnyAttack()` when the enemy is visible. The Knight follows the generic `CheckAttack()` path. Four other explicit cases are grouped together for clarity.*

We will investigate the specialized attack-selection functions when we study other monsters. For now, the important point is that the Knight uses shared attack-selection logic rather than having its own top-level attack-selection function.

## Checking the Attack Path

The generic `CheckAttack()` function is implemented in `fight.qc`. Its first operation is to establish whether the monster has an unobstructed attack path to its enemy.

The following excerpt contains the local variable declarations and the initial tests. The rest of the function is omitted, as indicated by the added comment:

```c
float() CheckAttack =
{
	local vector	spot1, spot2;
	local entity	targ;
	local float		chance;

	targ = self.enemy;

// see if any entities are in the way of the shot
	spot1 = self.origin + self.view_ofs;
	spot2 = targ.origin + targ.view_ofs;

	traceline (spot1, spot2, FALSE, self);

	if (trace_ent != targ)
		return FALSE;		// don't have a clear shot

	if (trace_inopen && trace_inwater)
		return FALSE;			// sight line crossed contents

	// ... (remainder of function omitted)
};
```

The local entity reference `targ` identifies the current enemy. The vectors `spot1` and `spot2` represent the viewing positions of the monster and the enemy respectively. As established in *Finding an Enemy*, a viewing position is calculated by adding an entity's view offset to its origin. The local variable `chance` is used later in the missile-attack branch.

The call to `traceline()` performs a line trace between the two viewing positions. The fourth argument identifies the monster itself, which is excluded from the trace. The results are made available through the shared trace variables.

The first condition requires `trace_ent` to identify the enemy. If the trace instead hits a wall or another solid entity, the function returns false. The next condition rejects a trace that passes through both open space and water, just as `visible()` does.

Why is another line trace necessary? The enemy has already passed the visibility test in `ai_run()`.

### Visibility Versus an Unobstructed Attack Path

Recall the call to `traceline()` in `visible()` in `ai.qc`:

```c
	traceline (spot1, spot2, TRUE, self);	// see through other monsters
```

Compare it with the call in `CheckAttack()`:

```c
	traceline (spot1, spot2, FALSE, self);
```

The two calls use the same kinds of endpoints but differ in their third argument, named `nomonsters` in the declaration of the built-in function in `defs.qc`.

The meaning of this argument can be verified in the engine. In `WinQuake/pr_cmds.c`, `PF_traceline()` passes its value to `SV_Move()`. The movement query types defined in `WinQuake/world.h` identify zero as `MOVE_NORMAL` and one as `MOVE_NOMONSTERS`.

In `WinQuake/world.c`, `SV_ClipToLinks()` contains the following condition when examining potentially obstructing solid entities:

```c
		if (clip->type == MOVE_NOMONSTERS && touch->v.solid != SOLID_BSP)
			continue;
```

With `nomonsters` set to true, non-BSP solid entities are skipped. With it set to false, they can participate in the collision query, subject to the other collision rules. Both forms can be obstructed by world geometry and solid BSP entities.

| Property | `visible()` | `CheckAttack()` |
| --- | --- | --- |
| Third argument | `TRUE` | `FALSE` |
| Ordinary solid monsters and players considered as obstructions | No | Yes, subject to collision rules |
| Principal trace result examined | `trace_fraction` | `trace_ent` |
| Required result | The trace reaches its endpoint | The trace hits the enemy |
| Both `trace_inopen` and `trace_inwater` true | Rejected | Rejected |

Consider a Knight with another monster standing between it and its enemy. The visibility trace can pass through the intervening monster and reach the enemy's viewing position. The attack path trace, however, can hit the intervening monster before reaching the enemy.

![Two line traces between the Knight and its enemy, with another monster between them](deciding-to-attack-figures/visibility-and-attack-path.png)

*Figure: A conceptual top-down view of the visibility test and the attack path test. The intervening monster is ignored by the first trace but obstructs the second. The boxes represent solid entities schematically, and the dotted line represents the untraversed part of the requested trace.*

In this situation, the Knight may remain aware of the enemy and continue its pursuit without beginning an attack. An unobstructed attack path is therefore a stronger requirement than line-of-sight visibility for this attack-selection function.

Notice that the attack path test does not trace the sword itself. It tests a line between viewing positions at the time of the attack decision. It is not a test of whether the sword will reach the enemy later.

> **🔴 EDITORIAL — EXPERIMENT:** Reproduce the intervening-monster example in a controlled map. Record `trace_fraction` immediately after the visibility trace and `trace_ent` immediately after the attack path trace, before another trace overwrites the shared results. Record whether the Knight begins an attack.

## Checking Melee Range

If the attack path tests succeed, `CheckAttack()` examines the enemy's range category and the monster's registered behavior callbacks:

```c
	if (enemy_range == RANGE_MELEE)
	{	// melee attack
		if (self.th_melee)
		{
			if (self.classname == "monster_knight")
				knight_attack ();
			else
				self.th_melee ();
			return TRUE;
		}
	}
```

The range category is already available in the shared global variable `enemy_range`. Recall that `range()` in `ai.qc` calculates the distance between the two viewing positions and classifies that distance as follows:

| Range category | Distance in game units |
| --- | --- |
| `RANGE_MELEE` | 0 ≤ d < 120 |
| `RANGE_NEAR` | 120 ≤ d < 500 |
| `RANGE_MID` | 500 ≤ d < 1000 |
| `RANGE_FAR` | d ≥ 1000 |

The melee branch requires the enemy to be in `RANGE_MELEE`. It also requires the monster to have a registered melee behavior callback in its `th_melee` field.

Recall the following assignment from `monster_knight()` in `knight.qc`:

```c
	self.th_melee = knight_atk1;
```

The Knight satisfies the second condition because it has registered `knight_atk1()` as its melee behavior callback.

For this attack-selection path, an enemy less than 120 units away, measured between viewing positions, is considered close enough for a melee attack to begin if the other conditions have been satisfied. This is not the distance at which damage is necessarily possible. The Knight can begin an attack while it still needs to move closer to its enemy.

## A Special Case for the Knight

The melee branch in `CheckAttack()` normally invokes the registered melee behavior callback using `self.th_melee()`. This is the familiar arrangement in which shared monster AI initiates a behavior without needing to know the particular state function that implements it.

For the Knight, however, the function makes an explicit exception. When `self.classname` is `monster_knight`, it calls `knight_attack()` instead of invoking `self.th_melee()`.

Recall that the Knight has two melee attack sequences:

| Behavior sequence | First state function |
| --- | --- |
| Standing attack | `knight_atk1()` |
| Running attack | `knight_runatk1()` |

Invoking the registered melee behavior callback directly would always begin the standing attack. Calling `knight_attack()` allows the game to choose between the two behavior sequences.

```mermaid
flowchart TD
    subgraph G["Ordinary generic melee branch"]
        direction TB
        A["CheckAttack()"] --> B["Invoke self.th_melee()"]
        B --> C["Registered behavior entry point"]
    end
    subgraph K["Knight-specific melee branch"]
        direction TB
        D["CheckAttack()"] --> E["knight_attack()"]
        E --> F["knight_atk1()"]
        E --> H["knight_runatk1()"]
    end
    G ~~~ K
```

*Figure: Two ways the generic attack selector begins a melee attack. The solid arrows represent immediate function invocation, with the callback invocation shown explicitly. The Knight bypasses the ordinary callback invocation and selects one of two behavior entry points.*

An interesting detail is that `th_melee` still serves as a condition for entering the branch. The field must contain a function reference even though that reference is not used to invoke the Knight's attack on this path.

Another interesting detail is that `knight_attack()` is defined in the shared `fight.qc` file rather than in `knight.qc`. Monster-specific code is not necessarily confined to a monster's own source file.

Why does the generic attack selector need to know about the Knight at all? The functional purpose of the exception is clear, but the callback mechanism could accommodate the decision as well. For example, one possible alternative would be to register `knight_attack()` itself as the melee behavior callback:

```c
// Hypothetical alternative, not original source code.
self.th_melee = knight_attack;
```

The shared selector could then invoke the callback normally, and the callback would choose which attack sequence to begin. This illustrates an alternative arrangement for the same decision on the path under study, not a verified equivalent replacement for every possible use of the callback elsewhere in the game.

The original implementation combines reusable behavior callbacks with explicit monster-specific conditions. It does not require all monsters to conform to a single uniform mechanism for initiating a behavior.

> **🔴 EDITORIAL — HISTORY:** The functional purpose of the Knight-specific branch is evident in the code, but the developers' reason for arranging it this way is not established. Investigate historical sources if discussing the origin of the exception.

## Choosing Between the Standing and Running Attacks

The entire implementation of `knight_attack()` in `fight.qc` is quite short:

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

The function calculates the distance between the viewing positions of the Knight and its enemy. The vector expression can be understood as three operations: calculate the enemy's viewing position, subtract the Knight's viewing position, and calculate the length of the resulting displacement vector using `vlen()`.

![Side view showing the origins, view offsets and displacement between viewing positions](deciding-to-attack-figures/viewing-position-distance.png)

*Figure: The distance calculated in `knight_attack()` is the length of the displacement between the two viewing positions, not necessarily the distance between the entity origins. The side-view schematic shows a height difference and different view offsets; the actual calculation uses all three spatial components.*

This is the same distance measurement used by `range()`, although the subtraction is performed in the opposite direction. Reversing a displacement vector changes its direction but not its length.

Why calculate the distance again? The earlier call to `range()` returns a range category rather than the distance itself. `RANGE_MELEE` cannot distinguish between an enemy 50 units away and one 100 units away. The Knight needs to distinguish these cases to select its attack sequence.

If the newly calculated distance is less than 80 units, `knight_attack()` immediately invokes `knight_atk1()`. Otherwise, it invokes `knight_runatk1()`.

![Range categories and an expanded view of the melee interval showing the standing and running attack thresholds](deciding-to-attack-figures/range-and-attack-selection.png)

*Figure: `range()` first classifies the distance between viewing positions. If the melee branch is reached, `knight_attack()` calculates that distance again and divides the melee interval into two parts. The far range category extends indefinitely to the right.*

For an ordinary Knight reaching this decision, assuming the other attack-selection conditions are satisfied, the two distance tests produce the following results:

| Distance between viewing positions | Result |
| --- | --- |
| 0 ≤ d < 80 | Begin the standing attack. |
| 80 ≤ d < 120 | Begin the running attack. |
| d ≥ 120 | Do not begin a melee attack. |

The inequalities matter. At exactly 80 units the running attack is selected. At exactly 120 units the enemy is no longer in `RANGE_MELEE` and the ordinary attack-selection path does not call `knight_attack()` at all.

The latter restriction is imposed by the caller, not by `knight_attack()` itself. If invoked independently with a distance of 120 units or greater, the function would still choose the running attack.

There is no random choice between the two attack sequences. Neither the Knight's velocity nor the enemy's velocity is considered. The function does not predict where the enemy will be when the sword is swung. It uses the distance at the moment of the decision.

The running attack can be understood as a way to begin an attack while there is still some distance to close. We will examine how this is accomplished when we study the attack sequences in the next chapter.

## Beginning the Attack Sequence

Selecting an attack and beginning it are closely coupled in the Knight's implementation. `knight_attack()` does not return a function reference for its caller to invoke later. It invokes the selected state function itself.

Consider the second state function in the Knight's running sequence, from `knight.qc`:

```c
void()	knight_run2	=[	$runb2,		knight_run3	] {ai_run(20);};
```

Suppose the Knight's enemy is visible, the attack path is unobstructed, and the distance between their viewing positions is 100 units. Assume the Knight is following the ordinary pursuit path in `ai_run()`.

The execution of `knight_run2()` selects the `$runb2` animation frame and establishes `knight_run3()` as the default continuation. Its function body then calls `ai_run(20)`, which calls `CheckAnyAttack()` and ultimately `knight_attack()`. Because the distance is 100 units, `knight_attack()` invokes `knight_runatk1()` immediately.

The declaration of that state function is shown below. Its body is omitted here because it belongs to our investigation of the running attack in the next chapter.

```c
void()	knight_runatk1	=[	$runattack1,		knight_runatk2	]
{
    // ... (function body omitted)
};
```

Executing this state function selects `$runattack1`, establishes `knight_runatk2()` as the new scheduled continuation, and executes the function body.

```mermaid
flowchart TD
    A["knight_run2()"] --> B["ai_run(20)"]
    B --> C["CheckAnyAttack()"]
    C --> D["CheckAttack()"]
    D --> E["knight_attack()"]
    E --> F["knight_runatk1()"]
    A -.->|"Replaced"| G["knight_run3()"]
    F -.->|"New continuation"| H["knight_runatk2()"]
```

*Figure: Immediate function calls (solid arrows) and default scheduled continuations (dashed arrows) for an illustrative transition from running to the running attack. Executing `knight_runatk1()` replaces the continuation previously established by `knight_run2()`.*

At the beginning and end of this execution, the relevant entity fields are as follows. This is an illustrative source-derived trace, assuming no intervening game event changes the entity's state. The frame names below denote the numeric values assigned through the corresponding `$frame` declarations.

| Point in execution | `self.frame` | `self.think` |
| --- | --- | --- |
| After the state declaration in `knight_run2()` executes | `$runb2` | `knight_run3` |
| During attack selection | `$runb2` | `knight_run3` |
| After the state declaration in `knight_runatk1()` executes | `$runattack1` | `knight_runatk2` |
| After returning from `ai_run()` | `$runattack1` | `knight_runatk2` |

Both state functions also establish a `nextthink` value using the state-function scheduling mechanism. The attack state function's declaration executes during the same sequence of immediate function calls, not at a later scheduled think time.

When the first attack state function returns, `knight_attack()` returns to `CheckAttack()`. The latter returns `TRUE`, and `CheckAnyAttack()` passes this result back to `ai_run()`. As we saw at the start of the chapter, a true result causes `ai_run()` to return without requesting its ordinary pursuit movement.

The Knight has now changed from the running behavior to the running attack behavior. The registered `th_run` and `th_melee` callbacks have not changed; it is the currently scheduled function and associated runtime state that have changed.

## The Generic Missile-Attack Branch

If `CheckAttack()` does not begin a melee attack, it proceeds to its missile-attack branch. The term *missile attack* here refers to an attack associated with the `th_missile` behavior callback, not necessarily an attack that creates a projectile entity.

The initial conditions in this branch are as follows:

```c
// missile attack
	if (!self.th_missile)
		return FALSE;

	if (time < self.attack_finished)
		return FALSE;

	if (enemy_range == RANGE_FAR)
		return FALSE;
```

The generic selector requires a registered missile behavior callback, checks whether the attack cooldown has expired, and rejects enemies in the far range category. It then uses the range category and the presence of a melee behavior callback to establish a probability threshold.

| Range category | Melee callback registered | No melee callback registered |
| --- | --- | --- |
| `RANGE_MELEE` | Melee branch takes precedence | 0.9 |
| `RANGE_NEAR` | 0.2 | 0.4 |
| `RANGE_MID` | 0.05 | 0.1 |
| `RANGE_FAR` | Rejected | Rejected |

These thresholds describe the generic `CheckAttack()` function only, conditional on passing the earlier checks. Specialized attack-selection functions may use different rules. The melee-range missile case additionally resets `attack_finished` to zero after the initial cooldown check succeeds.

The branch concludes with the following code:

```c
	if (random () < chance)
	{
		self.th_missile ();
		SUB_AttackFinished (2*random());
		return TRUE;
	}

	return FALSE;
```

If the random test succeeds, the function invokes the registered missile behavior callback, calls `SUB_AttackFinished()` to process the next attack cooldown, and returns true. The details of missile attacks and their timing will be investigated in later chapters.

The Knight does not register a `th_missile` behavior callback in `monster_knight()`. If its ordinary melee attack cannot begin and execution reaches the missile branch, the first condition returns false. It never reaches the missile probability test.

### The Absence of a Melee Attack Cooldown

There is another important consequence of the ordering of the two branches. The melee branch can return true before the check of `attack_finished` is reached.

Recall the following call in `HuntTarget()` in `ai.qc`:

```c
	SUB_AttackFinished (1);	// wait a while before first attack
```

The implementation of `SUB_AttackFinished()` in `subs.qc` resets a refire counter and, when `skill != 3`, assigns `time + normal` to `attack_finished`. At Nightmare difficulty (`skill == 3`), it does not make that assignment.

Despite the comment in `HuntTarget()`, the generic melee branch does not consult this timestamp. Consequently, the call does not impose a one-second attack cooldown on the Knight's ordinary melee attack decision. The Knight can begin a melee attack before that timestamp is reached.

This does not mean that the Knight starts a new attack on every running frame throughout its attack. Once an attack sequence has begun, the default continuation no longer belongs to the running sequence. Under ordinary execution, the monster returns to its running behavior after progressing through the attack sequence, at which point `ai_run()` can make another attack decision.

The timing of the attack sequence itself therefore plays an important role in determining how often the Knight attacks.

> **🔴 EDITORIAL — EXPERIMENT:** At a difficulty other than Nightmare, arrange for an initially idle Knight to acquire an enemy within melee range. Record the time of `HuntTarget()`, the assigned `attack_finished` value, and the time the first attack state function executes. Verify that attack selection can succeed before the cooldown expires.

## The Complete Attack Decision

We can now bring the individual decisions together. The following decision tree represents an ordinary Knight reaching `CheckAnyAttack()` from `ai_run()`, with its normal registered callbacks. It omits the paths taken by other monsters and the pending attack handling that precedes the call in `ai_run()`.

```mermaid
flowchart TD
    A["CheckAnyAttack()"] --> B{"enemy_vis?"}
    B -->|No| N["No attack selected"]
    B -->|Yes| C["CheckAttack()"]
    C --> D["traceline() with FALSE"]
    D --> E{"trace_ent == targ?"}
    E -->|No| N
    E -->|Yes| F{"Both trace_inopen<br/>and trace_inwater?"}
    F -->|Yes| N
    F -->|No| G{"enemy_range == RANGE_MELEE?"}
    G -->|No| M["No missile callback"]
    G -->|Yes| H{"th_melee registered?"}
    H -->|No| M
    M --> N
    H -->|Yes| I["knight_attack()"]
    I --> J["Calculate distance between<br/>viewing positions again"]
    J --> K{"Distance less than 80 units?"}
    K -->|Yes| L["knight_atk1()"]
    K -->|No| O["knight_runatk1()"]
    L --> P["Attack sequence begun"]
    O --> P
    N --> Q["Continue ordinary pursuit"]
```

*Figure: Decision tree for the ordinary Knight's attack-selection path. Arrows represent decision control flow rather than scheduled continuations or exclusively immediate function calls. The range category is tested in `CheckAttack()`, while a separate distance calculation in `knight_attack()` determines which attack sequence begins.*

The decisions can also be understood through a few illustrative examples. Assume that the Knight has an established living enemy, has reached `CheckAnyAttack()` through the ordinary pursuit path, and that all unmentioned attack-selection conditions are satisfied. Distances are measured between viewing positions.

| Situation | Attack decision |
| --- | --- |
| Enemy 150 units away | Continue pursuit. |
| Enemy 100 units away | Begin running attack. |
| Enemy exactly 80 units away | Begin running attack. |
| Enemy 79 units away | Begin standing attack. |
| Enemy 50 units away, visible but with an intervening solid monster blocking the attack path | Continue pursuit. |
| Enemy 50 units away, hidden by a wall | Intended no-attack path; continue pursuit. |
| Enemy 50 units away, behind the Knight but visible with an unobstructed attack path | Begin standing attack. |
| Enemy 50 units away, before `attack_finished` | Begin standing attack. |

The last two examples are particularly revealing. Although `ai_run()` calculates `enemy_infront`, the Knight's ordinary melee attack-selection path does not examine it. The monster need not already be facing its enemy to begin an attack. Similarly, an unexpired attack cooldown does not prevent the melee branch from succeeding.

Beginning an attack is distinct from facing the enemy during the attack and from reaching it with the sword.

> **🔴 EDITORIAL — EXPERIMENT:** Verify the rear-facing example with an already alerted Knight. Record its current yaw, `enemy_infront`, `enemy_range`, and the selected attack state function. Observe whether turning occurs during the entry function rather than as a prerequisite to selection.

The distinction between deciding to attack and attempting damage is also reflected in the distances used by the code. The first two thresholds examined in this chapter use viewing positions. The later damage checks in `ai_melee()` and `ai_melee_side()` use the distance between entity origins.

| Distance condition | Purpose | Measurement |
| --- | --- | --- |
| d < 120 | Melee range category used for attack selection | Viewing positions |
| d < 80 | Choose the standing rather than running attack | Viewing positions |
| d ≤ 60 | Distance condition in the melee damage logic | Entity origins |

The 60-unit condition is evaluated during the attack sequence, potentially after the entities have moved. It is not a third subdivision of the earlier range category, and satisfying it alone does not guarantee damage. We will investigate these damage checks in the next chapter.

## Summary

The Knight's ordinary attack decision is made during the execution of `ai_run()`. The shared `CheckAnyAttack()` function checks visibility and delegates to the generic `CheckAttack()` function, which tests the attack path, the enemy's range category, and the presence of a registered melee behavior callback.

A monster-specific exception in `CheckAttack()` invokes `knight_attack()` instead of invoking the registered melee behavior callback. This function calculates the distance between viewing positions again, choosing the standing attack below 80 units and the running attack otherwise. Neither the missile probability test nor the attack cooldown governs this melee decision.

The selected state function executes immediately, replacing the default continuation of the running sequence. The Knight has now begun an attack, but it has not necessarily reached its enemy or inflicted damage.

In the next chapter, we will examine how the two attack sequences move the Knight, swing its sword, attempt to inflict damage, and return to running.
