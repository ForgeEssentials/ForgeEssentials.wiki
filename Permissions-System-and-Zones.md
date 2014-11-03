**_Last updated for forgeessentials-1.7.10-1.4.0-beta2_**  

# Forge Essentials Permission System

The permission system uses a zone based allocation of rights.
Zones can be of one of the following three types:

1. Server
There exists exactly **one** zone of this type.
Every player belongs to that zone at all times.
This zone is identified by passing a * as zone parameter.

2. World
This kind of zone has no other parameters than the world it belongs to
Every player who is in that world belongs to that zone.

3. Area
World specific zone that covers a defined area (XYZ).
Only players that are currently inside that area belong to that zone.

Zones have priorities which should be managed automatically.

Whenever zones are changed, the system will determine the order of priority for all zones with a little algorithm and cache these values for quick access (or just store zones in an ordered list).

The order of zones is determined in the following way (from lowest to highest priority):

1. Global
2. World
3. World-Areas
Sorted by:
    1. Highest priority first - lowest last
    2. Smallest first - bigest area last

Permissions are stored for each pair of either (GROUP | ZONE) or (PLAYER | ZONE) with a parameter that defines whether that permission is a negative or a positive permission.

All pairs of (PLAYER | ZONE) have a higher priority than any (GROUP | ZONE) permissions.

# Example configuration
<table>
  <tr>
    <td>Group</td>
    <td>Zone</td>
    <td>Permission</td>
  </tr>
  <tr>
    <td>*</td>
    <td>* = GLOBAL</td>
    <td>+build and all default permissions</td>
  </tr>
  <tr>
    <td>GUEST</td>
    <td>* = GLOBAL</td>
    <td>-build</td>
  </tr>
  <tr>
    <td>MEMBER</td>
    <td>* = GLOBAL</td>
    <td>+build</td>
  </tr>
  <tr>
    <td>* = DEFAULT</td>
    <td>W: adventure</td>
    <td>+gamemode.adventureonly</td>
  </tr>
  <tr>
    <td>* = DEFAULT</td>
    <td>A: city</td>
    <td>-PVP</td>
  </tr>
  <tr>
    <td>* = DEFAULT</td>
    <td>A: arena</td>
    <td>+PVP</td>
  </tr>
  <tr>
    <td>KNIGHTS</td>
    <td>A: city</td>
    <td>+PVP
(Knight of the city - can fight anywhere)</td>
  </tr>
  <tr>
    <td>REFEREE</td>
    <td>A: arena</td>
    <td>-PVP, +invulnerable
(he cannot be hurt while in arena to monitor matches)</td>
  </tr>
  <tr>
    <td>MEDIC</td>
    <td>A: infirmary</td>
    <td>+heal.others</td>
  </tr>
  <tr>
    <td>(player) PromotedPlayer</td>
    <td>* = GLOBAL</td>
    <td>+perm.givepumpkinhead
(example for a per-player permission)</td>
  </tr>
</table>


# Flatfile formats
There are currently two proposals for flatfile format.

````
<group>		Name of the group
<player>	Name of the player
<world>		Name of the world
<area>		Name of the area
````

"permissions/" is the root directory for storing permissions and is used here just as a placeholder to recognize the folder structure.

Files that are not used any more will be automatically removed on next server startup.

## Full flatfile format (default permission storage)
````
./server.xml							server data
./groups/<group>.txt					global group-permissions
./players/<player>.txt					global player-permissions

./<world>/world.xml						world data
./<world>/groups/<group>.txt			world specific group-permissions
./<world>/players/<player>.txt			world specific player-permissions

./<world>/<area>/area.xml				area data
./<world>/<area>/groups/<group>.txt		area specific group-permissions
./<world>/<area>/players/<player>.txt	area specific player-permissions
````

Group permission files are identified by their filename e.g. "OWNERS.txt" represents the group “OWNERS". A group-permission file would look like the following example:
````
#Permissions for group OWNERS
#Mon Sep 29 02:27:03 CEST 2014
*=true
fe.internal.group=true
fe.internal.group.priority=10
fe.internal.prefix=[OWNER]
fe.internal.suffix=
````

Player permission files are stored by playername only for convenience. The actual player identifications are stored as pseudo-permissions inside the file:

````
#Permissions for user ForgeDevName with UUID 040a63f0-e153-3f49-84a8-b60ca564e69f
#Mon Sep 29 02:27:03 CEST 2014
fe.commands.time=true
fe.commands.heal=true
fe.internal.player.groups=OWNERS,_OPS_
fe.internal.player.name=ForgeDevName
fe.internal.player.uuid=040a63f0-e153-3f49-84a8-b60ca564e69f
fe.internal.prefix=[MASTER]
fe.perm=true
````

## Combined flatfile format
This format is still in development and cannot be used yet!
````
permissions/global.json
permissions/<world>/world.json
permissions/<world>/<zone>.json
permissions/<world>/zones.json		zone definitions
````

It is important, that the name "zones" is not allowed for zone-names.

