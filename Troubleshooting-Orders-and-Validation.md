# Troubleshooting: orders and validation

Problems between the client's payment and the issued certificate. Back to [Troubleshooting](Troubleshooting).

> **Tip** - For any stuck order, start on the [admin service tab](Admin-Service-Tab#how-to-find-out-why-an-order-is-stuck): **Sync Certificate**, then read the Vendor Status, the validation table and the CAA notice.

## Orders

**The service stays Pending after payment.**
- *Cause:* the module could not buy the certificate when WHMCS created the service. Most often your GoGetSSL balance is too low.
- *Fix:* read the error on the service (or the Logs page). Top up and click **Module Create**. Also check the product's **Auto Setup** setting (see [Ordering and Configuration](Ordering-and-Configuration)).

**The client page says "The order is still unpaid on the vendor's side".**
- *Cause:* GoGetSSL did not take the payment from your account.
- *Fix:* check your balance; the admin service tab shows the same notice.

**The client cannot submit the configuration.**
- *Cause and fix:* read the message on the form:
  - a CSR without a valid domain - ask for a new CSR;
  - more SANs than paid for - remove names or buy more SANs;
  - a wildcard name on a non-wildcard product;
  - no approver address for a domain - choose another validation method;
  - the agreement not accepted;
  - no CSR while the **CSR generator** is off - switch it on in [Settings > SSL Certificates](Settings-SSL-Certificates) or ask the client for a CSR.

**A certificate shows as issued at GoGetSSL but not in WHMCS.**
- *Cause:* the order status sync did not run.
- *Fix:* click **Sync Certificate** on the [admin service tab](Admin-Service-Tab). If that works but it does not happen on its own, see [Setup and Cron](Troubleshooting-Setup-and-Cron#cron).

## Validation

**Validation is stuck.** Check in this order:
1. Open the service: check the method and status of each domain on the admin tab.
2. Look for a **CAA Record** warning: a CAA DNS record can block the certificate authority even when the domain is validated.
3. DNS: check the host name (not doubled by the DNS panel) and allow up to an hour, then **Recheck Validation**.
4. File: open the file URL in a browser; it must show the exact content, without redirects.
5. E-mail: **Resend Approver Email**, or change the method.
6. OV/EV: the organization checks of the certificate authority may still be open.

| Symptom | Cause | Fix |
|---------|-------|-----|
| The approval e-mail does not arrive | The address does not exist or does not receive mail; the e-mail is in spam. | Check the mailbox and spam folder; use **Resend DCV email**, or switch to DNS or file validation. |
| No approver address available for a domain | GoGetSSL has no allowed address for it. | Choose another method. |
| DNS record created but still pending | Host name entered twice by the DNS panel, record not yet propagated, wrong record type. | Fix the host (see [DNS: TXT or CNAME?](Domain-Validation#dns-txt-or-cname)), wait up to an hour, then **Revalidate**. |
| File validation fails | File not reachable at the exact URL, a redirect, a firewall or a "coming soon" page; HTTPS chosen on a site without a certificate. | Open the URL in a browser and fix what you see; use HTTP instead of HTTPS on a site without a certificate. AutoInstall clients get the "Validation Warning" e-mail when the file could not be verified after several checks. |
| HTTP/HTTPS not offered | The name is a wildcard, or the product does not offer file validation. | Use DNS or e-mail. |
| E-mail validation not offered at all | **Disable Email Validation** is on in [Settings > SSL Certificates](Settings-SSL-Certificates). | Turn it off, or use another method. |
| Validation done but no certificate | A CAA record blocks it, or OV/EV organization checks are still open. | See [CAA records](Domain-Validation#caa-records); check the vendor status on the admin service tab. |
| AutoInstall wildcard stuck on DNS | The domain uses external DNS servers, so the record in cPanel has no effect. | Nothing to do: after **Wildcard DNS Validation Timeout** (65 minutes by default) the module switches to e-mail validation and tells the client. |

For OV and EV certificates the certificate authority also verifies the organization: it contacts the administrator by e-mail and phone and checks public business registers. That part cannot be sped up from WHMCS.

## Related pages

- [Domain Validation](Domain-Validation)
- [Ordering and Configuration](Ordering-and-Configuration)
- [Admin Service Tab](Admin-Service-Tab)
