_Charms_ are enchantment-like buffs and de-buffs. _Charmed items_ are items that contain one or more charms. Silver Coins, Gold Coins, Rubies and Sapphires can contain charms. There are two types of charms and charmed items - [Standard](#Standard-Charms) and [Special](#Special-Charms). [Standard charmed items](#Standard-Charmed-Items) are dynamically generated in treasure chests\loot tables and can not be accessed in the Treasure tab. [Special charmed items](#Special-Charmed-Items) are specific, rare items with multiple standard and special level (and beyond) charms.

Charms have a "Uses" or "Amount" value, which dictates how many times a charm can be used or how much of something (ex. hearts) a charm can provide. Currently, charms can not be recharged, so once its amount is depleted, it no longer works. 
>Ex. A level 1 healing charm can provide a total of 20 hearts, replenishing at a rate of 0.5 hearts/second.

An empty charmed coin can still be cast into a well, as it is still a coin.

***
> **Spoiler Alert!** - This section contains information that is meant to be discovered during the course of playing the mod.
***

### Standard Charmed Items
( this chart may be out of date with version 1.15.0)
| # | Name | # of Charms | Levels |
|---|------|--------|-------|
| 1 | Silver Coin | 1 | 1, 2 |
| 2 | Gold Coin | 2 | 1, 2, 3 |
| 3 | Ruby | 1 | 4 |
| 4 | Sapphire | - | - |

### ![](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/ruby_gold_ring.png) Adornments
Version 1.15.0 introduced _Adornments_. Adornments are small items that someone typically wears on their person - rings, amulets, bracelets, etc. In Treasure2, you can "wear" an adornment by placing it in your hotbar. Adornments contain _slots_ in which a Charm can be added to. To do this, place the adornment and a charmed item on an anvil. The charms in the charmed item will be transferred to the adornment. The number of charms transferred depends on the number of slots available. The number of slots available will be reduced by the number of charms transferred. When a charm runs out, the slot will remain unavailable. To make the slot available again, place the adornment and a gem (ruby or sapphire) on an anvil. Adornments can not contain multiple of the same charm type. Ex. cannot contain 2 healing charms. 

#### Adornment List
| # | Name | Image | Max. Slots |
|---|------|-------|------------|
| 1 | Silver Ring | <img src="https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/silver_ring.png"> | 1 |
| 2 | Gold Ring | <img src="https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/gold_ring.png"> | 2 |
| 3 | Silver Signet Ring | ![](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/silver_signet_ring.png) | 1 |
| 4 | Onyx Ring | ![](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/onyx_gold_ring.png) | 2 | 
| 5 | Diamond Ring | ![](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/diamond_gold_ring.png) | 2 |
| 6 | Emerald Ring | ![](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/emerald_gold_ring.png) | 2 |
| 7 | Ruby Ring | ![](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/ruby_gold_ring.png) | 3 |
| 8 | Sapphire Ring | ![](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/sapphire_gold_ring.png) | 3|
| 9 | Castle Ring | ![](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/castle_ring.png) | 2 |
| 10 | Bracelet | ![](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/gold_bracelet.png) | 4 |
| 11 | Sapphire Amulet | ![](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki/images/items/sapphire_amulet.png) | 4 |


### Charm Levels and Naming
As of version 1.15.0, Charms use a level system that determines their name. (This general naming system can be overridden with charm-specific names by editing/adding to the .lang file(s).)

#### Naming
| Level | Prefix | Suffix |
|-------|--------|--------|
| 1 | Lesser | - |
| 2 | - | - |
| 3 | Greater | - |
| 4 | Grand | - |
| 5 | Huge | - |
| 6 | Massive | - |
| 7 | (forgot to add it!) | - |
| 8 | Giant | - |
| 9 | Cyclopean | - |
| 10 | Colossal | - |
| 11 | - | of the Leviathan |
| 12 | - | of the Demogorgon |
| 13 | - | of the Whale |

Ex. Greater Healing, Huge Healing, Healing of the Whale.


This is a list of the the Charms currently in Treasure2.

### Standard Charms
| # | Charm | Description | Units | Level 1 | Level 2 | Level 3 | Level 4 |
|---| ------| ----------- | ----- | ------- | ------- | ------- | ------- |
|1| Healing     | heals 0.5 hearts/sec | Hearts | <table><tr><td>**Text**</td><td>Lesser</td></tr><tr><td>**Amount**</td><td>20</td></tr></table> | <table><tr><td>**Text**</td><td>Healing</td></tr><tr><td>**Amount**</td><td>50</td></tr></table> | <table><tr><td>**Text**</td><td>Greater</td></tr><tr><td>**Amount**</td><td>100</td></tr></table> | <table><tr><td>**Text**</td><td>Grand</td></tr><tr><td>**Amount**</td><td>200</td></tr></table> |
|2| Shielding   | absorbs x% of damage | Damage | <table><tr><td>**Text**</td><td>Durable</td></tr><tr><td>**Percent**</td><td>50%</tr><tr><td>**Amount**</td><td>20</td></tr></table>|<table><tr><td>**Text**</td><td>Stout</td></tr><tr><td>**Percent**</td><td>60%</tr><tr><td>**Amount**</td><td>50</td></tr></table>|<table><tr><td>**Text**</td><td>Hardened</td></tr><tr><td>**Percent**</td><td>70%</tr><tr><td>**Amount**</td><td>100</td></tr></table>|<table><tr><td>**Text**</td><td>Powerful</td></tr><tr><td>**Percent**</td><td>80%</tr><tr><td>**Amount**</td><td>200</td></tr></table>|
|3| Fullness    | restores 0.5 hunger/sec | Hunger | <table><tr><td>**Text**</td><td>Fullness</td></tr><tr><td>Units</td><td>Hunger</td></tr<tr><td>**Amount**</td><td>20</td></tr></table> | <table><tr><td>**Text**</td><td>Sated</td></tr><tr><td>**Amount**</td><td>50</td></tr></table> | <table><tr><td>**Text**</td><td>Overfed</td></tr><tr><td>**Amount**</td><td>100</td></tr></table> | <table><tr><td>**Text**</td><td>Gorged</td></tr><tr><td>**Amount**</td><td>200</td></tr></table> |
|4| Harvesting  | multiplies the drops x times | Drops | <table><tr><td>**Text**</td><td>Minor</td></tr><tr><td>**Multiplier**</td><td>2</td></tr><tr><td>**Amount**</td><td>20</td></tr></table> | <table><tr><td>**Text**</td><td>Harvesting</td></tr><td>**Multiplier**</td><td>3</td></tr><tr><td>**Amount**</td><td>30</td></tr></table> | <table><tr><td>**Text**</td><td>Major</td></tr><tr><td>**Multiplier**</td><td>4</td></tr><tr><td>**Amount**</td><td>40</td></tr></table> | <table><tr><td>**Text**</td><td>Grand</td></tr><tr><td>**Multiplier**</td><td>5</td></tr><tr><td>**Amount**</td><td>50</td></tr></table> |
|5| Illumination | illuminates every 5 sec | Torches | <table><tr><td>**Text**</td><td>Lesser</td></tr><tr><td>**Amount**</td><td>3</td></tr></table> | <table><tr><td>**Text**</td><td>Illumination</td></tr><tr><td>**Amount**</td><td>6</td></tr></table> | <table><tr><td>**Text**</td><td>Greater</td></tr><tr><td>**Amount**</td><td>12</td></tr></table> | <table><tr><td>**Text**</td><td>Grand</td></tr><tr><td>**Amount**</td><td>20</td></tr></table> |
|6| Decay       | decays 1 heart/5 sec | Hearts | <table><tr><td>**Text**</td><td>Lesser</td></tr><tr><td>**Amount**</td><td>20</td></tr></table> | <table><tr><td>**Text**</td><td>Decay</td></tr><tr><td>**Amount**</td><td>50</td></tr></table> | <table><tr><td>**Text**</td><td>Greater</td></tr><tr><td>**Amount**</td><td>100</td></tr></table> | <table><tr><td>**Text**</td><td>Perishing</td></tr><tr><td>**Amount**</td><td>200</td></tr></table> |
|7| Absolute Shielding<br>(v1.15+)| absorbs 100% of damage | Damage | - | - | - | - |
|8| Fire Resistance<br>(v1.15+) | absorbs x% of fire damage | Damage | - | - | - | - |
|9| Fire Immunity<br>(v1.15+) | absorbs 100% of fire damage | Damage | - | - | - | - |
|10| Life Strike<br>(v1.15+) | inflicts +x% of damage for 1 heart | Damage | - | - | - | - |
|11| Reflection<br>(v1.15+) | reflects x% of damage to all mobs in y radius | Damage | - | - | - | - |
|12| Drain<br>(v1.15+) | drains 0.5 hearts from all mobs in y radius | - | - | - | - |
|13| Ruin<br>(v1.15+) | damages 1 durability of equipment | Durability | - | - | - | - |
|14| Deprecit<br>(v1.15+) | mobs deal +x% damage | Damage | - | - | - | - |
|15| Dirt<br>(v1.15+) | Dirt | Dirt | - | - | - | - |


### Special Charms
| # | Charm | Description | Units | Level X |
|---| ------| ----------- | ----- | ------- |
| 1 | Salandaar's Charm of Convalescence | heals 0.5 hearts/sec | Hearts | <table><tr><td>**Amount**</td><td>300</td></tr></table> |
| 2 | Shield of the Armadillo | absorbs x% of damage | Damage | <table><tr><td>**Percent**</td><td>80%</tr><tr><td>**Amount**</td><td>300</td></tr></table> |
| 3 | Bursting Fullness | restores 0.5 hunger/sec | Hunger | <table><tr><td>Units</td><td>Hunger</td></tr><tr><td>**Amount**</td><td>300</td></tr></table> |
| 4 | Glorious Harvesting | harvests x times the drop | Drops | <table><tr><td>**Multiplier**</td><td>5</td></tr><tr><td>**Amount**</td><td>75</td></tr></table> |
| 5 | Glorious Illumination | illuminates every 5 sec | Torches | <table><tr><td>**Amount**</td><td>30</td></tr></table> |

### Special Charmed Items
| # | Name | Item | Charms | Level |
|---|------|------|--------|-------|
| 1 | Fool's Coin | Silver Coin | Healing, Decay | 2, 2 |
| 2 | Angle Blessed Gem | Ruby | Healing, Shielding, Fullness | 4, 4, 4 |
| 3 | Miner's Friend | Ruby | Illumination, Harvesting | 4, 4 |
| 4 | Medic's Token | Gold Coin | Sal'andaar's Charm of Convalescence | X |
| 5 | Sal'andaar's Ward | Gold Coin | Shield of the Armadillo | X |
| 6 | Dwarven Talisman | Gold Coin | Glorious Harvesting | X |
| 7 | Adephagia's Bounty | Gold Coin | Bursting Fullness | X |
| 8 | Mirtha's Torch | Gold Coin | Glorious Illumination | X |