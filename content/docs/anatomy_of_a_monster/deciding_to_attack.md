---
title: "Deciding to Attack"
weight: 150
---

# Deciding to Attack

A Knight pursuing an enemy does not necessarily continue running until it encounters an obstruction. Its running logic can interrupt pursuit and initiate one of two sword attacks.

Three operations are involved: selecting an attack, executing the selected behavior sequence, and attempting to inflict damage. In the Knight's implementation, selecting an attack immediately begins its execution, but neither selecting nor beginning an attack establishes that the enemy will receive damage. That depends on game logic executed during the attack sequence.

## From Pursuing to Attacking

After calculating the shared enemy globals (`enemy_vis`, `enemy_infront`, `enemy_range`, and `enemy_yaw`), `ai_run()` in `ai.qc` reaches the following call on the ordinary pursuit path:

```c
if (CheckAnyAttack ())
    return;                    // beginning an attack
```

A successful attack decision causes `ai_run()` to return rather than request its ordinary pursuit movement.

## Selecting an Attack-Selection Function

Different monsters use different attack-selection algorithms. The shared `CheckAnyAttack()` function in `ai.qc` first checks visibility and then selects the appropriate function:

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

The visibility guard examines `enemy_vis`, which was calculated by `ai_run()`. If the enemy is not visible, execution returns before any attack-selection function is called. The source uses a bare `return;` rather than `return FALSE;`.

As explained in [*Finding an Enemy*](finding_an_enemy.md), the original QCC compiler and virtual machine make this bare return yield zero. The result is equivalent to `FALSE`: no attack-selection function executes, and the caller can continue its movement logic.

If the enemy is visible, the monster's classname determines which attack-selection function is invoked. The six explicit cases provide alternative attack-selection algorithms that we will investigate when studying those monsters. The Knight's classname, `monster_knight`, does not match any of them, so it uses the generic `CheckAttack()` function in `fight.qc`.

```mermaid
flowchart TD
    A["ai_run()"] --> B["CheckAnyAttack()"]
    B --> C{"enemy_vis?"}
    C -->|No| N["Return FALSE (bare return)"]
    C -->|Yes| D{"Monster classname matches<br/>an explicit case?"}
    D -->|Yes| E["Call the corresponding selector:<br/>SoldierCheckAttack()<br/>OgreCheckAttack()<br/>ShamCheckAttack()<br/>DemonCheckAttack()<br/>DogCheckAttack()<br/>WizardCheckAttack()"]
    D -->|No| F["CheckAttack()"]
```

*Figure: Control flow through the visibility guard and classname dispatch in `CheckAnyAttack()`. The Knight follows the default path. Arrows represent control flow, not scheduled continuations.*

## The Generic Attack-Selection Function

`CheckAttack()` in `fight.qc` tests the attack path and gives melee attacks precedence over missile attacks. To examine the function in the order in which its decisions are made, we will present it in two consecutive listings. The first contains the attack path tests and melee branch; the second, under *The Generic Missile-Attack Branch*, continues from the `// missile attack` comment to the end of the function.

