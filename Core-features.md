**_Last updated for forgeessentials-1.6.4-1.3.0.4_**  

**MODLIST**  
When FE starts it writes out all the mods loaded to `./ForgeEssentials/modlist.txt`

**COMMANDS (not available when WorldEdit is installed - please use the WorldEdit selection engine)**

**_Wand_**  
`//fewand [(rebind/unbind)]`  
`fe.core.pos.wand`  
Sets the ability to select areas by rightclicking one corner and leftclicken another to either your fists or an item.  

**_Pos_**  
`//fepos1 (<x> <y> <z>/here)` and `//fepos2 (<x> <y> <z>/here)`  
`fe.core.pos.pos`  
allows selecting points.  

**_Deselect_**  
`//fedesel` or `//deselect` or `//sel`  
`fe.core.pos.deselect`  
Clears the selection.

**_Expand_**  
`//expand [direction] <number>`  
`fe.core.pos.expand`  
Expands the selection with the specified number of blocks in the specified direction or the direction you are looking.  
Valid directions are: North, East, South, West, Up, Down.
