# Versions

| Minecraft | Loader | Treasure2 | GottschCore |
|---|---|---|---|
| 26.1.2 | NeoForge 26.1.2.130+ | 5.2.2 | 2.10.0+ |
| 1.21.1 | NeoForge 21.1.117+ | 5.2.2 | 2.6.0+ |
| 1.20.1 | Forge 47+ | 4.2.3 | 2.5.1+ |

[GottschCore](https://www.curseforge.com/minecraft/mc-mods/gottschcore) is required. Everything else is optional:

| Mod | What it adds |
|---|---|
| [Magic Treasures](https://www.curseforge.com/minecraft/mc-mods/magic-treasures) | Magic jewelry, gems, spells and recipes in treasure chests |
| [Gottsch Books](https://www.curseforge.com/minecraft/mc-mods/gottsch-books) 1.3.0+ | The in-game manual (1.21.1 and 26.1.2) |
| Patchouli | The in-game manual (1.20.1) |

Check each mod's page for the Minecraft versions it supports.

## How they differ

The chests, keys, odds, recipes and config options are the same. What isn't:

| | Forge 1.20.1 | NeoForge 1.21.1 and 26.1.2 |
|---|---|---|
| Server config | `<world>/serverconfig/` | `config/` |
| Loot tables folder | `loot_tables/` | `loot_table/` |
| Structures folder | `structures/` | `structure/` |
| API package | `mod.gottsch.forge.treasure2` | `mod.gottsch.neoforge.treasure2` |
| Loot | | Also has 1.21's mace, heavy core, breeze rods, trial keys and ominous bottles |

## Moving a world

- **1.21.1 to 26.1.2:** works. Chests keep their locks and contents, and unopened ones still fill with treasure. Minecraft can't turn an upgraded world back, so **make a backup first**.
- **1.20.1 to 1.21.1 or later:** not supported. Start a new world, or stay on 1.20.1.

## Changelogs

- [26.1.2](https://github.com/gottsch/gottsch-minecraft-neoforge-Treasure/blob/26.1.2-main/CHANGELOG.md)
- [1.21.1](https://github.com/gottsch/gottsch-minecraft-neoforge-Treasure/blob/1.21.1-main/CHANGELOG.md)
- [1.20.1](https://github.com/gottsch/gottsch-minecraft-Treasure/blob/1.20.1-main/CHANGELOG.md)
