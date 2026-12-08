---
title: "The Evolution of Quake's Monsters"
weight: 70
---

# The Evolution of Quake's Monsters

How much did Quake's monsters change after the game's release in 1996? A Knight encountered in version 1.06 looks and behaves much like one encountered in version 1.01. Is this because the developers retained the original monster implementation, or because changes to the code are difficult to observe during play?

We compare three releases of the QuakeC source, examining the shared monster AI in `ai.qc` and `fight.qc`, the shared game logic in `monsters.qc`, `combat.qc` and `subs.qc`, and the monster-specific code. The most interesting difference is a change to the final boss, Shub-Niggurath, in `oldone.qc`.

## The QuakeC Releases

The original QuakeC source was publicly released on July 25, 1996, alongside the source for the QuakeC compiler. Updated game code followed in September and October. These three releases provide snapshots of the implementation over the first few months following the game's release.

The release dates and filenames are documented in the [Quake Official Archive](https://github.com/Jason2Brownlee/QuakeOfficialArchive).[^archive] The v1.05 beta distribution included the updated game code alongside executable updates. The v1.06 date refers to the public release announcement; the update notes are dated October 1, and some archival records date the source archive to September 30.[^history][^notes][^releases]

On May 9, 2000, id Software published the v1.01 QuakeC source under the GPL in `q1tools_gpl.tgz`. This is the origin of the baseline used throughout the book, not a fourth implementation in our comparison. See *The Source Code of Quake* for more on this release.

<!-- Static figure alternative: ![The three 1996 QuakeC releases and separate GPL republication of v1.01 in 2000](figures/quakec-release-timeline.svg) -->

```mermaid
flowchart TB
    accTitle: Historical QuakeC source releases
    accDescr: The 1996 source releases progress from v1.01 in July to v1.05 beta in September and v1.06 in October. A separate branch republishes v1.01 under the GPL in May 2000.
    A["July 25, 1996 · v1.01<br/>qcc.zip / qcc.tar.gz"]
    B["September 13, 1996 · v1.05 beta<br/>q105beta.zip"]
    C["October 2, 1996 · v1.06<br/>progs106.zip"]
    D["May 9, 2000 · GPL v1.01<br/>q1tools_gpl.tgz"]
    A --> B
    B --> C
    A -->|GPL republication| D
    classDef release fill:#edf2f6,stroke:#536678,color:#172b3a
    classDef gpl fill:#f5f2e8,stroke:#827344,color:#342c17
    class A,B,C release
    class D gpl
```

*Figure: The selected 1996 QuakeC releases and the later GPL publication of v1.01. Arrows indicate the progression of source releases or republication, not function calls. Intermediate releases are omitted.*

This investigation concerns the original base game's QuakeC source. The v1.05a beta, engine updates, changes to maps and assets, mission packs, QuakeWorld, and the modern Quake rerelease are outside its scope.

## Comparing the Source Code

The compilation list in `progs.src` contains the same 31 QuakeC files in all three versions. We compare these files successively between v1.01 and v1.05 beta, then between v1.05 beta and v1.06. Files outside this list are also checked for relevance to the monster implementation.

We match filenames without regard to capitalization and compare source tokens after excluding comments and whitespace, including the GPL headers added to v1.01. Remaining differences are inspected to distinguish executable game logic from other changes.

For example, `knight.qc` in v1.01 contains the following model-generation directory directive:

```c
$cd /raid/quake/id1/models/knight
```

In v1.05 beta, the directory is relative:

```c
$cd id1/models/knight
```

Similar directory changes occur in the other monster files. The Knight's frame declarations, state functions and ordinary functions remain unchanged.

> **🔴 EDITORIAL — SOURCE:** Verify the treatment of `$cd` by the original model-generation and QuakeC compiler tools before describing its precise effect on compilation.

> **🔴 EDITORIAL — HISTORY:** Cross-check the extracted source against the original distributions, including the GPL v1.01 release. Record the archival hashes and any differences in the research repository. Dates and filenames are corroborated by the historical archives; exact archive provenance has not been independently established.

## The Stability of the Monster AI

The shared monster AI did not change across these releases. The source-token comparison also reveals no changes to the shared functions for monster initialization, damage processing, or attack timing.

| Area | Source File | Representative Functions |
| --- | --- | --- |
| Initialization | `monsters.qc` | `walkmonster_start()`, `flymonster_start()`, `swimmonster_start()` |
| Target acquisition | `ai.qc` | `FindTarget()`, `visible()`, `infront()` |
| Hunting and movement | `ai.qc` | `HuntTarget()`, `ai_walk()`, `ai_run()` |
| Attack selection | `fight.qc` | `CheckAttack()`, `OgreCheckAttack()` |
| Melee attacks | `ai.qc` | `ai_melee()`, `ai_melee_side()` |
| Damage, infighting and death | `combat.qc` | `T_Damage()`, `T_RadiusDamage()`, `Killed()` |
| Attack timing | `subs.qc` | `SUB_AttackFinished()`, `SUB_CheckRefire()` |

*Table: Shared monster-related functions that remain unchanged in v1.01, v1.05 beta and v1.06.*

The entire contents of these five files match at the source-token level. The difficulty-dependent checks in these files and in the monster-specific code are also unchanged. There are no revisions to the mechanisms examined in *Finding an Enemy*, *Running and Chasing*, *Deciding to Attack*, or *Difficulty, Infighting and Emergent Behaviour*.

The comparison of monster-specific code yields much the same result.

| Monster | Source File | v1.01 → v1.05 Beta | v1.05 Beta → v1.06 |
| --- | --- | --- | --- |
| Grunt | `soldier.qc` | None | None |
| Rottweiler | `dog.qc` | None | None |
| Enforcer | `enforcer.qc` | None | None |
| Knight | `knight.qc` | None | None |
| Death Knight | `hknight.qc` | None | None |
| Ogre | `ogre.qc` | None | None |
| Fiend | `demon.qc` | None | None |
| Scrag | `wizard.qc` | None | None |
| Shambler | `shambler.qc` | None | None |
| Vore | `shalrath.qc` | None | None |
| Zombie | `zombie.qc` | None | None |
| Rotfish | `fish.qc` | None | None |
| Spawn | `tarbaby.qc` | None | None |
| Chthon | `boss.qc` | None | None |
| Shub-Niggurath | `oldone.qc` | Pain callback added | None |

*Table: Changes to executable monster-specific game logic between the selected source releases. None indicates no changes beyond comments, formatting and model-generation directory directives.*

For ordinary monsters, the registered behavior callbacks, health values, requested movement distances, attack calculations, animation frame selections and default continuations remain the same. Shub-Niggurath is the only monster whose own executable source changes, and even its state functions are unchanged.

These findings concern the QuakeC implementation. They do not establish that movement, collision detection or other engine services remained identical, nor that the model assets and maps remained unchanged.

## Fixing Shub-Niggurath

### The Original Implementation

The final encounter is intended to end when the player telefrags Shub-Niggurath. We examine the encounter itself in *Boss Monsters*; here we are concerned only with how damage is handled.

In v1.01, the spawn function `monster_oldone()` in `oldone.qc` initializes the following fields:

```c
	self.health = 40000;		// kill by telefrag
	self.think = old_idle1;
	self.nextthink = time + 0.1;
	self.takedamage = DAMAGE_YES;
	self.th_die = finale_1;
```

The boss has 40,000 health and can receive damage. Its death callback is `finale_1()`, and no pain callback is registered. Nothing in this initialization restricts death to a telefrag. Ordinary damage can accumulate until the boss's health reaches zero and `Killed()` invokes the death callback.

The official [Quake v1.06 update notes](https://github.com/Jason2Brownlee/QuakeOfficialArchive/blob/main/bin/q101-106.txt) identify killing Shub-Niggurath in an unintended way as a cause of a game crash.[^notes] The source establishes that accumulated damage can initiate the finale; the notes establish that an unintended death could crash the game. The exact circumstances of the crash are not established by the damage code alone.

> **🔴 EDITORIAL — EXPERIMENT:** Reproduce the unintended death using v1.01 and the corresponding final map. Trace `finale_1()` and its subsequent scheduled functions to identify the cause of the reported crash. Repeat with v1.05 beta and v1.06 to verify the changed behavior.

### The Added Pain Callback

The correction is already present in v1.05 beta. A new ordinary function, `nopain()`, appears in `oldone.qc`:

```c
void () nopain =
{
	self.health = 40000;
};
```

The spawn function `monster_oldone()` also registers it as the pain callback:

```c
	self.th_pain = nopain;
```

These are the only executable additions to the file. They are retained in v1.06, where the fix is documented in the update notes.

The boss remains damageable, but the pain callback restores its health to 40,000 after each nonfatal damage event that reaches the callback. Ordinary damage therefore cannot accumulate toward its death. The callback does not select an animation frame or initiate a new behavior sequence.

### Why Telefragging Still Works

The effect of the new callback depends on the ordering of operations in `T_Damage()`, in `combat.qc`. As discussed in *Taking Damage and Feeling Pain* and *Dying*, fatal damage is handled before the pain callback can be invoked. The following excerpt is unchanged across all three versions:

```c
	targ.health = targ.health - take;

	if (targ.health <= 0)
	{
		Killed (targ, attacker);
		return;
	}
```

If the damage is fatal, execution returns without reaching the pain callback. Otherwise, the function can invoke the registered pain callback with the damaged entity as `self`.

In `triggers.qc`, `tdeath_touch()` includes the following call, which is also unchanged:

```c
		T_Damage (other, self, self, 50000);
```

The telefrag supplies 50,000 points of damage to `T_Damage()`, more than the boss's 40,000 health. Under the normal encounter conditions, the damage is fatal and `Killed()` invokes `finale_1()` before the health-restoring callback can execute.

<!-- Static figure alternative: ![Fatal damage invokes the finale in all versions; nonfatal damage restores health only in v1.05 beta and v1.06](figures/shub-niggurath-damage-handling.svg) -->

```mermaid
flowchart TB
    accTitle: Shub-Niggurath damage handling before and after v1.05 beta
    accDescr: Both versions subtract damage and test remaining health. Fatal damage calls Killed and finale_1 in all versions. Nonfatal damage in v1.01 leaves health reduced; in v1.05 beta and v1.06 the nopain callback restores health to 40000.
    A["T_Damage()<br/>Subtract take from targ.health"] --> B{"Health ≤ 0?"}
    B -->|Yes| C["Killed()"]
    C --> D["finale_1()"]
    B -->|No| E{"Source version"}
    E -->|v1.01| F["No pain callback<br/>Health remains reduced"]
    E -->|v1.05 beta / v1.06| G["nopain()<br/>Restore health to 40,000"]
    classDef shared fill:#edf2f6,stroke:#536678,color:#172b3a
    classDef original fill:#f5f2e8,stroke:#827344,color:#342c17
    classDef updated fill:#e5f1e9,stroke:#477658,color:#173c25
    class A,B,C,D,E shared
    class F original
    class G updated
```

*Figure: Conceptual comparison of Shub-Niggurath's damage handling before and after v1.05 beta. The fatal damage branch is unchanged; the new pain callback affects only nonfatal damage. Solid arrows indicate immediate calls or conceptual control flow. Unrelated checks and operations are omitted, and the version decision is illustrative rather than a runtime branch.*

For example, after two damage events that each subtract 100 health, the original boss has 39,800 health. In v1.05 beta and v1.06, its health returns to 40,000 after each event. In both implementations, a subsequent telefrag kills it. This is a source-derived example, not a measured execution trace.

The fix does not explicitly require a telefrag. Any individual damage event sufficient to reduce the boss's health to zero can still kill it. Rather than modifying shared damage processing, the developers use the existing pain callback to prevent nonfatal damage from accumulating. The Zombie uses the same callback mechanism to implement its own distinct damage response, as examined in *The Zombie: Falling Down and Getting Up*.

> **🔴 EDITORIAL — HISTORY:** Confirm the permissions for reproducing the short excerpts unique to v1.05 beta and v1.06. The later releases do not carry the GPL headers of the v1.01 baseline; if necessary, replace these excerpts with descriptions of the changes.

## Other Changes Affecting Monster Encounters

Changes to other parts of the game code can affect a monster encounter without changing the monster implementation. Three examples illustrate this distinction.

### Axe Aiming

In v1.01, `W_FireAxe()` in `weapons.qc` uses the existing shared `v_forward` global when calculating the direction of its attack line trace. In v1.05 beta, the function first invokes `makevectors()` with `self.v_angle`, establishing the forward vector from the player's current view angles. The updated code is retained in v1.06.

This is a documented bug fix: the update notes identify incorrect axe aiming as the cause of false hits and misses.[^notes] A player attacking a Knight with an axe benefits from the correction, even though the Knight and the shared monster melee functions are unchanged.

### Monster Backpacks

The Grunt, Enforcer and Ogre can drop ammunition backpacks during their death behavior sequences. Their calls to `DropBackpack()` remain unchanged, but the shared pickup logic in `BackpackTouch()` in `items.qc` changes twice.

In v1.01, collecting a backpack can cause the player to select a better weapon. In v1.05 beta, a new branch for games without deathmatch instead assigns the backpack's weapon value to the player's `weapon` field. An ordinary monster's ammunition-only backpack has no weapon value, so this can assign zero.

In v1.06, the function checks for a zero weapon value and substitutes the player's current weapon. The notes document changes to weapon selection and backpack pickup messages, but do not specifically identify the zero-value case. We can establish the correction to the assignment from the source, not its precise effect during play.

> **🔴 EDITORIAL — EXPERIMENT:** Collect an Ogre's ammunition-only backpack in each version. Record `weapon`, `currentammo` and `weaponmodel` before and after `BackpackTouch()` and subsequent player thinking. Determine the observable effect of the v1.05 beta assignment.

### Death Messages

In `ClientObituary()` in `client.qc`, v1.01 checks for water, slime and lava before checking whether a monster killed the player. In v1.05 beta, the monster-specific messages take precedence over these environmental checks. For example, the message for a player killed by a monster while in water can identify the monster rather than report a drowning death. The change is retained in v1.06 and is consistent with the documented corrections to death messages.[^notes]

| Change | First Observed | Function | Evidence |
| --- | --- | --- | --- |
| Restore Shub-Niggurath's health after nonfatal damage | v1.05 beta | `nopain()`, `monster_oldone()` | Documented bug fix |
| Correct axe aiming | v1.05 beta | `W_FireAxe()` | Documented bug fix |
| Change backpack weapon selection | v1.05 beta | `BackpackTouch()` | Documented behavior change |
| Prioritize monster death messages over environmental messages | v1.05 beta | `ClientObituary()` | Source change; documented category of fixes |
| Preserve the current weapon for ammunition-only backpacks | v1.06 | `BackpackTouch()` | Apparent bug fix |

*Table: Selected changes relevant to monster encounters, distinguishing direct monster behavior from changes to other game logic. First observed refers to the earliest of the three source snapshots containing the change.*

## Summary

The shared monster AI and the ordinary monster-specific implementations remain unchanged between the three QuakeC source releases examined. The notable exception is Shub-Niggurath, whose new pain callback in v1.05 beta prevents nonfatal damage from accumulating while retaining the intended telefrag death. Other updates affect the player's weapons, item pickups and death messages rather than the implementation of the monsters themselves.

The v1.01 source thus remains a useful foundation for studying the original monsters, including those in v1.06. The stability of the implementation, and the ability to correct an exceptional behavior using an existing callback, provide useful context for our synthesis in *How Quake Monsters Work*.

[^archive]: [Quake Official Archive](https://github.com/Jason2Brownlee/QuakeOfficialArchive), https://github.com/Jason2Brownlee/QuakeOfficialArchive.
[^history]: [History of Shareware Quake Releases](https://github.com/Jason2Brownlee/QuakeOfficialArchive/blob/main/research/history-shareware.md), https://github.com/Jason2Brownlee/QuakeOfficialArchive/blob/main/research/history-shareware.md.
[^notes]: id Software, [Quake 1.06 Patch (`q101-106.txt`)](https://github.com/Jason2Brownlee/QuakeOfficialArchive/blob/main/bin/q101-106.txt), October 1, 1996. https://github.com/Jason2Brownlee/QuakeOfficialArchive/blob/main/bin/q101-106.txt.
[^releases]: [QuakeC Code Releases](https://github.com/maddes-b/QuakeC-releases), historical release dates and archive hashes, https://github.com/maddes-b/QuakeC-releases.