```c
float() CheckAttack =
{
    local vector spot1, spot2;
    local entity targ;
    local float  chance;

    targ = self.enemy;

// see if any entities are in the way of the shot
    spot1 = self.origin + self.view_ofs;
    spot2 = targ.origin + targ.view_ofs;

    traceline (spot1, spot2, FALSE, self);

    if (trace_ent != targ)
        return FALSE;        // don't have a clear shot

    if (trace_inopen && trace_inwater)
        return FALSE;            // sight line crossed contents

    if (enemy_range == RANGE_MELEE)
    {    // melee attack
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

The following diagram summarizes the first part of the function. The missile branch is expanded later in this chapter.

```mermaid
flowchart LR
    subgraph P["Attack Path Tests"]
        direction TB

        A["CheckAttack()"]
        B["traceline() with FALSE"]
        C{"trace_ent == targ?"}
        D{"Both trace_inopen<br/>and trace_inwater?"}
        N["Return FALSE"]
        X(("1"))

        A --> B
        B --> C
        C -->|No| N
        C -->|Yes| D
        D -->|Yes| N
        D -->|No| X
    end

    subgraph Q["Melee Attack Selection"]
        direction TB

        Z(("1"))
        E{"enemy_range == RANGE_MELEE?"}
        F{"th_melee registered?"}
        G{"monster_knight?"}
        H["Invoke self.th_melee()"]
        I["Invoke knight_attack()"]
        M["Proceed to missile branch"]
        Y["Return TRUE"]

        Z --> E
        E -->|No| M
        E -->|Yes| F
        F -->|No| M
        F -->|Yes| G
        G -->|No| H
        G -->|Yes| I
        H --> Y
        I --> Y
    end

    P ~~~ Q

    classDef default fill:#edf4f8,stroke:#285b77,color:#20313d,stroke-width:1.3px;
    classDef decision fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef terminal fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef connector fill:#ffffff,stroke:#285b77,color:#20313d,stroke-width:1.5px;

    style P fill:none,stroke:#a5b4bf
    style Q fill:none,stroke:#a5b4bf

    linkStyle default stroke:#4c606e,stroke-width:1.5px;
    linkStyle 15 stroke:transparent,fill:none;

    class C,D,E,F,G decision;
    class N,M,Y terminal;
    class X,Z connector;
