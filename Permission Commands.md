# Command structure

This tree smbolizes the command structure for the FE permission command.  
The symbol `|` means multiple choice and `<ARG` means an argument that should be replaced.  
Example:  
`/feperm user <USER> allow <ZONE> <PERMISSION>`  
would become  
`/feperm user TestUser allow TestZone fe.commands.*`

***

* `/feperm` or `/p`
  * `user <USER>` display information about the user
    * `allow|deny|clear|true|false`
      * `<PERMISSION>` modify global user permissions
      * `<ZONE> <PERMISSION>` modify zone-specific user permissions
    * `value <ZONE> <PERMISSION> <VALUE>` set permission property
    * `prefix|suffix` show user prefix/suffix
      * `<FIX>` change user prefix/suffix
    * `spawn here|clear|bed` change user spawn
    * `perms` list user-specific permissions
    * `group`
  * `group <GROUP>` display information about the group
    * `create` create the group if it does not exist yet
    * `allow|deny|clear|true|false`
      * `<PERMISSION>` modify global group permissions
      * `<ZONE> <PERMISSION>` modify zone-specific group permissions
    * `value <ZONE> <PERMISSION> <VALUE>` set permission property
    * `prefix|suffix` show group prefix/suffix
      * `<FIX>` change group prefix/suffix
    * `spawn here|clear|bed` change user spawn
    * `perms` list group-specific permissions
    * ~~parent~~ not yet implemented
    * ~~priority~~ not yet implemented
  * `zones` list all existing zones
  * `list` list objects
    * `perms` list of permissions for current user
    * `zones` list of zones
    * `users` list of users
    * `groups` list of groups
  * `test <PERMISSION>` test a permission for the current player
  * `reload` reload permissions from persistence backend
  * `save` save permissions to persistence backend

* `/area`or `/zone`
  * `list` list existing areas
  * `define <AREA>` define area based on current selection
  * `redefine <AREA>` redefine area based on current selection
  * `delete <AREA>` delete area
  * `entry|exit <AREA> <MESSAGE>` set entry|exit message
  * ~~info <AREA>~~ not yet implemented

***

Flattened list of commands
````
/p user <USER>
	display information about user
/p user <USER> allow|deny|clear <PERM>
	modify global user permissions
/p user <USER> allow|deny|clear <ZONE> <PERMISSION>
	modify zone-specific user permissions
/p user <USER> value <ZONE> <PERMISSION> <VALUE
	set permission properties
/p user <USER> prefix|suffix
	show user prefix/suffix 
/p user <USER> prefix|suffix <FIX>
	change user prefix/suffix 
/p user <USER> perms
	list user-specific permissions
/p user <USER> group add<GROUPNAME>
	add user to group
/p user <USER> group remove <GROUPNAME>
	remove user from group

/p group <GROUP>
	display information about the group
/p group <GROUP> create
	create the group if it does not exist yet
/p group <GROUP> allow|deny|clear <PERMISSION>
	global group permissions
/p group <GROUP> allow|deny|clear <ZONE> <PERMISSION>
	modify zone-specific group permissions
/p group <GROUP> value <ZONE> <PERMISSION> <VALUE
	set permission properties
/p group <GROUP> prefix|suffix
	show group prefix/suffix 
/p group <GROUP> prefix|suffix <FIX>
	change group prefix/suffix 
/p group <GROUP> perms
	list group-specific permissions

/p zones
	list all existing zones
/p list perms
	list of permissions for current user
/p list zones
	list of zones
/p list users
	list of users
/p list groups
	list of groups
/p test <PERMISSION>
	test a permission for the current player
/p reload
	reload permissions from persistence backend
/p save
	save permissions to persistence backend


/area define <AREA>
	define area based on current selection
/area redefine <AREA>
	redefine area based on current selection
/area delete <AREA>
	delete area
/area entry|exit <AREA>
	set entry/exit message
````

<br>

<br>

<br>

<br>

## Everything below this point is outdated since 1.7.10

<br>

