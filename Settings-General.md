# Settings: General

## What this is for

This screen shapes the **client area** pages the module adds, the look of the **admin pages**, what happens at GoGetSSL when you **terminate a service** in WHMCS, and the company search of the **LEI** order form.

The client area pages are there to save you support tickets. Clients see their certificates by status and by domain, and get free SSL tools (decoder, key match, converter) without having to ask you.

![Settings: General](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/settings-general.png)
*Client area pages, admin area, service lifecycle and the LEI company search.*

## When to change it

- You want the SSL menu on fewer (or more) client area pages, or a different "Expires Soon" window.
- You know the module well and want less explanatory text in the admin area.
- You cancel orders at GoGetSSL by hand and don't want terminations to do it.
- You want to check a client's cancellation before the certificate is cancelled.
- You sell LEI codes to companies that don't have an LEI yet.

## Recommended setup

- Keep **SSL Summary**, **SSL Certificates By Domain** and **SSL Tools For Clients** on.
- Set **Expires Soon** to the same number of days as your first expiry reminder (see [Renewals settings](Settings-SSL-Renewals)), so the client sees the same window in the client area and in the e-mails.
- Keep **Cancel Vendor Order On Terminate** on.
- Keep **Clients Cancel Certificates At Once** on if clients may cancel by themselves. Turn it off to get a WHMCS cancellation request first.

> **Watch out:** WHMCS terminates unpaid services with its own rule (**System Settings > Automation Settings**, "Terminate after X days"). With **Cancel Vendor Order On Terminate** on, such a termination also cancels the order at GoGetSSL. That is usually what you want: you stop being responsible for an order nobody paid for. Turn it off only if you cancel orders at GoGetSSL by hand.

## Field reference

### Client Area

| Setting | What it does | Default | Recommended |
|---------|-------------|---------|-------------|
| SSL Summary | Shows the client's SSL orders (all, unpaid, processing, expiring soon) on the client area home page and in the sidebar. | On | On |
| Show the SSL menu on | The pages where the "SSL Certificates" menu (certificates by status, by domain, SSL tools) appears in the client area sidebar. Empty: every page except the client home page, which has its own SSL panel. You can type a WHMCS template name to add a page that is not listed. | Empty (all pages) | Empty |
| Expires Soon (days) | A certificate is shown as "Expires Soon" this many days before its due date. Choices: 10, 15, 30, 60, 90. | 30 | Same as your first reminder day |
| SSL Certificates By Domain | A client area page that lists every domain with its current certificate and the history of earlier ones. | On | On |
| SSL Tools For Clients | A client area page with a CSR / certificate decoder, key match, format converter, CSR generator and SSL checker. They run on your server and call no API. | On | On |

See [Client Area](Client-Area) for what these pages look like.

### Admin Area

| Setting | What it does | Default | Recommended |
|---------|-------------|---------|-------------|
| Hide Info Messages | Removes the large "What you will find here" blocks under the page titles. Warnings, errors and confirmations stay. | Off | Off until you know the module |
| Dashboard Period | The period of the sales, profit and issued-certificate figures on the [Dashboard](Dashboard): last month, last 90 days, last year or total. | Last month | Your choice |

### Service Lifecycle

| Setting | What it does | Default | Recommended |
|---------|-------------|---------|-------------|
| Cancel Vendor Order On Terminate | Terminating the service in WHMCS also cancels the certificate order or subscription at GoGetSSL. | On | On |
| Clients Cancel Certificates At Once | **Yes**: the Cancel button in the client area cancels the certificate or subscription at GoGetSSL immediately. **No**: the button opens the WHMCS cancellation request, and the order is cancelled when the service is terminated. This applies to certificates, ACME and AutoInstall SSL. | Yes | Your choice |

> **Watch out:** With **No**, two other settings must be on. Cancellation requests in WHMCS (**System Settings > General Settings > Other**): without them clients see no Cancel button. And **Cancel Vendor Order On Terminate**: without it the termination does not cancel the order at GoGetSSL.

### LEI Codes

| Setting | What it does | Default | Recommended |
|---------|-------------|---------|-------------|
| Company Register Search | Yes: the LEI order form also searches the company registers of most countries (OpenCorporates; needs an API token). No: it finds only entities that have or had an LEI (GLEIF, free). Switching it off removes a saved token. | No | Yes only if you sell many first-time LEI codes |
| OpenCorporates API Token | Shown when the search is on. Leave it empty to keep the saved token. | Empty | |

## Common questions

**A client says the SSL menu is missing on a page.**
Add that page's WHMCS template name in **Show the SSL menu on**, or leave the field empty to show it everywhere.

**Do the SSL tools send the client's private key anywhere?**
No. They run on your WHMCS server and call no outside API.

**I terminated a service by mistake. Is the certificate gone?**
With **Cancel Vendor Order On Terminate** on, the order was cancelled at GoGetSSL. Check the [Certificate Log](Certificate-Log-and-Logs) and contact GoGetSSL support.

## Related pages

- [Client Area](Client-Area)
- [Cancellation, Expiry and Revocation](Cancellation-Expiry-Revocation)
- [Other Products: LEI codes](Other-Products)
- [Settings](Settings)
