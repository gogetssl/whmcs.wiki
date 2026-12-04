# Renewals

Renewals are where your recurring income comes from, and also where most surprises happen if the settings do not match the way you bill. This page tells the whole renewal story in one place: for SSL certificate orders, and for subscriptions (ACME and Plan + Automate), which work differently. The individual settings are described on [Settings > SSL Certificates (renewals)](Settings-SSL-Renewals) and [Settings > Automated SSL](Settings-Automated-SSL).

## The one rule to remember

A renewal is about the **order** ending (the 1 to 3 years the client paid for), **not** the expiry date of the certificate.

### Multi-year orders: reissue, not renewal

Certificates today are valid for a shorter time than many orders. A 3-year order is therefore covered by several certificates in a row. Inside the order, each next certificate is a free **reissue** (see [Issue, Install and Reissue](Issue-Install-Reissue#reissue)); the client pays again only when the 3 years end. So a 3-year order with 1-year certificates gets one renewal invoice, at the end of year 3.

## Recommended setup

| Setting | Recommended | Why |
|---------|-------------|-----|
| Create Automatic Renewal Invoice | **On** (the default) | One invoice per renewal, created by the module at the right time; WHMCS's own invoicing is held back for these services. |
| Days before the order end | **30** (the default and the maximum) | The certificate authority carries over at most 30 days of the old certificate. |
| Payment term | **14 days** (the default), never longer than the lead time | The renewal should be paid before the order ends. The settings box turns amber when it is not. |
| Send Expiration Notifications | e.g. **14,7,1** | **The default is empty: no reminders at all.** WHMCS sends its own invoice reminders too, so a few days are enough. |
| Renew With The Same Order Details | **On** (the default) | Zero-touch renewals: nothing for the client to do after paying. |
| Renew Order Via Existing Order | **On** (the default) | Keeps history and due dates in one service. |
| Visible Renew Button (before / after expiry) | Consider **on** | **Off by default.** "Before" lets early renewers pay; "after" lets lapsed clients come back. |
| WHMCS **Terminate after X days** | **Set it** | The module never terminates unpaid certificates itself. |

## SSL certificates: step by step

1. **Reminders** - the client gets "Service Expiration" on the days set in **Send Expiration Notifications** (not for one-time billing cycles).
2. **Renewal invoice** - with **Create Automatic Renewal Invoice** on, the module creates it the set number of days before the order ends (default 30) with the set payment term (default 14). WHMCS's own invoice generation is held back for these services, so the client never gets two invoices. With it off, WHMCS invoices by its own rules. The e-mail "Renewal Invoice Created" is disabled by default, so the client gets WHMCS's normal invoice e-mail (see [Email Templates](Email-Templates)).
3. **Payment** - when the invoice is paid, the module renews:
   - **Renew With The Same Order Details** on (default): the renewal is ordered at GoGetSSL at once with the previous CSR, domains and contacts, and the client gets "Certificate Autorenewed". If GoGetSSL refuses the previous details, the client is asked for new ones.
   - Off: the client gets "Renewal Details Required" and configures the renewal like a new order. The service page shows the setup form again with the notice "This is the renewal of your certificate. Your current certificate stays valid and can be downloaded until <date>."
4. **Remaining time** - the renewal is ordered as a renewal of the previous order, so the remaining days of the old certificate are carried over (Sectigo: up to 30 days, see **Additional Days For Renewal Order**, or per service **Renewal Additional Days** on the [admin service tab](Admin-Service-Tab)). The client page says it is a renewal and until when the current certificate stays valid. A renewal paid long before the end, outside GoGetSSL's renewal window, is ordered as a new certificate with the same details.
5. **Which service** - **Renew Order Via Existing Order** on keeps the renewal on the same WHMCS service; off creates a new service and closes the old one when its order ends.

A renewal invoice that comes to 0.00 is paid at once and the service renews as for a paid invoice.

**Renew SSL button.** When you allow it (before and/or after expiry), the client can create the renewal invoice early from the issued page ("The invoice for renewal has been generated successfully"). One-time services cannot be renewed this way.

**AutoInstall certificates** are validated and installed again after a paid renewal; the client gets "Renewal Started" and "Renewal Complete". **S/MIME** and **LEI** renewals are described on their own pages ([S/MIME](S-MIME-Certificates), [LEI](LEI-Codes)). Code signing renewals reuse the token, with no shipping fee ([Code Signing](Code-Signing)).

### Price of a renewal

What existing services pay when your prices change is set in **Renewal prices of existing services** in [Settings > Finance](Settings-Finance). See [Pricing Strategy](Pricing-Strategy).

### When the product is discontinued

If GoGetSSL no longer sells the product of a service, the client gets "Product Discontinued" with the renewal invoice. See [Catalogue Sync](Catalogue-Sync).

To keep such services renewing, choose a **Replacement product** for the discontinued product ([Products](Products#product-actions)). Renewals are then ordered as the replacement, the client keeps the WHMCS product and price, and no "Product Discontinued" e-mail is sent.

### Unpaid renewals

The module does not terminate unpaid certificates. WHMCS does, with its own **Terminate after X days** rule (**System Settings > Automation Settings**), and the termination cancels the order at GoGetSSL when **Cancel Vendor Order On Terminate** is on (see [Cancellation, Expiry and Revocation](Cancellation-Expiry-Revocation)). A certificate that expires without renewal is terminated by the order status sync ("Certificate Expired").

## Subscriptions (ACME and Plan + Automate)

Subscriptions are the opposite case: **GoGetSSL renews them on the renewal date by itself and charges your account.** So the client must pay you **before** that date.

1. With **Create Automatic Renewal Invoice** on (on by default) in [Settings > Automated SSL](Settings-Automated-SSL), the module creates the renewal invoice the set number of days before GoGetSSL renews (at most 30, default 30), due after the payment term (default 14). The payment term must end at least 2 days before the renewal; the settings box turns red otherwise.
2. The client pays and gets "ACME Subscription Renewal"; GoGetSSL renews on the renewal date.
3. If the invoice is still unpaid after its due date and **Terminate Unpaid Subscriptions** is on (on by default), the subscription is cancelled at GoGetSSL **the day before it renews** and the service is terminated, so you are not charged for a year your client did not pay.
4. **Renewal Paid But Still Pending** decides what happens to a payment that has not cleared yet ("Payment Pending"): treat it as unpaid (default) or wait 3 to 30 days. Waiting means GoGetSSL may charge you before the payment clears.

The renewal charges the full yearly price for all domains in use. Unused slots are not carried into the new period.

If GoGetSSL could not charge your account for a renewal (balance or card), the client page says "The subscription renewal is being processed" and the administrators get an activity log entry. No new certificates are issued until it is paid at GoGetSSL. Certificates issued before stay valid.

> **Watch out** - Keep **Terminate Unpaid Subscriptions** on. With it off, an unpaid subscription is still renewed and charged to you.

## Common questions

**No renewal invoice was created - why?** See [Troubleshooting: Pricing and Renewals](Troubleshooting-Pricing-and-Renewals#renewals).

**Can the client renew early?** Yes, with the Renew button "before expiry" enabled. The remaining days are carried over as described above (Sectigo up to 30).

**Does the client need to do anything after paying?** Not with **Renew With The Same Order Details** on. Otherwise they submit the details again.

## Related pages

- [Settings > SSL Certificates (renewals)](Settings-SSL-Renewals)
- [Settings > Automated SSL](Settings-Automated-SSL)
- [ACME and Plan + Automate](ACME-and-Plan-Automate)
- [Cancellation, Expiry and Revocation](Cancellation-Expiry-Revocation)
