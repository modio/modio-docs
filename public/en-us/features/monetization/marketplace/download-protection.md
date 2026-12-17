---
id: monetization-download-protection
title: Download Protection
slug: /monetization/download-protection
---

# Download Protection

Your game chooses whether players must be signed in, or own the content, to download premium user-generated content (UGC). This guide explains what happens by default and how to protect premium UGC downloads for your game.

This guide covers:

* [Default behaviour](#default-behaviour)
* [Download protection options](#download-protection-options)
* [Turn on download protection](#turn-on-download-protection)
* [Check the setting in your game](#check-the-setting-in-your-game)

## Default behaviour

By default, mod.io doesn't require players to be signed in or to own premium UGC to download it. Anyone with the download URL for a premium mod file can download it without purchasing it.

This is intentional, because some games need to share premium UGC with players who haven't bought it. For example, a multiplayer server that owns premium UGC may need every connecting player to download it.

:::warning
If players shouldn't be able to download your game's premium UGC without buying it, turn on **Paid downloads**. Marketplace doesn't turn it on for you.
:::

## Download protection options

There are two download protection options. You can turn on either or both of them.

| Option               | API value | What it does                                                                                                                                                                               |
|----------------------|-----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Authorised downloads | `4`       | Every download needs the bearer token of a signed-in user. It doesn't check whether the user owns premium UGC.                                                                             |
| Paid downloads       | `8`       | Downloads of premium UGC (UGC with a price above 0) need the bearer token of a signed-in user who has purchased or subscribed to the UGC, or who can moderate it. Free UGC isn't affected. |

When one of these options blocks a download, the REST API returns one of these errors:

| Status | Error ref | When                                                           |
|--------|-----------|----------------------------------------------------------------|
| `401`  | `11060`   | The request has no bearer token for a signed-in user.          |
| `403`  | `900037`  | Paid downloads is on and the user doesn't own the premium UGC. |

Downloads can fail with other errors too, such as `401` / `11005` for an expired or revoked token. See [Errors](/restapi/errors) for the full list.

## Turn on download protection

The dashboard checkboxes for these options are worded as permissions ("Allow..."), so you untick a checkbox to turn its protection on.

1. Open your game's dashboard from the [My Content](https://mod.io/content) page.
2. Go to **General settings** > **Content settings**.
3. To turn on **Authorised downloads**, untick **Allow downloads for unauthenticated users**.
4. To turn on **Paid downloads**, untick **Allow API downloads for premium UGC without requiring purchase**. The label uses your game's name for UGC (for example, "premium mods"), and the checkbox only appears once Marketplace is enabled for your game.
5. Select **Save**.

:::tip
We recommend leaving both checkboxes unticked for Marketplace games, unless your game needs players to download premium UGC they haven't bought.
:::

## Check the setting in your game

Your game client can read the current setting from the `api_access_options` field of the [Game Object](/restapi/docs/schemas/game-object). The field is a bitwise value: if it includes `4`, Authorised downloads is on, and if it includes `8`, Paid downloads is on.

Send the player's bearer token with download requests whenever either option is on.

:::note
If your game keeps PlayStation purchases separate, the ownership check only finds PlayStation purchases when the download request is sent with `X-Modio-Portal: ps` and the matching `X-Modio-Platform`. See [PlayStation marketplace isolation](/restapi/platforms#playstation-marketplace-isolation).
:::

## Next steps

See [Marketplace In Action](/monetization/marketplace-in-action) to manage the purchase flow and refunds for your game.
