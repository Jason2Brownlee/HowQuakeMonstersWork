---
title: "Anatomy of a Monster"
weight: 70
params:
  bookCollapseSection: true
---

# Anatomy of a Monster

In this part, we investigate the implementation of a complete monster in the original Quake. We follow the Knight from its creation as an entity in the game world through standing, walking, detecting an enemy, pursuing, attacking, responding to damage, and eventually dying.

Our objective is not simply to understand the Knight. It is to understand the mechanisms through which Quake implements monster behavior.

## The Knight as a Case Study

The Knight is a relatively simple walking melee monster. It uses much of the shared monster AI and game logic found in Quake, without requiring us to first understand projectile attacks, hitscan weapons, flying, swimming, or specialized movement behaviors.

This makes it a useful starting point for investigating how monsters work.

We will examine the Knight-specific implementation in `knight.qc`, follow its calls into shared QuakeC functions, and investigate the engine implementation where necessary to understand the services on which the game code depends.

Throughout the investigation, we will distinguish three cooperating parts of the implementation:

- Monster-specific code that establishes the properties, animation sequences, and particular behaviors of a monster.
- Shared monster AI and game logic that implement common operations such as target acquisition, pursuit, attack selection, and damage processing.
- Engine services that execute scheduled functions, perform movement and collision-related operations, and simulate the physical game world.

Understanding how these parts cooperate is central to understanding how a Quake monster works.

## Organization of the Investigation

The chapters are organized roughly according to the lifecycle of a monster and the activities it performs during an encounter.

We begin by examining how a monster is initialized and begins executing game logic. We then investigate its ordinary behaviors, how it acquires an enemy, how it pursues and attacks that enemy, and how it responds to damage and death.

This is the order of our investigation, not a fixed sequence of events in the game. Monsters may repeat behaviors, change enemies, interrupt attacks, and respond to events at different points during an encounter.

Each chapter concentrates on a particular behavior or mechanism. Where a behavior depends on shared functions examined elsewhere, we explain their immediate responsibilities and refer to the chapters in which their implementations are investigated.

## A Guide to the Chapters

The following table identifies the principal functions and mechanisms examined in each chapter. It can also be used as a reference when investigating the implementation of another monster.

| Chapter | Principal Functions and Mechanisms |
|---|---|
| Meet the Knight | Monster-specific code, behavior sequences, state functions, and behavior callbacks |
| Creating and Starting a Monster | `monster_knight()`, `walkmonster_start()`, `walkmonster_start_go()`, `monster_use()` |
| Standing Idle | `ai_stand()`, pause deadlines |
| Walking and Patrolling | `ai_walk()`, `path_corner()`, `movetarget_f()`, `t_movetarget()` |
| Finding an Enemy | `FindTarget()`, `checkclient()`, `range()`, `visible()`, `infront()` |
| Waking Up and Hunting | `FoundTarget()`, `SightSound()`, `HuntTarget()`, `SUB_AttackFinished()` |
| Running and Chasing | `ai_run()`, `ChangeYaw()`, `movetogoal()`, `walkmove()`, and the underlying engine movement operations |
| Deciding to Attack | `CheckAnyAttack()`, `CheckAttack()`, `knight_attack()` |
| Swinging a Sword | `ai_face()`, `ai_charge()`, `ai_melee()`, `ai_charge_side()`, `ai_melee_side()`, `CanDamage()` |
| Taking Damage and Feeling Pain | `T_Damage()`, `knight_pain()`, `ai_painforward()` |
| Dying | `Killed()`, `monster_death_use()`, `knight_die()`, `ThrowHead()`, `ThrowGib()`, `VelocityForDamage()` |
| The Complete Knight | Monster lifecycle, behavioral state, and a reference to the shared implementation |

The final chapter brings these mechanisms together, examining how the Knight's behavior emerges from the cooperation of state functions, scheduled thinking, shared monster AI, entity fields, and event-driven execution.

## Beyond the Knight

Many of the mechanisms examined in this part are not specific to the Knight. Other monsters use the same initialization functions, perception tests, movement operations, and damage-processing logic. They differ in the properties they establish, the behaviors they implement, and the decisions they make.

By understanding the Knight in detail, we establish a foundation for investigating those differences without having to examine the entire monster implementation again.

By the end of this part, we should be able to read the implementation of another Quake monster, recognize the mechanisms it shares with the Knight, and identify the additional code that gives it its distinctive behavior.