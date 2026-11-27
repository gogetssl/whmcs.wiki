# FAQ

Business and everyday questions. For error messages and stuck orders, see [Troubleshooting](Troubleshooting).

## Money

**Do I pay GoGetSSL before my client pays me?**
No, as long as you keep the import default. Imported products are set to Auto Setup "when the first payment is received": WHMCS creates the service only after the client pays, and only then does the module buy the certificate. If you change a product to "as soon as an order is placed", you buy certificates for orders that may never be paid.

**What happens if my GoGetSSL balance runs out?**
GoGetSSL refuses the purchase. The client has paid, but their service stays Pending, and the administrators get an e-mail "reseller balance too low" (at most every 6 hours). Top up, then open each affected service and run **Create** again. To see it coming, set a low-balance threshold in [Settings – Finance](Settings-Finance); the module checks your balance every hour.

**Can I test the module without spending money?**
Not with GoGetSSL products: there is no test mode for the GoGetSSL account in this module. Your test order is a real purchase. Use your cheapest DV certificate, see [Quick Start](Quick-Start#step-8-place-one-real-test-order-5-min-plus-validation-time).

**My prices changed by themselves. Why?**
The product has **Auto** pricing on (every imported product does), and the daily price update recalculated it from your current cost and margin. The margin used is the product's own margin or, when it has none, the **Default margin**. That is 0% when empty. See [Pricing Strategy](Pricing-Strategy).

**GoGetSSL raised a price. Do my clients pay more?**
New orders: only for products with **Auto** on, after the next daily price update. Existing services: by default they keep renewing at the price they were ordered at. You can change that with **Existing services renew at** in [Settings – Finance](Settings-Finance). "Update only when below cost" is a good middle way.

**Can I give one client a discount?**
Yes, with a negative markup on [Client Markups](Client-Markups), for all products or just one.

## Certificates

**The client paid for 3 years, but the certificate is valid for about a year. Is that wrong?**
No. CAs no longer issue certificates for several years. The order runs for 3 years, and the certificate is **reissued inside the order** before it expires: automatically with AutoInstall, otherwise the client gets a reminder and reissues it in a few clicks. It doesn't cost you anything extra. See [How It Works](How-It-Works).

**My clients don't know what a CSR is.**
Turn on **Enable CSR Generator** in [Settings – SSL Certificates](Settings-SSL-Certificates); it is off by default. The client then fills in a short form and the module makes the CSR and the private key. On cPanel hosting, [AutoInstall SSL](AutoInstall-SSL) removes the CSR step completely.

**The client lost the private key.**
The certificate can't be used without it. Ask the client to **reissue** the certificate with a new CSR (or the generator). It is free and gives a new certificate for the new key.

**Which validation method should my clients use?**
For a single-domain certificate on a live website, HTTP file is usually quickest. For a wildcard, use DNS. If the client can't edit DNS or upload files, e-mail validation to an address like admin@ works. See [Domain Validation](Domain-Validation).

**How long until a certificate is issued?**
DV: usually minutes after the validation record, file or e-mail is in place. OV: typically 1–3 days. EV: several days, because the CA checks the organization and may phone it. The module checks every 5 minutes and delivers the certificate as soon as it is issued.

## Renewals and unpaid services

**When is the client invoiced for a renewal?**
By default 30 days before the order ends, due 14 days later. See [Renewals](Renewals).

**What happens if the client doesn't pay the renewal?**
- **Certificates:** the module doesn't terminate them; your WHMCS "Terminate after X days" rule does. Terminating also cancels the order at GoGetSSL.
- **Subscriptions (ACME, Plan + Automate):** GoGetSSL renews them on a fixed date, so by default the module cancels an unpaid subscription before that date. Otherwise you would pay for the year.

## Products and catalogue

**GoGetSSL stopped selling a product I offer. What happens to my clients?**
Their certificates keep working until their order ends. On the Products page the product shows **Removed by GoGetSSL**. Retire it (nobody can order it any more) and, when you are ready, use **Cancel all renewals**. See [Catalogue Sync](Catalogue-Sync).

**Can I sell a certificate together with a hosting plan?**
Yes: **Sell as product addon** on the [Products](Products#sell-a-certificate-as-a-product-addon) page.

**Can I bring in certificates I bought outside WHMCS?**
Yes: [Import Existing Orders](Import-Existing-Orders).

## The module

**Will updating the module lose my settings or orders?**
No. Everything is stored in the WHMCS database, not in the module files. See [Updating the Module](Updating-the-Module).

**Can I run the module next to the old GoGetSSL module?**
Yes. Choose "Install as a new standalone module" in the setup wizard, or migrate later. See [Migration from the Legacy Module](Migration-from-the-Legacy-Module).
