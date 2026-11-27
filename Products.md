# Products

The **Products** page lists every product of your GoGetSSL account that the module can sell, and shows which ones are already WHMCS products. From here you import products, edit their module settings, hide or retire them, and follow the changes in the GoGetSSL catalogue. Prices are set on the separate [Pricing](Pricing) page.

![Products page](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/products.png)
*The product list with filters, status badges and the actions of each product.*

## The product list

| Column | Meaning |
|--------|---------|
| Product Name | The GoGetSSL product name. |
| Brand | Certificate brand (for example Sectigo, DigiCert, GeoTrust, RapidSSL, GoGetSSL). |
| Validation | DV, OV, EV or another type. |
| Provider | The account that sells it: GoGetSSL, or TheSSLStore for CodeGuard when that account is connected. |
| Billing type | Recurring, One time or Free (for imported products). |
| Status | One or more badges, see below. |

Use **Show: All / Imported / Not imported** and **Validation: All types / DV / OV / EV / Other** to filter. The numbers next to the filters are counts.

### Status badges

| Badge | Meaning |
|-------|---------|
| Not imported | Not a WHMCS product yet. |
| Imported | A WHMCS product uses it. |
| Hidden | Imported, but hidden from the order form. |
| Retired | Imported and retired: nobody can order it. |
| Removed by GoGetSSL | GoGetSSL no longer sells it. Existing services keep working, but plan a replacement. |
| Check options | The configurable options of the WHMCS product (for example the SAN limits) no longer match what GoGetSSL allows. Use **Fix options**. |

## How to import products

1. Tick the products you want to sell.
2. Click **Import**.
3. Choose a **Product Group**, or choose **New Product Group** and enter its name.
4. Set **Import Product With % Margin**:
   - **Yes** - enter a **Profit Margin**. The first prices are your GoGetSSL cost plus this margin.
   - **No** - the first prices are your GoGetSSL cost without a margin; you set your own prices on the [Pricing](Pricing) page afterwards.

   ![Import dialog](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/products-import-dialog.png)
   *The Import dialog: margin switch, product group, or a new group with its name.*

5. If your WHMCS has no USD currency, enter the conversion rate from USD to your default currency (GoGetSSL prices are in USD).
6. Confirm.

