# GoGetSSL Module for WHMCS

The GoGetSSL Module connects your WHMCS installation to your GoGetSSL reseller account. It imports GoGetSSL products into WHMCS, keeps their prices in line with your reseller cost, orders the certificate when a client pays, guides the client through configuration and domain validation, delivers the issued certificate, and handles reissues, renewals and cancellations on its own. This wiki is written for WHMCS administrators who resell GoGetSSL certificates, and it also shows what your clients see in the client area.

**Latest version:** 2.0.4 (27 November 2026) - [download the ZIP](https://ggssl.com/cdn/releases/ggsmodule/GoGetSSL_Module_2.0.4.zip) or see the [releases on GitHub](https://github.com/gogetssl/whmcs-module/releases).

**Requires:** PHP 8.1 or newer, WHMCS 8.6 or newer. See [Requirements](Requirements).

![GoGetSSL Module dashboard](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/dashboard.png)
*The module dashboard: certificate pipeline, sales and margin, and the health of the scheduled tasks.*

## What the module does

| Area | What you get |
|------|--------------|
| Products | Import GoGetSSL products into WHMCS in bulk, with terms, SAN options and prices. A nightly catalogue sync reports new, changed and discontinued products. |
| Pricing | Automatic prices from your reseller cost plus a margin, minimum profit, price rounding, below-cost protection, per-client markups and CSV import/export. |
| Ordering | The certificate is bought from GoGetSSL as soon as WHMCS creates the service. The client then configures it: CSR (own or generated), domains, validation method, contacts. |
| Validation | E-mail, DNS (TXT or CNAME), HTTP file and HTTPS file validation, change of method at any time, recheck and resend from the client area and the admin area, CAA record warnings. |
| Delivery | Download in seven formats (ZIP, CRT, CA bundle, full chain, Nginx, Apache, IIS/Tomcat), e-mail with attachments, optional automatic installation on cPanel. |
| Lifecycle | Reissue, renewal invoices, automatic renewal with the same order details, expiry reminders, cancellation, and handling of revoked and expired certificates. |
| Automated SSL | ACME subscriptions (EAB keys for Certbot and other ACME clients) and Plan + Automate subscriptions, with domain slots and auto-renewal. |
| Other products | S/MIME, code signing on a hardware token or your own HSM, LEI codes, Public IP SSL, and CodeGuard through a connected TheSSLStore account. |
| Administration | Dashboard, statistics, reports, certificate log, technical log, e-mail template editor, order import, one-click module update. |
| Migration | Moves products, orders and settings from the legacy GoGetSSL module (SSLCENTERWHMCS) with backups and rollback. |

## Quick links

**Getting started**
- [Requirements](Requirements)
- [Installation](Installation)
- [Setup Wizard](Setup-Wizard)
- [Migration from the Legacy Module](Migration-from-the-Legacy-Module)

**Daily work**
- [Dashboard](Dashboard)
- [Products](Products) and [Pricing](Pricing)
- [Certificate Lifecycle](Certificate-Lifecycle)
- [Domain Validation](Domain-Validation)
- [Admin Service Tab](Admin-Service-Tab)
- [Client Area](Client-Area)

**Configuration**
- [Settings](Settings)
- [Email Templates](Email-Templates)
- [CRON Jobs](CRON-Jobs)

**Help**
- [Troubleshooting](Troubleshooting)
- [Certificate Log and Logs](Certificate-Log-and-Logs)
- [Updating the Module](Updating-the-Module)

## Names used in this wiki

- **GoGetSSL Module** - the name of the module in WHMCS.
- **GGSModule** - the folder name of the module in WHMCS: `modules/addons/GGSModule` (the addon: admin pages, settings, scheduled jobs) and `modules/servers/GGSModule` (the provisioning module that your WHMCS products use).
- **Service** - a WHMCS service (`tblhosting`) of a product that uses the GoGetSSL Module.
- **Order** - the certificate order at GoGetSSL that belongs to a service.

## Where to get help

- The **Help** panel on the module dashboard shows the GoGetSSL support contacts and your partner manager.
- **Send report** on the dashboard e-mails the module's activity log and your system details to GoGetSSL support.
- Read [Troubleshooting](Troubleshooting) first: it covers the questions administrators ask most often.
