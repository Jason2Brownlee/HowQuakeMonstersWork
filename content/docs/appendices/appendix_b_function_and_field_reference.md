---
title: "Appendix B. Function and Field Reference"
weight: 30
---

# Appendix B. Function and Field Reference

This appendix provides a reference to the shared monster AI, other shared game logic, engine built-in functions, and runtime state examined in the book. Individual monster callbacks and behavior sequences belong to [*Appendix A. Monster Reference*](appendix_a_monster_reference.md) and the monster chapters.

Source locations refer to the QuakeC source and the engine source. Callers and field users are representative.

## Shared QuakeC Functions

### Initialization and Activation

See [*Creating and Starting a Monster*](../anatomy_of_a_monster/creating_and_starting_a_monster.md), [*The Scrag: Flying and Strafing*](../beyond_the_knight/the_scrag_flying_and_strafing.md), and [*Unusual Monsters*](../understanding_the_bigger_picture/unusual_monsters.md). All functions are defined in `monsters.qc`.

| Function | Purpose | Callers or Users |
| --- | --- | --- |
| `walkmonster_start()`, `walkmonster_start_go()` | Schedule and complete walking monster initialization. | Walking monster spawn functions; deferred execution. |
| `flymonster_start()`, `flymonster_start_go()` | Schedule and complete flying monster initialization. | `monster_wizard()`; deferred execution. |
| `swimmonster_start()`, `swimmonster_start_go()` | Schedule and complete swimming monster initialization. | `monster_fish()`; deferred execution. |
| `monster_use()` | Assigns an eligible activator as enemy and schedules `FoundTarget()`. | Registered as the use callback during startup. |

### Target Acquisition

See [*Finding an Enemy*](../anatomy_of_a_monster/finding_an_enemy.md) and [*Waking Up and Hunting*](../anatomy_of_a_monster/waking_up_and_hunting.md). All functions are defined in `ai.qc`.

| Function | Purpose | Callers or Users |
| --- | --- | --- |
| `range(targ)` | Returns the range category between viewing positions. | `FindTarget()`, `ai_run()` |
| `visible(targ)` | Tests line-of-sight visibility. | `FindTarget()`, `ai_run()`, `SUB_CheckRefire()` |
| `infront(targ)` | Tests whether an entity lies within the forward cone. | `FindTarget()`, `ai_run()` |
| `FindTarget()` | Attempts target acquisition. | `ai_stand()`, `ai_walk()`, `ai_turn()`, `ai_run()` |
| `FoundTarget()` | Processes enemy acquisition and initiates hunting. | `FindTarget()`, `T_Damage()`; scheduled by `monster_use()`. |
| `SightSound()` | Plays the applicable sight sound. | `FoundTarget()` |
| `HuntTarget()` | Sets the movement goal and desired yaw, schedules running, and calls `SUB_AttackFinished()`. | `FoundTarget()`, `ai_run()` |

### Standing, Patrolling, and Pursuit

See [*Standing Idle*](../anatomy_of_a_monster/standing_idle.md), [*Walking and Patrolling*](../anatomy_of_a_monster/walking_and_patrolling.md), [*Running and Chasing*](../anatomy_of_a_monster/running_and_chasing.md), and [*The Scrag: Flying and Strafing*](../beyond_the_knight/the_scrag_flying_and_strafing.md). All functions are defined in `ai.qc`.

| Function | Purpose | Callers or Users |
| --- | --- | --- |
| `ai_stand()` | Attempts target acquisition or checks the pause deadline. | Standing state functions. |
| `ai_walk(dist)` | Attempts target acquisition or goal-directed movement. | Walking state functions. |
| `ai_turn()` | Attempts target acquisition or turns toward desired yaw. | Spawn walking and Knight bowing state functions. |
| `ai_run(dist)` | Handles enemy status, attack selection, and pursuit. | Running state functions. |
| `path_corner()`, `movetarget_f()` | Initialize a patrol point and register its touch callback. | Map spawning; `path_corner()`. |
| `t_movetarget()` | Handles contact with a movement target and selects the next destination or standing behavior. | Patrol point touch callback. |
| `ai_run_melee()`, `ai_run_missile()` | Turn toward the enemy before invoking a pending attack's behavior callback. | `ai_run()` |
| `ai_run_slide()` | Attempts sideways movement, reversing sides on failure. | `ai_run()` |
| `FacingIdeal()` | Tests whether current yaw is within 45 degrees of desired yaw. | `ai_run_melee()`, `ai_run_missile()` |

