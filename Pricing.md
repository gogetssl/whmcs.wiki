# Pricing

The module turns your GoGetSSL reseller cost into selling prices. Most resellers let it do this automatically: each product with **Auto** on gets cost plus margin, recalculated by the daily price update, with optional minimum profit and rounding. You can also set prices by hand, import them from a CSV file, and add percentage markups for chosen clients or products. This page explains the **Pricing** page, the pricing rules of **Settings > Finance**, currencies, and the **Markups** page.

![Pricing page](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/pricing.png)
*The pricing grid of one currency: certificate and SAN prices per term, with the cost under each price.*

## Where a client's price comes from

1. **Reseller cost** - the GoGetSSL price of the product and term, in USD.
2. **Base price** - cost converted to the currency, plus the margin, minimum profit and rounding (when **Auto** is on), or the price you entered (when Auto is off). This is the price stored in WHMCS.
3. **Markup** - an optional percentage added at checkout for a client or product (see [Markups](#markups)).
4. **WHMCS** - promotions, taxes and the client's currency, as for any WHMCS product.

## The Pricing page

The grid shows one currency at a time (choose it with **Currency**). For every product it shows a row per item:

| Item | Meaning |
|------|---------|
| Certificate | The product price per term: 1 year, 2 years, 3 years (or the number of months of a one-time product). |
| Additional SAN | The price of one additional domain, per term. |
| Additional wildcard SAN | The price of one additional wildcard domain, per term. |
| Wildcard main domain (extra) | Only for products that offer a choice between a standard and a wildcard main domain. |

Under each price you see **cost** (your reseller cost in this currency) and, when markups exist, what the client pays.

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

This sets the prices once. It does not change the margin the daily price update uses: that is the product's own margin (Products page) or the **Default margin** in Settings > Finance.

### How to export and import prices (CSV)

1. Click **Export CSV** to download the current prices.
2. Edit the file in a spreadsheet.
3. Click **Import CSV** and choose the file.
4. A preview shows the price changes, the rejected rows with the reason, and the unchanged rows. Click **Import N changes** to apply them, or **Cancel**.

## Pricing rules (Settings > Finance)

The default rules for turning cost into a price are on [Settings > Finance Settings](Settings#finance-settings). They apply to products with Auto on, to **Apply margin** on the Pricing page, to the product import and to new SAN options. The top of that screen also summarises what else changes client prices: how many products use automatic pricing, how many have their own margin, and which markups exist.

| Setting | What it does | Default |
|---------|-------------|---------|
| Default margin | Added on top of the cost for products with Auto on that have no margin of their own. 0 sells at cost. | |
| Minimum profit per certificate | In USD (or your default currency when WHMCS has no USD). A certificate always earns at least this much over its cost, whatever the margin says: 30% of a 6.00 certificate is only 1.80. Not applied to SAN options. | 0 (off) |
| Lower margin per extra year | Lowers the margin of 2 and 3 year terms per extra year. Margin 30, step 5: 1 year 30%, 2 years 25%, 3 years 20%. Never below 0. | 0 (same margin for every term) |
| Price rounding | Rounds every calculated price **up**: no rounding (13.37), up to .99 (13.99), up to .95 (13.95), up to the next half (13.50), up to a whole number (14.00). Rounding never lowers a price. | No rounding |
| Keep margin when costs change | Products with manual prices (Auto off) follow reseller cost changes, so their margin stays the same. | Off |

The product's own margin is set in **Profit Margin (%)** on the [Products](Products#how-to-edit-a-product) page and replaces the default margin for that product.

## Below-cost warnings

A price can fall below your reseller cost after a GoGetSSL price increase or an exchange rate move. The module checks this after every price update.

| Setting | Choices |
|---------|---------|
| When a price is below cost | **Tell me only** (default), or **Raise the price automatically** - the price is set to the normal price of the product (cost + its margin, minimum profit and rounding), for manual and automatic prices alike. |
| E-mail the administrators | A list of the prices below cost (or of the prices raised), sent once per change. On by default. |

On the Pricing page, prices below cost are red.

## Renewal prices of existing services

When you change a price, WHMCS keeps charging existing services the price they were ordered with. **Existing services renew at** decides what they pay at their next renewal:

| Choice | Effect |
|--------|--------|
| Keep the ordered price (default) | Clients always renew at the price they first paid. Safe for clients, but if your cost goes up you can end up selling below cost. |
| Update only when below cost (recommended) | A service keeps its price until that price no longer covers your cost, then it moves to the current price. Loyal clients keep their price and you never lose money. |
| Always the current price | Every service renews at today's price list, up and down, including services you gave a special price. |

"Current price" means the product price, its SAN options and promotion today, plus the client's markup. Invoices that already exist do not change.

With **E-mail the client before a price goes up** on, the client gets an e-mail when the renewal price of their service is raised (lowered prices are not announced). You can edit the text in **Price change e-mail**; it accepts WHMCS product e-mail merge fields such as `{$client_first_name}`, `{$service_product_name}`, `{$service_domain}`, `{$service_next_due_date}` and `{$signature}`, plus `{$old_price}` and `{$new_price}`.

## Currencies

GoGetSSL prices are in USD.

- **WHMCS has a USD currency:** other currencies are converted with the exchange rates of WHMCS (**System Settings > Currencies**). Keep those rates up to date (WHMCS can update them automatically).
- **WHMCS has no USD currency:** the module converts the cost itself. Choose **Exchange rate USD to your default currency**: **Fixed rate** (you enter the rate: 1 USD = this many units of your default currency) or **Daily rate (European Central Bank)**, updated before every price update.
- **Currency safety buffer** (percent) is added to prices in currencies other than USD, so an exchange rate move between two price updates does not eat your margin. 0 = off.

Prices on the Pricing page are in the client's billing currency.

## Markups

**More > Markups** changes what clients pay without changing the base prices on the Pricing page. A markup adds a percentage to the price when a client orders: +10 makes it 10% higher, -5 gives a 5% discount. The price is calculated from the Pricing value for each billing cycle and currency, and shown in the cart and at checkout (on the standard and Lagom order forms).

![Markups page](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/markups.png)
*Markup rules per client and product, as a percentage on top of the base price.*

1. Choose a **Client** (or **All clients**).
2. Choose a **Product** (or **All SSL products**).
3. Enter the **Markup %** and click **Add / change**.

The most specific rule wins: client + product, then client + all products, then all clients + product, then the rule for everybody. A rule for **All clients** and **All SSL products** changes every price for every client, so use it with care. Existing services keep the price they were ordered at (unless the renewal price setting above changes it).

## Common questions

**My prices changed by themselves.** The product has **Auto** on and the daily price update applied the current cost and margin. Untick Auto, or set the margin you want as the product margin or default margin.

**A product shows no price on the order form for 2 or 3 years.** The price for that term is empty, or GoGetSSL does not sell that term. Enter a price, or check that GoGetSSL lists the term.

**Clients pay more than the Pricing page shows.** A markup applies. The Pricing page shows "client pays" under the prices, and Settings > Finance lists the markups.
