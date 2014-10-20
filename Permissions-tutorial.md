# Basics

See also: [Detailed explanation of the permission system](Permissions-System-and-Zones) and [Permission command-reference](Permission-Commands)

## Permission commands

Permission-rules are always stored either player-based or group-based. To set permissions use the command  
`/p user <USER> allow|deny|clear [ZONE] <PERMISSON>` for players or  
`/p group <GROUP> allow|deny|clear [ZONE] <PERMISSON>` for groups

The optional __[ZONE]__ parameter specifies, if the rule should be used globally, or only in certain worlds/regions.  
There exist three types of zones that can be used on a server:
* Server zone:  
  The default zone that is used if no __[ZONE]__ parameter is specified.  
  Rules in this zone apply to all players on the whole server.
* Wolrd zone:  
  World zones are automatically created for each world.  
  Rules in this zone apply to players that are in the specified world (dimension).
* Area zone:  
  Area are regions that can be created with `/area define`.  
  Rules in this zone apply only to players that are currently in the specified area.

### Finding zones

You can find zones for your current position with `/p list zones`