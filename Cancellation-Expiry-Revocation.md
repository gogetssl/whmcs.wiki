# Cancellation, expiry and revocation

Every order ends at some point: the client cancels, you terminate an unpaid service, the certificate expires without renewal, or the certificate authority revokes it. This page explains what the module does in each case, so the WHMCS service and the GoGetSSL order always end together and you do not keep paying for orders nobody uses. It is stage 9 of the [certificate lifecycle](Certificate-Lifecycle).

## Recommended setup

- Keep **Cancel Vendor Order On Terminate** on in [Settings > General](Settings-General) (the default). Terminating a service in WHMCS then cancels the order at GoGetSSL too. Turn it off only if you cancel orders at GoGetSSL by hand.
- Set **Terminate after X days** in WHMCS (**System Settings > Automation Settings**). The module itself never terminates unpaid certificates.

## Cancellation

| Who | How |
|-----|-----|
| Client | **Cancel Certificate** on the service page. The dialog warns that an issued certificate stops working and cannot be used again. With **Clients Cancel Certificates At Once** off in [Settings > General](Settings-General), the button opens the WHMCS cancellation request instead, and the order is cancelled when the service is terminated. |
| Admin | **Cancel Order** in the module buttons of the service (see [Admin Service Tab](Admin-Service-Tab)). |
| WHMCS termination | Terminating the service (by hand or by WHMCS's **Terminate after X days**) cancels the order at GoGetSSL when **Cancel Vendor Order On Terminate** is on. |

The module sends the cancellation request to GoGetSSL. When GoGetSSL accepts the request without an error, the cancellation is done:

- the service is set to Cancelled;
- the stored private keys are removed (the key kept for **Install on server** and the AutoInstall copy);
- no more renewal invoices or client actions are possible: downloads, reissue and validation are turned off, and the client page says the certificate is no longer available.

> **Tip** - Whether and how much money GoGetSSL returns to your account is between you and GoGetSSL; the module does not track it.

Subscriptions (ACME, Plan + Automate) have their own rules, for example a subscription whose auto-renewal was stopped cannot be cancelled early. See [ACME and Plan + Automate](ACME-and-Plan-Automate#cancellation).

## Expiry and revocation (automatic)

The order status sync also notices when an order ends at GoGetSSL:

| Event | What the module does |
|-------|---------------------|
| Certificate expired and not renewed | The service is terminated; the client gets "Certificate Expired". |
| Certificate revoked by the certificate authority | The service is cancelled (no more invoices, reissue or renewal); the client gets "Certificate Revoked". |

Both are written to the WHMCS Activity Log.

## Common questions

**I terminated a service by mistake.** With Cancel Vendor Order On Terminate on, the GoGetSSL order was cancelled too and cannot be reopened. The client needs a new order.

**Can a client revoke a certificate from the client area?** The client can cancel the order (**Cancel Certificate**). Revocation for other reasons (for example a compromised key) is handled by GoGetSSL support.

**What happens to a cancelled certificate's history?** The service, its Certificate Log entries and the client's certificates-by-domain history stay in WHMCS.

## Related pages

- [Renewals](Renewals#unpaid-renewals)
- [Admin Service Tab](Admin-Service-Tab)
- [Settings > General](Settings-General)
