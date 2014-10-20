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