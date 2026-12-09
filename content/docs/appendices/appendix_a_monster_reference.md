---
title: "Appendix A. Monster Reference"
weight: 10
---

# Appendix A. Monster Reference

This appendix lists the 15 monster types implemented in the QuakeC source. It identifies their classnames, source files, movement types, behavior callbacks, attack selectors, and distinguishing implementation mechanisms.

The tables describe the ordinary initialization of each monster unless otherwise noted. A dash indicates that a callback is not registered or that a shared mechanism is not used. Function names identify behavior entry points or other functions, not necessarily individual state functions.

## Monster Inventory

Each classname identifies the corresponding spawn function. For example, `monster_knight` identifies the Knight's spawn function in `knight.qc`.

*Table: Monster names, classnames, principal source files, and initial health.*

| Monster | Classname | Source File | Health |
|---|---|---|---:|
| Chthon | `monster_boss` | `boss.qc` | 1 or 3 |
| Death Knight | `monster_hell_knight` | `hknight.qc` | 250 |
| Enforcer | `monster_enforcer` | `enforcer.qc` | 80 |
| Fiend | `monster_demon1` | `demon.qc` | 300 |
| Grunt | `monster_army` | `soldier.qc` | 30 |
| Knight | `monster_knight` | `knight.qc` | 75 |
| Ogre | `monster_ogre` | `ogre.qc` | 200 |
| Rotfish | `monster_fish` | `fish.qc` | 25 |
| Rottweiler | `monster_dog` | `dog.qc` | 25 |
| Scrag | `monster_wizard` | `wizard.qc` | 80 |
| Shambler | `monster_shambler` | `shambler.qc` | 600 |
| Shub-Niggurath | `monster_oldone` | `oldone.qc` | 40000 |
| Spawn | `monster_tarbaby` | `tarbaby.qc` | 80 |
| Vore | `monster_shalrath` | `shalrath.qc` | 400 |
| Zombie | `monster_zombie` | `zombie.qc` | 60 |

All 15 monster types use `MOVETYPE_STEP` during or following initialization. Flying and swimming monsters are distinguished by entity flags rather than different movement types.

- Walking monsters: Death Knight, Enforcer, Fiend, Grunt, Knight, Ogre, Rottweiler, Shambler, Spawn, Vore, and Zombie use `walkmonster_start()`.
- Flying monsters: Scrag uses `flymonster_start()`. Deferred initialization establishes `FL_FLY`.
- Swimming monsters: Rotfish uses `swimmonster_start()`. Deferred initialization establishes `FL_SWIM`.
- Boss monsters: Chthon and Shub-Niggurath use their own initialization code.

Exceptions:

