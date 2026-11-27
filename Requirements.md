# Requirements

This page lists what your server and your WHMCS installation need before you install the GoGetSSL Module. The setup wizard checks most of these points for you (see [Setup Wizard](Setup-Wizard), step 2), but it is quicker to confirm them before you upload the files.

## Server and WHMCS

| Requirement | Minimum | Notes |
|-------------|---------|-------|
| WHMCS | 8.6 | Older versions are refused by the compatibility check. |
| PHP | 8.1 | Applies to the web server **and** to the PHP binary that runs your cron jobs. A common mistake is a web server on PHP 8.2 and a cron line that calls an old `php` binary. |
| PHP extension cURL | required | All requests to the GoGetSSL API. |
| PHP extension OpenSSL | required | CSR and private key generation, certificate checks. |
| PHP extension JSON | required | API requests. |
| PHP extension mbstring | required | |
| PHP extension PDO MySQL | required | Database access. |
| Outgoing HTTPS (port 443) | required | The server must reach the GoGetSSL API. Firewalls that block outgoing connections are the most common reason for a failed connection test. |
| Writable storage folder | required | PHP must be able to write to `modules/addons/GGSModule/storage` and `storage/app`. |
| Cron | strongly recommended | One cron line every 5 minutes (see [CRON Jobs](CRON-Jobs)). Without it the module tries to start its jobs from the WHMCS cron. |

## GoGetSSL account

- An active GoGetSSL reseller account with API access.
- The **Partner Code** and **Auth Token** of that account. You enter them in the setup wizard or in **Settings > API Settings**.
- Enough balance (or credit) on the account. The module buys the certificate as soon as WHMCS creates the service; if the balance is too low, GoGetSSL refuses the order. See [Settings](Settings#finance-settings) for the low balance warning.

## Optional, for specific features

| Feature | What it needs |
|---------|---------------|
| [AutoInstall SSL](AutoInstall-SSL) on cPanel | Your clients' hosting on cPanel/WHM servers that are set up as servers in WHMCS (with an API token or password). By default the WHM server must have a valid certificate for its host name. |
| One-click [update](Updating-the-Module) | Writable module folders, a Linux server (not Windows), the site able to reach itself over HTTP(S), and OPcache that rechecks files. The Module update page tells you which of these is missing. |
| LEI company register search | An OpenCorporates API token (optional; GLEIF search works without it). |
| CodeGuard | A TheSSLStore account connected in **Settings > API Settings** (see [Other Products](Other-Products#cross-vendor-products-codeguard)). |

## Web server note (nginx)

The module refuses direct web requests to its PHP files. On Apache this is done by the `.htaccess` files in the module folders. nginx ignores `.htaccess`, so add a rule like this to your WHMCS site configuration:

```nginx
location ~ ^/modules/(addons|servers)/GGSModule/(?!.*resources/build/(css|js|components)\.php$).*\.php$ { deny all; }
```

The exception for `resources/build/css.php`, `js.php` and `components.php` is needed: these files build the module's stylesheets and scripts.
