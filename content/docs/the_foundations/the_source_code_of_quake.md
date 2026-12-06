---
title: "The Source Code of Quake"
weight: 10
---

# The Source Code of Quake

When a monster notices the player, pursues them and attacks, several parts of Quake work together. The game code determines what the monster does, the engine performs operations such as movement and collision detection, and the game's models and sounds provide the visual and audible representation of its behavior.

The original source code allows us to investigate these mechanisms directly. In this chapter, we establish which source release we will study, explore the files responsible for monster behavior, and examine how the QuakeC compiler and the engine turn that source code into running game logic.

## The Release of Quake's Source Code

Id Software released the shareware version of Quake on June 22, 1996. Much of its gameplay logic was written in QuakeC, a C-like programming language developed for the game. Unlike the C source code of the engine, QuakeC could be compiled separately into a program that the engine could execute.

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

The GPL releases are particularly useful for our investigation because they make the original implementation available under an explicit open-source license. We concentrate on one version of the game code rather than combining implementations from different releases. The changes between versions are a separate subject examined in *The Evolution of Quake's Monsters*.

## The Components of Quake

The source code of a monster is only one component of the game. To understand where its behavior is implemented, we distinguish the engine, game code, maps and assets.

The engine is implemented primarily in C and compiled into a native executable. It provides services such as rendering, sound playback, networking, physics, collision detection and execution of the game code.

The game code implements much of the logic specific to Quake, including monsters, weapons, items, damage processing and interactions with doors and triggers. It is written in QuakeC and compiled into a separate file named `progs.dat`.

Maps describe the environments in which gameplay occurs. Editable `.map` files are compiled into `.bsp` files containing information about the geometry and entities of a level. A map can specify which monsters are present and where they are placed, but the game code determines how they behave. We examine this relationship in *Entities and the Game World*.

Assets provide the appearance and sounds of the game. They include models (`.mdl`), sounds (`.wav`), textures and sprites (`.spr`). A monster's model contains its animation frames, while the game code selects frames and performs the operations associated with them. Similarly, the game code determines when to request playback of an existing sound. We examine how monsters make these resources available to the engine in *Creating and Starting a Monster*.

```mermaid
flowchart TD
    accTitle: Components of the running Quake game
    accDescr: Compiled game code, maps and assets are used by the engine to produce the running game.
    G["Game code<br/>progs.dat"]
    M["Maps<br/>Compiled levels"]
    A["Assets<br/>Models, sounds, textures"]
    E["Engine<br/>Executes game code and uses game data"]
    R["Running game"]
    G -->|Executed by| E
    M -->|Loaded by| E
    A -->|Used by| E
    E -->|Produces| R
```

*Figure: The components of Quake. The arrows represent how software and game data are used, rather than function calls.*

A QuakeC source archive contains the game logic, not a complete copy of Quake. The `v101qc` source directory contains `.qc` files and `progs.src`, but does not contain the engine, compiler, compiled `progs.dat`, original maps or monster models and sounds. The GPL release of the source code does not itself grant the same rights to the original game assets.

## The Source Code Used in This Book

