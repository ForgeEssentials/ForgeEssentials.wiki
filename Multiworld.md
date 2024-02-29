# Quickstart

Multiworld allows dynamic creation of new, individual dimensions in Minecraft.

# Commands

## /mw - Multiworld management

`/mw` is the central management command for multiworld and allows creation and deletion of worlds. It has a few sub-commands, which are explained in the following chapters:

### /mw create &lt;name> [provider] [type] [seed] [generatorOptions]

This command allows you to create a new multiworld. Multiworld are referenced by names instead of dimension-IDs, because the dimenion-IDs **can** change upon server restart.

The `provider` argument defines the world-generator of the world.  
On a default forge server without other mods installed these are just the three vanilla types `normal`, `nether` or `end` (please not that we had some problems with end-worlds so we suggest not using that one yet!).

The `type` argument is currently only useful in combination with the `normal` world provider.  
It controls the same parameters as the world-type setting in server.properties file or in the "create new world" dialog of the minecraft client.  
Currently the following values are supported:
- default
- flat
- largeBiomes
- amplified

The `seed` defines the seed used for random generation. If you want to define `generatorOptions` then just enter `-` as seed to ignore the parameter and generate a random seed.

The `generatorOptions` argument defines generator options. You probably know what you do if you want to define them. You don't need to escape the argument with quotes or similar, just add them to the end of the command. A basic example:
```
{"seaLevel"\:63}
```

### /mw delete &lt;name>

This command deletes a multiworld and all of it's data on disk (except backups), so use it with caution.

### /mw list

- `/mw list worlds`  
  Lists all multiworlds with their names
- `/mw list providers`  
  Lists all available providers, including world-providers which come from other mods
- `/mw list worldtypes`  
  Lists all available worldtypes

## /mwtp &lt;name> [player] [x y z]

Teleports a player to another dimension by it's name (not restricted to multiworlds alone).

Following values are accepted as names:
- Multiworld name
- Dimension-ID
- "surface"
- "nether"
- "end".