# Missions Paths

A NeoForge 1.21.1 mod, made for the Create: Mint & Machine modpack. Mod ID: `missions_paths`.

- Splits the Missions mod's 10 weekly missions between paths, 2 each of Create, Travel, Magic, Farming and Fishing by default, and keeps rerolls in a mission's own path.
- A path with nothing left is filled from the others, so there are always 10. If anything goes wrong, or it's switched off in `paths.json`, the Missions mod picks as usual.
- **Missions data per world (1.0.1):** Missions 0.5.2 fixes its save file to the first world opened in a game session. In single player, opening another world afterwards showed the first world's missions and saved into the first world's folder, and if that world had been deleted, the next save crashed the game. The data now follows the world that is starting, and saving recreates the missions folder if it's missing. Dedicated servers run one world, so nothing changes there.
- Needs Missions 0.5.2 (it patches that version's `DataStorage`).

**Settings:** `config/missions/paths.json`, plus a `"path"` on each sub-mission in `config/missions/missions.json`

## Reporting a problem

Open an issue at [TheSkyFell/missions-paths/issues](https://github.com/TheSkyFell/missions-paths/issues/new/choose). The form asks for the mod and NeoForge versions and a link to the game log (`logs/latest.log`) or crash report.

## Building

```
./gradlew build
```

The jar lands in `build/libs/`. GitHub Actions builds every push; the latest jar and build log are pushed to the `ci-output` branch and attached to each run as an artifact.

The plain-Java rules have unit tests (`./gradlew test`, also run by `build`).

Other mods' classes come from `stubs/`: compile-only stand-ins whose signatures are copied from the exact versions in the modpack. They are never packaged, and CI fails if a stub class ends up in the jar. If a mod this depends on changes its API, update the matching stub.

MIT-licensed (`LICENSE`). Moved here from [TheSkyFell/mint-machine-mods](https://github.com/TheSkyFell/mint-machine-mods), with its history.
