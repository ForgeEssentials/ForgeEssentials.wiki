**_Last updated for forgeessentials-1.6.4-1.3.0.4_**  
**_Use [WorldEdit for forge](http://wiki.sk89q.com/wiki/WorldEdit) in MC 1.7.10_**  

**CONFIGURATION**  
The configuration file for this Module can be found in `/ForgeEssentials/WorldControl.config.cfg`  
  
`I:BlocksPerTick=20`  
Specifies how many blocks should be placed per tick. Higher numbers makes `//set` and `//replace` commads progess faster at the cost of more lag.

**USAGE**  
Use the wand command to make a selection, and then make edits to the selection with the other commands.

**COMMANDS**

**Selection commands are in [core](https://github.com/ForgeEssentials/ForgeEssentialsMain/wiki/Core-features)**

**_Set_**  
`//set <id/id:meta/name>`  
`fe.worldcontrol.commands.set`  
Allows a player to set their selection to a given block.  

**_Replace_**  
`//replace <1st> <with>`  
`fe.worldcontrol.commands.set`  
Replaces all instances of the 1st block in the selection with the second.  

**_Undo_**  
`//undo`  
`fe.worldcontrol.commands.undo`  
Undoes the last WorldControl action.  

**_Redo_**  
`//redo`  
`fe.worldcontrol.commands.redo`  
Redoes the last undone action.  

**_Thaw_**
`//thaw`  
`fe.worldcontrol.commands.thaw`  
Thaws the selection area. Melts all ice and snow.  

**_Freeze_**
`//freeze`
`fe.worldcontrol.commands.freeze`  
Turns all the water in the selection into ice.  

**_Snow_**  
`//snow`  
`fe.worldcontrol.commands.snow`  
Puts a layer of snow over the selection.  

**_Till_**  
`//till`  
`fe.worldcontrol.commands.till`  
Turns all dirt in the selection into farmland.  

**_Untill_**  
`//untill`  
`fe.worldcontrol.commands.untill`  
Turns all farmland in the selection to dirt.