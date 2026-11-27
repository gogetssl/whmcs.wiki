# Migration from the legacy module

If you used the earlier GoGetSSL module for WHMCS (folder and module name **SSLCENTERWHMCS**), the GoGetSSL Module can take over its products, certificate orders, subscriptions and settings. After the migration your existing clients keep their services, and renewals, reissues, validation and e-mails continue in the new module. The migration takes backups first, either completes or undoes itself, and can be rolled back by you for 14 days.

![Migration page](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/migration.png)
*The Migration page: what the legacy module holds, the choices before the start, and the result of each run.*

## Before you start

- **Supported versions:** SSLCENTERWHMCS 2.0.0 or newer. The 1.x module (GGSSLWHMCS) cannot be migrated. If your legacy module is older than 2.0.0, update it to its latest version first.
- **Install the GoGetSSL Module next to the legacy module.** Do not delete or deactivate the legacy module before the migration: the migration reads its data and switches it off at the end.
- **API credentials:** if the GoGetSSL Module has no credentials yet, the migration copies them from the legacy module when it starts. The Migration page tells you which case applies.
- **Choose a quiet moment.** The run itself is fast (thousands of services take minutes), but do not configure SSL services while it runs.
- **Have the cron line ready.** After the migration, the legacy cron lines must be removed and the module's own cron line must exist (see [CRON Jobs](CRON-Jobs)).

## What is moved

| Item | What happens |
|------|-------------|
| Products | Each legacy WHMCS product is switched to the GoGetSSL Module and mapped to the matching GoGetSSL product. The WHMCS product stays the same, so client services, prices and order links do not change. |
| SSL orders | Every certificate order moves with its CSR, domains, validation methods, contacts and status. Orders still waiting for configuration can be configured in the new module. |
| Subscriptions | ACME and AutoInstall SSL subscriptions move with their domains and state. |
| AutoInstall (cPanel) | Installed certificates and open AutoInstall tasks move. Private keys of installed certificates are fetched from cPanel unless you start without them. |
| S/MIME and code signing | Their orders and details move. |
| Settings | Renewal timing and the other legacy settings are carried over, so every migrated client's due date stays where it was. |
| E-mail texts | The legacy "SSLCenter" e-mail texts are copied into the module's templates where an equivalent exists. |
| Your own hooks | Hooks written for the legacy `SSLCenter_StepThree` hook keep working (see [Customization](Customization#hooks)). |

Other SSL modules on the same WHMCS are listed but not touched.

## Products without an equivalent

Some legacy products may have no equivalent product at GoGetSSL any more. Before you can start, the Migration page lists them with their services, and you choose for each one:

- **An alternative product** - existing certificates keep working and are renewed as the new product.
- **Keep as a record only (no renewal)** - the certificate and its order details stay visible to the client and to you, but it cannot be renewed, reissued or configured, it is never invoiced for a renewal, and the product is hidden and retired.

Choose an alternative wherever you can for products with certificates **awaiting configuration**: a record can never be configured. Products without active or unconfigured certificates are kept as records without asking.

## How to run the migration

You can run it from the setup wizard (when you chose **Migrate** in step 3) or later from **Addons > GoGetSSL Module > More > Migration**.

1. Open the Migration page and read the summary: products, active services, SSL orders, subscriptions, AutoInstall tasks, and orders not configured yet.
2. Click **Download dry-run report (CSV)**. It lists what would happen to every product and service without changing anything. Check it for services that would be skipped.
3. If products without an equivalent are listed, make a choice for each one.
4. Start the migration with one of the buttons:
   - **Start migration** - the default: backup tables first, AutoInstall private keys fetched from cPanel, the legacy addon deactivated after the switch, legacy log tables included in the backup.
   - **Start without fetching cPanel keys** - when the cPanel servers cannot be reached.
   - **Start and keep the legacy addon active** - when you want to deactivate it yourself later.
5. Keep the page open while it runs. You see the states: Preparing (backups), Migrating services, Switching products and orders, Completed.
6. When it has finished, read the result: how many services were checked, and the list of services or products not migrated, with the reason.

### What happens while it runs

- The legacy module is paused for the services being moved: client actions, configuration pages, admin saves and module commands of those services wait, and the client sees a short notice. Services the run leaves on the legacy module are not affected.
- An order, renewal or upgrade paid during the run is held and runs automatically when the run ends (on the new module after the switch, on the legacy module after a rollback).
- If the run shows no progress for more than 10 minutes, it continues while the page stays open, or you can roll it back.

### If a run fails

A run either completes or is undone. Services that fail are tried once more; if any still fail, or the preparation or switch fails, the run rolls itself back at once and the legacy module carries on as before. The page then says why. Click **Download error report** and send it to GoGetSSL support: it contains the versions, the failed services with the reason and the full log, with e-mail addresses masked.

## After the migration: what to check

1. **Cron lines.** The Migration page lists the legacy cron lines to remove from the server and the module's cron line that must exist. Change your crontab accordingly.
2. **Legacy addon.** The page says whether the legacy addon was deactivated. If not, deactivate it under **System Settings > Addon Modules**.
3. **A few services.** Open two or three migrated services in the admin area and check the module tab ([Admin Service Tab](Admin-Service-Tab)): the order ID, status and validation are shown. The tab marks them as migrated.
4. **Pricing.** Open [Pricing](Pricing) and check that the migrated products have the prices you expect.
5. **Settings.** Review [Settings > SSL Certificates](Settings#ssl-certificates) (renewals) and [Settings > Automated SSL](Settings#automated-ssl).
6. **E-mails.** Open [Email Templates](Email-Templates) and check the copied texts.
7. **Your own legacy files.** The legacy module's files are not deleted. Keep them until the backups expire, in case you roll back.

## How to roll back

You can roll back a completed migration as long as its backups exist (14 days by default).

1. Open **More > Migration**.
2. In the run, click **Roll back this migration** and confirm.

Products, orders and settings are restored from the backups and the legacy addon is reactivated. Services sold on the GoGetSSL Module since the migration are kept. If the legacy module's files are no longer on the server, the data is restored but the legacy module cannot run: the page warns about this.

### Backups

- Backups are kept for 14 days, then removed automatically. The dashboard shows the date.
- **Keep backups 14 more days** extends the period.
- **Delete backups now** removes them at once; a rollback is then no longer possible.
- **Download migration log (CSV)** gives the full log of the run.

## Migrate later or not at all

- **Migrate later**: both modules stay active. New orders of products you import into the GoGetSSL Module use the new module; existing legacy services stay on the legacy module until you run the migration.
- **Skip (keep standalone)**: the legacy module keeps running untouched. You can change your decision later on the Migration page.

## Command line (large installs)

Hosting staff can run the migration from the command line in the module folder `modules/addons/GGSModule/cron`:

```bash
php -q cron.php MigrateLegacy detect
php -q cron.php MigrateLegacy dry-run --source=ggs
php -q cron.php MigrateLegacy start --source=ggs [--no-keys] [--keep-legacy-active] [--no-templates]
php -q cron.php MigrateLegacy run [--id=N]
php -q cron.php MigrateLegacy status [--id=N]
php -q cron.php MigrateLegacy rollback --id=N
```

Products without an equivalent still need a choice; make it on the Migration page first.
