# Settings: Logs

## What this is for

When a client asks "where is my certificate?", or an order behaves oddly, the logs are how you find out what happened. This screen decides what the module records, and has a **debug mode for one order** for the cases where the normal logs aren't enough.

![Settings: Logs](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/settings-logs.png)
*Which logs the module keeps, and the debug mode for one order.*

## When to change it

- Your database grows too fast: log fewer API requests.
- You need to trace one problem order: use **Debug one order** for a few hours instead of logging everything.
- GoGetSSL support asks for the full API conversation of an order.

## Recommended setup

- Keep every log on, and **API requests** at **Failures and changes**.
- To trace a problem, use **Debug one order** instead of **Everything**. It records everything for just that service, and returns to normal by itself.

> **Tip:** when something is stuck, go in this order: **Sync Certificate** on the [admin service tab](Admin-Service-Tab), then the [Certificate Log](Certificate-Log-and-Logs), then **Debug one order**.

Switching a log off stops new entries. Stored entries stay.

## Field reference

| Setting | What it does | Default | Recommended |
|---------|-------------|---------|-------------|
| Certificate Log | The history of each certificate order (order, validation, issue, installation, reissue, renewal, extra SANs, administrator changes), on the Certificate Log page. Clients also see the activity of their certificates from it. | On | On |
| Technical log (Logs page) | Technical messages of the module (GoGetSSL API and cron errors, notices), on the Logs page. With it off, failures are harder to trace. | On | On |
| Events | What the cron jobs and order actions did: status changes, notifications, renewal invoices, price updates. Errors are always recorded. | On | On |
| API requests | Which requests to GoGetSSL are logged: **Don't log**, **Failures only**, **Failures and changes**, **Everything, including reads (debugging)**. Reads are the cron jobs asking for the status of every pending order every few minutes; they fill the log quickly. The same choice decides what goes to the WHMCS Module Log. | Failures and changes | Failures and changes |
| WHMCS Module Log | Writes the requests to GoGetSSL and cPanel, and their answers, to the WHMCS Module Log (**System Logs > Module Log**). Shows No while the Module Log is switched off in WHMCS. Yes also turns it on in WHMCS, where it records every module; No stops only this module. Passwords and keys are never written. | On | On |
| WHMCS Activity Log | Writes certificate events (order placed, reissue, validation, installation, cancellation) to the WHMCS Activity Log. | On | On |

### Debug one order

| Setting | What it does | Default |
|---------|-------------|---------|
| Service IDs | Service numbers separated by commas, for example `71, 58` (the number after # in Related Item, or the ID in the WHMCS service URL). Every GoGetSSL request, including reads, and every event of these services is recorded, whatever the settings above say. Empty turns debug mode off. | Empty (off) |
| Record for | 1 hour, 4 hours, 12 hours, 24 hours or 3 days. Saving starts the period again. | 4 hours |

While debug mode is on, the Logs page shows a notice with a **Stop now** button.

## Common questions

**Are passwords or private keys ever logged?**
No. Passwords and keys are never written to any log.

**The Module Log setting keeps showing No.**
The WHMCS Module Log itself is switched off. Saving **Yes** here turns it on in WHMCS.

## Related pages

- [Certificate Log and Logs](Certificate-Log-and-Logs)
- [Troubleshooting](Troubleshooting)
- [Settings](Settings)
