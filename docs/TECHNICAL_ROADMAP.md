# Technical Roadmap

This roadmap is ordered by dependency. Do not skip the feasibility work to start building distant-region content.

## Milestone 0: Repository and toolchain

**Goal:** establish a reproducible, legally clean development environment.

Tasks:
- Confirm repository structure and default branch.
- Identify the exact upstream HeartGold decompilation and its supported toolchain.
- Record required compiler, assembler, Python, build tools, and versions.
- Confirm a clean baseline build using a legally obtained matching base ROM.
- Record the build command and expected output.
- Keep ROMs, extracted copyrighted assets, generated private assets, and secrets out of Git.

**Exit condition:** a documented clean build can be reproduced from a fresh checkout when the developer supplies the required lawful local ROM.

## Milestone 1: Engine reconnaissance

**Goal:** map the constraints that determine whether the five-region plan is practical.

Inspect:
- Map loading and map identifiers.
- World-map and warp systems.
- Save structure and save capacity.
- Script/event engine and flags/variables.
- Wild encounter tables and time/weather conditions.
- Trainer, gym, badge, and progression logic.
- NPC/object limits and memory usage.
- Audio, graphics, and asset-loading constraints.

**Exit condition:** a short technical report identifies the exact systems that need modification, likely hard limits, and the smallest safe test for each major risk.

## Milestone 2: Johto vertical slice

**Goal:** produce one small, playable, stable area that demonstrates the intended direction.

Suggested scope:
- One town and one connected route.
- A small number of visible wild Pokémon or equivalent field encounters.
- Time/weather-aware encounter behavior if feasible.
- One ordinary trainer battle and one progression gate.
- Save/load verification.
- No multi-region expansion yet.

**Exit condition:** the slice builds, launches, saves, reloads, and can be completed in an emulator without a known blocking bug.

## Milestone 3: Habitat prototype

**Goal:** prove that the ecosystem idea can work within DS-era constraints.

Start with a limited set of species and a small number of behavior states, such as idle, roam, feed, flee, and defend. Use deterministic or seeded updates where useful.

Measure:
- CPU/frame impact.
- Memory use.
- Entity count limits.
- Save-data cost.
- Behavior stability across map transitions and save/load.

**Exit condition:** a repeatable test demonstrates the behavior and its performance cost. Expand only after measurement.

## Milestone 4: Region and travel architecture

**Goal:** determine how additional regions can be represented and reached.

Prototype:
- A second region-sized map set or a small representative region sample.
- Region transitions and return travel.
- Map identifiers that do not collide.
- Save compatibility and state persistence.
- World-map navigation.

**Exit condition:** transitions work reliably and the engine's practical map/content limits are documented.

## Milestone 5: Content expansion

Only after the architecture is proven:
- Expand regional geography and towns.
- Add regional stories, dungeons, gyms, and legendary quests.
- Expand the Generation I-V roster.
- Add flexible gym progression and tune challenge.
- Extend habitat behaviors carefully.

## Development rules

- One milestone at a time.
- Prefer a small tested implementation over a broad untested rewrite.
- Keep commits focused and reversible.
- Record test evidence and unresolved issues.
- Never describe a planned feature as implemented.
