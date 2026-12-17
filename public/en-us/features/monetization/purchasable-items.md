---
id: monetization-purchasable-items
title: Purchasable Items
slug: /monetization/purchasable-items
---

# Purchasable items

Purchasable items let creators sell in-game items, such as a hat or a pet, from their mods. You decide which types of items that your game supports and the most a creator can charge for each. Creators then add those items to their mods at their own price, and your game sells them through your purchase server.

:::note[Premium Feature]
Purchasable items are available on request. Contact us at [developers@mod.io](mailto:developers@mod.io) to enable them for your game.
:::

This guide covers:

* [How purchasable items work](#how-purchasable-items-work)
* [Prerequisites](#prerequisites)
* [Create item types](#create-item-types)
* [Archive an item type](#archive-an-item-type)
* [Add purchasable items to a mod](#add-purchasable-items-to-a-mod)
* [Sell purchasable items](#sell-purchasable-items)

## How purchasable items work

Your game delivers the item to the player. mod.io records who bought which item, from which mod and at what price, and shares the revenue with the mod's creator. mod.io doesn't track what each player holds in-game.

| Entity           | What is it?                                                                                                                                                               | Controlled by      |
|------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------|
| Item type        | A kind of item your game knows how to deliver, with a name, description, type and max price. One item type can cover many variants, for example a Red Hat and a Blue Hat. | Your game's admins |
| Type             | A label your game uses to map the item type to its own item logic, for example `hat`.                                                                                     | Your game's admins |
| Max price        | The most a creator can charge for an item of this type. It can't be changed after the item type is created.                                                               | Your game's admins |
| Purchasable item | An item type added to a specific mod, with the creator's price and, optionally, their own name and description.                                                           | The mod's creator  |

Item types can't be deleted, only archived. Archived items can be continued to be purchased, but are unable to be newly attached to other mods.

:::note[REST API]
In the REST API, item types are called inventories, and a mod's purchasable items are its mod inventories. See [Inventories](/restapi/monetization#inventories) for the endpoints.
:::

## Prerequisites

Before you can use purchasable items:

- Purchasable items must be enabled for your game by mod.io.
- [Monetization must be enabled](/monetization/enabling) for your game, with In-Experience transactions turned on.
- Each mod that sells items must have In-Experience transactions turned on, and its creator must be approved in your [Partner Program](/monetization/partner), if applicable.
- You need a [studio purchase server](/monetization/studio-as-purchase-server) to process purchases.

## Create item types

Only your game's admins can create item types.

1. In your game's admin dashboard, navigate to `Monetization > Settings > External Purchases`.
2. Make sure **Enable In-Experience transactions** is on and saved. The **Purchasable items** panel appears below the settings.
3. Select **Add type**.
4. Enter the **Item name** players see, the **Type** your game uses to recognise it, and a **Description**.
5. Enter the max **Price** a creator can charge. You can't change this later.
6. Select **Create**.

![The Create purchasable item type form, with Item name, Type, Description and Price fields.](img/purchasable-items-create-type.png)

To change an item type's name, type or description, select **Edit** on its row in the **Purchasable items** table.

## Archive an item type

Archive an item type when you no longer want creators to add it to their mods:

1. In the **Purchasable items** panel, find the item type on the **Active** tab.
2. Select **Archive** on its row, then confirm.

Mods that already sell the item keep selling it. If a creator removes an archived item from their mod, they can't add it again. Archived item types can't be edited.

To make an item type available again, select **Unarchive** on its row on the **Archived** tab.

![The Purchasable items panel in the monetization settings for your game, with Active and Archived tabs listing each item type and its max price.](img/purchasable-items-game-panel.png)

## Add purchasable items to a mod

A mod's creator chooses which of your item types their mod sells, and at what price.

1. In the mod's admin dashboard, navigate to `Monetization > Settings`.
2. Make sure **Enable In-Experience transactions** is on and saved. The **Purchasable items** panel appears below it.
3. Select **Add item**.
4. Choose an item **Type** from the list of your game's active item types.
5. Optionally, enter an **Item name** and **Description**. If you leave them empty, the item type's name and description are used.
6. Enter a **Price**, up to the item type's max price.
7. Select **Add**.

![The Add purchasable item form, with Type, Item name, Description and Price fields.](img/purchasable-items-add-item.png)

A mod can sell up to 100 items, and each item type can be added to a mod only once. To change an item's price, name or description, select **Edit** on its row. To stop selling it, select **Remove**.

![The Purchasable items panel in the monetization settings for a mod, listing the items the mod sells with their prices.](img/purchasable-items-mod-panel.png)

:::tip
To find out when a mod's items or prices change, create a [rule](/moderation/rules-engine/configuration#for-action) for the **Sync Mod Inventories** action with a [webhook](/moderation/rules-engine/webhooks).
:::

## Sell purchasable items

Your game lists the items a mod sells, and players buy them in your game. Your purchase server then records each purchase with mod.io. mod.io charges the price the creator has set, so your server never sends a price.

- To list item types and each mod's items in your game, see [Inventories](/restapi/monetization#inventories) in the REST API guide.
- To record purchases, see [Selling purchasable items](/monetization/studio-as-purchase-server#selling-purchasable-items).

## Next steps

Set up your purchase server to sell items by following the [Studio as Purchase Server](/monetization/studio-as-purchase-server) guide.
