# Dashboard

The dashboard is the first page of the module (**Addons > GoGetSSL Module**). It answers three questions at a glance: is everything running, which orders need someone, and how sales are going. Slow blocks, such as the GoGetSSL balance and the charts, load a moment after the page. This page also describes the **Statistics** and **Reports** pages, which are under **More** in the module menu.

![Dashboard](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/dashboard.png)
*The dashboard with the KPI tiles, the certificate pipeline and the system health panel.*

## KPI tiles

![Dashboard header and KPI tiles](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/dashboard-top.png)
*The header with the setup checklist and the four KPI tiles.*

| Tile | What it shows |
|------|---------------|
| Total sales | Paid sales of the module's products in the dashboard period, in your default currency. |
| Gross profit | Sales minus your GoGetSSL cost for the period. |
| Certificates issued | Certificates issued in the period. |
| Expiring certificates | Certificates that expire within the next 90 days. |

The period (last month, last 90 days, last year or total) is set in [Settings > General](Settings#general), **Dashboard Period**.

## Needs your attention

A list of things to fix, for example:

- **A task has never run** or **is failing** - the cron is missing or a job fails. Open **Cron settings** or the log from the item. See [CRON Jobs](CRON-Jobs).
- **GoGetSSL cannot be reached** or **API credentials are missing** - see [Settings > API Settings](Settings#api-settings).
- **Orders are waiting for the client** - the client has paid but has not sent the CSR yet. **View orders** lists them, so you can remind the client.

"Nothing needs your attention" means all scheduled tasks ran without errors and GoGetSSL is reachable.

## Certificate pipeline

Where your certificates stand: **Awaiting configuration** (the client has not sent a CSR), **Validation** (with the certificate authority), **Issued** (ready or installed) and **Expiring in 90 days**. Below it you see how many orders wait for payment and how many have expired. **Renewal report** opens the renewal report described below.

## Sales and margin

Invoiced amount, reseller cost, gross profit and margin on cost for the dashboard period, plus the split paid / unpaid / overdue. When the margin is low, the panel suggests raising it on the [Pricing](Pricing) page.

## System health and API connection

- **System health** shows each scheduled task (Prices and catalogue update, Order status sync, Renewals reminders and expiry, AutoInstall queue) with its last run. "Action required" means a task has not run or is failing.
- **WHMCS Module Log** shows "Off in WHMCS" when WHMCS's own Module Log is switched off; the module's API requests are then not recorded there. Click it to turn it on in [Settings > Logs](Settings#logs).
- **GoGetSSL API connection** shows whether the API answers and how fast. **Check the connection again** repeats the check. **Manage** opens the API settings.

## Other panels

| Panel | What it is for |
|-------|---------------|
| Next steps after module installation | Shown after the setup wizard until you have set up products, pricing and renewals. |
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

## Statistics page

**More > Statistics** shows income figures from paid WHMCS invoices of the module's products: total income for the last six months, the five best-selling products, revenue by SSL brand, orders by status, expiring certificates (expired, next 30, 31-60 and 61-90 days), the most profitable clients and the latest invoices. Amounts in other currencies are converted from the client's own currency.

## Reports page

**More > Reports** has three reports, each with filters and **Export to CSV**:

| Report | What it lists |
|--------|---------------|
| Renewal Report | Certificates by expiry date: expired in the last 30/60/90 days, or expiring in the next 30/60/90 days. Use it to follow up on renewals. |
| Datewise Sales Report | Sales of a period, with brand, product, SSL status, vendor order ID, cost and payment status. |
| Profit & Loss Report | Sales compared with the GoGetSSL cost, with gross profit and the number of certificates issued. Profit is shown only where the vendor price is known. |
