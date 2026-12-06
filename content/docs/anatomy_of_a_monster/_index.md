---
title: "Anatomy of a Monster"
weight: 70
params:
  bookCollapseSection: true
---

# Anatomy of a Monster

In this part, we investigate the Knight from creation to death. We follow its implementation through the original QuakeC source code and into the engine where necessary, developing an understanding of the shared mechanisms used by Quake's monsters.


Each important shared function has one chapter in which it is reproduced and explained comprehensively.

| Chapter                         | Primary functions and mechanisms                                                                      |
| ------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Creating and Starting a Monster | `monster_knight()`, `walkmonster_start()`, `walkmonster_start_go()`, `monster_use()`                  |
| Standing Idle                   | `ai_stand()`                                                                                          |
| Walking and Patrolling          | `ai_walk()`, `path_corner()`, `t_movetarget()`                                                        |
| Finding an Enemy                | `FindTarget()`, `checkclient()`, `range()`, `visible()`, `infront()`                                  |
| Waking Up and Hunting           | `FoundTarget()`, `SightSound()`, `HuntTarget()`, `SUB_AttackFinished()`                               |
| Running and Chasing             | `ai_run()`, `ChangeYaw()`, `movetogoal()` and underlying movement algorithms                          |
| Deciding to Attack              | `CheckAnyAttack()`, `CheckAttack()`, `knight_attack()`                                                |
| Swinging a Sword                | `ai_face()`, `ai_charge()`, `ai_melee()`, `ai_charge_side()`, `ai_melee_side()`, `CanDamage()`        |
| Taking Damage and Feeling Pain  | `T_Damage()`, `knight_pain()`, `ai_painforward()`                                                     |
| Dying                           | `Killed()`, `monster_death_use()`, `knight_die()`, `ThrowHead()`, `ThrowGib()`, `VelocityForDamage()` |
