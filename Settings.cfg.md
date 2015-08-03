ForgeEssentials stores many settings as permission properties.
That means you can apply different settings depending on the player (for example only allow deathchests for VIP players).

However this makes setting up a simple server a bit more difficult which is why we added the `Settings.cfg` configuration file.
This file allows you to change the default value of some permissions which control global settings such as deathchest spawning or teleport cooldown.
All settings you can configure in this file can be overwritten by [permissions](Permissions-tutorial).
If no value is specified, the default one is used.