Throughout this book, we study the official GPL release of QuakeC version 1.01. It was distributed in the `q1tools_gpl.tgz` archive in May 2000 and subsequently published on GitHub in the [Quake Tools repository](https://github.com/id-Software/Quake-Tools)[^tools] in 2012.

The game code is located in the `qcc/v101qc` directory[^qc]. This release provides a stable reference for examining an early implementation of the original game rather than a community-modified version.

The original GPL tools archive also contains the QuakeC compiler, QCC. We consult the compiler implementation where necessary to understand the relationship between the QuakeC source, the compiled game program and the engine.

The source files contain copyright and license notices. For example, the opening lines of the notice in `defs.qc` read:

```c
/*  Copyright (C) 1996-1997  Id Software, Inc.

    This program is free software; you can redistribute it and/or modify
    it under the terms of the GNU General Public License as published by
    the Free Software Foundation; either version 2 of the License, or
    (at your option) any later version.
```

The excerpt above is the beginning of the original notice, not the complete notice. The code is copyright id Software and licensed under version 2 of the GNU GPL or, at the recipient's option, a later version. The complete license is available from the [GNU Project](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html)[^gpl]. The book's copyright and license information describes the treatment of reproduced source code.

The game code sometimes relies on operations whose implementation resides in the engine. For these operations, we consult the official GPL engine release in `q1source.zip`, primarily the `WinQuake` directory. The source is also available in the [Quake engine repository](https://github.com/id-Software/Quake)[^engine]. The archive includes QuakeWorld code as well, which is not the base-game QuakeC implementation studied here.

The engine release dates from December 1999 and should not be mistaken for a matching snapshot of the engine from July 1996. We identify engine implementation details separately from those of the v1.01 game code.

## Exploring the Source Files

The `v101qc` directory contains 35 QuakeC (`.qc`) files. Of these, 31 are included in the compiled game program, comprising approximately 16,000 lines of source, including comments and blank lines. Only a subset of these files is central to understanding monsters.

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

tarbaby.qc		// registered
hknight.qc		// registered
fish.qc			// registered
shalrath.qc		// registered
enforcer.qc		// registered
oldone.qc		// registered
```

The first line specifies the output file, `../progs.dat`. Common definitions and shared game logic appear near the beginning, followed by other gameplay implementations. The individual monster files are grouped toward the end.

These files are compiled into a single program rather than a collection of independent monster modules. Four other `.qc` files in the directory are not listed in `progs.src` and are not compiled into that program.

### Definitions: `defs.qc`

The `defs.qc` file contains declarations used throughout the game code, including global variables, entity fields, named constants and built-in functions. Some of these definitions establish the interface between the game code and the engine.

For example, the following declarations identify global variables that we will encounter repeatedly when reading monster code:

```c
entity		self;
entity		other;
entity		world;
float		time;
float		frametime;
```

We examine the types and meaning of these variables in *A Little QuakeC*.

### Shared Monster Initialization: `monsters.qc`

The `monsters.qc` file implements common operations for starting, activating and handling the deaths of monsters. Walking, flying and swimming monsters use functions such as `walkmonster_start()`, `flymonster_start()` and `swimmonster_start()` to arrange their initialization.

The file also contains `monster_use()` and `monster_death_use()`, which participate in the interaction between monsters and other entities. We investigate these functions in *Creating and Starting a Monster* and *Dying*.

### Shared Monster AI: `ai.qc`

The `ai.qc` file is a principal source of reusable monster behavior. It contains `ai_stand()`, `ai_walk()` and `ai_run()`, which implement common operations associated with standing, walking and running. It also contains target acquisition and hunting functions such as `FindTarget()`, `FoundTarget()` and `HuntTarget()`, along with `CheckAnyAttack()`, which dispatches attack-selection logic.

Individual monster implementations use these functions as part of their behavior sequences. Understanding a monster therefore requires examining shared monster AI as well as its monster-specific code.

### Attack Logic: `fight.qc`

The `fight.qc` file contains both generic and monster-specific attack-selection logic, including `CheckAttack()`, `SoldierCheckAttack()` and `OgreCheckAttack()`. It also contains common attack operations, such as `ai_face()`, `ai_charge()` and `ai_melee()`.

Selecting an attack, performing an attack behavior sequence and delivering damage are distinct operations. We examine these relationships in *Deciding to Attack* and *Swinging a Sword*.

### Damage and Combat: `combat.qc`

The `combat.qc` file implements shared damage-processing logic, including `CanDamage()`, `T_Damage()`, `T_RadiusDamage()` and `Killed()`. These functions are used for interactions involving players, monsters and other entities.

Whereas `fight.qc` is largely concerned with monster attack selection and common attack operations, `combat.qc` connects damage with its consequences, including monster-specific pain and death responses. We examine this code in *Taking Damage and Feeling Pain* and *Dying*.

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

```mermaid
flowchart TD
    accTitle: Organization of the QuakeC source files relevant to monsters
    accDescr: Common definitions, individual monster implementations and shared game logic are grouped by their principal responsibilities within the game code.
    subgraph Q["QuakeC game code"]
        direction TB
        D["Common definitions<br/>defs.qc"]
        M["Monster-specific code<br/>ogre.qc, demon.qc, shambler.qc, ..."]
        I["Shared game logic<br/>monsters.qc — initialization and common events<br/>ai.qc — shared monster AI<br/>fight.qc — attack logic<br/>combat.qc — damage processing<br/>subs.qc — common utilities"]
        O["Other game code<br/>world.qc, weapons.qc, triggers.qc, ..."]
        D ~~~ M ~~~ I ~~~ O
    end
```

*Figure: Conceptual organization of the QuakeC source files relevant to monsters. The boxes group files by their principal responsibilities, not by function calls or dependencies. The boundaries are descriptive rather than enforced by the language.*

Other game code, such as `weapons.qc`, becomes relevant when investigating particular behaviors. We introduce those files when necessary rather than attempting to examine the entire game.

## Compiling the Game Code

The original QuakeC compiler, QCC, is a separate development tool. It reads `progs.src`, processes the specified source files in order and writes the resulting program to `progs.dat`. John Carmack describes this procedure in the [original QCC documentation](https://github.com/id-Software/Quake-Tools/blob/master/qcc/readme.txt)[^qcc].


### The Compiled Game Program

Unlike the native engine executable, `progs.dat` contains instructions intended for interpretation by the engine. It also contains information describing the structure of the program and the data required during its execution.

The format is defined in `pr_comp.h`, which exists in both the compiler and engine source. The `WriteData()` function in the compiler's `qcc.c` writes the compiled program as a binary file containing a header followed by six sections.

```mermaid
flowchart TD
    accTitle: Organization of the compiled game program
    accDescr: The progs.dat file contains a header followed by strings, statements, functions, global definitions, field definitions and global storage, in that order.
    subgraph P["progs.dat"]
        direction TB
        H["Header"]
        S["Strings"]
        I["Statements"]
        F["Functions"]
        G["Global definitions"]
        E["Field definitions"]
        V["Global storage"]
        H ~~~ S ~~~ I ~~~ F ~~~ G ~~~ E ~~~ V
    end
```

*Figure: The sections of `progs.dat` in the order written by the original QuakeC compiler. The relative sizes of the sections are not shown.*

The purpose of each section is summarized below.

| Section | Contents |
|---|---|
| Header | Format version, compatibility checksum, section offsets and counts, and the size of the entity field storage. |
| Strings | String literals, variable names, function names and source filenames. |
| Statements | Instructions executed by the virtual machine. |
| Functions | Function entry points, parameter and local variable information, names and source filenames. |
| Global definitions | Names, types and storage offsets of variables and other definitions. |
| Field definitions | Names, types and offsets of entity fields. |
| Global storage | Initial program values and storage used during execution. |

*Table: The contents of the compiled QuakeC program.*

Each compiled instruction is represented by a `dstatement_t` structure in `pr_comp.h`:

```c
typedef struct statement_s
{
	unsigned short	op;
	short	a,b,c;
} dstatement_t;
```

An instruction occupies eight bytes and consists of an opcode and three operand fields. Depending on the operation, these operands may identify locations in global storage or specify relative branch offsets. The compiler generates instructions for arithmetic, comparisons, assignments, function calls, entity field access and other operations.

The function table identifies where the instructions for each ordinary QuakeC function begin. A function reference is represented by an index into this table rather than a native machine-code address. The table also retains the name of each function, allowing the engine to locate a function by name when necessary.

The field definitions describe the structure of the game-code portion of an entity, rather than the contents of individual entities. They allow the engine to locate fields by name and determine how much storage is required for their values. The entities themselves are created during execution.

The compiled program therefore provides both the instructions implementing the game logic and information that allows the engine to interact with that logic.

### Compatibility With the Engine

The compiler produces another file in addition to `progs.dat`: a C header named `progdefs.h`.

The `PR_WriteProgdefs()` function in `qcc.c` generates C structures corresponding to the system globals and system fields declared in `defs.qc`. These declarations establish a shared layout through which the engine can access selected QuakeC global variables and entity fields directly.

For example, the engine can access the current game time and an entity's position without looking up these variables by name each time they are required.

The compiler calculates a checksum of the generated header and records it in both the header and `progs.dat`. When loading the compiled program, the engine checks this value against the expected checksum compiled into the engine. This provides a compatibility check for the definitions shared between the engine and the game code.

The original compiler and the GPL engine source use compiled program format version 6 and contain generated headers with the same compatibility checksum.

This arrangement makes it possible to change a monster's behavior by modifying the QuakeC source and compiling a compatible replacement `progs.dat`, without recompiling the engine or changing the monster's model. Practical instructions for compiling and running modified game code are provided in *Reading, Building and Tracing the Code*.

## Executing the Game Code

### Loading the Compiled Program

Even in a single-player game, the server portion of the engine is responsible for simulating the game world. When the engine initializes a server for a map, `SV_SpawnServer()` in `WinQuake/sv_main.c` calls `PR_LoadProgs()`.

The latter function, defined in `WinQuake/pr_edict.c`, contains the following statements:

```c
	progs = (dprograms_t *)COM_LoadHunkFile ("progs.dat");
	if (!progs)
		Sys_Error ("PR_LoadProgs: couldn't load progs.dat");
```

The engine loads the file into memory using its filesystem facilities and checks the program format version and compatibility checksum. It then uses the offsets recorded in the header to establish pointers to the statements, functions, strings, definitions and global storage within the loaded program.

The engine also uses the entity field storage size recorded in the header to determine how much memory to allocate for each entity, together with its own engine-specific data.

The compiled program remains available in memory during execution. The QuakeC source files themselves are not required.


### The QuakeC Virtual Machine

The engine contains an interpreter for the compiled QuakeC instructions, commonly referred to as the QuakeC virtual machine (VM). Its principal execution function is `PR_ExecuteProgram()` in `WinQuake/pr_exec.c`.

When the engine invokes a QuakeC function, it supplies an index into the function table. The interpreter uses the corresponding function entry to locate its compiled instructions.

The interpreter reads and executes instructions according to their opcodes, performing computations, accessing entity fields, branching and invoking other functions as required. When the invocation finishes, execution returns to the calling engine code.

Although the original game code contains a `main()` function in `world.qc`, the engine does not execute the game code as a conventional standalone program with a single entry point. Instead, it invokes particular QuakeC functions as needed. The engine invokes game code as needed. For example, `ED_LoadFromFile()` in `WinQuake/pr_edict.c` looks up spawn functions using the classnames of entities in a map. This is how the engine invokes the game code responsible for initializing each type of monster. We examine this mechanism in *Entities and the Game World*. The engine also invokes scheduled functions and callbacks in response to game events, mechanisms we investigate in *Thinking, Time and Animation*.

The engine and the game code operate on shared information, including global variables and entity fields. This allows the engine to make information such as game time available to the game code and allows the game code to modify properties such as a monster's selected animation frame.

## Built-In Functions

Not all functions invoked by the game code are implemented in QuakeC. A built-in function is declared in the game code but implemented by the engine. Such functions allow monsters to request movement, perform collision-related queries, play sounds and perform other operations.

### Identifying a Built-In Function

Built-in functions are identified by numeric declarations in `defs.qc`. For example:

```c
float(float yaw, float dist) walkmove	= #32;	// returns TRUE or FALSE
```

The declaration identifies `walkmove()` as built-in function 32. There is no ordinary QuakeC function body for this function. Its implementation resides in the engine.

The `ai_forward()` function in `ai.qc` provides a short example of game code invoking this built-in:

```c
void(float dist) ai_forward =
{
	walkmove (self.angles_y, dist);
};
```

The ordinary QuakeC function `ai_forward()` requests movement using the monster's current yaw and the supplied requested movement distance. The engine determines whether and how that movement can be performed.

### Dispatching a Built-In Function

The interpreter distinguishes calls to compiled QuakeC functions from calls to built-in functions. In `PR_ExecuteProgram()`, a negative `first_statement` value identifies a built-in; negating that value yields its index in the engine's built-in function table.

For `walkmove()`, entry 32 identifies `PF_walkmove()` in `WinQuake/pr_cmds.c`. This function performs eligibility checks and, when appropriate, calls `SV_movestep()` in `WinQuake/sv_move.c` to attempt movement.

```mermaid
flowchart TD
    accTitle: Calling the walkmove built-in function
    accDescr: The QuakeC function ai_forward calls walkmove, which is dispatched by the interpreter to PF_walkmove in the engine. PF_walkmove conditionally calls SV_movestep.
    subgraph QC["Game code"]
        direction TB
        A["ai_forward()<br/>ai.qc"]
        B["walkmove()<br/>Built-in 32, declared in defs.qc"]
        A -->|Immediate call| B
    end
    subgraph ENGINE["Engine"]
        direction TB
        C["PF_walkmove()<br/>pr_cmds.c"]
        D["SV_movestep()<br/>sv_move.c"]
        C -->|Conditional immediate call| D
    end
    B -->|VM dispatches built-in 32| C
```

*Figure: An immediate call from ordinary QuakeC code into the engine. The built-in declaration identifies the function to dispatch; it is not a separate executable function body. The diagram omits argument handling, return values and movement details.*

When we encounter a built-in function during our investigation, we may need to follow its implementation into the engine. We examine the movement operations in detail in *Running and Chasing*.

The following are some of the built-in functions used by monsters:

| Built-In Function | Number | Purpose |
|---|---:|---|
| `makevectors()` | 1 | Calculate directional vectors |
| `setmodel()` | 3 | Assign a model |
| `setsize()` | 4 | Establish a bounding box |
| `random()` | 7 | Generate a random number |
| `sound()` | 8 | Request sound playback |
| `traceline()` | 16 | Perform a line trace |
| `checkclient()` | 17 | Obtain a potential player candidate |
| `walkmove()` | 32 | Attempt movement |
| `droptofloor()` | 34 | Attempt floor placement |
| `ChangeYaw()` | 49 | Turn toward the desired yaw |
| `movetogoal()` | 67 | Attempt goal-directed movement |

*Table: Selected built-in functions declared in `defs.qc`.*

Shared monster AI functions such as `ai_walk()` are not built-in functions. They are implemented in QuakeC and can invoke built-in functions such as `movetogoal()` when an operation requires services provided by the engine.

## From Source Code to the Running Game

The game code is compiled during development and executed by the engine at runtime. The engine invokes QuakeC functions, while the executing game code requests engine services through built-in functions. Both operate on information representing the game world.

```mermaid
flowchart TD
    accTitle: Compilation and execution of the QuakeC game code
    accDescr: Source files and progs.src are inputs to QCC, which produces progs.dat. The engine loads the program into memory and executes it through its VM. Engine code invokes QuakeC functions and QuakeC code calls built-ins; the engine also uses maps and assets.
    subgraph DEV["Development time"]
        direction TB
        S["progs.src and QuakeC source files<br/>defs.qc, ai.qc, ogre.qc, ..."]
        C["QuakeC compiler (QCC)"]
        S -->|Compiler inputs| C
    end
    P["progs.dat<br/>Compiled game program"]
    C -->|Produces| P
    subgraph RUN["Runtime: Quake engine"]
        direction TB
        V["QuakeC virtual machine<br/>Executes compiled game code"]
        E["Other engine code<br/>Simulation, physics, movement, ..."]
        V -->|Built-in calls| E
        E -->|Invokes QuakeC functions| V
        V --- W["Shared game information<br/>Globals and entity fields"]
        E --- W
    end
    P -->|Loaded into memory| V
    D["Maps and assets"] -->|Loaded and used by| E
```

*Figure: The relationship between the QuakeC source files, compilation and runtime execution. The VM is part of the engine. Labeled arrows indicate compilation, data loading or function invocation; undirected lines indicate access to shared information. This is a conceptual architecture diagram, not an execution trace.*

Most of our investigation concerns the QuakeC source files, but understanding their relationship with the engine allows us to follow the implementation of a monster's behavior wherever it resides.

## Summary

Quake separates much of its game-specific logic from the engine. The official GPL release of QuakeC v1.01 contains the monster-specific code, shared monster AI and other shared game logic studied in this book. The source files listed in `progs.src` are compiled into `progs.dat`, which the engine loads and executes through its virtual machine.

The engine invokes game code, and the game code uses built-in functions to request engine services. With this organization established, we can examine the small subset of the programming language needed to read monster implementations in *A Little QuakeC*.

[^archive]: Quake Official Archive — <https://github.com/Jason2Brownlee/QuakeOfficialArchive>. See also QuakeC Code Releases — <https://github.com/maddes-b/QuakeC-releases>.
[^tools]: id Software, Quake Tools — <https://github.com/id-Software/Quake-Tools>.
[^qc]: id Software, QuakeC v1.01 — <https://github.com/id-Software/Quake-Tools/tree/master/qcc/v101qc>.
[^gpl]: GNU General Public License, version 2 — <https://www.gnu.org/licenses/old-licenses/gpl-2.0.html>.
[^engine]: id Software, Quake engine source — <https://github.com/id-Software/Quake>.
[^qcc]: John Carmack, QCC documentation (`qcc/readme.txt`) — <https://github.com/id-Software/Quake-Tools/blob/master/qcc/readme.txt>.
