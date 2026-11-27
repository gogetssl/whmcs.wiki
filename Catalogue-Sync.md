# Catalogue Sync

## What this is for

GoGetSSL's product list isn't fixed. New certificates appear, SAN limits and terms change, costs move, and now and then a product is withdrawn. Without help you would find out when a client's order fails. The catalogue sync compares the GoGetSSL catalogue with yesterday's every day, updates your WHMCS products where that is safe, and tells you about everything else.

## What it checks

For each product: name, validation type, category, SAN limits and types, available terms, and the reseller cost of each term. Each change is recorded as **new**, **changed**, **discontinued** or **returned**, together with what the module did about it.

The check runs with the daily price update ([CRON Jobs](CRON-Jobs)). The administrators get an e-mail after the sync when something changed.

## Choose how much it may change by itself

The **Sync mode** is in [Settings – Products](Settings-Products).

| Mode | What happens | Good for |
|------|-------------|----------|
| Manually | Nothing is changed; every change is only reported. | Resellers who review every change by hand. |
| **Only alterations** (default) | Changed products are updated (SAN options, product settings). New and discontinued products are only reported. | Most resellers. |
| Alterations and removal | Also retires products GoGetSSL stopped selling (missing on two different days). A product with active services is only hidden, and its services keep working. It is shown again if GoGetSSL offers it again. | Hands-off resellers who don't want to sell what can't be bought. |
| All | Also imports new products, hidden and with the Default margin, into a hidden group "GoGetSSL Module: new products to review". Nothing goes on sale unchecked. | Resellers who want the full catalogue and check the review group regularly. |

> **Recommended:** "Only alterations" to start with. Move to "Alterations and removal" once you trust the e-mails. Choose "All" only if you will really review the new-products group, and make sure your Default margin is set first.

> **Tip: built-in safety.** The very first sync only records a starting point and changes nothing. If GoGetSSL ever returns far fewer products than before, for example during an outage, nothing is retired and you get a warning instead.

## How to review changes

1. Open **Products > Catalogue changes**. It lists the changes of the last 90 days, newest first, with the action the module took.
2. For **new** products you want to sell: import them (see [Products](Products#how-to-import-products)), or with mode "All", move them out of the review group and show them.
3. For **discontinued** products: retire the WHMCS product so nobody orders it, then plan the existing clients' move to another product. **Cancel all renewals** stops their renewals when you are ready.
4. For **cost** changes: check the [Pricing](Pricing) page. Products with **Auto** on are repriced by the daily update anyway. For the others, the below-cost check warns you if a price no longer covers your cost.

## Re-sync products now

**Re-Sync Products** on the Products page reads the GoGetSSL catalogue straight away and updates your products: configurable options, SAN limits and product settings. Use it right after GoGetSSL announces a product change, instead of waiting for the nightly run. It always updates the products, whatever the sync mode says.

## Common questions

**A product shows "Removed by GoGetSSL". Are my clients affected?** Not right away: their certificates keep working until their order ends. GoGetSSL no longer sells it, though, so retire it before someone orders it, and plan a replacement for the renewals.

**A product shows "Check options".** Its SAN limits changed at GoGetSSL. Click **Fix options** on the Products page.

**Can I turn off the change e-mails?** Yes, in [Settings – Products](Settings-Products). We recommend keeping them: it's one short e-mail, sent only when something changed.

## Related pages

- [Products](Products)
- [Settings – Products](Settings-Products)
- [Pricing](Pricing)