### Attack Selection and Execution

See [*Deciding to Attack*](../anatomy_of_a_monster/deciding_to_attack.md), [*Swinging a Sword*](../anatomy_of_a_monster/swinging_a_sword.md), [*The Grunt: Shooting at the Player*](../beyond_the_knight/the_grunt_shooting_at_the_player.md), and [*The Ogre: Choosing Between Attacks*](../beyond_the_knight/the_ogre_choosing_between_attacks.md).

| Function | Source | Purpose | Callers or Users |
| --- | --- | --- | --- |
| `CheckAnyAttack()` | `ai.qc` | Dispatches to the applicable attack selector when the enemy is visible. | `ai_run()` |
| `CheckAttack()` | `fight.qc` | Generic melee and missile attack selection. | `CheckAnyAttack()` |
| `ai_face()` | `fight.qc` | Sets desired yaw toward the enemy and turns. | Attack state functions, `ai_charge()`. |
| `ai_charge(d)`, `ai_charge_side()` | `fight.qc` | Request movement toward the enemy or an offset position. | Attack state functions, `ai_melee_side()`. |
| `ai_melee()`, `ai_melee_side()` | `fight.qc` | Perform melee damage attempts; the latter includes sideways charging and a `CanDamage()` test. | Knight attack state functions. |
| `SUB_AttackFinished(normal)` | `subs.qc` | Resets the refire count and sets an attack cooldown outside nightmare difficulty. | `HuntTarget()`, attack selectors. |
| `SUB_CheckRefire(thinkst)` | `subs.qc` | Conditionally replaces `think` with an attack entry point at skill 3. | Grunt and Enforcer attack sequences. |
| `FireBullets(shotcount, dir, spread)` | `weapons.qc` | Performs multiple hitscan traces with shot spread. | `army_fire()` |
| `TraceAttack()`, `ClearMultiDamage()`, `AddMultiDamage()`, `ApplyMultiDamage()` | `weapons.qc` | Process shot traces and accumulate and submit damage. | `FireBullets()` and its helpers. |
| `LightningDamage(p1, p2, from, damage)` | `weapons.qc` | Performs lightning damage traces. | `CastLightning()` |
| `launch_spike(org, dir)`, `spike_touch()` | `weapons.qc` | Create and handle contact with a spike projectile. | Scrag and Death Knight projectile logic. |

The monster-specific selectors dispatched by `CheckAnyAttack()` are `SoldierCheckAttack()`, `OgreCheckAttack()`, and `ShamCheckAttack()` in `fight.qc`, `DemonCheckAttack()` in `demon.qc`, `DogCheckAttack()` in `dog.qc`, and `WizardCheckAttack()` in `wizard.qc`. The generic `CheckAttack()` calls `knight_attack()` in `fight.qc` for the Knight. See [*Appendix A. Monster Reference*](appendix_a_monster_reference.md) for references to the individual monster chapters.

### Damage, Pain, and Death

See [*Taking Damage and Feeling Pain*](../anatomy_of_a_monster/taking_damage_and_feeling_pain.md), [*Dying*](../anatomy_of_a_monster/dying.md), and [*The Ogre: Throwing a Grenade*](../beyond_the_knight/the_ogre_throwing_a_grenade.md).

