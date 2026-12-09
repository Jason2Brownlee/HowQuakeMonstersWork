---
title: "The Source Code of Quake"
weight: 10
---

# The Source Code of Quake

When a monster notices the player, pursues them and attacks, several parts of Quake work together. The game code determines what the monster does, the engine performs operations such as movement and collision detection, and the game's models and sounds provide the visual and audible representation of its behavior.

The original source code allows us to investigate these mechanisms directly. In this chapter, we establish which source release we will study, explore the files responsible for monster behavior, and examine how the QuakeC compiler and the engine turn that source code into running game logic.

## The Release of Quake's Source Code

Id Software released the shareware version of Quake on June 22, 1996. Much of its gameplay logic was written in QuakeC, a C-like programming language developed for the game.

On July 25, 1996, id Software released the source code of the QuakeC compiler and the v1.01 game code. This enabled programmers to modify the rules and behavior of the game without access to the engine source. Updated versions of the game code followed later that year.

The engine and development tools were subsequently released under the GNU General Public License (GPL). The [Quake Official Archive](https://github.com/Jason2Brownlee/QuakeOfficialArchive)[^archive] documents these releases and preserves links to the original distribution files.

| Date | Archive | Contents |
|---|---|---|
| June 22, 1996 | `quake091.zip` | Initial shareware game release |
| July 25, 1996 | `qcc.zip`, `qcc.tar.gz` | QuakeC v1.01 and compiler source |
| September 13, 1996 | `q105beta.zip` | Game update including QuakeC source |
| October 2, 1996 | `progs106.zip` | QuakeC v1.06 source |
| December 21, 1999 | `q1source.zip` | Quake engine source under the GPL |
| May 9, 2000 | `q1tools_gpl.tgz` | Development tools and QuakeC v1.01 under the GPL |

*Table: Selected releases of Quake, its game code and engine source.*

## The Components of Quake

The source code of a monster is only one component of the game. To understand where its behavior is implemented, we distinguish the engine, game code, maps and assets.

The engine is implemented primarily in C and compiled into a native executable. It provides services such as rendering, sound playback, networking, physics, collision detection and execution of the game code.

The game code implements much of the logic specific to Quake, including monsters, weapons, items, damage processing and interactions with doors and triggers. It is written in QuakeC and compiled into a separate file named `progs.dat`.

Editable `.map` files are compiled into `.bsp` files containing information about the geometry and entities of a level. Maps specify which monsters are present and where they are placed, but the game code determines how they behave. We examine this relationship in [*Entities and the Game World*](entities_and_the_game_world.md).

Assets provide the appearance and sounds of the game. They include models (`.mdl`), sounds (`.wav`), textures and sprites (`.spr`). A monster's model contains its animation frames. We examine how monsters make resources available to the engine in [*Creating and Starting a Monster*](../anatomy_of_a_monster/creating_and_starting_a_monster.md).

![Compiled game code, maps and assets feed into the Quake engine, which produces the running game.](/figures/quake-components.svg)

*Figure: The components of Quake. The arrows represent how software and game data are used, rather than function calls.*

A QuakeC source archive contains the game logic, not a complete copy of Quake. The `v101qc` source directory contains `.qc` files and `progs.src`, but does not contain the engine, compiler, compiled `progs.dat`, original maps or monster models and sounds. The GPL release of the source code does not itself grant the same rights to the original game assets.

## The Source Code Used in This Book

Throughout this book, we study the official GPL release of QuakeC version 1.01. It was distributed in the `q1tools_gpl.tgz` archive in May 2000 and subsequently published on GitHub in the [Quake Tools repository](https://github.com/id-Software/Quake-Tools)[^tools] in 2012.

In the original GPL tools archive, the QuakeC game code is located in the `qcc/send/v101qc` directory. In the GitHub repository, it is located in [`qcc/v101qc`](https://github.com/id-Software/Quake-Tools/tree/master/qcc/v101qc)[^qc]. Throughout this book, QuakeC source filenames are given relative to the `v101qc` directory, regardless of which distribution is used.

This release provides a stable reference for examining an early implementation of the original game rather than a community-modified version. Changes between versions are examined separately in [*The Evolution of Quake's Monsters*](../understanding_the_bigger_picture/the_evolution_of_quake_s_monsters.md).

The original GPL tools archive also contains the QuakeC compiler, QCC. Its accompanying [documentation](https://github.com/id-Software/Quake-Tools/blob/master/qcc/readme.txt) describes the compiler and associated tools.[^qcc] We consult the compiler implementation where necessary to understand the relationship between the QuakeC source, the compiled game program, and the engine.

The source code is copyright id Software and licensed under the GNU GPL version 2 or later[^gpl]. See [*Copyright*](../copyright.md) for details.

The game code sometimes relies on operations whose implementation resides in the engine. For these operations, we consult the `WinQuake` directory of the official GPL engine release in `q1source.zip`. The source is also available in the [Quake engine repository](https://github.com/id-Software/Quake)[^engine].

Throughout this book, engine source filenames such as `pr_cmds.c` and `sv_phys.c` are relative to the `WinQuake` directory. We examine the standard Quake implementation, excluding conditional Quake II code and the separate QuakeWorld implementation.

The engine release dates from December 1999 and should not be mistaken for a matching snapshot of the engine from July 1996. We identify engine implementation details separately from those of the v1.01 game code.

## Exploring the Source Files

The `v101qc` directory contains 35 QuakeC (`.qc`) files. Of these, 31 are included in the compiled game program, comprising approximately 16,000 lines of source, including comments and blank lines. Only a subset of these files is central to understanding monsters.

For map-specific encounters, we also consult the original editable Quake map sources released by John Romero in October 2006.[^map-sources]

### The Compilation Specification: `progs.src`

The organization of the game code is apparent in `progs.src`, which specifies the compiler output and the ordered list of source files to compile. Here is the complete file:

```text
../progs.dat

defs.qc
subs.qc
fight.qc
ai.qc
combat.qc
items.qc
weapons.qc
world.qc
client.qc
player.qc
monsters.qc
doors.qc
buttons.qc
triggers.qc
plats.qc
misc.qc

ogre.qc
demon.qc
shambler.qc
knight.qc
soldier.qc
wizard.qc
dog.qc
zombie.qc
boss.qc

tarbaby.qc      // registered
hknight.qc      // registered
fish.qc         // registered
shalrath.qc     // registered
enforcer.qc     // registered
oldone.qc       // registered
```

The first line specifies the output file, `../progs.dat`. Common definitions and shared game logic appear near the beginning, followed by other gameplay implementations. The individual monster files are grouped toward the end.

These files are compiled into a single program rather than a collection of independent monster modules. Four other `.qc` files in the directory are not listed in `progs.src` and are not compiled into that program.

### Definitions: `defs.qc`

The `defs.qc` file contains declarations used throughout the game code, including global variables, entity fields, named constants and built-in functions. Some of these definitions establish the interface between the game code and the engine.

### Shared Monster Initialization: `monsters.qc`

The `monsters.qc` file implements common operations for starting, activating and handling the deaths of monsters. Walking, flying and swimming monsters use functions such as `walkmonster_start()`, `flymonster_start()` and `swimmonster_start()` to arrange their initialization.

The file also contains `monster_use()` and `monster_death_use()`, examined in [*Creating and Starting a Monster*](../anatomy_of_a_monster/creating_and_starting_a_monster.md) and [*Dying*](../anatomy_of_a_monster/dying.md).

### Shared Monster AI: `ai.qc`

The `ai.qc` file is a principal source of reusable monster behavior. It contains `ai_stand()`, `ai_walk()` and `ai_run()`, which implement common operations associated with standing, walking and running. It also contains target acquisition and hunting functions such as `FindTarget()`, `FoundTarget()` and `HuntTarget()`, along with `CheckAnyAttack()`, which dispatches attack-selection logic.

### Attack Logic: `fight.qc`

The `fight.qc` file contains both generic and monster-specific attack-selection logic, including `CheckAttack()`, `SoldierCheckAttack()` and `OgreCheckAttack()`. It also contains common attack operations, such as `ai_face()`, `ai_charge()` and `ai_melee()`.

We examine these functions in [*Deciding to Attack*](../anatomy_of_a_monster/deciding_to_attack.md) and [*Swinging a Sword*](../anatomy_of_a_monster/swinging_a_sword.md).

### Damage and Combat: `combat.qc`

The `combat.qc` file implements shared damage-processing logic, including `CanDamage()`, `T_Damage()`, `T_RadiusDamage()` and `Killed()`. These functions connect damage with its consequences, including monster-specific pain and death responses. We examine their implementations in [*Swinging a Sword*](../anatomy_of_a_monster/swinging_a_sword.md), [*Taking Damage and Feeling Pain*](../anatomy_of_a_monster/taking_damage_and_feeling_pain.md), [*Dying*](../anatomy_of_a_monster/dying.md), and [*The Ogre: Throwing a Grenade*](../beyond_the_knight/the_ogre_throwing_a_grenade.md).

### Common Utilities: `subs.qc`

The `subs.qc` file provides reusable functions for many kinds of entities. Examples relevant to monsters include `SUB_UseTargets()`, `SUB_AttackFinished()` and `SUB_CheckRefire()`. Other functions in this file support mechanisms such as the movement of doors and platforms.

### Individual Monster Source Files

Much of the code specific to each monster resides in a dedicated file. Such files typically contain animation frame declarations, state functions organized into behavior sequences, attack functions, pain and death callbacks, and a spawn function.

The names of the files do not always match the names of the monsters in the game.

| Monster | Source file |
|---|---|
| Death Knight | `hknight.qc` |
| Fiend | `demon.qc` |
| Grunt | `soldier.qc` |
| Knight | `knight.qc` |
| Ogre | `ogre.qc` |
| Scrag | `wizard.qc` |
| Shambler | `shambler.qc` |
| Vore | `shalrath.qc` |

*Table: Selected monsters and their principal source files.*

### Organization of the Monster Code

We distinguish monster-specific code from shared monster AI and other shared game logic. The distinction describes the responsibilities of the code rather than strict boundaries between files. Both `ai.qc` and `fight.qc`, for example, contain logic particular to individual types of monsters.

![QuakeC source files grouped into common definitions, monster-specific code, shared game logic and other game code, with representative filenames and responsibilities.](/figures/quakec-source-organization.svg)

*Figure: Conceptual organization of the QuakeC source files relevant to monsters. The groups represent principal responsibilities, not function calls or dependencies. Their boundaries are descriptive rather than enforced by the language.*

Other game code, such as `weapons.qc`, becomes relevant when investigating particular behaviors. We introduce those files when necessary rather than attempting to examine the entire game.

## Compiling and Executing the Game Code

The QuakeC source files are not executed directly by the engine. They are compiled into a file named `progs.dat` by the QuakeC compiler, QCC.

The compiler reads `progs.src`, which identifies the source files to compile and the name of the output file. The resulting program contains instructions implementing the game logic, together with information describing its functions, global variables, and entity fields.

Unlike the engine executable, `progs.dat` does not contain native machine instructions. It contains instructions intended for execution by an interpreter within the engine, commonly referred to as the QuakeC virtual machine (VM).

When the engine initializes a server for a map, it loads `progs.dat` into memory. This operation is performed by `PR_LoadProgs()` in the engine source file `pr_edict.c`. The engine checks that the compiled program is compatible with its implementation and makes the program available for execution. The original QuakeC source files are not required at runtime.

The engine executes individual QuakeC functions through `PR_ExecuteProgram()` in `pr_exec.c`. Rather than executing the game code as a standalone program, the engine invokes functions as needed. For example, it invokes functions to initialize entities loaded from a map, process scheduled game logic, and respond to events.

The game code can, in turn, request services provided by the engine through built-in functions such as `walkmove()`, `traceline()` and `sound()`. The engine and game code also share access to information representing the game world, including global variables and entity fields.

This separation makes it possible to modify a monster's behavior by changing its QuakeC implementation and compiling a compatible replacement `progs.dat`, without recompiling the engine or modifying the monster's model.

![QuakeC source files and progs.src are compiled by QCC into progs.dat. At runtime, the engine loads the program and uses maps and assets. Within the engine, the VM calls built-in functions, other engine code invokes QuakeC functions, and both access shared globals and entity fields.](/figures/quakec-compilation-runtime.svg)

*Figure: The relationship between QuakeC source files, compilation and runtime execution. The VM is part of the engine. Gray arrows indicate compilation or data use, blue arrows indicate immediate function calls, and undirected lines indicate access to shared information. This is a conceptual architecture diagram, not an execution trace.*

Most of our investigation concerns the QuakeC source files. When the implementation of a particular operation resides in the engine, we follow the code into the engine as necessary.

## Summary

To understand a monster's behavior, we follow the implementation through its monster-specific code, shared QuakeC functions and, when necessary, the engine. With this organization established, we can examine the small subset of the programming language needed to read monster implementations in [*A Little QuakeC*](a_little_quakec.md).

[^archive]: Quake Official Archive — <https://github.com/Jason2Brownlee/QuakeOfficialArchive>. See also QuakeC Code Releases — <https://github.com/maddes-b/QuakeC-releases>.
[^tools]: id Software, Quake Tools — <https://github.com/id-Software/Quake-Tools>.
[^qc]: id Software, QuakeC v1.01 — <https://github.com/id-Software/Quake-Tools/tree/master/qcc/v101qc>.
[^gpl]: GNU General Public License, version 2 — <https://www.gnu.org/licenses/old-licenses/gpl-2.0.html>.
[^engine]: id Software, Quake engine source — <https://github.com/id-Software/Quake>.
[^qcc]: John Carmack, QCC documentation (`qcc/readme.txt`) — <https://github.com/id-Software/Quake-Tools/blob/master/qcc/readme.txt>.
[^map-sources]: John Romero, *Quake Map Sources Released!*, October 11, 2006 — <https://rome.ro/news/2016/2/14/quake-map-sources-released>.