Each imported product gets:
- a WHMCS product in the chosen group, with **GoGetSSL Module** as its module;
- its billing cycles (1, 2 or 3 years where GoGetSSL offers them);
- configurable options for additional domains (SANs) and additional wildcard SANs where the product allows them, named "Configurable options for <product> product";
- for code signing, a **Certificate Delivery** option (see [Other Products](Other-Products#code-signing)).

> **The import margin is used once.** Every imported product starts with automatic pricing (**Auto** on the Pricing page). The daily price update then recalculates its prices from the cost and the product's own **Profit Margin (%)**, or, when that is empty, the **Default margin** of [Settings > Finance](Settings#finance-settings). If you imported with a different margin, set it as the product's margin (below) or as the default margin, or untick **Auto** for products whose prices you set by hand. Otherwise your prices change after the first price update.

> Imported products are on the order form of their group right away. Check their prices and descriptions before you announce them, or hide them until you are ready.

## How to edit a product

Click the pencil next to an imported product to open **Product Configuration**:

![Product configuration](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/product-settings.png)
*The module settings of one product. Leave a field empty to use the global setting.*

![Product configuration, lower part](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/product-settings-2.png)
*The lower part: profit margin, processing guide and issued SSL message of this product.*

| Setting | What it does |
|---------|-------------|
| Product | The GoGetSSL product it sells (read only). |
| Product Name | The name in WHMCS and on the order form. |
| Description | The product description on the order form. |
| Auto Setup | When WHMCS creates the service. Because the module **buys the certificate from GoGetSSL when the service is created**, "Automatically setup the product as soon as the first payment is received" is the usual choice. "As soon as an order is placed" buys the certificate before the client has paid. |
| Product Hidden | Hides the product from the order form. |
| Payment Type | Recurring, One Time or Free. |
| Certificate Term | How long the certificate order runs: "From the billing cycle" (a 2-year cycle orders a 2-year certificate) or a fixed number of months. Recurring products can be billed at most every 36 months (Triennially); longer terms need Payment Type One Time. |
| Profit Margin (%) | A margin for this product only. Empty: the default margin of [Settings > Finance](Settings#finance-settings). |
| Enable SANs / Included Single SANs | Whether clients can buy additional domains, and how many are included in the price. |
| Enable Wildcard SANs / Included Wildcard SANs | The same for wildcard additional domains. |
| Processing Guide | Text shown to the client while the certificate is validated. Empty: the text from [Settings > SSL Certificates](Settings#ssl-certificates). |
| Issued SSL Message | Text shown to the client once the certificate is issued. Empty: the message from Settings. |

Save the configuration here rather than in the WHMCS product's Module Settings tab.

## Product actions

| Action | What it does |
|--------|-------------|
| Hide / Show | Hide removes the product from the order form for a while. Clients with a direct link can still order it. Show puts it back. |
| Retire / Un-retire | The product is discontinued: nobody can order it, and clients who have it get a "Product discontinued" notice with their renewal invoice. Existing services keep working. Un-retire makes it orderable again but leaves it hidden; use Show to offer it. |
| Fix options | Shown only with the badge **Check options**: updates the configurable options to what GoGetSSL allows. |
| Cancel all renewals | Creates a WHMCS cancellation request (end of billing period) for every active service of the product, so none renews. Use it before you stop selling a product for good. |
| Sell as product addon | Creates a WHMCS product addon that sells this certificate with the same name and prices, and opens it in WHMCS so you can choose which products it is offered with. See below. |

## Re-sync products

**Re-Sync Products** reads the GoGetSSL catalogue at once and updates the products (configurable options, SAN limits, product settings). Use it after GoGetSSL announces a product change. It always updates the products, whatever the catalogue sync mode says.

## Catalogue changes

Every night the module compares the GoGetSSL product list with the one of the day before and records every new, changed, discontinued and returned product: name, validation, category, SAN limits and types, terms and the reseller cost of each term. The **Catalogue changes** tab lists the changes of the last 90 days, newest first, with what the module did about each one.

What the module changes by itself depends on the **Sync mode** in [Settings > Products](Settings#products):

| Mode | What happens |
|------|-------------|
| Manually | Nothing is changed; every change is only reported. |
| Only alterations (default) | Changed products are updated (SAN options, product settings). New and discontinued products are only reported. |
| Alterations and removal | Also retires products GoGetSSL stopped selling (missing on two different days). A product with active services is only hidden; its services keep working. It is shown again when GoGetSSL offers it again. |
| All | Also imports new products, hidden and with the default margin, into a hidden group "GoGetSSL Module: new products to review", so nothing goes on sale unchecked. |

The administrators get an e-mail after the nightly sync when something changed (can be switched off). As a safety measure, the first sync only records a starting point, and when GoGetSSL returns far fewer products than before, nothing is retired and a warning is shown instead.

## Selling a certificate as a product addon

With **Sell as product addon** you can offer a certificate as an addon of another WHMCS product (for example a hosting plan). This works for SSL and S/MIME certificates, not for subscriptions or code signing.

- When the addon is paid, the client gets the certificate as its own service (free, billed on the addon). Configuration, validation, reissue, AutoInstall and downloads work as for any certificate.
- Suspend, unsuspend, terminate and renew of the addon are done on the certificate. The addon's due date follows the certificate's, and the term follows the addon's billing cycle (a 2-year addon orders a 2-year certificate).
- Product addons cannot carry configurable options: the certificate has only its included SANs. Extra SANs cannot be bought for it.
- Addon prices follow the product's prices until you change them by hand. Hiding or retiring the product hides or retires the addon too.

## Product types

| Type | Where to read more |
|------|-------------------|
| SSL/TLS certificates: DV, OV, EV, single domain, wildcard, multi-domain | [Certificate Lifecycle](Certificate-Lifecycle), [Domain Validation](Domain-Validation) |
| Public IP SSL | [Other Products](Other-Products#public-ip-ssl) |
| ACME subscriptions (Automated SSL) | [ACME and Plan + Automate](ACME-and-Plan-Automate) |
| Plan + Automate (AutoInstall SSL subscriptions) | [ACME and Plan + Automate](ACME-and-Plan-Automate) |
| S/MIME certificates | [Other Products](Other-Products#smime-certificates) |
| Code signing certificates | [Other Products](Other-Products#code-signing) |
| LEI codes | [Other Products](Other-Products#lei-codes) |
| CodeGuard (through a connected TheSSLStore account) | [Other Products](Other-Products#cross-vendor-products-codeguard) |

Products the module cannot sell (for example cloud code signing, document signing and mark certificates from GoGetSSL) are not listed.