| Function | Source | Purpose | Callers or Users |
| --- | --- | --- | --- |
| `CanDamage(targ, inflictor)` | `combat.qc` | Tests whether damage can reach an entity. | `ai_melee_side()`, `T_RadiusDamage()` |
| `T_Damage(targ, inflictor, attacker, damage)` | `combat.qc` | Processes damage, fatal damage, changes of enemy, and pain callbacks. | Melee, hitscan, and projectile attacks. |
| `T_RadiusDamage(inflictor, attacker, damage, ignore)` | `combat.qc` | Applies distance-dependent damage to eligible surrounding entities. | `OgreGrenadeExplode()`, `ShalMissileTouch()` |
| `Killed(targ, attacker)` | `combat.qc` | Processes fatal damage and invokes the death callback. | `T_Damage()` |
| `monster_death_use()` | `monsters.qc` | Clears flying and swimming flags and processes death target activation. | `Killed()` |
| `ai_forward(dist)`, `ai_back(dist)` | `ai.qc` | Attempt forward or backward movement. | Pain and death state functions. |
| `ai_pain(dist)`, `ai_painforward(dist)` | `ai.qc` | Attempt movement during pain behavior. | Pain state functions. |
| `ThrowHead(gibname, dm)`, `ThrowGib(gibname, dm)` | `player.qc` | Reuse the original entity as a head or create a separate gib. | Monster death callbacks. |
| `DropBackpack()` | `items.qc` | Creates a dropped backpack. | Grunt, Ogre, and Enforcer death sequences. |

### Shared Callback Utilities

See [*Thinking, Time and Animation*](../the_foundations/thinking_time_and_animation.md) and [*Dying*](../anatomy_of_a_monster/dying.md). These functions are defined in `subs.qc`.

| Function | Purpose | Callers or Users |
| --- | --- | --- |
| `SUB_Null()` | Performs no operation. | `Killed()` (registered in `touch`). |
| `SUB_Remove()` | Removes `self`. | Scheduled by gib and projectile logic. |
| `SUB_UseTargets()`, `DelayThink()` | Process target activation, including deferred activation. | `monster_death_use()`; deferred execution. |

## Engine Built-In Functions

These functions are declared in `defs.qc` and implemented by the engine. Their numeric identifiers map to implementations through `pr_cmds.c`. See [*Creating and Starting a Monster*](../anatomy_of_a_monster/creating_and_starting_a_monster.md), [*Finding an Enemy*](../anatomy_of_a_monster/finding_an_enemy.md), and [*Running and Chasing*](../anatomy_of_a_monster/running_and_chasing.md).

| Built-In | Engine Implementation | Purpose |
| --- | --- | --- |
| `walkmove(yaw, dist)` | `pr_cmds.c: PF_walkmove` | Attempts movement in a specified direction; returns success. |
| `movetogoal(step)` | `sv_move.c: SV_MoveToGoal` | Attempts goal-directed movement. |
| `ChangeYaw()` | `pr_cmds.c: PF_changeyaw` | Turns toward desired yaw, limited by yaw speed. |
| `droptofloor()` | `pr_cmds.c: PF_droptofloor` | Attempts floor placement. |
| `checkbottom(e)` | `pr_cmds.c: PF_checkbottom` | Tests floor support. |
| `traceline(v1, v2, nomonsters, forent)` | `pr_cmds.c: PF_traceline` | Performs a line trace and sets shared trace results. |
| `checkclient()` | `pr_cmds.c: PF_checkclient` | Supplies a player candidate subject to the engine's PVS test. |
| `find(start, fld, match)` | `pr_cmds.c: PF_Find` | Searches entities by string-valued field. |
| `findradius(org, rad)` | `pr_cmds.c: PF_findradius` | Returns a chain of eligible entities within a radius. |
| `setorigin()`, `setmodel()`, `setsize()` | `pr_cmds.c` | Set entity position, model, and bounding box, updating spatial linkage. |
| `spawn()`, `remove()` | `pr_cmds.c` | Allocate and remove entities. |
| `precache_model()`, `precache_sound()` | `pr_cmds.c` | Precache model and sound resources. |
| `makevectors(ang)` | `pr_cmds.c: PF_makevectors` | Sets the shared forward, right, and up vectors. |
| `normalize()`, `vlen()`, `vectoyaw()` | `pr_cmds.c` | Normalize a vector, calculate its length, or obtain its yaw. |
| `random()` | `pr_cmds.c: PF_random` | Supplies pseudorandom values for timing, damage, and decisions. |
| `sound()` | `pr_cmds.c: PF_sound` | Requests sound playback. |

