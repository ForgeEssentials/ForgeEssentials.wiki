# Description
The economy module provides the server with virtual currency, that can be used for many different transactions. Each player gets their own personal wallet which is stored on the server. This money can then be used to buy from shops, trade with other players or pay for usage of some commands.

# Configuration
To change the name of the currency (default is `coins`), go into [Settings.cfg](Settings.cfg) and change the `currency_name` and `currency_name_singular` settings.

Other economy settings you can configure globally:
- `start_budget` is the amount of moneys new players start with
- `money_per_xp` gives players money when they earn XP
- `death_toll` decreases player's money when they die

# Commands

### `/wallet`
Check your own wallet or manage other player's wallet.
- `/wallet`
- `/wallet <player>`
- `/wallet <player> set <amount>`
- `/wallet <player> add <amount>`
- `/wallet <player> remove <amount>`

### `/trade`
`/trade <playername> [price-per-item]`  
Probably the most powerful command.
To use this command, you need to hold the item you want to trade in your hand.
If you do not specify a `price-per-item`, the default server price is used (if configured).

### `/requestpayment`
`/requestpayment <playername> <amount>`  
Request a player to pay you a specified amount.

### `/pay`
`/pay <playername> <amount>`  
Pays a player from your own wallet.

# Shop Setup
Shops can be setup using signs [explained here](https://github.com/ForgeEssentials/ForgeEssentials/wiki/Shops)

You can also setup shops on your sever by using command blocks (make sure they are enabled on your server).

### `/paidcommand`
`/paidcommand <playername> <amount> <command...>`  
Intended for use in a command blocks. Takes money from the player and executes a command.

### `/sellcommand`
`/sellcommand <player> <item> <amount> <meta> <command...>`  
Intended for use in a command blocks. Takes one or more items from a player and executes a command.

### Examples
- `/paidcommand @p 1000 /give @p minecraft:diamond 1`  
  Adds 1 diamond for 1000 currency
- `/sellcommand @p minecraft:coal /give @p diamond 1`  
  Adds 1 diamond for a stack of coal
- `/sellcommand @p minecraft:cobblestone 64 0 /wallet @p add 1`  
  Adds 1 currency for 64 cobblestone