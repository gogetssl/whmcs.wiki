# Certificate lifecycle

This page follows one SSL certificate from the order to its renewal or cancellation, and says at each step what the client does, what you can do, and what the module does by itself through its scheduled jobs. Most confusion among administrators comes from two points: the certificate is **bought from GoGetSSL when WHMCS creates the service**, and renewals are counted from the end of the **order** (the 1 to 3 years paid for), not from the certificate's own expiry date.

## Overview

| Stage | Who acts | Service status in the module |
|-------|----------|------------------------------|
| 1. Order and payment | Client | Pending, then Active in WHMCS |
| 2. Certificate bought at GoGetSSL | Module (on service creation) | Awaiting Configuration |
| 3. Configuration | Client (or a plugin with the certificate token) | Processing |
| 4. Validation | Client / certificate authority | Processing |
| 5. Issue and delivery | Module (cron) | Issued (active) |
| 6. Installation | Client, or AutoInstall | Issued / Installed |
| 7. Reissue (as often as needed) | Client or admin | Processing, then Issued |
| 8. Renewal | Client pays, module orders | Issued |
| 9. Cancellation, expiry, revocation | Client, admin or certificate authority | Cancelled / Terminated |

## 1. Order and payment

The client orders the product in the WHMCS cart, chooses the billing cycle (1, 2 or 3 years) and, where offered, additional domains (SANs). WHMCS creates the invoice. When the client pays, WHMCS creates the service according to the product's **Auto Setup** setting.

