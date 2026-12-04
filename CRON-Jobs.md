# CRON jobs

The module does most of its work in the background: it reads order status changes from GoGetSSL, delivers issued certificates, creates renewal invoices, updates prices and runs AutoInstall. All of it is started by **one cron line** that runs every 5 minutes; each job then runs only when it is due, according to **Settings > CRON Settings**.

If the cron does not run, clients wait for their certificates and renewals are not invoiced. So when something "does not happen", check the cron first.

![CRON Settings](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/settings-cron.png)
*The live panel ("Cron is running"), the one cron line to copy, and the frequency of each job.*

## Recommended setup

- Add the module's **own cron line**, every 5 minutes, run as the owner of the WHMCS files, with PHP 8.1 or newer. It works independently of how often the WHMCS cron runs.
- Keep the default frequencies: order status sync every 5 minutes, prices daily, renewals daily.
- Never set **Renewals, reminders and expiry** to "never" while renewal invoices are created automatically.

## How to add the cron line

1. Open **Settings > CRON Settings** and click **Copy** next to the line under **One cron line for the whole module**. It looks like this (with your WHMCS path):

   ```
   */5 * * * * php -q /home/example/public_html/modules/addons/GGSModule/cron/cron.php RunAll
   ```

2. Add it to the crontab of the user that owns the WHMCS files (in cPanel: **Cron Jobs**; on a shell: `crontab -e`).
3. Make sure `php` in that line is PHP 8.1 or newer. If your server has several PHP versions, use the full path of the right binary (for example `/usr/local/bin/php` or `/opt/cpanel/ea-php82/root/usr/bin/php`).
4. Wait 5 minutes and reload CRON Settings. The panel should say **Cron is running** and "Started by your own cron line".

> **Watch out** - Run the cron as the user that owns the WHMCS files. Running it as root can create files that the web server cannot write later.

## The jobs

| Job | What it does | Frequency |
|-----|-------------|-----------|
| **Order status sync** | Asks GoGetSSL which orders changed since the last run (issued, renewed, reissued, expired, cancelled, revoked) and updates only those services: stores and sends issued certificates, sets the dates. | Every 5 minutes (default; 5 minutes to 1 day, or never) |
| **Prices and catalogue update** | Reads the GoGetSSL catalogue and prices, refreshes product settings, announcements and your account manager details, updates the prices of products with Auto on, checks for prices below cost, and records catalogue changes. | Every day (default and recommended; also week, month, never) |
| **Renewals, reminders and expiry** | Expiry and reissue reminder e-mails, automatic renewal invoices, subscription invoices, and the cancellation of unpaid subscriptions before they renew. Do not disable it if you bill renewals automatically. | Every day (default) |
| **Validation details** | Reads every open certificate order again for what the order status sync does not report: the validation status of each domain and, for OV and EV certificates, the status of the organization validation. Clients and admins then see current validation details on the order. | Every 12 hours (default and recommended; also 6 hours, 1 day, never) |
| **AutoInstall queue (cPanel)** | Validation, installation, renewal and automatic reissue of AutoInstall certificates. | Every time the cron line runs (every 5 minutes) |

Each time the line runs, the module also:
- looks for a new module release once a day (see [Updating the Module](Updating-the-Module));
- reads your GoGetSSL balance once an hour for the low balance warning;
- removes expired migration backups and old log rows.

Each job block on CRON Settings shows its state (**Healthy**, **Failing** with "details in the module log", or **Not run yet**), its last run, and the command to run it now. The dashboard's **System health** and **Needs your attention** panels show the same.

## Without your own cron line

If you do not add the line, the module starts its jobs from the **WHMCS cron** where the server allows it. The panel then says "Started by the WHMCS cron". This does not work, and the panel tells you why, when:

| Panel message | Cause | Fix |
|---------------|-------|-----|
| The WHMCS cron does not seem to run every 5 minutes | Your WHMCS cron runs less often, so orders are updated late. | Add the module's line. |
| exec() is disabled on this server | The WHMCS cron cannot start the jobs in the background. | Add the module's line. |
| Windows server | The WHMCS cron cannot start the jobs. | Schedule the command in the Windows Task Scheduler. |
| The jobs last ran at ... / No job has run yet | Neither cron runs. | Check that the WHMCS cron runs (System Settings > Automation Settings) or add the module's line. |

We recommend the module's own line in every case.

## How to run a job by hand

To test a job or schedule it separately, run it on the server from the WHMCS folder:

```bash
php -q modules/addons/GGSModule/cron/cron.php SSLCertificates
php -q modules/addons/GGSModule/cron/cron.php ProductPricingUpdate
php -q modules/addons/GGSModule/cron/cron.php RenewalNotifyCertificate
php -q modules/addons/GGSModule/cron/cron.php OrderDetails
php -q modules/addons/GGSModule/cron/cron.php SSLAutoInstall
```

`RunAll` starts all jobs; each one runs only if it is due. Add `--force` to run them regardless of their schedule:

```bash
php -q modules/addons/GGSModule/cron/cron.php RunAll --force
```

The script runs from the command line only; a web request to it is refused.

## Good to know

- While a module update swaps the module folders (a few seconds), jobs do not start; they run on the next start.
- After a [migration](Migration-from-the-Legacy-Module), remove the cron lines of the legacy module. The Migration page lists them.
- The frequencies are changed in [Settings > CRON](Settings-CRON).

## Related pages

- [Troubleshooting: Setup and Cron](Troubleshooting-Setup-and-Cron)
- [Settings > CRON](Settings-CRON)
- [Dashboard](Dashboard)
