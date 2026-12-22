# ACME and Plan + Automate

Certificates are getting shorter, and more clients want them renewed and installed by a machine, not by hand. For them the module sells two kinds of yearly **subscriptions** ("Automated SSL"):

- **ACME subscription** - the client gets an ACME account with EAB keys and uses their own ACME client (for example Certbot) to get and renew certificates for the domains in the subscription.
- **Plan + Automate** - the client uses GoGetSSL's AutoInstall SSL agent, which installs and renews the certificate on their server, or switches to their own ACME client.

In both cases certificates are issued and renewed inside the subscription period; WHMCS bills the subscription once a year plus any domains the client adds.

## Which one to offer?

| Client | Offer |
|--------|-------|
| Runs their own servers and knows Certbot or another ACME client | **ACME** |
| Wants it done for them, any server type the agent supports | **Plan + Automate** |
| Hosts with you on cPanel | A certificate with [AutoInstall](AutoInstall-SSL) may be simpler |

## How subscriptions differ from certificate orders

| | Certificate order | Subscription |
|-|------------------|--------------|
| What the client buys | One certificate order for 1 to 3 years | A yearly subscription with a number of domain slots |
| Who requests certificates | The client through the module (CSR, validation) | The client's ACME client or the AutoInstall SSL agent |
| Renewal at GoGetSSL | Only after the client pays the renewal | GoGetSSL **renews and charges you on the renewal date by itself** |
| Renewal settings | [Settings > SSL Certificates (renewals)](Settings-SSL-Renewals) | [Settings > Automated SSL](Settings-Automated-SSL) |

> **Watch out** - Because GoGetSSL renews subscriptions by itself, the renewal invoice must be paid **before** the renewal date. The module cancels an unpaid subscription the day before it would renew (with **Terminate Unpaid Subscriptions** on, the default), so you are not charged for a year your client did not pay. The full renewal story is on [Renewals](Renewals#subscriptions-acme-and-plan--automate).

## Products and domain slots

Import ACME and Plan + Automate products on the [Products](Products) page like any other product. Their domains are sold as configurable options: single-domain slots and, where offered, wildcard slots. An ACME order needs at least one slot ("To order this product you must select at least 1 Additional Single domain SAN or Additional Wildcard SAN").

**Prices of added domains**: **"Buy More Domains" Price** in [Settings > Automated SSL](Settings-Automated-SSL) decides what a client pays for slots bought during the period: **Prorated to the next renewal** (the yearly price for the days left; the default) or **Full yearly price**.

## ACME subscriptions: what the client does

1. After payment the client gets "ACME Subscription Configuration" and opens the service. It shows **Awaiting Configuration** and **Configure Now**.
2. In **Subscription configuration** the client enters the domains to secure: **Single Domains** or **Wildcard Domains** (one type per submission), one per line, up to the slots paid for. The www version of any base domain is included at no extra cost.
3. **Submit Configuration** (or **Create subscription**) creates the subscription at GoGetSSL.
4. Once the ACME account is active, the page shows the **ACME account ID**, the **Server URL**, the **EAB MAC ID** and the **EAB MAC key**. Until then it says "The ACME account is being set up"; the keys usually appear within a few minutes.
5. The client configures their ACME client with the server URL and the EAB keys and requests certificates for the domains in the subscription.

The service page also shows the order status, the renewal date, whether auto-renewal is on, and the domain list with **Type**, **Status**, **Date added** and "Refundable until <date>" while a domain is still inside its 30-day window.

### Client actions on an ACME subscription

| Action | What it does |
|--------|-------------|
| Add domain | Adds a domain to a free slot. |
| Remove | Removes a domain. Removed within 30 days of being added, its slot is free again for another domain. After that, the slot stays used until the renewal. |
| Buy more domains / refund | Changes the number of slots. More slots create an invoice; the domains are added when it is paid. Slots can be given back only within 30 days of buying them (empty slots at any time). |
| Check certificate details | Reads the subscription from GoGetSSL again. |
| Stop auto-renewal | The subscription runs to its end date and is not renewed. After this it cannot be cancelled early: the page shows the end date instead of the Cancel button. |
| Cancel subscription | Cancels the subscription now. This cannot be undone. With **Clients Cancel Certificates At Once** off in [Settings > General](Settings-General), it opens the WHMCS cancellation request instead. |

## Plan + Automate: what the client does

1. After payment the client opens the service ("AutoInstall SSL Configuration").
2. They enter the **Domain to secure** (for example `example.com` or `*.example.com`) and click **Create AIS subscription**.
3. The page shows the order status, the AutoInstall status, the next renewal date, and **Get started / Login** and **Manage AutoInstall SSL** links to the AutoInstall SSL dashboard, where they install the agent on their server.

### Switching the installation method

A placed Plan + Automate subscription can switch between:

- **AutoInstall SSL** - the agent installs and renews the certificate on the client's server;
- **ACME** - the client's own ACME client (for example Certbot) gets the certificate.

The client clicks **Switch to ACME** or **Switch to AutoInstall SSL**. GoGetSSL switches within a few minutes; until the new ACME account is registered, the page says it is being set up. Each switch to ACME brings a new ACME account with new EAB keys. Certificates already installed stay valid. The method cannot be chosen on the order form; the subscription starts with AutoInstall SSL.

Plan + Automate also offers **Stop Auto-Renewal** and **Cancel Subscription**, with the same rules as ACME.

## Cancellation

When a subscription is cancelled (by the client, by you with **Cancel Order**, or by a termination with **Cancel Vendor Order On Terminate** on), the module sends the cancellation to GoGetSSL. A subscription whose auto-renewal was stopped cannot be cancelled early; it ends on its end date and the module closes the service then. When a subscription is cancelled shortly after it was ordered, the client page may show credit returned to the client's WHMCS account.

## E-mails

| E-mail | When |
|--------|------|
| ACME Subscription Configuration | An ACME subscription was ordered and must be configured. |
| ACME Subscription Expiration | The renewal invoice was created. |
| ACME Subscription Renewal | The renewal invoice was paid. |

See [Email Templates](Email-Templates).

## Common questions

**Where does the client find the EAB keys again?** On the service page of the subscription, with the server URL and the ACME account ID.

**Can the client add domains later?** Yes, into free slots, or by buying more slots (prorated by default).

**What if my GoGetSSL balance is too low on the renewal date?** The renewal waits at GoGetSSL; the client page says it is being processed and no new certificates are issued until it is paid. Keep a balance buffer and the low balance warning on ([Settings > Finance](Settings-Finance)).

## Related pages

- [Renewals](Renewals)
- [Settings > Automated SSL](Settings-Automated-SSL)
- [AutoInstall SSL](AutoInstall-SSL)
