* [Quickstart](#quickstart)
* [Permissions](#permissions)
  * [Block permissions](#block-permissions)
  * [Item permissions](#item-permissions)
  * [Entity permissions](#entity-permissions)
  * [Mob permissions](#mob-permissions)
  * [Zone permissions](#zone-permissions)

# Quickstart

Be sure to read the [**PERMISSION TUTORIAL**](Permissions-tutorial) first, or you won't know how to set up permissions, which control protection.

- **If you are working with protection-permissions and have trouble, always try `/protectdebug` first. It shows you which permissions are checked when you do anything.**

- Look into `./ForgeEssentials/PermissionList.txt` to get help for permissions.

- `/itemperm` shows you the item-permission for the item you are holding in your hand.
The permission-name it prints needs to be appended to the end of the general permission you want to modify.  
Example:  
You want to get the permission for breaking stone blocks. `/itemperm` with stone in hand shows `minecraft.stone.0`. The break-permission is `fe.protection.break`, so the full permission would be  
`fe.protection.break.minecraft.stone.0` or more generalized
`fe.protection.break.minecraft.stone.*`

# Permissions

## Block permissions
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
	<td>Allows interacting with blocks<br>(chests, levers, machines, etc.)</td>
	<td>true</td>
</tr><tr>
	<td>fe.protection.explode.[blockname].[meta]</td>
	<td>Allows blocks to be destroyed by<br> explosions</td>
	<td>true</td>
</tr><tr>
	<td>fe.protection.trample.[blockname].[meta]</td>
	<td>Allows falling upon blocks <br>(e.g. farmland)</td>
	<td>true</td>
</tr>
</table>


## Item permissions
<table><tr>
	<th>Node</th>
	<th>Description</th>
	<th>Default</th>
</tr><tr>
	<td>fe.protection.use.[itemname].[meta]</td>
	<td>Allows using items</td>
	<td>true</td>
</tr><tr>
	<td>fe.protection.inventory.[itemname].[meta]</td>
	<td>Allow or ban certain items.
	<br>Items will be automatically dropped <br>from players if they enter a zone where they are banned.</td>
	<td>true</td>
</tr><tr>
	<td>fe.protection.exist.[itemname].[meta]</td>
	<td>Allow or ban certain items.
	<br>Items will be automatically DESTROYED <br>from players if they enter a zone where they are banned.</td>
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

These permissions need to be set globally (`/p global deny <perm>` or `/p global Zone <area> deny <perm>`) to work. Possible mob-type values are:
- boss
- golem
- hostile
- passive
- tamed
- tamable
- villager
- unknown

Unknown will include any mobs introduced by mods which do not extend any of the existing mob-types.

<table><tr>
	<th>Node</th>
	<th>Description</th>
	<th>Default</th>
</tr><tr>
	<td>
		fe.protection.mobSpawn.natural.[mob-class]<br>
		fe.protection.mobSpawn.natural.type.[mob-type]
	</td>
	<td>Allows natural spawning of mobs</td>
	<td>true</td>
</tr><tr>
	<td>
		fe.protection.mobSpawn.forced.[mob-class]<br>
		fe.protection.mobSpawn.forced.type.[mob-type]
	</td>
	<td>Allows forced spawning of mobs (mob-spawners)</td>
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
	<td>-</td>
</tr><tr>
	<td>fe.protection.zone.damage.interval</td>
	<td>Interval in which players will recieve damage. If set to zero, damage-effect will only be applied once.</td>
	<td>1000</td>
</tr><tr>
	<td>fe.protection.zone.potion</td>
	<td>Applies [potion effects](http://minecraft.gamepedia.com/Potion_effects) to players while they are in the zone. This permission-property is a comma separated list of entries in the format [effect-id]:[duration]:[meta]. For example "9:5:0" will make the player have nausea while he is in the zone.</td>
	<td>-</td>
</tr><tr>
	<td>fe.protection.zone.potion.interval</td>
	<td>Interval in which potion effects are applied to players. If set to zero, effects will only be applied once.</td>
	<td>2000</td>
</tr><tr>
	<td>fe.protection.zone.command</td>
	<td>Execute a command once a players enters / stays in a zone.
	<br> - @p: Player name
	<br> - @u: Player uuid
	<br> - @x: Player X
	<br> - @y: Player Y
	<br> - @z: Player Z
	</td>
	<td>-</td>
</tr><tr>
	<td>fe.protection.zone.command.interval</td>
	<td>Interval in which the command is executed. If set to zero, it will be only executed once, when the player enters the zone.</td>
	<td>0</td>
</tr>
</table>