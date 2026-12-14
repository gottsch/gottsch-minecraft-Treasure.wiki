# Config

Treasure2 has three config files:

| File | Where | For |
|---|---|---|
| `treasure2-server.toml` | 1.20.1: `<world>/serverconfig/`<br>1.21.1 and 26.1.2: `config/` | Gameplay. The server's settings apply to everyone |
| `treasure2-client.toml` | `config/` | Each player's own display settings |
| `treasure2-common.toml` | `config/` | Logging: level, file size, folder |

The options are the same in every version. How often treasure generates, and what's in it, isn't in the config: see [Loot Tables and Datapacks](Loot-Tables).

## Server

### keysAndLocks

| Option | Default | What it does |
|---|:---:|---|
| `enableKeyBreaks` | true | Keys can break when an unlock fails |
| `enableLockDrops` | true | A lock drops as an item when it's unlocked |
| `pilferersLockPickMaxUses` | 10 | Uses of a Pilferer's Lock Pick |
| `pilferersLockPickCommonSuccessProbability` | 48 | % chance on a Common lock |
| `pilferersLockPickUncommonSuccessProbability` | 32 | % chance on an Uncommon lock |
| `thiefsLockPickMaxUses` | 10 | Uses of a Thief's Lock Pick |
| `thiefsLockPickCommonSuccessProbability` | 60 | % chance on a Common lock |
| `thiefsLockPickUncommonSuccessProbability` | 45 | % chance on an Uncommon lock |
| `thiefsLockPickScarceSuccessProbability` | 30 | % chance on a Scarce lock |
| `<key>KeyMaxUses` | [see table](Keys-and-Locks#keys) | Uses of each key, such as `woodKeyMaxUses`. The One Key and Bone Key have no option |

### wealth

| Option | Default | What it does |
|---|:---:|---|
| `enableVanillaLootModifiers` | true | Puts Treasure2 loot in [Minecraft's own chests](Where-to-Find#in-minecrafts-own-chests) and fishing |

### effects

| Option | Default | What it does |
|---|:---:|---|
| `enableUndiscoveredEffects` | true | Coin particles around a chest nobody has found. Doesn't affect the light it gives off |

### markers

| Option | Default | What it does |
|---|:---:|---|
| `enableSpawner` | true | Gravestones can spawn Bound Souls |
| `spawnerProbability` | 15 | % chance that a gravestone holds one |

### witherTrees

| Option | Default | What it does |
|---|:---:|---|
| `enablePoisonFog` | true | Poison mist under Spanish Moss |
| `enableWitherFog` | true | Wither mist around wither roots |

### wells

| Option | Default | What it does |
|---|:---:|---|
| `scanForItemRadius` | 4 | How far from you, in blocks, a tossed item is noticed |
| `scanForWellRadius` | 1 | How far from the item a well is looked for |
| `scanMinBlockCount` | 2 | How many well blocks must be near the item |
| `cloverProbability` | 5.0 | % chance that each flower around a new well is a Four-Leaf Clover instead. Works from 5.2.2 and 4.2.3 |

### mobs

| Option | Default | What it does |
|---|:---:|---|
| `enableMimics` | true | Chests can be mimics |
| `probability` | 12 | % chance for the plain Minecraft chests in Treasure2's structures. For treasure chests, see [Chest settings](Loot-Tables#chest-settings) |

### maps

| Option | Default | What it does |
|---|:---:|---|
| `enableMaps` | true | Chests can hold a map to another chest |
| `probability` | 20.0 | % chance that a chest holds one |

## Client

### gui

| Option | Default | What it does |
|---|:---:|---|
| `enableCustomChestInventoryGui` | true | Treasure chests use their own screens instead of the plain one |
| `enableFog` | true | White mist around gravestones |
