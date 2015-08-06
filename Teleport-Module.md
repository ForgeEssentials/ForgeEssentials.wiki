**Page is not even close to finished**

# Commands

### ``/back``
Teleports you back to where you came from

It is possible to limit what players can teleport back from with ``fe.teleport.back.ondeath``<sup>†</sup> and ``fe.teleport.back.ontp``.

<sub><sup>†</sup> - Note: known bug, this permission is ignored</sub>

### ``/bed``

* ``/bed``  
Teleport to the bed you slept in latest
* ``/bed <player>``  
Teleport ``<player>`` to their bed

### ``/home``
* ``/home``  
Teleport to your home location
* ``/home set``  
Set to your home location.
* ``/home set <player>``  
Set ``<player>``'s home location

### ``/pwarp`` PersonalWarp

* ``/pwarp``  
List your personal warppoints  
* ``/pwarp <add|remove> <name>``  
Add or remove, at the current position, a personal warp point  
* ``/pwarp goto [name]``  
Teleport to a defined personal warp point

By default, each player is limited to 10 personal warp points.  

### ``/setspawn``

* ``/setspawn here``  
Set spawn to your current location  
* ``/setspawn x y z dim``  
Set spawn to specified location (dim = 0 is overworld)  
* ``/setspawn clear``  
Clear spawn point, defaults back to Minecraft created spawn point  
* ``/setspawn bed enable|disable``  
Allow or disallow bed spawning in the global zone

The ``/setspawn`` command is an alias for setting the global permission for ``fe.perm.setspawn``

### ``/spawn``

* ``/spawn`` 
Teleport to the current spawn point  
* ``/spawn <player>``  
Teleport ``<player>`` to their spawn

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