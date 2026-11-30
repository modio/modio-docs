---
id: monetization-how-it-works
title: How it Works
slug: /monetization/how-it-works
---

# How Marketplace Works

Our system is built to support cross-platform payments on web, in-game and console, allowing content creators and studios or publishers to earn revenue no matter where the purchase is made.

This guide covers:

* [Virtual Currency](#virtual-currency)
* [USD Pricing](#usd-pricing)
* [Wholesale Virtual Currency price and fees](#wholesale-virtual-currency-price-and-fees)
* [Examples](#examples)

## Virtual Currency

Players are able to purchase [virtual currency packs](/monetization/onboarding#virtual-currency-packs), either directly through your game page on mod.io or any platform you wish to make this available on (PC storefronts, console stores, or your own). Players can then use this currency to purchase premium UGC, the currency is paid to creators and the game publisher, in the form of Creator Credits, based on the revenue split you set in the [Monetization settings](/monetization/onboarding#monetization-settings).

## USD Pricing

Alternatively, you can set up the Marketplace to use USD pricing, in which case end users will purchase premium content for a set price in USD (it'll be USD only on the web, but converted to local currencies on external platforms). Virtual currency will still be used in the background to process the transaction, but it'll be essentially invisible to the end user.

## Wholesale Virtual Currency price and fees

Virtual Currency Packs are sold at a price of USD$0.01 per Virtual Currency, so $1 for 100, on which we charge a fixed wholesale rate of USD$0.0052 per Virtual Currency which covers our fee and payouts to creators which we manage for you. The remaining USD$0.0048 per Virtual Currency goes to the game publisher after payment processor fees are applied.

:::warning
**Currency Pack Discounts**
Studios should not apply discounts to any SKU's linked to [virtual currency packs](/monetization/onboarding#virtual-currency-packs) as
discounting a SKU _will not_ change the amount invoiced by mod.io.
:::

When the Marketplace is set up with USD pricing, a pack of currency of the value corresponding to the price of the content in USD will be automatically purchased and spent as part of the transaction. This means the two steps described below (first purchasing the currency pack, and then the premium UGC) become two parts of a single transaction. The breakdown & examples below, and the way costs are applied remain the same.

### Detailed breakdown

When $1 is spent to purchase 100 Virtual Currency, and this Virtual Currency is then used to purchase a piece of content:

* USD$0.48 (48%) is used to cover the payment processor fee (e.g. Steam, PlayStation™Store, XBOX, iOS, Android, or Tilia on Web), and the remainder is profit for the game studio
* USD$0.52 (52%) is used to cover the fixed wholesale rate of the Virtual Currency, broken down as follows:
    - USD$0.4 (40%) is allocated to the Virtual Currency earnings pool (i.e. the Marketplace economy)
        - When these 100 Virtual Currency are spent, the default is for 70% of the currency to go to the creator, and 30% go to the studio (this split can be adjusted in your dashboard)
    - USD$0.12 (12%) is charged as a fee by mod.io

A studio can expect a 20% to 61% share of the revenue from UGC sales, depending on the payment processor fee, and the revenue split configured. Creators can expect from 40% to 20%.

![Monetization Revenue Split](img/store-revenue-split-black.png)

### Fees

For sales happening on the mod.io platform, the fees described above are applied directly, and the game publisher receives their share of the revenue immediately.

However, sales made through external platforms (e.g. Steam, PlayStation Store, iOS) are paid directly to the studio; in that case, mod.io’s fee is paid by the publisher retroactively with a monthly invoice (see details below).

mod.io's fee is always a fixed $0.0012 per Virtual Currency, taken from the Virtual Currency wholesale rate.

Our payment processing partner; Thunes' fees are 5% plus $0.20 for transactions made directly through the mod.io web app.

### Invoices

Invoices will be issued at the start of the next calendar month for all Virtual Currency purchased on external platforms during the previous month. Because proceeds from sales on external platforms go directly to the game studio, we need to invoice back our fee and the value of the Virtual Currency in the Marketplace. Virtual Currency is charged at the wholesale Virtual Currency price, which is $0.0052 for every Virtual Currency sold.

## Examples

Here are some more detailed examples and illustrations of both sales originating from the mod.io web app, and sales originating from external platforms.

### Sales originating from mod.io web app

Player purchases Virtual Currency directly on mod.io (or using our web site or embedded web app). The price is $0.01 per Virtual Currency. In this example, we’ll assume the sale of a currency pack of 1000 Virtual Currency for $10.

From there Thunes will charge their fee, which is 5% of the total amount + $0.20 flat fee for each transaction. In this example, Thunes' fee is $0.7, leaving $9.3. 

We charge the Virtual Currency wholesale amount ($0.0052 per Virtual Currency sold). The Virtual Currency wholesale amount covers mod.io's fee, and the value of the currency in the economy.

mod.io gets $0.0012 per Virtual Currency of the wholesale amount. In this case, this would be $1.2. The Virtual Currency pool gets $0.004 per Virtual Currency of that wholesale amount. In this case, that would be $4. This is the value of the Virtual Currency in the Marketplace economy.

In this scenario, this leaves $4.1 that goes directly to the studio.

**Additional examples for Virtual Currency Packs sales, via mod.io:**

|          | **fee**                    | **100 Virtual Currency for $1** | **500 Virtual Currency for $5** | **1000 Virtual Currency for $10** |
|----------|----------------------------|---------------------------------|---------------------------------|-----------------------------------|
| Thunes   | 5%+$0.2                    | $0.25                           | $0.45                           | $0.70                             |
| mod.io   | $0.0012 / Virtual Currency | $0.12                           | $0.60                           | $1.20                             |
| VC pool  | $0.004 / Virtual Currency  | $0.40                           | $2.00                           | $4.00                             |
| Studio   | What's left                | $0.23                           | $1.95                           | $4.10                             |

The above covers the transaction for the purchase of Virtual Currency Packs. Following this, when the player purchases a piece of content using their Virtual Currency, we apply the revenue split set by the studio. So if a premium UGC item was sold for 1000 Virtual Currency and the studio had 70% go to the Creator and 30% go to the Studio then the Creator would get $2.8, and the Studio would get a further $1.2 on top of the money they’ve already earned from the currency pack sale.

So in total, the studio share after the sale of this Virtual Currency Pack, and its use to purchase premium UGC, would amount to $5.3.

![Virtual Currency Pack Sale In Store](img/store-flow-internal-black.png)

*Overview of the system for a Virtual Currency Pack sale of $10 happening via the mod.io web app.*

### Sales originating from external platforms (Steam, PlayStation, XBOX, etc.)

Player purchases Virtual Currency from an external platform (Steam, PlayStation Store, Microsoft Store, etc). The price is still $0.01 per Virtual Currency. In this example, we’ll again assume the sale of a currency pack of 1000 Virtual Currency for $10.

The external platform would charge 30% of that, leaving $7. Platforms rate vary, for example Epic Game Store would only charge 12%, but for this example we’ll assume a 30% rate which is the standard for Steam, PlayStation or XBOX. The studio will then get the remaining $7 paid directly to them by the platform as royalties.

mod.io will issue an invoice at the start of the following month to charge back the Virtual Currency wholesale amount for those 1000 Virtual Currency sold. We would charge the same Virtual Currency wholesale charge of $0.0052 per Virtual Currency. The invoice total would amount to $5.2, leaving $1.8 to the studio.

mod.io gets $0.0012 of the wholesale amount - which would be $1.2.
The Virtual Currency pool gets $0.004 of that wholesale amount - which would be $4.

**Additional examples for Virtual Currency Packs sales, via external platform:**

|          | **fee**                       | **100 Virtual Currency for $1** | **500 Virtual Currency for $5** | **1000 Virtual Currency for $10** |
|----------|-------------------------------|---------------------------------|---------------------------------|-----------------------------------|
| Platform | 30%                           | $0.30                           | $1.50                           | $3.00                             |
| mod.io   | $0.0012 per Virtual Currency  | $0.12                           | $0.60                           | $1.20                             |
| VC pool  | $0.004 per Virtual Currency   | $0.40                           | $2.00                           | $4.00                             |
| Studio   | What's left                   | $0.18                           | $0.90                           | $1.80                             |

The above covers the transaction for the purchase of Virtual Currency Packs. Following this, when the player purchases a piece of content using their Virtual Currency, we apply the revenue split set by the studio. If a UGC item was sold for 100 Virtual Currency and the studio had 70% go to the creator and 30% go to the studio then the creator would get $2.8 and the studio would get $1.2 on top of the money they’ve already earned from the currency pack sale.

So in total, the studio share after the sale of this Virtual Currency Pack, and its use to purchase premium UGC, would amount to $3.

![Virtual Currency Pack Sale External](img/store-flow-external-black.png)

*Overview of the system for a Virtual Currency Pack sale of $10 happening via the mod.io web app.*
