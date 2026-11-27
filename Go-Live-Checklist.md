# Go-Live Checklist

Go through this list before you announce SSL certificates to your clients. Each item takes a minute, and each one prevents a problem we see resellers run into: lost margin, unpaid certificates you paid for, or a pile of tickets.

## Money

- [ ] **GoGetSSL balance has a buffer.** Every paid order is charged to your balance at once. With too little balance, the purchase fails and the client's service stays Pending.
- [ ] **Low-balance warning set.** In [Settings – Finance](Settings-Finance), set a threshold (recommended: about a week of your typical sales). The module checks the balance every hour and e-mails the administrators.
- [ ] **Default margin set** in [Settings – Finance](Settings-Finance). Empty means 0%, and the daily price update then sells at cost. See [Pricing Strategy](Pricing-Strategy).
- [ ] **No red prices** on the [Pricing](Pricing) page (red = below your cost).
- [ ] **Auto Setup is "when the first payment is received"** on every product (the import default). "As soon as an order is placed" buys certificates for unpaid orders.

## Renewals and unpaid services

- [ ] **Expiration reminders set** (for example `14,7,1`) in [Settings – SSL Renewals](Settings-SSL-Renewals). The default is no reminders at all.
- [ ] **Renewal invoice timing is not amber.** In the same screen, the payment term should end before the order ends. The screen marks the box amber when it doesn't.
- [ ] **WHMCS "Terminate after X days" is set** (WHMCS: **Automation Settings > Suspension & Termination**). The module never terminates unpaid certificates itself; WHMCS does, and terminating also cancels the order at GoGetSSL.
- [ ] **Selling subscriptions?** Keep **Terminate Unpaid Subscriptions** on in [Settings – Automated SSL](Settings-Automated-SSL). GoGetSSL renews subscriptions on a fixed date, paid or not.

## Client experience

- [ ] **CSR generator on** in [Settings – SSL Certificates](Settings-SSL-Certificates), unless all your clients make their own CSR.
- [ ] **Client e-mails reviewed.** On the [Email Templates](Email-Templates) page, read at least "Configuration required", "Certificate issued" and the renewal reminder. Check the company name and signature, then use **Send test to administrators**.
- [ ] **Issued SSL message and processing guide** point to your own install guides or support page ([Settings – SSL Certificates](Settings-SSL-Certificates)).
- [ ] **Subscriber agreement** stays required (default on). The CA terms must be accepted.

## Operations

- [ ] **Cron runs.** The dashboard shows no "A task has never run" or "is failing" ([CRON Jobs](CRON-Jobs)).
- [ ] **One real test order** went the full path: paid, set up, validated, issued, downloaded ([Quick Start](Quick-Start#step-8-place-one-real-test-order-5-min-plus-validation-time)).
- [ ] **"Debug one order" is off** in [Settings – Logs](Settings-Logs) after your tests.
- [ ] **Product group visible** and the product descriptions read well on the order form.

Done? You're live. Over the first weeks, keep an eye on the dashboard's **Needs your attention** panel and the [Catalogue Sync](Catalogue-Sync) e-mails.
