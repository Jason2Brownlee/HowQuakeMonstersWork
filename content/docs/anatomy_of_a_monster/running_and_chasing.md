---
title: "Running and Chasing"
weight: 130
---

# Running and Chasing

A Knight pursuing an enemy must decide whether to continue hunting, initiate an attack, or attempt movement through the physical game world. It may need to turn toward its enemy, negotiate changes in floor height, or find an alternative direction when obstructed.

We will examine the Knight's running behavior sequence, the shared function `ai_run()`, and the engine operations underlying goal-directed movement through `movetogoal()`.

## From Hunting to Running

In `ai.qc`, `HuntTarget()` prepares a monster to hunt by assigning its enemy as its movement goal, calculating a desired yaw toward the enemy and scheduling its registered running behavior callback. For the Knight, this callback is `knight_run1()`. When the scheduled function executes, the running behavior sequence begins, repeatedly invoking the shared monster AI function `ai_run()` to make pursuit and attack decisions. Hunting is the high-level behavior; the running behavior sequence is the principal means by which the Knight performs it.

## The Running Behavior Sequence

### Running State Functions

The Knight's running behavior sequence consists of eight state functions in `knight.qc`:

```c
void()    knight_run1    =[    $runb1,        knight_run2    ] {
if (random() < 0.2)
    sound (self, CHAN_VOICE, "knight/idle.wav", 1,  ATTN_IDLE);
ai_run(16);};
void()    knight_run2    =[    $runb2,        knight_run3    ] {ai_run(20);};
void()    knight_run3    =[    $runb3,        knight_run4    ] {ai_run(13);};
void()    knight_run4    =[    $runb4,        knight_run5    ] {ai_run(7);};
void()    knight_run5    =[    $runb5,        knight_run6    ] {ai_run(16);};
void()    knight_run6    =[    $runb6,        knight_run7    ] {ai_run(20);};
void()    knight_run7    =[    $runb7,        knight_run8    ] {ai_run(14);};
void()    knight_run8    =[    $runb8,        knight_run1    ] {ai_run(6);};
```

Each state function selects one of the eight running animation frames, establishes a default continuation and invokes `ai_run()` with a requested movement distance. The final state function establishes `knight_run1()` as its default continuation, forming a loop.

The first state function additionally has an approximately 20 percent chance of requesting playback of `knight/idle.wav`. This is the same sound resource used in the walking behavior sequence. It is distinct from the sight sound played when an enemy is acquired.

```mermaid
flowchart TD
    accTitle: Default continuations of the Knight's running sequence
    accDescr: Eight running state functions select frames runb1 through runb8. Each schedules the next function by default, and the eighth schedules the first. Interruptions are omitted.
    R1["knight_run1()<br/>$runb1"]
    R2["knight_run2()<br/>$runb2"]
    R3["knight_run3()<br/>$runb3"]
    R4["knight_run4()<br/>$runb4"]
    R5["knight_run5()<br/>$runb5"]
    R6["knight_run6()<br/>$runb6"]
    R7["knight_run7()<br/>$runb7"]
    R8["knight_run8()<br/>$runb8"]

    R1 -.-> R2
    R2 -.-> R3
    R3 -.-> R4
    R4 -.-> R5
    R5 -.-> R6
    R6 -.-> R7
    R7 -.-> R8
    R8 -.-> R1

    classDef default fill:#edf4f8,stroke:#285b77,color:#20313d,stroke-width:1.3px;
    linkStyle default stroke:#4c606e,stroke-width:1.5px;
```

*Figure: The Knight's running behavior sequence. Each node identifies a state function and its associated animation frame. Dashed arrows represent default continuations. Each state function immediately invokes `ai_run()`. Possible interruptions are omitted.*

Each running state function invokes `ai_run()`, giving the Knight approximately ten opportunities per second to reconsider its actions at the default 0.1-second scheduling interval.

### Requested Movement Distances

The eight requested movement distances sum to 112 game-world units over a nominal 0.8-second cycle, giving a nominal movement rate of 140 units per second (approximately 4.6 times the walking rate). This is not a measured movement speed: turning, obstacles and behavior changes can reduce actual displacement, and changes in elevation can alter its magnitude.