> Use **Automatically setup the product as soon as the first payment is received** (product configuration on the [Products](Products#how-to-edit-a-product) page). "As soon as an order is placed" buys the certificate before the client has paid.

## 2. The certificate is bought

When WHMCS creates the service ("Module Create"), the module:

1. Buys the certificate from GoGetSSL **at once, without its details**. GoGetSSL charges your account now. In return it gives a **certificate token**.
2. Sets the service to **Awaiting Configuration**.
3. E-mails the client "Configuration Required" with the link to the configuration page.

If GoGetSSL refuses the purchase (for example the balance is too low), nothing is stored, WHMCS keeps the service **Pending** and shows the error. Top up and click **Module Create** on the service again. The [low balance warning](Settings#reseller-balance) helps you avoid this.

The certificate token is shown to the client and on the [admin service tab](Admin-Service-Tab). With it, the client can also complete the order in GoGetSSL's cPanel, Plesk and other plugins instead of the WHMCS client area.

## 3. Configuration by the client

The client opens the service in the client area and follows the four steps shown at the top: **Order paid**, **Enter details**, **Validate domain**, **Certificate issued**. In **Enter details** they choose:

- **How to install**: **Autoinstall (via cPanel)** - the module creates the CSR, validates where possible and installs the certificate (cPanel/WHM only; see [AutoInstall SSL](AutoInstall-SSL)) - or **Manual Enrollment** - any server; the client pastes a CSR or lets the module generate one, and installs the certificate themselves.
- **CSR**: paste their own, or tick **Generate CSR automatically**. A generated private key must be downloaded right after submitting: it is kept for a short time only.
- **Additional domains (SANs)**, up to the number paid for.
- **Domain validation method** per domain: e-mail (with the approver address), HTTP file, HTTPS file, or DNS record. See [Domain Validation](Domain-Validation).
- **Contacts**: administrative contact, and for OV/EV the organization details.
- The **subscriber agreement** of the certificate authority, when required.

On submit, the module completes the order at GoGetSSL and the service moves to validation. For OV and EV certificates the client also gets the "Organization Validation Required" e-mail. Your integrations can react through the hook described in [Customization](Customization#hooks).

The dashboard lists services still awaiting configuration under **Needs your attention**, so you can remind those clients.

## 4. Validation

The certificate authority checks that the client controls each domain (and, for OV/EV, the organization). The client sees the validation details on the service page: the DNS record to create, the file to upload or the approver address. They can **Revalidate** (ask the authority to check again), **Resend DCV email** and **Change Approval Method**. You can do the same from the [admin service tab](Admin-Service-Tab).

If a CAA DNS record of the domain does not allow the certificate authority, the client page and the admin tab show a warning with the record to add. See [Domain Validation](Domain-Validation#caa-records).

## 5. Issue and delivery (automatic)

The **Order status sync** job (every 5 minutes by default) asks GoGetSSL which orders changed. When a certificate is issued, the module:

1. stores the certificate and the CA bundle;
2. sets the service's dates;
3. e-mails the client "Send Certificate" with the files attached;
4. shows the issued page in the client area with the download buttons and the Issued SSL message.

## 6. Installation

- **Manual**: the client downloads the certificate in the format their server needs (ZIP, certificate only, CA bundle, full chain, Nginx, Apache, IIS/Tomcat) and installs it with their private key. The formats offered are set in [Settings > SSL Certificates](Settings#certificate-delivery).
- **Install on server**: when the client has a cPanel hosting service with you, the issued page offers **Install on server**: the module installs the certificate on the cPanel account that hosts the domain.
- **AutoInstall**: when the client chose Autoinstall, the certificate is installed automatically once issued, and later reissues and renewals are installed too.

## 7. Reissue

A certificate can be reissued at no cost as often as needed within its order (new key, changed SANs, lost private key).

- **Client**: **Reissue SSL** on the issued page. They paste a new CSR (or generate one), adjust the additional domains (the current SANs are pre-filled; removing one leaves it out), choose validation methods and submit. AutoInstall services can keep the automatic installation: the CSR is then generated from the key of the installed certificate.
- **Admin**: paste a new CSR in the **Reissue** field of the [admin service tab](Admin-Service-Tab) and save.

The reissued certificate needs validation again, then it is delivered as in step 5.

The client also gets a "Reissue" reminder 30 days before the certificate ends (not for AutoInstall services, which reissue automatically). Certificates today are shorter than the order: a 3-year order is covered by several certificates, each reissued within the order.

### More domains

**Buy Extra SANs** lets the client add additional domains during the order. They cost the full price of the billing period by default (GoGetSSL charges you in full), or a prorated price: see **Additional SAN Pricing** in [Settings > SSL Certificates](Settings#recurring-and-one-time-orders). After payment the client reissues the certificate with the new domains.

## 8. Renewal

Renewal is about the **order** ending (the 1 to 3 years paid for), not the certificate's expiry.

1. **Reminders**: the client gets "Service Expiration" on the days set in **Send Expiration Notifications**.
2. **Renewal invoice**: with **Create Automatic Renewal Invoice** on, the module creates it the set number of days before the order ends (default 30) with the set payment term (default 14). WHMCS's own invoice generation is held back for these services, so the client never gets two invoices. With it off, WHMCS invoices by its own rules.
3. **Payment**: when the invoice is paid, the module renews:
   - **Renew With The Same Order Details** on (default): the renewal is ordered at GoGetSSL at once with the previous CSR, domains and contacts, and the client gets "Certificate Autorenewed". If GoGetSSL refuses the previous details, the client is asked for new ones.
   - Off: the client gets "Renewal Details Required" and configures the renewal like a new order.
4. **Remaining time**: the renewal is ordered as a renewal of the previous order, so the remaining days of the old certificate are carried over (Sectigo: up to 30 days, see **Additional Days For Renewal Order**). The client page says it is a renewal and until when the current certificate stays valid. A renewal paid long before the end, outside GoGetSSL's renewal window, is ordered as a new certificate with the same details.
5. **Which service**: **Renew Order Via Existing Order** on keeps the renewal on the same WHMCS service; off creates a new service and closes the old one when its order ends.

A renewal invoice that comes to 0.00 is paid at once and the service renews as for a paid invoice.

**Unpaid renewals**: the module does not terminate unpaid certificates. WHMCS does, with its own **Terminate after X days** rule, and the termination cancels the order at GoGetSSL when **Cancel Vendor Order On Terminate** is on. See [Settings > Finance > Billing](Settings#billing).

## 9. Cancellation, expiry and revocation

### Cancellation

- **Client**: **Cancel Certificate** on the service page. The dialog warns that an issued certificate stops working and cannot be used again.
- **Admin**: **Cancel Order** on the service in WHMCS (see [Admin Service Tab](Admin-Service-Tab)).
- **Termination**: terminating the service cancels the order at GoGetSSL when **Cancel Vendor Order On Terminate** is on.

The module sends the cancellation request to GoGetSSL. When GoGetSSL accepts the request without an error, the cancellation is done: the service is set to Cancelled, the stored private keys are removed, and no more renewal invoices or client actions are possible. Whether and how much money GoGetSSL returns to your account is between you and GoGetSSL; the module does not track it.

### Expiry and revocation (automatic)

The order status sync also notices:

| Event | What the module does |
|-------|---------------------|
| Certificate expired and not renewed | The service is terminated; the client gets "Certificate Expired". |
| Certificate revoked by the certificate authority | The service is cancelled (no more invoices, reissue or renewal); the client gets "Certificate Revoked". |

Both are written to the WHMCS Activity Log.

## What runs automatically

| Job | What it does in the lifecycle |
|-----|-------------------------------|
| Order status sync (every 5 minutes) | Issued, reissued, renewed, expired, cancelled and revoked orders; stores certificates and sends them. |
| Renewals, reminders and expiry (daily) | Expiry and reissue reminders, renewal invoices, subscription invoices, cancelling unpaid subscriptions before they renew. |
| AutoInstall queue (every 5 minutes) | Validation, installation, renewal and automatic reissue of AutoInstall certificates. |
| Prices and catalogue update (daily) | Prices of products with Auto on, product settings, below-cost checks. |

See [CRON Jobs](CRON-Jobs).
