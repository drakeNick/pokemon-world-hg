# Pokémon World: HeartGold

A fan-made Nintendo DS ROM-hack project built around **Pokémon HeartGold**.

The long-term goal is a connected, exploration-first Pokémon adventure spanning Johto, Kanto, Hoenn, Sinnoh, and Unova, while preserving the classic turn-based battle system.

## Project status

**Stage: Foundation and engine feasibility.** This repository is being organized before feature implementation. No playable build or completed multi-region functionality is claimed yet.

See:
- [Project specification](docs/PROJECT_SPEC.md)
- [Technical roadmap](docs/TECHNICAL_ROADMAP.md)
- [Build and legal notes](docs/BUILD_AND_LEGAL_NOTES.md)

## Core direction

- HeartGold is the intended base game.
- Five distinct regions are the long-term target, connected through believable transport.
- Exploration should feel more open and less rigidly linear than the original games.
- Gym progression should support flexible order with progression-aware challenge.
- Wild Pokémon should feel like part of living habitats, with time, weather, territory, and behavior influencing encounters.
- Battles remain traditional, turn-based Pokémon battles.
- Distant areas should use lightweight summarized simulation; nearby areas can receive richer detail.

## Development principles

1. Prove the toolchain and build process before changing game systems.
2. Inspect the engine before committing to technical architecture.
3. Build a small, stable vertical slice before expanding the world.
4. Keep changes testable and reversible.
5. Never claim a feature works until it has been built and tested.

## Legal and asset policy

This repository must not contain a copyrighted commercial ROM, BIOS, or extracted game assets. Development should use a lawfully obtained matching base ROM locally. Share patches and original project code only, and only in ways consistent with applicable law and the rights of the original creators.
