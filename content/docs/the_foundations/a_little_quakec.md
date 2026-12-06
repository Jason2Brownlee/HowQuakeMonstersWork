---
title: "A Little QuakeC"
weight: 30
---

# A Little QuakeC

When monsters walk, acquire enemies, or respond to damage, the game code reads and modifies information associated with those monsters and invokes functions that implement their behavior. Much of this code is recognizable to programmers familiar with C-family languages, but some of its conventions are peculiar to QuakeC.

This chapter introduces the types, entity fields, function references, and entity context used throughout the monster implementation. We also examine how game code shares information through global variables and invokes functions implemented by the engine. The aim is to learn to read the code, not to learn the entire language.

## Reading QuakeC

Consider an excerpt from `monster_army()` in `soldier.qc`, the spawn function for the Grunt.

```c
self.solid = SOLID_SLIDEBOX;
self.movetype = MOVETYPE_STEP;

setmodel (self, "progs/soldier.mdl");

setsize (self, '-16 -16 -24', '16 16 40');
self.health = 30;
```

The assignments and function calls are familiar. Less familiar are the variable `self`, the three-component values enclosed in single quotes, and the relationship between functions such as `setsize()` and the engine. These are the features worth understanding before studying the implementation of monster behavior.

## Values and Types

QuakeC uses a small set of types. The following are particularly common in monster code.

| Type | Represents | Example |
| --- | --- | --- |
| `float` | A numeric value | `30` |
| `vector` | Three numeric components | `'0 0 25'` |
| `string` | Text | `"monster_ogre"` |
| `entity` | An entity reference | `self` |
| `void()` | A reference to a function with no parameters or return value | `ogre_run1` |
| `float()` | A reference to a function with no parameters that returns a number | `random` |

The original language has no separate general-purpose integer or Boolean type. Numbers representing health, time, counters, flags, and truth values are all represented using `float`. The values of `FALSE` and `TRUE` are defined in `defs.qc`.

```c
float	FALSE					= 0;
float 	TRUE					= 1;
```

Named numeric values also represent categories, much as enumerations do in other languages. For example, `defs.qc` declares the following range categories:

```c
float	RANGE_MELEE				= 0;
float	RANGE_NEAR				= 1;
float	RANGE_MID				= 2;
float	RANGE_FAR				= 3;
```

A `vector` contains three floating-point components, conventionally x, y, and z. Vector literals use single quotes and space-separated components, as in `'16 16 40'`. Vectors represent positions, directions, velocities, orientations, and other spatial quantities.

Strings use double quotes. The game code uses them for resource filenames, classnames, and names identifying entities. Unlike C strings, QuakeC strings can be compared by content using `==` and `!=`.

An `entity` value identifies an entity in the game world. Assigning one entity reference to another does not copy the entity itself. For example, `HuntTarget()` in `ai.qc` contains the following assignment:

```c
self.goalentity = self.enemy;
```

Both fields now identify the same entity. Changes to that entity can be observed through either reference. The following figure illustrates the case in which the enemy is a player.

```mermaid
flowchart TB
    accTitle: Two entity references to the same entity
    accDescr: A monster has enemy and goalentity fields, both of which refer to a single player entity.
    subgraph M[Monster entity]
        direction TB
        E["enemy"]
        G["goalentity"]
    end
    P[Player entity]
    E -->|references| P
    G -->|references| P
```

*Figure: The `enemy` and `goalentity` fields contain references to the same player entity after the assignment. The arrows denote entity references, not function calls.*

Function references are another important kind of value. We examine their use in detail below.

## Globals, Locals and Entity Fields

An important question when reading monster code is whether a value is shared by the game, local to a function, or associated with a particular entity.

Global variables are declared outside functions. For example, `defs.qc` contains these declarations (selected lines):

```c
float		time;
float		total_monsters;
```

There is one shared instance of each of these variables. All monsters read the same `time` variable, which is maintained by the engine. Monster initialization code updates the shared `total_monsters` counter.

Local variables are declared with the `local` keyword. For example, `infront()` in `ai.qc` declares two local variables:

```c
local vector	vec;
local float		dot;
```

These variables are used for calculations within the function. Function parameters are also local to the invocation. Neither kind of variable belongs to the monster itself.

