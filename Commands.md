# Commands

These need operator permission (level 2). Press **Tab** to see the choices for each part.

## /t2 chest

Places a treasure chest.

```
/t2 chest <pos> [chest] [rarity] [direction] [locked] [sealed] [mimic]
```

| Part | What it is | If left out |
|---|---|---|
| `pos` | Where to put it, such as `~ ~ ~` | Required |
| `chest` | Which chest, such as `treasure2:pirate_chest` | Wood Chest |
| `rarity` | Rarity of the loot and locks: `COMMON` to `MYTHICAL`, or a special one such as `WITHER` | Common |
| `direction` | `NORTH`, `SOUTH`, `EAST` or `WEST`, in capitals | `SOUTH` |
| `locked` | Adds at least one lock, and loot for when it's first opened | No locks |
| `sealed` | Adds loot for when it's first opened | An empty chest |
| `mimic` | Makes it a mimic, if that chest [has one](Mimics-and-Bound-Souls#mimics) | Not a mimic |

`locked`, `sealed` and `mimic` need all the parts before them. For a locked Pirate Chest with Scarce loot:

```
/t2 chest ~ ~ ~2 treasure2:pirate_chest SCARCE NORTH locked
```

## /t2 wither_tree

Grows one wither tree. *From 5.1.0 (1.21.1) and 4.2.0 (1.20.1).*

```
/t2 wither_tree <pos> [wither|great] [seed] [scale]
```

`great` grows the main tree of a grove. `scale` is 0.5 to 1. The seed is shown in chat, so you can grow the same tree again.

## /t2 wither_grove

Places a whole [Wither Grove](Wither-Groves). *From 5.1.0 (1.21.1) and 4.2.0 (1.20.1).*

```
/t2 wither_grove <pos>
```

## Useful Minecraft commands

- `/locate structure treasure2:` then **Tab**: finds the nearest graveyard, ruin, well or grove. Graveyards, crypts and mines are `treasure2:dungeon/general`.
- `/place structure treasure2:` then **Tab**: places one where you stand.
- `/gottschbooks get treasure2:manual`: gives you the manual (1.21.1 and 26.1.2, with Gottsch Books).
