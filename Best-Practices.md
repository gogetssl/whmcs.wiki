# Best practices

Resellers who run the GoGetSSL Module without surprises do a handful of things the same way. This page collects them in one place, with the reason behind each one. Most take a minute to set up and save hours of support work or money later.

If you are setting up for the first time, follow [Quick Start](Quick-Start) and then tick off the [Go-Live Checklist](Go-Live-Checklist). Come back here once you are selling.

## Pricing: protect your margin

**1. Set the Default margin before your first import.**
The margin you choose in the Import dialog prices the products only once. The daily price update then reprices every product from your cost plus the product's own margin or, if it has none, the **Default margin** in [Settings - Finance](Settings-Finance). An empty Default margin counts as 0%, so your products drop to cost after the first update.

> **Watch out** This is the most common and most expensive mistake. Check **Settings > Finance** before you click Import.

**2. Add a Minimum profit and rounding.**
A percentage margin on a cheap DV certificate earns cents. A minimum profit (for example 5 USD) and rounding to .99 or .95 give clean prices that are always worth selling. See [Pricing Strategy](Pricing-Strategy).

**3. Import into a hidden or new product group and check the prices first.**
Imported products can be ordered immediately. Look at the [Pricing](Pricing) page before you show the group to your clients.

**4. Prefer "Update only when below cost" for renewal prices.**
Loyal clients keep their price, and you never renew at a loss when your cost goes up. See [Settings - Finance](Settings-Finance).

**5. Keep the currency buffer on if you sell in a currency other than USD.**
GoGetSSL charges you in USD. A buffer of 2 to 3 percent absorbs exchange-rate movements between price updates.

## Money and balance

**6. Keep Auto Setup on "after the first payment".**
The module buys the certificate as soon as WHMCS creates the service. With "as soon as an order is placed", you pay GoGetSSL for orders your clients never pay. Imported products already use the payment option, so leave it as it is. See [How It Works](How-It-Works).

**7. Keep a buffer on your GoGetSSL balance and set a low-balance alert.**
When the balance runs out, the purchase fails and the client's service waits as Pending until you top up and retry. Set the balance threshold in [Settings - Finance](Settings-Finance) to about a week of sales.

**8. Set "Terminate after X days" for overdue invoices in WHMCS.**
The module never terminates unpaid certificates by itself. WHMCS does, and with **Cancel Vendor Order On Terminate** on ([Settings - General](Settings-General)) the GoGetSSL order is cancelled with it.

## Renewals: make them hands-off

**9. Set reminder days.**
By default no expiry reminders are sent at all. Set for example `14,7,1` in [Settings - SSL Renewals](Settings-SSL-Renewals). WHMCS sends its own invoice reminders too, so a few dates are enough.

**10. Keep the renewal invoice 30 days before the order ends, with a payment term shorter than that.**
The certificate authority carries over at most 30 unused days, so a 30-day lead gives your client the most time without losing anything. The settings box turns amber when the payment term is longer than the lead. See [Renewals](Renewals).

**11. Keep "Renew With Same Order Details" on.**
Paid renewals are then submitted with the details of the previous order, so most renewals need nothing from your client.

**12. For subscriptions (ACME, Plan + Automate), keep "Terminate Unpaid Subscriptions" on.**
GoGetSSL renews subscriptions on its own schedule. If your client does not pay in time and the subscription is not terminated, you pay for the next period. See [ACME and Plan + Automate](ACME-and-Plan-Automate).

**13. Remember that multi-year orders are reissued, not renewed.**
A 2- or 3-year order is covered by several shorter certificates. The module e-mails your client a reissue reminder 30 days before each certificate ends (with AutoInstall SSL it reissues on its own). Renewal happens only at the end of the whole order. See [Issue, Install and Reissue](Issue-Install-Reissue).

## Make it easy for your clients

**14. Turn on the CSR generator.**
It is off by default, and without it a client must paste their own CSR. Most small-business clients cannot. When it is on, tell clients to download the private key right away: it can be downloaded for one hour, in the same browser session. See [Settings - SSL Certificates](Settings-SSL-Certificates).

**15. Help clients choose a validation method.**

| Certificate | Usually the easiest method |
|-------------|----------------------------|
| Single-domain DV, website already live | **HTTP file** (fastest) or **DNS TXT** |
| Wildcard | **DNS** (file validation is not possible for wildcards) |
| Client without DNS or FTP access | **E-mail** to admin@, administrator@ etc. of the domain |
| OV / EV | Any method for the domain. Warn the client that the organization checks (documents, phone call) take longer. |

Also ask clients to check their CAA DNS records before they order. The module shows a CAA warning when a record blocks the certificate authority. See [Domain Validation](Domain-Validation).

**16. Offer AutoInstall SSL to your cPanel hosting clients.**
It removes the most common tickets (CSR, validation, installation) and reissues certificates automatically before they expire. See [AutoInstall SSL](AutoInstall-SSL).

**17. Personalise the client-facing texts.**
Review the e-mail templates (company name, signature, support links) and the Issued message (link to your installation guides), then use **Send test**. See [Email Templates](Email-Templates).

## Before and after going live

**18. Test with one real low-cost order.**
The module has no test mode for your GoGetSSL account, so a test order is a real purchase. Buy the cheapest DV certificate for a domain you control, go through setup and validation as your client would, and watch it issue. Then cancel it if you do not need it.

**19. Keep the cron healthy.**
Use the module's own cron line, run it as the owner of the WHMCS files with PHP 8.1 or newer, and check the **Cron is running** indicator on the [Dashboard](Dashboard). Never set the renewal job to "never" while renewal invoices are automatic. See [CRON Jobs](CRON-Jobs).

**20. Retire products instead of deleting them.**
When GoGetSSL discontinues a product, use **Retire** (and "Cancel all renewals" if needed) on the [Products](Products) page. Deleting the WHMCS product leaves existing services without their product. See [Catalogue Sync](Catalogue-Sync).

**21. When an order seems stuck, check in this order:**
1. **Sync Certificate** on the [Admin Service Tab](Admin-Service-Tab).
2. The CAA notice and the validation status.
3. The [Certificate Log](Certificate-Log-and-Logs) of the order.
4. **Debug one order** in [Settings - Logs](Settings-Logs), only if you still need more detail.

## Related pages

- [Quick Start](Quick-Start)
- [Go-Live Checklist](Go-Live-Checklist)
- [FAQ](FAQ)
- [Troubleshooting](Troubleshooting)
