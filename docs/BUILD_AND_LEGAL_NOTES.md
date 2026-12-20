# Build and Legal Notes

## Build environment

Pokémon HeartGold is a Nintendo DS title. Building a decompilation-based project requires a compatible development toolchain and a legally obtained matching base ROM for the build process.

The intended upstream technical foundation is the community-maintained `pret/pokeheartgold` decompilation. Its current installation instructions and tool versions must be checked before setting up a build.

A phone-only workflow is not assumed to be sufficient for local compilation. Investigate a trusted cloud development environment or CI runner, but do not upload a commercial ROM or extracted copyrighted game assets to a third-party service unless the user has verified that the service and its terms permit that use and the upload is lawful.

## Repository hygiene

Do not commit:
- Commercial ROM files or BIOS files.
- Extracted copyrighted graphics, music, scripts, or other game assets.
- Private keys, access tokens, passwords, or personal account data.
- Build outputs that contain copyrighted game content.

Do commit:
- Original source code.
- Original documentation and design specifications.
- Original assets created for this project, with clear provenance.
- Build scripts and configuration that do not bundle copyrighted assets.
- Test notes and reproducible instructions.

## Distribution

Do not distribute a complete modified ROM. The intended distribution model, if legally appropriate, is an original patch that users apply to a compatible ROM they obtained lawfully. A patch may still contain copyrighted material, so review its contents and applicable law before publishing.

This document is practical project hygiene, not legal advice. The project must respect Nintendo's and other rights holders' intellectual property.

## Current verification status

- Repository write access: confirmed by successful commits.
- Toolchain: not yet verified in this repository.
- Matching base ROM: not supplied or inspected here.
- Clean build: not yet performed.
- Playable ROM hack: not yet produced.
