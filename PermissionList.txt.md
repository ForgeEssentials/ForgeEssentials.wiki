## This is an example for the ./ForgeEssentials/PermissionList.txt file

### Your server may have a different one. If in doubt, please consult the one on your server. This is only provided as a reference and may not be updated.
````
#// ------------ PERMISSIONS LIST ------------ \\#
#// --------------- 2015-4-16 ---------------- \\#
#// ------------ Total amount: 1219 ---------- \\#
#// ------------------------------------------ \\#
cmd.forge                                              # (OP only: true) 
cmd.paidcommand                                        # (OP only: true) 
cmd.sellcommand                                        # (OP only: true) 
fe.TickHandlerCommands.BypassKitCooldown               # (OP only: true) 
fe.afterlife                                           # Permissions for afterlife configuration
fe.afterlife.deathchest                                # (default: true) Allow creation of deathchests
fe.afterlife.deathchest.bypass                         # (OP only: true) Bypass grave protection
fe.afterlife.deathchest.fence                          # (default: true) Put the skull on a spike
fe.afterlife.deathchest.safetime                       # (default: 300) Time in seconds a grave is protected. After this time anyone can take all stuff
fe.afterlife.deathchest.xp                             # (default: 0.25) Ratio of XP that you want to allow someone to keep in a grave. 1 keeps all XP, 0 disables XP recovery.
fe.afterlife.debuffs                                   # Potion effects to apply on respawn (comma separated list of id:duration:amplifier)
fe.afterlife.food                                      # Respawn food
fe.afterlife.hp                                        # Respawn HP
fe.backup                                              # (OP only: true) 
fe.backup.msg                                          # (default: true) 
fe.chat.automessage                                    # (OP only: true) 
fe.chat.bannedwords.admin                              # (OP only: true) 
fe.chat.irc                                            # (OP only: true) 
fe.chat.mail                                           # (default: true) 
fe.chat.msg                                            # (default: true) 
fe.chat.mute                                           # (OP only: true) 
fe.chat.nickname                                       # (default: true) 
fe.chat.nickname.others                                # (OP only: true) 
fe.chat.pm                                             # (default: true) 
fe.chat.r                                              # (default: true) 
fe.chat.unmute                                         # (OP only: true) 
fe.chat.usecolor                                       # (default: true) 
fe.commands                                            # Permission nodes for FE commands module
fe.commands.*                                          # (OP only: true) 
fe.commands.afk                                        # (default: true) /afk Mark yourself as away.
fe.commands.afk.notice                                 # (default: true) 
fe.commands.bind                                       # (OP only: true) /bind <left|right|clear> <command[args]> Bind a command to an object.
fe.commands.bubble                                     # (OP only: true) /bubble [on|off]
fe.commands.burn                                       # (OP only: true) /burn <player> Set a player on fire.
fe.commands.burn.others                                # (OP only: true) 
fe.commands.capabilities                               # (OP only: true) /capabilities [player] [capability] [value|default] Allows you to modify player capabilities.
fe.commands.capabilities.others                        # (OP only: true) 
fe.commands.craft                                      # (default: true) /craft Open a crafting window.
fe.commands.doas                                       # (OP only: true) /doas <player> <command> Run a command as another player.
fe.commands.doas.console                               # (OP only: true) 
fe.commands.drop                                       # (default: true) /drop <X> <Y> <Z> <ItemID> <Meta> <Qty>
fe.commands.enchant                                    # (OP only: true) /enchant [enchantment name] [lvl] Enchants the item you are currently holding.
fe.commands.enderchest                                 # (OP only: true) /enderchest Opens your enderchest.
fe.commands.febutcher                                  # (OP only: true) /butcher [radius|-1|world] [type] [x, y, z] Kills the type of mobs within the specified radius around the specified point in the specified world.
fe.commands.findblock                                  # (OP only: true) /fb <block> [max distance] [amount of blocks] [speed] Finds a block.
fe.commands.gamemode                                   # (OP only: true) /gamemode [gamemode] <player(s)> Change a player's gamemode.
fe.commands.gamemode.others                            # (OP only: true) 
fe.commands.getcommandbook                             # (default: true) /getcommandbook Get a command book listing all commands.
fe.commands.heal                                       # (OP only: true) /heal <player> Heal a player.
fe.commands.heal.others                                # (OP only: true) 
fe.commands.invsee                                     # (OP only: true) /invsee See a player's inventory.
fe.commands.jump                                       # (OP only: true) /jump Teleport to the location you are looking at.
fe.commands.kill                                       # (OP only: true) /kill <player> Commit suicide or kill other players (with special permission).
fe.commands.kill.others                                # (OP only: true) 
fe.commands.kit                                        # (default: true) /kit [name] OR [name] [set|del] <cooldown> Allows you to receive free kits which are pre-defined by the server owner.
fe.commands.kit.admin                                  # (OP only: true) 
fe.commands.locate                                     # (OP only: true) /locate <player> Locates a player.
fe.commands.modlist                                    # (default: true) /modlist Get a list of all mods running on this server.
fe.commands.motd                                       # (default: true) /motd [reload|<message>] Get or set the server message of the day.
fe.commands.motd.edit                                  # (OP only: true) 
fe.commands.noclip                                     # (OP only: true) /noclip [true/false]
fe.commands.ping                                       # (default: true) /ping Ping the server.
fe.commands.plot.list                                  # (default: true) 
fe.commands.potion                                     # (OP only: true) /potion <player> <effect> <duration> [ampl] Give the specified player a potion effect.
fe.commands.potion.others                              # (OP only: true) 
fe.commands.pulse                                      # (default: true) /pulse <X> <Y> <Z> [Pulse Length]
fe.commands.push                                       # (default: true) /push <X> <Y> <Z>
fe.commands.remove                                     # (OP only: true) /remove <radius> <x, y, z> Removes all items within a specified radius from the given coordinates.
fe.commands.rename                                     # (OP only: true) /rename <new name> Renames the item you are currently holding.
fe.commands.repair                                     # (OP only: true) /repair <player> Repairs the item the player is holding.
fe.commands.repair.others                              # (OP only: true) 
fe.commands.rules                                      # (default: true) /rules [#|add|remove|move|change|help] Gets or sets the rules of the server.
fe.commands.rules.edit                                 # (OP only: true) 
fe.commands.serversettings                             # (OP only: true) /serversettings [option] [value] View or change server settings (in server.properties).
fe.commands.smite                                      # (OP only: true) /smite <player> Smite someone.
fe.commands.time                                       # (OP only: true) /time [dimID, none for all] <freeze|lock|set|add> <time (number)|day|night> Manipulate time.
fe.commands.virtualchest                               # (OP only: true) /vchest Open a virtual chest
fe.commands.weather                                    # (OP only: true) /weather <rain|storm|default> [on|off] Allows for permanent manipulation of the weather.
fe.core.info                                           # (OP only: true) 
fe.core.memUsageMsg                                    # (OP only: true) 
fe.core.pos.wand                                       # (default: true) 
fe.economy.addtowallet                                 # (OP only: true) 
fe.economy.convertXP                                   # (default: true) 
fe.economy.getwallet                                   # (OP only: true) 
fe.economy.money                                       # (default: true) 
fe.economy.pay                                         # (default: true) 
fe.economy.plots.buy                                   # (default: true) 
fe.economy.plots.remove                                # (OP only: true) 
fe.economy.plots.set                                   # (default: true) 
fe.economy.plots.set.free                              # (OP only: true) 
fe.economy.removewallet                                # (OP only: true) 
fe.economy.setwallet                                   # (OP only: true) 
fe.internal                                            # Internal permissions - DO NOT TOUCH THESE UNLESS YOU KNOW WHAT YOU DO (WHICH YOU DON'T!)
fe.internal.group                                      # (optional) Permission to keep groups saved, even if they have no permissions set.
fe.internal.group.id                                   # Group ID
fe.internal.group.includes                             # Groups that are included using the included group's priority
fe.internal.group.parents                              # Groups that are included using the including group's priority
fe.internal.group.priority                             # Group priority
fe.internal.player                                     # Player information
fe.internal.player.groups                              # Comma separated list of player groups
fe.internal.player.name                                # Player name
fe.internal.player.uuid                                # Player UUID
fe.internal.prefix                                     # Prefix property node
fe.internal.spawn.bed                                  # (default: true) Player spawn at bed if available
fe.internal.spawn.location                             # Player spawn location property
fe.internal.suffix                                     # Suffix property node
fe.internal.zone.entry                                 # Zone entry message
fe.internal.zone.exit                                  # Zone exit message
fe.multiworld                                          # (OP only: true) 
fe.multiworld.create                                   # (OP only: true) 
fe.multiworld.delete                                   # (OP only: true) 
fe.multiworld.list                                     # (default: true) 
fe.multiworld.teleport                                 # (OP only: true) 
fe.perftools.chunkloaderlist                           # (OP only: true) 
fe.perftools.perfstats                                 # (OP only: true) 
fe.perm                                                # (default: true) Basic usage of permission-management command
fe.perm.*                                              # (OP only: true) 
fe.perm.autoPromote                                    # (OP only: true) 
fe.perm.debug                                          # (default: true) Allow using permission-debug command
fe.perm.group                                          # (OP only: true) Allow basic access to groups (displays infos)
fe.perm.group.fix                                      # (OP only: true) Allow setting group prefix / suffix
fe.perm.group.perms                                    # (OP only: true) Allow modifying group permissions
fe.perm.group.spawn                                    # (OP only: true) Allow setting group spawn
fe.perm.list.groups                                    # (OP only: true) Allow listing groups
fe.perm.list.perms                                     # (default: true) Allow listing all permissions affecting current user
fe.perm.list.users                                     # (OP only: true) Allow listing users
fe.perm.list.zones                                     # (OP only: true) Allow listing zones
fe.perm.reload                                         # (OP only: true) Allow reloading changed permission files
fe.perm.save                                           # (OP only: true) Allow force-saving permission files
fe.perm.setspawn                                       # (OP only: true) Command: /setspawn (here|x y z) | (bed enable|disable)
fe.perm.test                                           # (default: true) Allow testing permission nodes
fe.perm.user                                           # (OP only: true) Allow basic access to users (displays infos)
fe.perm.user.fix                                       # (OP only: true) Allow setting user prefix / suffix
fe.perm.user.perms                                     # (OP only: true) Allow modifying user permissions
fe.perm.user.spawn                                     # (OP only: true) Allow setting user spawn
fe.perm.zone                                           # (OP only: true) Permission nodes for area-management command
fe.perm.zone.*                                         # (OP only: true) 
fe.perm.zone.info                                      # (default: true) 
fe.perm.zone.list                                      # (default: true) 
fe.questioner                                          # (default: true) 
fe.reimm.compat.cavemap                                # (default: true) 
fe.reimm.compat.radarAnimal                            # (default: true) 
fe.reimm.compat.radarMod                               # (default: true) 
fe.reimm.compat.radarOther                             # (default: true) 
fe.reimm.compat.radarPlayer                            # (default: true) 
fe.reimm.compat.radarSlime                             # (default: true) 
fe.remote                                              # (OP only: true) Allows login to remote module
fe.remote.control                                      # (OP only: true) Allows to start / stop remote server and control users (regen passkeys, kick, block)
fe.remote.push.chat                                    # (default: true) Allows requesting chat push-messages
fe.remote.query.player                                 # (OP only: true) Allows querying player data
fe.remote.query.remote.capabilities                    # (default: true) Allows querying capabilities (allowed handlers - should ALWAYS be granted)
fe.script.event                                        # (OP only: true) 
fe.script.macro                                        # (OP only: true) 
fe.script.timedtask                                    # (OP only: true) 
fe.signs.colourize                                     # (default: true) 
fe.teleport.back                                       # (default: true) Command: /back Teleport you to your last death or teleport location.
fe.teleport.back.ondeath                               # (default: true) Allow returning to the last death location with back-command
fe.teleport.back.ontp                                  # (default: true) Allow returning to the last location before teleport with back-command
fe.teleport.bed                                        # (default: true) Command: /bed [player] Teleport you or another player to the bed last used.
fe.teleport.bed.others                                 # (OP only: true) Allow teleporting to other player's bed location
fe.teleport.cooldown                                   # (OP only: 0) Allow bypassing teleport cooldown
fe.teleport.from                                       # (default: true) Allow bypassing teleport cooldown
fe.teleport.home.set                                   # (default: true) Command: null
fe.teleport.personalwarp                               # (default: true) Command: /pwarp goto [name] OR <add|remove> <name> Teleports you to a personal warp.
fe.teleport.portal                                     # (OP only: true) Command: /portal delete|create|recreate|list [name] [x y z] [dim]
fe.teleport.spawn                                      # (default: true) Command: /spawn <player> Teleport a player to their spawn point.
fe.teleport.spawn.others                               # (OP only: true) Allow setting other player's spawn
fe.teleport.to                                         # (default: true) Allow bypassing teleport warmup
fe.teleport.top                                        # (default: true) Command: /top <player> Teleport you or another player to the top of the world.
fe.teleport.top.others                                 # (OP only: true) 
fe.teleport.tp                                         # (OP only: true) Command: /tp [player] <player|<x> <y> <z>> Teleport to a location.
fe.teleport.tpa                                        # (default: true) Command: /tpa [player] <player|<x> <y> <z>|accept|decline> Request to teleport yourself or another player.
fe.teleport.tpa.sendrequest                            # (default: true) Allow sending teleport-to requests
fe.teleport.tpa.timeout                                # (default: 20) Amount of sec a user has to accept a TPA request
fe.teleport.tpahere                                    # (default: true) Command: /tpahere [player] <player|<x> <y> <z>|accept|decline> Teleports you or a player to a player or x y z.
fe.teleport.tpahere.sendrequest                        # (default: true) Allow sending teleport-here requests
fe.teleport.tphere                                     # (OP only: true) Command: /tphere <player> Teleport a player to where you are.
fe.teleport.tppos                                      # (default: true) Command: /tppos <x y z> Teleport to a position.
fe.teleport.warmup                                     # (OP only: 0) Allow bypassing teleport warmup
fe.teleport.warp                                       # (OP only: true) Command: /warp [name] OR <set|del> <name> Teleports you to a warp point. You can also manipulate warps if you have permissions.
fe.teleport.warp.admin                                 # (OP only: true) 
fe.tickets.admin                                       # (OP only: true) 
fe.tickets.command                                     # (default: true) 
fe.tickets.new                                         # (default: true) 
fe.tickets.tp                                          # (default: true) 
fe.tickets.view                                        # (default: true) 
fe.worldborder.admin                                   # (OP only: true) 
fe.worldborder.filler                                  # (OP only: true) 
mc.achievement                                         # (OP only: true) 
mc.clear                                               # (OP only: true) 
mc.debug                                               # (OP only: true) 
mc.defaultgamemode                                     # (OP only: true) 
mc.difficulty                                          # (OP only: true) 
mc.effect                                              # (OP only: true) 
mc.enchant                                             # (OP only: true) 
mc.gamemode                                            # (OP only: true) 
mc.gamerule                                            # (OP only: true) 
mc.give                                                # (OP only: true) 
mc.help                                                # (default: true) Help command
mc.me                                                  # (default: true) 
mc.playsound                                           # (OP only: true) 
mc.publish                                             # (OP only: true) 
mc.say                                                 # (OP only: true) 
mc.scoreboard                                          # (OP only: true) 
mc.seed                                                # (OP only: true) 
mc.setblock                                            # (OP only: true) 
mc.setworldspawn                                       # (OP only: true) 
mc.spawnpoint                                          # (OP only: true) 
mc.spreadplayers                                       # (OP only: true) 
mc.summon                                              # (OP only: true) 
mc.tell                                                # (default: true) 
mc.tellraw                                             # (OP only: true) 
mc.testfor                                             # (OP only: true) 
mc.testforblock                                        # (OP only: true) 
mc.toggledownfall                                      # (OP only: true) 
mc.tp                                                  # (OP only: true) 
mc.weather                                             # (OP only: true) 
mc.xp                                                  # (OP only: true) 
worldedit.analysis.count                               # (OP only: true) 
worldedit.analysis.distr                               # (OP only: true) 
worldedit.biome.info                                   # (OP only: true) 
worldedit.biome.list                                   # (OP only: true) 
worldedit.biome.set                                    # (OP only: true) 
worldedit.brush.options.mask                           # (OP only: true) 
worldedit.brush.options.material                       # (OP only: true) 
worldedit.brush.options.range                          # (OP only: true) 
worldedit.brush.options.size                           # (OP only: true) 
worldedit.butcher                                      # (OP only: true) 
worldedit.chunkinfo                                    # (OP only: true) 
worldedit.clipboard.clear                              # (OP only: true) 
worldedit.clipboard.copy                               # (OP only: true) 
worldedit.clipboard.cut                                # (OP only: true) 
worldedit.clipboard.flip                               # (OP only: true) 
worldedit.clipboard.load                               # (OP only: true) 
worldedit.clipboard.paste                              # (OP only: true) 
worldedit.clipboard.rotate                             # (OP only: true) 
worldedit.clipboard.save                               # (OP only: true) 
worldedit.delchunks                                    # (OP only: true) 
worldedit.drain                                        # (OP only: true) 
worldedit.extinguish                                   # (OP only: true) 
worldedit.fast                                         # (OP only: true) 
worldedit.fill                                         # (OP only: true) 
worldedit.fill.recursive                               # (OP only: true) 
worldedit.fixlava                                      # (OP only: true) 
worldedit.fixwater                                     # (OP only: true) 
worldedit.generation.cylinder                          # (OP only: true) 
worldedit.generation.forest                            # (OP only: true) 
worldedit.generation.pumpkins                          # (OP only: true) 
worldedit.generation.pyramid                           # (OP only: true) 
worldedit.generation.shape                             # (OP only: true) 
worldedit.generation.sphere                            # (OP only: true) 
worldedit.global-mask                                  # (OP only: true) 
worldedit.green                                        # (OP only: true) 
worldedit.help                                         # (OP only: true) 
worldedit.history.clear                                # (OP only: true) 
worldedit.history.redo                                 # (OP only: true) 
worldedit.history.undo                                 # (OP only: true) 
worldedit.limit                                        # (OP only: true) 
worldedit.listchunks                                   # (OP only: true) 
worldedit.navigation.ascend                            # (OP only: true) 
worldedit.navigation.ceiling                           # (OP only: true) 
worldedit.navigation.descend                           # (OP only: true) 
worldedit.navigation.jumpto.command                    # (OP only: true) 
worldedit.navigation.thru.command                      # (OP only: true) 
worldedit.navigation.unstuck                           # (OP only: true) 
worldedit.navigation.up                                # (OP only: true) 
worldedit.regen                                        # (OP only: true) 
worldedit.region.center                                # (OP only: true) 
worldedit.region.curve                                 # (OP only: true) 
worldedit.region.deform                                # (OP only: true) 
worldedit.region.faces                                 # (OP only: true) 
worldedit.region.flora                                 # (OP only: true) 
worldedit.region.forest                                # (OP only: true) 
worldedit.region.hollow                                # (OP only: true) 
worldedit.region.line                                  # (OP only: true) 
worldedit.region.move                                  # (OP only: true) 
worldedit.region.naturalize                            # (OP only: true) 
worldedit.region.overlay                               # (OP only: true) 
worldedit.region.replace                               # (OP only: true) 
worldedit.region.set                                   # (OP only: true) 
worldedit.region.smooth                                # (OP only: true) 
worldedit.region.stack                                 # (OP only: true) 
worldedit.region.walls                                 # (OP only: true) 
worldedit.remove                                       # (OP only: true) 
worldedit.removeabove                                  # (OP only: true) 
worldedit.removebelow                                  # (OP only: true) 
worldedit.removenear                                   # (OP only: true) 
worldedit.replacenear                                  # (OP only: true) 
worldedit.scripting.execute                            # (OP only: true) 
worldedit.selection.chunk                              # (OP only: true) 
worldedit.selection.contract                           # (OP only: true) 
worldedit.selection.expand                             # (OP only: true) 
worldedit.selection.hpos                               # (OP only: true) 
worldedit.selection.inset                              # (OP only: true) 
worldedit.selection.outset                             # (OP only: true) 
worldedit.selection.pos                                # (OP only: true) 
worldedit.selection.shift                              # (OP only: true) 
worldedit.selection.size                               # (OP only: true) 
worldedit.snapshots.restore                            # (OP only: true) 
worldedit.snow                                         # (OP only: true) 
worldedit.superpickaxe                                 # (OP only: true) 
worldedit.thaw                                         # (OP only: true) 
worldedit.tool.data-cycler                             # (OP only: true) 
worldedit.tool.deltree                                 # (OP only: true) 
worldedit.tool.farwand                                 # (OP only: true) 
worldedit.tool.flood-fill                              # (OP only: true) 
worldedit.tool.info                                    # (OP only: true) 
worldedit.tool.lrbuild                                 # (OP only: true) 
worldedit.tool.replacer                                # (OP only: true) 
worldedit.tool.tree                                    # (OP only: true) 
worldedit.wand                                         # (OP only: true) 
worldedit.wand.toggle                                  # (OP only: true) 
````

