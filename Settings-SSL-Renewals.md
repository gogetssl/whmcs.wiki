# Settings: SSL Certificate Renewals

These settings are in the lower half of **Settings > SSL Certificates** (sections **Renewals** and **Recurring and One-time Orders**). They cover certificates. ACME and Plan + Automate subscriptions have their own renewal settings on [Automated SSL](Settings-Automated-SSL).

## What this is for

Renewals are where you keep a client year after year, and where a forgotten invoice turns into an expired website. These settings decide:

- **when** the client is reminded and invoiced,
- **how** the renewal is placed once paid (on the same service, with the same details),
- **whether** the client can renew from the client area themselves.

For the whole renewal story, from the first reminder to the new certificate, read [Renewals](Renewals). This page is the field reference.

![Settings: SSL Certificates](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/settings-ssl.png)
*The Renewals and Recurring Orders sections are at the bottom of the SSL Certificates screen.*

## The timing, in one picture

Everything counts from the **end of the order**, the period the client paid for (1, 2 or 3 years). That is the service's next due date in WHMCS. The certificate inside a multi-year order is reissued along the way, and its own expiry date is never used for billing.

```
            invoice created              invoice due              order ends
   ─────────────●──────────────────────────●──────────────────────────●──────▶
                |<── Payment Term (14) ───>|                          |
                |<──────────── Days Before The Order Ends (30) ──────>|
```

- **Days Before The Order Ends** (lead): when the renewal invoice is created. At most **30**, because a certificate authority carries over no more than 30 unused days of the old certificate into the new one. A client who renews earlier than that would lose the difference.
- **Payment Term**: how many days the client has to pay. Keep it **shorter than or equal to the lead**, so the invoice falls due before the order ends.
- The box under these two fields says in words what they mean together, for example "Invoice created 30 days before the order ends and due 14 days later: 16 days before the end". It turns **amber** when the invoice falls due after the order ends. That costs you nothing, because the renewal is ordered only once it is paid. But a client who pays on the due date then renews after the certificate has expired, and their site runs without a valid certificate meanwhile.

## Recommended setup

| Setting | Recommended | Why |
|---------|-------------|-----|
| Create Automatic Renewal Invoice | **Yes** | One invoice per renewal, created by the module at the right time. |
| Days Before The Order Ends | 30 | The most time to pay without the client losing days. |
| Payment Term | 14 | Due 16 days before the end, which leaves room for late payers. |
| Send Expiration Notifications | `30,14,7,1` | **The default is empty: no reminders at all.** |
| Renew button before expiration | Yes | Clients who want to renew early can. |
| Renew button after expiration | Yes | A client whose certificate lapsed can come back without a ticket. |
| Renew Order Via Existing Order | Yes | History, due dates and the certificate stay on one service. |
| Renew With The Same Order Details | Yes | Paid renewals are placed at once, with no work for the client. |

> **Watch out:** on a new installation, **Create Automatic Renewal Invoice** and **Renew Order Via Existing Order** already work as **Yes**, but until this screen has been saved once they *show* **No**. If you save the screen without changing them, they become No: the module then creates no renewal invoices, and WHMCS invoices renewals by its own rules. Set both to **Yes** before you save.

> **Tip:** also set WHMCS's own rule for unpaid services (**System Settings > Automation Settings**, "Terminate after X days"). The module never terminates unpaid certificates itself. See [Cancellation, Expiry and Revocation](Cancellation-Expiry-Revocation).

## Field reference

### Renewals

