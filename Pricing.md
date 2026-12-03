# Pricing

## What this is for

The **Pricing** page is where you see and set what your clients pay for each product and term, next to what GoGetSSL charges you. Most of the time you only check it: with **Auto** pricing the module keeps prices in line with your cost and margin. You come here to set a special price by hand, apply a new margin to many products at once, or edit prices in a spreadsheet.

![Pricing page](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/pricing.png)
*The pricing grid of one currency: certificate and SAN prices per term, with your cost under each price.*

## Where a price comes from (in short)

Reseller cost (USD) → converted to the currency → plus margin, minimum profit and rounding (when **Auto** is on) → **base price** shown here → plus a client markup at checkout, if any → WHMCS promotions and taxes.

The rules behind that chain, and the setup we recommend, are explained on [Pricing Strategy](Pricing-Strategy).

> **Watch out:** with **Auto** on, the daily price update uses the product's own margin or the **Default margin** of [Settings – Finance](Settings-Finance). An empty Default margin counts as **0%**, so prices fall to cost.

## When to come here

- After importing products: check every price before the products go on sale.
- After a [Catalogue Sync](Catalogue-Sync) e-mail about cost changes, or a below-cost warning.
- When you want a fixed price for a product (untick Auto first).
- When you change your margin strategy: **Apply margin & save all**.

## The Pricing page

The grid shows one currency at a time (choose it with **Currency**). For every product it shows a row per item:

| Item | Meaning |
|------|---------|
| Certificate | The product price per term: 1 year, 2 years, 3 years (or the number of months of a one-time product). |
| Additional SAN | The price of one additional domain, per term. |
| Additional wildcard SAN | The price of one additional wildcard domain, per term. |
| Wildcard main domain (extra) | Only for products that offer a choice between a standard and a wildcard main domain. |

Under each price you see **cost** (your reseller cost in this currency) and, when [markups](Client-Markups) exist, what the client pays.

> **VAT in the cost (from 2.3.0):** if your GoGetSSL account pays VAT (an EU account without a validated VAT number), the reseller cost is the price plus VAT, as you are charged. A note at the top of the page names the rate included. Automatic pricing, the below-cost check, renewal costs and the cost and profit [reports](Reports-and-Statistics) all use this cost. Accounts without VAT see no change.

- An **empty price** disables that billing cycle on the order form.
- A **red field** is below your reseller cost.
- **Auto** ticked: the price update cron reprices the product from the cost and the margin. Untick it for products whose prices you set yourself.
- "not in the GoGetSSL catalogue" means GoGetSSL no longer lists the product or term.
- "no reseller price" means GoGetSSL has no price for that term.

### How to change prices by hand

1. Untick **Auto** for the product, so the next price update does not overwrite your prices.
2. Type the new prices. Use digits and a decimal point (for example `49.90`).
3. Click **Save all**.

### How to apply one margin to many products

1. Enter a value in **Margin %**.
2. Choose the scope: **this currency** or **all currencies**.
3. Click **Apply margin & save all** and confirm. Every enabled price is set to the reseller cost plus this margin.

> **Watch out:** this sets the prices once. It does not change the margin the daily price update uses, which is the product's own margin (Products page) or the **Default margin** in [Settings – Finance](Settings-Finance). To make a new margin stick, change the Default margin too.

### How to export and import prices (CSV)

Handy for many changes at once, or to compare your prices with a competitor's list in a spreadsheet.


1. Click **Export CSV** to download the current prices.
2. Edit the file in a spreadsheet.
3. Click **Import CSV** and choose the file.
4. A preview shows the price changes, the rejected rows with the reason, and the unchanged rows. Click **Import N changes** to apply them, or **Cancel**.

## Currencies in short

GoGetSSL prices are in USD. If WHMCS has a USD currency, other currencies use the WHMCS exchange rates (keep them updated in **System Settings > Currencies**). Without USD, the module converts using a fixed rate or the daily ECB rate. The setting and the currency safety buffer are on [Settings – Finance](Settings-Finance).

## Common questions

**My prices changed by themselves.** The product has **Auto** on and the daily price update applied the current cost and margin. Untick Auto, or set the margin you want as the product margin or default margin.

**A product shows no price on the order form for 2 or 3 years.** The price for that term is empty, or GoGetSSL does not sell that term. Enter a price, or check that GoGetSSL lists the term.

**Clients pay more than the Pricing page shows.** A markup applies. The Pricing page shows "client pays" under the prices; see [Client Markups](Client-Markups).

**A price field is red.** It is below your reseller cost, usually after a GoGetSSL price rise or an exchange-rate move. Raise it (or tick Auto). To have the module do this for you, set **When a price is below cost** to raise automatically in [Settings – Finance](Settings-Finance).

## Related pages

- [Pricing Strategy](Pricing-Strategy)
- [Settings – Finance](Settings-Finance)
- [Client Markups](Client-Markups)
- [Products](Products)