![The eight animation frames of the Knight's running animation sequence, $runb1 through $runb8](/figures/knight/runb_sheet.png)

*Figure: The eight animation frames of the Knight's running animation sequence, `$runb1` through `$runb8`.*

![Animation of the Knight's running animation sequence](/figures/knight/runb.gif)

*Figure: Animated preview of the Knight's repeating running animation sequence.*

## The Shared Running Function

The shared monster AI function `ai_run()` is defined in `ai.qc`. Its name might suggest that it simply moves a running monster, but it is responsible for much more. Here is the complete function:

```c
void(float dist) ai_run =
{
    local    vector    delta;
    local    float    axis;
    local    float    direct, ang_rint, ang_floor, ang_ceil;

    movedist = dist;
// see if the enemy is dead
    if (self.enemy.health <= 0)
    {
        self.enemy = world;
    // FIXME: look all around for other targets
        if (self.oldenemy.health > 0)
        {
            self.enemy = self.oldenemy;
            HuntTarget ();
        }
        else
        {
            if (self.movetarget)
                self.th_walk ();
            else
                self.th_stand ();
            return;
        }
    }

    self.show_hostile = time + 1;        // wake up other monsters

// check knowledge of enemy
    enemy_vis = visible(self.enemy);
    if (enemy_vis)
        self.search_time = time + 5;

// look for other coop players
    if (coop && self.search_time < time)
    {
        if (FindTarget ())
            return;
    }

    enemy_infront = infront(self.enemy);
    enemy_range = range(self.enemy);
    enemy_yaw = vectoyaw(self.enemy.origin - self.origin);

    if (self.attack_state == AS_MISSILE)
    {
//dprint ("ai_run_missile\n");
        ai_run_missile ();
        return;
    }
    if (self.attack_state == AS_MELEE)
    {
//dprint ("ai_run_melee\n");
        ai_run_melee ();
        return;
    }

    if (CheckAnyAttack ())
        return;                    // beginning an attack

    if (self.attack_state == AS_SLIDING)
    {
        ai_run_slide ();
        return;
    }

// head straight in
    movetogoal (dist);        // done in C code...
};
```

The function begins by copying its argument `dist` into the shared global variable `movedist`. This makes the requested movement distance available to other functions, such as `ai_run_slide()`, without passing it as an argument. The Knight's ordinary pursuit movement instead passes the original parameter `dist` directly to `movetogoal()`.

Most of the function is concerned with deciding whether that movement request should be made at all. It checks the enemy, updates information about the enemy, and processes attack-related decisions before reaching the final call.

The following three diagrams follow the successive stages of `ai_run()`. A return ends the current invocation; proceeding to the next stage does not schedule another function.

```mermaid
flowchart TD
    accTitle: ai_run stage 1: checking the enemy
    accDescr: A dead enemy is cleared. A living oldenemy is restored and HuntTarget is called before continuing. Otherwise walking or standing is invoked immediately and ai_run returns. A living current enemy proceeds directly to stage 2.
    A["ai_run(dist)<br/>movedist = dist"] --> B{"self.enemy.health <= 0?"}
    B -->|Yes| C["self.enemy = world"]
    C --> D{"self.oldenemy.health > 0?"}
    D -->|Yes| E["self.enemy = self.oldenemy"]
    E --> T["HuntTarget()"]
    D -->|No| F{"self.movetarget<br/>is nonzero?"}
    F -->|Yes| G["self.th_walk()"]
    F -->|No| H["self.th_stand()"]
    G --> R["Return"]
    H --> R
    B -->|No| I["Continue to stage 2"]
    T -->|After return| I

    classDef default fill:#edf4f8,stroke:#285b77,color:#20313d,stroke-width:1.3px;
    classDef decision fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    class B,D,F decision;
    classDef terminal fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    class R,I terminal;
    linkStyle default stroke:#4c606e,stroke-width:1.5px;
```

*Figure: Stage 1 of `ai_run()`: checking, restoring or abandoning the current enemy. Solid arrows represent control flow and immediate calls. Restoring a previous enemy through `HuntTarget()` does not end the current invocation.*

```mermaid
flowchart TD
    accTitle: ai_run stage 2: updating enemy information
    accDescr: Refresh the hostility deadline and evaluate visibility. A visible enemy refreshes the search deadline. Only cooperative play with an expired deadline calls FindTarget. Successful acquisition returns; otherwise the remaining shared enemy globals are calculated and execution continues to stage 3.
    A["Stage 2<br/>self.show_hostile = time + 1"] --> V["enemy_vis = visible(self.enemy)"]
    V --> B{"enemy_vis?"}
    B -->|Yes| C["self.search_time = time + 5"]
    B -->|No| D{"coop and<br/>self.search_time &lt; time?"}
    C --> D
    D -->|Yes| E["FindTarget()"]
    E --> Q{"Target found?"}
    Q -->|Yes| F["Return"]
    D -->|No| G["Calculate enemy_infront,<br/>enemy_range and enemy_yaw"]
    Q -->|No| G
    G --> H["Continue to stage 3"]

    classDef default fill:#edf4f8,stroke:#285b77,color:#20313d,stroke-width:1.3px;
    classDef decision fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    class B,D,Q decision;
    classDef terminal fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    class F,H terminal;
    classDef shared fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    class V,G shared;
    linkStyle default stroke:#4c606e,stroke-width:1.5px;
```

*Figure: Stage 2 of `ai_run()`: updating information about the enemy and, in cooperative play, possibly acquiring another enemy. Gray operation rectangles identify writes to shared enemy-information globals. Solid arrows represent control flow and immediate calls.*

```mermaid
flowchart TD
    accTitle: ai_run stage 3: attack or movement decisions
    accDescr: Pending missile and melee attacks take precedence over CheckAnyAttack. If no attack is selected, sliding is checked before the ordinary movement request. Gray helper nodes identify branches not ordinarily used by the Knight. The final movement call is an engine built-in.
    A["Stage 3"] --> B{"attack_state<br/>is AS_MISSILE?"}
    B -->|Yes| C["ai_run_missile()"]
    B -->|No| D{"attack_state<br/>is AS_MELEE?"}
    D -->|Yes| E["ai_run_melee()"]
    D -->|No| F["CheckAnyAttack()"]
    F --> Q{"Attack selected?"}
    Q -->|No| H{"attack_state<br/>is AS_SLIDING?"}
    H -->|Yes| I["ai_run_slide()"]
    H -->|No| J["movetogoal(dist)"]
    C --> R["Return"]
    E --> R
    Q -->|Yes| R
    I --> R
    J --> Z["End of function"]

    classDef default fill:#edf4f8,stroke:#285b77,color:#20313d,stroke-width:1.3px;
    classDef decision fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    class B,D,Q,H decision;
    classDef terminal fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    class A,R,Z terminal;
    classDef other fill:#f3f5f6,stroke:#8799a5,color:#4c606e,stroke-width:1.3px;
    class C,E,I other;
    classDef engine fill:#eaf4f0,stroke:#28665e,color:#20313d,stroke-width:1.3px;
    class J engine;
    linkStyle default stroke:#4c606e,stroke-width:1.5px;
```

*Figure: Stage 3 of `ai_run()`: selecting an attack or continuing movement. Solid arrows represent control flow and immediate calls. Muted gray helper nodes identify branches not ordinarily used by the Knight; the pending attack branches are examined in the Ogre chapter and the sliding branch in the Scrag chapter. The teal node identifies an engine built-in call.*

## Checking the Enemy

If `self.enemy.health <= 0`, `ai_run()` clears the monster's enemy reference by assigning `world` to `self.enemy`. It then checks `oldenemy`, an entity field in which `T_Damage()` in `combat.qc` can retain a previous player enemy before assigning another enemy. If the previous enemy has positive health, the monster restores it to `enemy` and immediately calls `HuntTarget()`. The `oldenemy` field is not cleared. The call reestablishes the movement goal and desired yaw, schedules the running behavior callback and invokes `SUB_AttackFinished(1)`.

Importantly, there is no return statement after `HuntTarget()`. The current invocation of `ai_run()` continues with the restored enemy, and subsequent operations can replace the newly scheduled continuation. We will examine how `oldenemy` is established in *Taking Damage and Feeling Pain*.

If the current enemy has died and there is no living previous enemy, the function immediately invokes `self.th_walk()` when a movement target exists, or `self.th_stand()` otherwise, and then returns. For the Knight, these behavior callbacks invoke `knight_walk1()` or `knight_stand1()`, selecting a new animation frame and default continuation without waiting for the running sequence to finish. Both `ai_walk()` and `ai_stand()` also invoke `FindTarget()`, allowing another enemy to be acquired during the transition.

### Returning to a Patrol

When the current enemy dies, the presence of a retained `movetarget` causes `ai_run()` to invoke the walking callback if no living previous enemy is available. However, neither this branch nor `ai_walk()` restores `goalentity` from `movetarget`. The monster therefore resumes its walking behavior without necessarily restoring its previous patrol destination.

## Keeping Track of an Enemy

If the monster still has a living enemy, or has restored a previous enemy, `ai_run()` refreshes its hostility deadline:

```c
self.show_hostile = time + 1;        // wake up other monsters
```

This makes the hunting monster continue to exhibit recent hostility for the purposes of the target-acquisition logic examined earlier. It does not establish a new shared sight signal or play another sight sound.

The function then evaluates `visible(self.enemy)` and stores the result in the shared global `enemy_vis`. Unlike the visibility test during target acquisition, this test concerns an established enemy. A successful test sets the entity's search deadline, `self.search_time`, to `time + 5`; an unsuccessful test leaves the deadline unchanged.

### Losing Sight of an Enemy

What happens if the player runs around a corner and is no longer visible to the Knight?

There is no general branch in `ai_run()` that clears an enemy because line-of-sight visibility is lost, because the enemy is behind the monster, or because the enemy has moved beyond the original detection range. Nor is there a check that abandons hunting after repeated unsuccessful movement attempts.

There is also no saved last-seen position used by this ordinary pursuit implementation. The monster retains an entity reference to its enemy, and `HuntTarget()` has established that entity as its movement goal. Even when the enemy is obscured, the monster and the engine can access its current position through those references.

This is an important difference between target acquisition and pursuit. Establishing an enemy relationship is subject to spatial and eligibility tests. Maintaining that relationship in ordinary single-player pursuit does not require those same tests to continue succeeding. An enemy who moves behind a wall is still the monster's enemy.

### Looking for Other Cooperative Players

Immediately after the visibility test, if cooperative play is active and `self.search_time < time`, the monster calls `FindTarget()` again. This may allow it to acquire another player while its existing enemy is alive. If acquisition succeeds, `ai_run()` returns without making its ordinary movement request. Otherwise, execution proceeds. A failed call does not universally guarantee that the enemy reference is unchanged: the indirect-enemy resolution branch of `FindTarget()` can assign `world` to `enemy` and return false. `ai_run()` does not repeat the visibility test after that call.

The five-second interval is therefore not a general pursuit timeout or a measure of how long the monster remembers the player. If the deadline expires in a single-player game, this branch does nothing.

### Describing the Current Enemy

The next three statements update `enemy_infront`, `enemy_range` and `enemy_yaw` using `infront()`, `range()` and `vectoyaw()` respectively. Together with `enemy_vis`, these values are declared as shared globals in `fight.qc`:

```c
float    enemy_vis, enemy_infront, enemy_range;
float    enemy_yaw;
```

The variables represent the following information.

| Global variable | Meaning |
|---|---|
| `enemy_vis` | Whether the enemy passed the line-of-sight visibility test. |
| `enemy_infront` | Whether the enemy satisfies the forward cone test. |
| `enemy_range` | The enemy's range category. |
| `enemy_yaw` | The horizontal direction from the monster's origin toward the enemy's origin. |

These are shared global scratch variables, not entity fields. Successive invocations of the shared running function overwrite them as different monsters execute. They are used by the subsequent attack and movement-related functions, rather than forming a persistent per-monster record of observations.

We have already studied `infront()` and `range()`. The calculation of `enemy_yaw` deserves a closer look because of its relationship to movement and turning.

The expression `self.enemy.origin - self.origin` subtracts the monster's position from the enemy's position. The resulting vector points from the monster toward the enemy. For example, if the monster is at `(2, 3, 24)` and the enemy is at `(6, 6, 64)`, the displacement vector is `(4, 3, 40)`.

For horizontal orientation, only the first two components matter. The `vectoyaw()` built-in converts those components into an angle. A direction along the positive x-axis is 0 degrees, and a direction along the positive y-axis is 90 degrees.

![Top-down vector subtraction and turning geometry, showing current yaw, desired yaw and limited rotation.](/figures/yaw-geometry.png)

*Figure: Horizontal direction and turning. (A) Subtracting the monster's origin from the enemy's origin gives a displacement vector whose horizontal components determine enemy yaw. (B) Given a current yaw of 0 degrees and a desired yaw of 60 degrees, a 20-degree turning limit allows only part of the rotation in a single operation. The two panels are independent examples.*

In `PF_vectoyaw()` in the engine's `pr_cmds.c`, the angle is calculated with `atan2(y, x)`, converted from radians to degrees, truncated to an integer and adjusted into the nonnegative angular range. If both horizontal components are zero, the function returns zero. In our example, the mathematical angle is approximately 36.87 degrees, so the built-in returns 36 degrees.

Calculating `enemy_yaw` does not rotate the monster. Nor does it automatically establish that angle as the desired yaw. These distinctions will be important when we follow ordinary movement into the engine.

## Interrupting Pursuit to Attack

Before requesting ordinary pursuit movement, `ai_run()` checks the monster's `attack_state` for a pending missile attack (`AS_MISSILE`) or melee attack (`AS_MELEE`). The respective helpers, `ai_run_missile()` and `ai_run_melee()`, turn the monster toward its enemy and invoke the appropriate behavior callback when its orientation permits. Both branches return without requesting ordinary goal-directed movement. The Knight does not ordinarily use these pending attack states; we will examine them in the Ogre chapter.

Next, `CheckAnyAttack()` in `ai.qc` checks visibility and dispatches attack-selection logic according to the monster's classname. For the Knight, the generic `CheckAttack()` function in `fight.qc` can immediately invoke `knight_attack()`. The resulting attack state function can replace the running animation frame and default continuation before `ai_run()` returns. When `CheckAnyAttack()` reports success, no ordinary pursuit movement is requested. We will examine this decision in *Deciding to Attack*.

If no attack is selected, `ai_run()` checks for `AS_SLIDING`, which invokes `ai_run_slide()` and returns. This supports strafing behavior, examined in the Scrag chapter. The Knight ordinarily reaches the final call to `movetogoal(dist)`, handing the movement request to the engine.

## Turning Toward a Direction

### Current Yaw and Desired Yaw

Yaw describes the horizontal orientation of an entity. We need to distinguish three angles:

| Value | Meaning |
|---|---|
| `self.angles_y` | The monster's current yaw. |
| `self.ideal_yaw` | The monster's desired yaw. |
| `enemy_yaw` | The calculated horizontal direction toward the enemy. |

The first two are entity fields (with `angles_y` being a component of the vector field `angles`). The third is the shared global we just examined. They need not be equal.

Recall the initialization of a walking monster in `walkmonster_start_go()` in `monsters.qc`:

```c
self.ideal_yaw = self.angles * '0 1 0';
if (!self.yaw_speed)
    self.yaw_speed = 20;
```

The dot product with the vector `(0, 1, 0)` extracts the yaw component from the entity's angles. The default yaw speed is then established as 20 if it has not already been set to a nonzero value. This limits the magnitude of rotation in an individual turning operation.

Assigning a desired yaw does not itself turn the monster. The turning operation must subsequently be performed.

### The ChangeYaw Built-In Function

The active `ChangeYaw()` is an engine built-in declared in `defs.qc` (not the commented-out QuakeC implementation in `ai.qc`):

```c
void() ChangeYaw = #49;
```

Following built-in function number 49 through the engine's function table in `WinQuake/pr_cmds.c` leads to `PF_changeyaw()`:

```c
void PF_changeyaw (void)
{
    edict_t        *ent;
    float        ideal, current, move, speed;

    ent = PROG_TO_EDICT(pr_global_struct->self);
    current = anglemod( ent->v.angles[1] );
    ideal = ent->v.ideal_yaw;
    speed = ent->v.yaw_speed;

    if (current == ideal)
        return;
    move = ideal - current;
    if (ideal > current)
    {
        if (move >= 180)
            move = move - 360;
    }
    else
    {
        if (move <= -180)
            move = move + 360;
    }
    if (move > 0)
    {
        if (move > speed)
            move = speed;
    }
    else
    {
        if (move < -speed)
            move = -speed;
    }

    ent->v.angles[1] = anglemod (current + move);
}
```

### Limited Rotation

The function obtains the current yaw, desired yaw and yaw speed from the entity. It normalizes the current angle using the engine's `anglemod()` function, calculates the angular difference, and adjusts that difference so the monster can take a shortest direction of rotation for ordinary normalized angles.

For example, consider a current yaw of 350 degrees and a desired yaw of 10 degrees. Simply subtracting the two angles produces a difference of -340 degrees. However, angles wrap around at 360 degrees, so the desired orientation can be reached by rotating 20 degrees in the positive direction instead.

![Current yaw of 350 degrees and desired yaw of 10 degrees, with the short positive rotation crossing zero degrees.](/figures/yaw-wraparound.png)

*Figure: Angular wraparound. Turning from 350 degrees toward 10 degrees requires a nominal positive rotation of 20 degrees rather than a negative rotation of 340 degrees.*

The function then limits the magnitude of the rotation to `yaw_speed` and applies the result to the entity's current yaw.

For a Knight with the default yaw speed of 20, an idealized turn from 0 to 60 degrees requires three turning operations of 20 degrees each. The engine's actual `anglemod()` function in `mathlib.c` uses a 16-bit representation of an angle, with a resolution of approximately 0.00549 degrees. Repeated operations can therefore produce slightly different numerical results from the idealized examples, including an additional small final correction.

Yaw speed is not directly a rate expressed in degrees per second. If the monster performed exactly one turning operation every 0.1 seconds, the default limit would correspond to a nominal 200 degrees per second. As we will see, a single movement request may lead to several turning operations, so this is not a strict overall rotation-rate limit.

The pending attack helpers explicitly call `ChangeYaw()`. The ordinary pursuit branch of `ai_run()` does not. Instead, the engine performs turning as part of goal-directed movement.

## Moving Toward a Goal

### Crossing Into the Engine

The `movetogoal()` built-in function was introduced when we examined walking and patrolling. Its declaration in `defs.qc` is:

```c
void(float step) movetogoal                = #67;
```

Built-in function number 67 maps to `SV_MoveToGoal()` in the engine's `WinQuake/sv_move.c`. We will follow the ordinary Quake compilation branch of the engine source, rather than the conditional Quake II code or the QuakeWorld implementation.

The game code decides whether to request movement, which entity is the movement goal and how far movement is requested. The engine decides how to attempt that movement. We will examine only the parts of the engine needed to understand the behavior of the ordinary grounded Knight.

### Checking Movement Eligibility

Here is the engine implementation of `SV_MoveToGoal()` in `sv_move.c`:

```c
void SV_MoveToGoal (void)
{
    edict_t        *ent, *goal;
    float        dist;
#ifdef QUAKE2
    edict_t        *enemy;
#endif

    ent = PROG_TO_EDICT(pr_global_struct->self);
    goal = PROG_TO_EDICT(ent->v.goalentity);
    dist = G_FLOAT(OFS_PARM0);

    if ( !( (int)ent->v.flags & (FL_ONGROUND|FL_FLY|FL_SWIM) ) )
    {
        G_FLOAT(OFS_RETURN) = 0;
        return;
    }

// if the next step hits the enemy, return immediately
#ifdef QUAKE2
    enemy = PROG_TO_EDICT(ent->v.enemy);
    if (enemy != sv.edicts &&  SV_CloseEnough (ent, enemy, dist) )
#else
    if ( PROG_TO_EDICT(ent->v.enemy) != sv.edicts &&  SV_CloseEnough (ent, goal, dist) )
#endif
        return;

// bump around...
    if ( (rand()&3)==1 ||
    !SV_StepDirection (ent, ent->v.ideal_yaw, dist))
    {
        SV_NewChaseDir (ent, goal, dist);
    }
}
```

The function obtains the moving entity from the QuakeC entity context, the movement goal from the entity's `goalentity` field, and the requested movement distance from the argument supplied to the built-in.

The first conditional examines three entity flags: `FL_ONGROUND`, `FL_FLY` and `FL_SWIM`. At least one must be set for goal-directed movement to proceed. For the ordinary walking Knight, the relevant flag is `FL_ONGROUND`, which is established as part of its placement on the floor during initialization. If the monster is no longer on the ground and is neither flying nor swimming, this function does not attempt movement.

### Checking Proximity

Next, in the ordinary Quake branch, the function checks whether the monster has an enemy and whether its movement goal is already sufficiently close. It uses the following helper:

```c
qboolean SV_CloseEnough (edict_t *ent, edict_t *goal, float dist)
{
    int        i;

    for (i=0 ; i<3 ; i++)
    {
        if (goal->v.absmin[i] > ent->v.absmax[i] + dist)
            return false;
        if (goal->v.absmax[i] < ent->v.absmin[i] - dist)
            return false;
    }
    return true;
}
```

The function examines the absolute bounding box extents along each of the three coordinate axes. Conceptually, it expands the moving entity's absolute bounds by the requested movement distance in every direction and checks whether the goal's absolute bounds overlap that expanded region on all three axes.

![A top-down projection of the Knight's absolute bounds expanded by the requested distance and overlapping the goal's bounds.](/figures/goal-proximity.png)

*Figure: Bounding-box proximity as evaluated by `SV_CloseEnough()`. The dashed rectangle represents the Knight's absolute bounds expanded by the requested movement distance. The engine performs the corresponding interval tests on all three axes, including the vertical axis.*

The test uses `absmin` and `absmax`, which are the engine's absolute bounds, including the small expansion applied during ordinary entity relinking. This is not a Euclidean distance test between entity origins, nor is it an attack range or line-of-sight test.

If the monster has an enemy and the goal passes this proximity test, the engine returns without attempting the movement step. The proximity check is a separate mechanism from the attack decision that has already taken place in the game code.

### Reusing the Desired Yaw

Ordinarily, the engine attempts to move using the entity's existing desired yaw. The final conditional in `SV_MoveToGoal()` selects a new direction if `(rand()&3)==1` or if the attempt in the existing direction fails.

The random condition tests the lowest two bits of the value returned by `rand()`. It has a nominal one-in-four probability, assuming those bit patterns are uniformly distributed. Because of short-circuit evaluation, a successful random condition skips the attempt in the existing direction altogether and immediately invokes `SV_NewChaseDir()`.

Notice that the engine does not recalculate the exact direction toward the movement goal on every movement request. The desired yaw also retains information about the direction in which movement is currently being attempted. When the engine does reconsider the direction, it accesses the current origin of the movement goal, regardless of the visibility result calculated earlier in `ai_run()`.

## Attempting a Movement Direction

### Turning and Constructing a Movement Vector

The engine uses `SV_StepDirection()` in `sv_move.c` to attempt movement in a proposed direction:

```c
qboolean SV_StepDirection (edict_t *ent, float yaw, float dist)
{
    vec3_t        move, oldorigin;
    float        delta;

    ent->v.ideal_yaw = yaw;
    PF_changeyaw();

    yaw = yaw*M_PI*2 / 360;
    move[0] = cos(yaw)*dist;
    move[1] = sin(yaw)*dist;
    move[2] = 0;

    VectorCopy (ent->v.origin, oldorigin);
    if (SV_movestep (ent, move, false))
    {
        delta = ent->v.angles[YAW] - ent->v.ideal_yaw;
        if (delta > 45 && delta < 315)
        {        // not turned far enough, so don't take the step
            VectorCopy (oldorigin, ent->v.origin);
        }
        SV_LinkEdict (ent, true);
        return true;
    }
    SV_LinkEdict (ent, true);

    return false;
}
```

The function assigns the proposed yaw to the entity's desired yaw and calls `PF_changeyaw()`. It then constructs a horizontal movement vector from the proposed yaw and requested movement distance.

For a requested distance `d` and a proposed yaw `θ`, the vector is conceptually:

```text
move.x = d * cos(θ)
move.y = d * sin(θ)
move.z = 0
```

The C implementation converts the angle from degrees to radians before invoking the trigonometric functions. For example, at a proposed yaw of 90 degrees, a requested distance of 20 units produces a movement vector approximately equal to `(0, 20, 0)`. At 45 degrees, the same request produces approximately `(14.14, 14.14, 0)`. The length of the horizontal vector is still 20 units.

![A horizontal movement vector at 45 degrees with x and y components of approximately 14.14 units and length 20 units.](/figures/movement-vector.png)

*Figure: Constructing a movement vector from a proposed yaw and requested movement distance. The horizontal components are projections of the 20-unit vector onto the coordinate axes.*

Importantly, the movement vector is based on the proposed yaw, not on the monster's current yaw after turning. These directions can differ when the turning operation is limited by `yaw_speed`.

The engine copies the monster's original position and passes the movement vector to `SV_movestep()`, which attempts to find a physically acceptable destination.

### Waiting Until the Monster Has Turned Far Enough

After `SV_movestep()` succeeds, the function subtracts the desired yaw from the current yaw. If the difference is strictly greater than 45 and strictly less than 315 degrees, it restores the original position but retains the change in current yaw. The difference is not normalized, so +90 degrees satisfies the test while -90 degrees does not.

`SV_StepDirection()` still returns true when it restores the origin. A successful result therefore need not imply actual displacement: the monster may have only turned toward the proposed direction. The rollback restores the origin, not every entity field modified by `SV_movestep()`.

## Moving Through the Physical Game World

### Attempting a Movement Step

The function `SV_movestep()` in `sv_move.c` is responsible for attempting movement of an entity by a supplied displacement vector. It handles grounded, flying and swimming monsters. We are interested in the grounded branch used by the Knight.

The function begins by saving the entity's original position and adding the movement vector to its origin to obtain a proposed destination:

```c
VectorCopy (ent->v.origin, oldorg);
VectorAdd (ent->v.origin, move, neworg);
```

Adding a horizontal movement vector alone does not account for the presence of slopes, stairs, walls or gaps in the floor. The engine must determine whether the entity can occupy a suitable position at the proposed horizontal destination.

For grounded movement, the engine raises that proposed destination and performs a downward collision query:

```c
neworg[2] += STEPSIZE;
VectorCopy (neworg, end);
end[2] -= STEPSIZE*2;

trace = SV_Move (neworg, ent->v.mins, ent->v.maxs, end, false, ent);
```

The constant `STEPSIZE` is defined as 18. The start of the query is therefore 18 units above the proposed destination, and its end is 36 units below that raised position, or 18 units below the original height. The query includes the entity's bounding box extents (`mins` and `maxs`).

![Side view of a grounded monster movement request, a destination raised by 18 units, a 36-unit downward query, and an accepted position on a step.](/figures/grounded-step.png)

*Figure: Conceptual side view of a walking monster negotiating a step. The horizontal request establishes a destination, which is raised by 18 units before a 36-unit downward collision query is attempted. The query encounters the step and produces an adjusted position. The illustrated bounding boxes are schematic, not the exact dimensions of the Knight.*

This is not an ordinary continuous horizontal sweep of the monster's bounding box from its old position to the new position. The principal collision query in this grounded branch runs vertically at the proposed horizontal destination. As a result, the implementation should not be described as testing every point along the requested horizontal movement segment.

If the initial query remains within solid geometry (`allsolid`), the movement attempt fails. If it begins within solid geometry (`startsolid`) but is not already rejected, the engine retries with the start lowered by the step height. If that query also begins or remains in solid geometry, the attempt fails.

If the query does not hit anything (`fraction == 1`), there is no acceptable floor within the tested interval under ordinary conditions, and the movement is rejected. There is an exception for an entity marked with `FL_PARTIALGROUND`, which may be allowed to move and fall.

When a suitable collision endpoint is found, the engine tentatively assigns it to the entity's origin before checking floor support.

### Collision Checking

`SV_Move()` in `world.c` tests movement of a point or bounding box between two positions against the world and relevant solid entities. It returns a `trace_t` structure. In the grounded movement query, `allsolid` and `startsolid` identify solid geometry conditions, `fraction` indicates how much of the trace was completed, `endpos` provides the resulting endpoint and `ent` identifies the entity associated with the collision, when applicable. These engine-local results are distinct from the shared QuakeC trace globals exposed by `traceline()`.

### Checking Floor Support

A collision endpoint alone does not establish that a monster has adequate support beneath its bounding box. For example, a proposed position may leave part of the monster extending over a ledge.

The grounded branch of `SV_movestep()` checks the tentative position:

```c
if (!SV_CheckBottom (ent))
{
    if ( (int)ent->v.flags & FL_PARTIALGROUND )
    {    // entity had floor mostly pulled out from underneath it
        // and is trying to correct
        if (relink)
            SV_LinkEdict (ent, true);
        return true;
    }
    VectorCopy (oldorg, ent->v.origin);
    return false;
}
```

The helper `SV_CheckBottom()` first calculates the world-space extents of the entity's bounding box. It checks the four corners at a height one unit below the bottom of the box. If all four points are in solid world contents, it immediately returns true.

Otherwise, the function performs downward point traces at the midpoint and the four corners of the bottom of the box. Each extends 36 units downward. The midpoint must find a surface, and every corner must also find a surface. A corner's surface must not be more than `STEPSIZE` (18 units) below the midpoint's surface. The code's actual threshold is 18, despite nearby comments referring to 16 units. The condition is directional: it rejects corners that are too far *below* the midpoint, not corners whose absolute height difference exceeds 18.

![A top-down diagram of the five support sample locations under a bounding box, and a side view comparing the midpoint support height and a lower corner.](/figures/floor-support.png)

*Figure: Floor support checks. The inexpensive test uses the four bottom corners. If necessary, the more detailed test performs downward point traces at those corners and the midpoint, checking the relative support heights.*

For an ordinarily grounded monster, a failed support test restores its original position and causes the movement attempt to fail. This is why the Knight generally refuses steps that would take it onto insufficiently supported positions.

The `FL_PARTIALGROUND` entity flag provides special handling for an entity whose existing position may already have inadequate support, such as after a floor has been removed. Such an entity can be allowed to move without passing the usual support check. Successful ordinary support checks clear this flag and record the entity beneath the monster in `groundentity`.

The 18-unit step size is a parameter of the movement algorithm, not a guarantee that every stair of that height is traversable. The result also depends on collision geometry, the monster's bounding box, and the floor-support tests.

### Updating the Entity's Position

`SV_StepDirection()` calls `SV_movestep()` with `relink` set to false, then calls `SV_LinkEdict(ent, true)` itself after the orientation check (or after a failed movement attempt). Relinking updates absolute bounds and spatial links, and the true argument enables trigger contact checks. These can invoke QuakeC touch callbacks before the movement operation returns.

Recall the patrol-point example in *Walking and Patrolling*: contact with a trigger can change a monster's movement goal or scheduled continuation during the original movement request.

## Choosing an Alternative Direction

What happens when a Knight's current desired direction leads to a wall, a ledge or another obstruction?

The engine does not calculate a complete route around the obstruction. Instead, it invokes `SV_NewChaseDir()` to examine alternative directions in which it might attempt the current movement step.

### Candidate Movement Directions

The function begins by quantizing the existing desired yaw to a multiple of 45 degrees and calculating the opposite direction:

```c
olddir = anglemod( (int)(actor->v.ideal_yaw/45)*45 );
turnaround = anglemod(olddir - 180);
```

For ordinary nonnegative desired yaw values, the integer conversion truncates toward the lower 45-degree increment, rather than rounding to the nearest increment. For example, a desired yaw of 70 degrees produces an `olddir` of 45 degrees and a turnaround direction of 225 degrees.

The function then calculates the horizontal differences between the actor's origin and the goal's origin. The parameter is named `enemy` in the C function, but the caller `SV_MoveToGoal()` passes the movement goal. This matters because the same mechanism is used for patrol movement as well as pursuit.

```c
deltax = enemy->v.origin[0] - actor->v.origin[0];
deltay = enemy->v.origin[1] - actor->v.origin[1];
if (deltax>10)
    d[1]= 0;
else if (deltax<-10)
    d[1]= 180;
else
    d[1]= DI_NODIR;
if (deltay<-10)
    d[2]= 270;
else if (deltay>10)
    d[2]= 90;
else
    d[2]= DI_NODIR;
```

The differences are compared against thresholds of +10 and -10 units. If the goal is more than 10 units to the positive x side, the first candidate is 0 degrees; if it is more than 10 units to the negative x side, the candidate is 180 degrees. Otherwise, no x-axis candidate is established. The same process selects a y-axis candidate of 90 or 270 degrees.

If both cardinal candidates exist, the function attempts a diagonal direction first:

```c
// try direct route
if (d[1] != DI_NODIR && d[2] != DI_NODIR)
{
    if (d[1] == 0)
        tdir = d[2] == 90 ? 45 : 315;
    else
        tdir = d[2] == 90 ? 135 : 215;

    if (tdir != turnaround && SV_StepDirection(actor, tdir, dist))
        return;
}
```

![Eight standard compass directions at 45-degree intervals, with the special 215-degree southwest candidate distinguished.](/figures/chase-directions.png)

*Figure: The standard cardinal and diagonal movement directions used by the engine's local directional search. The dashed arrow indicates the literal 215-degree southwest candidate in the direct-route branch.*

The initial diagonal candidate for negative x and negative y is 215 degrees rather than 225 degrees; the general fallback search includes 225 degrees.

### Direction Selection

If the initial diagonal attempt fails or is unavailable, the engine attempts other directions. The remainder of `SV_NewChaseDir()` is:

```c
// try other directions
if ( ((rand()&3) & 1) ||  abs(deltay)>abs(deltax))
{
    tdir=d[1];
    d[1]=d[2];
    d[2]=tdir;
}

if (d[1]!=DI_NODIR && d[1]!=turnaround
&& SV_StepDirection(actor, d[1], dist))
        return;

if (d[2]!=DI_NODIR && d[2]!=turnaround
&& SV_StepDirection(actor, d[2], dist))
        return;

/* there is no direct path to the player, so pick another direction */

if (olddir!=DI_NODIR && SV_StepDirection(actor, olddir, dist))
        return;

if (rand()&1)     /*randomly determine direction of search*/
{
    for (tdir=0 ; tdir<=315 ; tdir += 45)
        if (tdir!=turnaround && SV_StepDirection(actor, tdir, dist) )
                return;
}
else
{
    for (tdir=315 ; tdir >=0 ; tdir -= 45)
        if (tdir!=turnaround && SV_StepDirection(actor, tdir, dist) )
                return;
}

if (turnaround != DI_NODIR && SV_StepDirection(actor, turnaround, dist) )
        return;

actor->v.ideal_yaw = olddir;        // can't move

// if a bridge was pulled out from underneath a monster, it may not have
// a valid standing position at all

if (!SV_CheckBottom (actor))
    SV_FixCheckBottom (actor);
```

The complete selection order can be summarized as follows:

```mermaid
flowchart TD
    accTitle: Local directional search in SV_NewChaseDir
    accDescr: Try an eligible diagonal, then eligible cardinal candidates, the previous quantized direction, the general angular search excluding turnaround, and finally turnaround. A successful step-direction result ends the search. If none succeeds, restore the previous quantized desired yaw and check floor support.
    A["Calculate olddir, turnaround<br/>and goal-oriented candidates"] --> B{"Eligible diagonal<br/>succeeds?"}
    B -->|Yes| Z["Return"]
    B -->|No| C["Possibly swap cardinal<br/>candidate order"]
    C --> D{"First eligible cardinal<br/>succeeds?"}
    D -->|Yes| Z
    D -->|No| E{"Second eligible cardinal<br/>succeeds?"}
    E -->|Yes| Z
    E -->|No| F{"Valid olddir<br/>succeeds?"}
    F -->|Yes| Z
    F -->|No| G["Choose ascending or<br/>descending angular order"]
    G --> H{"Any 45-degree candidate<br/>except turnaround succeeds?"}
    H -->|Yes| Z
    H -->|No| I{"Valid turnaround<br/>succeeds?"}
    I -->|Yes| Z
    I -->|No| J["actor->v.ideal_yaw = olddir"]
    J --> K{"SV_CheckBottom(actor)<br/>succeeds?"}
    K -->|No| L["SV_FixCheckBottom(actor)<br/>Mark FL_PARTIALGROUND"]
    K -->|Yes| X["End of function"]
    L --> X

    classDef default fill:#eaf4f0,stroke:#28665e,color:#20313d,stroke-width:1.3px;
    classDef decision fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    class B,D,E,F,H,I,K decision;
    classDef terminal fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    class Z,X terminal;
    linkStyle default stroke:#4c606e,stroke-width:1.5px;
```

*Figure: The local directional search performed by `SV_NewChaseDir()`. Teal operation nodes identify engine code; solid arrows represent control flow. Candidate eligibility checks and the individual iterations of the angular search are summarized. A successful direction means `SV_StepDirection()` returned true, not necessarily that actual displacement occurred.*

Randomness and the relative horizontal differences influence the order in which the cardinal directions are tried. The C code uses `abs()` in that comparison, so in the supplied implementation the floating-point differences are converted to integer arguments; it is not a floating-point absolute-value comparison. The fallback search then attempts angles at 45-degree intervals, in either ascending or descending order according to another random choice. The turnaround direction is excluded from the direct diagonal, cardinal and general fallback searches, and is normally considered last.

Each candidate is passed to `SV_StepDirection()`. That function assigns the proposed yaw, turns the monster, attempts movement and relinks the entity. The search returns as soon as a candidate returns true. If that candidate was physically acceptable but the positional change was undone by the orientation test, the search still stops.

This also means that several turning operations can occur in one invocation of `movetogoal()`. A failed movement attempt may still have changed the monster's yaw before the next candidate is tried. If every direction fails, the function restores the previous *quantized desired yaw*, not the original current yaw. It also checks whether the actor has inadequate floor support and, if necessary, marks it as having partial ground support.

### Moving Around an Obstacle

Consider a Knight pursuing a player with a solid obstacle between them. The existing desired yaw points toward the obstacle. The next proposed destination overlaps it, and the engine's movement attempt fails.

The engine can then select another direction. The goal-oriented candidates may still be obstructed, but another candidate could allow a step alongside the obstacle. On subsequent running state-function invocations, the engine may reuse that direction or select another one. Over time, a succession of such movements may take the Knight around the obstacle.

![Three top-down panels showing an obstructed eastward movement, an alternative southward movement, and subsequent movement around the obstacle.](/figures/blocked-pursuit.png)

*Figure: An illustrative example of blocked pursuit followed by successful local obstacle avoidance. The dashed trajectory represents the cumulative result of several hypothetical movement requests, not a route planned in advance by the engine.*

Nothing in `SV_NewChaseDir()` constructs the trajectory shown in the final panel before the Knight starts moving. It examines the current position of the goal and candidate movement directions, looking for a direction in which it can attempt the current requested movement distance. The next invocation begins with the entity's resulting runtime state and may make a different decision.

## Pursuit Without Global Pathfinding

Ordinary pursuit in Quake does not use a navigation mesh or a global route-planning algorithm. Instead, it uses *local directional search*, a descriptive term for examining candidate movement directions near the monster. The engine uses the current positions of the monster and its movement goal, the previous desired yaw, random choices and the results of individual movement attempts. It does not construct a route or search graph. Patrol points are predefined destinations, not a navigation structure searched during pursuit.

This approach allows monsters to negotiate terrain and sometimes move around obstacles, but it does not establish whether a movement goal is globally reachable. A concave barrier, a passage too narrow for the bounding box or an inaccessible enemy on another floor can cause repeated unsuccessful movement attempts. Random choices may help the monster escape some configurations, but there is no guarantee of finding a route. Ordinary `ai_run()` does not count movement failures as a reason to abandon a living enemy.

## Putting It All Together

The relationship between the running behavior sequence, shared monster AI and the engine's movement functions can be summarized in a single function-call diagram:

```mermaid
flowchart TD
    accTitle: Selected calls from QuakeC running behavior into the engine
    accDescr: A running state function calls ai_run. Ordinary pursuit calls the movetogoal built-in, implemented by SV_MoveToGoal. The engine may call SV_StepDirection directly or through SV_NewChaseDir. SV_StepDirection calls SV_movestep. Other calls are omitted.
    subgraph QC["QuakeC game code"]
        direction TB
        A["Running state function"] --> B["ai_run(dist)"]
        B --> C["movetogoal(dist)<br/>Built-in #67"]
    end
    subgraph ENG["Quake engine"]
        direction TB
        D["SV_MoveToGoal()"] --> E["SV_StepDirection()"]
        D --> F["SV_NewChaseDir()"]
        F --> E
        E --> G["SV_movestep()"]
    end
    C -->|Built-in dispatch| D

    classDef default fill:#edf4f8,stroke:#285b77,color:#20313d,stroke-width:1.3px;
    classDef engine fill:#eaf4f0,stroke:#28665e,color:#20313d,stroke-width:1.3px;
    class D,E,F,G engine;
    linkStyle default stroke:#4c606e,stroke-width:1.5px;
    style QC fill:#ffffff,stroke:#b2c0c9,color:#20313d;
    style ENG fill:#ffffff,stroke:#b2c0c9,color:#20313d;
```

*Figure: Selected immediate function calls connecting a running state function to the engine's movement implementation. Blue nodes represent QuakeC functions and the built-in interface; teal nodes represent engine functions. Solid arrows represent immediate calls, including built-in dispatch. Not all calls occur on every invocation; turning, collision, floor-support and relinking helpers are omitted.*

## Summary

The Knight's running state functions repeatedly invoke `ai_run()`, which manages the enemy, updates information used for attack selection and requests goal-directed movement when no other decision takes precedence. Loss of visibility does not ordinarily end single-player pursuit.

The engine checks proximity to the movement goal, turns toward a proposed direction, tests collision and floor support, and searches alternative directions when necessary. Requested movement distance is not necessarily actual displacement, and pursuit does not require a globally planned route.

One decision takes precedence over ordinary pursuit: whether to initiate an attack. The shared attack-selection machinery is examined in *Deciding to Attack*.


