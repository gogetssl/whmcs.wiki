# Customization

Most resellers want the module to speak in their own voice: their wording in the client area, their branding in e-mails, maybe a tweak to an admin page, or a ticket opened automatically when an order is placed. You can do all of this without losing it on the next update, as long as you make the change in the right place.

The rule is simple: the `overrides` folders and the settings are never touched by a [module update](Updating-the-Module), while changes to the module's own files are replaced by the next update (the Module update page warns about "files changed by hand").

> **Tip** - Start with the settings and the Emails page: most "I want to change this text" requests are solved there without touching a file.

## What to change where

| You want to change | Where |
|--------------------|-------|
| E-mails to clients | The [Emails](Email-Templates) page. |
| The message shown while validating / after issue | [Settings > SSL Certificates](Settings-SSL-Certificates) (Client Messages), or per product on the [Products](Products) page. |
| Subscriber agreement links and texts | [Settings > SSL Certificates](Settings-SSL-Certificates) (Ordering And Agreement). |
| Client area texts | `modules/servers/GGSModule/langs/overrides/<language>.php` |
| Admin service tab and module button texts | `modules/servers/GGSModule/langs/admin/overrides/<language>.php` |
| Admin page texts of the addon | `modules/addons/GGSModule/overrides/langs/<language>.php` |
| Admin page templates | `modules/addons/GGSModule/overrides/templates/...` |
| Admin page styles | `modules/addons/GGSModule/overrides/assets/css/<file>.css` |
| Actions after an order is placed | A WHMCS hook, see [Hooks](#hooks). |

## Texts (language overrides)

Override files contain only the texts you change, in the same format as the module's own language file. The module reads English first, then the language of the user, then your override file for that language.

**Client area texts** - copy the keys you need from `modules/servers/GGSModule/langs/english.php` into `modules/servers/GGSModule/langs/overrides/english.php` (create the folder if needed). The keys are nested groups, for example:

```php
<?php
$_LANG['serverCA']['home']['sslConfigManual'] = 'Manual installation';
$_LANG['clientPages']['certificatesTitle']    = 'My certificates';
```

**Admin service tab texts** - same idea in `modules/servers/GGSModule/langs/admin/overrides/english.php`:

```php
<?php
$_LANG['button_sync_certificate'] = 'Refresh from GoGetSSL';
```

**Admin pages of the addon** - flat keys from `modules/addons/GGSModule/langs/english.php` into `modules/addons/GGSModule/overrides/langs/english.php`:

```php
<?php
$_LANG['admin.menu.certificateLog'] = 'Certificate history';
```

Use the file name of the WHMCS language (`english.php`, `german.php`, `french.php` ...). See [Translations](Translations) for adding a language.

## Admin templates

The admin pages are plain Smarty templates under `modules/addons/GGSModule/resources/templates/admin/`. To change one:

1. Copy the file to the same path under `modules/addons/GGSModule/overrides/templates/`. For example `resources/templates/admin/home/index.tpl` becomes `overrides/templates/admin/home/index.tpl`.
2. Edit the copy. The module uses your copy instead of its own.

After an update, compare your copy with the module's new version: a template you override does not receive the module's later changes.

## Admin styles

The admin stylesheet is built from the files in `modules/addons/GGSModule/resources/assets/css/` (for example `theme.css`, `pages.css`, `dashboard.css`). Put a file with the **same name** in `modules/addons/GGSModule/overrides/assets/css/` and it is used instead of the module's file. Start from a copy of the original. The module's classes start with `mod-` inside `#mod-root`.

## Client area templates

The client area templates are in `modules/servers/GGSModule/templates/client/`. They have no override folder: changes there are replaced by the next update. Prefer the texts, messages and settings above. If you must change a client template, keep a copy and re-apply it after each update.

## Hooks

When the client (or a plugin) completes the configuration of an SSL certificate and the order is placed at GoGetSSL, the module runs two WHMCS hooks with the same parameters:

| Hook | Use |
|------|-----|
| `GGSModule_OrderPlaced` | The module's own hook. Use it for new code. |
| `SSLCenter_StepThree` | The hook name of the legacy GoGetSSL module (SSLCENTERWHMCS). Hooks you wrote for the legacy module keep working after the [migration](Migration-from-the-Legacy-Module). |

Parameters:

| Key | Content |
|-----|---------|
| `serviceid` | WHMCS service ID. |
| `userid` | WHMCS client ID. |
| `api_ssl_order` | The answer of GoGetSSL to the order. |
| `order_details` | The order data sent to GoGetSSL (CSR, domains, validation, contacts). |

Example, in a file in `includes/hooks/` of your WHMCS:

```php
<?php
add_hook('GGSModule_OrderPlaced', 1, function (array $vars) {
    logActivity('SSL order placed for service #' . (int) $vars['serviceid']);
});
```

The module also uses the usual WHMCS hooks for its own work (invoice paid, cart checks, client area sidebar, cron). Your hooks on those WHMCS events run as usual.

## E-mails through WHMCS

Because the module's e-mails are WHMCS e-mail templates ("GoGetSSL Module - ..."), WHMCS e-mail hooks such as `EmailPreSend` see them too, with the template name in `messagename`.

## Related pages

- [Translations](Translations)
- [Email Templates](Email-Templates)
- [Updating the Module](Updating-the-Module)
