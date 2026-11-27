# Troubleshooting

This page answers the questions administrators ask most often, grouped by topic. For each problem it says what to check first and where in the module to look. If the answer is not here, collect the details described in [What to send to GoGetSSL support](Certificate-Log-and-Logs#what-to-send-to-gogetssl-support) and use **Send report** on the dashboard.

## Connection and setup

**Test Connection fails.**
1. Check the **Partner Code** and **Auth Token** of your GoGetSSL account (no spaces at the start or end).
2. The error "connection failed, check the partner code and auth token" means GoGetSSL refused the credentials. "Unreachable" means the server could not connect at all: allow outgoing HTTPS (port 443) from your WHMCS server.
3. "Nothing is saved yet: click Save changes" is not an error: the test used the values in the form, which are not stored yet.
4. If you replaced the token, type the full new token; an empty token field keeps the saved one.

**The compatibility check fails on "Storage folders".**
PHP cannot write to `modules/addons/GGSModule/storage`. Run the command shown on the page on the server (as the file owner or root) and reload. This usually happens when the files were uploaded as another user than PHP runs as.

**"Cannot redeclare ... make()" after uploading.**
The old lowercase folders `ggsmodule` of a 1.x version are still there. Delete `modules/addons/ggsmodule` and `modules/servers/ggsmodule`. See [Installation](Installation).

**I cannot open the module / the Emails page / the update.**
Your role needs access under **System Settings > Addon Modules > GoGetSSL Module > Access Control**. The Emails page needs the WHMCS e-mail template permissions; installing updates needs the Full Administrator role.

## Cron

**The dashboard says a task has never run or "Cron is not running".**
Add the module's cron line (every 5 minutes) from **Settings > CRON Settings**, see [CRON Jobs](CRON-Jobs). Run it as the owner of the WHMCS files, with PHP 8.1 or newer.

**The cron line is there, but nothing happens.**
- Run the line by hand on the server and read the output.
- Check the PHP version of the `php` binary in the line (`php -v`). Use the full path of PHP 8.1+ if needed.
- Read the job block on CRON Settings: a **Failing** job links to the log.

**Certificates arrive late.**
The **Order status sync** should run every 5 minutes. If the module relies on the WHMCS cron and that runs less often, the CRON Settings panel says so: add the module's own line.

## Orders

**The service stays Pending after payment.**
The module could not buy the certificate when WHMCS created the service. Read the error on the service (or the Logs page). Most often your GoGetSSL balance is too low: top up and click **Module Create**. Also check the product's **Auto Setup** setting.

**The client page says "The order is still unpaid on the vendor's side".**
GoGetSSL did not take the payment from your account. Check your balance; the admin service tab shows the same notice.

**The client cannot submit the configuration.**
Read the message on the form: a CSR without a valid domain, more SANs than paid for, a wildcard name on a non-wildcard product, no approver address for a domain (choose another method), or the agreement not accepted.

**A certificate shows as issued at GoGetSSL but not in WHMCS.**
Click **Sync Certificate** on the [admin service tab](Admin-Service-Tab). If that works but it does not happen on its own, the Order status sync does not run (see Cron).

## Validation

**Validation is stuck.**
1. Open the service: check the method and status of each domain on the admin tab.
2. Look for a **CAA Record** warning: a CAA DNS record can block the certificate authority even when the domain is validated.
3. DNS: check the host name (not doubled by the DNS panel) and allow up to an hour, then **Recheck Validation**.
4. File: open the file URL in a browser; it must show the exact content, without redirects.
5. E-mail: **Resend Approver Email**, or change the method.
6. OV/EV: the organization checks of the certificate authority may still be open.

See [Domain Validation](Domain-Validation#typical-problems).

**HTTP validation is not offered.**
Wildcard names have no HTTP/HTTPS file validation; use DNS or e-mail.

**E-mail validation is not offered at all.**
**Disable Email Validation** is on in Settings > SSL Certificates.

## Prices

**Prices changed by themselves.**
Products with **Auto** on are repriced by the daily price update from the cost and the margin (the product margin, or the default margin of Settings > Finance). The margin used at import is not stored. Untick Auto, or set the margin you want. See [Pricing](Pricing).

**Prices look wrong in another currency.**
GoGetSSL prices are in USD. With a USD currency in WHMCS, check the exchange rates under System Settings > Currencies. Without USD, check the rate in Settings > Finance > Currency. A **Currency safety buffer** adds a percentage on top.

**Clients pay more than the Pricing page shows.**
A markup applies (More > Markups). The Pricing page shows "client pays" under the prices.

**A price is red on the Pricing page.**
It is below your reseller cost. Raise it, or set **When a price is below cost** to **Raise the price automatically**.

**Existing clients still renew at an old price.**
That is WHMCS's behaviour. Choose what existing services pay in **Settings > Finance > Renewal prices of existing services**.

## Renewals

**No renewal invoice was created.**
- **Create Automatic Renewal Invoice** is off: WHMCS then invoices by its own Invoice Generation setting.
- The invoice is created the set number of days before the **order** ends, not the certificate's expiry. A 3-year order with 1-year certificates is invoiced once, at the end of the 3 years; the certificates in between are reissued.
- The Renewals, reminders and expiry job must run daily.

**The client got two renewal invoices.**
With **Create Automatic Renewal Invoice** on, the module holds back WHMCS's own invoice generation for its services. Check that the setting is on, and that no other tool creates invoices for these services.

**Unpaid certificates are not terminated.**
The module does not terminate unpaid certificates. Set **Terminate after X days** in WHMCS (**System Settings > Automation Settings**). The termination then also cancels the order at GoGetSSL when **Cancel Vendor Order On Terminate** is on.

**I was charged for a subscription renewal the client did not pay.**
GoGetSSL renews subscriptions on their renewal date by itself. Make sure the renewal invoice falls due **before** that day (the box in Settings > Automated SSL turns red otherwise), and that **Terminate Unpaid Subscriptions** is on.

## E-mails

**Clients do not get an e-mail.**
1. On the [Emails](Email-Templates) page, check that the e-mail is not **disabled**.
2. Check the client's e-mail log in WHMCS (Clients > the client > Emails).
3. "Renewal Invoice Created" is disabled by default; WHMCS sends its own invoice e-mail instead.
4. Use **Send test to administrators** to check that WHMCS can send mail at all.

**The certificate e-mail has no attachments.**
In Settings > SSL Certificates, **Certificate Email Template** points to a template that is not a Product/Service template, or your own template lacks `{$crt_code}` / `{$ssl_certyficate}`.

## AutoInstall

**AutoInstall fails with a certificate error.**
The WHM server has a self-signed or expired certificate, or is added to WHMCS by IP. Fix the server certificate, or allow such servers in **Settings > Automated SSL**.

**An AutoInstall task is in Error.**
Read its message on **More > Automation Queue**, fix the cause and click **Reset Task**. See [AutoInstall SSL](AutoInstall-SSL).

## Logs and debugging

**Where are the logs?**

| What | Where |
|------|-------|
| Order history of one certificate | Certificate Log (menu), or the admin service tab |
| API errors, cron failures | More > Logs |
| Raw requests to GoGetSSL and cPanel | WHMCS System Logs > Module Log (when on) |
| Certificate events, e-mail template changes | WHMCS System Logs > Activity Log |

**How do I debug one order?**
In **Settings > Logs > Debug one order**, enter the service ID and a period, save, reproduce the problem, then search the service on the Logs page. See [Certificate Log and Logs](Certificate-Log-and-Logs#how-to-debug-one-order).

**The WHMCS Module Log is empty.**
It is switched off in WHMCS. Turn on **WHMCS Module Log** in Settings > Logs (it switches it on in WHMCS too), and check **API requests** is not "Don't log".

## Updates

**The Module update page says an automatic update is not possible.**
Read the failed server check (Windows, folders not writable, the site cannot reach itself, OPcache). Use the manual update described in [Updating the Module](Updating-the-Module#manual-update).

**After a manual update the pages show errors.**
Ask your host to restart PHP (OPcache keeps old files), and make sure both folders were replaced.