```

*Figure: Control flow through the attack path tests and melee branch of `CheckAttack()`, read from the left column to the right column using the matching numbered connectors. The left column establishes whether the attack path is acceptable; the right column evaluates melee attack eligibility and selects the appropriate function. A successful melee decision invokes the function immediately and returns without entering the missile branch. Solid arrows represent control flow and immediate function calls.*

## Checking the Attack Path

The local entity reference `targ` identifies the current enemy. The vectors `spot1` and `spot2` are the viewing positions of the monster and its enemy, calculated by adding each entity's view offset to its origin.

The `traceline()` built-in performs a line trace between these positions. Its third argument, `FALSE`, selects a collision mode in which other solid entities can obstruct the trace. The fourth argument, `self`, excludes the monster performing the trace. The results are made available through the shared trace variables.

The condition `trace_ent != targ` requires the entity hit by the trace to be the enemy. A trace that hits a wall or an intervening solid entity, or that reaches its endpoint without hitting the enemy, fails this test. The next condition rejects a trace that passes through both open space and water.

Why perform another line trace when the enemy has already passed the visibility test in `ai_run()`?

### Visibility Versus an Unobstructed Attack Path

Recall the call to `traceline()` in `visible()` in `ai.qc`:

```c
traceline (spot1, spot2, TRUE, self);    // see through other monsters
```

Compare it with the call in `CheckAttack()`:

```c
traceline (spot1, spot2, FALSE, self);
```

The two calls use viewing positions as endpoints but differ in their third argument, named `nomonsters` in the declaration of the built-in function in `defs.qc`.

The engine implements the distinction. In `pr_cmds.c`, `PF_traceline()` passes its value to `SV_Move()`. The movement query types defined in `world.h` identify zero as `MOVE_NORMAL` and one as `MOVE_NOMONSTERS`.

In `world.c`, `SV_ClipToLinks()` contains the following condition when examining potentially obstructing solid entities:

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

![Two line traces between the Knight and its enemy, with another monster between them](/figures/visibility-and-attack-path.png)

*Figure: A conceptual top-down view of the visibility test and the attack path test. The intervening monster is ignored by the first trace but obstructs the second. The boxes represent solid entities schematically, and the dotted line represents the untraversed part of the requested trace.*

In this situation, the Knight may remain aware of the enemy and continue its pursuit without beginning an attack. For the generic attack selector, passing the visibility test is therefore not sufficient; the attack path test must also succeed.

Notice that the attack path test does not trace the sword itself. It tests a line between viewing positions at the time of the attack decision. It is not a test of whether the sword will reach the enemy later.

## Checking Melee Range

Once the attack path tests succeed, the melee branch requires `enemy_range == RANGE_MELEE` and a registered melee behavior callback in `self.th_melee`. As described in [*Finding an Enemy*](finding_an_enemy.md), this range category corresponds to a distance of less than 120 units between viewing positions.

This is an attack-selection range, not the monster's melee reach. The later damage attempts in `ai_melee()` and `ai_melee_side()` require a distance of no more than 60 units between entity origins. The entities may have moved between selection and the damage attempt, and satisfying the latter distance condition alone does not guarantee damage. We will examine those functions in [*Swinging a Sword*](swinging_a_sword.md).

The generic melee branch does not test `enemy_infront`, so an ordinary Knight need not already be facing its enemy to begin an attack.

### A Special Case for the Knight

Although `monster_knight()` registers `knight_atk1()` in `th_melee`, `CheckAttack()` explicitly invokes `knight_attack()` for the Knight instead of calling `self.th_melee()` as it does for other monsters using this branch. The callback must still be registered for the Knight to enter the melee branch, but the explicit call allows it to choose between its standing and running attacks.

## Choosing Between the Standing and Running Attacks

The complete `knight_attack()` function is also defined in `fight.qc`:

```c
void() knight_attack =
{
    local float len;

// decide if now is a good swing time
    len = vlen(self.enemy.origin+self.enemy.view_ofs - (self.origin+self.view_ofs));

    if (len<80)
        knight_atk1 ();
    else
        knight_runatk1 ();
};
```

The function calculates the same viewing-position distance used by `range()`. It must calculate the distance again because `enemy_range` contains only a range category, not the precise distance needed to distinguish between the two attacks.

![Range categories and an expanded view of the melee interval showing the standing and running attack thresholds](/figures/range-and-attack-selection.png)

*Figure: `range()` first classifies the distance between viewing positions. If the melee branch is reached, `knight_attack()` calculates that distance again and divides the melee interval into two parts. The far range category extends indefinitely to the right.*

For an ordinary Knight reaching `CheckAttack()` through `CheckAnyAttack()`, assuming the other attack-selection conditions are satisfied:

| Viewing-position distance | Ordinary Knight attack decision |
| --- | --- |
| Less than 80 units | Standing attack (`knight_atk1()`) |
| 80 to less than 120 units | Running attack (`knight_runatk1()`) |
| 120 units or more | No melee attack selected |

At exactly 80 units the running attack is selected. The upper bound of 120 units is imposed by the caller, `CheckAttack()`, through its `RANGE_MELEE` test, not by `knight_attack()` itself. If called independently at a greater distance, `knight_attack()` would still choose the running attack. There is no random choice between the two attacks.

`knight_attack()` immediately invokes the selected behavior entry point. Its first state function selects an animation frame, replaces the running sequence's default continuation, and executes its body. `CheckAttack()` returns `TRUE`, which `CheckAnyAttack()` passes back to `ai_run()`, causing it to return without its ordinary pursuit movement request. Any movement requested by the attack state function is part of executing the attack, not ordinary pursuit. The attack has begun, but damage is not assured.

## The Generic Missile-Attack Branch

If the attack path tests succeed but the melee branch does not begin an attack, execution proceeds to the missile branch. The term *missile attack* refers here to an attack associated with the `th_missile` behavior callback, not necessarily one that creates a projectile entity.

The following listing is the remainder of `CheckAttack()`:

```c
// missile attack
if (!self.th_missile)
    return FALSE;

if (time < self.attack_finished)
    return FALSE;

if (enemy_range == RANGE_FAR)
    return FALSE;

if (enemy_range == RANGE_MELEE)
{
    chance = 0.9;
    self.attack_finished = 0;
}
else if (enemy_range == RANGE_NEAR)
{
    if (self.th_melee)
        chance = 0.2;
    else
        chance = 0.4;
}
else if (enemy_range == RANGE_MID)
{
    if (self.th_melee)
        chance = 0.05;
    else
        chance = 0.1;
}
else
    chance = 0;

if (random () < chance)
{
    self.th_missile ();
    SUB_AttackFinished (2*random());
    return TRUE;
}

