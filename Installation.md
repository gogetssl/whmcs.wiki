# Installation

The GoGetSSL Module ships as one ZIP file with two folders: the addon module (admin pages, settings, scheduled jobs) and the server module (the provisioning module your WHMCS products use). You upload both, activate the addon in WHMCS, give your administrator roles access, and then finish the setup in the [Setup Wizard](Setup-Wizard). The whole installation takes about ten minutes.

Before you start, check the [Requirements](Requirements).

## How to download the module

1. Download the latest ZIP: [GoGetSSL_Module_2.0.4.zip](https://ggssl.com/cdn/releases/ggsmodule/GoGetSSL_Module_2.0.4.zip). The same file is attached to each release on [GitHub](https://github.com/gogetssl/whmcs-module/releases).
2. Unpack it on your computer. You get a `modules` folder with:
   - `modules/addons/GGSModule`
   - `modules/servers/GGSModule`

## How to upload the files

1. Connect to your WHMCS server (SFTP, SSH or the file manager of your hosting panel).
2. Upload `modules/addons/GGSModule` into the `modules/addons/` folder of your WHMCS.
3. Upload `modules/servers/GGSModule` into the `modules/servers/` folder of your WHMCS.
4. Make sure the files belong to the user PHP runs as, and that PHP can write to `modules/addons/GGSModule/storage`. If the compatibility check later reports "Storage folders", it shows the exact command to fix the permissions.

> **Both folders are needed.** The addon alone shows the admin pages but your products cannot provision certificates; the server module alone has no settings and no scheduled jobs.

> **Upgrading from version 1.3.x or older?** Those versions used the lowercase folder `ggsmodule`. Delete `modules/addons/ggsmodule` and `modules/servers/ggsmodule` **before** you upload the new folders. PHP treats `GGSModule` and `ggsmodule` as the same name, and while both are present WHMCS stops with a "Cannot redeclare" error. Your data is in the database, not in those folders.

## How to activate the addon

1. In WHMCS go to **System Settings > Addon Modules** (WHMCS 8: **Setup > Addon Modules**).
2. Find **GoGetSSL Module** and click **Activate**.
3. Click **Configure** next to it.
4. Under **Access Control**, tick every administrator role that should use the module (at least your own role).
5. Click **Save Changes**.

The module creates its database tables on activation. Deactivating the addon later does **not** delete your data.

## How to open the module

Go to **Addons > GoGetSSL Module**. The first time, the module opens the [Setup Wizard](Setup-Wizard). After the wizard is finished, the same menu entry opens the [Dashboard](Dashboard).

The admin pages have their own menu: Dashboard, Products, Pricing, Certificate Log, Emails, Settings, and under **More**: Import, Statistics, Reports, Markups, Automation Queue, Migration and Logs.

## Permissions inside the module

| What | Who can do it |
|------|---------------|
| Open the module | Administrator roles ticked under Access Control. |
| Open the Emails page | Roles with the WHMCS permission "View Email Templates". Editing needs "Create/Edit Email Templates", managing languages needs "Manage Email Template Languages". |
| Install or roll back a module update | Only the WHMCS role "Full Administrator". |
| Turn on the WHMCS Module Log from the module | Roles that may change that setting in WHMCS. |

## The server module

You do not activate the server module separately. When you import products on the [Products](Products) page, the module creates WHMCS products with **GoGetSSL Module** as their module (Products/Services > your product > Module Settings). You never need to pick it by hand, and you should not change the module settings of an imported product in WHMCS: edit the product on the module's Products page instead.

## Schedule the cron job

Add the module's cron line (every 5 minutes) as described in [CRON Jobs](CRON-Jobs). The setup works without it, but order status updates, renewals and price updates depend on the scheduled jobs.

## Next step

Continue with the [Setup Wizard](Setup-Wizard). If an earlier GoGetSSL module (SSLCENTERWHMCS) is installed, read [Migration from the Legacy Module](Migration-from-the-Legacy-Module) first.
