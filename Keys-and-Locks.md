# Keys
**Keys** are used to unlock [Locks](#Locks). Most keys have a corresponding [Lock](#Locks) that it is able to unlock. However, there are some special keys that have additional unlocking abilities. Ex. unlocking all METAL locks. To use a key, you must **sneak + use** it.
You can view the key's attributes by hovering over the item in your inventory.

## keys > attributes
* "name" - the name of the key.
* "rarity" - the [rarity](#Rarities) of the key. Indicates the likelihood of finding the key in treasure loot.
* "category" - the category that the key belongs to. Can be one of: BASIC, METALS, GEMS, MAGIC, POTION, MOB, CRYPTID, MYTHICAL, WITHER, UNIQUE. (Currently only basic, metals, gems, mob and wither are used).
* "breakable" - indicates whether the key can break. Keys will break if the success probability is not met or if used in the incorrect lock(s).
* "craftable" - indicates whether the key can be crafted.
* "max. uses" - the number of times a key can be used successfully or unsuccessfully.

> **Note**: Keys are non-stackable. However, keys are mergeable. By placing 2 keys in an [anvil](https://minecraft.fandom.com/wiki/Anvil) you can merge them, which will combine their max. uses in the resultant key, up to a max of 1000 uses.

| |Name|Rarity|Category|Breakable|Craftable|Use On|
|--|--|--|--|--|--|--|
|![wood key](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/wood_key.png)|Wood Key|Common|Elemental|Yes|No|Wood Lock|
|![gold key](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/gold_key32.png)|Gold Key|Scarce|Metal|Yes|No|Gold Lock|
## keys > standard list
* ![wood_key](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/wood_key.png) **Wood Key** (Common | Elemental)
* ![stone_key](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/stone_key.png) **Stone Key** (Common | Elemental)
* ![ember_key](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/ember_key_item.png) **Ember Key** (Scarce | Elemental)
* ![leaf_key](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/leaf_key.png) **Leaf Key** (Uncommon | Elemental)
* ![iron_key](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/iron_key.png) **Iron Key** (Uncommon | Metals)
* ![gold_key](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/gold_key.png) **Gold Key** (Scarce | Metals)
* ![diamond_key](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/diamond_key.png) **Diamond** (Rare | Gems)
* ![emerald_key](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/emerald_key.png) **Emerald** (Rare | Gems)
* ![ruby_key](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/ruby_key.png) **Ruby** (Epic | Gems)
* ![sapphire_key](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/sapphire_key.png) **Sapphire** (Epic | Gems)
* ![spider_key](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/spider_key.png) **Spider** (Scarce | Mob)
* ![wither_key](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/keys/wither_key.png) **Wither** (Scarce | Wither)

## keys > specials list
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

## locks > list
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

## locks > attributes
* "name" - the name of the lock.  
* "category" - the category that the lock belongs to. Can be one of: BASIC, METALS, GEMS, MAGIC, POTION, MOB, CRYPTID, MYTHICAL, WITHER, UNIQUE. (Currently only basic, metals, gems, mob and wither are used).
* "rarity" - the [rarity](#Rarities) of the lock. Determines which locks are used when generating chests. ie a chest with a rare loot table will use rare locks.
* "craftable" - indicates whether the key can be crafted.