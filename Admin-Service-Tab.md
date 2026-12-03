# Admin service tab

When a client writes "my certificate is not working", this is where you look. Open a service of a GoGetSSL Module product in WHMCS (**Clients > the client > Products/Services**): the module adds its own fields to the service page and its own buttons to the **Module Commands**. From here you see the GoGetSSL order, follow its validation, change validation methods, reissue with a new CSR, resend e-mails, download the certificate and cancel the order, without logging in to your GoGetSSL account.

![Admin service tab](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/admin-service-tab.png)
*An issued PositiveSSL: GoGetSSL order numbers, vendor status, validity of the certificate and the subscription, downloads and the reissue box.*

## How to find out why an order is stuck

Start here, in this order:

1. Click **Sync Certificate** and read the **Vendor Status** and the validation table.
2. Look at the **CAA Record** notice, if shown.
3. Open the Certificate Log entries in the tab, or search the service on the [Logs](Certificate-Log-and-Logs) page.
4. For a deeper look, enable **Debug one order** for this service in [Settings > Logs](Settings-Logs) (see [How to debug one order](Certificate-Log-and-Logs#how-to-debug-one-order)).

More symptoms and fixes: [Troubleshooting: Orders and Validation](Troubleshooting-Orders-and-Validation).

## Module buttons

The buttons depend on the state of the order.

| Button | When shown | What it does |
|--------|-----------|-------------|
| Create (WHMCS) | Before the service is created | Buys the certificate from GoGetSSL and sets the service to Awaiting Configuration. Use it again when the first attempt failed, for example for a low balance. |
| Sync Certificate | Always (SSL) | Reads the order from GoGetSSL now and updates the service, instead of waiting for the next order status sync. |
| Recheck Validation | Order processing or pending | Asks the certificate authority to check the domain validation again. |
| Resend Approver Email | Order processing, with e-mail validation | Sends the approval e-mail again. |
| Resend Certificate | Certificate issued | Sends the "Send Certificate" e-mail with the files to the client again. |
| Cancel Order | Order not yet cancelled, expired, rejected or revoked | Sends a cancellation request to GoGetSSL. When it is accepted without an error, the service is set to Cancelled, renewal invoices and client actions stop, and stored private keys are removed. See [Cancellation, Expiry and Revocation](Cancellation-Expiry-Revocation). |
| Refresh <product> Status | S/MIME, code signing, LEI and similar products, once ordered | Reads the order from GoGetSSL now. |

Suspend, Unsuspend and Terminate are the normal WHMCS commands. **Terminate** also cancels the order at GoGetSSL when **Cancel Vendor Order On Terminate** is on in [Settings > General](Settings-General).

> **Watch out** - Terminate and Cancel Order cannot be undone at GoGetSSL.

## Fields

| Field | What it shows or does |
|-------|----------------------|
| Configuration Status | The WHMCS SSL order status: **Awaiting Configuration** until the client submits the details, then **Configuration Submitted**. For SSL certificates it stays **Configuration Submitted** after the certificate is issued, which is normal: look at **Vendor Status** (ACTIVE = issued) and **Validity** to see whether the certificate is out. |
| GoGetSSL Order / Item ID | The GoGetSSL order number and item ID, when it was ordered and last refreshed. Use these numbers when you contact GoGetSSL support. |
| Vendor Status | The status at GoGetSSL and the certificate authority ("CA: ..."). A notice explains unusual states, for example "still unpaid at GoGetSSL" (check your balance) or "could not be processed" (contact GoGetSSL support). |
| Certificate Token | For a certificate bought but not configured yet: the token the client can use in GoGetSSL's plugins. "Not read yet" means the module retries within an hour. |
| CAA Record | Shown when a CAA DNS record does not allow the certificate authority: the current record and the record to add. The client sees the same notice. |
| Validity | Certificate valid from - to. |
| CSR | The CSR of the order. |
| Email Addresses / Contact | Contacts of the order. |
| Domain Validation | The validation table, see below. |
| Downloads | **Certificate (ZIP, all formats)**, **View CRT / CA bundle**, and the **Validation file** for file validation. |
| Renewal Additional Days | For Sectigo: 0 to 30 days carried over to the renewal order. Empty = the global setting, or the days left on the certificate. See [Renewals](Renewals). |
| Reissue | A box for a new CSR. Paste it and click **Save Changes** to reissue the certificate with the current domains and validation methods. |
| SSL Install Type | Manual or AutoInstall (cPanel). |
| Install Target | The domain on the client's cPanel account the certificate is installed on (AutoInstall), or the default domain for **Install on server** in the client area. Changing it for an AutoInstall service queues the installation again. |
| AutoInstall Status | Where the certificate was installed and when, or the last error. |
| Certificate Log | The latest events of this certificate from the [Certificate Log](Certificate-Log-and-Logs). |
| Migrated | "Yes, from the legacy module" for migrated services. |

## The validation table

For each domain: **Domain**, **Method** and **Status** (Validated / Pending).

- For e-mail validation the method shows the approver address: `EMAIL (admin@example.com)`.
- To change a method: choose **change to ...** in the row; for e-mail, type the approver address in the field next to it. Click **Save Changes**.
- The validation file of HTTP/HTTPS validation can be downloaded in **Downloads**.

See [Domain Validation](Domain-Validation).

## How to reissue for a client

1. Ask the client for a new CSR, or create one with their key.
2. Paste it in **Reissue**.
3. Click **Save Changes**.
4. Follow the validation in the table; the new certificate is sent when issued.

To change domains, let the client reissue from the client area, where the SAN fields are available.

## Other product types

S/MIME, code signing, LEI, ACME, Plan + Automate, CodeGuard and mark certificate services show fields of their own on the same tab: the e-mail addresses and their confirmation (S/MIME), the organization and delivery (code signing, including the token initialization code), the LEI number with a link to the GLEIF record, the subscription period and domains, the licence, or the enrolment link, domains, mark, organization and contacts of a mark certificate. See [Other Products](Other-Products) and [ACME and Plan + Automate](ACME-and-Plan-Automate).

A migrated certificate kept as a record shows "Record only": it is never invoiced for a renewal, and module actions are not available.

## Related pages

- [Client Area](Client-Area) - what the client sees for the same service
- [Certificate Log and Logs](Certificate-Log-and-Logs)
- [Domain Validation](Domain-Validation)