return FALSE;
```

Three guards require a registered missile behavior callback, an expired attack cooldown (`time >= self.attack_finished`), and a range category other than `RANGE_FAR`. After these guards pass, the function assigns a probability threshold to `chance` based on `enemy_range` and, for the near and mid categories, the presence of a melee behavior callback.

| Range category | Melee callback registered | No melee callback registered |
| --- | --- | --- |
| `RANGE_MELEE` | Melee branch takes precedence | 0.9 |
| `RANGE_NEAR` | 0.2 | 0.4 |
| `RANGE_MID` | 0.05 | 0.1 |
| `RANGE_FAR` | Rejected | Rejected |

The thresholds apply to each eligible evaluation of the generic selector, not to a fixed interval of game time. In the melee-range missile case, the code also resets `attack_finished` to zero after the initial cooldown check succeeds, whether or not the subsequent random test succeeds.

```mermaid
flowchart LR
    subgraph P["Missile Attack Eligibility"]
        direction TB

        A["Enter missile branch"]
        B{"th_missile registered?"}
        C{"time < attack_finished?"}
        D{"enemy_range == RANGE_FAR?"}
        N1["Return FALSE"]
        X(("1"))

        A --> B
        B -->|No| N1
        B -->|Yes| C
        C -->|Yes| N1
        C -->|No| D
        D -->|Yes| N1
        D -->|No| X
    end

    subgraph Q["Missile Attack Selection and Execution"]
        direction TB

        Z(("1"))
        E["Set chance from range category<br/>and melee callback as applicable<br/>Reset attack_finished in melee range"]
        F{"random() < chance?"}
        N2["Return FALSE"]
        G["Invoke self.th_missile()"]
        H["SUB_AttackFinished(2 * random())"]
        Y["Return TRUE"]

        Z --> E
        E --> F
        F -->|No| N2
        F -->|Yes| G
        G --> H
        H --> Y
    end

    P ~~~ Q

    classDef default fill:#edf4f8,stroke:#285b77,color:#20313d,stroke-width:1.3px;
    classDef decision fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef terminal fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef connector fill:#ffffff,stroke:#285b77,color:#20313d,stroke-width:1.5px;

    style P fill:none,stroke:#a5b4bf
    style Q fill:none,stroke:#a5b4bf

    linkStyle default stroke:#4c606e,stroke-width:1.5px;
    linkStyle 13 stroke:transparent,fill:none;

    class B,C,D,F decision;
    class N1,N2,Y terminal;
    class X,Z connector;
```

*Figure: Control flow through the missile branch of `CheckAttack()`, read from the left column to the right column using the matching numbered connectors. This continues the earlier diagram at the missile branch. The left column establishes missile attack eligibility; the right column determines the attack chance, evaluates the random test, and invokes the attack if selected. The missile callback is invoked before `SUB_AttackFinished()` is called. Both `Return FALSE` nodes represent the same outcome.*

If the random test succeeds, the missile behavior callback is invoked immediately, `SUB_AttackFinished()` is called with a randomly selected duration of up to two seconds, and the function returns `TRUE`. The helper's effects depend on difficulty, as discussed in [*Waking Up and Hunting*](waking_up_and_hunting.md). Specialized attack-selection functions need not use these guards or probabilities.

The Knight does not register a missile behavior callback. If it reaches this branch, the first guard returns `FALSE`, so the Knight never reaches the probability test.

### The Absence of a Melee Attack Cooldown

The generic melee branch returns `TRUE` before execution can reach the test of `attack_finished` in the missile branch. Consequently, the attack cooldown does not restrict the ordinary melee decision in `CheckAttack()`.

Recall that `HuntTarget()` calls `SUB_AttackFinished(1)` when a monster begins hunting. Despite the comment about waiting before the first attack, a Knight can begin its ordinary melee attack before the resulting cooldown expires (at difficulties where the helper assigns a cooldown). Subsequent attacks are paced in part by the execution of the attack sequence: under ordinary execution the Knight must return to its running behavior before `ai_run()` makes another such decision.

## Summary

`CheckAnyAttack()` checks visibility and dispatches to a monster-specific attack-selection function or to `CheckAttack()`. The generic selector tests the attack path and prioritizes eligible melee attacks over missile attacks. The missile branch checks the cooldown and uses range-dependent probabilities; the melee branch does neither.

The Knight selects its standing or running attack according to distance. The selected behavior begins immediately, replacing the running sequence's default continuation.

