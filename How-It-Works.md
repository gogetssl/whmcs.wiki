# How it works

This page tells the story of one certificate, from the moment your client pays until it is renewed or cancelled. Read it once before you sell: it explains why most settings exist, and it answers the questions resellers ask most often in their first weeks.

> **Two ideas to remember**
> 1. **The certificate is bought the moment WHMCS creates the service.** GoGetSSL charges your balance right then, before your client has entered any details.
> 2. **Renewals count from the end of the order, never from the certificate's own expiry date.** An order (1, 2 or 3 years) is covered by several shorter certificates, each reissued inside the order.

## The story of one SSL certificate

**1. Your client orders and pays.** They pick a product in your WHMCS cart, choose 1, 2 or 3 years and, where offered, extra domains (SANs). WHMCS creates the invoice.

**2. WHMCS creates the service, and the module buys the certificate.** When the invoice is paid, WHMCS creates the service (the product's **Auto Setup** decides when). At that moment the module buys the certificate from GoGetSSL, without any details yet. GoGetSSL charges your reseller balance now and gives back a **certificate token**. Your client gets the "Configuration Required" e-mail.

> **Watch out** If Auto Setup is "as soon as an order is placed", you pay GoGetSSL for orders your client never pays. Imported products start with "after the first payment"; keep it that way.

**3. Your client configures the certificate.** In your client area they paste a CSR (or let the module generate one), add the extra domains and choose how to prove each domain is theirs. See [Client Area](Client-Area).

**4. The certificate authority validates.** It checks each domain by e-mail, DNS record or a file on the website, and for OV/EV certificates the organization too. See [Domain Validation](Domain-Validation).

**5. The module delivers.** Every 5 minutes the **Order status sync** job asks GoGetSSL what changed. As soon as the certificate is issued, the module stores it, e-mails it to your client and shows the download buttons. On cPanel hosting, [AutoInstall SSL](AutoInstall-SSL) also installs it.

**6. Reissues during the order.** Certificates today are valid for a shorter time than the order your client paid for. Inside the order, the certificate is reissued at no cost as often as needed: when it nears its end, when the client changes server or key, or adds domains. Your client gets a "Reissue" reminder, and AutoInstall services reissue on their own.

**7. The order ends, and it renews.** Up to 30 days before the **order** ends, the module creates the renewal invoice. Why at most 30? A certificate authority carries over no more than 30 days of the old certificate into the new one, so a client who renewed earlier would lose the difference.
- **Paid:** the module renews with the same details (CSR, domains, contacts), and your client gets "Certificate Autorenewed".
- **Not paid:** WHMCS terminates the service with its own "Terminate after X days" rule, and the module cancels the order at GoGetSSL.

See [Renewals](Renewals) for the details.

**8. Cancellation, expiry, revocation.** If your client or you cancel, the module sends the cancellation to GoGetSSL and closes the service. If a certificate expires without renewal, or the certificate authority revokes it, the sync notices and closes the service too.

## The other lane: subscriptions

ACME and Plan + Automate products are **yearly subscriptions** instead of certificate orders. Your client's own ACME client or GoGetSSL's AutoInstall SSL agent requests the certificates inside the subscription.

The big difference: **GoGetSSL renews a subscription and charges your account on the renewal date by itself.** So the money must reach you **before** that date. The module creates the renewal invoice early, and if it is still unpaid when due, cancels the subscription the day before it renews, so you are never charged for a year your client did not pay. See [ACME and Plan + Automate](ACME-and-Plan-Automate).

## Who does what

| Step | Your client | You | The module (automatically) |
|------|------------|-----|---------------------------|
| Order and pay | Orders, pays | Sets products and prices | |
| Purchase | | Keeps the balance topped up | Buys the certificate on service creation |
| Configure | Enters CSR, domains, method | Can help from the admin tab | Places the order details at GoGetSSL |
| Validate | Approves e-mail, adds DNS record or file | Can change the method | Rechecks, shows the details |
| Deliver | Downloads, installs | | Stores, e-mails, installs (AutoInstall) |
| Renew | Pays the renewal invoice | Chooses renewal settings | Invoices, reminds, renews |

## What runs in the background

All automatic work is done by scheduled jobs started by **one cron line every 5 minutes**. Without that line, certificates arrive late and renewals are not invoiced. See [CRON Jobs](CRON-Jobs).

## Related pages

- [Quick Start](Quick-Start) - set everything up and run a test order
- [Certificate Lifecycle](Certificate-Lifecycle) - every stage in detail, with statuses
- [Renewals](Renewals) - invoices, reminders and unpaid renewals
- [Glossary](Glossary) - the words used in this wiki
