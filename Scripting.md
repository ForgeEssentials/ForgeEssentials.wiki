## Reference

For a reference of all available methods and arguments in scripting, look at the **[Script arguments](Script-Arguments)** and **[Script methods](Script-Methods)** pages in the wiki, or into the `./ForgeEssentials/Scripting` directory of your server installation.

# Shortcut commands

Shortcut commands are saved in the FE data folder.
Each shortcut command has a command name and one or more matching patterns with assigned actions.

## Sample /god command

````
{
  "name": "god",
  "usage": "/god on|off [player]",
  "permissionLevel": "TRUE",
  "patterns": {
    "": [
      "echo Usage: /god on|off [player]"
    ],
    "off @p": [
      "permcheck multicmd.god.others",
      "/p user @1 clear fe.protection.damageby.*",
      "echo God mode turned OFF for @1"
    ],
    "off": [
      "/p user @player clear fe.protection.damageby.*",
      "echo God mode OFF"
    ],
    "on @p": [
      "permcheck multicmd.god.others",
      "/p user @1 deny fe.protection.damageby.*",
      "/heal @player",
      "echo God mode turned ON for @1"
    ],
    "on": [
      "permcheck multicmd.god.others",
      "/p user @player deny fe.protection.damageby.*",
      "/heal",
      "echo God mode ON"
    ]
  }
}
````

## Patterns

General syntax should be like `@[modifier]`.
The modifier is optional and it can influence matching and perform additional checks.
If we manage to add a little bit of tab completion as well, these will come in handy.

* `p` → Match a player
* `g` → Match a group
* `d` → Match decimal
    * Maybe allow specifying value ranges after the modifier in some way
* `f` → Match a float
    * See `d`

## Actions

In all actions the matched arguments from the pattern are usable.

We should also provide some modifiers / functions to allow modification of arguments (e.g., "echo Your player ID is uuid(@1)" or something like that.

* `echo <message...>`
    * Prints a message
    * Also available: `confirm, notify, warn, error, confirmall, notifyall, warnall, errorall`
* `/<cmd>`
    * Run a minecraft command and stop execution, if it fails
* `?/<cmd>`
    * Run a minecraft command and continue execution, even if it fails
* `$/<cmd>`
    * Run a minecraft command **as server (= all permissions granted)** and stop execution, if it fails
* `permcheck <perm> [message]`
    * Checks a permission and fails execution with a message if the player does not have the permission
* `permchecksilent <perm>`
    * Same as permcheck, but without any message on fail
* `!permcheck` and `!permchecksilent`
    * Same as the other two permchecks, but negated
* Permission modification (**WIP**)
    * Either make a specialized action that acts the same as **/p**
        * perm player @1 allow fe.protection.damageBy.*
    * Or directly use **/p** but make sure **/p** does not check permissions
* `timeout <name> [duration] [message]` (**WIP**)
    * Check and start a PlayerInfo.timeout()
    * Display message if failed
* Maybe: Mathematical operations
* Maybe: Conditionals

## Arguments

Arguments in actions can either be the one parsed from the pattern, or a set of variables.
If a matched argument should be used, reference it with `@<ID>`. For example `@1` for the first matched argument.
* `@player`
  * Inserts the playername
* `@x`, `@y`, `@z`, `@dim`
  * Inserts these player variables as integer
* `@xd`, `@yd`, `@zd`
  * Same as above as floating point values
* `@health`, `@food`, `@saturation`
  * Some other player attributes
* **More will come as you have ideas what we should add**

# Server scripts

You can define scripts in `./ForgeEssentials/Scripting/<type>/` and do the same actions there, as in pattern commands. These script use the same parser as the pattern commands, so all you can do in pattern commands, can be done in scripting as well.

### Example

File: `./ForgeEssentials/Scripting/login/player.txt`
````
!permchecksilent fe.perm.group
echo Welcome on our server @player!
echo Position: @x @y @z (dim = @dim)
echo Health: @health
echo Food: @food
echo Saturation: @saturation
$/say @player joined the server.
$/say Be nice to him, mkay?
?/spawn
````
This example will produce the following output for a player joining the server:
![login_player](https://cloud.githubusercontent.com/assets/6547794/7306957/048b04ac-ea44-11e4-8d9b-6ad256fa0254.png)


File: `./ForgeEssentials/Scripting/login/admin.txt`
````
permchecksilent fe.perm.group
echo Welcome back MASTER!
$/say Admin @player joined the server.
?/heal
````
This example will produce the following output for an **admin** joining the server:
![login_admin](https://cloud.githubusercontent.com/assets/6547794/7306987/3b2005a8-ea44-11e4-8c71-e389bd0ef9d9.png)
