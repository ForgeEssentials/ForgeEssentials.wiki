**_Last updated for forgeessentials-1.7.10-1.4.0-beta1_**  

**DESCRIPTION**  
A Basic server economy module. Players have access to a virtual wallet and with that money they can buy, sell, and transfer it to other players.

**CONFIGURATION**  
``` S:currencySingular=Credit``` the singular form of your currency

``` S:currencyPlural=Credits``` The plural form of your currency

``` I:startbuget=100 ``` _not a typo_ The amount of money players start with when they join the server

**COMMANDS**

**_AddToWallet_**  
`/addtowallet <playername> <amount>` or `/walletadd`  
`fe.economy.addtowallet`  
Adds an amount to the wallet of a player.

**_GetWallet_**  
`/getwallet <player>`  
`fe.economy.getwallet`
Displays a players wallet.

**_Money_**  
`/money` or `/wallet`  
`fe.conomy.money`  
Displays how much you have in your wallet.

**_PaidCommand_**  
`/paidcommand <playername> <amount> <command [args]>` or `/pc` or `/pcmd`  
Intended for use in a commandblock. Takes money from the player and executes a command.

**_Pay_**  
`/pay <playername> <amount>`  
`fe.economy.pay`  
Pays a player from your own wallet

**_RemoveWallet_**  
`/removewallet <playername> <amount>` or `/walletremove`  
`fe.economy.removewallet`
Removes an amount from a players wallet.

**_RequestPayment_**  
`/requestpayment <playername> <amount>`  
`fe.economy.requestpayment`  
Request a player to pay you a specified amount.

**_SellCommand_**  
`/sellcommand <player> <item> [amount] [meta] <command [args]>` or `/sc` or `/scmd`  
Intended for use in a commandblock. Takes one or more items from a player and executes a command.

**_SetWallet_**  
`/setwallet _player_ _amount_`  
`fe.economy.setwallet`  
Sets the wallet of a player to an amount.


**SHOP SETUP**  
Inteded for use with commandblocks.(make sure commandblocks are enabled in server see footnote for instructions on how to enable them)

Examples:  
``/paidcommand @p 100 /give @p diamond 1`` Adds 1 diamond for 100 currency  
``/sellcommand @p 64x3:0 /give @p diamond 1`` Adds 1 diamond for a stack of dirt(itemid 3)  
``/sellcommand @p 17 32 0 addtowallet @p 1`` Adds 1 currency for 32 Oak Wood (itemid 17)
               ``<id> <qty> <meta> (spaces in between.)  Confirmed 1.4.0-Beta6-Server

**FOOTNOTE**  
To enable commandblocks in the server, navigate to your server folder and open server.properties file with notepad. then find the line enable-command-block=false and change the false to true. save the file and enjoy!
-BloodWyrm-
