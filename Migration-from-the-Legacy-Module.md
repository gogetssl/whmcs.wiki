# Migration from the legacy module

If you used the earlier GoGetSSL module for WHMCS (folder and module name **SSLCENTERWHMCS**), the GoGetSSL Module can take over its products, certificate orders, subscriptions and settings. Your clients keep their services, and renewals, reissues, validation and e-mails simply continue in the new module. The migration takes backups first, either completes or undoes itself, and you can roll it back for 14 days.

![Migration page](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/migration.png)
*The Migration page: the start panel on top, the five steps of a run, and the result of each run.*

## Before you start

- **Supported versions:** SSLCENTERWHMCS 2.0.0 or newer. The 1.x module (GGSSLWHMCS) cannot be migrated. Update an older legacy module to its latest version first.
- **Install the GoGetSSL Module next to the legacy module.** Do not delete or deactivate the legacy module: the migration reads its data and switches it off at the end.
- **API credentials:** if the GoGetSSL Module has none yet, the migration copies them from the legacy module. The page tells you which case applies.
- **Choose a quiet moment.** The run is fast (thousands of services take minutes), but don't configure SSL services while it runs.
- **Cron line.** In most cases there is nothing to add, because the module runs its jobs from the WHMCS cron. Only when that cron cannot start them does the page ask for one line ([CRON Jobs](CRON-Jobs)).

> **Tip** Download the **Preview report (CSV)** first. It shows what would happen to every product and service without changing anything.

## What is moved

