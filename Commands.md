Commands in PlayerShopRPG come in two varieties, those that are executed directly by the player, and those that a executed indirectly via a text-click action. Commands suffixed by a * are executed indirectly. ***Note:*** even if a command is executed indirectly by a player they **still need the permission node for it!**

With the exception of the `/shop`, `/shop select`, and `/shop create` commands, you *must* execute commands within the region of the shop you want to affect. 

You can find the permission nodes for these commands as well a permission nodes for other aspects of PlayerShopsRPG [Here](https://github.com/Zerthick/PlayerShopsRPG/wiki/Permissions).

## Table of Contents
* [Shop](#shop) - display plugin info
* [Select](#shop-select) - select a shop region to be created
* [Create](#shop-create) - creates a shop from a selected region
* [Destroy](#shop-destroy) - destroys a shop
* [Browse](#shop-browse) - browses a shop
* [Buy](#shop-buy) - purchases a shop
* [Rent](#shop-rent) - rents a shop
* [Item Create](#shop-item-create) - creates an item in a shop
* [Item Destroy](#shop-item-destroy-)* - destroys an item in a shop
* [Item Add](#shop-item-add) - stocks an item in a shop
* [Item Remove](#shop-item-remove-)* - unstocks an item from a shop
* [Item Set](#shop-item-set-)* - sets various attributes of items in a shop
* [Item Buy](#shop-item-buy-)* - buys an item from a shop
* [Item Sell](#shop-item-sell-)* - sells an item from a shop
* [Manager Add](#shop-manager-add-)* - adds a manager to a shop
* [Manager Remove](#shop-manager-remove-)* - removes a manager from a shop
* [Set Name](#shop-set-name-)* - sets the name of a shop
* [Set Owner](#shop-set-owner-)* - sets the owner of a shop
* [Set Type](#shop-set-type) - sets the type of a shop
* [Set Price](#shop-set-price-)* - sets the purchase price of a shop
* [Set Rent](#shop-set-rent-)* - sets the hourly rent of a shop
* [Set Currency](#shop-set-currency) - sets the currency of a shop
* [Set Unlimited](#shop-set-unlimited) - sets a shop to have unlimited money or stock
* [Balance Withdraw](#shop-balance-withdraw-)* - withdraws funds from a shop
* [Balance Deposit](#shop-balance-deposit-)* - deposits funds to a shop

## /shop
**`/shop`**

Returns some basic info about PlayerShopsRPG.

## /shop select
**`/shop select [cuboid|clear]`**

Selects a region to create a shop, you can optionally specify a selection type, currently only `cuboid` region selections are supported otherwise select with default to `cuboid`.  You can also clear your selection by executing `/shop select clear`.

## /shop create
**`/shop create <ShopName>`**

Creates a shop with the given `ShopName` in a previously selected region.  Shop names may contain spaces.

## /shop destroy
**`/shop destroy`**

Destroys the shop you are currently standing in.  Careful with this one, there are no undos!

## /shop browse
**`/shop browse [owner|manager]`**

Displays the contents of the shop, you can optionally specify `owner` or `manager` to jump to their appropriate tabs, assuming you have the proper permissions.

## /shop buy
**`/shop buy`**

Purchases the shop you are currently standing in if it is for sale.

## /shop rent
**`/shop rent <amount>`**

Rents the shop you are currently standing in for the number of hours equal to `amount` divided by the shop hourly rate.  If you are already currently renting the shop, your rent duration will instead be extended.

## /shop item create
**`/shop item create`**

"Creates" the item held in your hand in the shop, allowing it to be bought and sold.

## /shop item destroy *
**`/shop item destroy <index>`**

"Destroys" the item at shop index `index`, preventing it from being bought or sold. This destroys the stock of the item as well so be sure to remove it if you don't want it gone!

## /shop item add
**`/shop item add`**

Stocks the item in your hand to the shop, removing it from your inventory and placing it in the shop's inventory.

## /shop item remove *
**`/shop item remove <index> <amount>`**

Unstocks `amount` of item at shop index `index`, removing it from the shop's inventory and placing it in yours.

## /shop item set *
**`/shop item set <max|buy|sell> <index> <amount>`**

Sets attributes of item at shop index `index` such at buy/sell prices and max amount the shop will hold.

## /shop item buy *
**`/shop item buy <index> <amount>`**

Buys `amount` of item at shop index `index` from the shop.

## /shop item sell *
**`/shop item sell <index> <amount>`**

Sells `amount` of item at shop index `index` to the shop.

## /shop manager add *
**`/shop manager add <player>`**

Adds `player` as a manager of the shop. Managers can stock and unstock items, as well as set item attributes such as buy/sell prices and the max amount the shop will hold.  They **cannot** create or destroy items.

## /shop manager remove *
**`/shop manager remove <player>`**

Removes `player` as a manager of the shop.

## /shop set name *
**`/shop set name <name>`**

Changes the name of the shop to `name`.

## /shop set owner *
**`/shop set owner <player>`**

Changes the owner of the shop to `player`.  You can also set the owner to `none` to create an ownerless shop.  Great for creating server/admin shops!

## /shop set type
**`/shop set type <type>`**

Changes the shop type to `type`. You can also set the type to `none` to remove the shop type.  You can read more about shop types [Here](https://github.com/Zerthick/PlayerShopsRPG/wiki/Shop-Types).

## /shop set price *
**`/shop set price <price>`**

Sets the price at which other players can purchase the shop.  You can also set the price to `-1` to cancel selling the shop.

## /shop set rent *
**`/shop set rent <rent>`**

Sets the price at which other players can rent the shop at an hourly rate.  You can also set the price to `-1` to cancel renting the shop.

## /shop set currency *
**`/shop set currency <currency>`**

Sets the currency which the shop uses for prices and transactions.  You can also set the currency to `default` to use the default economy currency.

## /shop set unlimited
**`/shop set unlimited <money|stock> <true|false>`**

Sets the shop to have unlimited money or stock.  Great for creating server/admin shops!

## /shop balance withdraw *
**`/shop balance withdraw <amount>`**

Transfers `amount` of currency from the shop's account to yours.

## /shop balance deposit *
**`/shop balance deposit <amount>`**

Transfers `amount` of currency to shop's account from yours.



