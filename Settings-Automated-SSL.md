# Settings: Automated SSL

## What this is for

This screen covers the two kinds of product that run largely without you:

- **AutoInstall on cPanel.** The module orders, validates and installs the certificate on your client's cPanel account by itself, and reissues it before it expires.
- **ACME and Plan + Automate subscriptions.** GoGetSSL renews a subscription and **charges your account on its renewal date by itself**, whether your client has paid you or not. These settings make sure the client pays first, and that unpaid subscriptions are stopped in time.

![Settings: Automated SSL](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/settings-automated.png)
*AutoInstall on cPanel and the renewal of ACME and Plan + Automate subscriptions.*

## When to change it

- You sell AutoInstall and your cPanel servers use self-signed WHM certificates. Better: fix the server certificate (see below).
- You want AutoInstall certificates reissued earlier or later.
- You sell subscriptions and want a different invoice timing, or you accept bank transfers that take days to clear.

## Recommended setup

| Setting | Recommended | Why |
|---------|-------------|-----|
| Allow cPanel servers with a self-signed certificate | No | Keeps your WHM credentials safe. Give the WHM server a valid certificate instead. |
| Auto Reissue Days Before Expiration | 7–10 | Enough time to validate and install before expiry. |
| Subscription: Create Automatic Renewal Invoice | Yes | The client is invoiced before GoGetSSL renews. |
| Subscription: Payment Term | Ends at least 2 days before the renewal | Unpaid renewals can then still be cancelled before GoGetSSL charges you. |
| Terminate Unpaid Subscriptions | **Yes** | Otherwise you pay for the next year of a client who didn't pay. |
| Renewal Paid But Still Pending | Treat as unpaid | Unless you trust your bank transfer clients. |
| Send Expiration Notifications | e.g. `30,14,7` | No reminders are sent while it's empty. |

> **Watch out:** the box under the subscription invoice fields turns **amber** when the invoice falls due the day before the renewal, and **red** when it falls due on or after the day GoGetSSL renews the subscription. Red means GoGetSSL may charge you before your client pays. Shorten the payment term until the box is clear. With a 30-day lead, any term up to 28 days is safe.

## Field reference

### AutoInstall (cPanel)

| Setting | What it does | Default | Recommended |
|---------|-------------|---------|-------------|
| Wildcard DNS Validation Timeout (minutes) | If DNS validation of a wildcard certificate is not completed within this many minutes, the module switches the order to e-mail validation and notifies the client. | 65 | 65 |
| Allow cPanel servers with a self-signed certificate | AutoInstall connects to the WHM API of your cPanel servers with the server credentials saved in WHMCS. Off (safer): only servers whose WHM certificate is valid for their name. A server with a self-signed or expired certificate, or added to WHMCS by IP address, then fails with a certificate error. On: such servers are reached too, but the credentials are no longer protected against a fake server. This is about your WHM servers, not your clients' websites. | No | No |
| Auto Reissue Days Before Expiration | AutoInstall certificates are reissued automatically this many days before they expire, as long as the order continues. Choices: 1, 3, 7, 10, 21, 30. | 7 | 7–10 |
| AutoInstall Report E-mail | A daily e-mail to the administrators: certificates installed (new orders, renewals, automatic reissues), the ones that failed and must be installed by hand, and the ones still waiting for validation after 3 days. No e-mail on days with nothing new. | On | On |

> **Default:** automatic reissue can't be switched off from this screen: the list starts at 1 day. A value of 0 saved by an earlier version (or copied by the migration) still shows and still turns automatic reissue off.

See [AutoInstall SSL](AutoInstall-SSL).

### Renewals (Subscription Billing)

For ACME and Plan + Automate subscriptions.

| Setting | What it does | Default | Recommended |
|---------|-------------|---------|-------------|
| Create Automatic Renewal Invoice | The module creates the renewal invoice of each subscription. | Yes | Yes |
| Create Renewal Invoice: Days Before The Subscription Renews | Choices: 1, 3, 7, 10, 14, 21, 30. | 30 | 30 |
| Payment Term (Days) | The invoice falls due this many days after it is created. An unpaid renewal is cancelled at GoGetSSL the day before it would renew, so the client keeps the year already paid and you are not charged for the next one. Choices: 0, 1, 3, 7, 10, 14, 21, 30. | 14 | 14 |
| Send Expiration Notifications | Reminder e-mails before the renewal, as days, comma separated. | Empty (no reminders) | `30,14,7` |
| Terminate Unpaid Subscriptions | When the renewal invoice is still unpaid after its due date, the subscription is cancelled at GoGetSSL before it renews and the service is terminated. | Yes | Yes |
| Renewal Paid But Still Pending | A renewal the client paid whose payment hasn't cleared yet ("Payment Pending"). **Treat as unpaid**: cancelled the day before GoGetSSL renews it. **Wait 3/7/14/30 days**: not cancelled for that long, and a warning reminds you that GoGetSSL may charge you before the payment clears. The module never cancels a "Payment Pending" invoice. | Treat as unpaid | Treat as unpaid |
| "Buy More Domains" Price | Price of domains (slots) a client buys during the subscription period: **Prorated to the next renewal**, or **Full yearly price**. The renewal always charges the full yearly price for all domains. | Prorated | Prorated |

## Common questions

**AutoInstall fails with a certificate error on one cPanel server.**
That server's WHM certificate is self-signed, expired, or the server was added to WHMCS by IP address. Give WHM a valid certificate for its hostname and use that hostname in WHMCS. Only as a last resort, allow self-signed servers.

**A client paid their subscription renewal by bank transfer and it was cancelled.**
The payment was still "Payment Pending" the day before the renewal. Choose a waiting period in **Renewal Paid But Still Pending** if this happens often, knowing that GoGetSSL may charge you before the money arrives.

**Why are subscription renewals stricter than certificate renewals?**
A certificate renewal is ordered only after the client pays, so late payment costs you nothing. A subscription is renewed by GoGetSSL on its own date, and your account is charged then.

## Related pages

- [AutoInstall SSL](AutoInstall-SSL)
- [ACME and Plan + Automate](ACME-and-Plan-Automate)
- [Renewals](Renewals)
- [Settings](Settings)