`ChangeYaw()` is a built-in function; the QuakeC implementation in `ai.qc` is commented out. `droptofloor()` is called without arguments during monster startup, despite its two-parameter declaration in `defs.qc`.

## Entity Fields

Unless otherwise indicated, these entity fields are declared in `defs.qc`. Related fields of the same type are grouped together. See [*Entities and the Game World*](../the_foundations/entities_and_the_game_world.md) and the behavior chapters for their detailed use.

### Callbacks and Thinking

| Field | Type | Purpose and Principal Users |
| --- | --- | --- |
| `th_stand`, `th_walk`, `th_run` | `void()` | Standing, walking, and running behavior callbacks; assigned during spawning, used by startup and shared monster AI. |
| `th_melee`, `th_missile` | `void()` | Attack behavior callbacks; used by attack selectors and pending attack logic. |
| `th_pain` | `void(entity, float)` | Pain callback; invoked by `T_Damage()`. |
| `th_die` | `void()` | Death callback; invoked by `Killed()`. |
| `think` | `void()` | Scheduled function; assigned by state functions and other game code, invoked by the engine. |
| `nextthink` | `float` | Scheduled think time; paired with `think`. |
| `frame` | `float` | Selected animation frame; set by state functions. |
| `touch`, `use` | `void()` | Contact and activation callbacks; assigned by entity initialization and behavior functions. |

See [*Thinking, Time and Animation*](../the_foundations/thinking_time_and_animation.md) for scheduled execution and default continuations.

### Physical Properties

| Field | Type | Purpose and Principal Users |
| --- | --- | --- |
| `classname`, `model` | `string` | Entity kind and assigned model; used by spawn functions, `SightSound()`, and attack selection. |
| `origin`, `angles` | `vector` | Position and orientation; used by perception and movement. |
| `velocity`, `avelocity` | `vector` | Linear and angular velocity; used by leap, projectile, and gib physics. |
| `ideal_yaw`, `yaw_speed` | `float` | Desired yaw and turning limit; used by `ChangeYaw()` and engine movement. |
| `mins`, `maxs` | `vector` | Bounding box extents relative to origin; established by `setsize()`. |
| `absmin`, `absmax` | `vector` | Absolute spatial extents; maintained by engine spatial linkage. |
| `view_ofs` | `vector` | View offset; used by `range()` and `visible()`. |
| `movetype`, `solid`, `flags` | `float` | Movement type, solidity, and entity flags; used by game code and engine physics. |
| `groundentity` | `entity` | Entity supporting a grounded entity; maintained by engine movement. |

### Enemies, Movement Goals, and Activation

| Field | Type | Purpose and Principal Users |
| --- | --- | --- |
| `enemy` | `entity` | Current enemy; assigned by `FindTarget()`, `monster_use()`, and `T_Damage()`. |
| `oldenemy` | `entity` | Previous enemy; retained by `T_Damage()` and restored by `ai_run()`. |
| `goalentity` | `entity` | Current movement goal; used by `movetogoal()`. |
| `movetarget` | `entity` | Current movement target; used by startup, `t_movetarget()`, and `ai_run()`. |
| `target`, `targetname` | `string` | Named entity relationships used for patrol routes and target activation. |
| `owner` | `entity` | Associated owner, such as the monster launching a projectile. |
| `chain` | `entity` | Links results of `findradius()`; followed by `T_RadiusDamage()`. |
| `spawnflags` | `float` | Map configuration bits; tested by `FindTarget()` and monster-specific code. |
| `delay` | `float` | Target activation delay; read by `SUB_UseTargets()`. |

### Deadlines and Combat State

