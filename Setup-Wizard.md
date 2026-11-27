# Setup Wizard

The setup wizard ("Module Installation") opens the first time you go to **Addons > GoGetSSL Module**. It checks your server, asks what to do with an earlier GoGetSSL module if one is installed, connects your GoGetSSL account, lets you import the first products, and finishes the setup. When a migration was chosen, it also runs the migration before the last step. You can leave the wizard at any time and come back to it through the same menu entry.

The wizard has six steps. The **Legacy modules** step appears only when an earlier module is found, and a **Migration** step appears before **Finalization** only when you chose to migrate.

## Step 1: Welcome

![Wizard step 1: Welcome](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/wizard-1-welcome.png)
*The welcome page lists what the module does. Click Next step.*

Nothing is changed in this step. Click **Next step**.

## Step 2: Compatibility check

![Wizard step 2: Compatibility check](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/wizard-2-compatibility.png)
*Each line shows what is required, what was found and the result.*

The module checks:

| Check | What a failure means |
|-------|---------------------|
| PHP version | PHP is older than 8.1. Upgrade PHP for WHMCS and for the cron jobs. |
| WHMCS version | WHMCS is older than 8.6. |
| PHP extensions (cURL, OpenSSL, JSON, mbstring, PDO MySQL) | An extension is missing. Ask your host to install or enable it. |
| Storage folders | PHP cannot write to `modules/addons/GGSModule/storage`. The page shows a command to run on the server (as the file owner or root); run it and reload the page. |
| GoGetSSL API connection | The server cannot reach the GoGetSSL API over HTTPS. Allow outgoing connections on port 443. |

- **Passed**: fine.
- **Warning**: does not block the installation, but fix it.
- **Failed**: you cannot continue. Fix the item and reload the page.

## Step 3: Legacy modules

![Wizard step 3: Legacy modules](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/wizard-3-legacy.png)
*Shown only when an earlier module is installed: its version, products, services and orders.*

If the earlier GoGetSSL module (SSLCENTERWHMCS) is installed, the wizard shows what it holds (products, active services, SSL orders, ACME and AutoInstall subscriptions) and whether its version can be migrated. Choose one of:

- **Migrate to this module** - products, orders, subscriptions and AutoInstall certificates move to the GoGetSSL Module later in the wizard. Backups are taken first, and you can roll back for 14 days.
- **Install as a new standalone module** - the legacy module keeps running untouched; both modules work side by side.

Nothing is changed in this step. The migration itself runs after your API credentials are in place and your products are chosen. Read [Migration from the Legacy Module](Migration-from-the-Legacy-Module) before you choose.

> Versions of SSLCENTERWHMCS older than 2.0.0 cannot be migrated. Update the legacy module to its latest version first, or install the GoGetSSL Module as a standalone module.

## Step 4: API connection

![Wizard step 4: API connection](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/wizard-4-api.png)
*Enter the Partner Code and Auth Token of your GoGetSSL account.*

1. Enter your **Partner Code**.
2. Enter your **Auth Token**.
3. Click **Test Connection** to test without saving, or **Next Step** to test, save and continue.

![Wizard step 4: connected](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/wizard-4-api-connected.png)
*A successful test shows "connected" above the fields.*

Good to know:
- If you chose to migrate, the credentials of the legacy module are copied into the fields. Test and save them, or replace them.
- A saved token is never shown again. The field then shows a mask (`************`); leaving it empty keeps the saved token.
- Only your GoGetSSL account is set up here. Connecting a TheSSLStore account (for CodeGuard) is done later in **Settings > API Settings**.

## Step 5: Choose products

![Wizard step 5: Choose products](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/wizard-5-products.png)
*The product list of your GoGetSSL account. Tick products and click Import.*

This is the same list as on the [Products](Products) page.

1. Tick the products you want to sell. Use the filters (All / Imported / Not imported, and the validation type) to narrow the list.
2. Click **Import**.
3. Choose a **Product Group** (or **New Product Group** with a **Product Group Name**) and set **Import Product With % Margin**: Yes with a profit margin, or No to start at your cost and set prices yourself. Read the note about the import margin on the [Products](Products#how-to-import-products) page.

   ![Import dialog](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/products-import-dialog.png)
   *Choose the margin and the product group. "New Product Group" asks for the group name.*

4. Confirm. The products are created in WHMCS, with their configurable options for additional domains (SANs).
5. Click **Next step**.

You can skip this step and import products later on the Products page.

## Migration (only when you chose to migrate)

When **Migrate** was chosen in step 3, the wizard shows the migration page: the product choices, the start button and the progress. When the migration has completed, click **Continue**. You can also click **Migrate later**; both modules then stay active until you run the migration from **Addons > GoGetSSL Module > More > Migration**. See [Migration from the Legacy Module](Migration-from-the-Legacy-Module).

## Step 6: Finalization

![Wizard step 6: Finalization](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/wizard-6-finish.png)
*Click Finalize to complete the setup and open the dashboard.*

The page confirms that the API configuration works and how many products were imported, and lists the next steps. Click **Finalize**.

## After the wizard

The dashboard shows a **Next steps after module installation** panel until you have:

1. **Set up products** - check names and descriptions on the [Products](Products) page.
2. **Set pricing** - review the selling prices on the [Pricing](Pricing) page. Imported products can be ordered from the product group you chose, so check the prices first, or use **Hide** on the Products page until you are ready.
3. **Check renewal settings** - in [Settings > SSL Certificates](Settings#ssl-certificates) (renewals) and [Settings > Automated SSL](Settings#automated-ssl) (subscriptions).

Also add the cron line from [CRON Jobs](CRON-Jobs) if you have not done it yet.
