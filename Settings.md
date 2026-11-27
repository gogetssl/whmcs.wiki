# Settings

All module settings are on **Addons > GoGetSSL Module > Settings**. The menu on the left has nine screens: API Settings, General, SSL Certificates, Automated SSL, Products, Finance Settings, Email notifications, CRON Settings and Logs. Each screen is one form with a save bar at the bottom: it says **Unsaved changes** while you have changed something and **Save changes** stores it. If you try to leave with unsaved changes, the browser asks first. Fields that belong to a switch appear only while the switch is on.

The tables below list every option with the help text of the module and the default where it is known.

- [API Settings](#api-settings)
- [General](#general)
- [SSL Certificates](#ssl-certificates)
- [Automated SSL](#automated-ssl)
- [Products](#products)
- [Finance Settings](#finance-settings)
- [Email notifications](#email-notifications)
- [CRON Settings](#cron-settings)
- [Logs](#logs)

---

## API Settings

![Settings: API](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/settings-api.png)
*The GoGetSSL account and the optional TheSSLStore connection.*

### GoGetSSL API Settings

| Setting | What it does |
|---------|-------------|
| Partner Code | The partner code of your GoGetSSL account. |
| Auth Token (leave empty to keep the saved one) | The auth token of your GoGetSSL account. A saved token is never shown again: the field shows `************`. Leave it empty to keep the saved token; type a new one to replace it. |

### Connect TheSSLStore products

Optional. With a TheSSLStore account connected, the GoGetSSL Module can also sell products GoGetSSL does not sell itself (currently CodeGuard; see [Other Products](Other-Products#cross-vendor-products-codeguard)). Products both vendors sell are never offered from TheSSLStore, so nothing is imported twice.

| Setting | What it does |
|---------|-------------|
| Connect | On: those products appear on the Products page for import. Off: they are hidden again. You can switch it off only while none of them is a WHMCS product. |
| Live Partner Code / Live Auth Token | The live credentials of your TheSSLStore account. |
| Sandbox Partner Code / Sandbox Auth Token | The sandbox credentials, used when Operation Mode is the test mode. |
| Operation Mode | Live or sandbox for the TheSSLStore account. |

### Buttons

- **Test Connection** tests the credentials in the form without saving them. It says "Nothing is saved yet" when the form differs from what is stored.
- **Save changes** tests and saves. If an account fails, nothing is saved: correct it and save again.
- With **Connect** on, both buttons work on both accounts and show the result of each one separately.

---

## General

![Settings: General](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/settings-general.png)
*Client area pages, admin area, service lifecycle and the LEI company search.*

### Client Area

| Setting | What it does | Default |
|---------|-------------|---------|
| SSL Summary | Shows the client's SSL orders (all, unpaid, processing, expiring soon) on the client area home page and in the sidebar. | On |
| Show the SSL menu on | The pages where the "SSL Certificates" menu (certificates by status, by domain, SSL tools) appears in the client area sidebar. Empty: every page except the client home page, which has its own SSL panel. You can type a WHMCS template name to add a page that is not listed. | Empty |
| Expires Soon (days) | A certificate is shown as "Expires Soon" this many days before its due date (10, 15, 30, 60 or 90). | 30 |
| SSL Certificates By Domain | A client area page that lists every domain with its current certificate and the history of the earlier ones. | On |
| SSL Tools For Clients | A client area page with a CSR / certificate decoder, key match, format converter, CSR generator and SSL checker. They run on your server and call no API. | On |

See [Client Area](Client-Area) for what these pages look like.

### Admin Area

| Setting | What it does | Default |
|---------|-------------|---------|
| Hide Info Messages | Removes the large "What you will find here" blocks under the page titles. Warnings, errors and confirmations stay. | Off |
| Dashboard Period | The period of the sales, profit and issued certificates on the [Dashboard](Dashboard): last month, last 90 days, last year or total. | Last month |

### Service Lifecycle

| Setting | What it does | Default |
|---------|-------------|---------|
| Cancel Vendor Order On Terminate | Terminating the service in WHMCS also cancels the certificate order or subscription at GoGetSSL. | On |

> WHMCS terminates unpaid services with its own rule (**System Settings > Automation Settings**, "Terminate after X days"). With this setting on, such a termination also cancels the order at GoGetSSL. Turn it off only if you cancel orders at GoGetSSL by hand.

### LEI Codes

| Setting | What it does | Default |
|---------|-------------|---------|
| Company Register Search | Yes: the LEI order form also searches the company registers of most countries (OpenCorporates, needs an API token). No: it finds only entities that have or had an LEI (GLEIF, free); a saved token is removed. | No |
| OpenCorporates API Token | Shown when the search is on. Leave empty to keep the saved token. | |

---

## SSL Certificates

![Settings: SSL Certificates](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/settings-ssl.png)
*Validation, CSR generator, ordering, downloads, client messages and renewals of certificates.*

### SSL Validation

| Setting | What it does |
|---------|-------------|
| Disable Email Validation | E-mail validation is not offered for any SSL certificate; only HTTP/HTTPS file and DNS. |
| Auto Admin/Tech Details For DV Orders | DV orders use the client's profile for the administrative and technical contacts, so the client does not have to fill them in. |
| Use Fixed Technical Details | Sends the same technical contact with every order. When on, fill in every field: First Name, Last Name, Organization Name, Job Title, Email Address, Address, City, Zip Code, State/Region, Postal Code and Country. |

### CSR Generator

| Setting | What it does |
|---------|-------------|
| Enable CSR Generator | Clients can let the module generate the CSR and private key during configuration. |
| Use Profile Details For CSR | On: the generator starts filled in with the client's profile (country, state, city, company, e-mail), the order's domain as the common name and "IT" as the department. The client can change every field. Off: the form starts empty, with only the Default CSR Country selected. |
| Default CSR Country | The country the generator selects first while Use Profile Details is off. |

### Ordering And Agreement

| Setting | What it does | Default |
|---------|-------------|---------|
| Skip the web server question | Yes: clients are not asked which web server they use (Other is recorded). No: clients choose their web server from the WHMCS list; the choice is shown on the service. The certificate is the same either way. | Yes |
| Require Agreement | The client has to accept the subscriber agreement of the product's certificate authority before the order is placed. The agreement is chosen automatically from the product's brand. | On |
| Sectigo agreement | For Sectigo, Comodo, PositiveSSL, InstantSSL, EssentialSSL: **Agreement link** (opened from the checkbox; empty = the name without a link) and **Text above the checkbox** (optional, HTML allowed). | Link to the Sectigo legal page |
| DigiCert agreement | The same for DigiCert, GeoTrust, RapidSSL, Thawte. | Link to the DigiCert legal repository |
| GoGetSSL agreement | The same for GoGetSSL-brand products. | Link to the GoGetSSL legal page |
| Text above the checkbox (other certificate authorities) | Used for any other authority, and for the authorities above that have no text of their own. | Empty |

### Certificate Delivery

The download buttons clients see once their certificate is issued. Each gives the same certificate, packed the way a type of server expects. Turn off the ones your clients do not need; if all are off, the ZIP is offered. All are on by default.

| Format | Content |
|--------|---------|
| Everything in one ZIP | All files below in one ZIP. The safe choice when you do not know the client's server. |
| Certificate only | The certificate alone (.crt). For control panels with separate fields for certificate and CA bundle (cPanel, Plesk, DirectAdmin). |
| Intermediate certificates (CA bundle) | Only the intermediates (.ca-bundle). |
| Certificate with intermediates (full chain) | Certificate and intermediates in one file (.fullchain.crt). For most modern servers, load balancers, Caddy, newer Apache. |
| Nginx | Same content as the full chain, named for Nginx (.chained.crt). |
| Apache | A ZIP with certificate and CA bundle as two files. |
| Windows IIS / Tomcat | Certificate and intermediates in one PKCS#7 file (.p7b). |

### Client Messages

| Setting | What it does |
|---------|-------------|
| Processing Guide | Shown to the client while the certificate is validated (HTML allowed). Can be replaced per product. |
| Issued SSL Message for | Choose **General (other certificates)**, **Sectigo SSL** or **DigiCert SSL**, and a **Language**, to see and edit that message. |
| Show this message (Sectigo / DigiCert) | On: clients get the brand's message in their language, with a link to the installation guide. Off: the General message. On by default. |
| Issued SSL Message - brand (language) | The built-in text, which you can change (HTML allowed). Left unchanged, it follows the module's wording in future updates. Languages without a built-in translation show the English text: translate it for your clients. |
| Issued SSL Message (General) | Shown once the certificate is issued when no brand message applies: S/MIME, code signing, other brands, or a brand whose message is off. Can be replaced per product. |
| Certificate Email Template | The e-mail that sends the issued certificate as attachments. Besides the module template you can choose your own: create a **Product/Service** e-mail template in WHMCS and use `{$crt_code}` for the certificate and `{$ssl_certyficate}` for the CA bundle. A template of another type is not used. |

### Renewals (Standard Billing)

| Setting | What it does | Default |
|---------|-------------|---------|
| Visible "Renew" Button Before Expiration | Clients see a Renew button while the order is still running. | |
| Visible "Renew" Button After Expiration | Clients see a Renew button after the order has ended. | |
| Renew Order Via Existing Order | On: the renewal stays on the same WHMCS service (the expiring certificate stays downloadable until it expires). Off: the renewal gets a new service and the old one is closed when its order ends. | |
| Renew With The Same Order Details | On: a paid renewal is ordered at once with the previous CSR, domains and contacts, and the client gets "Certificate Autorenewed". Off: the client gets "Renewal Details Required" and sends them again. When GoGetSSL refuses the previous details, the client is asked for new ones instead of the renewal failing. | On |
| Additional Days For Renewal Order (Sectigo) | Days of the old Sectigo certificate added to the renewed one (Sectigo allows up to 30). Not set: the days actually left, up to 30. Can be overridden per service on the [admin service tab](Admin-Service-Tab). | Not set |

See [Certificate Lifecycle](Certificate-Lifecycle#renewal) for how renewals work.

### Recurring and One-time Orders

**All Orders**

| Setting | What it does | Default |
|---------|-------------|---------|
| Additional SAN Pricing | Price of SANs a client adds after the order. **Full price for the billing period** (what GoGetSSL charges you), or **Prorated to the next due date**. One-time orders always pay the full SAN price. | Full price |

**Recurring Orders**

| Setting | What it does | Default |
|---------|-------------|---------|
| Create Automatic Renewal Invoice | On: the module creates the renewal invoices, from the days set below, and WHMCS's own invoicing is held back for these services: one invoice per renewal. Off: WHMCS invoices renewals by its own Invoice Generation setting. | |
| Send Expiration Notifications | Days before expiry on which the client gets a reminder, comma separated, 0-30 (for example `30,14,7,1`). Works with or without renewal invoices: with the invoice switch off, this is reminder-only mode. | |
| Create Renewal Invoice: Days Before The Order Ends | The invoice is created this many days before the **order** ends (never the certificate's own expiry). At most 30: a certificate authority carries over no more than 30 days of the old certificate, so a client who renewed earlier would lose the difference. | 30 |
| Payment Term (Days) | The invoice falls due this many days after it is created. | 14 |

Under these two fields a box says in words what they mean together, for example "Invoice created 30 days before the order ends and due 14 days later: 16 days before the end". It turns amber when the invoice falls due after the order ends: a client who pays on the due date then renews after the certificate has expired. It costs you nothing (the renewal is ordered only once paid), but their site runs without a valid certificate meanwhile.

**One-time Orders**

| Setting | What it does |
|---------|-------------|
| Create Automatic Renewal Invoice | The module creates a renewal invoice for one-time products. |
| Days Before Expiry | When that invoice is created. |
| Send Expiration Notifications | Reminder days, comma separated, 0-30. |

---

## Automated SSL

![Settings: Automated SSL](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/settings-automated.png)
*AutoInstall on cPanel and the renewal of ACME and Plan + Automate subscriptions.*

### AutoInstall (cPanel)

| Setting | What it does | Default |
|---------|-------------|---------|
| Wildcard DNS Validation Timeout (minutes) | If DNS validation of a wildcard certificate is not completed within this many minutes, the module switches the order to e-mail validation and notifies the client. | 65 |
| Allow cPanel servers with a self-signed certificate | AutoInstall connects to the WHM API of your cPanel servers with the server credentials saved in WHMCS. Off (safer): only servers whose WHM certificate is valid for their name. A server with a self-signed or expired certificate, or added to WHMCS by IP address, then fails with a certificate error. On: such servers are reached too, but the credentials are no longer protected against a fake server. This is not about your clients' website certificates. | Off |
| Auto Reissue Days Before Expiration | AutoInstall certificates are reissued automatically this many days before they expire, as long as the order continues. 0 disables automatic reissue. | 7 |
| AutoInstall Report E-mail | A daily e-mail to the administrators: certificates installed (new orders, renewals, automatic reissues), the ones that failed and must be installed by hand, and the ones still waiting for validation after 3 days. Nothing new, no e-mail. | On |

See [AutoInstall SSL](AutoInstall-SSL).

### Renewals (Subscription Billing)

For ACME and Plan + Automate subscriptions. GoGetSSL renews a subscription and charges your account on its renewal date by itself, so these settings make sure your client pays before that.

| Setting | What it does | Default |
|---------|-------------|---------|
| Create Automatic Renewal Invoice | The module creates the renewal invoice of each subscription. | |
| Create Renewal Invoice: Days Before The Subscription Renews | At most 30. | 30 |
| Payment Term (Days) | The invoice falls due this many days after it is created. An unpaid renewal is cancelled at GoGetSSL the day before it would renew, so the client keeps the year already paid and you are not charged for the next one. | 14 |
| Send Expiration Notifications | Reminder e-mails before the renewal. | |
| Terminate Unpaid Subscriptions | When the renewal invoice is still unpaid after its due date, the subscription is cancelled at GoGetSSL before it renews and the service is terminated. | |
| Renewal Paid But Still Pending | A renewal the client paid whose payment has not cleared yet ("Payment Pending"). **Treat as unpaid**: cancelled the day before GoGetSSL renews it. **Wait 3/7/14/30 days**: not cancelled for that long; a warning reminds you that GoGetSSL may charge you before the payment clears. A "Payment Pending" invoice is never cancelled by the module. | Treat as unpaid |
| "Buy More Domains" Price | Price of domains (slots) a client buys during the subscription period. **Prorated to the next renewal**, or **Full yearly price**. The renewal always charges the full yearly price for all domains. | |

The box under the invoice fields turns amber when the invoice falls due the day before the renewal, and red when it falls due on or after the day GoGetSSL renews the subscription (you would be charged before your client pays).

---

## Products

![Settings: Products](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/settings-products.png)
*How your product list follows the GoGetSSL catalogue.*

| Setting | What it does | Default |
|---------|-------------|---------|
| Sync mode | What the nightly catalogue sync may change by itself: **Manually**, **Only alterations**, **Alterations and removal**, **All (also import new products)**. See [Products > Catalogue changes](Products#catalogue-changes). The Re-sync button on the Products page always updates the products. | Only alterations |
| E-mail the administrators | A summary of the changes and of what the module did, after the nightly sync. No changes, no e-mail. | On |

---

## Finance Settings

![Settings: Finance](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/settings-finance.png)
*Pricing rules, below-cost protection, renewal prices, currency, billing and the reseller balance.*

The pricing sections (**Pricing**, **Below-cost protection**, **Renewal prices of existing services**, **Currency**) are explained on the [Pricing](Pricing#pricing-rules-settings--finance) page.

### Billing

This section has no fields, only an explanation that admins often look for:

- Unpaid certificates are **not** terminated by the module. WHMCS does it with its own rule (**System Settings > Automation Settings > Suspension & Termination**, "Terminate after X days"). Terminating a service also cancels its order at GoGetSSL when **Cancel Vendor Order On Terminate** is on ([General](#service-lifecycle)).
- Unpaid ACME and Plan + Automate subscriptions are cancelled before they renew: see [Automated SSL](#renewals-subscription-billing).
- Renewal invoices and expiry reminders are on [SSL Certificates](#recurring-and-one-time-orders) and [Automated SSL](#renewals-subscription-billing).

### Reseller balance

Certificate orders are paid from your GoGetSSL balance. If it runs out, paid orders cannot be ordered and your clients wait for their certificates.

| Setting | What it does | Default |
|---------|-------------|---------|
| E-mail me when an order fails for lack of funds | You get an e-mail as soon as GoGetSSL refuses an order because the balance is too low, so you can top up and send the order again. At most one e-mail every 6 hours. | On |
| Warn me when the money left is below | The balance is read every hour. Below this amount the WHMCS administrators get an e-mail, at most one a day while it stays low. Prepaid accounts: the balance counts; credit accounts: the credit left (balance + credit limit); accounts paid by monthly invoice are never stopped by the balance and get no warning. You also get an e-mail when the account is no longer active. 0 = off. | 0 (off) |

Above the threshold field the screen shows what the last check found, for example the balance and when it was read.

---

## Email notifications

![Settings: Email notifications](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/settings-email.png)
*Every e-mail the module sends, with its status and an Enable / Disable button.*

The list shows every e-mail the module sends to clients, grouped as on the Emails page, with **Sent when** and the status: enabled, disabled, not sent (by this version) or edited. **Enable** / **Disable** switches an e-mail on or off; **Edit** opens it on the Emails page. See [Email Templates](Email-Templates).

---

## CRON Settings

![Settings: CRON](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/settings-cron.png)
*The live cron panel, the one cron line of the module, and a block per job.*

This screen shows what starts the module's jobs (its own cron line, the WHMCS cron, or nothing and why), the cron line to schedule, and for each job what it does, its state, its last run and how often it runs. The details are on [CRON Jobs](CRON-Jobs).

| Setting | Choices | Recommended |
|---------|---------|-------------|
| Prices and catalogue update - How often it runs | every day, every week, every month, never | every day |
| Order status sync - How often it runs | every 5 / 10 / 30 minutes, every hour, every 3 / 12 hours, every day, never | every 5 minutes (default) |
| Renewals, reminders and expiry - How often it runs | every day, never | every day |
| AutoInstall queue (cPanel) | runs every time the module cron line starts | |

---

## Logs

![Settings: Logs](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/settings-logs.png)
*Which logs the module keeps, and the debug mode for one order.*

Switching a log off stops new entries; stored entries stay.

| Setting | What it does | Default |
|---------|-------------|---------|
| Certificate Log | The history of each certificate order (order, validation, issue, installation, reissue, renewal, extra SANs, administrator changes), on the Certificate Log page. Clients also see the activity of their certificates from it. | On |
| Technical log (Logs page) | Technical messages of the module (GoGetSSL API and cron errors, notices), on the Logs page. With it off, failures are harder to trace. | On |
| Events | What the crons and order actions did: status changes, notifications, renewal invoices, price updates. Errors are always recorded. | On |
| API requests | Which requests to GoGetSSL are logged: **Don't log**, **Failures only**, **Failures and changes (recommended)**, **Everything, including reads (debugging)**. Reads are the crons asking for the status of every pending order every few minutes: they fill the log quickly. The same choice decides what goes to the WHMCS Module Log. | Failures and changes |
| WHMCS Module Log | Writes the requests to GoGetSSL and cPanel and their answers to the WHMCS Module Log (**System Logs > Module Log**). Shows No while the Module Log is switched off in WHMCS. Yes also turns it on in WHMCS, where it records every module; No stops only this module. Passwords and keys are never written. | On |
| WHMCS Activity Log | Writes certificate events (order placed, reissue, validation, installation, cancellation) to the WHMCS Activity Log. | On |

### Debug one order

Tracing a problem with one order? Record everything for that service for a limited time, whatever the settings above say. It returns to normal by itself.

| Setting | What it does |
|---------|-------------|
| Service IDs | Service numbers separated by commas, for example `71, 58` (the number after # in Related Item, or the ID in the WHMCS service URL). Every GoGetSSL request, including reads, and every event of these services is recorded. Empty turns debug mode off. |
| Record for | 1 hour, 4 hours, 12 hours, 24 hours or 3 days. Saving starts the period again. |

While debug mode is on, the Logs page shows a notice with a **Stop now** button. See [Certificate Log and Logs](Certificate-Log-and-Logs).