| Setting | What it does | Default | Recommended |
|---------|-------------|---------|-------------|
| Visible "Renew" Button Before Expiration | Clients see a Renew button while the order is still running. | No | Yes |
| Visible "Renew" Button After Expiration | Clients see a Renew button after the order has ended. | No | Yes |
| Renew Order Via Existing Order | On: the renewal stays on the same WHMCS service, and the expiring certificate stays downloadable until it expires. Off: the renewal gets a new service, and the old one is closed when its order ends. | Yes (see the warning above) | Yes |
| Renew With The Same Order Details | On: a paid renewal is ordered at once with the previous CSR, domains and contacts, and the client gets "Certificate Autorenewed". Off: the client gets "Renewal Details Required" and submits them again. If GoGetSSL refuses the previous details, the client is asked for new ones instead of the renewal failing. | Yes | Yes |
| Additional Days For Renewal Order (Sectigo) | Days of the old Sectigo certificate added to the renewed one (0–30; Sectigo allows up to 30). Not set: the days actually left, up to 30. Can be overridden per service on the [admin service tab](Admin-Service-Tab). | Not set | Not set |

### Recurring and One-time Orders: All Orders

| Setting | What it does | Default | Recommended |
|---------|-------------|---------|-------------|
| Additional SAN Pricing | Price of SANs a client adds after the order. **Full price for the billing period** (what GoGetSSL charges you) or **Prorated to the next due date**. One-time orders always pay the full SAN price. | Full price | Full price: GoGetSSL charges you in full |

### Recurring Orders

| Setting | What it does | Default | Recommended |
|---------|-------------|---------|-------------|
| Create Automatic Renewal Invoice | On: the module creates the renewal invoices from the days set below, and WHMCS's own invoicing is held back for these services: one invoice per renewal. Off: WHMCS invoices renewals by its own Invoice Generation setting. | Yes (see the warning above) | Yes |
| Send Expiration Notifications | Days before the order ends on which the client gets a reminder, comma separated, 0–30 (for example `30,14,7,1`). Works with or without renewal invoices: with the invoice switch off, this is reminder-only mode. | Empty (no reminders) | `30,14,7,1` |
| Create Renewal Invoice: Days Before The Order Ends | The invoice is created this many days before the **order** ends (never the certificate's own expiry). Choices: 1, 3, 7, 10, 14, 21, 30. | 30 | 30 |
| Payment Term (Days) | The invoice falls due this many days after it is created. Choices: 0, 1, 3, 7, 10, 14, 21, 30. | 14 | 14, and never more than the lead |

### One-time Orders

| Setting | What it does | Default | Recommended |
|---------|-------------|---------|-------------|
| Create Automatic Renewal Invoice | Meant for products with the One Time billing cycle. | No | No |
| Days Before Expiry | When that invoice would be created (3, 7, 14, 21 or 30 days). | Not set | |
| Send Expiration Notifications | Reminder days, comma separated, 0–30. | Empty | |

> **Default:** in version 2.0.4 the module does not yet create renewal invoices or send expiry reminders for **One Time** services, whatever these three fields say. Use a recurring billing cycle (Annually, Biennially, Triennially) if you want the module to handle renewals.

## Common questions

**My client got two invoices for one renewal.**
That happens only when **Create Automatic Renewal Invoice** is off and something else also invoices. With it on, the module holds WHMCS's own invoicing back for its services.

**Why 30 days at most? I'd like to invoice 60 days ahead.**
A certificate authority carries over at most 30 unused days into the renewed certificate. A client who paid and renewed 60 days early would lose 30 days they paid for.

**The client paid but nothing happened.**
With **Renew With The Same Order Details** off, the client must first submit the renewal details in the client area. They got a "Renewal Details Required" e-mail. Otherwise see [Troubleshooting](Troubleshooting).

**Can a client renew a 3-year order and still get yearly certificates?**
Yes. Inside the paid order the certificate is reissued every year at no cost. Renewal is about the order, not the yearly certificate. See [How It Works](How-It-Works).

## Related pages

- [Renewals](Renewals): the full story.
- [Settings: Automated SSL](Settings-Automated-SSL): subscription renewals.
- [Email Templates](Email-Templates): the reminder and renewal e-mails.
- [Settings: SSL Certificates](Settings-SSL-Certificates)