| Field | Type | Purpose and Principal Users |
| --- | --- | --- |
| `pausetime` | `float` | Pause deadline; tested by `ai_stand()`. |
| `show_hostile` | `float` | Hostility deadline; tested by `FindTarget()`. |
| `search_time` | `float` | Search deadline for additional cooperative target acquisition attempts; used by `ai_run()`. |
| `attack_finished` | `float` | Attack cooldown deadline; set by `SUB_AttackFinished()` and tested by attack selectors. |
| `pain_finished` | `float` | Pain deadline; used by pain callbacks and `T_Damage()`. |
| `attack_state` | `float` | Attack or movement mode; used by attack selectors and `ai_run()`. |
| `lefty` | `float` | Side selected for strafing; used by `ai_run_slide()`. |
| `cnt` | `float` | Miscellaneous counter, including refire count in `SUB_CheckRefire()`. |
| `inpain` | `float` | Zombie pain handling status; declared in `zombie.qc`. |
| `health`, `takedamage` | `float` | Current health and damage eligibility; used by `T_Damage()`, `Killed()`, and shared monster AI. |
| `items` | `float` | Item flags; tested for invisibility by `FindTarget()` and `monster_use()`. |

The deadlines are absolute game-time values. `attack_state` does not represent all high-level behaviors.

## Shared Global Variables

These variables are shared by the game code rather than stored on individual entities. See [*A Little QuakeC*](../the_foundations/a_little_quakec.md), [*Finding an Enemy*](../anatomy_of_a_monster/finding_an_enemy.md), [*Waking Up and Hunting*](../anatomy_of_a_monster/waking_up_and_hunting.md), and [*Running and Chasing*](../anatomy_of_a_monster/running_and_chasing.md).

| Global | Type | Source | Purpose or Users |
| --- | --- | --- | --- |
| `self`, `other`, `world` | `entity` | `defs.qc` | Entity context and world entity reference. |
| `time` | `float` | `defs.qc` | Current game time; used in scheduling and deadline tests. |
| `activator` | `entity` | `defs.qc` | Entity responsible for activation; used by `monster_use()` and `SUB_UseTargets()`. |
| `sight_entity`, `sight_entity_time` | `entity`, `float` | `ai.qc` | Shared sight signal; established by `FoundTarget()`, read by `FindTarget()`. |
| `enemy_vis`, `enemy_infront`, `enemy_range`, `enemy_yaw` | `float` | `fight.qc` | Enemy-related calculations established by `ai_run()`; `enemy_infront` has no active reader. |
| `movedist` | `float` | `defs.qc` | Requested movement distance; read by `ai_run_slide()`. |
| `v_forward`, `v_right`, `v_up` | `vector` | `defs.qc` | Direction vectors set by `makevectors()`. |
| `trace_fraction`, `trace_inopen`, `trace_inwater` | `float` | `defs.qc` | Trace fraction and contents results; tested by visibility and attack logic. |
| `trace_ent`, `trace_endpos` | `entity`, `vector` | `defs.qc` | Encountered entity and trace ending position; used by attack logic. |
| `newmis` | `entity` | `defs.qc` | Reference used during spike projectile creation. |
| `multi_ent`, `multi_damage` | `entity`, `float` | `weapons.qc` | Entity and damage associated with the current damage accumulation. |
| `skill`, `coop`, `deathmatch` | `float` | `defs.qc` | Game settings used by startup, pursuit, and combat logic. |
| `total_monsters`, `killed_monsters` | `float` | `defs.qc` | Monster accounting; updated by startup functions and `Killed()`. |

## Constants and Flags

Unless otherwise indicated, the named values below are declared in `defs.qc`. Values stored in `flags` and `spawnflags` are bit flags; movement types, solidity values, range categories, and attack states are selected values.

