# Dashboard

The dashboard is the first page of the module (**Addons > GoGetSSL Module**) and the page to open every morning. It answers three questions at a glance: is everything running, which orders need someone, and how sales are going. Slow blocks, such as the GoGetSSL balance and the charts, load a moment after the page.

![Dashboard](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/dashboard.png)
*The dashboard with the KPI tiles, the certificate pipeline and the system health panel.*

## A daily routine that works

1. **Needs your attention** empty? Then the cron runs and GoGetSSL is reachable.
2. **Orders waiting for the client** - remind clients who paid but did not configure their certificate. It is already bought.
3. **Expiring certificates** - open the [Renewal Report](Reports-and-Statistics#reports) once a week and follow up on the ones not renewing.
4. **Sales and margin** - if the margin drops, check the [Pricing](Pricing) page.

## KPI tiles

![Dashboard header and KPI tiles](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/dashboard-top.png)
*The header with the setup checklist and the four KPI tiles.*

| Tile | What it shows |
|------|---------------|
| Total sales | Paid sales of the module's products in the dashboard period, in your default currency. |
| Gross profit | Sales minus your GoGetSSL cost for the period. |
| Certificates issued | Certificates issued in the period. |
| Expiring certificates | Certificates that expire within the next 90 days. |

The period (last month, last 90 days, last year or total) is set in [Settings > General](Settings-General), **Dashboard Period**.

## Needs your attention

A list of things to fix, for example:

- **A task has never run** or **is failing** - the cron is missing or a job fails. Open **Cron settings** or the log from the item. See [CRON Jobs](CRON-Jobs).
- **GoGetSSL cannot be reached** or **API credentials are missing** - see [Settings > API](Settings-API).
- **Orders are waiting for the client** - the client has paid but has not sent the CSR yet. **View orders** lists them, so you can remind the client.

"Nothing needs your attention" means all scheduled tasks ran without errors and GoGetSSL is reachable.

## Certificate pipeline

Where your certificates stand: **Awaiting configuration** (the client has not sent a CSR), **Validation** (with the certificate authority), **Issued** (ready or installed) and **Expiring in 90 days**. Below it you see how many orders wait for payment and how many have expired. **Renewal report** opens the renewal report described on [Reports and Statistics](Reports-and-Statistics).

## Sales and margin

Invoiced amount, reseller cost, gross profit and margin on cost for the dashboard period, plus the split paid / unpaid / overdue. When the margin is low, the panel suggests raising it on the [Pricing](Pricing) page.

## System health and API connection

- **System health** shows each scheduled task (Prices and catalogue update, Order status sync, Renewals reminders and expiry, AutoInstall queue) with its last run. "Action required" means a task has not run or is failing.
- **WHMCS Module Log** shows "Off in WHMCS" when WHMCS's own Module Log is switched off; the module's API requests are then not recorded there. Click it to turn it on in [Settings > Logs](Settings-Logs).
- **GoGetSSL API connection** shows whether the API answers and how fast. **Check the connection again** repeats the check. **Manage** opens the API settings.

## Other panels

| Panel | What it is for |
|-------|---------------|
| Next steps after module installation | Shown after the setup wizard until you have set up products, pricing and renewals. See [Quick Start](Quick-Start). |
| Version X is available | Shown when a new module release exists. **Review and install** opens the [Module update](Updating-the-Module) page. |
| Legacy module migration | Shown when a legacy module is found or a migration ran: services to migrate, the last run and how long its backups are kept. Removed some days after the migration. |
| Announcements | News from GoGetSSL and the certificate authorities. |
| Automated SSL banner | Points to the ACME and Plan + Automate products (see [ACME and Plan + Automate](ACME-and-Plan-Automate)). |
| Help | GoGetSSL support contacts, your partner manager, documentation, and **Send report**. |

## How to send a report to GoGetSSL support

1. On the dashboard, in **Help**, click **Send report**.
2. Check the details that are filled in (WHMCS URL, module version, partner ID, PHP version, cron status) and the period.
3. Describe the issue in **Issue Details**. The form lists module files that were changed by hand, if any.
4. Click **Send**. The report goes to GoGetSSL support from the e-mail address of your WHMCS General Settings, with the activity log attached. Replies go to your administrator e-mail. **Download Log File** saves the log for yourself instead.

## Related pages

- [Reports and Statistics](Reports-and-Statistics)
- [CRON Jobs](CRON-Jobs)
- [Troubleshooting](Troubleshooting)
