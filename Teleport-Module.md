**Page is not even close to finished**

# Commands

## Back

``/back`` Teleports you back to where you came from.  
Permission node is ``fe.teleport.back``.  

It is possible to limit what players can teleport back from with ``fe.teleport.back.ondeath`` and ``fe.teleport.back.ontp``.

## Bed

``/bed`` to teleport to the bed you slept in latest.  
Permission node is ``fe.teleport.bed``.  
``/bed <player>`` to teleport to someone elses bed.  
Permission node is ``fe.teleport.bed.others``.

## Home

Command `/home` with permission [`fe.teleport.home`]:  
Teleport to your home location.

Command `/home set` with permission [`fe.teleport.home.set`]:  
Set to your home location.

Command `/home set <playername>` with permission [`fe.teleport.home.other`]:  
Set other players home location.

## PersonalWarp

``/pwarp`` to list your personal warppoints.  
``/pwarp <add|remove> <name>`` to add, at the current position, or remove a personal warppoint.  
``/pwarp goto [name]`` to teleport to a defined personal warppoint.  
Permission node is ``fe.teleport.personalwarp``.

By default it's limited to 10 personal warppoints per player.  

## SetSpawn

## Spawn

## Top

``/top`` to teleport to the topmost block.  
Permission node is ``fe.teleport.top``.  
``/top <player>`` to teleport someone else to the topmost block above them.  
Permission node is ``fe.teleport.top.others``

## Tp

## TPA

## TPAhere

## Tphere

## Tppos

## Warp

``/warp`` to get a list of warppoints.  
Permission node is ``fe.teleport.warp``.  
``/warp <warpname>`` to teleport to a warppoint.  
Permission node is ``fe.teleport.warp.<warpname>``.  
``/warp <set|delete> <warpname>`` to add or remove a warppoint. Warp coordinates are set to where the player is standing.  
Permission node is ``fe.teleport.warp.admin``.