| Identifier | Value | Meaning |
| --- | --- | --- |
| `FL_FLY`, `FL_SWIM` | `1`, `2` | Flying and swimming movement treatment. |
| `FL_CLIENT`, `FL_MONSTER` | `8`, `32` | Client and monster entities. |
| `FL_NOTARGET` | `128` | Exclusion from applicable target acquisition. |
| `FL_ONGROUND`, `FL_PARTIALGROUND` | `512`, `1024` | Grounded status and partial floor support. |
| `MOVETYPE_NONE` | `0` | No ordinary physics movement. |
| `MOVETYPE_STEP` | `4` | Ordinary monster movement and physics. |
| `MOVETYPE_FLY`, `MOVETYPE_TOSS` | `5`, `6` | Velocity-based movement without and with gravity. |
| `MOVETYPE_FLYMISSILE` | `9` | Flying projectile movement. |
| `MOVETYPE_BOUNCE` | `10` | Gravity and bouncing collision response. |
| `SOLID_NOT`, `SOLID_TRIGGER` | `0`, `1` | Non-solid entity and non-blocking trigger. |
| `SOLID_BBOX`, `SOLID_SLIDEBOX`, `SOLID_BSP` | `2`, `3`, `4` | Bounding box, ordinary monster, and brush-model solidity. |
| `RANGE_MELEE` | `0` | Viewing-position distance less than 120. |
| `RANGE_NEAR` | `1` | Distance from 120 to less than 500. |
| `RANGE_MID` | `2` | Distance from 500 to less than 1000. |
| `RANGE_FAR` | `3` | Distance of 1000 or greater. |
| `AS_STRAIGHT`, `AS_SLIDING` | `1`, `2` | Ordinary pursuit and sideways movement modes. |
| `AS_MELEE`, `AS_MISSILE` | `3`, `4` | Pending melee and missile attacks. |
| `DAMAGE_NO`, `DAMAGE_YES`, `DAMAGE_AIM` | `0`, `1`, `2` | Damage eligibility and applicable automatic aiming treatment. |
| `IT_INVISIBILITY` | `524288` | Invisibility item flag. |
| `VEC_HULL_MIN`, `VEC_HULL_MAX` | `'-16 -16 -24'`, `'16 16 32'` | Smaller standard bounding box. |
| `VEC_HULL2_MIN`, `VEC_HULL2_MAX` | `'-32 -32 -24'`, `'32 32 64'` | Larger standard bounding box. |
| `self.spawnflags & 3` | Mask `3` | Suppresses use of the shared sight signal in `FindTarget()` (`ai.qc`). |
| `SPAWN_CRUCIFIED` | `1` | Crucified Zombie configuration (`zombie.qc`). |

Range distances are in game-world units and do not establish melee reach. Spawnflag meanings depend on the entity classname.

## Engine Implementation Reference

The following engine implementation locations support [*Thinking, Time and Animation*](../the_foundations/thinking_time_and_animation.md), [*Running and Chasing*](../anatomy_of_a_monster/running_and_chasing.md), and [*The Fiend: Leaping at the Player*](../beyond_the_knight/the_fiend_leaping_at_the_player.md). They are not separate QuakeC built-ins.

| Function or Operation | Source | Purpose |
| --- | --- | --- |
| `PR_ExecuteProgram()`, `OP_STATE` | `pr_exec.c` | Execute QuakeC instructions; the state operation selects a frame and schedules the default continuation. |
| `SV_RunThink()` | `sv_phys.c` | Invokes a scheduled function when due. |
| `SV_Physics_Step()`, `SV_Physics_Toss()` | `sv_phys.c` | Process step movement and velocity-based physics. |
| `SV_Impact()` | `sv_phys.c` | Invokes applicable collision touch callbacks. |
| `SV_movestep()`, `SV_CheckBottom()` | `sv_move.c` | Attempt movement steps and examine floor support. |
| `SV_StepDirection()`, `SV_NewChaseDir()` | `sv_move.c` | Attempt movement in a specified direction and perform local directional search. |
| `SV_LinkEdict()`, `SV_TouchLinks()` | `world.c` | Update spatial linkage and process trigger contact. |

## Summary

Monster-specific code combines shared QuakeC functions with engine services. Entity fields retain runtime state, while shared global variables provide execution context and intermediate results. Use the source locations and chapter references to trace these mechanisms in individual monsters.
