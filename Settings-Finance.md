# Settings: Finance

## What this is for

This is where your profit is decided. GoGetSSL charges you its reseller price (in USD). The module turns that cost into the price your clients pay, and keeps it there when GoGetSSL's prices or exchange rates move. This screen sets the rules for that, protects you from selling below cost, and warns you before your GoGetSSL balance runs out.

For the reasoning behind a good pricing setup, read [Pricing Strategy](Pricing-Strategy). The [Pricing](Pricing) page is where you see and change individual prices.

![Settings: Finance](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/settings-finance.png)
*Pricing rules, below-cost protection, renewal prices, currency, billing and the reseller balance.*

## Where a client's price comes from

```
cost at GoGetSSL (USD)
  x exchange rate                     (only when WHMCS has no USD currency)
  + margin %                          (the product's own, or the Default margin)
  - per extra year                    (for 2 and 3 year terms, never below 0)
  at least cost + Minimum profit
  converted to each WHMCS currency, + Currency safety buffer % (not for USD)
  rounded up                          (.99 / .95 / half / whole; never down)
```

These rules apply to products with **Auto** pricing on, to **Apply margin** on the Pricing page, to the product import, and to new SAN options. A client markup (see [Client Markups](Client-Markups)) is added on top.

## When to change it

- **Before your first import.** See the warning below.
- GoGetSSL raised a price or the exchange rate moved, and you want the module to react differently.
- You sell in a currency other than USD.
- You want an earlier warning about your balance.

## Recommended setup

| Setting | Recommended | Why |
|---------|-------------|-----|
| Default margin | **Set it**, e.g. 30–50% | It is **0 when empty**: products with Auto pricing are then sold at your cost. |
| Minimum profit per certificate | e.g. 5 (USD) | 30% of a 6.00 certificate is only 1.80. This puts a floor under cheap DV products. |
| Price rounding | Up to .99 or .95 | Prices look deliberate, and rounding never lowers a price. |
| When a price is below cost | Raise the price automatically | Unless you read the e-mails and act on them the same day. |
| Existing services renew at | Update only when below cost | Loyal clients keep their price, and you never renew at a loss. |
| Currency safety buffer | 2–3% | Only if you sell in currencies other than USD. |
| Warn me when the money left is below | About one week of your sales | Time to top up before orders stop. |

> **Watch out:** the margin you choose in the **Import** dialog is applied only once, at import. The next daily price update recalculates every Auto product with **its own Profit Margin** or, if it has none, the **Default margin**, which is **0** when you haven't set it. Set the Default margin **before** you import products.

## Field reference

### Pricing

| Setting | What it does | Default | Recommended |
|---------|-------------|---------|-------------|
| Default margin | Added on top of the cost for products with Auto on that have no margin of their own. 0 sells at cost. A product's own **Profit Margin (%)** (on the [Products](Products) page) replaces it. | 0 (empty) | 30–50% |
| Minimum profit per certificate | In USD (or your default currency when WHMCS has no USD). A certificate always earns at least this much over its cost, whatever the margin says. Not applied to SAN options. | 0 (off) | e.g. 5 |
| Lower margin per extra year | Lowers the margin of 2 and 3 year terms per extra year. Margin 30, step 5: 1 year 30%, 2 years 25%, 3 years 20%. Never below 0. | 0 (same margin for every term) | 0–5, to make multi-year terms attractive |
| Price rounding | Rounds every calculated price **up**: no rounding (13.37), up to .99 (13.99), up to .95 (13.95), up to the next half (13.50), up to a whole number (14.00). | No rounding | .99 or .95 |
| Keep margin when costs change | Products with manual prices (Auto off) follow cost changes too, so their margin stays the same. | Off | On if you set prices by hand but want them to follow GoGetSSL |

The top of the screen also sums up what else changes client prices: how many products use automatic pricing, how many have their own margin, and which markups exist.

### Below-cost protection

A price can fall below your cost after a GoGetSSL price increase or an exchange rate move. The module checks this after every price update. On the Pricing page, prices below cost are red.

| Setting | What it does | Default | Recommended |
|---------|-------------|---------|-------------|
| When a price is below cost | **Tell me only**, or **Raise the price automatically**: the price is set to the product's normal price (cost + its margin, minimum profit and rounding), for manual and automatic prices alike. | Tell me only | Raise automatically |
| E-mail the administrators | A list of the prices below cost (or of the prices raised), sent once per change. | On | On |

