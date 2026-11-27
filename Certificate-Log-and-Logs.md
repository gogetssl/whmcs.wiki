# Certificate Log and Logs

When a client asks "what happened to my certificate?", the logs give you the answer. The module keeps two logs of its own and can write to two logs of WHMCS:

- the **Certificate Log** is the readable history of each certificate order: what happened, step by step;
- the **Logs** page is the technical log: cron results, errors and the requests sent to GoGetSSL with their answers.

> **Tip** - When something goes wrong with an order, start with the Certificate Log, then go to the Logs page for the technical detail. Keep **API requests** on "Failures and changes" (the default) and use **Debug one order** instead of "Everything" when you need more.

What each log records is set in [Settings > Logs](Settings-Logs).

| Log | Where | What it holds |
|-----|-------|---------------|
| Certificate Log | Module menu > Certificate Log | Order, validation, issue, installation, reissue, renewal, extra SANs and admin changes per certificate. |
| Technical log | More > Logs | GoGetSSL API requests, cron and order action results, errors. |
| WHMCS Module Log | WHMCS: System Logs > Module Log | Requests to GoGetSSL and cPanel with their answers (when switched on). |
| WHMCS Activity Log | WHMCS: System Logs > Activity Log | Certificate events, e-mail template changes, migration and update events. |

## Certificate Log

![Certificate Log](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/certificate-log.png)
*Events of all certificates, filtered by service, event type or text.*

Each entry has the date, service, client, event type and message. The tag at the start of the message is the step:

`[Order]`, `[Validate]`, `[Install]`, `[Reissue]`, `[AutoReissue]`, `[Renew]`

| Event | Meaning |
|-------|---------|
| Success | The step is done. |
| Info | Progress. |
| Error | The step failed. Some steps are retried automatically. |

**How to find the history of one certificate:** enter its **Service ID**, or search a domain or any word of the message, and click **Filter**. The latest events of a service are also shown on its [admin service tab](Admin-Service-Tab).

Entries stay until you clear them: **Clear older than 30 days** or **Clear all**. Clients also see the activity of their certificates from this log, so clearing all removes that for them too.

GoGetSSL API errors and cron failures are **not** in the Certificate Log: see the Logs page.

## Logs page (technical log)

![Logs page](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/logs.png)
*Counters per level, the entries with their related service, and Show details.*

At the top, counters per level (Error, Warning, Info, Debug and others, plus Total); click **Show** to list them. Each entry has an ID, the **Related Item** (the service, order, invoice or ticket it is about), the message, the type and the date.

- **API** entries are calls to GoGetSSL, with the method, URL, HTTP code and duration.
- **Error** entries are failures: an API answer with an error code, an exception in a cron, or an action that could not finish.
- **Show Details** opens the full request and response ("Log Insights", with keys and passwords masked), the service and client concerned, and the other entries of the same service around that time.

**How to see everything about one service:** search for its number (`#71`), its domain, a product or client name, or the GoGetSSL order ID.

### Actions

| Action | What it does |
|--------|-------------|
| Settings | What is recorded (module log on/off, API requests, events, debug services), the log types to keep, and **Clear Automatically** after a number of days. |
| Export CSV | Exports entries of a date range and chosen types. |
| Delete Logs Manually | Deletes entries older than a number of days, optionally only some types. |
| Clean log | Empties the technical log at once. The Certificate Log and the WHMCS logs are not affected. |
| Delete | Deletes selected entries. |

## How to debug one order

When one order misbehaves and the normal logs do not show why:

1. Go to **Settings > Logs > Debug one order**.
2. Enter the service ID in **Service IDs** (several separated by commas).
3. Choose **Record for** (1 hour to 3 days) and save.
4. Reproduce the problem (for example click **Sync Certificate** or let the client retry).
5. Open the Logs page and search for the service. Every GoGetSSL request, including reads, and every event of that service is there.

While debug mode is on, the Logs page shows "Debug mode is on" with the services and the end time, and a **Stop now** button. It ends by itself after the period.

## Which API requests are logged

**API requests** in Settings > Logs:

| Choice | Logged |
|--------|--------|
| Don't log | Nothing. |
| Failures only | Requests GoGetSSL answered with an error, or that got no answer. |
| Failures and changes (recommended, default) | Also orders, validations, reissues and cancellations. |
| Everything, including reads | Also the status reads of the crons, which run every few minutes for every pending order. Use it only while debugging: the log grows fast. |

The same choice decides what goes to the WHMCS Module Log. That log is only written while it is switched on in WHMCS; **WHMCS Module Log** in Settings > Logs switches it on there for you. The dashboard warns when it is off.

## What to send to GoGetSSL support

1. The service ID and GoGetSSL order ID (from the [admin service tab](Admin-Service-Tab)).
2. The Certificate Log entries of the service.
3. The error entry on the Logs page with **Show Details** (copy the request and response; secrets are already masked).
4. Or use **Send report** on the [Dashboard](Dashboard#how-to-send-a-report-to-gogetssl-support), which attaches the activity log.

## Related pages

- [Admin Service Tab](Admin-Service-Tab)
- [Settings > Logs](Settings-Logs)
- [Troubleshooting](Troubleshooting)