Entity fields are declared using a leading dot before the type. The following are selected field declarations from `defs.qc`:

```c
.float		health;
.vector		origin;			// ***
.string		classname;		// spawn function
.entity 	enemy;
.void()		th_run;
```

Each entity has its own values for these fields. A field declaration is not specific to a particular kind of entity: players, monsters, projectiles, and triggers use the same set of declared fields, although they make use of different subsets of them.

```mermaid
flowchart TB
    accTitle: Global variables, local variables, and entity fields
    accDescr: One group of global variables is shared by the game, a second group contains the local variables of a function invocation, and two monster entities each hold separate field values.
    A["Global variables<br/>time = 12.5<br/>total_monsters = 2"]
    B["Local variables in infront()<br/>vec = '1 0 0'<br/>dot = 0.8"]
    subgraph C[Entity fields]
        direction TB
        D["Grunt A<br/>health = 30<br/>origin = '100 0 0'"]
        E["Grunt B<br/>health = 10<br/>origin = '200 0 0'"]
        D ~~~ E
    end
    A ~~~ B
    B ~~~ C
```

*Figure: Three places in which QuakeC code stores information. Globals are shared, locals belong to a function invocation, and entity fields hold separate values for individual entities. Values are illustrative.*

The dot operator accesses a field through an entity reference. In the Grunt example, `self.health = 30` assigns a value to the health field of the entity identified by `self`.

Field accesses can be chained. For example, `ai_run()` in `ai.qc` tests `self.enemy.health <= 0`. The expression reads the `enemy` field of `self`, then the `health` field of the entity identified by that reference. It does not change `self` or the entity context.

We examine the role of the individual fields in *Entities and the Game World*.

## Vectors and Operators

Vectors are a built-in type rather than a structure or array defined by the game code. Individual components can be accessed using the suffixes `_x`, `_y`, and `_z`.

For example, `walkmonster_start_go()` in `monsters.qc` modifies the z component of the monster's origin:

```c
self.origin_z = self.origin_z + 1;	// raise off floor a bit
```

The other components are unchanged. Similarly, `self.angles_y` accesses the y component of the `angles` field, which represents the monster's current yaw.

QuakeC supports vector addition, subtraction, and multiplication by a scalar. The following expressions are illustrative:

| Expression | Result |
| --- | --- |
| `'10 20 30' + '0 0 5'` | `'10 20 35'` |
| `'10 20 30' - '5 10 20'` | `'5 10 10'` |
| `'1 2 3' * 2` | `'2 4 6'` |
| `'1 2 3' * '4 5 6'` | `32` |

Multiplication of two vectors produces a scalar dot product, not a vector of component-wise products. For example, `infront()` in `ai.qc` contains the following calculations:

```c
vec = normalize (targ.origin - self.origin);
dot = vec * v_forward;
```

Subtracting two positions gives the displacement from one to the other. The `normalize()` built-in function converts a nonzero displacement into a unit vector. The dot product of two unit vectors describes how closely their directions align: 1 for the same direction, 0 for perpendicular directions, and -1 for opposite directions. Here, `v_forward` is a unit vector produced by `makevectors()`, discussed under Shared Scratch Variables. We examine the use of this calculation in *Finding an Enemy*.

The dot product can also be used to extract a component. For example, `walkmonster_start_go()` in `monsters.qc` contains this assignment:

```c
self.ideal_yaw = self.angles * '0 1 0';
```

The multiplication produces the y component of `self.angles`, the same value available through `self.angles_y`.

### Entity Flags

Another unusual use of numeric values is to represent individual bits. The `flags` field can represent several entity flags simultaneously. Selected flag definitions in `defs.qc` include:

```c
float	FL_FLY					= 1;
float	FL_SWIM					= 2;
float	FL_MONSTER				= 32;
float	FL_ONGROUND				= 512;	// standing on something
```

Each of these powers of two represents a different bit. Although the operands are of type `float`, the engine converts them to integers to perform the bitwise `&` and `|` operations and represents the result as a `float`.

In `walkmonster_start_go()` in `monsters.qc`, bitwise OR sets the monster flag without clearing other flags:

```c
self.flags = self.flags | FL_MONSTER;
```

