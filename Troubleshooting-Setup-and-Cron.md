# Troubleshooting: setup and cron

Problems with connecting the module, running its scheduled jobs, sending e-mails, and finding the logs. Back to [Troubleshooting](Troubleshooting).

## Connection and setup

**Test Connection fails.**
- *Cause:* wrong credentials, or the server cannot reach GoGetSSL.
- *Fix:*
  1. Check the **Partner Code** and **Auth Token** of your GoGetSSL account (no spaces at the start or end).
  2. "connection failed, check the partner code and auth token" means GoGetSSL refused the credentials. "Unreachable" means the server could not connect at all: allow outgoing HTTPS (port 443) from your WHMCS server.
  3. "Nothing is saved yet: click Save changes" is not an error: the test used the values in the form, which are not stored yet.
  4. If you replaced the token, type the full new token; an empty token field keeps the saved one.

**The compatibility check fails on "Storage folders".**
- *Cause:* PHP cannot write to `modules/addons/GGSModule/storage`, usually because the files were uploaded as another user than PHP runs as.
- *Fix:* run the command shown on the page on the server (as the file owner or root) and reload.

**"Cannot redeclare ... make()" after uploading.**
- *Cause:* the old lowercase folders `ggsmodule` of a 1.x version are still there.
- *Fix:* delete `modules/addons/ggsmodule` and `modules/servers/ggsmodule`. See [Installation](Installation).

**I cannot open the module / the Emails page / the update.**
- *Cause:* your administrator role lacks the permission.
- *Fix:* give your role access under **System Settings > Addon Modules > GoGetSSL Module > Access Control**. The Emails page needs the WHMCS e-mail template permissions; installing updates needs the Full Administrator role.

## Cron

**The dashboard says a task has never run, or "Cron is not running".**
- *Cause:* no cron line, or it fails.
- *Fix:* add the module's cron line (every 5 minutes) from **Settings > CRON Settings**, see [CRON Jobs](CRON-Jobs). Run it as the owner of the WHMCS files, with PHP 8.1 or newer.

**The cron line is there, but nothing happens.**
- *Cause:* the line fails, often because of the PHP version.
- *Fix:*
  - Run the line by hand on the server and read the output.
  - Check the PHP version of the `php` binary in the line (`php -v`). Use the full path of PHP 8.1+ if needed.
  - Read the job block on CRON Settings: a **Failing** job links to the log.

**Certificates arrive late.**
- *Cause:* the **Order status sync** runs less often than every 5 minutes, typically because the module relies on a WHMCS cron that runs less often.
- *Fix:* the CRON Settings panel says so: add the module's own line.

## E-mails

**Clients do not get an e-mail.**
1. On the [Emails](Email-Templates) page, check that the e-mail is not **disabled**.
2. Check the client's e-mail log in WHMCS (Clients > the client > Emails).
3. "Renewal Invoice Created" is disabled by default; WHMCS sends its own invoice e-mail instead.
4. "Service Expiration" is sent only on the days set in **Send Expiration Notifications**, which is empty by default (see [Renewals](Renewals)).
5. Use **Send test to administrators** to check that WHMCS can send mail at all.

**The certificate e-mail has no attachments.**
- *Cause:* in [Settings > SSL Certificates](Settings-SSL-Certificates), **Certificate Email Template** points to a template that is not a Product/Service template, or your own template lacks `{$crt_code}` / `{$ssl_certyficate}`.
- *Fix:* point it to a Product/Service template that contains both fields, or back to "Send Certificate".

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
- *Cause:* it is switched off in WHMCS, or API logging is off.
- *Fix:* turn on **WHMCS Module Log** in [Settings > Logs](Settings-Logs) (it switches it on in WHMCS too), and check that **API requests** is not "Don't log".

## Related pages

- [CRON Jobs](CRON-Jobs)
- [Certificate Log and Logs](Certificate-Log-and-Logs)
- [Requirements](Requirements)
