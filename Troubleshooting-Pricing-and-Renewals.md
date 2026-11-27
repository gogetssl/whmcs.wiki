# Troubleshooting: pricing and renewals

Problems with prices and with renewal invoices. Back to [Troubleshooting](Troubleshooting).

## Prices

**Prices changed by themselves.**
- *Cause:* products with **Auto** on are repriced by the daily price update from the cost and the margin: the product margin, or the **Default margin** of [Settings > Finance](Settings-Finance). The margin used at import is not stored, and an empty Default margin counts as 0, so prices can fall to your cost.
- *Fix:* set the Default margin (or a margin per product), or untick Auto. See [Pricing](Pricing) and [Pricing Strategy](Pricing-Strategy).

**Prices look wrong in another currency.**
- *Cause:* GoGetSSL prices are in USD and are converted.
- *Fix:* with a USD currency in WHMCS, check the exchange rates under System Settings > Currencies. Without USD, check the rate in Settings > Finance > Currency. A **Currency safety buffer** adds a percentage on top.

**Clients pay more than the Pricing page shows.**
- *Cause:* a markup applies (More > Markups).
- *Fix:* the Pricing page shows "client pays" under the prices. See [Client Markups](Client-Markups).

**A price is red on the Pricing page.**
- *Cause:* it is below your reseller cost.
- *Fix:* raise it, or set **When a price is below cost** to **Raise the price automatically** in [Settings > Finance](Settings-Finance).

**Existing clients still renew at an old price.**
- *Cause:* that is how WHMCS works: a service keeps its recurring amount.
- *Fix:* choose what existing services pay in **Settings > Finance > Renewal prices of existing services**.

## Renewals

**No renewal invoice was created.**
- **Create Automatic Renewal Invoice** is off: WHMCS then invoices by its own Invoice Generation setting.
- The invoice is created the set number of days before the **order** ends, not the certificate's expiry. A 3-year order with 1-year certificates is invoiced once, at the end of the 3 years; the certificates in between are reissued (see [Renewals](Renewals#multi-year-orders-reissue-not-renewal)).
- The **Renewals, reminders and expiry** job must run daily (see [CRON Jobs](CRON-Jobs)).

**The client got two renewal invoices.**
- *Cause:* another tool, or WHMCS itself, also invoices these services.
- *Fix:* with **Create Automatic Renewal Invoice** on, the module holds back WHMCS's own invoice generation for its services. Check that the setting is on, and that no other tool creates invoices for these services.

**No renewal reminders are sent.**
- *Cause:* **Send Expiration Notifications** is empty by default. One-time billing cycles get no reminders.
- *Fix:* enter the days, for example `14,7,1`, in [Settings > SSL Certificates (renewals)](Settings-SSL-Renewals).

**The client has no Renew button.**
- *Cause:* the Renew buttons (before / after expiry) are off by default; one-time services cannot be renewed there.
- *Fix:* switch them on in [Settings > SSL Certificates (renewals)](Settings-SSL-Renewals).

**Unpaid certificates are not terminated.**
- *Cause:* the module does not terminate unpaid certificates.
- *Fix:* set **Terminate after X days** in WHMCS (**System Settings > Automation Settings**). The termination then also cancels the order at GoGetSSL when **Cancel Vendor Order On Terminate** is on.

**I was charged for a subscription renewal the client did not pay.**
- *Cause:* GoGetSSL renews subscriptions on their renewal date by itself.
- *Fix:* make sure the renewal invoice falls due **before** that day (the box in [Settings > Automated SSL](Settings-Automated-SSL) turns red otherwise), and that **Terminate Unpaid Subscriptions** is on. See [Renewals](Renewals#subscriptions-acme-and-plan--automate).

## Related pages

- [Renewals](Renewals)
- [Pricing](Pricing)
- [Settings > Finance](Settings-Finance)
