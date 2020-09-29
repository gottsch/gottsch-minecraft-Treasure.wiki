## Q: Will Treasure2 be availabe for versions of Minecraft after 1.12.2 (ie 1.14.2, 1.15.2, 1.16.x)?
A: Yes, As of 8/2/2020, I am currently working on porting GottschCore (required library) over to 1.15.2. But I am also taking a break from modding during the summer.

## Q: How do I add loot items to Treasure2 chests?
A:
* See [Loot Tables](https://github.com/gottsch/gottsch-minecraft-Treasure/wiki#Loot-Tables) for how loot tables are setup in Treasure2.
* See [Minecraft Loot Tables](https://minecraft.gamepedia.com/Loot_table) for how to edit loot tables.

## Q: Treasure2 / Dungeons2 / GottschCore throws an error when used with Corail Tombstone. How do I fix it?
A: You cannot use my mods with later versions of Corail Tombstone. Tombstone is specifically programmed not to work with my mods at this time. _**There is nothing <u>I</u> can do to "fix" this issue**_. You can download previous versions of Tombstone (version 3.6.8 and prior) or you can copy the Treasure2 github repo, change the MODID, and compile it yourself. There are some drawbacks to this method though. You would have to update all the loot tables to reflect the new MODID in order for Treasure2 specific items to appear in chests. As well, anyone you play with will have to have the same copy as you.

### **Update:** The newest versions of Corail Tombstone has been updated to allow mods to work with it that were previously blocked.