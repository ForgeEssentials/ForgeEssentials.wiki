A Zone is first and foremost an area definition. Think regions from WorldGuard. You can select an area, and create a zone of that area. Once a zone has been created, you can set permissions on the zone. This means that a permission that may be denied throughout the server, may be allowed in a certain zone, or even the opposite. You may also set permissions to specific players while they are in zones, or specific groups in the zone. This functionality allows the ForgeEssentials to take the role of Towny, PeX, WorldGuard, Residence, or any other permissions and protection system.

## Automagically generated groups, zones, and players
### the \_GLOBAL\_ zone
The GLOBAL zone is a zone the encompasses the entire server. Any permissions set here would be set for players and groups no matter where they are on the server. This allows server-wide ranks or protections.

### \_WORLD\_  zones
The WORLD_ zones are zones that are automatically created for every world that loads on the server. This allows an entire world to be treated as a zone. They are especially useful with MystCraft because it allows you to set permissions for a certain dimension while leaving the GLOBAL permissions intact.

### the \_ZONE\_ group
This is an automatically generated group that stands for the zone. Think of anything set here as a WorldGuard flag. This is usually the place where CommandBlocks, Pistons, and liquids check for their permissions if they are allowed to act in a given zone. It is also a fallback for players and groups. See the examples section for the ZONE group in action.


## The permission check hierarchy
When a permission is checked.. the first thing that happens is the zone the target is in, is found. Lets take a player for example...  

 - 1 - Find the Players Zone.
 - 2 - Check if the Player has this permission allowed in this zone. ? undefined? goto #3
 - 3 - Get all the groups the player is part of in this zone and check them for this permission. ? undefined? goto #4
 - 4 - Get the parent of this zone. goto #1
Using this process, the permission checks will eventually go up to the `_GLOBAL_` zone if they are not defined. If they are not defined in the `_GLOBAL_` zone, then they will default to false.