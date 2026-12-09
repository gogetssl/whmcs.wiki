# Email templates

The e-mails the module sends are what your clients actually read: "configure your certificate", "here is your certificate", "your certificate expires soon". They carry your name, so it is worth reviewing them once before you start selling.

Each one is a normal WHMCS e-mail template named "GoGetSSL Module - <name>", so sending, the client's e-mail history and your WHMCS e-mail hooks work as usual. The **Emails** page of the module shows only these templates, grouped by when they are sent, and lets you edit them per language, preview them, send a test, and switch them on or off.

![Emails page](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/emails.png)
*The e-mail list grouped by stage, with status badges.*

## Which e-mails to review before go-live

You do not need to read all of them. These are the ones every SSL client gets:

| E-mail | Why review it |
|--------|---------------|
| **Configuration Required** | The first e-mail after payment. Make sure the link and wording fit your brand. |
| **Send Certificate** | Delivers the certificate. Add a link to your own install guide or support page. |
| **Service Expiration** | The renewal reminder (sent only when you set reminder days, see [Renewals](Renewals)). |
| **Certificate Autorenewed** / **Renewal Details Required** | What the client gets after paying a renewal. |
| **Reissue** | Reminds clients of multi-year orders to reissue. |

Then:

1. Check that `{$signature}` and your company name look right (they come from WHMCS General Settings).
2. Click **Send test to administrators** on one e-mail to see that WHMCS can send mail at all.
3. Add translations for the languages of your clients (see [Languages](#languages)).

> **Default** - "Renewal Invoice Created" is **disabled by default**: while it is disabled, WHMCS sends its own invoice e-mail. Enable it only if you want the module's text instead, so clients do not get two invoice e-mails.

## Permissions

Your administrator role needs the WHMCS permission **View Email Templates** to open the page, **Create/Edit Email Templates** to edit, preview and test, and **Manage Email Template Languages** to add or remove languages.

## Groups

| Group | Purpose |
|-------|---------|
| Order | Ordering and configuration: sent when the client must supply details. |
| Validation | Domain and organization checks by the certificate authority. |
| Issued certificate | Delivery after successful issuance. |
| Renewals and reminders | Expiry notices, renewal invoices and reissue reminders. |
| Problems | Failures that need the client's attention. |

Badges next to an e-mail: **edited** (the text differs from the module's original), **disabled** (WHMCS does not send it), **not sent** (this version never sends it), and the number of languages.

## How to edit an e-mail

1. Click the e-mail in the list.
2. Choose the language tab. **Default** is the text for every language that has no text of its own.
3. Edit the **Subject** and the **Text**. The text is HTML with Smarty merge fields. A rich-text editor is used when WHMCS's editor can be loaded; otherwise you edit the HTML source.
4. Click a merge field to insert it at the cursor.
5. Click **Preview** to see the e-mail rendered by WHMCS with the data of the newest SSL service (the other fields are samples).
6. Click **Save**.

Other options of an e-mail:

| Option | What it does |
|--------|-------------|
| From: Name / E-mail address | Empty: your company name and the WHMCS default address. |
| Copy to / Blind copy to | E-mail addresses separated by a comma. |
| Plain text | Send this e-mail in plain text only. |
| Disable | Do not send this e-mail. |
| Send test to administrators | Sends the text, filled with sample data, to the administrators who receive system e-mails. Clients receive nothing. |
| Reset to default | Replaces the Default text with the module's original text. Language versions stay as they are. |

## Languages

- The **Default** text goes to every client whose language has no text of its own.
- **Add language** opens an empty language version that starts with the Default text. Saving creates it, and clients with that language get it.
- **Remove the <language> version** deletes it; those clients get the Default text again.

## All e-mails

| E-mail | Group | Sent when |
|--------|-------|-----------|
| Configuration Required | Order | A certificate is ordered and the client has to configure it (CSR, domains, validation). Contains the configuration link. |
| S/MIME Configuration Required | Order | An S/MIME certificate is bought or renewed and the client has to enter the e-mail address to secure. |
| Code Signing Configuration Required | Order | A code signing certificate is bought or renewed and the client has to enter the organization, administrator and delivery. |
| ACME Subscription Configuration | Order | An ACME subscription is ordered and has to be configured. |
| LEI Configuration Required | Order | An LEI service is created, or its renewal needs the client: the client enters the legal entity and the signing person. |
| CodeGuard Licence Ready | Order | A CodeGuard licence is set up (only with a connected TheSSLStore account). |
| Mark Certificate Enrolment | Order | A mark certificate (VMC / CMC) is ordered: the link to the enrolment page (only with a connected TheSSLStore account). |
| DNS Validation Switched to Email | Validation | DNS validation did not complete and AutoInstall switched the order to e-mail validation. |
| S/MIME Mailbox Not Confirmed | Validation | 2 and 7 days after an S/MIME order while the client has not confirmed the e-mail from the certificate authority. |
| Validation Warning | Validation | The certificate authority could not verify the validation file after several checks. |
| Organization Validation Required | Validation | Once, when an OV or EV order (SSL, S/MIME, code signing) is placed or renewed: explains that the certificate authority verifies the organization and contacts the administrator. |
| Send Certificate | Issued certificate | The certificate is issued, and when the client or an administrator sends it again. The certificate and CA bundle are attached. |
| Certificate Installed | Issued certificate | AutoInstall installed the certificate on the client's cPanel account. |
| S/MIME Certificate Issued | Issued certificate | An S/MIME certificate is issued. |
| Code Signing Certificate Issued | Issued certificate | A code signing certificate is issued: how the client gets it (shipped token, existing token or HSM). |
| LEI Issued | Issued certificate | The LEI code is issued or renewed. |
| Service Expiration | Renewals and reminders | On the days set in **Send Expiration Notifications** before the service expires. |
| S/MIME Expiration / Code Signing Expiration | Renewals and reminders | Before an S/MIME or code signing certificate expires. |
| Reissue | Renewals and reminders | 30 days before the certificate ends, asking the client to reissue it (not for AutoInstall services, which reissue by themselves). |
| Renewal Started / Renewal Complete | Renewals and reminders | The automatic renewal of an AutoInstall certificate started / the renewed certificate was installed. |
| Certificate Autorenewed | Renewals and reminders | The renewal order was placed with the certificate authority (with the same order details). |
| Renewal Details Required | Renewals and reminders | A renewal is paid and the client has to submit the details again. |
| Renewal Invoice Created | Renewals and reminders | The module created a renewal invoice. **Disabled by default** (see above). |
| Product Discontinued | Renewals and reminders | Sent with the renewal invoice when GoGetSSL no longer sells the service's product (retired or removed), unless a replacement product is set for it. |
| ACME Subscription Expiration | Renewals and reminders | The renewal invoice of an ACME subscription was created. |
| ACME Subscription Renewal | Renewals and reminders | The renewal invoice of an ACME subscription was paid. |
| Auto Reissue Failed | Problems | The automatic reissue before expiry failed after all attempts. |
| Certificate Revoked | Problems | The order status sync finds the certificate revoked; the service is cancelled. |
| Certificate Expired | Problems | The sync finds the certificate expired and not renewed; the service is terminated. |

## Merge fields

Every e-mail has the standard fields WHMCS fills for a service e-mail, for example:

`{$client_name}`, `{$client_first_name}`, `{$client_last_name}`, `{$client_email}`, `{$service_product_name}`, `{$service_domain}`, `{$service_id}`, `{$domain}`, `{$order_url}`, `{$storeorder_id}`, `{$product_name}`, `{$cert_expiry_date}`, `{$subscription_end_date}`, `{$expireDaysLeft}`, `{$signature}`, `{$company_name}`, `{$whmcs_url}`

Each e-mail also has its own fields, listed under **Fields of this e-mail** in the editor. Examples:

| E-mail | Own fields |
|--------|-----------|
| Configuration Required (and the other "configuration" e-mails) | `{$ssl_configuration_link}` |
| Send Certificate | `{$domain}`, `{$crt_code}` (certificate), `{$ssl_certyficate}` (CA bundle) |
| Validation Warning | `{$domain}`, `{$dcv_method}`, `{$order_url}` |
| DNS Validation Switched to Email | `{$domain}`, `{$dcv_email}`, `{$order_url}` |
| Organization Validation Required | `{$validation_type}`, `{$is_renewal}`, `{$order_url}` |
| Renewal Invoice Created | `{$invoice_id}`, `{$invoice_total}`, `{$invoice_due_date}`, `{$invoice_url}` |
| Certificate Autorenewed | `{$domain}`, `{$order_number}`, `{$common_name}`, `{$order_url}` |
| Auto Reissue Failed | `{$domain}`, `{$cert_expiry}`, `{$days_left}`, `{$error_message}`, `{$order_url}` |
| Certificate Revoked | `{$domain}`, `{$serial_number}`, `{$support_url}`, `{$order_url}` |
| Code Signing Certificate Issued | `{$cs_organization}`, `{$cs_valid_till}`, `{$cs_method}`, `{$cs_tracking_url}`, `{$cs_token_setup_url}`, `{$order_url}` |
| LEI Issued | `{$lei_number}`, `{$lei_legal_name}`, `{$lei_valid_till}`, `{$lei_is_renewal}`, `{$order_url}` |

> **Tip** - The field `{$ssl_certyficate}` is spelled this way on purpose (compatibility with templates of the legacy module).

## Using your own certificate e-mail

In [Settings > SSL Certificates](Settings-SSL-Certificates), **Certificate Email Template** can point to your own WHMCS template instead of "Send Certificate". It must be a **Product/Service** template; use `{$crt_code}` and `{$ssl_certyficate}` in it.

## Good to know

- Every change on the Emails page (edit, enable, disable, reset, test, remove a language) is written to the WHMCS Activity Log with the template name.
- You can also switch e-mails on and off in [Settings > Email Notifications](Settings-Email-Notifications).
- The templates are also visible under WHMCS's own **Email Templates**. Edit them in one place only, preferably the module's Emails page.

## Related pages

- [Translations](Translations)
- [Customization](Customization)
- [Troubleshooting: Setup and Cron](Troubleshooting-Setup-and-Cron#e-mails)
