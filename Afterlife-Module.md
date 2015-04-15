# WIKI BELOW OUTDATED

**_Last updated for forgeessentials-1.6.4-1.3.0.4_**  

This module adds a DeathChest (in the form of a player Skull), Potion effects on respawn and adjustable health and hunger levels on respawn. Please note this can conflict with other grave like mods and you may need to disable them to prevent any issues. 

**CONFIGURATION**  
The configuration file is split into multiple categories. Which can all be found in your Forge Essentials directory created by the mod.

_**DeathChest**_  
`B:Enable=true` Enables the creation of DeathChests when a player dies  
`B:EnableXP=true` Enables DeathChests to store the XP of their player onDeath  
`B:enableFencePost=true` Put the DeathChest on a fence post  
`I:protectionTime=300` How long, in seconds, the chest should be protected from being broken by any other than the player who died.

_**respawnStats**_  
Minecraft measures food and health in double the value. So a level of 20 means 10 full hearts/food things.  
`I:foodlvl=20` The food level the player should have when they respawn.  
`I:hp=20` The health level the player should have when they respawn.

_**respawnDebuff**_  
This property is a list of potion effects. They are to be inputted in the format `#ID:#duration:#amplifier`  
[List of potion ids on the Minecraft Wiki](http://minecraft.gamepedia.com/Status_effect#List_of_effects)  
For example, if you want to give them Fatigue I for 150 seconds and Slowness 2 for 60 seconds you would have this list:
```
S:potionEffects <
    4:150:1
    2:60:2
 >
```

**PERMISSIONNODES**

Permission                                             |Description
-------------------------------------------------------|---
`fe.afterlife.deathchest.make`            |Allows the creation of a deathchest when a player dies
`fe.afterlife.deathchest.protectionBypass`|Allows the breaking of any deathchest regardless of protection time
`fe.afterlife.bypassPotions`              |Disables potion effects on death
`fe.afterlife.bypassStats`                |Gives full health and hunger on death regardless of what is configured under respawnStats