## Zones
Zones allow multiple areas of layered permissions.  For more detailed information, see the [zones page](https://github.com/ForgeEssentials/ForgeEssentialsMain/wiki/Permissions-System-and-Zones).  For the purpose of this document, however, I will say this:  The root zone is called `_GLOBAL_`.  This is the zone that all WORLD zones reside in.  Each dimension has its own unique Zone.

### "Here"
You can use the keyword "here" to specify the zone you're in.  The zone manager will search for the lowest-level zone, and work its way up to the WorldZones as its highest reach.

## Groups

### Listing Groups
`/p group list`

### Creating Groups
`/p group create <group> [zone]`

Groups are, by default, created in the `_GLOBAL_` zone if you do not specifying a zone.

Each zone can have multiple groups, and groups can be part of multiple zones (this particular feature not yet implemented).  Groups specified under the `_GLOBAL_` zone are frowned upon, but will serve well enough as cross-world group usage in a pinch.

Now for another tag: `_SUPER_`.  Use this ZoneName if you have any group that needs to have its permissions checked FIRST, before anything else.  `_SUPER_` is also global: it spans worlds.  But unlike `_GLOBAL_`, which is always checked last, a player's `_SUPER_` group is always checked first, before any local zones or world zones.

### Modifying Groups
`/p group <group> (prefix|suffix|parent|priority) set <value> [zone]`

You can display the group's current settings by simply using `/p group <group> (prefix|suffix|parent|priority)`.  If you want to change them, simply add a `set <value>` at the end.  Group prefixes use colored markup with the ampersand (&) and the hex characters.  A group's priority is an integer value, ranging from 0-999, 0 being the lowest, 999 being the highest.  Within a zone, a player can be part of multiple groups, and this serves, first, to tell what group's prefix will be added to a player's chat lines, and second, the order in which permission nodes are checked and utilized.
### Modifying Group's Permissions
`/p group <group> (allow|true|deny|false|clear) <perm> [zone]`

Allow == true, deny == false.  You can use this command to change a group's settings.  Allowing a permission will enable anyone in the group in that zone to use it, unless denied by another zone.  Denying will keep anyone in the group from being able to use the node, even if they're allowed in any other zones or in their private permissions, except in the case of `_SUPER_` groups and user permissions.
### Deleting Groups
`/p group delete <group> [zone]`

Like everything else, it defaults to the worldZone if you do not specify a zone.

##Users
Next is the users section.  Users can be a part of many different groups.  A player's permissions are checked before the zone and allowed unless the zone specifically denies them the permission.  This is always the case, except when a player has a `_SUPER_` permission.  Then that is ALWAYS what is used, whether it's allowed or denied.  Any zone that deals with that specific node has no effect on that node.
### Changing Player Settings
`/p user <player> (prefix|suffix) set [<value>]`

Changes the players' prefixes and suffixes. Using the command without `set <value>` will tell you what the player's current personal prefix or suffix is.
### Modifying User Permissions
`/p user <player> (allow|true|deny|false|clear) <perm> [zone]`

This will act for the player the same way its counterpart command does for groups.  There is one variation you can use, however:

`/p user supers <player> (allow|true|deny|false|clear) <perm> [zone]`
Using it this way allows you to modify a player's super permissions, those that are always taken finally, no matter what other groups or zones affect the specified node.
### Player Group Management
`/p user <player> group [set|add|remove] <group_name> [zone]`

Using this without the set, add or remove keywords will allow you to view the player's current group's name.  Using "set" will clear whatever other groups the player is in, either in the specified zone, or in `_GLOBAL_` by default, and add them to the specified group.  Adding merely makes them part of the group in addition to whatever others they may be in, and remove takes them out of the group.

### Viewing Permissions for a User or Group
`/p export`

This command will export all setting to a group of files located in `/ForgeEssentials/Permissions/export/`:

* groups.txt - All groups and their parent, prefix, suffix, priority, and players within the group
* permissionProps.txt - ?
* permissions.txt - All groups and players, along with the specific permissions that apply to each
* players.txt - All players along with their prefix and suffix

##Examples
Any group you create will, by default, be used across all dimensions in your server.

Take a player, AbrarSyed.  You want him to be able to use the afk command, and be able to break and interact with blocks and entitys.

The root permission for the Protection module is `fe.protection`, and there are four subnodes: `allowEdits`, `allowBlockInteractions`, `allowEntityInteractions` and `overrideProtection`.

To easily be able to later assign these permissions to other players we put them on a new group, let's call it Members.  
They need a prefix, too, so let's give them dark green which, when referencing the [Minecraft Color Codes](http://www.minecraftwiki.net/wiki/Formatting_codes#Color_codes), is 2.  Our color identifier is the ampersand (&), so we'll use `&f[&2Member&f]` as the prefix code.  So, here's the sequence of commands we would run:

`/p group create Members`  
`/p group Members prefix set &f[&2Member&f]`  
`/p group Members priority set 10`  
`/p group Members allow fe.protection.allowEdits`  
`/p group Members allow fe.protection.allowBlockInteractions`  
`/p group Members allow fe.protection.allowEntityInteractions`  
`/p group Members allow fe.commands.afk`  
`/p user AbrarSyed group set Members`  
And there you go!

## Default Groups
There are several default groups that are created for you, they are Guests, Members, ZoneAdmins and Owners.
### Guests
Guests have no Protection permissions.  They cannot build or destroy, they cannot right-click to interact with blocks, and they cannot attack mobs or players or interact with villagers. They can however read the rules and use chat.
### Members
Members are allowed to build, destry and interact with both blocks and entitys.  
### Zone Admins
This is set up as a admin group with more permissions then Members
### Owners
Owners, by default, have everything allowed. It is equivalent to the vanilla Minecraft OP status.

### Setting a default group:

`/p default set <;groupname> [zone]`