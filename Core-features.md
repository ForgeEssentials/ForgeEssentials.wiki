**ModList**  
When FE starts it writes out all the mods loaded to `./ForgeEssentials/modlist.txt`

**Commands**

Command usage      |Permission Node                               |Description
-------------------|----------------------------------------------|---
`//fewand`         |`ForgeEssentials.CoreCommands.select.wand`    |Binds the wand
`//fepos1 //fepos2`|`ForgeEssentials.CoreCommands.select.pos`     |allows selecting points
`//fedesel`        |`ForgeEssentials.CoreCommands.select.deselect`|Clears the selection

**Banning recipes**  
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