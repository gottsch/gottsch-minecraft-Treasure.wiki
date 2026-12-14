# Loot Tables and Datapacks

For modpack makers and server owners. Almost everything about treasure is plain JSON, so a datapack can change it.

Paths here are for **1.21.1 and 26.1.2**. On **1.20.1**, the folder is `loot_tables` instead of `loot_table`, and block and item tags are in `tags/blocks` and `tags/items`. The rest is the same.

**Restart the world after changing a datapack.** Treasure2 makes its list of loot tables when the server starts, so `/reload` doesn't find new files. Chests that have been opened keep what they hold.

## Add loot

Put an extra table in an **injects** folder. It's rolled on top of the chest's own loot:

```
data/treasure2/loot_table/injects/chests/<rarity>/<any name>.json
```

`<rarity>` is `common`, `uncommon`, `scarce`, `rare`, `epic`, `legendary`, `mythical`, `skull`, `gold_skull`, `crystal_skull`, `cauldron` or `wither`. (`crystal_skull` goes to the wrong chests before 5.2.2 and 4.2.3.) Wishing wells have folders too: `injects/wishables/<rarity>/`, from `common` to `epic`.

It must be in the `treasure2` namespace, and every pool needs a `name`. This one gives some Rare chests a trident:

```json
{
  "type": "minecraft:chest",
  "pools": [
    {
      "name": "my_items",
      "rolls": { "min": 0, "max": 1 },
      "entries": [
        { "type": "minecraft:item", "name": "minecraft:trident" }
      ]
    }
  ]
}
```

A pool named `treasure` goes into the chest first, while there's room. Everything else is filler. For wishing wells, don't use the name `treasure`: that pool is skipped.

## Change or replace loot

All of these are in `data/treasure2/`:

| To change | Edit |
|---|---|
| How many items a chest rolls | `loot_table/chests/<rarity>/general_chest.json` |
| Which items it can roll | `loot_table/pools/<kind>/<rarity>.json`, where kind is `combat`, `food`, `items`, `potions` or `tools` |
| Keys, coins and gems | `loot_table/pools/treasure/<rarity>_treasure.json` |
| Wishing wells | `loot_table/wishables/<rarity>/default.json` |
| Loot in Minecraft's chests | `loot_modifiers/<rarity>_chests.json` |

Copy the file from the mod into your datapack at the same path and edit it. If a rarity has more than one table in its `chests/<rarity>/` folder, each chest picks one at random.

## Chest settings

How a chest of each rarity is made:

```
data/treasure2/subprocessors/chest/terranean/<rarity>.json
data/treasure2/subprocessors/chest/aquatic/<rarity>.json
```

`terranean` is for land and `aquatic` for the sea. This is Scarce, on land:

```json
{
  "type": "treasure2:standard",
  "rarity": "treasure2:scarce",
  "mimic": 0.2,
  "loot_table_rarities": [
    { "rarity": "treasure2:uncommon", "weight": 10 },
    { "rarity": "treasure2:scarce", "weight": 80 },
    { "rarity": "treasure2:rare", "weight": 10 }
  ],
  "lock_rarities": ["treasure2:scarce", "treasure2:uncommon"]
}
```

| Field | What it does |
|---|---|
| `mimic` | Chance of a mimic, 0 to 1. Only [some chests](Mimics-and-Bound-Souls#mimics) have one |
| `loot_table_rarities` | Rarity of the loot, by weight |
| `lock_rarities` | Which locks it can have. Left out: the chest's own rarity |

Leave `type` as it is.

## How common each rarity is

```
data/treasure2/rarity_weight_sets/terranean/terranean_weights_set.json
data/treasure2/rarity_weight_sets/aquatic/aquatic_weights_set.json
```

A rarity with twice the `weight` is twice as likely, to begin with. Don't add `treasure2:wither` here; it's only for Wither Groves.

## How often treasure generates

These are ordinary Minecraft structure sets, in `data/treasure2/worldgen/structure_set/`:

| File | Spacing | Separation | Holds |
|---|:---:|:---:|---|
| `terranean_treasures_set.json` | 25 | 15 | Graveyards, ruins, surface sites, Wither Groves |
| `aquatic_treasures_set.json` | 40 | 35 | Sunken ships, underwater ruins |
| `wishing_well_set.json` | 50 | 35 | Wishing wells |

Lower both numbers for more treasure. `separation` must stay below `spacing`. Change a structure's `weight` to make it more or less common than the others.

## Where treasure generates

Add biomes, from any dimension, to these biome tags in `data/treasure2/tags/worldgen/biome/`:

| Tag | Used by |
|---|---|
| `terranean` | Graveyards, ruins, surface sites, Wither Groves |
| `temperate` | Ponds and tree rings |
| `wells_general`, `wells_forest`, `wells_jungle`, `wells_desert` | Each kind of well. `wells_desert` is also used by desert ruins |

Sunken ships and underwater ruins use Minecraft's own `#minecraft:is_ocean`.

## Other tags

| Tag | What it controls |
|---|---|
| `treasure2:key/<rarity>`, `treasure2:lock/<rarity>` | The rarity of keys and locks |
| `treasure2:wishable/<rarity>` | What can be tossed in a well, and how good the loot is |
| `treasure2:pouch` | What fits in a pouch |
| `treasure2:chests/rarity/core/<rarity>` (block) | Which chests a rarity can use |
| `treasure2:wells/candidates` (block) | What a Four-Leaf Clover works on |
