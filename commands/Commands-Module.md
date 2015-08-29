# Commands

* [/afk](Command---afk)
* [/bind](#bind)
* [/febiome](#febiome)
* [/bubble](#bubble)
* [/burn](#burn)
* [/febutcher](#febutcher)
* [/capabilities](#capabilities)
* [/doas](#doas)
* [/gamemode](#gamemode)
* [/kit](#kit)

----
### `/afk`
Marks you as away from keyboard. AFK behavior changes depending on permissions.

Refer to [[Permissions|PermissionList.txt]]

----
### `/bind`
You must be holding an item before running any of these commands
* `/bind left|right <command[args]>`  
  Binds a command to left/right-click with the object you are currently holding
* `/bind clear`  
  Clear command from left and right click of the object you are currently holding

----
### `/febiome`
* `/febiome`  
Displays current biome info
* `/febiome list`  
Lists registered biomes
* `/febiome dict`  
Not yet implemented

----
### `/bubble`
Prevents all players from doing anything, until the command is used again.

----
### `/burn`
* `/burn me`  
You must have very good reason to do this (sets you on fire)
* `/burn <player>`  
Sets player on fire

----
### `/febutcher`
`/febutcher [radius] [type] [x, y, z]` Note: all parameters are optional  
**Parameters**
* `[radius]` = Radius to butcher mobs; expected input: number or "world" | default is -1 (currently loaded mobs)
* `[type]` = Mob type to butcher | default is HOSTILE
* `[x, y, z]` = Location to start search | default is currently standing

**Mob Types:**
* ALL
* HOSTILE
* VILLAGER
* TAMMABLE
* TAMED
* GOLEM
* BOSS

----
### `/capabilities`
Change user capabilities like flight, creative etc. (`fe.commands.capabilities`)
* `/capabilities <player>`  
  List available capabilities
* `/capabilities <player> <capability> true|false`  

----
### `/doas`
Run a command as another player (`fe.commands.doas`).
* `/doas <playername> <command...>`

----
### `/gamemode` (alias: `/gm`)
Improved version of `/gamemode` (`fe.commands.gamemode`).
* `/gm`  
  Toggle gamemode of current player (creative > survival, survival/adventure > creative)
* `/gm c|s|a|creative|survival|adventure [player]`  
  Set gamemode of own / another player

----
### `/kit`  
Define and give item-kits (`fe.commands.kit`).
You can set a kit to give players when joining the server the first time (welcome kit) in `Commands.cfg` by setting `kitForNewPlayers` to the name of a kit.
* `/kit`  
  List available kits
* `/kit <name>`  
  Give a kit (`fe.commands.kit.<kitname>`)
* `/kit set <name> [timeout-seconds]`  
  Define a kit from your current inventory (`fe.commands.kit.admin`)  
* `/kit del <name>`  
  Delete a kit.

----
# Outdated

Some commands are missing, been removed, been redefined, or been renamed

**_ChunkLoaderList_**  
`/chunkloaderlist`  
`fe.commands.chunkloaderlist`  
Lists all chunkloaders.

**_Colorize_**  
`/colorize`  
`fe.commands.colorize`  
On rightclick it takes written color codes on signs and changes the text color.

**_Craft_**  
`/craft`  
`fe.commands.craft`  
Portable crafting table in command form.

**_Drop_**  
`/drop <X> <Y> <Z> <ItemID> <Meta> <Quantity>`  
`fe.commands.drop`  
Spawns in an item at the coordinates either as a dropped item or placed inside a targeted inventory.

**_Enchant_**  
`/enchant <enchantmentname> <level>`  
`fe.commands.enchant`  
Enchants the item you are currently holding to the specified numeric level.

**_Enderchest_**  
`/enderchest` or `/echest`  
`fe.commands.enderchest`  
Opens your vanilla enderchest inventory.

**_Findblock_**  
`/findblock <blockname> [max distance] [amount of blocks] [speed]` or `/fb`  
`fe.commands.findblock`  
Finds where blocks are by name.

**_GetCommandBook_**  
`/getcommandbook` or `/cmb` or `/gcmb`  
`fe.commands.getcommandbook`  
Gives you a book with all the commands you are allowed to use.  

**_Give_**  
`/give <playername> <item[:meta]> [amount]`  
`fe.commands.give`  
Gives the specified player the specified amount of the specified item.  Meta and amount are optional.  If not specified, meta defaults to 0, amount defaults to 64.

**_Heal_**  
`/heal`  
`fe.commands.heal`  
Restores your health, hunger and extinguishes them.  
`/heal <playername>`  
`fe.commands.heal.others`  
Restores the target's health, hunger and extinguishes them.

**_InventorySee_**  
`/invsee <playername>`  
`fe.commands.invsee`  
Allows you to see a player's inventory. Top row is their hotbar.

**_Jump_**  
`/jump` or `/j`  
`fe.commands.jump`  
Teleports you to the location you are currently looking at.

**_Kill_**  
`/kill`  
`fe.commands.kill`  
Kill yourself.  
`/kill <playername>`  
`fe.commands.kill.others`  
Kill the specified player.

**_List_**  
`/list` or `/who` or `/online` or `/players`  
`fe.commands.list`  
Gives you a list of all online players.

**_Locate_**  
`/locate <playername>` or `/loc` or `/gps` or `/playerinfo`  
`fe.commands.locate`  
Gives you the position of a player.

**_Modlist_**  
`/modlist [pagenumber]`  
`fe.commands.modlist`  
Prints a list of mods installed on the server.

**_Motd_**
`/motd [(reload)]`  
`fe.commands.motd`  
Get the message of the day or reload it from file.

**_Ping_**  
`/ping`  
`fe.commands.ping`  
Gives the time taken to communicate with the server in milliseconds.

**_Potion_**  
`/potion me <effect> <duration> [amplifier]`  
`fe.commands.potion`  
Applies the specified effect to you for the specified duration.  
`/potion <playername> <effect> <duration> [amplifier]`  
`fe.commands.potion.others`  
Applies the specified effect to the specified player for the specified duration.

**_Pulse_**  
`/pulse <X> <Y> <Z> [PulseLength]`  
`fe.commands.pulse`  
Causes a redstone pulse at the specified coordinates. Default Pulse Lenght is 1 tick.

**_Push_**  
`/push <X> <Y> <Z>`  
`fe.commands.push`  
Pushes a button/lever at the specified coordinates.

**_Remove_**  
`/remove <radius> <x, y, z>`  
`fe.commands.remove`  
Removes all dropped items within the specified radius around the specified point, or 15 blocks by default.

**_Rename_**  
`/rename <name>`  
`fe.commands.rename`  
Renames the item you are currently holding.

**_Repair_**  
`/repair`  
`fe.commands.repair`  
Restores your currently held item to an undamaged state.  
`/repair <playername>`  
`fe.commands.rename`  
Restores the specified players currently held item to an undamaged state.

**_Rules_**  
`/rules [(book)]`  
`fe.commands.rules`  
Tells you the rules of the server in chat or as a book.  
`/rules add <ruletext>`  
`fe.commands.rules.edit`  
Creates a new rule.  
`/rules remove <rulenumber>`  
`fe.commands.rules.edit`  
Removes the rule at the specified number.  
`/rules <rulenumber> <newruletext>`  
`fe.commands.rules.edit`  
Changes the rule text for the specified number.  
`/rule <rulenumber> <newrulenumber>`  
`fe.commands.rules.edit`  
Moves the specified rule to a new number

**_ServerDo_**  
`/serverdo <command>`  
`fe.commands.serverdo`  
Run a command as if it was run from the server console.

**_ServerSettings_**  
`/serversettings [option] [value]` or `/ss`  
`fe.commands.serversettings`  
Gets available options or sets them to the specified value.

**_Smite_**  
`/smite [(me)]`  
`fe.commands.smite`  
Strike the block your are looking at with lightning, or specify "me" to strike yourself.  
`/smite <playername>`  
`fe.commands.smite.others`  
Strike the specified player with lightning.

**_SpawnMob_**  
`/spawnmob <mobname> <amount> [<x> <y> <z>] [dimension]`  
`fe.commands.spawnmob` 
Spawns the specified mob where you are looking or at the specified coordinates.

**_Time_**  
`/time [dimID, none for all] <(freeze/lock/set/add)> <(<number>/day/night)>`  
`fe.commands.time`  
Manipulate time by either freezing it or locking it to the current part of the cycle or set it or add to it.

**_Vanish_**  
`/vanish`  
`fe.commands.vanish`  
Make yourself invisible to other players.

**_VirtualChest_**  
`/virtualchest` or `/vchest`  
`fe.commands.virtualchest`  
Opens a virtual chest with the size of a double chest.

**_Weather_**  
`/weather [DimID, none for all] <(rain/storm)> [(on/off)]`  
`fe.commands.weather`  
Manipulates the weather by allowing you to turn on or permanently turn off rain or storm.