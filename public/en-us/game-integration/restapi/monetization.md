---
id: restapi-monetization
title: Marketplace Endpoints
slug: /restapi/monetization
---

# REST API Marketplace Endpoints

The REST API contains numerous endpoints that can be used to directly interact with the [Marketplace](/monetization/marketplace) feature without having to use a Plugin. Below is an at-a-glance view of the important endpoints for Marketplace. All endpoints require the game to be monetized before they will work.

This guide covers:

* [PlayStation marketplace isolation](#playstation-marketplace-isolation)
* [User wallets](#user-wallets)
* [User purchases](#user-purchases)
* [Paid UGC](#paid-ugc)
* [Managing file access](#managing-file-access)
* [Inventories](#inventories)
* [General Monetization endpoints](#general-monetization-endpoints)

## PlayStation marketplace isolation

By default, purchases and wallets on PlayStation are kept separate from other platforms. On PlayStation, send `X-Modio-Portal: ps` and `X-Modio-Platform` (`ps4` or `ps5`) on the wallet, purchase, purchases, subscriptions and rating requests below. See [PlayStation marketplace isolation](/restapi/platforms#playstation-marketplace-isolation) for the fields involved.

:::warning
Enabling shared purchases (cross-commerce) carries additional requirements, and the setting can no longer be changed once a live purchase has been made on a PlayStation platform. Read the [PlayStation Marketplace guide](/platforms/playstation#marketplace) before changing it.
:::

## User wallets

For a user to make a purchase, they must first have a wallet. To do so, call the following endpoint: [get user wallet](/restapi/docs/get-user-wallet). This endpoint requires your game_id to fetch the wallet. On PlayStation, send `X-Modio-Portal: ps` so the wallet uses the PlayStation gateway scope. The intention is for this endpoint to be client-side in-game to:
- Register the user with the marketplace.
- Create or fetch a wallet for the user in your game.
- Read balances of the wallet.
- Read the deficit of a wallet. (Note: The deficit refers to any amount the user owes the marketplace in cases where a refund could not be fully processed.)

## User purchases

### Purchase a mod

Once you have a wallet, the user is ready to make a purchase. To do so, call the following endpoint: [purchase a mod](/restapi/docs/purchase). On PlayStation, send `X-Modio-Portal: ps` so the purchase stores the correct `wallet_gateways` value. The intention is for this endpoint to be client-side in-game to:
- Purchase a mod from the marketplace.
- Subscribe them to the mod they just purchased.

### Get user purchases

To get a list of all the purchases a user has made, call the following endpoint: [get user purchases](/restapi/docs/get-user-purchases). On PlayStation, send `X-Modio-Portal: ps` to return PlayStation purchases only. The intention for this endpoint is to be used client-side in-game to:
- Check if the user owns the mod.
- Sync mods that may have been refunded (they will no longer appear in this list).

### Get user subscriptions

To list mods the authenticated user is subscribed to, call [get user subscriptions](/restapi/docs/get-user-subscriptions). On PlayStation, send `X-Modio-Portal: ps` to filter paid subscriptions by purchase `wallet_gateways`.

## Paid UGC

To get a list of all the paid mods in the marketplace, call the following endpoint: [get mods](/restapi/docs/get-mods) with the `revenue_type` filter. The following options are available:

0 = Free Mods only in results  
1 = Paid Mods only in results  
2 = Free and Paid Mods in the results

## Managing file access

The API has a number of game options that can be enabled to manage file CDN access to mods. Please see the value of `api_access_options` in the game object returned by the endpoint: [get game](/restapi/docs/get-game). This can be managed via the web interface or the API.

- `4` (Authorised downloads) requires the user's bearer token to be supplied when downloading a mod.
- `8` (Paid downloads) requires the user's bearer token and checks that the user owns premium UGC before allowing the download.

Neither option is on by default, so premium UGC can be downloaded without purchase unless your game turns on `8`. See [Download Protection](/monetization/download-protection) for what each option does and how to turn it on.

## Inventories

Inventories are the API name for [purchasable items](/monetization/purchasable-items): an inventory is an item type your game defines, and a mod inventory is an inventory a mod sells at its own price. If purchasable items are enabled for your game, use these endpoints:

- [Get Game Inventories](/restapi/docs/get-game-inventories) lists your game's inventories. Filter with `archived=0` for active inventories only, or `archived=1` for archived ones.
- [Add Game Inventory](/restapi/docs/add-game-inventory) and [Edit Game Inventory](/restapi/docs/edit-game-inventory) create, update and archive inventories. Only game admins can call them, and `max_price` can't be changed after an inventory is created.
- [Get Mod Inventories](/restapi/docs/get-mod-inventories) lists the inventories a mod sells, with the mod's price, name and description for each. Call it from your game to show what a mod sells.
- [Sync Mod Inventories](/restapi/docs/sync-mod-inventories) sets the inventories a mod sells.

Sync Mod Inventories replaces the mod's full list each time:

- Inventories in the request are added, or updated if the mod already sells them.
- Inventories left out of the request are removed. An empty list removes everything.
- The update is all or nothing. If any entry is invalid, for example a price above the inventory's `max_price`, nothing changes.
- A mod can sell up to 100 inventories. An archived inventory can stay on a mod, but can't be newly added.

Prices and `max_price` are in Virtual Currency. Purchases are recorded by your purchase server. See [Selling purchasable items](/monetization/studio-as-purchase-server#selling-purchasable-items).

## General Monetization endpoints

For all other available endpoints, please see this REST API doc: [monetization documentation](/restapi/docs/get-game-token-packs).
