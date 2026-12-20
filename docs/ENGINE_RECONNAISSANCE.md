# Engine Reconnaissance: Initial Findings

## Source candidate

The current intended technical starting point is the community repository:

- https://github.com/pret/pokeheartgold
- Build instructions: https://github.com/pret/pokeheartgold/blob/master/INSTALL.md

This is a HeartGold/SoulSilver disassembly project, not a ready-made five-region modding engine.

The remote investigation checked out upstream commit `da82c9d3c31ead534cc587721d8ab383fc608006`. These notes describe that checkout and should be revalidated when upstream changes.

## Important upstream warnings

The upstream README explicitly describes the project as work in progress and warns that:
- Symbol names and code structure can change substantially.
- The ROM is not fully decompiled.
- Changes affecting the size or layout of functions or data structures can cause crashes.

These warnings make small, isolated experiments essential. Avoid broad engine rewrites until the relevant code paths are understood.

## Build environment status

A private Vercel Linux sandbox was created for build investigation. The following Linux packages were installed successfully: GCC ARM embedded toolchain, make, ninja, Python 3, bison, flex, pkg-config, libpng development libraries, nasm, and supporting packages.

The public `pret/pokeheartgold` source was cloned into the sandbox. The upstream installation guide documents `make` as the build command and describes a resulting HeartGold ROM at `build/pokeheartgold.us.nds`.

**Not yet verified:** no baseline ROM build has been completed. The matching user-owned base ROM has not been transferred to the sandbox. It has not been uploaded to GitHub or included in any repository commit. A clean build still requires the correct legally obtained matching base ROM and a private handling path.

## iPhone-only constraint

The documented setup is not an iPhone-native workflow. Do not ask the user to install desktop packages on iOS or pretend that the phone can run the upstream toolchain locally.

A controlled remote Linux build environment is now available. Before the base ROM is transferred, the user must explicitly approve that transfer. Keep the ROM and any extracted copyrighted assets out of GitHub and public artifacts.

## Direct source findings

The following observations were confirmed by inspecting the upstream headers and source tree:

### Maps and map matrices

- `include/constants/maps.h` currently defines 541 `MAP_*` identifiers.
- `include/constants/map_sections.h` currently defines 235 `MAPSEC_*` identifiers.
- `include/map_matrix.h` defines a matrix data structure with a maximum of 799 map cells. Each matrix stores width, height, a matrix ID, map-header indices, altitude data, model indices, and a short name.
- The API includes `MapMatrix_Load(map_no, map_matrix)`, map-header lookup, model lookup, and width/height accessors.

**Implication:** the game already has a structured map-matrix system, but the 799-cell limit and 8-bit width/height fields are hard constraints to investigate. Five regions cannot safely be assumed to fit into one enormous matrix. A multi-matrix/world-map travel architecture is more plausible, but still needs a prototype.

### Save data

- `include/save.h` defines a `SaveData` structure with fixed-size save-array headers and two save-slot specifications.
- The structure includes a dynamic region sized from save-page and sector constants, save counters, asynchronous write state, and PC-storage bookkeeping.
- The source exposes indexed save-array accessors such as `SaveArray_Get` and `SaveArray_Const_Get`.

**Implication:** persistent habitat state should be designed as a compact, versioned save array or equivalent extension only after the save-array registry, available capacity, checksum/write behavior, and compatibility risks are mapped. Do not store full NPC histories or per-creature simulation detail in the save file.

### Wild encounters

- `include/wild_encounter.h` defines fixed table sizes: 12 land encounter slots, 2 sound slots, 5 surfing slots, 2 Rock Smash slots, 5 slots for each fishing rod, and 4 swarm slots.
- Land encounters share level slots but have separate morning, daytime, and nighttime species arrays.
- Encounter data also carries encounter rates for walking, surfing, Rock Smash, and fishing, with dedicated species/level slots for other encounter methods.

**Implication:** the existing system already supports time-of-day variation and multiple encounter methods through data tables. It does not, by itself, provide visible autonomous wild Pokémon, territory, feeding, migration, predation, or persistent ecology. Those behaviors would require a separate field-entity and habitat-state layer, while preserving compatibility with ordinary turn-based encounters.

## Feasibility questions still open

The following still need direct inspection and small experiments:

1. How map matrices are loaded, unloaded, and selected during transitions.
2. How warps, routes, and world-map travel are represented.
3. Whether multiple region map matrices can coexist safely or should be loaded independently.
4. The save-array registry, available capacity, and safe extension path.
5. The full wild-encounter selection pipeline, including time, weather, and special encounter modifiers.
6. NPC/object limits and the safest way to represent visible wild Pokémon.
7. Whether compact persistent habitat summaries can fit in available save space.
8. What happens to performance when additional field entities are active.
9. Whether the current upstream build can be reproduced with the matching base ROM in the remote environment.

## Current conclusion

The source contains useful foundations for map matrices, save arrays, and time-dependent encounter tables. It does not establish that five complete regions or autonomous ecology can be added within current limits.

The next technical gate is a clean baseline build using the matching lawful base ROM, followed by a tiny proof-of-concept: load a second map matrix or region transition without destabilizing the original Johto flow. Habitat simulation should come after that foundation is proven.