Bitwise AND tests whether a flag is set. In `monster_death_use()` in the same file, the game code tests and clears the flying flag:

```c
if (self.flags & FL_FLY)
	self.flags = self.flags - FL_FLY;
```

The condition is true if the bit is set. Subtraction clears that bit because the code has first established that it is present. Subtracting the flag without that check would not necessarily preserve the other bits.

| Operation | Decimal result | Binary result |
| --- | ---: | --- |
| `FL_ONGROUND` | 512 | `1000000000` |
| `FL_MONSTER` | 32 | `0000100000` |
| `512 \| 32` | 544 | `1000100000` |
| `544 & 32` | 32 | `0000100000` |
| `544 - 32` | 512 | `1000000000` |

In this example, setting, testing, and clearing the monster flag leaves the ground flag unchanged.

The operators `&` and `|` should not be confused with the logical operators `&&` and `||`, which combine truth values rather than individual bits.

## Functions and Function References

QuakeC places the return type and parameter list before the function name. For example, the following declaration appears in `subs.qc`:

```c
float (entity targ) visible;
```

This declares `visible()` as a function accepting an entity reference and returning a `float`. A declaration permits the function to be referenced before its definition is encountered.

An ordinary function is defined by assigning a body to its name. For example, `anglemod()` in `ai.qc` is defined as follows:

```c
float(float v) anglemod =
{
	while (v >= 360)
		v = v - 360;
	while (v < 0)
		v = v + 360;
	return v;
};
```

Apart from the order of the name and parameter list, notice the equals sign preceding the body and the semicolon following it. The definition contains familiar loops and a return statement.

### Assigning and Invoking Functions

A function name without parentheses represents a function reference. For example, the Ogre's spawn function in `ogre.qc` contains this assignment:

```c
self.th_run = ogre_run1;
```

The declaration of `th_run` as `.void()` in `defs.qc` establishes a function-valued entity field. The assignment stores a reference to `ogre_run1()` without invoking it. This is a behavior callback through which shared monster AI can initiate the Ogre's running behavior.

Different monsters register different behavior callbacks. The Grunt registers its walking behavior in `monster_army()` in `soldier.qc`:

```c
self.th_walk = army_walk1;
```

The Ogre registers its walking behavior in `monster_ogre()` in `ogre.qc`:

```c
self.th_walk = ogre_walk1;
```

The shared function `ai_stand()` in `ai.qc` can initiate either monster's walking behavior with the same expression:

```c
self.th_walk ();
```

The function reference is read from the entity field and invoked immediately. Which function executes depends on the entity currently identified by `self` and the value of its `th_walk` field.

```mermaid
flowchart TB
    accTitle: Invoking a registered walking behavior callback
    accDescr: The same call in ai_stand invokes army_walk1 for a Grunt or ogre_walk1 for an Ogre, according to the function reference stored in the current entity.
    subgraph A["When self identifies a Grunt"]
        direction TB
        A1["ai_stand()<br/>self.th_walk()"] -->|immediate call| A2["army_walk1()"]
    end
    subgraph B["When self identifies an Ogre"]
        direction TB
        B1["ai_stand()<br/>self.th_walk()"] -->|immediate call| B2["ogre_walk1()"]
    end
    A ~~~ B
```

*Figure: Two separate invocations of shared monster AI. Each invokes the walking behavior callback registered for the current monster. Solid arrows denote immediate function calls.*

Function references can also be copied between fields. For example, `HuntTarget()` in `ai.qc` contains this assignment:

```c
self.think = self.th_run;
```

This copies the registered running behavior callback into `think`. No function is invoked by the assignment. The engine may subsequently invoke the function referenced by `think`, a mechanism examined in *Thinking, Time and Animation*.

The distinction is worth keeping in mind when reading monster code. The following expressions use the Ogre as an illustrative example; not all are literal source excerpts.

| Expression | Meaning |
| --- | --- |
| `ogre_run1` | A function reference |
| `ogre_run1()` | Invoke the named function |
| `self.th_run` | Read a function reference from an entity field |
| `self.th_run()` | Invoke the referenced function |
| `self.th_run = ogre_run1` | Assign a function reference |
| `self.think = self.th_run` | Copy a function reference |

