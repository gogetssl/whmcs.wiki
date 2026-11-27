# Quick Start: sell your first certificate

This page takes you from an empty WHMCS to a certificate your clients can buy, in about 15–20 minutes of work. Each step links to the page with the details, but you don't need to read those to finish.

**Before you start:** check you have PHP 8.1+, WHMCS 8.6+, SSH or FTP access to the server, and your GoGetSSL **Partner Code** and **Auth Token**. See [Requirements](Requirements).

> **If you are moving from the old GoGetSSL module (SSLCENTERWHMCS)**, follow [Migration from the Legacy Module](Migration-from-the-Legacy-Module) instead: it keeps your existing products and clients.

## Step 1. Install and activate (5 min)

1. Download the module ZIP and upload both folders: `modules/addons/GGSModule` and `modules/servers/GGSModule`.
2. In WHMCS, **System Settings > Addon Modules**: activate **GoGetSSL Module**, click **Configure**, and give your administrator role access.

Details: [Installation](Installation).

## Step 2. Connect your GoGetSSL account (2 min)

Open **Addons > GoGetSSL Module**. The setup wizard checks your server, then asks for the Partner Code and Auth Token. Click **Test Connection**; when it says "connected", continue.

![API connected](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/wizard-4-api-connected.png)
*A successful test shows "connected".*

Details: [Setup Wizard](Setup-Wizard).

## Step 3. Decide your margin before you import (3 min)

This is the step people skip, and it is the one that costs money.

The margin you type in the Import dialog prices the products **only once**. From the next daily price update onwards, every imported product is repriced from your cost plus the **Default margin** in **Settings > Finance** (unless you give a product its own margin). **When the Default margin is empty, it counts as 0%**, so after the first update your products sell at cost.

So, before you import, open **Settings > Finance** (you can leave the wizard and come back) and set:

| Setting | Recommended starting point | Why |
|---------|---------------------------|-----|
| Default margin | the margin you want, for example 30–50% | Used by the daily price update for every product. |
| Minimum profit per certificate | for example 5 (USD) | 30% of a 6 USD certificate is only 1.80; this keeps cheap DV certificates worth selling. |
| Price rounding | up to .99 or .95 | Prices like 13.99 look deliberate; rounding only ever goes up. |

These numbers are suggestions, not defaults; choose what fits your market. Details: [Pricing Strategy](Pricing-Strategy).

## Step 4. Import two or three products (3 min)

Back in the wizard (or on the **Products** page), tick a few products to start with. A good first set is one cheap DV certificate, one wildcard and one multi-domain certificate. Then click **Import**.

![Import dialog](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/products-import-dialog.png)
*Choose a product group and the margin. Use the same margin as your Default margin.*

> **Tip:** imported products can be ordered at once. Import them into a **new product group** that is not linked from your website yet, or hide them, until you have checked the prices.

Details: [Products](Products).

## Step 5. Check your prices (2 min)

Open the **Pricing** page and look at each product's prices for 1, 2 and 3 years.

- A **red** price is below your cost: fix it before you go live.
- An **empty** price hides that billing period from the order form.
- Keep **Auto** ticked if you want the module to follow GoGetSSL's cost changes for you.

![Pricing page](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/pricing.png)

Details: [Pricing](Pricing).

## Step 6. Add the cron line (2 min)

Add this line to the crontab of the user that owns the WHMCS files (change the path to yours):

```
*/5 * * * * php -q /path/to/whmcs/modules/addons/GGSModule/cron/cron.php RunAll
```

It delivers issued certificates, sends renewal invoices and updates prices. After 5–10 minutes the dashboard should no longer report "A task has never run".

Details: [CRON Jobs](CRON-Jobs).

## Step 7. Three settings worth changing now (2 min)

Most defaults are sensible. These three are worth a look before your first client:

| Where | Setting | Default | Recommended | Why |
|-------|---------|---------|-------------|-----|
| [Settings – SSL Certificates](Settings-SSL-Certificates) | Enable CSR Generator | Off | **On** | Without it, clients must paste their own CSR. Many can't, and they will open a ticket. |
| [Settings – SSL Renewals](Settings-SSL-Renewals) | Send Expiration Notifications | Empty (no reminders) | e.g. `14,7,1` | Reminders bring renewals in on time. |
| [Settings – SSL Renewals](Settings-SSL-Renewals) | Visible "Renew" Button Before Expiration | Off | On | Lets clients renew early on their own. |

## Step 8. Place one real test order (5 min, plus validation time)

The best test is the client's own path. There is no test mode for your GoGetSSL account, so this is a **real purchase** that is charged to your GoGetSSL balance. Pick your cheapest DV certificate.

1. Create a test client in WHMCS (or use your own client account) and order the DV certificate.
2. Mark the invoice paid. The module buys the certificate and the service shows **Ready to set up**.
3. Log in as the client and click **Set Up SSL**. Paste a CSR (or use the generator), choose **HTTP File** or **DNS** validation, accept the agreement and submit.

   ![Setup form](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/client-setup-form.png)

4. Publish the file or DNS record shown on the service page, then click **Revalidate**.
5. Within a few minutes of validation, the certificate appears in the client area and is e-mailed to the client.

While it validates, you see the same view as your client:

![Validating](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/client-validating.png)

If anything gets stuck, open the service in the admin area. The [Admin Service Tab](Admin-Service-Tab) shows what GoGetSSL reports, and **Sync Certificate** fetches the latest status at once.

## Step 9. Go live

Run through the [Go-Live Checklist](Go-Live-Checklist), then show the product group on your website.

## What next?

- [How It Works](How-It-Works): understand what happens after you go live.
- [Renewals](Renewals): how and when clients are invoiced again.
- [Email Templates](Email-Templates): put your company's voice into the client e-mails.