- Chthon receives its movement type and health in `boss_awake()`. Health is 1 on easy difficulty and 3 otherwise.
- Spawn changes its movement type to `MOVETYPE_BOUNCE` during its jumping behavior.
- Vore schedules `walkmonster_start()` instead of calling it immediately, introducing an additional stage of deferred initialization. This discrepancy was also identified in the [Quake Info Pool bug list](https://www.quake-info-pool.net/q1/bugs.htm).[^vore-start]
- Crucified Zombies use `MOVETYPE_NONE` and bypass shared monster initialization.

The shared initialization functions are examined in [*Creating and Starting a Monster*](../anatomy_of_a_monster/creating_and_starting_a_monster.md), [*The Scrag: Flying and Strafing*](../beyond_the_knight/the_scrag_flying_and_strafing.md), and [*Unusual Monsters*](../understanding_the_bigger_picture/unusual_monsters.md).

## Standing, Walking and Running

The following table identifies the functions assigned to the standing, walking, and running behavior callbacks in each monster's spawn function. These assignments also apply to the flying and swimming monsters.

*Table: Standing, walking, and running behavior callbacks.*

| Monster | `th_stand` | `th_walk` | `th_run` |
|---|---|---|---|
| Chthon | — | — | — |
| Death Knight | `hknight_stand1` | `hknight_walk1` | `hknight_run1` |
| Enforcer | `enf_stand1` | `enf_walk1` | `enf_run1` |
| Fiend | `demon1_stand1` | `demon1_walk1` | `demon1_run1` |
| Grunt | `army_stand1` | `army_walk1` | `army_run1` |
| Knight | `knight_stand1` | `knight_walk1` | `knight_run1` |
| Ogre | `ogre_stand1` | `ogre_walk1` | `ogre_run1` |
| Rotfish | `f_stand1` | `f_walk1` | `f_run1` |
| Rottweiler | `dog_stand1` | `dog_walk1` | `dog_run1` |
| Scrag | `wiz_stand1` | `wiz_walk1` | `wiz_run1` |
| Shambler | `sham_stand1` | `sham_walk1` | `sham_run1` |
| Shub-Niggurath | — | — | — |
| Spawn | `tbaby_stand1` | `tbaby_walk1` | `tbaby_run1` |
| Vore | `shal_stand` | `shal_walk1` | `shal_run1` |
| Zombie | `zombie_stand1` | `zombie_walk1` | `zombie_run1` |

Chthon begins its behavior through its use callback, `boss_awake()`. Shub-Niggurath's spawn function schedules `old_idle1()` directly.

See [*Standing Idle*](../anatomy_of_a_monster/standing_idle.md), [*Walking and Patrolling*](../anatomy_of_a_monster/walking_and_patrolling.md), [*Running and Chasing*](../anatomy_of_a_monster/running_and_chasing.md), and [*Boss Monsters*](../understanding_the_bigger_picture/boss_monsters.md).

## Attack Selection and Attack Callbacks

The shared monster AI function `CheckAnyAttack()` in `ai.qc` selects an attack selector according to the monster's classname. The table identifies these selectors and the registered attack behavior callbacks.

*Table: Attack selectors and melee and missile behavior callbacks.*

| Monster | Attack Selector | `th_melee` | `th_missile` |
|---|---|---|---|
| Chthon | Custom | — | — |
| Death Knight | `CheckAttack` | `hknight_melee` | `hknight_magicc1` |
| Enforcer | `CheckAttack` | — | `enf_atk1` |
| Fiend | `DemonCheckAttack` | `Demon_MeleeAttack` | `demon1_jump1` |
| Grunt | `SoldierCheckAttack` | — | `army_atk1` |
| Knight | `CheckAttack` | `knight_atk1` | — |
| Ogre | `OgreCheckAttack` | `ogre_melee` | `ogre_nail1` |
| Rotfish | `CheckAttack` | `f_attack1` | — |
| Rottweiler | `DogCheckAttack` | `dog_atta1` | `dog_leap1` |
| Scrag | `WizardCheckAttack` | — | `Wiz_Missile` |
| Shambler | `ShamCheckAttack` | `sham_melee` | `sham_magic1` |
| Shub-Niggurath | — | — | — |
| Spawn | `CheckAttack` | `tbaby_jump1` | `tbaby_jump1` |
| Vore | `CheckAttack` | — | `shal_attack1` |
| Zombie | `CheckAttack` | — | `zombie_missile` |

`CheckAttack()`, `SoldierCheckAttack()`, `OgreCheckAttack()`, and `ShamCheckAttack()` are defined in `fight.qc`. The remaining named selectors are defined in the corresponding monster files.

Exceptions and additional selection logic:

- Chthon initiates its attack sequence through a scheduled continuation from `boss_rise17()` to `boss_missile1()`, rather than using `CheckAnyAttack()`.
- Death Knight also calls `CheckForCharge()` from `hknight_run1()`.
- For the Knight, `CheckAttack()` calls `knight_attack()` instead of invoking `th_melee` directly.
- Spawn registers the same function for both attack callbacks.

The missile behavior callback does not necessarily initiate a projectile attack. For example, the Grunt performs a hitscan attack and the Fiend performs a leap attack.

See [*Deciding to Attack*](../anatomy_of_a_monster/deciding_to_attack.md) and the monster-specific chapters identified under [*Attack Types and Distinguishing Mechanisms*](#attack-types-and-distinguishing-mechanisms) below.

## Pain and Death

The pain and death callbacks are registered in the monster's spawn function. A death callback may reference either an ordinary function or a state function.

*Table: Pain and death behavior callbacks.*

| Monster | `th_pain` | `th_die` |
|---|---|---|
| Chthon | — | — |
| Death Knight | `hknight_pain` | `hknight_die` |
| Enforcer | `enf_pain` | `enf_die` |
| Fiend | `demon1_pain` | `demon_die` |
| Grunt | `army_pain` | `army_die` |
| Knight | `knight_pain` | `knight_die` |
| Ogre | `ogre_pain` | `ogre_die` |
| Rotfish | `fish_pain` | `f_death1` |
| Rottweiler | `dog_pain` | `dog_die` |
| Scrag | `Wiz_Pain` | `wiz_die` |
| Shambler | `sham_pain` | `sham_die` |
| Shub-Niggurath | — | `finale_1` |
| Spawn | — | `tbaby_die1` |
| Vore | `shalrath_pain` | `shalrath_die` |
| Zombie | `zombie_pain` | `zombie_die` |

Chthon's pain and death behaviors are initiated by `lightning_use()` in `boss.qc`. Shub-Niggurath's death callback initiates the finale.

See [*Taking Damage and Feeling Pain*](../anatomy_of_a_monster/taking_damage_and_feeling_pain.md), [*Dying*](../anatomy_of_a_monster/dying.md), [*The Zombie: Falling Down and Getting Up*](../beyond_the_knight/the_zombie_falling_down_and_getting_up.md), and [*Boss Monsters*](../understanding_the_bigger_picture/boss_monsters.md).

## Attack Types and Distinguishing Mechanisms

Use the following table to locate examples of particular implementation mechanisms and the chapters in which they are examined.

*Table: Monster attacks, distinguishing implementation mechanisms, and corresponding chapters.*

| Monster | Attack Types | Distinguishing Mechanisms | Chapters |
|---|---|---|---|
| Chthon | Lava projectiles | Use callback activation; scripted damage and death | [*Boss Monsters*](../understanding_the_bigger_picture/boss_monsters.md) |
| Death Knight | Sword attacks, including a charge; spike projectiles | Additional charge selection; projectile spread | [*Unusual Monsters*](../understanding_the_bigger_picture/unusual_monsters.md) |
| Enforcer | Laser projectiles | Projectile-based shooting; refire | [*Unusual Monsters*](../understanding_the_bigger_picture/unusual_monsters.md) |
| Fiend | Claws; leap | Velocity-based movement; contact damage | [*The Fiend: Leaping at the Player*](../beyond_the_knight/the_fiend_leaping_at_the_player.md) |
| Grunt | Hitscan shotgun | Probabilistic attack selection; shot spread; refire | [*The Grunt: Shooting at the Player*](../beyond_the_knight/the_grunt_shooting_at_the_player.md) |
| Knight | Standing and running sword attacks | Shared monster AI; distance-dependent attack choice | [*Deciding to Attack*](../anatomy_of_a_monster/deciding_to_attack.md); [*Swinging a Sword*](../anatomy_of_a_monster/swinging_a_sword.md) |
| Ogre | Chainsaw; grenades | Pending attacks; bouncing explosive projectiles | [*The Ogre: Choosing Between Attacks*](../beyond_the_knight/the_ogre_choosing_between_attacks.md); [*The Ogre: Throwing a Grenade*](../beyond_the_knight/the_ogre_throwing_a_grenade.md) |
| Rotfish | Bite | Swimming movement; repeated melee damage attempts | [*Unusual Monsters*](../understanding_the_bigger_picture/unusual_monsters.md) |
| Rottweiler | Bite; leap | Velocity-based movement; contact damage | [*The Fiend: Leaping at the Player*](../beyond_the_knight/the_fiend_leaping_at_the_player.md); [*Unusual Monsters*](../understanding_the_bigger_picture/unusual_monsters.md) |
| Scrag | Spike projectiles | Flying; strafing; deferred projectile creation | [*The Scrag: Flying and Strafing*](../beyond_the_knight/the_scrag_flying_and_strafing.md) |
| Shambler | Claws; lightning | Multiple melee attacks; reduced radius damage | [*The Shambler: Claws and Lightning*](../beyond_the_knight/the_shambler_claws_and_lightning.md) |
| Shub-Niggurath | None | Telefrag death; scripted finale | [*Boss Monsters*](../understanding_the_bigger_picture/boss_monsters.md) |
| Spawn | Jumping contact attacks | Bouncing movement; repeated jumping; explosive death | [*Unusual Monsters*](../understanding_the_bigger_picture/unusual_monsters.md) |
| Vore | Homing projectiles | Independently thinking projectile; direction updates | [*The Vore: Homing Projectiles*](../beyond_the_knight/the_vore_homing_projectiles.md) |
| Zombie | Thrown body parts | Health resetting; knockdown and recovery | [*The Zombie: Falling Down and Getting Up*](../beyond_the_knight/the_zombie_falling_down_and_getting_up.md) |

## Additional Classnames and Variants

### Ogre Marksman

`monster_ogre_marksman()` in `ogre.qc` invokes the ordinary Ogre spawn function:

```c
void() monster_ogre_marksman =
{
    monster_ogre ();
};
```

The entity receives the ordinary Ogre's callback assignments, but its classname remains `monster_ogre_marksman`. Consequently, `CheckAnyAttack()` selects the generic `CheckAttack()` rather than `OgreCheckAttack()` for this classname.

### Crucified Zombie

The `SPAWN_CRUCIFIED` spawn flag selects a variant of `monster_zombie`. The spawn function registers the ordinary Zombie's behavior callbacks, sets `movetype` to `MOVETYPE_NONE`, and invokes `zombie_cruc1()` instead of calling `walkmonster_start()`.

### Unimplemented Monsters

The classnames `monster_dragon` and `monster_vomit` appear in `ai.qc` and `client.qc`, but neither has a corresponding spawn function in the QuakeC source. They are not included in the monster inventory.

## Summary

The 15 monster types share much of their initialization, movement, and combat logic. Their registered behavior callbacks, attack-selection logic, and monster-specific behavior sequences account for many of their differences. The bosses use separate encounter logic rather than the ordinary monster lifecycle.

For a reference organized by shared functions and entity fields rather than by individual monsters, see [*Appendix B. Function and Field Reference*](appendix_b_function_and_field_reference.md).


[^vore-start]: Maddes, *Quake Bugs & Suggestions*, entry concerning the Shalrath spawn function's indirect invocation of `walkmonster_start()` — <https://www.quake-info-pool.net/q1/bugs.htm>.