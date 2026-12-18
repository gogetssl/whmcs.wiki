# GoGetSSL Module for WHMCS

Sell SSL certificates from your own WHMCS, under your own brand, at your own prices.

The GoGetSSL Module connects WHMCS to your GoGetSSL reseller account. Your clients order and pay in WHMCS like for any other product. The module buys the certificate from GoGetSSL, guides your client through setup and domain validation, and delivers the certificate. After that it takes care of reissues, renewals and reminders, so you don't have to do them by hand.

**Latest version:** 2.13.0 (18 December 2026). [Download the ZIP](https://ggssl.com/cdn/releases/ggsmodule/GoGetSSL_Module_2.13.0.zip) or see the [releases on GitHub](https://github.com/gogetssl/whmcs/releases).
**Requires:** PHP 8.1+ and WHMCS 8.6+ ([Requirements](Requirements)).

![GoGetSSL Module dashboard](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/dashboard.png)
*The module dashboard: certificates in progress, sales and margin, and the health of the scheduled jobs.*

## Where do you want to start?

| You are... | Start here |
|----------|-----------|
| **New to the module** and want to sell your first certificate | 1. [How It Works](How-It-Works) (5-minute read)<br>2. [Quick Start](Quick-Start) (install, connect, price and test in about 15 minutes)<br>3. [Best Practices](Best-Practices) |
| **Moving from the old GoGetSSL module** (SSLCENTERWHMCS) | 1. [Migration from the Legacy Module](Migration-from-the-Legacy-Module)<br>2. [Best Practices](Best-Practices) |
| **Running it day to day** and looking for an answer | [Troubleshooting](Troubleshooting), [Settings](Settings), or the topic in the sidebar |
| **Not sure what a word means** (order, service, DCV, SAN, token) | [Glossary](Glossary) |

## What the module takes care of for you

- **Catalogue and prices.** It imports GoGetSSL products into WHMCS and keeps your prices above your reseller cost with an automatic margin, a minimum profit, rounding and below-cost alerts. See [Pricing](Pricing).
- **The whole certificate journey.** Purchase on payment, a guided setup form for your client, every validation method (e-mail, DNS, HTTP/HTTPS file), automatic delivery, reissues, renewals and expiry reminders. See [Certificate Lifecycle](Certificate-Lifecycle).
- **Less support work.** Clients check validation, download every certificate format and reissue on their own. On cPanel hosting, [AutoInstall SSL](AutoInstall-SSL) installs and reissues certificates by itself.
- **More than SSL.** [ACME and Plan + Automate](ACME-and-Plan-Automate) subscriptions, [S/MIME](S-MIME-Certificates), [code signing](Code-Signing), [LEI codes](LEI-Codes), [Public IP SSL](Public-IP-SSL-and-X9), [X9 PKI for TLS](X9-PKI), and [CodeGuard](CodeGuard) and [mark certificates (VMC / CMC)](Mark-Certificates) through a connected TheSSLStore account.
- **Visibility.** A [dashboard](Dashboard), [reports](Reports-and-Statistics), a certificate log per order, and e-mail alerts when something needs you.

## Need help?

- Check [Troubleshooting](Troubleshooting) first.
- The **Help** panel on the module dashboard shows the GoGetSSL support contacts and your partner manager.
- **Send report** on the dashboard e-mails the module's activity log and your system details to GoGetSSL support, so they can help you faster.
