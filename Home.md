[[https://github.com/gottsch/gottsch-minecraft-Treasure/blob/master/src/resources/treasure2-github-logo.png]]

> This wiki is currenlty under construction. It will probably be perpetually under construction :)

# Treasure2
<p align="center">
Who doesn't like finding <b>loot</b>? It is always fun to find <b>free stuff</b>!
</p>

The objective to **Treasure2!** is simple - find hidden treasure chests and get the loot! Treasure chests may be secured by a various assortment of **[locks](#Locks)** and can only be unlocked by finding the corresponding **[keys](#Keys)**. Finding the correct keys is an adventure unto itself.

_Current Versions_
**Minecraft**: **1.12.2**
**Forge**: **14.23.5.2768**

# Config
Beginning with v1.7.0 all config files have been merged into one main config (treasure2-cX.X.cfg). The config filename is appended with a version so that any developmental updates to the config that may cause conflicts will not interfere with previous versions. See the [config page](Config) for more detatils.

# Rarities
There are five (5) levels of rarity that apply to [chests](#Chests), [keys](#Keys), [locks](#Locks), and [loot tables](#Loot-Tables). These levels give a general indication of the probability that an item will be generated. Corresponding items generally have the same or similar rarity. Ex. a Common chest can be locked with Common and/or Uncommon locks. This chest would use a Common loot table.

* **Common**
* **Uncommon**
* **Scarce**
* **Rare**
* **Epic**

# Chests
Chests of various shapes and sizes can be discovered. Each chest having a different rarity which determines the likelihood of it being generated and the quality of its treasure. Each chest can have a varying number of locks that will require the appropriate key(s) to open.

### chests > list

* **Wooden Chest** (Common)
* **Moldy Crate** (Common)
* **Crate** (Uncommon)
* **Ironbound Chest** (Uncommon)
* **Pirate Chest** (Scarce)
* **Iron Strongbox** (Scarce)
* **Wither Chest** (Scarce)
* **Skull Chest** (Scarce)
* **Gold Strongbox** (Rare)
* **Safe** (Rare)
* **Gold Skull** Chest (Rare)
* **Dread Pirate Chest** (Epic)
* **Compressor Chest** (Epic)
* **Cauldron** Chest (Epic)
* **Spider** Chest (Rare)
* **Viking** Chest (Uncommon)
* **Cardboard Box** (Common)
* **Milk Crate** (Common)
* **Crystal Skull** (Epic)

Chests can be discovered in [Graveyards](#graveyards), below the graveyard in treasure [Pits](#pits) (think [Oak Island](https://en.wikipedia.org/wiki/Oak_Island_mystery)), in [Sunken Ships](#ships) or in surface/underwater [Ruins](#ruins). 

# Keys
**Keys** are used to unlock [Locks](#Locks). Most keys have a corresponding [Lock](#Locks) that it is able to unlock. However, there are some special keys that have additional unlocking abilities. Ex. unlocking all METAL locks. To use a key, you must **sneak + use** it.
You can view the key's attributes by hovering over the item in your inventory.

### keys > attributes
* "name" - the name of the key.  
* "category" - the category that the key belongs to. Can be one of: BASIC, METALS, GEMS, MAGIC, POTION, MOB, CRYPTID, MYTHICAL, WITHER, UNIQUE. (Currently only basic, metals, gems, mob and wither are used).
* "rarity" - the [rarity](#Rarities) of the key. Indicates the likelihood of finding the key in treasure loot.
* "breakable" - indicates whether the key can break. Keys will break if the success probability is not met or if used in the incorrect lock(s).
* "craftable" - indicates whether the key can be crafted.
* "max. uses" - the number of times a key can be used successfully or unsuccessfully.

> **Note**: Keys are non-stackable. However, keys are mergeable. By placing 2 keys in an [anvil](https://minecraft.fandom.com/wiki/Anvil) you can merge them, which will combine their max. uses in the resultant key, up to a max of 1000 uses.

### keys > standard list
* ![wood_key](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/wood_key.png) **Wood Key**
  * Rarity = Common
  * Category = Elemental
* ![stone_key](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/stone_key.png) **Stone Key** (Common | Elemental)
* ![ember_key](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/ember_key.png) **Ember Key** (Scarce | Elemental)
* ![leaf_key](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/leaf_key.png) **Leaf Key** (Uncommon | Elemental)
* ![iron_key](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/iron_key.png) **Iron Key** (Uncommon | Metals)
* ![gold_key](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/gold_key.png) **Gold Key** (Scarce | Metals)
* ![diamond_key](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/diamond_key.png) **Diamond** (Rare | Gems)
* ![emerald_key](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/emerald_key.png) **Emerald** (Rare | Gems)
* ![ruby_key](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/ruby_key.png) **Ruby** (Epic | Gems)
* ![sapphire_key](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/sapphire_key.png) **Sapphire** (Epic | Gems)
* ![spider_key](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/spider_key.png) **Spider** (Scarce | Mob)
* ![wither_key](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/wither_key.png) **Wither** (Scarce | Wither)


### keys > specials list
* **![pilferers_lock_pick](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/pilferers_lock_pick.png) [Pilferer's Lock Pick](https://www.dictionary.com/browse/pilferer)**
  * Unlocks **common** and **uncommon** locks
  * Rarity = common
  * Breakable = true
  * Craftable = true
  * Success Probability: common = 24%, uncommon = 12%
* **![thiefs_lock_pick](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/thiefs_lock_pick.png) [Thief's Lock Pick](https://www.dictionary.com/browse/thief)**
  * Unlocks **common**, **uncommon** and **scarce** locks
  * Rarity = uncommon
  * Breakable = true
  * Craftable = true
  * Success Probability: common = 32%, uncommon = 24%, scarce = 16% 
* **Lightning Key**
  * Unlocks all **elemental** locks (wood, stone, leaf, ember)
  * Rarity = scarce
  * Breakable = false
  * Craftable = false
  * Success Probability = 95%
* **![skeleton_key](https://user-images.githubusercontent.com/17928819/90325501-5d0e1780-df4a-11ea-9722-d84eb67d4cf3.png) [Skeleton Key](https://www.dictionary.com/browse/skeleton-key?)**
  * Unlocks **common**, **uncommon**, **scarce**, and **rare** (excluding wither) locks
  * Rarity = rare
  * Breakable = false
  * Craftable = false
  * Success Probability = 95%
* **![metallurgists_key](https://user-images.githubusercontent.com/17928819/90325500-5d0e1780-df4a-11ea-9a80-767ea63e8d18.png) [Metallurgist's Key](https://www.dictionary.com/browse/metallurgist)**
  * Unlocks all **metal** locks (iron and gold)
  * Rarity = rare
  * Breakable = false
  * Craftable = false
  * Success Probability = 95%
* ![jewelled_key](https://user-images.githubusercontent.com/17928819/90302309-40eb7700-de73-11ea-9539-6c16421774e7.png) **Jewelled Key**
  * Unlocks all **gem** locks (diamond, emerald, ruby, sapphire)
  * Rarity = epic
  * Breakable = false
  * Craftable = false
  * Success Probability = 95%

# Key Ring
A key ring ![key_ring](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/key_ring.png) is a special container that only holds keys. You can save valuable inventory space by placing your keys in a key ring. You can use a key ring to unlock chests just as you would use a key. A key ring will check all keys it contains to determine if the key is able to unlock a lock, and then attempt to unlock it.

# Locks
**Locks** are used to lock treasure chests. All locks have a corresponding [Key](#Keys) that it is used to unlock it. However, certain locks can be unlocked by special keys and lock picks.
You can view the lock's attributes by hovering over the item in your inventory.
You can re-use locks to protect your own loot that is stored in treasure chests.

### locks > list
* ![wood_lock](https://user-images.githubusercontent.com/17928819/90846387-016ed000-e336-11ea-96e9-58a722c44be2.png) **Wood Lock** (Common)
* ![stone_lock2](https://user-images.githubusercontent.com/17928819/90846668-a2f62180-e336-11ea-8f95-041fa45a5419.png) **Stone Lock** (Common)
* ![iron_lock](https://user-images.githubusercontent.com/17928819/90846416-1481a000-e336-11ea-961f-d66c931e2d1a.png) **Iron Lock** (Uncommon)
* ![gold_lock](https://user-images.githubusercontent.com/17928819/90846423-18152700-e336-11ea-8a33-cbab7e618b5e.png) **Gold Lock** (Scarce)
* ![diamond_lock](https://user-images.githubusercontent.com/17928819/90846433-1d727180-e336-11ea-96ce-b9acd931b38e.png) **Diamond Lock** (Rare)
* ![emerald_lock](https://user-images.githubusercontent.com/17928819/90846440-206d6200-e336-11ea-9047-874a2d9a9907.png)
 **Emerald Lock** (Rare)
* ![ruby_lock2](https://user-images.githubusercontent.com/17928819/90847213-00d73900-e338-11ea-932b-70948ee54af6.png) **Ruby Lock** (Epic)
* ![sapphire_lock2](https://user-images.githubusercontent.com/17928819/90847208-003ea280-e338-11ea-8403-9cbe6e74699f.png) **Sapphire Lock** (Epic )
* ![spider_lock](https://user-images.githubusercontent.com/17928819/90847207-003ea280-e338-11ea-99cd-77521e9f31a8.png) **Spider Lock** (Scarce)
* ![wither_lock](https://user-images.githubusercontent.com/17928819/90847203-ffa60c00-e337-11ea-9d9a-9e74ef19fd01.png) **Wither Lock** (Scarce)

### locks > attributes
* "name" - the name of the lock.  
* "category" - the category that the lock belongs to. Can be one of: BASIC, METALS, GEMS, MAGIC, POTION, MOB, CRYPTID, MYTHICAL, WITHER, UNIQUE. (Currently only basic, metals, gems, mob and wither are used).
* "rarity" - the [rarity](#Rarities) of the lock. Determines which locks are used when generating chests. ie a chest with a rare loot table will use rare locks.
* "craftable" - indicates whether the key can be crafted.

# Coins, Gems, Pearls and Wishing Wells
**Coins** (Silver ![silver_coin](https://user-images.githubusercontent.com/17928819/82674449-4f7a1780-9c11-11ea-97a4-1f4f9c3e4afd.png) and Gold ![gold_coin](https://user-images.githubusercontent.com/17928819/82674109-d2e73900-9c10-11ea-9472-47e0ae34ceec.png)), **Gems** (Ruby ![ruby](https://user-images.githubusercontent.com/17928819/82674540-77697b00-9c11-11ea-8818-d5394640ded8.png) and Sapphire ![sapphire](https://user-images.githubusercontent.com/17928819/82674537-746e8a80-9c11-11ea-918b-38dcfb8df084.png)), and **Pearls** (White ![white_pearl_10](https://user-images.githubusercontent.com/17928819/82674601-90722c00-9c11-11ea-9144-2df28c98e923.png) and Black ![black_pearl_10](https://user-images.githubusercontent.com/17928819/82674612-9405b300-9c11-11ea-8224-9a1669fde2c8.png)) can be found as loot in treasure chests. **Coins** and **Pearls** can be thrown into **Wishing Wells** to generate a random loot item. Each type has a different loot table to generate from, depending on their rarity. The quality of loot increases with the rarity of the item: **Silver Coin** -> **Gold Coin** -> **White Pearl** -> **Black Pearl**.

# Charms
Charms were introduced in version 1.12.0. A **Charm** is an item that adds buffs/de-buffs when held or in a slotted [Pouch](#Pouches) that is held. There are four Charmed items:
Charmed Silver Coin ![charmed_silver_coin](https://user-images.githubusercontent.com/17928819/89132714-3381d480-d4e4-11ea-9426-87cabe047754.png),
Charmed Gold Coin ![charmed_gold_coin](https://user-images.githubusercontent.com/17928819/89132720-3aa8e280-d4e4-11ea-8d98-f2e8fee082eb.png),
Charmed Ruby ![charmed_ruby](https://user-images.githubusercontent.com/17928819/89132721-3d0b3c80-d4e4-11ea-878d-bbcfd417a6f2.png), and
Charmed Sapphire ![charmed_sapphire](https://user-images.githubusercontent.com/17928819/89132724-3f6d9680-d4e4-11ea-8885-e7531aacd571.png). 
Each type of charmed item can have one or more buffs, with Charmed Silver Coin having the least and weakest, then Gold, then Ruby & Sapphire. These can be configured in the loot tables.

**Buffs / De-buffs**
* Healing: Lesser, Healing, Greater, Grand, Salandaar's Convalescence
* Shielding: Durable, Stout, Hardened, Powerful, Armadillo
* Fullness: Fullness, Sated, Overfed, Gorged, Bursting
* Harvesting: Minor, Harvesting, Major, Grand, Glorious
* Illuminating: Lesser, Illuminating, Greater, Grand, Glorious
* Decay: Lesser, Decay, Greater, Perishing

**Special Charms**
* Angel Blessed
* Miner's Friend
* Fool's Coin
* Medic's Token
* Salandaar's Ward
* Dwarven Talisman
* Adephagia's Bounty
* Mirtha's Torch

# Pouches
Pouches were introduced in version 1.12.0. Pouches can hold [Coins](#Coins-Gems-Pearls-and-Wishing-Wells), [Gems](#Coins-Gems-Pearls-and-Wishing-Wells), [Pearls](#Coins-Gems-Pearls-and-Wishing-Wells) and [Charms](#Charms), saving valuable main inventory space. There are four kinds of pouches: Pouch ![image](https://user-images.githubusercontent.com/17928819/89136472-ee6c9b00-d501-11ea-9321-44d2b898d321.png),
Lucky Pouch ![image](https://user-images.githubusercontent.com/17928819/89136477-f7f60300-d501-11ea-995e-7a2b84eb1704.png),
Apprentice's Pouch ![image](https://user-images.githubusercontent.com/17928819/89136483-004e3e00-d502-11ea-9229-3d94cbfb0727.png), and
Master's Pouch ![image](https://user-images.githubusercontent.com/17928819/89136488-08a67900-d502-11ea-88a9-8052f3621552.png). The first acts a standard container, the latter three each have an increasing number of special slots where you can place [Charms](#Charms). When a pouch is held in one of your hands, any Charms in the pouch slots will be activated.

_Pouch Inventory_ <br/>
![image](https://user-images.githubusercontent.com/17928819/89136851-bf572900-d503-11ea-9ee0-7f1d779f1773.png)

_Master's Pouch Inventory_ <br/>
![image](https://user-images.githubusercontent.com/17928819/89137258-7d2ee700-d505-11ea-8a66-dc903806b7dd.png)

# Graveyards
Graveyards are one of the surface markers that indicate a treasure is in the area. Most of the time the chests  are buried, but lower tier chests can sometimes be found on the surface. Gravestones emit white mist/fog. Graveyards can also spawn [Bound Souls](#Mobs). A Bound Soul can regenerate its health as long as it is within a specific radius of the gravestone that it is bound to.

# Pits
Pits are found under surface markers such as [graveyards](#Graveyards) and crypts. A pit consists of layers of logs, sand, and gravel. This is based off the treasure of [Oak Island](https://en.wikipedia.org/wiki/Oak_Island_mystery) in Nova Scotia, Canada. Pits can range in depth, with the higher tier, rarer chests found deeper. Excavating pits can be dangerous as they can be trapped. Pits can also have structures (rooms) at the bottom. You can configure the likelihood of structures generating by editing the **[config](config/#06_pits)**.

# Ruins
Ruins can be both above ground and underground. By default, ruins are subject to the [decay rulesets](#Decay-Rulesets) so that they will have a range in their state of decay. Treasure chests are found within the ruins.

# Ships
Ships can be found sunken in the ocean and sometimes found on beaches. [Decay rulesets](#Decay-Rulesets) can also be applied to ships, by enabling the option in the ship's nbt file.

# Wither Trees
Wither trees (or groves) are like a mini-biome. They consist of a main wither tree and surrounded by regular wither trees. Regular wither tree spawn [poison mist](#Mist) and the main wither tree spawns [wither mist](#Mist). Buried below the wither trees is the treasure chest. Wither branches and roots can be used to create a [Wither Key](#Keys). [Wither Locks](#Locks) can only be unlocked by Wither Keys.

# Mist
Mists generate in certain areas, such as graveyards and wither groves. They can be dispersed by using a series of torches around their source.
 (All mists render on the client only).
* **Mist** or fog encompasses graveyards. This mist is white in color and is benign - it is for effect only.
* **Poison Mist** can be found surrounding wither trees. It is green in color and will inflict poison on you if you pass through it.
* **Wither Mist** can be found surrounding the main wither tree. It is black in color and will inflict wither on you if you pass through it.

# Collectibles
(TODO)

# Mobs
* **Wooden Chest Mimic**
* **Pirate Chest Mimic**
* **Bound Soul**

# Loot Tables
All chest and wishing well loot tables have been exposed for customization. They can be found at [Minecraft install folder]/config/treasure2/loot_tables/[modid]/[rarity]/. Under each *rarity* subfolder there are 1 or more loot table .json files. These can be edited or new files added. A random file (by rarity) will be selected when populating a chest. 

NOTE: Loot tables are <u>not</u> related strictly to chests by rarity. Ex. a Common chest could use a Common <u>or</u> Uncommon loot table. A Rare chest could use a Rare <u>or</u> Scarce loot table.

# Meta Files
A meta file filename must match it's owning structure's filename, like blockstate, model and item files must match filenames.
(TODO)
### Ex. tower1.json
    {
      "name": "tower1",
      "description": "",
      "author": "gottsch",
      "archetypes": ["surface"],
      "type": "ruin",
      "themes": ["dungeon"],
      "rarities": ["common"],
      "biomeWhiteList": [],
      "biomeBlackList": [],
      "decayRuleSetName": ["default_ruleset", "aged_ruleset", "ruinous_ruleset"]
    }

### meta file properties
* "name" - name of structure (not used in game).
* "description" - description of structure (not used in game).
* "author" - name of the creator of the structure (not used in game).
* "archetypes" - list of main types that the structure belongs to. Values = surface | submerged | subterranean | float | (TODO) (required)
* "type" - the type of structure. A categorization. (not used)
* "themes" -  a list of themes. Used to determine the block set to used. (not used)
* "rarities" - a list of rarities of the structure. Used to determine the likelihood of generation. (not used)
* "biomeWhiteList" - a list of allowed biomes to generate in. Mutually exclusive with biome black list. Supercedes black list if both values are populated. (optional)
* "biomeBlackList" - a list of disallowed biomes to generate in. (optional)
* "decayRuleSetName" - a list of decay rulesets to use for decay processing. (optional)

# Structures / NBTs
(TODO)

# Recipes
**(TODO)**
The **Treasure Tool** is a special item used in recipes to remove collisions between Treasure2 recipes and vanilla minecraft and other mods recipes. It is used in most all the recipes in Treasure2.

| Recipes             ||
:-------------------------:|:-------------------------:
|Treasure Tool|![treasure_tool_recipe](https://user-images.githubusercontent.com/17928819/90326146-dad62100-df52-11ea-8dcb-877e115063c6.png)|
|Pilferer's Lock Pick|![pilferers_lock_pick_recipe](https://user-images.githubusercontent.com/17928819/90353172-91013f80-e013-11ea-922a-8b6037180d0e.png)|
|Thief's Lock Pick|![thiefs_lock_pick_recipe](https://user-images.githubusercontent.com/17928819/90353460-4207da00-e014-11ea-94c2-73bb4fc754b7.png)|
|Spider Key|![spider_key_recipe](https://user-images.githubusercontent.com/17928819/90354329-002c6300-e017-11ea-9b2c-a7ef59551318.png)|
|Wither Key|![wither_key_recipe](https://user-images.githubusercontent.com/17928819/90843733-4b54b780-e330-11ea-8d2c-e326c6ac1b57.png)|
|Ruby Key|![ruby_key_recipe](https://user-images.githubusercontent.com/17928819/90845160-886e7900-e333-11ea-9f69-a6cc47d2826a.png)|
|Sapphire Key|![sapphire_key_recipe](https://user-images.githubusercontent.com/17928819/90845402-fe72e000-e333-11ea-8300-1c8ab0154264.png)|
|Key Ring||
|Pouch|![pouch_recipe](https://user-images.githubusercontent.com/17928819/90845623-675a5800-e334-11ea-9354-548eda3c60b5.png)|
|Skull Chest||
|Gold Skull Chest||
|Gravestone||
|Wither Planks||

# Decay Rulesets
**Decay Rulesets** allow you to control how treasure structures decay when they are generated. There are 3 rulesets that come bundled with the mod -> default_ruleset (medium decay), aged_ruleset (light decay), and ruinous_ruleset (heavy decay). These file can be found at [Minecraft install folder]/config/treasure2/decay/

A ruleset is made up of a few properties and a list of decayRules:

### Ex. partial of default_ruleset.json
    {
      "name": "default",
      "verticalDecayRate": {
        "min": 5.0,
        "max": 10.0
      },
      "initialBlockStrength": 100.0,
      "blockStrengthThreshold": 0.0,
      "blockStrengthDecayRate": {
        "min": 12.5,
        "max": 20.0
      },
      "blockStrengthDistanceDecayRate": {
        "min": 22.0,
        "max": 30.0
      },
      "decayRules": {
        "minecraft:stonebrick": {
          "decayIterations": 5,
          "decayProbability": 20.0,
          "decayBlocks": [
          "minecraft:stonebrick@1",
          "minecraft:stonebrick@2",
          "minecraft:cobblestone@0",
          "minecraft:gravel@0",
          "minecraft:air@0"
          ]
        },
        ...
      }
    }

### ruleset properties
* "name" - the name of the ruleset.
* "verticalDecayRate" - the minimum and maximum rate which the decay increases by, as the y position increases in the structure. A value will be randomized between the min. and max. values.
* "initialBlockStrength" - this is the the initial strength that a block begins with. When a block's strength drops below the "blockStrengthThreshold" value, the block is removed.
* "blockStrengthThresold" - when the block strength drop below with value, it is removed (replaced with air).
* "blockStrengthDecayRate" - the minimum and maximum rate at which a block's strength decays as it decays from one block to another. A value will be randomized between the min. and max. values.
* "blockStrengthDistanceDecayRate" - the minimum and maximum rate that a block loses strength as the distance from "wall" blocks increases.
* "decayRules" - a set of rules to determine how a block decays into other blocks.

In the above ruleset, a block has an initial strength of 100. If the structure is 5 blocks high, the block strength at y=5 will be 50-75 (because the vertical decay rate is a random number between 5-10 * 5 height). If the block is 2 blocks away from a "wall" block (*a wall block is a block that has a supporting block beneath it*), then its strength will be further reduced by 22-30 (blockStrengthDistanceDecayRate * (distance-1)). If the block has decayed, say from stonebrick to mossy stonebrick, it's strength would be further reduced by 12.5-20 (decayStrengthDecayRate * 1). So the blocks final strength would be between -20 and 10.5. If at <= 0 then it would be removed from the structure.

### ruleset > decayRules properties
* *block name* - the name of the block being decayed. ex. "minecraft:stonebrick".
* "decayIterations" - the number of times an attempt is made to decay the block.
* "decayProbability" - the probability that a block will decay.
* "decayBlocks" - an ordered list of block id/states that a block decays into.

In the above decayRules for stonebrick, a "roll" would be performed 5x. If a "roll" of 20 or less was rolled 3x, the current block would decay into cobblestone as it is the third block in the list.

# Commands

## Spawn Chest Command
`Usage: /t2-chest <x> <y> <z> [-rarity <rarity>] [-facing <facing>] [-chest <chest>] [-locked] [-sealed]`

* **rarity**: determines chest and loot
* **facing**: the direction the chest is facing (v1.14.0+)
* **chest**: override which chest to use (loot is still dependent on rarity) (v1.14.0+)
* **locked**: will the chest have locks (v1.14.0+)
* **sealed**: is the chest sealed ie. generates loot on first open (v1.14.0+)
(note: a locked chest is sealed, but a sealed chest is not necessarily locked ie. you can have a loot generating chest without locks).