**WARNING**  
Do NOT change anything in the backup folder. Only copy out of the folder and change there. If you make changes to the folder structure, if WILL mess up the AutoRemove system.

**CONFIGURATION**  
The configuration file for this module can be found in `./ForgeEssentials/Backup/config.cfg`
The configuration file is well documented.

**USAGE**  
You can use the command to make manual backups of worlds or folders.
And you can use the AutoBackup & AutoRemove functions, explained in the config, to set up a fully automated backup system. More on that later.

**COMMANDS**  
 
 Command Usage         |Permission Node|Description
-----------------------|---------------|---
`/backup`              |`fe.backup`    |Makes a backup of all loaded worlds.
`/backup <dimensionID>`|`fe.backup`    |Makes a backup of a specific world.
`/backup <foldername>` |`fe.backup`    |Specifies which folder to backup to relative to the server's jar file.

**AUTOBACKUP**  
Some properties explained:

_**worldSaving**_:
If you change this to true you will allow all worlds to save. If this remains false, the worlds will only save at the set intervals.
This will reduce the HDD lag but if your server crashes, you will lose all changes made after the last save.

_**whitelist**_:
If you add any dimensions to this list, it will assume they will need backups. Even though they might not be loaded. Still, if "backupOnWorldUnload" is false, it will not save unloaded worlds!

_**blacklist**_:
If you add any dimensions to this list, it will never automatically make backups of that dimension. Manual backups don't check this list.

_**extraFolders**_:
If you add folders to this list, it will make backups of those folders every time the world is backed up. You can use this to save the config folder or extra data saved by mods.

**AUTOREMOVE**  
This is explained in the config. Use this to regulate the amount of backups made.