### Renewal prices of existing services

When you change a price, WHMCS keeps charging existing services the price they were ordered with. This decides what they pay at their next renewal.

| Setting | What it does | Default | Recommended |
|---------|-------------|---------|-------------|
| Existing services renew at | **Keep the ordered price**: clients always renew at the price they first paid. Safe for clients, but if your cost goes up you can end up selling below cost. **Update only when below cost**: a service keeps its price until it no longer covers your cost, then moves to the current price. **Always the current price**: every service renews at today's price list, up and down, including services you gave a special price. | Keep the ordered price | Update only when below cost |
| E-mail the client before a price goes up | The client gets an e-mail when the renewal price of their service is raised. Lowered prices are not announced. | Off | On, if prices can go up |
| Price change e-mail | The text of that e-mail. It accepts WHMCS product e-mail merge fields such as `{$client_first_name}`, `{$service_product_name}`, `{$service_domain}`, `{$service_next_due_date}` and `{$signature}`, plus `{$old_price}` and `{$new_price}`. | Built-in text | Review the wording |

"Current price" means the product price, its SAN options and promotion today, plus the client's markup. Invoices that already exist don't change.

### Currency

GoGetSSL prices are in USD.

| Setting | What it does | Default | Recommended |
|---------|-------------|---------|-------------|
| Exchange rate USD to your default currency | Shown only when WHMCS has **no** USD currency; the module then converts the cost itself. **Fixed rate** (you enter it: 1 USD = this many units of your default currency) or **Daily rate (European Central Bank)**, updated before every price update. | Fixed rate | Daily rate |
| Currency safety buffer (%) | Added to prices in currencies other than USD, so an exchange rate move between two price updates doesn't eat your margin. | 0 (off) | 2–3 |

> **Tip:** when WHMCS **has** a USD currency, other currencies use WHMCS's own exchange rates (**System Settings > Currencies**). Let WHMCS update them automatically.

### Billing

This section has no fields. It explains what admins often look for:

- The module does **not** terminate unpaid certificates. WHMCS does it with its own rule (**System Settings > Automation Settings > Suspension & Termination**, "Terminate after X days"). Terminating a service also cancels its order at GoGetSSL when **Cancel Vendor Order On Terminate** is on ([General](Settings-General)).
- Unpaid ACME and Plan + Automate subscriptions are cancelled before they renew: see [Automated SSL](Settings-Automated-SSL).
- Renewal invoices and expiry reminders are set on [SSL Certificates: Renewals](Settings-SSL-Renewals) and [Automated SSL](Settings-Automated-SSL).

### Reseller balance

Certificate orders are paid from your GoGetSSL balance. If it runs out, paid orders can't be placed, and your clients wait for their certificates.

| Setting | What it does | Default | Recommended |
|---------|-------------|---------|-------------|
| E-mail me when an order fails for lack of funds | You get an e-mail as soon as GoGetSSL refuses an order because the balance is too low, so you can top up and send the order again. At most one e-mail every 6 hours. | On | On |
| Warn me when the money left is below | The balance is read every hour. Below this amount the WHMCS administrators get an e-mail, at most one a day while it stays low. Prepaid accounts: the balance counts. Credit accounts: the credit left (balance + credit limit). Accounts paid by monthly invoice are never stopped by the balance and get no warning. You also get an e-mail when the account is no longer active. | 0 (off) | About a week of your sales |

Above the threshold field the screen shows what the last check found, for example the balance and when it was read.

## Common questions

**I imported products with 40% margin, and the next day they were at cost.**
The import margin is used once. Set the **Default margin** here (or a **Profit Margin** per product), then run the price update or use **Apply margin** on the Pricing page.

**Will raising my margin change what existing clients pay?**
Not by itself. Existing services follow **Existing services renew at**.

**A paid order is stuck in Pending.**
Probably your GoGetSSL balance ran out (you got the "lack of funds" e-mail). Top up, then run **Module Commands > Create** on the WHMCS service page. See the [admin service tab](Admin-Service-Tab).

## Related pages

- [Pricing Strategy](Pricing-Strategy)
- [Pricing](Pricing)
- [Client Markups](Client-Markups)
- [Products](Products)
- [Settings](Settings)
