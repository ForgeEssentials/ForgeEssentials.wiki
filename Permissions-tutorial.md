# Basics

See also: [Detailed explanation of the permission system](Permissions-System-and-Zones) and [Permission command-reference](Permission-Commands)

## Permission commands

Permission-rules are always stored either player-based or group-based. To set permissions use the command  
`/p user <USER> allow|deny|clear [ZONE] <PERMISSON>` for players or  
`/p group <GROUP> allow|deny|clear [ZONE] <PERMISSON>` for groups

## Groups

There exist some special, internal groups:
* `_ALL_` is the global group applying to all players
* `_GUEST_` is the group applying to all players that are in no group
* `_OPS_` is the group applying to all OPs on a server

### Creating groups

You can create new groups with `/p group <GROUPNAME> create`

## Zones

The optional __[ZONE]__ parameter specifies, if the rule should be used globally, or only in certain worlds/regions.  
There exist three types of zones that can be used on a server:
* Server zone:  
  The default zone that is used if no __[ZONE]__ parameter is specified.  
  Rules in this zone apply to all players on the whole server.
* Wolrd zone:  
  World zones are automatically created for each world.  
  Rules in this zone apply to players that are in the specified world (dimension).
* Area zone:  
  Area are regions that can be created with `/area define <NAME>`.  
  Rules in this zone apply only to players that are currently in the specified area.

### Finding zones

You can find zones for your current position with `/p list zones`

## Areas

Areas are managed with the `/area` command. You can list areas with `/area list [PAGE]`.

### Creating areas

First you need to make a selection for the region. This can be done with worldedit if installed, or `//fewand`.

After that you can define an area with `/area define <NAME>` where `<NAME>` can be any identifier, that has not been used yet.

### Modifying areas

Areas can be changed with `/area redefine <NAME>` or deleted with `/area delete <NAME>`

### Area entry / exit messages (untested!)

You can set messages that are displayed for players that are entering or leaving any area with `/area entry <AREA> <MESSAGE...>` or `/area exit <AREA> <MESSAGE...>`.