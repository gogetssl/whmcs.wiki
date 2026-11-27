# Settings: Products

## What this is for

GoGetSSL changes its catalogue from time to time. A product gets new terms or SAN limits, a product is discontinued, a new one appears. Every night the module compares the catalogue with your WHMCS products. This setting decides how much it may change **by itself**, and how much it only reports to you.

![Settings: Products](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/settings-products.png)
*How your product list follows the GoGetSSL catalogue.*

## When to change it

- You want full control: nothing changes without you (**Manually**).
- You run a hands-off shop: let the module also retire discontinued products (**Alterations and removal**).
- You want every new GoGetSSL product added automatically, hidden until you review it (**All**).

## Recommended setup

- **Sync mode: Only alterations** (the default) for most resellers, or **Alterations and removal** if you don't want to retire discontinued products by hand.
- Keep the e-mail on, so you know what changed.

> **Tip:** with **All (also import new products)**, new products are imported **hidden**, so clients can't order them until you have checked their prices and descriptions and un-hidden them. You still get the e-mail telling you what arrived.

## Field reference

| Setting | What it does | Default | Recommended |
|---------|-------------|---------|-------------|
| Sync mode | What the nightly catalogue sync may change by itself: **Manually** (nothing is changed, everything is reported), **Only alterations** (changed products are fixed: SAN options, product settings), **Alterations and removal** (also retires discontinued products; a product that still has active services is only hidden), **All (also import new products)** (also imports new products, hidden, for you to review). The **Re-sync** button on the Products page always updates the products, whatever is chosen here. | Only alterations | Only alterations |
| E-mail the administrators | A summary of the changes, and of what the module did, after the nightly sync. No changes, no e-mail. | On | On |

## Common questions

**A product disappeared from GoGetSSL. What happens to my clients' services?**
Existing orders keep working until they end. See [Catalogue Sync](Catalogue-Sync) for retiring a product and cancelling its renewals.

**I changed a product's name in WHMCS. Will the sync overwrite it?**
See [Catalogue Sync](Catalogue-Sync) for which fields the sync updates.

## Related pages

- [Catalogue Sync](Catalogue-Sync)
- [Products](Products)
- [Settings](Settings)