Monster code also uses a special syntax for state functions. We introduce that syntax in *Thinking, Time and Animation*, where we can explain its relationship to animation frames and scheduled continuations.

## Entity Context

Many functions in the monster implementation operate on an entity without accepting that entity as an argument. They make use of the following global variables declared in `defs.qc`:

```c
entity		self;
entity		other;
entity		world;
```

`self` identifies the entity on which a function generally operates. For example, `ai_stand()` has no parameters but reads `self.pausetime` and may invoke `self.th_walk()`. The same function can operate on different monsters because `self` can identify a different entity on each invocation.

`other` may identify another entity participating in an interaction. When the engine invokes a patrol point's touch callback, for example, `self` identifies the patrol point and `other` identifies the contacting entity. The meaning of `other` depends on the callback and how it is invoked.

`world` identifies the world entity. Its entity reference is zero, so it is also commonly used to represent the absence of a relevant entity. For example, `ai_run()` in `ai.qc` clears the enemy relationship when it executes:

```c
self.enemy = world;
```

A condition can test whether an entity reference is nonzero. The touch callback `t_movetarget()` in `ai.qc`, for example, contains this test:

```c
if (other.enemy)
	return;		// fighting, not following a path
```

This tests whether the contacting entity has an enemy other than `world`. The world entity is an actual entity, not an invalid memory address.

### Changing the Entity Context

Unlike `this` in an object-oriented language, `self` is a global variable that can be reassigned. An ordinary function call does not automatically establish a new `self`, even when the function reference is obtained from an entity field.

Consider the following statements in `t_movetarget()` in `ai.qc`:

```c
temp = self;
self = other;
other = temp;
```

On entry to the touch callback, `self` identifies the patrol point and `other` identifies the contacting monster in the case we are considering. Exchanging the references allows subsequent code to operate on the monster through `self`.

```mermaid
flowchart TB
    accTitle: Exchanging self and other
    accDescr: Before the swap self refers to the patrol point and other refers to the monster. After the three assignments self refers to the monster and other to the patrol point.
    A["Before<br/>self: patrol point<br/>other: monster"]
    B["temp = self;<br/>self = other;<br/>other = temp;"]
    C["After<br/>self: monster<br/>other: patrol point"]
    A --> B --> C
```

*Figure: The statements in `t_movetarget()` exchange the entity references held in `self` and `other`. The arrows show the order of execution. Neither entity is modified by the exchange.*

Game code may also save and restore the entity context. For example, `Killed()` in `combat.qc` begins by saving `self` before assigning the entity being killed to it:

```c
local entity oself;

oself = self;
self = targ;
```

Before returning, the function restores the original reference using `self = oself;`. Returning from an ordinary function does not otherwise restore the previous value of `self`.

The engine establishes the entity context when invoking various callbacks and restores it at some callback boundaries. For example, `SV_TouchLinks()` in the engine's `world.c` saves `self` and `other`, sets them for the trigger's touch callback, invokes that callback, and restores the saved values. We examine the patrol point example in detail in *Walking and Patrolling*.

When reading a function that uses `self` or `other`, identify which entities those variables refer to at that point in the execution.

## Shared Scratch Variables

Some global variables hold temporary results rather than information associated with an individual monster. This is particularly common when functions make several results available to their callers.

Consider the following excerpt from `infront()` in `ai.qc`:

```c
makevectors (self.angles);
vec = normalize (targ.origin - self.origin);
dot = vec * v_forward;
```

The `makevectors()` built-in function writes three direction vectors to the global variables `v_forward`, `v_right`, and `v_up` rather than returning a value. `infront()` uses `v_forward` in the dot product examined earlier. Another call can replace all three values.

The `traceline()` built-in function operates similarly, exposing results through globals such as `trace_fraction`, `trace_endpos`, and `trace_ent`. These are shared results, not fields of the entity making the query.

Shared monster AI also uses globals for temporary information. For example, the following declarations appear in `fight.qc`:

```c
float	enemy_vis, enemy_infront, enemy_range;
float	enemy_yaw;
```

The function `ai_run()` in `ai.qc` populates several of these variables:

```c
enemy_infront = infront(self.enemy);
enemy_range = range(self.enemy);
enemy_yaw = vectoyaw(self.enemy.origin - self.origin);
```

