**_Last updated for forgeessentials-1.6.4-1.3.0.4_**  

**MODLIST**  
When FE starts it writes out all the mods loaded to `./ForgeEssentials/modlist.txt`

**COMMANDS**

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

**BANNING RECIPES**  
If you wish to ban the crafting of an item you write the item id and meta in "S:List" in the file `./ForgeEssentials/banneditems.cfg`

For example, if you want to disable the crafting of `TNT (id=46)` and the `Mining Laser (id=30208:1 and 30208:27)`. For the TNT you just have to put the item id on a new line, but the Mining Laser uses several meta values for charging so you have ban them all by using `-1` as meta.  
Lets see what this looks like in `banneditems.cfg`.
```
# Configuration file

####################
# nocraft
#===================
# Configuration options to make an item uncraftable.
####################
nocraft {
    # Use this format: "id:meta". Use meta -1 to ban ALL variants of an item/block.
    S:List <
        46
        30208:-1
     >
}
```