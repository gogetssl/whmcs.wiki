# Setup Wizard

The setup wizard ("Module Installation") gets you from an installed module to a connected account with your first products, without hunting through settings. It opens the first time you go to **Addons > GoGetSSL Module**. You can leave at any time and come back through the same menu entry.

The wizard has five steps: Welcome, Compatibility check, API connection, Choose products and Finalization. When an earlier GoGetSSL module is found, a **Legacy modules** step is added after the compatibility check (six steps). If you choose to migrate, a **Migration** step comes before **Finalization** (seven steps).

## Step 1: Welcome

![Wizard step 1: Welcome](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/wizard-1-welcome.png)
*The welcome page lists what the module does.*

Nothing is changed here. Click **Next step**.

## Step 2: Compatibility check

![Wizard step 2: Compatibility check](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/wizard-2-compatibility.png)
*Each line shows what is required, what was found and the result.*

| Check | What a failure means |
|-------|---------------------|
| PHP version | PHP is older than 8.1. Upgrade PHP for WHMCS and for the cron. |
| WHMCS version | WHMCS is older than 8.6. |
| PHP extensions (cURL, OpenSSL, JSON, mbstring, PDO MySQL) | An extension is missing. Ask your host to enable it. |
| Storage folders | PHP cannot write to `modules/addons/GGSModule/storage`. The page shows a command to run on the server (as the file owner or root); run it and reload. |
| GoGetSSL API connection | Your server cannot reach the GoGetSSL API over HTTPS. Allow outgoing connections on port 443. |

**Passed** is fine. **Warning** does not block you, but fix it. **Failed** stops the wizard: fix the item and reload.

## Step 3: Legacy modules

![Wizard step 3: Legacy modules](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/wizard-3-legacy.png)
*Shown only when an earlier module is installed: its version, products, services and orders.*

If the earlier GoGetSSL module (SSLCENTERWHMCS) is installed, the wizard shows what it holds and whether its version can be migrated. Choose:

- **Migrate to this module** - products, orders, subscriptions and AutoInstall certificates move over later in the wizard. Backups are taken first, and you can roll back for 14 days, as long as the module has taken no new order or renewal.
- **Install as a new standalone module** - the legacy module keeps running untouched, side by side.

Nothing changes in this step. Read [Migration from the Legacy Module](Migration-from-the-Legacy-Module) before you choose.

> **Watch out** SSLCENTERWHMCS versions older than 2.0.0 cannot be migrated. Update the legacy module first, or install standalone.

## Step 4: API connection

![Wizard step 4: API connection](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/wizard-4-api.png)
*Enter the Partner Code and Auth Token of your GoGetSSL account.*

1. Enter your **Partner Code** and **Auth Token**.
2. Click **Test Connection** to test without saving, or **Next Step** to test, save and continue.

![Wizard step 4: connected](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/wizard-4-api-connected.png)
*A successful test shows "connected" above the fields.*

Good to know:
- If you chose to migrate, the legacy module's credentials are copied into the fields. Test and save them, or replace them.
- A saved token is never shown again; the field shows `************`. Leaving it empty keeps the saved token.
- A TheSSLStore account (for CodeGuard) is connected later in [Settings > API Settings](Settings-API).

## Step 5: Choose products

![Wizard step 5: Choose products](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/wizard-5-products.png)
*The product list of your GoGetSSL account.*

This is the same list as on the [Products](Products) page.

1. Tick the products you want to sell. Filters help: All / Imported / Not imported, and the validation type.
2. Click **Import**, choose a **Product Group** (or **New Product Group** with a name) and set **Import Product With % Margin**.

   ![Import dialog](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/products-import-dialog.png)
   *Choose the margin and the product group.*

3. Confirm, then click **Next step**.

> **Tip** Import only a few products now and set your pricing rule before you add more. The import margin is used only once; see [Products](Products#how-to-import-products).

You can skip this step and import later. If you ticked products but did not import them, **Next step** asks first: import them now with a product group and prices, or continue without them.

## Migration (only when you chose to migrate)

The wizard shows the migration page: product choices, the start button and the progress. When it has completed, click **Continue**. **Migrate later** keeps both modules active until you run it from **More > Migration**.

## Step 6: Finalization

![Wizard step 6: Finalization](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/wizard-6-finish.png)
*Click Finalize to complete the setup and open the dashboard.*

The page confirms the API connection and how many products were imported. Click **Finalize**.

## After the wizard

The dashboard shows **Next steps after module installation** until you have:

1. **Set up products** - names and descriptions on [Products](Products).
2. **Set pricing** - on [Pricing](Pricing). Imported products can be ordered right away, so check prices first or **Hide** them.
3. **Check renewal settings** - [SSL Renewals](Settings-SSL-Renewals) and [Automated SSL](Settings-Automated-SSL).

Then add the cron line ([CRON Jobs](CRON-Jobs)) and run a test order ([Quick Start](Quick-Start#step-8-place-one-real-test-order-5-min-plus-validation-time)).