| Item | What happens |
|------|-------------|
| Products | Each legacy WHMCS product is switched to the GoGetSSL Module and mapped to the matching GoGetSSL product. The WHMCS product stays the same, so services, prices and order links do not change. |
| SSL orders | Every order moves with its CSR, domains, validation methods, contacts and status. Orders awaiting configuration can be configured in the new module. |
| Subscriptions | ACME and AutoInstall SSL subscriptions move with their domains and state. |
| AutoInstall (cPanel) | Installed certificates and open AutoInstall tasks move. Private keys of installed certificates are fetched from cPanel unless you start without them. |
| S/MIME and code signing | Their orders and details move. |
| Settings | Renewal timing and other legacy settings are carried over, so every client's due date stays where it was. |
| E-mail texts | Legacy "SSLCenter" e-mail texts are copied into the module's templates where an equivalent exists. |
| Your own hooks | Hooks for the legacy `SSLCenter_StepThree` hook keep working (see [Customization](Customization#hooks)). |

Other SSL modules on the same WHMCS are listed but not touched.

## Products without an equivalent

Some legacy products may no longer exist at GoGetSSL. The Migration page lists them with their services, and you choose for each:

- **An alternative product** - existing certificates keep working and renew as the new product.
- **Keep as a record only (no renewal)** - the certificate and its details stay visible to the client and to you, but it cannot be renewed, reissued or configured, it is never invoiced for a renewal, and the product is hidden and retired.

> **Watch out** Choose an alternative wherever products have certificates **awaiting configuration**: a record can never be configured. Products without active or unconfigured certificates are kept as records without asking.

## How to run the migration

Run it from the setup wizard (when you chose **Migrate**) or later from **Addons > GoGetSSL Module > More > Migration**.

The page starts with what the move means for your clients and the **Start migration** button. Below it, five steps show what a run does, and two short lists show what stays the same and what happens if something goes wrong. The counts and technical details are folded under **What will be moved**, older runs under **Earlier runs**.

1. If the page shows "N legacy products have no equivalent", click **Choose below** and make a choice for each of them (see above). The migration cannot start before that.
2. Click **Preview report (CSV)** and check it for services that would be skipped. It changes nothing.
3. Click **Start migration** and confirm. This is the default: backups first, the legacy addon deactivated after the switch.
   The rare variants are under **More options**:
   - **Start and keep the legacy addon active** - the legacy module stays on after the move; turn it off later under **System Settings > Addon Modules**.
   - **Skip (keep standalone)** - nothing is moved; both modules run side by side and you can still migrate later.
4. Keep the page open. The five steps light up as the run goes:
   1. **Pause the old module** - its crons, hooks and buttons stop, so nothing changes during the move.
   2. **Back up** - its tables and every WHMCS row the move changes; kept 14 days. You do not need to make a backup yourself.
   3. **Move services** - products, orders and subscriptions.
   4. **Switch and check** - orders placed meanwhile are added, then every service is checked.
   5. **Turn off the old module** - its tables stay, so you can roll back.
5. Read the result: how many services were checked, and anything not migrated, with the reason. If your server needs a cron line, the page shows it as **One thing left**. Otherwise it says **Cron jobs: nothing to add**.

### While it runs

- The legacy module pauses for the services being moved: client actions, configuration pages, admin saves and module commands wait, and the client sees a short notice. Other services are not affected.
- An order, renewal or upgrade paid during the run is held and processed when the run ends (on the new module after the switch, on the legacy module after a rollback).
- If the run shows no progress for more than 10 minutes, it continues while the page stays open, or you can roll it back.

### If a run fails

A run either completes or is undone. Failed services are tried once more; if any still fail, or the preparation or switch fails, the run rolls back at once and the legacy module carries on. Click **Download error report** and send it to GoGetSSL support: it has the versions, the failed services with the reason and the full log, with e-mail addresses masked.

## After the migration: what to check

1. **Cron lines.** The page says whether to add the module's line. The legacy module's cron scripts stop by themselves once no service is left on it, so you can remove their lines at any time after that. If some services stayed on the legacy module, keep its lines.
2. **Legacy addon.** If it was not deactivated, do it under **System Settings > Addon Modules**.
3. **A few services.** Open two or three migrated services and check the [Admin Service Tab](Admin-Service-Tab): order ID, status, validation, and the "Migrated" mark.
4. **Pricing.** Check the migrated products on [Pricing](Pricing).
5. **Settings.** Review [SSL Renewals](Settings-SSL-Renewals) and [Automated SSL](Settings-Automated-SSL).
6. **E-mails.** Check the copied texts on [Email Templates](Email-Templates).
7. **Legacy files.** They are not deleted. Keep them as long as you may want to roll back.

## How to roll back

Open **More > Migration**, click **Roll back this migration** in the run and confirm. This works while both are true:

- the backups exist (14 days by default);
- the module has taken no new order or renewal since the migration. The legacy module would not know these paid certificates, so the page then shows the reason instead of the button.

> **Tip** Check a few migrated services right after the migration. Once the first new order or renewal arrives, you cannot go back.

Products, orders and settings are restored and the legacy addon is reactivated. If the legacy files are gone, the data is restored but the legacy module cannot run: the page warns about this.

**Backups:** kept for 14 days, then removed automatically (the dashboard shows the date). **Keep backups 14 more days** extends them (a new order or renewal still ends the rollback), **Delete backups now** removes them (no rollback afterwards), **Download migration log (CSV)** gives the full log.

## Migrate later or not at all

- **Migrate later:** both modules stay active. New orders of products you import into the GoGetSSL Module use it; legacy services stay on the legacy module until you migrate.
- **Skip (keep standalone):** the legacy module keeps running untouched. You can change your mind on the Migration page.

## Command line (large installs)

From `modules/addons/GGSModule/cron`:

```bash
php -q cron.php MigrateLegacy detect
php -q cron.php MigrateLegacy dry-run --source=ggs
php -q cron.php MigrateLegacy start --source=ggs [--no-keys] [--keep-legacy-active] [--no-templates]
php -q cron.php MigrateLegacy run [--id=N]
php -q cron.php MigrateLegacy status [--id=N]
php -q cron.php MigrateLegacy rollback --id=N
```

Products without an equivalent still need a choice on the Migration page first.

## Related pages

- [Setup Wizard](Setup-Wizard)
- [Best Practices](Best-Practices)