# Protection permissions
````
fe.pl.rollback                                         # (OP only: true) 
fe.protection.break.*                                  # (default: true) Allow breaking blocks
fe.protection.break.tile.activatorRail.*               # (default: true) BREAK Activator Rail
fe.protection.break.tile.air.*                         # (default: true) BREAK tile.air.name
fe.protection.break.tile.anvil.*                       # (default: true) BREAK Anvil
fe.protection.break.tile.beacon.*                      # (default: true) BREAK Beacon
fe.protection.break.tile.bed.*                         # (default: true) BREAK Bed
fe.protection.break.tile.bedrock.*                     # (default: true) BREAK Bedrock
fe.protection.break.tile.blockCoal.*                   # (default: true) BREAK Block of Coal
fe.protection.break.tile.blockDiamond.*                # (default: true) BREAK Block of Diamond
fe.protection.break.tile.blockEmerald.*                # (default: true) BREAK Block of Emerald
fe.protection.break.tile.blockGold.*                   # (default: true) BREAK Block of Gold
fe.protection.break.tile.blockIron.*                   # (default: true) BREAK Block of Iron
fe.protection.break.tile.blockLapis.*                  # (default: true) BREAK Lapis Lazuli Block
fe.protection.break.tile.blockRedstone.*               # (default: true) BREAK Block of Redstone
fe.protection.break.tile.bookshelf.*                   # (default: true) BREAK Bookshelf
fe.protection.break.tile.brewingStand.*                # (default: true) BREAK tile.brewingStand.name
fe.protection.break.tile.brick.*                       # (default: true) BREAK Bricks
fe.protection.break.tile.button.*                      # (default: true) BREAK Button
fe.protection.break.tile.cactus.*                      # (default: true) BREAK Cactus
fe.protection.break.tile.cake.*                        # (default: true) BREAK Cake
fe.protection.break.tile.carrots.*                     # (default: true) BREAK Carrots
fe.protection.break.tile.cauldron.*                    # (default: true) BREAK Cauldron
fe.protection.break.tile.chest.*                       # (default: true) BREAK Chest
fe.protection.break.tile.chestTrap.*                   # (default: true) BREAK Trapped Chest
fe.protection.break.tile.clay.*                        # (default: true) BREAK Clay
fe.protection.break.tile.clayHardened.*                # (default: true) BREAK Hardened Clay
fe.protection.break.tile.clayHardenedStained.*         # (default: true) BREAK tile.clayHardenedStained.name
fe.protection.break.tile.cloth.*                       # (default: true) BREAK Wool
fe.protection.break.tile.cobbleWall.*                  # (default: true) BREAK tile.cobbleWall.name
fe.protection.break.tile.cocoa.*                       # (default: true) BREAK Cocoa
fe.protection.break.tile.commandBlock.*                # (default: true) BREAK Command Block
fe.protection.break.tile.comparator.*                  # (default: true) BREAK tile.comparator.name
fe.protection.break.tile.crops.*                       # (default: true) BREAK Crops
fe.protection.break.tile.daylightDetector.*            # (default: true) BREAK Daylight Sensor
fe.protection.break.tile.deadbush.*                    # (default: true) BREAK Dead Bush
fe.protection.break.tile.detectorRail.*                # (default: true) BREAK Detector Rail
fe.protection.break.tile.diode.*                       # (default: true) BREAK tile.diode.name
fe.protection.break.tile.dirt.*                        # (default: true) BREAK tile.dirt.name
fe.protection.break.tile.dispenser.*                   # (default: true) BREAK Dispenser
fe.protection.break.tile.doorIron.*                    # (default: true) BREAK Iron Door
fe.protection.break.tile.doorWood.*                    # (default: true) BREAK Wooden Door
fe.protection.break.tile.doublePlant.*                 # (default: true) BREAK tile.doublePlant.name
fe.protection.break.tile.dragonEgg.*                   # (default: true) BREAK Dragon Egg
fe.protection.break.tile.dropper.*                     # (default: true) BREAK Dropper
fe.protection.break.tile.enchantmentTable.*            # (default: true) BREAK Enchantment Table
fe.protection.break.tile.endPortalFrame.*              # (default: true) BREAK End Portal
fe.protection.break.tile.enderChest.*                  # (default: true) BREAK Ender Chest
fe.protection.break.tile.farmland.*                    # (default: true) BREAK Farmland
fe.protection.break.tile.fence.*                       # (default: true) BREAK Fence
fe.protection.break.tile.fenceGate.*                   # (default: true) BREAK Fence Gate
fe.protection.break.tile.fenceIron.*                   # (default: true) BREAK Iron Bars
fe.protection.break.tile.fire.*                        # (default: true) BREAK Fire
fe.protection.break.tile.flower1.*                     # (default: true) BREAK tile.flower1.name
fe.protection.break.tile.flower2.*                     # (default: true) BREAK tile.flower2.name
fe.protection.break.tile.flowerPot.*                   # (default: true) BREAK tile.flowerPot.name
fe.protection.break.tile.furnace.*                     # (default: true) BREAK Furnace
fe.protection.break.tile.glass.*                       # (default: true) BREAK Glass
fe.protection.break.tile.goldenRail.*                  # (default: true) BREAK Powered Rail
fe.protection.break.tile.grass.*                       # (default: true) BREAK Grass Block
fe.protection.break.tile.gravel.*                      # (default: true) BREAK Gravel
fe.protection.break.tile.hayBlock.*                    # (default: true) BREAK Hay Bale
fe.protection.break.tile.hellrock.*                    # (default: true) BREAK Netherrack
fe.protection.break.tile.hellsand.*                    # (default: true) BREAK Soul Sand
fe.protection.break.tile.hopper.*                      # (default: true) BREAK Hopper
fe.protection.break.tile.ice.*                         # (default: true) BREAK Ice
fe.protection.break.tile.icePacked.*                   # (default: true) BREAK Packed Ice
fe.protection.break.tile.jukebox.*                     # (default: true) BREAK Jukebox
fe.protection.break.tile.ladder.*                      # (default: true) BREAK Ladder
fe.protection.break.tile.lava.*                        # (default: true) BREAK Lava
fe.protection.break.tile.leaves.*                      # (default: true) BREAK Leaves
fe.protection.break.tile.lever.*                       # (default: true) BREAK Lever
fe.protection.break.tile.lightgem.*                    # (default: true) BREAK Glowstone
fe.protection.break.tile.litpumpkin.*                  # (default: true) BREAK Jack o'Lantern
fe.protection.break.tile.log.*                         # (default: true) BREAK Wood
fe.protection.break.tile.melon.*                       # (default: true) BREAK Melon
fe.protection.break.tile.mobSpawner.*                  # (default: true) BREAK Monster Spawner
fe.protection.break.tile.monsterStoneEgg.*             # (default: true) BREAK tile.monsterStoneEgg.name
fe.protection.break.tile.mushroom.*                    # (default: true) BREAK Mushroom
fe.protection.break.tile.musicBlock.*                  # (default: true) BREAK Note Block
fe.protection.break.tile.mycel.*                       # (default: true) BREAK Mycelium
fe.protection.break.tile.netherBrick.*                 # (default: true) BREAK Nether Brick
fe.protection.break.tile.netherFence.*                 # (default: true) BREAK Nether Brick Fence
fe.protection.break.tile.netherStalk.*                 # (default: true) BREAK Nether Wart
fe.protection.break.tile.netherquartz.*                # (default: true) BREAK Nether Quartz Ore
fe.protection.break.tile.notGate.*                     # (default: true) BREAK Redstone Torch
fe.protection.break.tile.null.*                        # (default: true) BREAK tile.null.name
fe.protection.break.tile.obsidian.*                    # (default: true) BREAK Obsidian
fe.protection.break.tile.oreCoal.*                     # (default: true) BREAK Coal Ore
fe.protection.break.tile.oreDiamond.*                  # (default: true) BREAK Diamond Ore
fe.protection.break.tile.oreEmerald.*                  # (default: true) BREAK Emerald Ore
fe.protection.break.tile.oreGold.*                     # (default: true) BREAK Gold Ore
fe.protection.break.tile.oreIron.*                     # (default: true) BREAK Iron Ore
fe.protection.break.tile.oreLapis.*                    # (default: true) BREAK Lapis Lazuli Ore
fe.protection.break.tile.oreRedstone.*                 # (default: true) BREAK Redstone Ore
fe.protection.break.tile.pistonBase.*                  # (default: true) BREAK Piston
fe.protection.break.tile.pistonStickyBase.*            # (default: true) BREAK Sticky Piston
fe.protection.break.tile.portal.*                      # (default: true) BREAK Portal
fe.protection.break.tile.potatoes.*                    # (default: true) BREAK Potatoes
fe.protection.break.tile.pressurePlate.*               # (default: true) BREAK Pressure Plate
fe.protection.break.tile.pumpkin.*                     # (default: true) BREAK Pumpkin
fe.protection.break.tile.pumpkinStem.*                 # (default: true) BREAK tile.pumpkinStem.name
fe.protection.break.tile.quartzBlock.*                 # (default: true) BREAK tile.quartzBlock.name
fe.protection.break.tile.rail.*                        # (default: true) BREAK Rail
fe.protection.break.tile.redstoneDust.*                # (default: true) BREAK Redstone Dust
fe.protection.break.tile.redstoneLight.*               # (default: true) BREAK Redstone Lamp
fe.protection.break.tile.reeds.*                       # (default: true) BREAK Sugar cane
fe.protection.break.tile.sand.*                        # (default: true) BREAK tile.sand.name
fe.protection.break.tile.sandStone.*                   # (default: true) BREAK Sandstone
fe.protection.break.tile.sapling.*                     # (default: true) BREAK tile.sapling.name
fe.protection.break.tile.sign.*                        # (default: true) BREAK Sign
fe.protection.break.tile.skull.*                       # (default: true) BREAK tile.skull.name
fe.protection.break.tile.snow.*                        # (default: true) BREAK Snow
fe.protection.break.tile.sponge.*                      # (default: true) BREAK Sponge
fe.protection.break.tile.stainedGlass.*                # (default: true) BREAK Stained Glass
fe.protection.break.tile.stairsBrick.*                 # (default: true) BREAK Brick Stairs
fe.protection.break.tile.stairsNetherBrick.*           # (default: true) BREAK Nether Brick Stairs
fe.protection.break.tile.stairsQuartz.*                # (default: true) BREAK Quartz Stairs
fe.protection.break.tile.stairsSandStone.*             # (default: true) BREAK Sandstone Stairs
fe.protection.break.tile.stairsStone.*                 # (default: true) BREAK Stone Stairs
fe.protection.break.tile.stairsStoneBrickSmooth.*      # (default: true) BREAK Stone Brick Stairs
fe.protection.break.tile.stairsWood.*                  # (default: true) BREAK Oak Wood Stairs
fe.protection.break.tile.stairsWoodAcacia.*            # (default: true) BREAK Acacia Wood Stairs
fe.protection.break.tile.stairsWoodBirch.*             # (default: true) BREAK Birch Wood Stairs
fe.protection.break.tile.stairsWoodDarkOak.*           # (default: true) BREAK Dark Oak Wood Stairs
fe.protection.break.tile.stairsWoodJungle.*            # (default: true) BREAK Jungle Wood Stairs
fe.protection.break.tile.stairsWoodSpruce.*            # (default: true) BREAK Spruce Wood Stairs
fe.protection.break.tile.stone.*                       # (default: true) BREAK Stone
fe.protection.break.tile.stoneMoss.*                   # (default: true) BREAK Moss Stone
fe.protection.break.tile.stoneSlab.*                   # (default: true) BREAK tile.stoneSlab.name
fe.protection.break.tile.stonebrick.*                  # (default: true) BREAK Cobblestone
fe.protection.break.tile.stonebricksmooth.*            # (default: true) BREAK Stone Bricks
fe.protection.break.tile.tallgrass.*                   # (default: true) BREAK Grass
fe.protection.break.tile.thinGlass.*                   # (default: true) BREAK Glass Pane
fe.protection.break.tile.thinStainedGlass.*            # (default: true) BREAK Stained Glass Pane
fe.protection.break.tile.tnt.*                         # (default: true) BREAK TNT
fe.protection.break.tile.torch.*                       # (default: true) BREAK Torch
fe.protection.break.tile.trapdoor.*                    # (default: true) BREAK Trapdoor
fe.protection.break.tile.tripWire.*                    # (default: true) BREAK Tripwire
fe.protection.break.tile.tripWireSource.*              # (default: true) BREAK Tripwire Hook
fe.protection.break.tile.vine.*                        # (default: true) BREAK Vines
fe.protection.break.tile.water.*                       # (default: true) BREAK Water
fe.protection.break.tile.waterlily.*                   # (default: true) BREAK Lily Pad
fe.protection.break.tile.web.*                         # (default: true) BREAK Cobweb
fe.protection.break.tile.weightedPlate_heavy.*         # (default: true) BREAK Weighted Pressure Plate (Heavy)
fe.protection.break.tile.weightedPlate_light.*         # (default: true) BREAK Weighted Pressure Plate (Light)
fe.protection.break.tile.whiteStone.*                  # (default: true) BREAK End Stone
fe.protection.break.tile.wood.*                        # (default: true) BREAK Wooden Planks
fe.protection.break.tile.woodSlab.*                    # (default: true) BREAK tile.woodSlab.name
fe.protection.break.tile.woolCarpet.*                  # (default: true) BREAK tile.woolCarpet.name
fe.protection.break.tile.workbench.*                   # (default: true) BREAK Crafting Table
fe.protection.cmd.itemperm                             # (default: true) 
fe.protection.cmd.protectdebug                         # (default: true) 
fe.protection.damageby                                 # (default: true) Allow getting hurt by entities
fe.protection.damageby.EntityBlaze                     # (default: true) 
fe.protection.damageby.EntityChicken                   # (default: true) 
fe.protection.damageby.EntityCow                       # (default: true) 
fe.protection.damageby.EntityCreeper                   # (default: true) 
fe.protection.damageby.EntityEnderman                  # (default: true) 
fe.protection.damageby.EntityGiantZombie               # (default: true) 
fe.protection.damageby.EntityHorse                     # (default: true) 
fe.protection.damageby.EntityIronGolem                 # (default: true) 
fe.protection.damageby.EntityMooshroom                 # (default: true) 
fe.protection.damageby.EntityOcelot                    # (default: true) 
fe.protection.damageby.EntityPig                       # (default: true) 
fe.protection.damageby.EntityPigZombie                 # (default: true) 
fe.protection.damageby.EntitySilverfish                # (default: true) 
fe.protection.damageby.EntitySkeleton                  # (default: true) 
fe.protection.damageby.EntitySnowman                   # (default: true) 
fe.protection.damageby.EntitySpider                    # (default: true) 
fe.protection.damageby.EntitySquid                     # (default: true) 
fe.protection.damageby.EntityVillager                  # (default: true) 
fe.protection.damageby.EntityWitch                     # (default: true) 
fe.protection.damageby.EntityWither                    # (default: true) 
fe.protection.damageby.EntityWolf                      # (default: true) 
fe.protection.damageby.EntityZombie                    # (default: true) 
fe.protection.damageby.anvil                           # (default: true) 
fe.protection.damageby.cactus                          # (default: true) 
fe.protection.damageby.drown                           # (default: true) 
fe.protection.damageby.fall                            # (default: true) 
fe.protection.damageby.fallingBlock                    # (default: true) 
fe.protection.damageby.generic                         # (default: true) 
fe.protection.damageby.inFire                          # (default: true) 
fe.protection.damageby.inWall                          # (default: true) 
fe.protection.damageby.lava                            # (default: true) 
fe.protection.damageby.magic                           # (default: true) 
fe.protection.damageby.onFire                          # (default: true) 
fe.protection.damageby.outOfWorld                      # (default: true) 
fe.protection.damageby.starve                          # (default: true) 
fe.protection.damageby.wither                          # (default: true) 
fe.protection.damageto                                 # (default: true) Allow damaging entities
fe.protection.damageto.EntityBlaze                     # (default: true) 
fe.protection.damageto.EntityChicken                   # (default: true) 
fe.protection.damageto.EntityCow                       # (default: true) 
fe.protection.damageto.EntityCreeper                   # (default: true) 
fe.protection.damageto.EntityEnderman                  # (default: true) 
fe.protection.damageto.EntityGiantZombie               # (default: true) 
fe.protection.damageto.EntityHorse                     # (default: true) 
fe.protection.damageto.EntityIronGolem                 # (default: true) 
fe.protection.damageto.EntityMooshroom                 # (default: true) 
fe.protection.damageto.EntityOcelot                    # (default: true) 
fe.protection.damageto.EntityPig                       # (default: true) 
fe.protection.damageto.EntityPigZombie                 # (default: true) 
fe.protection.damageto.EntitySilverfish                # (default: true) 
fe.protection.damageto.EntitySkeleton                  # (default: true) 
fe.protection.damageto.EntitySnowman                   # (default: true) 
fe.protection.damageto.EntitySpider                    # (default: true) 
fe.protection.damageto.EntitySquid                     # (default: true) 
fe.protection.damageto.EntityVillager                  # (default: true) 
fe.protection.damageto.EntityWitch                     # (default: true) 
fe.protection.damageto.EntityWither                    # (default: true) 
fe.protection.damageto.EntityWolf                      # (default: true) 
fe.protection.damageto.EntityZombie                    # (default: true) 
fe.protection.explosion                                # (default: true) (global) Allows explosions.
fe.protection.gamemode                                 # (default: -1) Force gamemode (-1 = none / default, 0 = survival, 1 = creative, 2 = adventure)
fe.protection.interact.*                               # (default: true) Allow interacting with blocks (button, chest, workbench)
fe.protection.interact.entity                          # (default: true) Allow interacting with entities (villagers, dogs, horses)
fe.protection.interact.tile.activatorRail.*            # (default: true) INTERACT Activator Rail
fe.protection.interact.tile.air.*                      # (default: true) INTERACT tile.air.name
fe.protection.interact.tile.anvil.*                    # (default: true) INTERACT Anvil
fe.protection.interact.tile.beacon.*                   # (default: true) INTERACT Beacon
fe.protection.interact.tile.bed.*                      # (default: true) INTERACT Bed
fe.protection.interact.tile.bedrock.*                  # (default: true) INTERACT Bedrock
fe.protection.interact.tile.blockCoal.*                # (default: true) INTERACT Block of Coal
fe.protection.interact.tile.blockDiamond.*             # (default: true) INTERACT Block of Diamond
fe.protection.interact.tile.blockEmerald.*             # (default: true) INTERACT Block of Emerald
fe.protection.interact.tile.blockGold.*                # (default: true) INTERACT Block of Gold
fe.protection.interact.tile.blockIron.*                # (default: true) INTERACT Block of Iron
fe.protection.interact.tile.blockLapis.*               # (default: true) INTERACT Lapis Lazuli Block
fe.protection.interact.tile.blockRedstone.*            # (default: true) INTERACT Block of Redstone
fe.protection.interact.tile.bookshelf.*                # (default: true) INTERACT Bookshelf
fe.protection.interact.tile.brewingStand.*             # (default: true) INTERACT tile.brewingStand.name
fe.protection.interact.tile.brick.*                    # (default: true) INTERACT Bricks
fe.protection.interact.tile.button.*                   # (default: true) INTERACT Button
fe.protection.interact.tile.cactus.*                   # (default: true) INTERACT Cactus
fe.protection.interact.tile.cake.*                     # (default: true) INTERACT Cake
fe.protection.interact.tile.carrots.*                  # (default: true) INTERACT Carrots
fe.protection.interact.tile.cauldron.*                 # (default: true) INTERACT Cauldron
fe.protection.interact.tile.chest.*                    # (default: true) INTERACT Chest
fe.protection.interact.tile.chestTrap.*                # (default: true) INTERACT Trapped Chest
fe.protection.interact.tile.clay.*                     # (default: true) INTERACT Clay
fe.protection.interact.tile.clayHardened.*             # (default: true) INTERACT Hardened Clay
fe.protection.interact.tile.clayHardenedStained.*      # (default: true) INTERACT tile.clayHardenedStained.name
fe.protection.interact.tile.cloth.*                    # (default: true) INTERACT Wool
fe.protection.interact.tile.cobbleWall.*               # (default: true) INTERACT tile.cobbleWall.name
fe.protection.interact.tile.cocoa.*                    # (default: true) INTERACT Cocoa
fe.protection.interact.tile.commandBlock.*             # (default: true) INTERACT Command Block
fe.protection.interact.tile.comparator.*               # (default: true) INTERACT tile.comparator.name
fe.protection.interact.tile.crops.*                    # (default: true) INTERACT Crops
fe.protection.interact.tile.daylightDetector.*         # (default: true) INTERACT Daylight Sensor
fe.protection.interact.tile.deadbush.*                 # (default: true) INTERACT Dead Bush
fe.protection.interact.tile.detectorRail.*             # (default: true) INTERACT Detector Rail
fe.protection.interact.tile.diode.*                    # (default: true) INTERACT tile.diode.name
fe.protection.interact.tile.dirt.*                     # (default: true) INTERACT tile.dirt.name
fe.protection.interact.tile.dispenser.*                # (default: true) INTERACT Dispenser
fe.protection.interact.tile.doorIron.*                 # (default: true) INTERACT Iron Door
fe.protection.interact.tile.doorWood.*                 # (default: true) INTERACT Wooden Door
fe.protection.interact.tile.doublePlant.*              # (default: true) INTERACT tile.doublePlant.name
fe.protection.interact.tile.dragonEgg.*                # (default: true) INTERACT Dragon Egg
fe.protection.interact.tile.dropper.*                  # (default: true) INTERACT Dropper
fe.protection.interact.tile.enchantmentTable.*         # (default: true) INTERACT Enchantment Table
fe.protection.interact.tile.endPortalFrame.*           # (default: true) INTERACT End Portal
fe.protection.interact.tile.enderChest.*               # (default: true) INTERACT Ender Chest
fe.protection.interact.tile.farmland.*                 # (default: true) INTERACT Farmland
fe.protection.interact.tile.fence.*                    # (default: true) INTERACT Fence
fe.protection.interact.tile.fenceGate.*                # (default: true) INTERACT Fence Gate
fe.protection.interact.tile.fenceIron.*                # (default: true) INTERACT Iron Bars
fe.protection.interact.tile.fire.*                     # (default: true) INTERACT Fire
fe.protection.interact.tile.flower1.*                  # (default: true) INTERACT tile.flower1.name
fe.protection.interact.tile.flower2.*                  # (default: true) INTERACT tile.flower2.name
fe.protection.interact.tile.flowerPot.*                # (default: true) INTERACT tile.flowerPot.name
fe.protection.interact.tile.furnace.*                  # (default: true) INTERACT Furnace
fe.protection.interact.tile.glass.*                    # (default: true) INTERACT Glass
fe.protection.interact.tile.goldenRail.*               # (default: true) INTERACT Powered Rail
fe.protection.interact.tile.grass.*                    # (default: true) INTERACT Grass Block
fe.protection.interact.tile.gravel.*                   # (default: true) INTERACT Gravel
fe.protection.interact.tile.hayBlock.*                 # (default: true) INTERACT Hay Bale
fe.protection.interact.tile.hellrock.*                 # (default: true) INTERACT Netherrack
fe.protection.interact.tile.hellsand.*                 # (default: true) INTERACT Soul Sand
fe.protection.interact.tile.hopper.*                   # (default: true) INTERACT Hopper
fe.protection.interact.tile.ice.*                      # (default: true) INTERACT Ice
fe.protection.interact.tile.icePacked.*                # (default: true) INTERACT Packed Ice
fe.protection.interact.tile.jukebox.*                  # (default: true) INTERACT Jukebox
fe.protection.interact.tile.ladder.*                   # (default: true) INTERACT Ladder
fe.protection.interact.tile.lava.*                     # (default: true) INTERACT Lava
fe.protection.interact.tile.leaves.*                   # (default: true) INTERACT Leaves
fe.protection.interact.tile.lever.*                    # (default: true) INTERACT Lever
fe.protection.interact.tile.lightgem.*                 # (default: true) INTERACT Glowstone
fe.protection.interact.tile.litpumpkin.*               # (default: true) INTERACT Jack o'Lantern
fe.protection.interact.tile.log.*                      # (default: true) INTERACT Wood
fe.protection.interact.tile.melon.*                    # (default: true) INTERACT Melon
fe.protection.interact.tile.mobSpawner.*               # (default: true) INTERACT Monster Spawner
fe.protection.interact.tile.monsterStoneEgg.*          # (default: true) INTERACT tile.monsterStoneEgg.name
fe.protection.interact.tile.mushroom.*                 # (default: true) INTERACT Mushroom
fe.protection.interact.tile.musicBlock.*               # (default: true) INTERACT Note Block
fe.protection.interact.tile.mycel.*                    # (default: true) INTERACT Mycelium
fe.protection.interact.tile.netherBrick.*              # (default: true) INTERACT Nether Brick
fe.protection.interact.tile.netherFence.*              # (default: true) INTERACT Nether Brick Fence
fe.protection.interact.tile.netherStalk.*              # (default: true) INTERACT Nether Wart
fe.protection.interact.tile.netherquartz.*             # (default: true) INTERACT Nether Quartz Ore
fe.protection.interact.tile.notGate.*                  # (default: true) INTERACT Redstone Torch
fe.protection.interact.tile.null.*                     # (default: true) INTERACT tile.null.name
fe.protection.interact.tile.obsidian.*                 # (default: true) INTERACT Obsidian
fe.protection.interact.tile.oreCoal.*                  # (default: true) INTERACT Coal Ore
fe.protection.interact.tile.oreDiamond.*               # (default: true) INTERACT Diamond Ore
fe.protection.interact.tile.oreEmerald.*               # (default: true) INTERACT Emerald Ore
fe.protection.interact.tile.oreGold.*                  # (default: true) INTERACT Gold Ore
fe.protection.interact.tile.oreIron.*                  # (default: true) INTERACT Iron Ore
fe.protection.interact.tile.oreLapis.*                 # (default: true) INTERACT Lapis Lazuli Ore
fe.protection.interact.tile.oreRedstone.*              # (default: true) INTERACT Redstone Ore
fe.protection.interact.tile.pistonBase.*               # (default: true) INTERACT Piston
fe.protection.interact.tile.pistonStickyBase.*         # (default: true) INTERACT Sticky Piston
fe.protection.interact.tile.portal.*                   # (default: true) INTERACT Portal
fe.protection.interact.tile.potatoes.*                 # (default: true) INTERACT Potatoes
fe.protection.interact.tile.pressurePlate.*            # (default: true) INTERACT Pressure Plate
fe.protection.interact.tile.pumpkin.*                  # (default: true) INTERACT Pumpkin
fe.protection.interact.tile.pumpkinStem.*              # (default: true) INTERACT tile.pumpkinStem.name
fe.protection.interact.tile.quartzBlock.*              # (default: true) INTERACT tile.quartzBlock.name
fe.protection.interact.tile.rail.*                     # (default: true) INTERACT Rail
fe.protection.interact.tile.redstoneDust.*             # (default: true) INTERACT Redstone Dust
fe.protection.interact.tile.redstoneLight.*            # (default: true) INTERACT Redstone Lamp
fe.protection.interact.tile.reeds.*                    # (default: true) INTERACT Sugar cane
fe.protection.interact.tile.sand.*                     # (default: true) INTERACT tile.sand.name
fe.protection.interact.tile.sandStone.*                # (default: true) INTERACT Sandstone
fe.protection.interact.tile.sapling.*                  # (default: true) INTERACT tile.sapling.name
fe.protection.interact.tile.sign.*                     # (default: true) INTERACT Sign
fe.protection.interact.tile.skull.*                    # (default: true) INTERACT tile.skull.name
fe.protection.interact.tile.snow.*                     # (default: true) INTERACT Snow
fe.protection.interact.tile.sponge.*                   # (default: true) INTERACT Sponge
fe.protection.interact.tile.stainedGlass.*             # (default: true) INTERACT Stained Glass
fe.protection.interact.tile.stairsBrick.*              # (default: true) INTERACT Brick Stairs
fe.protection.interact.tile.stairsNetherBrick.*        # (default: true) INTERACT Nether Brick Stairs
fe.protection.interact.tile.stairsQuartz.*             # (default: true) INTERACT Quartz Stairs
fe.protection.interact.tile.stairsSandStone.*          # (default: true) INTERACT Sandstone Stairs
fe.protection.interact.tile.stairsStone.*              # (default: true) INTERACT Stone Stairs
fe.protection.interact.tile.stairsStoneBrickSmooth.*   # (default: true) INTERACT Stone Brick Stairs
fe.protection.interact.tile.stairsWood.*               # (default: true) INTERACT Oak Wood Stairs
fe.protection.interact.tile.stairsWoodAcacia.*         # (default: true) INTERACT Acacia Wood Stairs
fe.protection.interact.tile.stairsWoodBirch.*          # (default: true) INTERACT Birch Wood Stairs
fe.protection.interact.tile.stairsWoodDarkOak.*        # (default: true) INTERACT Dark Oak Wood Stairs
fe.protection.interact.tile.stairsWoodJungle.*         # (default: true) INTERACT Jungle Wood Stairs
fe.protection.interact.tile.stairsWoodSpruce.*         # (default: true) INTERACT Spruce Wood Stairs
fe.protection.interact.tile.stone.*                    # (default: true) INTERACT Stone
fe.protection.interact.tile.stoneMoss.*                # (default: true) INTERACT Moss Stone
fe.protection.interact.tile.stoneSlab.*                # (default: true) INTERACT tile.stoneSlab.name
fe.protection.interact.tile.stonebrick.*               # (default: true) INTERACT Cobblestone
fe.protection.interact.tile.stonebricksmooth.*         # (default: true) INTERACT Stone Bricks
fe.protection.interact.tile.tallgrass.*                # (default: true) INTERACT Grass
fe.protection.interact.tile.thinGlass.*                # (default: true) INTERACT Glass Pane
fe.protection.interact.tile.thinStainedGlass.*         # (default: true) INTERACT Stained Glass Pane
fe.protection.interact.tile.tnt.*                      # (default: true) INTERACT TNT
fe.protection.interact.tile.torch.*                    # (default: true) INTERACT Torch
fe.protection.interact.tile.trapdoor.*                 # (default: true) INTERACT Trapdoor
fe.protection.interact.tile.tripWire.*                 # (default: true) INTERACT Tripwire
fe.protection.interact.tile.tripWireSource.*           # (default: true) INTERACT Tripwire Hook
fe.protection.interact.tile.vine.*                     # (default: true) INTERACT Vines
fe.protection.interact.tile.water.*                    # (default: true) INTERACT Water
fe.protection.interact.tile.waterlily.*                # (default: true) INTERACT Lily Pad
fe.protection.interact.tile.web.*                      # (default: true) INTERACT Cobweb
fe.protection.interact.tile.weightedPlate_heavy.*      # (default: true) INTERACT Weighted Pressure Plate (Heavy)
fe.protection.interact.tile.weightedPlate_light.*      # (default: true) INTERACT Weighted Pressure Plate (Light)
fe.protection.interact.tile.whiteStone.*               # (default: true) INTERACT End Stone
fe.protection.interact.tile.wood.*                     # (default: true) INTERACT Wooden Planks
fe.protection.interact.tile.woodSlab.*                 # (default: true) INTERACT tile.woodSlab.name
fe.protection.interact.tile.woolCarpet.*               # (default: true) INTERACT tile.woolCarpet.name
fe.protection.interact.tile.workbench.*                # (default: true) INTERACT Crafting Table
fe.protection.inventory.*                              # (default: true) Allow having item in inventory. Item will be dropped if not allowed.
fe.protection.inventory.item.apple.*                   # (default: true) INVENTORY Apple
fe.protection.inventory.item.appleGold.*               # (default: true) INVENTORY Golden Apple
fe.protection.inventory.item.arrow.*                   # (default: true) INVENTORY Arrow
fe.protection.inventory.item.bed.*                     # (default: true) INVENTORY Bed
fe.protection.inventory.item.beefCooked.*              # (default: true) INVENTORY Steak
fe.protection.inventory.item.beefRaw.*                 # (default: true) INVENTORY Raw Beef
fe.protection.inventory.item.blazePowder.*             # (default: true) INVENTORY Blaze Powder
fe.protection.inventory.item.blazeRod.*                # (default: true) INVENTORY Blaze Rod
fe.protection.inventory.item.boat.*                    # (default: true) INVENTORY Boat
fe.protection.inventory.item.bone.*                    # (default: true) INVENTORY Bone
fe.protection.inventory.item.book.*                    # (default: true) INVENTORY Book
fe.protection.inventory.item.bootsChain.*              # (default: true) INVENTORY Chain Boots
fe.protection.inventory.item.bootsCloth.*              # (default: true) INVENTORY Leather Boots
fe.protection.inventory.item.bootsDiamond.*            # (default: true) INVENTORY Diamond Boots
fe.protection.inventory.item.bootsGold.*               # (default: true) INVENTORY Golden Boots
fe.protection.inventory.item.bootsIron.*               # (default: true) INVENTORY Iron Boots
fe.protection.inventory.item.bow.*                     # (default: true) INVENTORY Bow
fe.protection.inventory.item.bowl.*                    # (default: true) INVENTORY Bowl
fe.protection.inventory.item.bread.*                   # (default: true) INVENTORY Bread
fe.protection.inventory.item.brewingStand.*            # (default: true) INVENTORY Brewing Stand
fe.protection.inventory.item.brick.*                   # (default: true) INVENTORY Brick
fe.protection.inventory.item.bucket.*                  # (default: true) INVENTORY Bucket
fe.protection.inventory.item.bucketLava.*              # (default: true) INVENTORY Lava Bucket
fe.protection.inventory.item.bucketWater.*             # (default: true) INVENTORY Water Bucket
fe.protection.inventory.item.cake.*                    # (default: true) INVENTORY Cake
fe.protection.inventory.item.carrotGolden.*            # (default: true) INVENTORY Golden Carrot
fe.protection.inventory.item.carrotOnAStick.*          # (default: true) INVENTORY Carrot on a Stick
fe.protection.inventory.item.carrots.*                 # (default: true) INVENTORY Carrot
fe.protection.inventory.item.cauldron.*                # (default: true) INVENTORY Cauldron
fe.protection.inventory.item.chestplateChain.*         # (default: true) INVENTORY Chain Chestplate
fe.protection.inventory.item.chestplateCloth.*         # (default: true) INVENTORY Leather Tunic
fe.protection.inventory.item.chestplateDiamond.*       # (default: true) INVENTORY Diamond Chestplate
fe.protection.inventory.item.chestplateGold.*          # (default: true) INVENTORY Golden Chestplate
fe.protection.inventory.item.chestplateIron.*          # (default: true) INVENTORY Iron Chestplate
fe.protection.inventory.item.chickenCooked.*           # (default: true) INVENTORY Cooked Chicken
fe.protection.inventory.item.chickenRaw.*              # (default: true) INVENTORY Raw Chicken
fe.protection.inventory.item.clay.*                    # (default: true) INVENTORY Clay
fe.protection.inventory.item.clock.*                   # (default: true) INVENTORY Clock
fe.protection.inventory.item.coal.*                    # (default: true) INVENTORY Coal
fe.protection.inventory.item.comparator.*              # (default: true) INVENTORY Redstone Comparator
fe.protection.inventory.item.compass.*                 # (default: true) INVENTORY Compass
fe.protection.inventory.item.cookie.*                  # (default: true) INVENTORY Cookie
fe.protection.inventory.item.diamond.*                 # (default: true) INVENTORY Diamond
fe.protection.inventory.item.diode.*                   # (default: true) INVENTORY Redstone Repeater
fe.protection.inventory.item.doorIron.*                # (default: true) INVENTORY Iron Door
fe.protection.inventory.item.doorWood.*                # (default: true) INVENTORY Wooden Door
fe.protection.inventory.item.dyePowder.*               # (default: true) INVENTORY Ink Sac
fe.protection.inventory.item.egg.*                     # (default: true) INVENTORY Egg
fe.protection.inventory.item.emerald.*                 # (default: true) INVENTORY Emerald
fe.protection.inventory.item.emptyMap.*                # (default: true) INVENTORY Empty Map
fe.protection.inventory.item.enchantedBook.*           # (default: true) INVENTORY Enchanted Book
fe.protection.inventory.item.enderPearl.*              # (default: true) INVENTORY Ender Pearl
fe.protection.inventory.item.expBottle.*               # (default: true) INVENTORY Bottle o' Enchanting
fe.protection.inventory.item.eyeOfEnder.*              # (default: true) INVENTORY Eye of Ender
fe.protection.inventory.item.feather.*                 # (default: true) INVENTORY Feather
fe.protection.inventory.item.fermentedSpiderEye.*      # (default: true) INVENTORY Fermented Spider Eye
fe.protection.inventory.item.fireball.*                # (default: true) INVENTORY Fire Charge
fe.protection.inventory.item.fireworks.*               # (default: true) INVENTORY Firework Rocket
fe.protection.inventory.item.fireworksCharge.*         # (default: true) INVENTORY Firework Star
fe.protection.inventory.item.fish.*                    # (default: true) INVENTORY Cooked Fish
fe.protection.inventory.item.fishingRod.*              # (default: true) INVENTORY Fishing Rod
fe.protection.inventory.item.flint.*                   # (default: true) INVENTORY Flint
fe.protection.inventory.item.flintAndSteel.*           # (default: true) INVENTORY Flint and Steel
fe.protection.inventory.item.flowerPot.*               # (default: true) INVENTORY Flower Pot
fe.protection.inventory.item.frame.*                   # (default: true) INVENTORY Item Frame
fe.protection.inventory.item.ghastTear.*               # (default: true) INVENTORY Ghast Tear
fe.protection.inventory.item.glassBottle.*             # (default: true) INVENTORY Glass Bottle
fe.protection.inventory.item.goldNugget.*              # (default: true) INVENTORY Gold Nugget
fe.protection.inventory.item.hatchetDiamond.*          # (default: true) INVENTORY Diamond Axe
fe.protection.inventory.item.hatchetGold.*             # (default: true) INVENTORY Golden Axe
fe.protection.inventory.item.hatchetIron.*             # (default: true) INVENTORY Iron Axe
fe.protection.inventory.item.hatchetStone.*            # (default: true) INVENTORY Stone Axe
fe.protection.inventory.item.hatchetWood.*             # (default: true) INVENTORY Wooden Axe
fe.protection.inventory.item.helmetChain.*             # (default: true) INVENTORY Chain Helmet
fe.protection.inventory.item.helmetCloth.*             # (default: true) INVENTORY Leather Cap
fe.protection.inventory.item.helmetDiamond.*           # (default: true) INVENTORY Diamond Helmet
fe.protection.inventory.item.helmetGold.*              # (default: true) INVENTORY Golden Helmet
fe.protection.inventory.item.helmetIron.*              # (default: true) INVENTORY Iron Helmet
fe.protection.inventory.item.hoeDiamond.*              # (default: true) INVENTORY Diamond Hoe
fe.protection.inventory.item.hoeGold.*                 # (default: true) INVENTORY Golden Hoe
fe.protection.inventory.item.hoeIron.*                 # (default: true) INVENTORY Iron Hoe
fe.protection.inventory.item.hoeStone.*                # (default: true) INVENTORY Stone Hoe
fe.protection.inventory.item.hoeWood.*                 # (default: true) INVENTORY Wooden Hoe
fe.protection.inventory.item.horsearmordiamond.*       # (default: true) INVENTORY Diamond Horse Armor
fe.protection.inventory.item.horsearmorgold.*          # (default: true) INVENTORY Gold Horse Armor
fe.protection.inventory.item.horsearmormetal.*         # (default: true) INVENTORY Iron Horse Armor
fe.protection.inventory.item.ingotGold.*               # (default: true) INVENTORY Gold Ingot
fe.protection.inventory.item.ingotIron.*               # (default: true) INVENTORY Iron Ingot
fe.protection.inventory.item.leash.*                   # (default: true) INVENTORY Lead
fe.protection.inventory.item.leather.*                 # (default: true) INVENTORY Leather
fe.protection.inventory.item.leggingsChain.*           # (default: true) INVENTORY Chain Leggings
fe.protection.inventory.item.leggingsCloth.*           # (default: true) INVENTORY Leather Pants
fe.protection.inventory.item.leggingsDiamond.*         # (default: true) INVENTORY Diamond Leggings
fe.protection.inventory.item.leggingsGold.*            # (default: true) INVENTORY Golden Leggings
fe.protection.inventory.item.leggingsIron.*            # (default: true) INVENTORY Iron Leggings
fe.protection.inventory.item.magmaCream.*              # (default: true) INVENTORY Magma Cream
fe.protection.inventory.item.map.*                     # (default: true) INVENTORY Map
fe.protection.inventory.item.melon.*                   # (default: true) INVENTORY Melon
fe.protection.inventory.item.milk.*                    # (default: true) INVENTORY Milk
fe.protection.inventory.item.minecart.*                # (default: true) INVENTORY Minecart
fe.protection.inventory.item.minecartChest.*           # (default: true) INVENTORY Minecart with Chest
fe.protection.inventory.item.minecartCommandBlock.*    # (default: true) INVENTORY Minecart with Command Block
fe.protection.inventory.item.minecartFurnace.*         # (default: true) INVENTORY Minecart with Furnace
fe.protection.inventory.item.minecartHopper.*          # (default: true) INVENTORY Minecart with Hopper
fe.protection.inventory.item.minecartTnt.*             # (default: true) INVENTORY Minecart with TNT
fe.protection.inventory.item.monsterPlacer.*           # (default: true) INVENTORY Spawn
fe.protection.inventory.item.mushroomStew.*            # (default: true) INVENTORY Mushroom Stew
fe.protection.inventory.item.nameTag.*                 # (default: true) INVENTORY Name Tag
fe.protection.inventory.item.netherStalkSeeds.*        # (default: true) INVENTORY Nether Wart
fe.protection.inventory.item.netherStar.*              # (default: true) INVENTORY Nether Star
fe.protection.inventory.item.netherbrick.*             # (default: true) INVENTORY Nether Brick
fe.protection.inventory.item.netherquartz.*            # (default: true) INVENTORY Nether Quartz
fe.protection.inventory.item.painting.*                # (default: true) INVENTORY Painting
fe.protection.inventory.item.paper.*                   # (default: true) INVENTORY Paper
fe.protection.inventory.item.pickaxeDiamond.*          # (default: true) INVENTORY Diamond Pickaxe
fe.protection.inventory.item.pickaxeGold.*             # (default: true) INVENTORY Golden Pickaxe
fe.protection.inventory.item.pickaxeIron.*             # (default: true) INVENTORY Iron Pickaxe
fe.protection.inventory.item.pickaxeStone.*            # (default: true) INVENTORY Stone Pickaxe
fe.protection.inventory.item.pickaxeWood.*             # (default: true) INVENTORY Wooden Pickaxe
fe.protection.inventory.item.porkchopCooked.*          # (default: true) INVENTORY Cooked Porkchop
fe.protection.inventory.item.porkchopRaw.*             # (default: true) INVENTORY Raw Porkchop
fe.protection.inventory.item.potato.*                  # (default: true) INVENTORY Potato
fe.protection.inventory.item.potatoBaked.*             # (default: true) INVENTORY Baked Potato
fe.protection.inventory.item.potatoPoisonous.*         # (default: true) INVENTORY Poisonous Potato
fe.protection.inventory.item.potion.*                  # (default: true) INVENTORY Water Bottle
fe.protection.inventory.item.pumpkinPie.*              # (default: true) INVENTORY Pumpkin Pie
fe.protection.inventory.item.record.*                  # (default: true) INVENTORY Music Disc
fe.protection.inventory.item.redstone.*                # (default: true) INVENTORY Redstone
fe.protection.inventory.item.reeds.*                   # (default: true) INVENTORY Sugar Canes
fe.protection.inventory.item.rottenFlesh.*             # (default: true) INVENTORY Rotten Flesh
fe.protection.inventory.item.saddle.*                  # (default: true) INVENTORY Saddle
fe.protection.inventory.item.seeds.*                   # (default: true) INVENTORY Seeds
fe.protection.inventory.item.seeds_melon.*             # (default: true) INVENTORY Melon Seeds
fe.protection.inventory.item.seeds_pumpkin.*           # (default: true) INVENTORY Pumpkin Seeds
fe.protection.inventory.item.shears.*                  # (default: true) INVENTORY Shears
fe.protection.inventory.item.shovelDiamond.*           # (default: true) INVENTORY Diamond Shovel
fe.protection.inventory.item.shovelGold.*              # (default: true) INVENTORY Golden Shovel
fe.protection.inventory.item.shovelIron.*              # (default: true) INVENTORY Iron Shovel
fe.protection.inventory.item.shovelStone.*             # (default: true) INVENTORY Stone Shovel
fe.protection.inventory.item.shovelWood.*              # (default: true) INVENTORY Wooden Shovel
fe.protection.inventory.item.sign.*                    # (default: true) INVENTORY Sign
fe.protection.inventory.item.skull.*                   # (default: true) INVENTORY Skeleton Skull
fe.protection.inventory.item.slimeball.*               # (default: true) INVENTORY Slimeball
fe.protection.inventory.item.snowball.*                # (default: true) INVENTORY Snowball
fe.protection.inventory.item.speckledMelon.*           # (default: true) INVENTORY Glistering Melon
fe.protection.inventory.item.spiderEye.*               # (default: true) INVENTORY Spider Eye
fe.protection.inventory.item.stick.*                   # (default: true) INVENTORY Stick
fe.protection.inventory.item.string.*                  # (default: true) INVENTORY String
fe.protection.inventory.item.sugar.*                   # (default: true) INVENTORY Sugar
fe.protection.inventory.item.sulphur.*                 # (default: true) INVENTORY Gunpowder
fe.protection.inventory.item.swordDiamond.*            # (default: true) INVENTORY Diamond Sword
fe.protection.inventory.item.swordGold.*               # (default: true) INVENTORY Golden Sword
fe.protection.inventory.item.swordIron.*               # (default: true) INVENTORY Iron Sword
fe.protection.inventory.item.swordStone.*              # (default: true) INVENTORY Stone Sword
fe.protection.inventory.item.swordWood.*               # (default: true) INVENTORY Wooden Sword
fe.protection.inventory.item.wheat.*                   # (default: true) INVENTORY Wheat
fe.protection.inventory.item.writingBook.*             # (default: true) INVENTORY Book and Quill
fe.protection.inventory.item.writtenBook.*             # (default: true) INVENTORY Written Book
fe.protection.inventory.item.yellowDust.*              # (default: true) INVENTORY Glowstone Dust
fe.protection.inventorygroup                           # (default: default) Inventory group property - can be set to any identifier to separate inventories for certain regions
fe.protection.mobspawn*                                # (default: true) (global) Allow spawning of mobs
fe.protection.mobspawn.forced.*                        # (default: true) (global) Allow forced spawning of mobs (mob-spawners)
fe.protection.mobspawn.forced.Bat                      # (default: true) 
fe.protection.mobspawn.forced.Blaze                    # (default: true) 
fe.protection.mobspawn.forced.CaveSpider               # (default: true) 
fe.protection.mobspawn.forced.Chicken                  # (default: true) 
fe.protection.mobspawn.forced.Cow                      # (default: true) 
fe.protection.mobspawn.forced.Creeper                  # (default: true) 
fe.protection.mobspawn.forced.EnderDragon              # (default: true) 
fe.protection.mobspawn.forced.Enderman                 # (default: true) 
fe.protection.mobspawn.forced.EntityHorse              # (default: true) 
fe.protection.mobspawn.forced.Ghast                    # (default: true) 
fe.protection.mobspawn.forced.Giant                    # (default: true) 
fe.protection.mobspawn.forced.LavaSlime                # (default: true) 
fe.protection.mobspawn.forced.Mob                      # (default: true) 
fe.protection.mobspawn.forced.Monster                  # (default: true) 
fe.protection.mobspawn.forced.MushroomCow              # (default: true) 
fe.protection.mobspawn.forced.Ozelot                   # (default: true) 
fe.protection.mobspawn.forced.Pig                      # (default: true) 
fe.protection.mobspawn.forced.PigZombie                # (default: true) 
fe.protection.mobspawn.forced.Sheep                    # (default: true) 
fe.protection.mobspawn.forced.Silverfish               # (default: true) 
fe.protection.mobspawn.forced.Skeleton                 # (default: true) 
fe.protection.mobspawn.forced.Slime                    # (default: true) 
fe.protection.mobspawn.forced.SnowMan                  # (default: true) 
fe.protection.mobspawn.forced.Spider                   # (default: true) 
fe.protection.mobspawn.forced.Squid                    # (default: true) 
fe.protection.mobspawn.forced.Villager                 # (default: true) 
fe.protection.mobspawn.forced.VillagerGolem            # (default: true) 
fe.protection.mobspawn.forced.Witch                    # (default: true) 
fe.protection.mobspawn.forced.WitherBoss               # (default: true) 
fe.protection.mobspawn.forced.Wolf                     # (default: true) 
fe.protection.mobspawn.forced.Zombie                   # (default: true) 
fe.protection.mobspawn.forced.type.boss                # (default: true) 
fe.protection.mobspawn.forced.type.golem               # (default: true) 
fe.protection.mobspawn.forced.type.hostile             # (default: true) 
fe.protection.mobspawn.forced.type.passive             # (default: true) 
fe.protection.mobspawn.forced.type.tamable             # (default: true) 
fe.protection.mobspawn.forced.type.tamed               # (default: true) 
fe.protection.mobspawn.forced.type.unknown             # (default: true) 
fe.protection.mobspawn.forced.type.villager            # (default: true) 
fe.protection.mobspawn.natural.*                       # (default: true) (global) Allow natural spawning of mobs (random spawn)
fe.protection.mobspawn.natural.Bat                     # (default: true) 
fe.protection.mobspawn.natural.Blaze                   # (default: true) 
fe.protection.mobspawn.natural.CaveSpider              # (default: true) 
fe.protection.mobspawn.natural.Chicken                 # (default: true) 
fe.protection.mobspawn.natural.Cow                     # (default: true) 
fe.protection.mobspawn.natural.Creeper                 # (default: true) 
fe.protection.mobspawn.natural.EnderDragon             # (default: true) 
fe.protection.mobspawn.natural.Enderman                # (default: true) 
fe.protection.mobspawn.natural.EntityHorse             # (default: true) 
fe.protection.mobspawn.natural.Ghast                   # (default: true) 
fe.protection.mobspawn.natural.Giant                   # (default: true) 
fe.protection.mobspawn.natural.LavaSlime               # (default: true) 
fe.protection.mobspawn.natural.Mob                     # (default: true) 
fe.protection.mobspawn.natural.Monster                 # (default: true) 
fe.protection.mobspawn.natural.MushroomCow             # (default: true) 
fe.protection.mobspawn.natural.Ozelot                  # (default: true) 
fe.protection.mobspawn.natural.Pig                     # (default: true) 
fe.protection.mobspawn.natural.PigZombie               # (default: true) 
fe.protection.mobspawn.natural.Sheep                   # (default: true) 
fe.protection.mobspawn.natural.Silverfish              # (default: true) 
fe.protection.mobspawn.natural.Skeleton                # (default: true) 
fe.protection.mobspawn.natural.Slime                   # (default: true) 
fe.protection.mobspawn.natural.SnowMan                 # (default: true) 
fe.protection.mobspawn.natural.Spider                  # (default: true) 
fe.protection.mobspawn.natural.Squid                   # (default: true) 
fe.protection.mobspawn.natural.Villager                # (default: true) 
fe.protection.mobspawn.natural.VillagerGolem           # (default: true) 
fe.protection.mobspawn.natural.Witch                   # (default: true) 
fe.protection.mobspawn.natural.WitherBoss              # (default: true) 
fe.protection.mobspawn.natural.Wolf                    # (default: true) 
fe.protection.mobspawn.natural.Zombie                  # (default: true) 
fe.protection.mobspawn.natural.type.boss               # (default: true) 
fe.protection.mobspawn.natural.type.golem              # (default: true) 
fe.protection.mobspawn.natural.type.hostile            # (default: true) 
fe.protection.mobspawn.natural.type.passive            # (default: true) 
fe.protection.mobspawn.natural.type.tamable            # (default: true) 
fe.protection.mobspawn.natural.type.tamed              # (default: true) 
fe.protection.mobspawn.natural.type.unknown            # (default: true) 
fe.protection.mobspawn.natural.type.villager           # (default: true) 
fe.protection.place.*                                  # (default: true) Allow placing blocks
fe.protection.place.tile.activatorRail.*               # (default: true) PLACE Activator Rail
fe.protection.place.tile.air.*                         # (default: true) PLACE tile.air.name
fe.protection.place.tile.anvil.*                       # (default: true) PLACE Anvil
fe.protection.place.tile.beacon.*                      # (default: true) PLACE Beacon
fe.protection.place.tile.bed.*                         # (default: true) PLACE Bed
fe.protection.place.tile.bedrock.*                     # (default: true) PLACE Bedrock
fe.protection.place.tile.blockCoal.*                   # (default: true) PLACE Block of Coal
fe.protection.place.tile.blockDiamond.*                # (default: true) PLACE Block of Diamond
fe.protection.place.tile.blockEmerald.*                # (default: true) PLACE Block of Emerald
fe.protection.place.tile.blockGold.*                   # (default: true) PLACE Block of Gold
fe.protection.place.tile.blockIron.*                   # (default: true) PLACE Block of Iron
fe.protection.place.tile.blockLapis.*                  # (default: true) PLACE Lapis Lazuli Block
fe.protection.place.tile.blockRedstone.*               # (default: true) PLACE Block of Redstone
fe.protection.place.tile.bookshelf.*                   # (default: true) PLACE Bookshelf
fe.protection.place.tile.brewingStand.*                # (default: true) PLACE tile.brewingStand.name
fe.protection.place.tile.brick.*                       # (default: true) PLACE Bricks
fe.protection.place.tile.button.*                      # (default: true) PLACE Button
fe.protection.place.tile.cactus.*                      # (default: true) PLACE Cactus
fe.protection.place.tile.cake.*                        # (default: true) PLACE Cake
fe.protection.place.tile.carrots.*                     # (default: true) PLACE Carrots
fe.protection.place.tile.cauldron.*                    # (default: true) PLACE Cauldron
fe.protection.place.tile.chest.*                       # (default: true) PLACE Chest
fe.protection.place.tile.chestTrap.*                   # (default: true) PLACE Trapped Chest
fe.protection.place.tile.clay.*                        # (default: true) PLACE Clay
fe.protection.place.tile.clayHardened.*                # (default: true) PLACE Hardened Clay
fe.protection.place.tile.clayHardenedStained.*         # (default: true) PLACE tile.clayHardenedStained.name
fe.protection.place.tile.cloth.*                       # (default: true) PLACE Wool
fe.protection.place.tile.cobbleWall.*                  # (default: true) PLACE tile.cobbleWall.name
fe.protection.place.tile.cocoa.*                       # (default: true) PLACE Cocoa
fe.protection.place.tile.commandBlock.*                # (default: true) PLACE Command Block
fe.protection.place.tile.comparator.*                  # (default: true) PLACE tile.comparator.name
fe.protection.place.tile.crops.*                       # (default: true) PLACE Crops
fe.protection.place.tile.daylightDetector.*            # (default: true) PLACE Daylight Sensor
fe.protection.place.tile.deadbush.*                    # (default: true) PLACE Dead Bush
fe.protection.place.tile.detectorRail.*                # (default: true) PLACE Detector Rail
fe.protection.place.tile.diode.*                       # (default: true) PLACE tile.diode.name
fe.protection.place.tile.dirt.*                        # (default: true) PLACE tile.dirt.name
fe.protection.place.tile.dispenser.*                   # (default: true) PLACE Dispenser
fe.protection.place.tile.doorIron.*                    # (default: true) PLACE Iron Door
fe.protection.place.tile.doorWood.*                    # (default: true) PLACE Wooden Door
fe.protection.place.tile.doublePlant.*                 # (default: true) PLACE tile.doublePlant.name
fe.protection.place.tile.dragonEgg.*                   # (default: true) PLACE Dragon Egg
fe.protection.place.tile.dropper.*                     # (default: true) PLACE Dropper
fe.protection.place.tile.enchantmentTable.*            # (default: true) PLACE Enchantment Table
fe.protection.place.tile.endPortalFrame.*              # (default: true) PLACE End Portal
fe.protection.place.tile.enderChest.*                  # (default: true) PLACE Ender Chest
fe.protection.place.tile.farmland.*                    # (default: true) PLACE Farmland
fe.protection.place.tile.fence.*                       # (default: true) PLACE Fence
fe.protection.place.tile.fenceGate.*                   # (default: true) PLACE Fence Gate
fe.protection.place.tile.fenceIron.*                   # (default: true) PLACE Iron Bars
fe.protection.place.tile.fire.*                        # (default: true) PLACE Fire
fe.protection.place.tile.flower1.*                     # (default: true) PLACE tile.flower1.name
fe.protection.place.tile.flower2.*                     # (default: true) PLACE tile.flower2.name
fe.protection.place.tile.flowerPot.*                   # (default: true) PLACE tile.flowerPot.name
fe.protection.place.tile.furnace.*                     # (default: true) PLACE Furnace
fe.protection.place.tile.glass.*                       # (default: true) PLACE Glass
fe.protection.place.tile.goldenRail.*                  # (default: true) PLACE Powered Rail
fe.protection.place.tile.grass.*                       # (default: true) PLACE Grass Block
fe.protection.place.tile.gravel.*                      # (default: true) PLACE Gravel
fe.protection.place.tile.hayBlock.*                    # (default: true) PLACE Hay Bale
fe.protection.place.tile.hellrock.*                    # (default: true) PLACE Netherrack
fe.protection.place.tile.hellsand.*                    # (default: true) PLACE Soul Sand
fe.protection.place.tile.hopper.*                      # (default: true) PLACE Hopper
fe.protection.place.tile.ice.*                         # (default: true) PLACE Ice
fe.protection.place.tile.icePacked.*                   # (default: true) PLACE Packed Ice
fe.protection.place.tile.jukebox.*                     # (default: true) PLACE Jukebox
fe.protection.place.tile.ladder.*                      # (default: true) PLACE Ladder
fe.protection.place.tile.lava.*                        # (default: true) PLACE Lava
fe.protection.place.tile.leaves.*                      # (default: true) PLACE Leaves
fe.protection.place.tile.lever.*                       # (default: true) PLACE Lever
fe.protection.place.tile.lightgem.*                    # (default: true) PLACE Glowstone
fe.protection.place.tile.litpumpkin.*                  # (default: true) PLACE Jack o'Lantern
fe.protection.place.tile.log.*                         # (default: true) PLACE Wood
fe.protection.place.tile.melon.*                       # (default: true) PLACE Melon
fe.protection.place.tile.mobSpawner.*                  # (default: true) PLACE Monster Spawner
fe.protection.place.tile.monsterStoneEgg.*             # (default: true) PLACE tile.monsterStoneEgg.name
fe.protection.place.tile.mushroom.*                    # (default: true) PLACE Mushroom
fe.protection.place.tile.musicBlock.*                  # (default: true) PLACE Note Block
fe.protection.place.tile.mycel.*                       # (default: true) PLACE Mycelium
fe.protection.place.tile.netherBrick.*                 # (default: true) PLACE Nether Brick
fe.protection.place.tile.netherFence.*                 # (default: true) PLACE Nether Brick Fence
fe.protection.place.tile.netherStalk.*                 # (default: true) PLACE Nether Wart
fe.protection.place.tile.netherquartz.*                # (default: true) PLACE Nether Quartz Ore
fe.protection.place.tile.notGate.*                     # (default: true) PLACE Redstone Torch
fe.protection.place.tile.null.*                        # (default: true) PLACE tile.null.name
fe.protection.place.tile.obsidian.*                    # (default: true) PLACE Obsidian
fe.protection.place.tile.oreCoal.*                     # (default: true) PLACE Coal Ore
fe.protection.place.tile.oreDiamond.*                  # (default: true) PLACE Diamond Ore
fe.protection.place.tile.oreEmerald.*                  # (default: true) PLACE Emerald Ore
fe.protection.place.tile.oreGold.*                     # (default: true) PLACE Gold Ore
fe.protection.place.tile.oreIron.*                     # (default: true) PLACE Iron Ore
fe.protection.place.tile.oreLapis.*                    # (default: true) PLACE Lapis Lazuli Ore
fe.protection.place.tile.oreRedstone.*                 # (default: true) PLACE Redstone Ore
fe.protection.place.tile.pistonBase.*                  # (default: true) PLACE Piston
fe.protection.place.tile.pistonStickyBase.*            # (default: true) PLACE Sticky Piston
fe.protection.place.tile.portal.*                      # (default: true) PLACE Portal
fe.protection.place.tile.potatoes.*                    # (default: true) PLACE Potatoes
fe.protection.place.tile.pressurePlate.*               # (default: true) PLACE Pressure Plate
fe.protection.place.tile.pumpkin.*                     # (default: true) PLACE Pumpkin
fe.protection.place.tile.pumpkinStem.*                 # (default: true) PLACE tile.pumpkinStem.name
fe.protection.place.tile.quartzBlock.*                 # (default: true) PLACE tile.quartzBlock.name
fe.protection.place.tile.rail.*                        # (default: true) PLACE Rail
fe.protection.place.tile.redstoneDust.*                # (default: true) PLACE Redstone Dust
fe.protection.place.tile.redstoneLight.*               # (default: true) PLACE Redstone Lamp
fe.protection.place.tile.reeds.*                       # (default: true) PLACE Sugar cane
fe.protection.place.tile.sand.*                        # (default: true) PLACE tile.sand.name
fe.protection.place.tile.sandStone.*                   # (default: true) PLACE Sandstone
fe.protection.place.tile.sapling.*                     # (default: true) PLACE tile.sapling.name
fe.protection.place.tile.sign.*                        # (default: true) PLACE Sign
fe.protection.place.tile.skull.*                       # (default: true) PLACE tile.skull.name
fe.protection.place.tile.snow.*                        # (default: true) PLACE Snow
fe.protection.place.tile.sponge.*                      # (default: true) PLACE Sponge
fe.protection.place.tile.stainedGlass.*                # (default: true) PLACE Stained Glass
fe.protection.place.tile.stairsBrick.*                 # (default: true) PLACE Brick Stairs
fe.protection.place.tile.stairsNetherBrick.*           # (default: true) PLACE Nether Brick Stairs
fe.protection.place.tile.stairsQuartz.*                # (default: true) PLACE Quartz Stairs
fe.protection.place.tile.stairsSandStone.*             # (default: true) PLACE Sandstone Stairs
fe.protection.place.tile.stairsStone.*                 # (default: true) PLACE Stone Stairs
fe.protection.place.tile.stairsStoneBrickSmooth.*      # (default: true) PLACE Stone Brick Stairs
fe.protection.place.tile.stairsWood.*                  # (default: true) PLACE Oak Wood Stairs
fe.protection.place.tile.stairsWoodAcacia.*            # (default: true) PLACE Acacia Wood Stairs
fe.protection.place.tile.stairsWoodBirch.*             # (default: true) PLACE Birch Wood Stairs
fe.protection.place.tile.stairsWoodDarkOak.*           # (default: true) PLACE Dark Oak Wood Stairs
fe.protection.place.tile.stairsWoodJungle.*            # (default: true) PLACE Jungle Wood Stairs
fe.protection.place.tile.stairsWoodSpruce.*            # (default: true) PLACE Spruce Wood Stairs
fe.protection.place.tile.stone.*                       # (default: true) PLACE Stone
fe.protection.place.tile.stoneMoss.*                   # (default: true) PLACE Moss Stone
fe.protection.place.tile.stoneSlab.*                   # (default: true) PLACE tile.stoneSlab.name
fe.protection.place.tile.stonebrick.*                  # (default: true) PLACE Cobblestone
fe.protection.place.tile.stonebricksmooth.*            # (default: true) PLACE Stone Bricks
fe.protection.place.tile.tallgrass.*                   # (default: true) PLACE Grass
fe.protection.place.tile.thinGlass.*                   # (default: true) PLACE Glass Pane
fe.protection.place.tile.thinStainedGlass.*            # (default: true) PLACE Stained Glass Pane
fe.protection.place.tile.tnt.*                         # (default: true) PLACE TNT
fe.protection.place.tile.torch.*                       # (default: true) PLACE Torch
fe.protection.place.tile.trapdoor.*                    # (default: true) PLACE Trapdoor
fe.protection.place.tile.tripWire.*                    # (default: true) PLACE Tripwire
fe.protection.place.tile.tripWireSource.*              # (default: true) PLACE Tripwire Hook
fe.protection.place.tile.vine.*                        # (default: true) PLACE Vines
fe.protection.place.tile.water.*                       # (default: true) PLACE Water
fe.protection.place.tile.waterlily.*                   # (default: true) PLACE Lily Pad
fe.protection.place.tile.web.*                         # (default: true) PLACE Cobweb
fe.protection.place.tile.weightedPlate_heavy.*         # (default: true) PLACE Weighted Pressure Plate (Heavy)
fe.protection.place.tile.weightedPlate_light.*         # (default: true) PLACE Weighted Pressure Plate (Light)
fe.protection.place.tile.whiteStone.*                  # (default: true) PLACE End Stone
fe.protection.place.tile.wood.*                        # (default: true) PLACE Wooden Planks
fe.protection.place.tile.woodSlab.*                    # (default: true) PLACE tile.woodSlab.name
fe.protection.place.tile.woolCarpet.*                  # (default: true) PLACE tile.woolCarpet.name
fe.protection.place.tile.workbench.*                   # (default: true) PLACE Crafting Table
fe.protection.protect                                  # (OP only: true) 
fe.protection.pvp                                      # (default: true) If denied for at least one of two fighting players, PvP will be disabled
fe.protection.use.*                                    # (default: true) Allow using items
fe.protection.use.item.apple.*                         # (default: true) USE Apple
fe.protection.use.item.appleGold.*                     # (default: true) USE Golden Apple
fe.protection.use.item.arrow.*                         # (default: true) USE Arrow
fe.protection.use.item.bed.*                           # (default: true) USE Bed
fe.protection.use.item.beefCooked.*                    # (default: true) USE Steak
fe.protection.use.item.beefRaw.*                       # (default: true) USE Raw Beef
fe.protection.use.item.blazePowder.*                   # (default: true) USE Blaze Powder
fe.protection.use.item.blazeRod.*                      # (default: true) USE Blaze Rod
fe.protection.use.item.boat.*                          # (default: true) USE Boat
fe.protection.use.item.bone.*                          # (default: true) USE Bone
fe.protection.use.item.book.*                          # (default: true) USE Book
fe.protection.use.item.bootsChain.*                    # (default: true) USE Chain Boots
fe.protection.use.item.bootsCloth.*                    # (default: true) USE Leather Boots
fe.protection.use.item.bootsDiamond.*                  # (default: true) USE Diamond Boots
fe.protection.use.item.bootsGold.*                     # (default: true) USE Golden Boots
fe.protection.use.item.bootsIron.*                     # (default: true) USE Iron Boots
fe.protection.use.item.bow.*                           # (default: true) USE Bow
fe.protection.use.item.bowl.*                          # (default: true) USE Bowl
fe.protection.use.item.bread.*                         # (default: true) USE Bread
fe.protection.use.item.brewingStand.*                  # (default: true) USE Brewing Stand
fe.protection.use.item.brick.*                         # (default: true) USE Brick
fe.protection.use.item.bucket.*                        # (default: true) USE Bucket
fe.protection.use.item.bucketLava.*                    # (default: true) USE Lava Bucket
fe.protection.use.item.bucketWater.*                   # (default: true) USE Water Bucket
fe.protection.use.item.cake.*                          # (default: true) USE Cake
fe.protection.use.item.carrotGolden.*                  # (default: true) USE Golden Carrot
fe.protection.use.item.carrotOnAStick.*                # (default: true) USE Carrot on a Stick
fe.protection.use.item.carrots.*                       # (default: true) USE Carrot
fe.protection.use.item.cauldron.*                      # (default: true) USE Cauldron
fe.protection.use.item.chestplateChain.*               # (default: true) USE Chain Chestplate
fe.protection.use.item.chestplateCloth.*               # (default: true) USE Leather Tunic
fe.protection.use.item.chestplateDiamond.*             # (default: true) USE Diamond Chestplate
fe.protection.use.item.chestplateGold.*                # (default: true) USE Golden Chestplate
fe.protection.use.item.chestplateIron.*                # (default: true) USE Iron Chestplate
fe.protection.use.item.chickenCooked.*                 # (default: true) USE Cooked Chicken
fe.protection.use.item.chickenRaw.*                    # (default: true) USE Raw Chicken
fe.protection.use.item.clay.*                          # (default: true) USE Clay
fe.protection.use.item.clock.*                         # (default: true) USE Clock
fe.protection.use.item.coal.*                          # (default: true) USE Coal
fe.protection.use.item.comparator.*                    # (default: true) USE Redstone Comparator
fe.protection.use.item.compass.*                       # (default: true) USE Compass
fe.protection.use.item.cookie.*                        # (default: true) USE Cookie
fe.protection.use.item.diamond.*                       # (default: true) USE Diamond
fe.protection.use.item.diode.*                         # (default: true) USE Redstone Repeater
fe.protection.use.item.doorIron.*                      # (default: true) USE Iron Door
fe.protection.use.item.doorWood.*                      # (default: true) USE Wooden Door
fe.protection.use.item.dyePowder.*                     # (default: true) USE Ink Sac
fe.protection.use.item.egg.*                           # (default: true) USE Egg
fe.protection.use.item.emerald.*                       # (default: true) USE Emerald
fe.protection.use.item.emptyMap.*                      # (default: true) USE Empty Map
fe.protection.use.item.enchantedBook.*                 # (default: true) USE Enchanted Book
fe.protection.use.item.enderPearl.*                    # (default: true) USE Ender Pearl
fe.protection.use.item.expBottle.*                     # (default: true) USE Bottle o' Enchanting
fe.protection.use.item.eyeOfEnder.*                    # (default: true) USE Eye of Ender
fe.protection.use.item.feather.*                       # (default: true) USE Feather
fe.protection.use.item.fermentedSpiderEye.*            # (default: true) USE Fermented Spider Eye
fe.protection.use.item.fireball.*                      # (default: true) USE Fire Charge
fe.protection.use.item.fireworks.*                     # (default: true) USE Firework Rocket
fe.protection.use.item.fireworksCharge.*               # (default: true) USE Firework Star
fe.protection.use.item.fish.*                          # (default: true) USE Cooked Fish
fe.protection.use.item.fishingRod.*                    # (default: true) USE Fishing Rod
fe.protection.use.item.flint.*                         # (default: true) USE Flint
fe.protection.use.item.flintAndSteel.*                 # (default: true) USE Flint and Steel
fe.protection.use.item.flowerPot.*                     # (default: true) USE Flower Pot
fe.protection.use.item.frame.*                         # (default: true) USE Item Frame
fe.protection.use.item.ghastTear.*                     # (default: true) USE Ghast Tear
fe.protection.use.item.glassBottle.*                   # (default: true) USE Glass Bottle
fe.protection.use.item.goldNugget.*                    # (default: true) USE Gold Nugget
fe.protection.use.item.hatchetDiamond.*                # (default: true) USE Diamond Axe
fe.protection.use.item.hatchetGold.*                   # (default: true) USE Golden Axe
fe.protection.use.item.hatchetIron.*                   # (default: true) USE Iron Axe
fe.protection.use.item.hatchetStone.*                  # (default: true) USE Stone Axe
fe.protection.use.item.hatchetWood.*                   # (default: true) USE Wooden Axe
fe.protection.use.item.helmetChain.*                   # (default: true) USE Chain Helmet
fe.protection.use.item.helmetCloth.*                   # (default: true) USE Leather Cap
fe.protection.use.item.helmetDiamond.*                 # (default: true) USE Diamond Helmet
fe.protection.use.item.helmetGold.*                    # (default: true) USE Golden Helmet
fe.protection.use.item.helmetIron.*                    # (default: true) USE Iron Helmet
fe.protection.use.item.hoeDiamond.*                    # (default: true) USE Diamond Hoe
fe.protection.use.item.hoeGold.*                       # (default: true) USE Golden Hoe
fe.protection.use.item.hoeIron.*                       # (default: true) USE Iron Hoe
fe.protection.use.item.hoeStone.*                      # (default: true) USE Stone Hoe
fe.protection.use.item.hoeWood.*                       # (default: true) USE Wooden Hoe
fe.protection.use.item.horsearmordiamond.*             # (default: true) USE Diamond Horse Armor
fe.protection.use.item.horsearmorgold.*                # (default: true) USE Gold Horse Armor
fe.protection.use.item.horsearmormetal.*               # (default: true) USE Iron Horse Armor
fe.protection.use.item.ingotGold.*                     # (default: true) USE Gold Ingot
fe.protection.use.item.ingotIron.*                     # (default: true) USE Iron Ingot
fe.protection.use.item.leash.*                         # (default: true) USE Lead
fe.protection.use.item.leather.*                       # (default: true) USE Leather
fe.protection.use.item.leggingsChain.*                 # (default: true) USE Chain Leggings
fe.protection.use.item.leggingsCloth.*                 # (default: true) USE Leather Pants
fe.protection.use.item.leggingsDiamond.*               # (default: true) USE Diamond Leggings
fe.protection.use.item.leggingsGold.*                  # (default: true) USE Golden Leggings
fe.protection.use.item.leggingsIron.*                  # (default: true) USE Iron Leggings
fe.protection.use.item.magmaCream.*                    # (default: true) USE Magma Cream
fe.protection.use.item.map.*                           # (default: true) USE Map
fe.protection.use.item.melon.*                         # (default: true) USE Melon
fe.protection.use.item.milk.*                          # (default: true) USE Milk
fe.protection.use.item.minecart.*                      # (default: true) USE Minecart
fe.protection.use.item.minecartChest.*                 # (default: true) USE Minecart with Chest
fe.protection.use.item.minecartCommandBlock.*          # (default: true) USE Minecart with Command Block
fe.protection.use.item.minecartFurnace.*               # (default: true) USE Minecart with Furnace
fe.protection.use.item.minecartHopper.*                # (default: true) USE Minecart with Hopper
fe.protection.use.item.minecartTnt.*                   # (default: true) USE Minecart with TNT
fe.protection.use.item.monsterPlacer.*                 # (default: true) USE Spawn
fe.protection.use.item.mushroomStew.*                  # (default: true) USE Mushroom Stew
fe.protection.use.item.nameTag.*                       # (default: true) USE Name Tag
fe.protection.use.item.netherStalkSeeds.*              # (default: true) USE Nether Wart
fe.protection.use.item.netherStar.*                    # (default: true) USE Nether Star
fe.protection.use.item.netherbrick.*                   # (default: true) USE Nether Brick
fe.protection.use.item.netherquartz.*                  # (default: true) USE Nether Quartz
fe.protection.use.item.painting.*                      # (default: true) USE Painting
fe.protection.use.item.paper.*                         # (default: true) USE Paper
fe.protection.use.item.pickaxeDiamond.*                # (default: true) USE Diamond Pickaxe
fe.protection.use.item.pickaxeGold.*                   # (default: true) USE Golden Pickaxe
fe.protection.use.item.pickaxeIron.*                   # (default: true) USE Iron Pickaxe
fe.protection.use.item.pickaxeStone.*                  # (default: true) USE Stone Pickaxe
fe.protection.use.item.pickaxeWood.*                   # (default: true) USE Wooden Pickaxe
fe.protection.use.item.porkchopCooked.*                # (default: true) USE Cooked Porkchop
fe.protection.use.item.porkchopRaw.*                   # (default: true) USE Raw Porkchop
fe.protection.use.item.potato.*                        # (default: true) USE Potato
fe.protection.use.item.potatoBaked.*                   # (default: true) USE Baked Potato
fe.protection.use.item.potatoPoisonous.*               # (default: true) USE Poisonous Potato
fe.protection.use.item.potion.*                        # (default: true) USE Water Bottle
fe.protection.use.item.pumpkinPie.*                    # (default: true) USE Pumpkin Pie
fe.protection.use.item.record.*                        # (default: true) USE Music Disc
fe.protection.use.item.redstone.*                      # (default: true) USE Redstone
fe.protection.use.item.reeds.*                         # (default: true) USE Sugar Canes
fe.protection.use.item.rottenFlesh.*                   # (default: true) USE Rotten Flesh
fe.protection.use.item.saddle.*                        # (default: true) USE Saddle
fe.protection.use.item.seeds.*                         # (default: true) USE Seeds
fe.protection.use.item.seeds_melon.*                   # (default: true) USE Melon Seeds
fe.protection.use.item.seeds_pumpkin.*                 # (default: true) USE Pumpkin Seeds
fe.protection.use.item.shears.*                        # (default: true) USE Shears
fe.protection.use.item.shovelDiamond.*                 # (default: true) USE Diamond Shovel
fe.protection.use.item.shovelGold.*                    # (default: true) USE Golden Shovel
fe.protection.use.item.shovelIron.*                    # (default: true) USE Iron Shovel
fe.protection.use.item.shovelStone.*                   # (default: true) USE Stone Shovel
fe.protection.use.item.shovelWood.*                    # (default: true) USE Wooden Shovel
fe.protection.use.item.sign.*                          # (default: true) USE Sign
fe.protection.use.item.skull.*                         # (default: true) USE Skeleton Skull
fe.protection.use.item.slimeball.*                     # (default: true) USE Slimeball
fe.protection.use.item.snowball.*                      # (default: true) USE Snowball
fe.protection.use.item.speckledMelon.*                 # (default: true) USE Glistering Melon
fe.protection.use.item.spiderEye.*                     # (default: true) USE Spider Eye
fe.protection.use.item.stick.*                         # (default: true) USE Stick
fe.protection.use.item.string.*                        # (default: true) USE String
fe.protection.use.item.sugar.*                         # (default: true) USE Sugar
fe.protection.use.item.sulphur.*                       # (default: true) USE Gunpowder
fe.protection.use.item.swordDiamond.*                  # (default: true) USE Diamond Sword
fe.protection.use.item.swordGold.*                     # (default: true) USE Golden Sword
fe.protection.use.item.swordIron.*                     # (default: true) USE Iron Sword
fe.protection.use.item.swordStone.*                    # (default: true) USE Stone Sword
fe.protection.use.item.swordWood.*                     # (default: true) USE Wooden Sword
fe.protection.use.item.wheat.*                         # (default: true) USE Wheat
fe.protection.use.item.writingBook.*                   # (default: true) USE Book and Quill
fe.protection.use.item.writtenBook.*                   # (default: true) USE Written Book
fe.protection.use.item.yellowDust.*                    # (default: true) USE Glowstone Dust
fe.protection.zone                                     # Worldborder permissions
fe.protection.zone.command                             # (default: null) Execute this command if a player enters the area
fe.protection.zone.command                             # Execute this command if a player enters the area
fe.protection.zone.command.interval                    # (default: 0) Time interval in milliseconds for executing command. Zero = once only.
fe.protection.zone.damage                              # (default: null) Apply this amount of damage to players, if they are in this area
fe.protection.zone.damage                              # Apply this amount of damage to players, if they are in this area
fe.protection.zone.damage.interval                     # (default: 1000) Time interval in milliseconds for applying damage-effect. Zero = once only.
fe.protection.zone.knockback                           # (default: false) Deny players from entering this area
fe.protection.zone.potion                              # (default: null) Apply potion effects to players who enter this area. Comma separated list of "ID:duration:amplifier" pairs. See http://www.minecraftwiki.net/wiki/Potion_effects#Parameters
fe.protection.zone.potion                              # Apply potion effects to players who enter this area. Comma separated list of "ID:duration:amplifier" pairs. See http://www.minecraftwiki.net/wiki/Potion_effects#Parameters
fe.protection.zone.potion.interval                     # (default: 2000) Time interval in milliseconds for applying potion-effects. Zero = once only.
````