# Chest API

For mod authors: put real Treasure2 chests in your own structures, without making your mod depend on Treasure2.

*From 5.1.0 (NeoForge 1.21.1), 5.2.0 (NeoForge 26.1.2) and 4.1.0 (Forge 1.20.1).*

Treasure2 picks the chest, its rarity, locks, loot and any mimic, and records it for treasure maps, just as it does for its own structures. **Don't place a chest block by hand:** it would have no rarity, no locks and no loot.

Everything is in `TreasureApi`:

- NeoForge: `mod.gottsch.neoforge.treasure2.api.TreasureApi`
- Forge: `mod.gottsch.forge.treasure2.api.TreasureApi`

## Placing a chest

1. Put a marker block of your own in the structure.
2. In your structure processor's `processBlock`, if Treasure2 is loaded, return the result of `generateChest` in place of the marker.
3. In `finalizeProcessing`, call `finalizeChest` for each chest you placed. Only then is the chest's dimension known.

```java
// in processBlock, at your marker
return TreasureApi.generateChest(
        level,
        pos,
        placeSettings.getRandom(pos),
        facing,
        TreasureFeatureTypes.TERRANEAN.get());
```

```java
// in finalizeProcessing, for each chest
TreasureApi.finalizeChest(levelAccessor, pos);
```

- `facing` is the way the finished chest faces, so apply the structure's rotation yourself first.
- Use `TERRANEAN` for land and `AQUATIC` for under water.

Keep these calls in a class that's only loaded when Treasure2 is, so your mod still works without it.

## Choosing the rarity or loot

Longer versions of `generateChest` take these as well, each an `Optional`:

| Argument | What it does |
|---|---|
| `rarity` | Uses this rarity instead of drawing one: for a boss room, say |
| `lootTable` | Uses this loot table. Everything else is still Treasure2's choice |
| `supplementalLootTable` | A table of yours, rolled into the slots still empty after Treasure2 has filled the chest. A full chest gets none |

## Other methods

| Method | What it does |
|---|---|
| `getRarities()` | Every rarity |
| `isTreasureChest(state)` | Whether a block is one of Treasure2's chests |
| `registerWishableHandler(item, handler)` | Your own behaviour when an item is tossed in a well |

To only add your items to Treasure2's chests, you don't need code: [add an injects table](Loot-Tables#add-loot) to your mod's data.