The values describe the relationship between the monster currently being processed and its enemy. They are available to other functions involved in attack selection, but can be replaced when the shared monster AI processes another monster.

```mermaid
flowchart TB
    accTitle: Shared results overwritten by successive calls
    accDescr: A call to makevectors for monster A establishes three global direction vectors. A later call for monster B overwrites those same three global values.
    A["makevectors(monster A's angles)"]
    B["v_forward, v_right, v_up<br/>contain results for A"]
    C["makevectors(monster B's angles)"]
    D["v_forward, v_right, v_up<br/>now contain results for B"]
    A -->|writes globals| B
    B -->|later call| C
    C -->|overwrites globals| D
```

*Figure: Illustrative successive calls to `makevectors()`. Both calls write to the same global variables. The arrows show execution order and updates to shared results, not function calls between the boxes.*

Not all globals are scratch variables. Some retain information used across monster invocations, such as the monster counters and the shared sight signal discussed in *Waking Up and Hunting*. When reading code that uses a global result, identify where that value was established and whether another function could have replaced it.

## Engine Built-In Functions

Some functions declared in `defs.qc` have a number preceded by `#` in place of a function body. Examples include the following selected declarations:

```c
void(vector ang)	makevectors		= #1;		// sets v_forward, etc globals
float() random						= #7;		// returns 0 - 1
vector(vector v) normalize			= #9;
float(vector v) vlen				= #12;
float(vector v) vectoyaw			= #13;
```

These are built-in functions. The declarations specify their interfaces and the numbers used to identify their implementations in the engine. They are invoked using the same syntax as ordinary functions, but their implementations are written in C rather than QuakeC.

The distinction matters when following a call through the source. For example, `ai_walk()` in `ai.qc` contains the following code:

```c
// check for noticing a player
if (FindTarget ())
	return;

movetogoal (dist);
```

`FindTarget()` is an ordinary QuakeC function defined in `ai.qc`. The implementation of `movetogoal()` is provided by the engine. Its declaration in `defs.qc` identifies it as built-in function `#67`.

To investigate a built-in function, locate its declaration in `defs.qc` and the corresponding entry in the engine's `pr_builtin[]` table in `pr_cmds.c`. For example, built-in function `#1`, `makevectors()`, corresponds to the C function `PF_makevectors()`. We follow this approach when engine behavior is necessary to understand the monster implementation.

### Passing an Entity Field to a Function

The declaration of another built-in function in `defs.qc`, `find()`, illustrates one further language feature:

```c
entity(entity start, .string fld, string match) find = #18;
```

The second parameter has a field type, `.string`. It identifies a string-valued entity field rather than a string value. This allows the caller to specify which field the function should examine.

For example, `t_movetarget()` in `ai.qc` contains this call:

```c
self.goalentity = self.movetarget = find (world, targetname, other.target);
```

The argument `targetname` identifies the field to search, whereas `other.target` supplies the string to match. The function returns an entity reference, which is assigned to both `movetarget` and `goalentity`. The use of `find()` to locate patrol points is examined in *Walking and Patrolling*.

## Further Reading

For a more comprehensive treatment of the language, see David “DarkGrue” Hesprich's [QuakeC Reference Manual](https://usdqc.github.io/quakec-resources/quakec.pdf), last revised February 4, 1998.[^quakec-reference] This contemporary third-party reference covers declarations, types, expressions, statements, functions, global variables, entities, and built-in functions. We will introduce the remaining features of QuakeC as they become relevant to the monster implementation.

[^quakec-reference]: David “DarkGrue” Hesprich, *QuakeC Reference Manual*, February 4, 1998. <https://usdqc.github.io/quakec-resources/quakec.pdf>.

## Summary

QuakeC combines familiar procedural programming constructs with support for vectors, entity references, entity fields, and function references. Globals provide shared information, locals support function execution, and entity fields represent much of the runtime state of individual monsters. The entity context identifies the entities on which code operates.

Function references stored in entity fields allow shared monster AI to invoke monster-specific behavior callbacks. Built-in functions provide access to services implemented by the engine. In *Entities and the Game World*, we examine how the game code uses entity fields to represent monsters and other objects in the game world.
