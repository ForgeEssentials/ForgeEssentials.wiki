You may run into an issue where CustomNPCs can't perform OP level commands regardless of having enabled command blocks in your relevant plugin/ mod.

This is due to ForgeEssentials blocking the NPC from using commands due to permissions. In this case, it is treating the NPC like a player and must be given permission privileges likewise. 

STEPS TO FIX:

1. Acquire the NPC's player name, to do this, use "/p debug", this will then display all commands run on the server/ client in chat along with the user that performed it.

2. Have your NPC perform a command - The easiest method for this is to have it perform "/ gamemode 1" or similar (You probably will need to remove the "/" from the command line in the NPC).

3. For Example: 
![](https://media.discordapp.net/attachments/264301665815887873/693986552464015380/U2dEI3Q.png)
In this case, the NPC username was "$NPC_@CUSTOMNPCS-MERCHANT".

4. then simply perform the FE permissions command to grand that player (npc) permissions to do commands
"/p user $NPC_@CUSTOMNPCS-MERCHANT allow command.*"

Done.


