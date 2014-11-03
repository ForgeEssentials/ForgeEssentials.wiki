# NOTE: Permissions and commands mentioned here may be outdated

---

## In the beginning there was Chaos

Welcome to this little tutorial and/or bank of ideas how to use Permissions and Zones to improve your server and add new features.

You will find few examples here and you can practice by copying them into your server/singleplayer test world.

No matter if you find the knowledge on this page useful or not, remember this:

**Creativity is all that matters**

By using imagination and creativity you can accomplish things that developers of ForgeEssentials didn't even think of.

So, what are you waiting for?

Read this page to find out more or proceed to implementing your own ideas on your server!

**NOTE:** This page was created based on a working beta build: 1.5.1-1.2.1.43 and will be continued with next releases.	

## Credits

**This page was created, written and is being maintained by [Dravic](https://github.com/Dravic)**

## Let's get started

Most of the stuff here is adaptation of mechanics found among Bukkit plugins.

All you need to implement them to your server is Forge Essentials.

Remember, Permissions are easy to edit in flatfile (config outside of Minecraft), but you can work from ingame and it will work just as well. =)

## Quick list of examples

**You can quickly jump to an example of choice.**

[World Guard](https://github.com/ForgeEssentials/ForgeEssentialsMain/wiki/Use-of-ForgeEssentials-in-practice#world-guard)




## World Guard
[Come back to the quick list](https://github.com/ForgeEssentials/ForgeEssentialsMain/wiki/Use-of-ForgeEssentials-in-practice#quick-list-of-examples)



### Requirements
ForgeEssentials, Protection submod



### Example
Meet Bruce: he is a new player who just came to our server.
He would love to own a plot of land, but is scared of random griefers from the outside!

Poor Bruce, what can we do to help him?  
**We make a World-Guard around a plot of his choice**

World Guard is disabling or allowing specific permissions for specific groups or players in specific area.
I.e. preventing anyone but Bruce to build, destroy or use items in his own plot.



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

  After you made your selection, you can define the area with `/area define bruce_plot`  
  If you want to change the area after you have defined it, you can do that with `/area redefine bruce_plot`
  
3. **Deny protection-permissions for other all players in _bruce_plot_**

  `/p group _ALL_ zone bruce_plot deny fe.protection.allowBlockInteractions fe.protection.allowEdits`
  
  You can change `_ALL_` to a default group if you have one.  
  Another possibility would be to use `_GUESTS_` as group, so that all players that have no group (i.e. guests) can't do anything there.
  
4. **Allow protection-permissions for bruce in _bruce_plot_**

  `/p user bruce zone bruce_plot allow fe.protection.allowBlockInteractions fe.protection.allowEdits`
  
  This gives _bruce_ access to his own plot.

This is it!  
Bruce has now a very own plot of land, where regular players with group Members can't build or destroy blocks.
They also can't interact with blocks (i.e. open chests), so he's safe now! Yay!

[Come back to the top of World Guard example](https://github.com/ForgeEssentials/ForgeEssentialsMain/wiki/Use-of-ForgeEssentials-in-practice#world-guard)