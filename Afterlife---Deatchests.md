# Description
This module adds spawns graves in the world (in the form of a player skull) whenever a player dies, which will store the items the player had in his inventory and some of his XP. It also allows to apply potion effects on respawn and allows adjusting the health and hunger levels on respawn. Please note this can conflict with other grave like mods and you may need to disable them to prevent any issues.

# Configuration
For simple global configuration, edit the following settings in [Settings.cfg](Settings.cfg)
- `respawn_hp`
- `respawn_food`
- `respawn_debuffs`
- `grave_enable`
- `grave_safetime`  
  This time after a player died, no other player can access his grave
- `grave_recoverable_xp`
  Factor of XP recoverable from the grave (default 0.25)
- `grave_fence`
  Put the skull on a fence post

# WIKI BELOW OUTDATED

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