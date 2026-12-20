# Engine Reconnaissance: Initial Findings

## Source candidate

The current intended technical starting point is the community repository:

- https://github.com/pret/pokeheartgold
- Build instructions: https://github.com/pret/pokeheartgold/blob/master/INSTALL.md

This is a HeartGold/SoulSilver disassembly project, not a ready-made five-region modding engine.

## Important upstream warnings

The upstream README explicitly describes the project as work in progress and warns that:
- Symbol names and code structure can change substantially.
- The ROM is not fully decompiled.
- Changes affecting the size or layout of functions or data structures can cause crashes.

These warnings make small, isolated experiments essential. Avoid broad engine rewrites until the relevant code paths are understood.

## Build requirements

The upstream installation guide documents a desktop development environment. Its Linux instructions include tools such as:
- GCC ARM embedded toolchain
- make and ninja
- Python 3
- bison and flex
- pkg-config
- libpng development libraries
- additional platform-specific dependencies

The documented build command is `make`. The guide describes a resulting HeartGold ROM at `build/pokeheartgold.us.nds`.

A clean build requires the correct legally obtained base ROM. The project must not upload that ROM or extracted copyrighted assets to this repository.

## iPhone-only constraint

The documented setup is not an iPhone-native workflow. Do not ask the user to install desktop packages on iOS or pretend that the phone can run the upstream toolchain locally.

The next environment investigation should evaluate a controlled remote Linux build environment. Before using one, determine how the matching base ROM can be handled lawfully and privately without committing it or exposing it as a public artifact.

## Feasibility questions still open

No engine-level claims have yet been verified in this project's own source tree. The following need direct inspection and small experiments:

1. How maps are indexed, loaded, and unloaded.
2. How warps and region transitions are represented.
3. How much map and save data can be added safely.
4. How wild encounters select species and conditions.
5. Which time and weather systems can be reused.
6. How NPC/object limits affect visible wild Pokémon.
7. Whether a compact persistent habitat state can fit in available save space.
8. What happens to performance when extra field entities are active.

## Current conclusion

A five-region world and autonomous habitat behavior remain design targets, not proven capabilities. First establish a reproducible build, then inspect map, encounter, save, and field-object systems before choosing an architecture.
