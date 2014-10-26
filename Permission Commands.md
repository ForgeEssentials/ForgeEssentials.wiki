# Command-tree

This tree smbolizes the command structure for the FE permission command.  
The symbol `|` means multiple choice and `<ARG` means an argument that should be replaced.  
Example:  
`/feperm user <USER> allow <ZONE> <PERMISSION>`  
would become  
`/feperm user TestUser allow TestZone fe.commands.*`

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
    * `priority <PRIO>` set group priority
    * ~~parent~~ not yet implemented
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

# Flattened list of commands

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
/p user <USER> spawn here|clear|bed
	set user spawn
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
/p group <GROUP> spawn here|clear|bed
	set group spawn
/p group <GROUP> priority <PRIO>
	set group priority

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