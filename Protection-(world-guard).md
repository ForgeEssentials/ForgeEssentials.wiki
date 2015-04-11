* [Quickstart](#quickstart)
* [Permissions](#permissions)
  * [Block and item permissions](#block-and-item-permissions)
  * [Entity permissions](#entity-permissions)
  * [Mob permissions](#mob-permissions)
  * [Zone permissions](#zone-permissions)

# Quickstart

Be sure to read the [**PERMISSION TUTORIAL**](Permissions-tutorial) first, or you won't know how to set up permissions, which control protection.

- If you are working with protection-permissions and have trouble, always try `/protectdebug` first.  
It shows you which permissions are checked when you do anything.

- Look into `./ForgeEssentials/PermissionList.txt` to get help for permissions.

- `/itemperm` shows you the item-permission for the item you are holding in your hand.
The permission-name it prints needs to be appended to the end of the general permission you want to modify.  
Example:  
You want to get the permission for breaking stone blocks. `/itemperm` with stone in hand shows `tile.stone.0`. The break-permission is `fe.protection.break`, so the full permission would be  
`fe.protection.break.tile.stone.0` or more generalized
`fe.protection.break.tile.stone.*`

# Permissions

## Block and item permissions
<table><tr>
	<th>Node</th>
	<th>Description</th>
	<th>Default</th>
</tr><tr>
	<td>fe.protection.place.[blockname].[meta]</td>
	<td>Allows placing blocks</td>
	<td>true</td>
</tr><tr>
	<td>fe.protection.break.[blockname].[meta]</td>
	<td>Allows breaking blocks</td>
	<td>true</td>
</tr><tr>
	<td>fe.protection.interact.[blockname].[meta]</td>
	<td>Allows interacting with blocks (chests, levers, machines, etc.)</td>
	<td>true</td>
</tr><tr>
	<td>fe.protection.use.[itemname].[meta]</td>
	<td>Allows using items</td>
	<td>true</td>
</tr>
</table>

## Entity permissions
<table><tr>
	<th>Node</th>
	<th>Description</th>
	<th>Default</th>
</tr><tr>
	<td>fe.protection.interact.entity.[entity-class]</td>
	<td>Allows interacting with entities (villagers, dogs, etc.)</td>
	<td>true</td>
</tr><tr>
	<td>fe.protection.pvp</td>
	<td>If denied for at least one of two fighting players, PvP will be disabled (__BOTH__ players fighting need to have this permission on true).
NOTE: PvP needs to be enabled in general on the server, too.</td>
	<td>true</td>
</tr><tr>
	<td>fe.protection.damageto.[target]</td>
	<td>Controls caused damage. Can be used to prevent players killing villagers for example.</td>
	<td>true</td>
</tr><tr>
	<td>fe.protection.damageby.[source]</td>
	<td>Controls recieved damage. Can be used to prevent players getting damaged by mobs, pets, fire, drowning, hunger, etc.</td>
	<td>true</td>
</tr><tr>
	<td>fe.protection.inventorygroup</td>
	<td>Permission property: Allows separate inventories for different areas. Once this permission changes, because a player entered a new area, his inventory will be swapped with the stored one automatically.</td>
	<td>default</td>
</tr>
</table>


## Mob permissions

These permissions need to be set globally (`/p global`) to work.

<table><tr>
	<th>Node</th>
	<th>Description</th>
	<th>Default</th>
</tr><tr>
	<td>fe.protection.mobSpawn.natural.[mob-class]</td>
	<td>Allows natural spawning of mobs</td>
	<td>true</td>
</tr><tr>
	<td>fe.protection.mobSpawn.forced.[mob-class]</td>
	<td>Allows forced spawning of mobs, for example spawn-eggs.</td>
	<td>true</td>
</tr>
</table>

## Zone permissions
<table><tr>
	<th>Node</th>
	<th>Description</th>
	<th>Default</th>
</tr><tr>
	<td>fe.protection.zone.knockback</td>
	<td>Kicks back players who try to enter the area / zone. Even if a player is teleported into the zone, he will be teleported back to his last position. By that you can even deny players entering a whole world.</td>
	<td>false</td>
</tr><tr>
	<td>fe.protection.zone.damage</td>
	<td>Players will recieve this amount of damage while they are in the zone.</td>
	<td>&emdash;</td>
</tr><tr>
	<td>fe.protection.zone.damage.interval</td>
	<td>Interval in which players will recieve damage. If set to zero, damage-effect will only be applied once.</td>
	<td>1000</td>
</tr><tr>
	<td>fe.protection.zone.potion</td>
	<td>Applies [potion effects](http://minecraft.gamepedia.com/Potion_effects) to players while they are in the zone. This permission-property is a comma separated list of entries in the format [effect-id]:[duration]:[meta]. For example "9:5:0" will make the player have nausea while he is in the zone.</td>
	<td>&emdash;</td>
</tr><tr>
	<td>fe.protection.zone.potion.interval</td>
	<td>Interval in which potion effects are applied to players. If set to zero, effects will only be applied once.</td>
	<td>2000</td>
</tr><tr>
	<td>fe.protection.zone.command</td>
	<td>Execute a command once a players enters / stays in a zone.</td>
	<td>&emdash;</td>
</tr><tr>
	<td>fe.protection.zone.command.interval</td>
	<td>Interval in which the command is executed. If set to zero, it will be only executed once, when the player enters the zone.</td>
	<td>0</td>
</tr>
</table>


---


# EVERYTHING OUTDATED BELOW


---


## ItemUse permission
ForgeEssentials uses an sophisticated algorithm to search for all existing items in Minecraft as of the start of the server. It compiles a list of all of these items, and converts them into permissions. To make the list of generated permissions more manageable, `fe.protection.itemUse.*` has been registerred than all the variations that have you will learn about below. The names are created in the following format: `[source].[block|item].[name|id]`

example for vanilla dirt: `vanilla.block.dirt`

example for BuildCraft DiamondGears : `BuildCraft|Core.item.diamondGearItem`

Sometimes, the algorithm somehow finds multiple items of the same name, thus numbers are appended to the names in order to keep them unique.

`vanilla.item.record`

`vanilla.item.record1`

`vanilla.item.record2`

`vanilla.item.record3`

Sometimes, multiples items are scrunched into a single ItemID like in the case of IronChests.
`IronChest.block.IronChest` Only one name is generated for all the possible types of IronChests there are. 

In order to get arround this, the permissions checked for items when they are used is the following.

if the item is registerred: `fe.protection.itemUse.[source].[block|item].[name].[#damage|#meta]`

if the item somehow evaded registration: `fe.protection.itemUse.unknownSource.unknownType.[#id].[#damage|#meta]`

if you wish to Allow/Deny all an entire ID. Use the name format. if you wish to deny an ID with a specific damage value, simple add the damage value to the end of the permission as the above format.

`IronChest.block.IronChest.0` affects the Iron chest

`IronChest.block.IronChest.1` affects the Gold chest

`IronChest.block.IronChest.6` affects the Obsidian chest

For your convenience, a list of all the generated names and their equivalent itemIDs can be found in `./ForgeEssentials/UnfreindlyItemList.txt`. This file will help you regarding what IDs are mapped to which names and vice versa. It does not however, help you at all when it comes to damage values and meta. For this, it is better to use something like NEI to ascertain the damage values of items. Like all the rest of the permissions, these can be found in `./ForgeEssentials/Permissions/PermissionsList.txt` minus the IDs.


**NOTE THAT THIS PERMISSION HAS TO BE APPLIED TO PLACE BLOCKS!**

## MobSpawn Permissions
Similar to the ItemUse permission, the MobSpawn permission also relies on a list of all the types of mobs. However, unlike the ItemUse list, the MobSpawn list is nearly infallible. Because of this infallibility, a file similar to UnfreindlyItemList.txt is NOT created for mobs, They are only outputted as part of the PermissionsList.txt

format example: `[forced|natural].[mobName]`

Note that the source of the mob is not included in the permission.

`fe.protection.mobSpawn.natural.Ghast`

`fe.protection.mobSpawn.natural.Giant`

`fe.protection.mobSpawn.natural.LavaSlime`


actual permission examples


### Forced vs Natural
Natural spawns are spawns that Minecraft usually does on its own in the world.

Forced spawns are rarely done, but in case they are, a permission exists for them.

# Other Info <a name="other"></a>
As new hooks are added to forge, such as endermen griefing events and creeper explosions, new permissions will be added to stop them.