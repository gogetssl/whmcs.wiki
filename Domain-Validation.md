# Domain validation

Before a certificate authority issues an SSL certificate, it checks that the client controls every domain on it. This is domain control validation (DCV). The client chooses a method for each domain when configuring the certificate, can change it at any time until the certificate is issued, and you can change it for them from the admin area. This page explains the methods GoGetSSL offers, where the client and you see the validation details, and how to solve the usual problems.

## Methods

GoGetSSL offers these methods for Sectigo and DigiCert products (the methods of each product come from the GoGetSSL catalogue):

| Method | What the client does | Notes |
|--------|---------------------|-------|
| **E-mail** | Clicks the approval link in an e-mail the certificate authority sends to an approver address of the domain. | The client picks the address from the list GoGetSSL allows for the domain. |
| **DNS - TXT record** | Creates a TXT record with the given name and value in the domain's DNS. | Works for wildcard names. |
| **DNS - CNAME record** | Creates a CNAME record with the given host and target. | Works for wildcard names. |
| **HTTP file** | Uploads a text file to `http://<domain>/.well-known/pki-validation/<file>`. | Not for wildcard names. |
| **HTTPS file** | The same file, checked over `https://`. | Not for wildcard names. The site must already answer over HTTPS. |

Rules to remember:

- **Wildcard names** (`*.example.com`) have no HTTP/HTTPS file validation: use e-mail or DNS.
- **Public IP addresses** (Public IP SSL) are validated by file only (HTTP or HTTPS).
- With **Disable Email Validation** on ([Settings > SSL Certificates](Settings#ssl-validation)), e-mail is not offered for any certificate.
- In AutoInstall mode the client chooses one DNS method: the module creates whichever record the certificate authority asks for.

## The approver e-mail address

When a domain is validated by e-mail, the address chosen is kept with the service: when the order is placed, when the method is changed (by the client, an admin or AutoInstall), and on a reissue. The client's service page and the [admin service tab](Admin-Service-Tab) show it as `EMAIL (admin@example.com)` for every name, also when the certificate authority itself reports only "email". For the free www name that the certificate authority adds by itself, the address of the main domain is shown.

## Where the details are shown

**Client area** (service page while the order is processing):

| Method | Shown |
|--------|-------|
| E-mail | The approver address. **Resend DCV email** sends the e-mail again. |
| DNS | **DNS Record Type**, **DNS Host (name)** and the value to enter. If the certificate authority has not sent the value yet, the page says so and shows it after the next status check. |
| HTTP / HTTPS file | The **File URL** and **File Content**, and **Download Auth File**. |

Right after the order, the certificate authority may need a few minutes to prepare the validation details. The page then says so and reloads by itself.

**Admin area**: the validation table on the [admin service tab](Admin-Service-Tab) shows each domain with its method and status (Validated / Pending), and the validation file can be downloaded there.

## How the client changes the method

1. Open the service in the client area.
2. Click **Change Approval Method**.
3. For each domain choose a method (or use **EMAIL for all**, **HTTP for all**, **HTTPs for all**, **DNS for all**). For e-mail, choose the approver address.
4. Click **Change**. The page shows "The validation method has been changed" and the new details.

## How you change the method as admin

1. Open the service in WHMCS (**Clients > the client > Products/Services > the service**).
2. In the module tab, in the validation table, choose **change to** a method in the domain's row. For e-mail, type the approver address in the field next to it.
3. Click **Save Changes**.

## How to recheck validation

When the client has created the DNS record or uploaded the file, the certificate authority checks it again on its own schedule. To ask for a check right away:

- **Client**: **Revalidate** on the service page.
- **Admin**: **Recheck Validation** in the module buttons of the service.

The result says whether the certificate was issued, or that the check was requested and the client should try again in a few minutes. The order status sync picks up the issued certificate either way.

## DNS: TXT or CNAME?

Both prove control of the domain. Use the one the client's DNS provider handles more easily:

- **TXT** adds a record next to existing ones; nothing is replaced.
- **CNAME** points a special host name (for example `_abc123.example.com`) to a target given by the certificate authority. A host name that already has another record cannot get a CNAME.
- Enter the host exactly as shown. Some DNS panels add the domain automatically: if you type `_abc123.example.com` into such a panel, it becomes `_abc123.example.com.example.com`. Then enter only `_abc123`.
- DNS changes can take up to an hour to be visible. Use Revalidate after that.

## File validation: what must be true

- The file is reachable at exactly `http://example.com/.well-known/pki-validation/<file>` (or `https://` for HTTPS), with the content shown, and nothing else in it.
- The server returns it with status 200, without redirecting to another host and without a login.
- For HTTPS validation the site must already have a working certificate; otherwise use HTTP.

## CAA records

A CAA record in DNS lists which certificate authorities may issue certificates for a domain. If it does not include the authority of the product, the certificate cannot be issued, however the domain is validated. The module checks the CAA records itself and also reads the authority's own CAA result. The client's service page and the admin service tab then show "A CAA DNS record does not allow this certificate", the current record and the record to add. Once the domain owner adds the record (or removes the CAA records), the authority issues without a new order.

## Typical problems

| Problem | What to check |
|---------|---------------|
| The approval e-mail does not arrive | The address exists and receives mail; spam folder; use **Resend DCV email**, or switch to DNS or file validation. |
| No approver address available for a domain | GoGetSSL has no allowed address for it. Choose another method. |
| DNS record created but still pending | Host name entered twice (see above), record not yet propagated, wrong record type. Wait up to an hour, then **Revalidate**. |
| File validation fails | File not reachable at the exact URL, a redirect, a firewall or a "coming soon" page; HTTPS chosen on a site without a certificate. The "Validation Warning" e-mail tells AutoInstall clients when the file could not be verified after several checks. |
| HTTP/HTTPS not offered | The name is a wildcard, or the product does not offer file validation. |
| Validation done but no certificate | A CAA record blocks it (see above), or OV/EV organization checks are still open. Check the vendor status on the admin service tab. |
| AutoInstall wildcard stuck on DNS | The domain uses external DNS servers, so the record in cPanel has no effect. After **Wildcard DNS Validation Timeout** (65 minutes by default) the module switches to e-mail validation and tells the client. |

For OV and EV certificates the certificate authority also verifies the organization: it contacts the administrator by e-mail and phone and checks public business registers. That part cannot be sped up from WHMCS.
