Shops can be set up by using a combination of an item frame and a sign (mod signs like BiblioCraft are not yet supported).

# Setup

First the item frame should be placed and the item that should be sold or bought placed within.

After that place a sign with the following text within 1-block distance of the item frame (the first line is case sensitive!):
````
[FEShop]
buy for 10
sell for 5
amount 1
````
The first line always needs to contain one of the shop tags, that can be configured in the settings.

After that you can specify the prices and amount of items that should be traded in the remaining lines.  
If you specify only one price - for buying or for selling - the shop will always only perform one of those actions.
If you specify both, players can buy from the shop by default and can sell their items by holding them in their hand.

The `amount <x>` line is optional (default is 1) and specify the amount of items that are bought or sold at once for the specified price (the price is **not** multiplied by the amount).

Various valid configurations:
````
[FEShop]
buy for 10
````
````
[FEShop]
sell for 5
````
````
[FEShop]
sell for 5
buy for 10
````

![Shop example](https://dl.dropboxusercontent.com/u/26603849/ForgeEssentials/shops.png).

After the shop has been correctly set up, an admin (player with the `fe.economy.shop.create` permission) needs to right-click the sign once. After that the item-frame and the sign should be protected from any changes by non-authorized players.