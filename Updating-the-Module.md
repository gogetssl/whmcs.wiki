# Updating the module

Updates bring fixes, new products and changes from the certificate authorities, so it pays to stay current. The module makes this easy: it checks once a day whether a new release exists and can install it with one click: it downloads the release, verifies its signature and every file, backs up the running version, swaps the module folders, upgrades the database and checks that the new version starts. If it does not start, the previous version is put back by itself. Where the server does not allow an automatic update, the page explains why and you update by hand. Your settings, products and orders are in the database and are kept in both cases.

![Module update page](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/module-update.png)
*Installed and newest version, the release notes, the server checks and the Install button.*

> **Tip** - Read the release notes, install updates when you can watch the result (not right before a weekend), and keep your own changes in the `overrides` folders (see [Customization](Customization)) so an update never removes them.

## Where to find it

When a new version exists, the dashboard shows "Version X of the module is available" with **Review and install**. That link opens the **Module update** page. The page shows:

- **Installed version**, **Newest release** with its **Release notes**, and **Last checked** (with **Check now**);
- **Server checks** (see below);
- the **Install version X** button (only for the WHMCS role Full Administrator);
- **Previous version** with the rollback button, when a backup exists;
- **Update history**.

Releases come from the GitHub releases of [gogetssl/whmcs](https://github.com/gogetssl/whmcs/releases), with a copy on the GoGetSSL CDN as a fallback.

## Server checks

| Check | What a failure means |
|-------|---------------------|
| Release signature can be verified / Release verified | Every release is signed. The module installs only a release whose signature matches the keys built into it, and checks every file against the signed list. |
| Release can be installed automatically | The release allows a one-click install. |
| PHP version, WHMCS version, PHP extensions | The new version's requirements. |
| Operating system | Windows servers cannot swap folders in use: update by hand. |
| Module folders writable | PHP must be able to write to both module folders and to `modules/`. |
| Module folders on one disk | The folders are swapped by renaming, which needs one disk. |
| Free disk space | Room for the download and the backup. |
| OPcache | OPcache that never rechecks files would keep the old code: ask your host to restart PHP after a manual update. |
| No other update running | |
| Server can check the new version | The server must be able to open one file of the module through your WHMCS address, to test the new version before it is kept. See below. |
| No files changed by hand | Files you changed in the module folders will be replaced. Only a warning: keep your changes in the `overrides` folders (see [Customization](Customization)). |

### When "Server can check the new version" fails

Before an update is kept, the server opens `modules/addons/GGSModule/update-health.php` on your WHMCS address (the System URL in **System Settings > General Settings**). It loads the new version through the web server, and if that fails the update is undone at once. The file answers only to a one-time code that the update creates, so it is safe to let through.

The check fails when:

- **the whole site is behind a password** (HTTP 401) or **a firewall or bot check blocks the request** (HTTP 403). Let this one file through for requests that come from the server itself. Protecting only the admin area is fine: the check does not open it.
- **the server cannot reach its own address** (no answer): for example a firewall that blocks the server's own public IP, or a System URL that does not resolve on the server.

The page shows the exact address and the error. Until it is fixed, update from the command line ([Command line](#command-line)): it runs the same test with a separate PHP process.

## How to install an update

1. Read the release notes.
2. Check that all server checks pass.
3. Click **Install version X** and confirm. Keep the page open.
4. The three steps run one after the other:
   - **Download and verify the release**
   - **Back up the running version** (the last 3 backups are kept)
   - **Install, upgrade and check** - the module folders are swapped by renaming (never by copying), the database is upgraded, and every PHP file and the module start are checked in a separate request.
5. The page says "The module was updated to version X". The administrators also get an e-mail, and the update is written to the activity log.

The module stays usable until the last step, which takes a few seconds. The module's scheduled jobs and an update never run at the same time. If the database upgrade takes longer, the update waits for it. A failed update is undone and written to the activity log.

## How to roll back

Under **Previous version**, click **Roll back to X** and confirm. The files of the previous version are put back and checked like after an update; settings and data stay as they are. A rollback is not offered when the newer version changed the database in a way the older one cannot work with.

> **Watch out** - Version 2.15.0 cannot go back to a version before 2.15.0: the rollback is undone and 2.15.0 stays. Update to 2.15.1 first, then roll back.

## Manual update

Use it when the page says an automatic update is not possible.

1. Download the ZIP from the link on the Module update page, or from the [releases](https://github.com/gogetssl/whmcs/releases) (current: [GoGetSSL_Module_2.15.1.zip](https://ggssl.com/cdn/releases/ggsmodule/GoGetSSL_Module_2.15.1.zip)).
2. Make a backup of `modules/addons/GGSModule` and `modules/servers/GGSModule`, including your `overrides` folders.
3. Upload the new `modules/addons/GGSModule` and `modules/servers/GGSModule` over the old ones.
4. Put your `overrides` folders back if they were replaced.
5. Open the module in WHMCS. WHMCS runs the module's database upgrade by itself when the version changes; you do not need to deactivate and activate the addon.
6. If pages show errors, ask your host to restart PHP (OPcache).

> Files are not deleted by an upload. When release notes say a file was removed for security reasons, delete it by hand.

## Command line

Hosting staff can update from the server, from the WHMCS folder:

```bash
php modules/addons/GGSModule/cron/cron.php ModuleUpdate             # check and show the newest release
php modules/addons/GGSModule/cron/cron.php ModuleUpdate --install   # download, verify, back up and install it
php modules/addons/GGSModule/cron/cron.php ModuleUpdate --rollback  # put the previous version back
```

The command checks the new version itself, like the page.

## If an update stopped half way

If the server died during the swap and the module is missing, run:

```bash
php modules/.ggsmodule-update/recover.php
```

(from the WHMCS folder). The module also repairs this by itself on a later page load. The Module update page shows the exact path.

## Upgrading from version 1.x

Versions before 1.4.0 used the folder `ggsmodule` (lowercase). Delete those folders before uploading `GGSModule`, then activate the module under its new name in **System Settings > Addon Modules**; products, settings and credentials are moved over. See [Installation](Installation). Since 2.0.0 the module's admin pages use their own styles and URLs (`mod-page`, `mod-action`): bookmarks of admin pages made before 2.0.0 open the dashboard, and template or CSS changes from earlier versions must be checked against the new names.

## Related pages

- [Troubleshooting: AutoInstall and Updates](Troubleshooting-AutoInstall-and-Updates#updates)
- [Customization](Customization)
- [Installation](Installation)
