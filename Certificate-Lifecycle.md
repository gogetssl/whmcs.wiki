# Certificate lifecycle

Every SSL certificate you sell goes through the same journey: your client pays, the module buys the certificate, your client fills in the details and proves they own the domain, the certificate authority issues it, and later it is reissued, renewed or cancelled. Most of this runs by itself. This page is the map of that journey; each stage has its own page with the details.

> **Tip** - If you read only two sentences, read these: the certificate is **bought from GoGetSSL as soon as WHMCS creates the service**, before the client has entered any details. And renewals are counted from the end of the **order** (the 1 to 3 years paid for), not from the expiry date of the certificate itself.

## The journey at a glance

| Stage | Who acts | Status the client sees | Read more |
|-------|----------|------------------------|-----------|
| 1. Order and payment | Client | Pending, then Active in WHMCS | [Ordering and Configuration](Ordering-and-Configuration) |
| 2. Certificate bought at GoGetSSL | Module (on service creation) | Ready to set up / Awaiting Configuration | [Ordering and Configuration](Ordering-and-Configuration#2-the-module-buys-the-certificate) |
| 3. Configuration | Client (or a plugin using the certificate token) | Waiting for your order details | [Ordering and Configuration](Ordering-and-Configuration#3-the-client-configures-the-certificate) |
| 4. Validation | Client and the certificate authority | Validating / Processing | [Domain Validation](Domain-Validation) |
| 5. Issue and delivery | Module (scheduled job) | Issued | [Issue, Install and Reissue](Issue-Install-Reissue) |
| 6. Installation | Client, or AutoInstall | Issued / Installed | [Issue, Install and Reissue](Issue-Install-Reissue#installation), [AutoInstall SSL](AutoInstall-SSL) |
| 7. Reissue (as often as needed) | Client or admin | Processing, then Issued | [Issue, Install and Reissue](Issue-Install-Reissue#reissue) |
| 8. Renewal | Client pays, module orders | Issued | [Renewals](Renewals) |
| 9. Cancellation, expiry, revocation | Client, admin or certificate authority | Cancelled / Terminated / Expired / Revoked | [Cancellation, Expiry and Revocation](Cancellation-Expiry-Revocation) |

New to the module? Read [How It Works](How-It-Works) first: it explains the same journey as a story, with the reasons behind it.

## What runs by itself

You do not have to click anything for stages 2, 5 and the automatic parts of 6 to 9. Four scheduled jobs do the work, started by one cron line:

| Job | Its part in the lifecycle |
|-----|---------------------------|
| Order status sync (every 5 minutes) | Notices issued, reissued, renewed, expired, cancelled and revoked orders; stores the certificates and e-mails them. |
| Renewals, reminders and expiry (daily) | Expiry and reissue reminders, renewal invoices, subscription invoices, cancelling unpaid subscriptions before they renew. |
| AutoInstall queue (every 5 minutes) | Validation, installation, renewal and automatic reissue of AutoInstall certificates. |
| Prices and catalogue update (daily) | Prices of products with Auto on, product settings, below-cost checks. |

> **Watch out** - If the cron line is missing, certificates are not delivered and renewals are not invoiced. See [CRON Jobs](CRON-Jobs).

## Where you follow an order

- **Dashboard** - the certificate pipeline and the orders that need you. See [Dashboard](Dashboard).
- **Admin service tab** - everything about one order: status, validation, downloads, actions. See [Admin Service Tab](Admin-Service-Tab).
- **Certificate Log** - the step-by-step history of each order. See [Certificate Log and Logs](Certificate-Log-and-Logs).
- **What the client sees** - see [Client Area](Client-Area).

## Related pages

- [Domain Validation](Domain-Validation)
- [Renewals](Renewals)
- [Troubleshooting: Orders and Validation](Troubleshooting-Orders-and-Validation)
