[[https://github.com/gottsch/gottsch-minecraft-Treasure/blob/master/Treasure2-1.12.2/src/resources/treasure2-github-logo.png]]

# Treasure2
<p align="center">
Who doesn't like finding <b>loot</b>? It is always fun to find <b>free stuff</b>!
</p>

The objective to **Treasure2!** is simple - find hidden treasure chests and get the loot!. Treasure chests may be secured by a various assortment of **[locks](#Locks)** and can only be unlocked by finding the corresponding **[keys](#Keys)**. Finding the correct keys is an adventure unto itself.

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

Chests can be discovered in [Graveyards](#graveyards), below the graveyard in treasure [Pits](#pits) (think [Oak Island](https://en.wikipedia.org/wiki/Oak_Island_mystery)), in [Sunken Ships](#ships) or in surface/underwater [Ruins](#ruins). 

# Keys
**Keys** are used to unlock [Locks](#Locks). Most keys have a corresponding [Lock](#Locks) that it is able to unlock. However, there are some special keys that have additional unlocking abilities. Ex. unlocking all METAL locks. To use a key, you must **sneak + use** it.
You can view the key's attributes by hovering over the item in your inventory.

### keys > attributes
* "name" - the name of the key.  
* "rarity" - the [rarity](#Rarities) of the key.  
* (**TODO - Finish)**.  
* (**TODO - Add image of item data)**.   

### keys > standard list
* **Wood Key** (Common)
* **Stone Key** (Common)
* **Iron Key** (Uncommon)
* **Gold Key** (Scarce)
* **Diamond** (Rare)
* **Emerald** (Rare)
* **Ruby** (Epic)
* **Sapphire** (Epic )
* **Spider** (Scarce)
* **Wither** (Scarce)

### keys > specials list
* **[Pilferer's Lock Pick](https://www.dictionary.com/browse/pilferer)**
* **Thief's Lock Pick**
* **Skeleton Key**
* **Metallurgist's Key**
* **Jewelled Key**

# Key Ring
A key ring is a special container that only holds keys. You can save valuable inventory space by placing your keys in a key ring. You can use a key ring to unlock chests just as you would use a key. A key ring will check all keys it contains to determine if the key is able to unlock a lock, and then attempt to unlock it.

# Locks
**Locks** are used to lock treasure chests. All locks have a corresponding [Key](#Keys) that it is used to unlock it. However, certain locks can be unlocked by special keys and lock picks.
You can view the lock's attributes by hovering over the item in your inventory.
You can re-use locks to protect your own loot that is stored in treasure chests.

### locks > list
* **Wood Lock** (Common)
* **Stone Lock** (Common)
* **Iron Lock** (Uncommon)
* **Gold Lock** (Scarce)
* **Diamond Lock** (Rare)
* **Emerald Lock** (Rare)
* **Ruby Lock** (Epic)
* **Sapphire Lock** (Epic )
* **Spider Lock** (Scarce)
* **Wither Lock** (Scarce)

### locks > attributes
* "name" - the name of the lock.  
* "rarity" - the [rarity](#Rarities) of the lock.  
* (**TODO - Finish)**.  
* (**TODO - Add image of item data)**.  

# Coins, Gems, Pearls and Wishing Wells
**Coins** (Silver and Gold), **Gems** (Ruby and Sapphire), and **Pearls** (White and Black) can be found as loot in treasure chests. All of these can be thrown into **Wishing Wells** to generate a random loot item. Each type has a different loot table to generate from, depending on their rarity. The quality of loot increases with the rarity of the item: Silver Coin -> Gold Coin -> Ruby or Sapphire -> White Pearl -> Black Pearl.

# Graveyards

# Pits

# Ruins

# Ships

# Wither Trees

# Mist

# Collectibles
Paintings.

# Mobs
* **Wooden Chest Mimic**
* **Pirate Chest Mimic**
* **Bound Soul**

# Meta Files

# Loot Tables

# Structures / NBTs

# Recipes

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
* "blockStrengthDecayRate" - the minimum and maximum rate at which a block's strength decays as it decyas from one block to another. A value will be randomized between the min. and max. values.
* "blockStrengthDistanceDecayRate" - the minimum and maximum rate that a block loses strength as the distance from "wall" blocks increases.
* "decayRules" - a set of rules to determine how a block decays into other blocks.

### ruleset > decayRules properties
* *block name* - the name of the block being decayed. ex. "minecraft:stonebrick".
* "decayIterations" - the number of times an attempt is made to decay the block.
* "decayProbability" - the probability that a block will decay.
* "decayBlocks" - an ordered list of block id/states that a block decays into. 