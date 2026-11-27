# Issue, install and reissue

Once the domains are validated, the certificate authority issues the certificate and the module delivers it by itself. This page covers what happens then: delivery, installation, reissues during the order, and adding domains. These are stages 5 to 7 of the [certificate lifecycle](Certificate-Lifecycle).

## Recommended setup

- Keep all **certificate delivery formats** on in [Settings > SSL Certificates](Settings-SSL-Certificates). The ZIP with all formats is the safe default and saves "which file do I need?" tickets.
- Add your support URL or install guide to the **Issued SSL message** in the same settings, so clients know what to do next.
- Offer [AutoInstall](AutoInstall-SSL) to clients who host with you on cPanel: no CSR, no file uploads, and reissues are installed automatically.

## Issue and delivery (automatic)

The **Order status sync** job (every 5 minutes by default) asks GoGetSSL which orders changed. When a certificate is issued, the module:

1. stores the certificate and the CA bundle;
2. sets the service's dates;
3. e-mails the client "Send Certificate" with the files attached;
4. shows the issued page in the client area with the download buttons and the Issued SSL message.

Nothing arrives? Click **Sync Certificate** on the [admin service tab](Admin-Service-Tab); if that works but it does not happen on its own, the cron is not running (see [Troubleshooting: Setup and Cron](Troubleshooting-Setup-and-Cron)).

## Installation

There are three ways to get the certificate onto a server:

| Way | For whom | How |
|-----|----------|-----|
| **Manual** | Any server | The client downloads the certificate in the format their server needs (ZIP with all formats, certificate only, CA bundle, full chain, Nginx, Apache, IIS/Tomcat) and installs it with their private key. The formats offered are set in [Settings > SSL Certificates](Settings-SSL-Certificates). |
| **Install on server** | Clients with a cPanel hosting service with you | On the issued page the client clicks **Install on server**, chooses the domain and confirms. The module checks that the private key belongs to the certificate and installs it on the cPanel account that hosts the domain. Later reissues and renewals are then installed automatically too. |
| **AutoInstall** | Clients who chose Autoinstall during setup | Installed automatically once issued, and again after every reissue and renewal. See [AutoInstall SSL](AutoInstall-SSL). |

**Install on server** uses the private key the module kept (encrypted) when it generated the CSR or when the client pasted the key for an installation. If the client later reissues with their own new CSR, the module no longer has the matching key, so automatic installation is turned off. The reissue form offers to keep it: "generate the CSR from the key of the installed certificate".

## Reissue

A certificate can be reissued at no cost as often as needed within its order: a new key, changed SANs, a lost private key, or simply the next certificate of a multi-year order.

**Why reissues matter:** certificates today are valid for a shorter time than the order. A 3-year order is covered by several certificates, each one reissued within the order. Renewal (paying again) only happens at the end of the order. See [Renewals](Renewals#multi-year-orders-reissue-not-renewal).

- **Client**: **Reissue SSL** on the issued page. They paste a new CSR (or generate one), adjust the additional domains (the current SANs are pre-filled; removing one leaves it out), choose validation methods and submit. AutoInstall services can keep the automatic installation: the CSR is then generated from the key of the installed certificate.
- **Admin**: paste a new CSR in the **Reissue** field of the [admin service tab](Admin-Service-Tab#how-to-reissue-for-a-client) and save.

The reissued certificate needs validation again, then it is delivered as above.

**Reminder:** the client gets the "Reissue" e-mail 30 days before the current certificate ends, while the order continues. AutoInstall services do not get it: they are reissued automatically **Auto Reissue Days Before Expiration** days before expiry (see [AutoInstall SSL](AutoInstall-SSL#what-happens-next-automatic)).

> **Tip** - Remind clients of manual certificates to reissue in time. An order that is still running does not help a website whose current certificate has expired.

## More domains: Buy Extra SANs

**Buy Extra SANs** lets the client add additional domains during the order. It opens the WHMCS upgrade page for the SAN options. After payment the client reissues the certificate with the new domains.

> **Default** - Extra SANs cost the full price of the billing period, because GoGetSSL charges you in full. You can switch to a prorated price with **Additional SAN Pricing** in [Settings > SSL Certificates (renewals and SANs)](Settings-SSL-Renewals).

## Common questions

**The client lost the private key.** Reissue with a new CSR (and a new key). The old certificate stays valid until the new one is installed.

**Can the client re-send the certificate to themselves?** Yes: **Send certificate by email** on the issued page. You can do the same with **Resend Certificate** on the admin service tab.

**Does a reissue cost anything?** No, as long as the order runs. Only added SANs are paid.

## Related pages

- [Renewals](Renewals)
- [AutoInstall SSL](AutoInstall-SSL)
- [Client Area](Client-Area)
