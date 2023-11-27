**_Last updated for forgeessentials-1.7.10-1.4.0-beta2_**  

### Example
Meet Bruce: He is a new player who just came to our server.
He would love to own a plot of land, but is scared of random griefers from the outside!

Poor Bruce, what can we do to help him?  
**We make a protected area around a plot of his choice**

ForgeEssential's protection-module allows us to control exactly what players and groups are allowed to do anywhere in the Minecraft universe.
This includes preventing anyone but Bruce to build, destroy or use items in his own plot.

### How it works
You can control permissions for any zone you want.
This could be the whole server, a dimension, or just a small area in a dimension.

In our case we want to control just an area, so we need to define it first.
This can done with the `/area define <name>` command, but first you need to select a region with a wand or with commands (see: `//fewand`).

In our example, we want to control protection permissions, but you can control any other permissions you like for any group or user.

### How to
Bruce is scared of Members griefing his house, so he asks us to make a World Guard around his house.

1. **Select a region**

  Use `//fewand` or `//fepos1` and `//fepos2` to select the region first.  
  Once you have the plot selected, you can use `//expand` command to expand the region a bit underground and into the air:
  ````
  //expand down 80
  //expand up 20
  ````
  If you have the FE client-mod installed, you will see how your selection is much taller now.

2. **Define the area**

  After you made your selection, you can define the area with
  ````
/area define bruce_plot
````
  If you want to change the area after you have defined it, you can do that with
  ````
/area redefine bruce_plot
````
  
3. **Deny protection-permissions for other all players in _bruce_plot_**
  ````
  /p group _ALL_ zone bruce_plot deny fe.protection.break.* fe.protection.place.*
  ````
  You can change `_ALL_` to a default group if you have one.  
  Another possibility would be to use `_GUESTS_` as group, so that all players that have no group (i.e. guests) can't do anything there.
  
4. **Allow protection-permissions for bruce in _bruce_plot_**
  ````
  /p user bruce zone bruce_plot allow fe.protection.break.* fe.protection.place.*
  ````
  This gives _bruce_ access to his own plot.

5. If you have problems getting the protection to work, try the following two commands (I recommend only using one at a time) to test the permissions:
  
  * `/p debug` To show the tested permissions and in which zone and for which group they are registered
  * `/protectdebug` To show the tested protection-permissions
  For both commands to show anything, you need to do some actions in the world with your player.

This is it!  
Bruce has now a very own plot of land, where regular players with group Members can't build or destroy blocks.
They also can't interact with blocks (i.e. open chests), so he's safe now! Yay!