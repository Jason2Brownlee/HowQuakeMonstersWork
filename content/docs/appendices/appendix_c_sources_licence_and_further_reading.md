---
title: "Appendix C. Sources, License and Further Reading"
weight: 70
---

# Appendix C. Sources, License and Further Reading

This appendix lists the primary source code used in this book, historical archives for comparing releases, and resources for further study of QuakeC.

## Primary Sources

- [QuakeC v1.01 GPL Source](https://github.com/id-Software/Quake-Tools/tree/master/qcc/v101qc)\
  <https://github.com/id-Software/Quake-Tools/tree/master/qcc/v101qc>

  The original game code released under the GPL by id Software. This is the baseline implementation examined throughout the book.

- [Quake GPL Engine Source](https://github.com/id-Software/Quake)\
  <https://github.com/id-Software/Quake>

  The engine implementation used to investigate QuakeC execution, thinking, movement, collision detection, and built-in functions.

- [QCC Documentation](https://github.com/id-Software/Quake-Tools/blob/master/qcc/readme.txt)\
  <https://github.com/id-Software/Quake-Tools/blob/master/qcc/readme.txt>

  Documentation accompanying the original QuakeC compiler.

## Historical Sources

- [Quake Map Sources](https://rome.ro/news/2016/2/14/quake-map-sources-released)\
  <https://rome.ro/news/2016/2/14/quake-map-sources-released>

  The original editable Quake map sources released by John Romero in October 2006 to commemorate the game's tenth anniversary. The archive contains the maps as of Quake v1.06, allowing the investigation of entity placement, spawn flags, target relationships, brush geometry, and map-specific monster encounters.

- [Quake Rerelease QuakeC Source Code](https://github.com/id-Software/quake-rerelease-qc)\
  <https://github.com/id-Software/quake-rerelease-qc>

  The official game code for the 2021 rerelease, useful for examining subsequent changes to monster behavior.

- [Quake Official Archive](https://github.com/Jason2Brownlee/QuakeOfficialArchive)\
  <https://github.com/Jason2Brownlee/QuakeOfficialArchive>

  A chronological archive of official Quake releases, updates, development tools, and accompanying documentation.

- [QuakeC Releases](https://github.com/maddes-b/QuakeC-releases)\
  <https://github.com/maddes-b/QuakeC-releases>

  A historical collection of QuakeC releases organized in a Git repository, useful for comparing implementations across versions. Use the original-history branches for historical comparisons.

## Further Reading

- [Quake Info Pool](https://www.quake-info-pool.net/)\
  <https://www.quake-info-pool.net/>

  A historical collection of Quake implementation notes, documented bugs, community fixes, and engine and game code investigations maintained by Maddes.

  - [Quake Bugs & Suggestions](https://www.quake-info-pool.net/q1/bugs.htm) — <https://www.quake-info-pool.net/q1/bugs.htm>.
  - [QuakeC Fixes](https://www.quake-info-pool.net/q1/qcfix.htm) — <https://www.quake-info-pool.net/q1/qcfix.htm>.
  - [Quake Map Bugs](https://www.quake-info-pool.net/q1/bugsmap.htm) — <https://www.quake-info-pool.net/q1/bugsmap.htm>.

- [QuakeC Manual](https://usdqc.github.io/quakec-resources/qcmanual.html)\
  <https://usdqc.github.io/quakec-resources/qcmanual.html>

  Historical documentation based on the work of Olivier Montanuy, covering the language, entity fields, globals, and built-in functions.

- [QuakeC Reference Manual](https://usdqc.github.io/quakec-resources/quakec.pdf)\
  <https://usdqc.github.io/quakec-resources/quakec.pdf>

  A detailed reference by David "DarkGrue" Hesprich, last revised February 4, 1998.

- [QuakeC Resources](https://github.com/USDQC/quakec-resources)\
  <https://github.com/USDQC/quakec-resources>

  A community-maintained collection of QuakeC manuals and compiler documentation.

Where documentation and implementation differ, the GPL source code is the primary reference for this book.

## License

The GPL QuakeC source and GPL engine source are copyright id Software and are distributed under the GNU General Public License (GPL). Their original copyright notices and applicable license terms remain in effect for reproduced source code.

The original manuscript and game assets are subject to separate rights. The GPL release of the source code does not extend to Quake's models, sounds, textures, maps, or other game data. Refer to the book's copyright page for the terms applicable to the manuscript and illustrations.

The Free Software Foundation's FAQ discusses the reproduction of GPL-covered code in documentation.

- [GNU GPL FAQ: Source Code in Documentation](https://www.gnu.org/licenses/gpl-faq.html#SourceCodeInDocumentation)\
  <https://www.gnu.org/licenses/gpl-faq.html#SourceCodeInDocumentation>

