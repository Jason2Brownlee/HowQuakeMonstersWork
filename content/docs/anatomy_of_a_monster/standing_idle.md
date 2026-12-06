---
title: "Standing Idle"
weight: 50
---

# Standing Idle

A Knight initialized without a patrol route typically begins by standing in place. Although it appears idle, it repeatedly executes game logic to determine whether it should begin walking or pursue an enemy.

The shared initialization function `walkmonster_start_go()` in `monsters.qc` initiates standing by invoking the registered behavior callback `self.th_stand()`. For the Knight, `th_stand` identifies `knight_stand1()`, the behavior entry point for the standing sequence.

## The Standing Behavior Sequence

The Knight's standing animation consists of nine animation frames in its model, `progs/knight.mdl`. Their names are declared in `knight.qc`:

```c
$frame stand1 stand2 stand3 stand4 stand5 stand6 stand7 stand8 stand9
```

The same file defines the complete standing behavior sequence:

```c
void()  knight_stand1   =[  $stand1,    knight_stand2   ] {ai_stand();};
void()  knight_stand2   =[  $stand2,    knight_stand3   ] {ai_stand();};
void()  knight_stand3   =[  $stand3,    knight_stand4   ] {ai_stand();};
void()  knight_stand4   =[  $stand4,    knight_stand5   ] {ai_stand();};
void()  knight_stand5   =[  $stand5,    knight_stand6   ] {ai_stand();};
void()  knight_stand6   =[  $stand6,    knight_stand7   ] {ai_stand();};
void()  knight_stand7   =[  $stand7,    knight_stand8   ] {ai_stand();};
void()  knight_stand8   =[  $stand8,    knight_stand9   ] {ai_stand();};
void()  knight_stand9   =[  $stand9,    knight_stand1   ] {ai_stand();};
```

Each state function selects an animation frame and establishes a default continuation before invoking `ai_stand()`. The final state function, `knight_stand9()`, schedules `knight_stand1()`, forming a repeating behavior sequence. The animation sequence is specific to the Knight, but the standing logic is shared among monsters.

```mermaid
flowchart TD
    accTitle: Default continuations of the Knight's standing sequence
    accDescr: Nine state functions select frames stand1 through stand9. Each schedules the next function by default, and the ninth schedules the first. Interruptions are omitted.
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

    classDef default fill:#edf4f8,stroke:#285b77,color:#20313d,stroke-width:1.3px;
    linkStyle default stroke:#4c606e,stroke-width:1.5px;
```

*Figure: The Knight's standing behavior sequence. Each node identifies a state function and its associated animation frame. Dashed arrows represent default continuations. Possible interruptions are omitted.*

![Figure: The nine animation frames of the Knight's standing animation sequence, $stand1 through $stand9.](/figures/knight/stand_sheet.png)

*Figure: The nine animation frames of the Knight's standing animation sequence, `$stand1` through `$stand9`.*

![Figure: Animated preview of the Knight's repeating standing animation sequence.](/figures/knight/stand.gif)

*Figure: Animated preview of the Knight's repeating standing animation sequence.*

Under the usual 0.1-second state-function scheduling interval, an uninterrupted animation cycle has a nominal duration of 0.9 seconds. Each state function invokes `ai_stand()`, giving the Knight approximately ten opportunities per second to acquire an enemy.

## The Shared Standing Logic

The shared monster AI function `ai_stand()` is defined in `ai.qc`. Its complete implementation is as follows, where `self` refers to the monster whose standing state function is executing:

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

The function attempts to acquire an enemy before checking whether the monster should resume walking. The following flowchart shows the three possible outcomes:

```mermaid
flowchart TD
    accTitle: Control flow of ai_stand
    accDescr: Call FindTarget first and return if it succeeds. Otherwise test the pause deadline. If it has passed, invoke the walking callback and return; if not, reach the end of the function.
    A["ai_stand()"]
    F["FindTarget()"]
    D{"Target found?"}
    P{"time > self.pausetime?"}
    W["self.th_walk()"]
    R1["Return"]
    R2["Return"]
    R3["End of function"]

    A --> F
    F --> D
    D -->|Yes| R1
    D -->|No| P
    P -->|Yes| W
    W --> R2
    P -->|No| R3

    classDef default fill:#edf4f8,stroke:#285b77,color:#20313d,stroke-width:1.3px;
    linkStyle default stroke:#4c606e,stroke-width:1.5px;
    classDef decision fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    classDef terminal fill:#f3f5f6,stroke:#4c606e,color:#20313d,stroke-width:1.3px;
    class D,P decision;
    class R1,R2,R3 terminal;
```

*Figure: Control flow within `ai_stand()`. Solid arrows represent immediate execution and control flow. A successful call to `FindTarget()` has already initiated hunting before returning.*

- **Find an enemy.** If `FindTarget()` returns true, `ai_stand()` returns immediately. A successful call has important side effects: it establishes an enemy and initiates hunting. Enemy acquisition therefore takes precedence over resuming walking. We examine `FindTarget()` in *Finding an Enemy*.
- **Resume walking.** If `FindTarget()` returns false and `time > self.pausetime`, `ai_stand()` invokes the registered walking behavior callback, `self.th_walk()`. The entity field `pausetime` represents the monster's *pause deadline*: an absolute point in game time, not a duration or countdown. The shared initialization code assigns `99999999` when starting without a target, effectively keeping the monster standing indefinitely under ordinary gameplay conditions unless another event changes its behavior. We examine how patrol routes use this field in the next chapter.
- **Continue standing.** If no enemy is acquired and `time` is less than or equal to `self.pausetime`, execution reaches the end of `ai_stand()` without replacing the default continuation. The standing sequence continues when the next scheduled state function executes, unless interrupted.

## Leaving the Standing Behavior

The two transitions initiated by the standing logic differ in how the next behavior begins. Resuming walking invokes `self.th_walk()` immediately, executing `knight_walk1()` for the Knight and replacing the selected animation frame and default continuation. Acquiring an enemy through `FindTarget()` instead leads through `FoundTarget()` to `HuntTarget()`, which assigns the registered running behavior callback (`knight_run1()` for the Knight) to `self.think` and sets `self.nextthink` to `time + 0.1`. Hunting is initiated immediately, but the first running state function executes later; the standing animation frame remains selected in the meantime. Neither transition requires the standing sequence to finish. We examine the hunting initialization in *Waking Up and Hunting*.

Other events, such as activation through the monster's use callback or receiving damage, can also interrupt standing independently of `ai_stand()`.

## Summary

The Knight's standing behavior consists of nine state functions that repeatedly invoke the shared function `ai_stand()`. This function attempts to acquire an enemy and checks the monster's pause deadline. It can initiate hunting or walking; otherwise, the default continuation remains in place and the standing sequence continues. The walking behavior initiated through `th_walk()` is examined in *Walking and Patrolling*.

