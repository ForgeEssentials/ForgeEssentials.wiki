## OUTDATED !

**_Last updated for forgeessentials-1.7.10-1.4.0-beta1_**

**CONFIGURATION**  
The configuration file for this can be found in `/ForgeEssentials/WorldBorder/config.cfg`  

**PENALTIES**  
Possible penalties  

**_damage_**  
Hurts the player by the given amount of damage in 1/2 hearts.  

**_executecommand_**  
Executes a given server command, `%p` gets replaced with the players username.  

**_knockback_**  
Teleports the player back to the start of the border.  

**_message_**  
Sends the player a message. You can use color codes.  

**_potion_**  
Applies a potion effect (multiple possible) to a player.  
Format like this: `ID:duration:amplifier`  

**_serverkick_**  
Kicks the player from the server.  
Message to send to the player on the kick screen.  

**_smite_**  
Player is struck by lightning.

**COMMANDS**

**_WorldBorder_**  
`fe.worldborder.admin`  
`/wb <global|world|dimID> [info]`  
Gets info about the (global / world) border.  

`/wb <global|world|dimID> <enable|disable>`  
Enable or disable the border.  

`/wb <global|world|dimID> <center|radius|shape>`  
Set the center (&lt;x y z>), radius (&lt;size>) or shape (&lt;square|round>) of the border.  

**_Filling the border_**  
Permission node is "ForgeEssentials.WorldBorder.filler". Defaults to owners.  
  
`/filler`  
Gets info on all running fillers.  

`/filler [world|dimID]`  
Gets info on the filler for that world.`  

`/filler <world|dimID> <start|stop>`  
Starts or stops the filler for that world. The progress gets saved and resumed.  

`/filler <world|dimID> <reset>`  
Start a new filler in that dimension. Progress made before is lost.  

`/filler <world|dimID> <speed> [newSpeed]`  
Gets or sets the fillers speed.