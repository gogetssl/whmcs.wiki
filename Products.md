# Products

The **Products** page is your shop window behind the scenes. It lists every product of your GoGetSSL account that the module can sell and shows which ones are already WHMCS products. From here you choose what to sell, adjust how each product behaves, and take products off sale when the time comes. Prices are set on the separate [Pricing](Pricing) page.

## Recommended setup

- **Start small.** Two or three products cover most clients: a cheap DV certificate, a wildcard and a multi-domain certificate. Add OV/EV when clients ask for them.
- **Set your Default margin before you import** ([Settings – Finance](Settings-Finance)), because the import margin is used only once (see below).
- **Import into a group your website doesn't show yet**, check the prices, then make it visible.
- **Keep Auto Setup on "when the first payment is received"**, the import default.
- **Retire instead of delete.** Deleting a WHMCS product breaks the services that use it; retiring stops new orders and keeps existing clients working.

![Products page](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/products.png)
*The product list with filters, status badges and the actions of each product.*

## The product list

| Column | Meaning |
|--------|---------|
| Product Name | The GoGetSSL product name. |
| Brand | Certificate brand (for example Sectigo, DigiCert, GeoTrust, RapidSSL, GoGetSSL). |
| Validation | DV, OV, EV or another type. |
| Provider | The account that sells it: GoGetSSL, or TheSSLStore for CodeGuard and mark certificates when that account is connected. |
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
| Bought before payment | The product is set up as soon as the order is placed, so the certificate is bought at GoGetSSL before the client has paid. An order that is never paid still costs you. Change **Auto Setup** to "as soon as the first payment is received". |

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
- for code signing, a **Certificate Delivery** option (see [Code Signing](Code-Signing)).

> **Watch out: the import margin is used once.** Every imported product starts with automatic pricing (**Auto** on the Pricing page). The daily price update then recalculates its prices from the cost and the product's own **Profit Margin (%)**, or, when that is empty, the **Default margin** of [Settings – Finance](Settings-Finance), which counts as **0%** when empty. If you imported with a different margin, set it as the product's margin (below) or as the default margin, or untick **Auto** for products whose prices you set by hand. Otherwise your prices change after the first price update.

> **Tip:** imported products are on the order form of their group right away. Check their prices and descriptions before you announce them, or hide them until you are ready.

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
| Auto Setup | When WHMCS creates the service, and so when the certificate is bought from GoGetSSL. **Default (set on import): "as soon as the first payment is received".** Keep it. "As soon as an order is placed" buys the certificate before the client has paid. |
| Product Hidden | Hides the product from the order form. |
| Payment Type | Recurring, One Time or Free. |
| Certificate Term | How long the certificate order runs: "From the billing cycle" (a 2-year cycle orders a 2-year certificate) or a fixed number of months. Recurring products can be billed at most every 36 months (Triennially); longer terms need Payment Type One Time. |
| Profit Margin (%) | A margin for this product only. Empty: the Default margin of [Settings – Finance](Settings-Finance). Use it for products where you want a different margin, for example a lower one on expensive EV certificates. |
| Enable SANs / Included Single SANs | Whether clients can buy additional domains, and how many are included in the price. |
| Enable Wildcard SANs / Included Wildcard SANs | The same for wildcard additional domains. |
| Processing Guide | Text shown to the client while the certificate is validated. Empty: the text from [Settings – SSL Certificates](Settings-SSL-Certificates). A good place for a link to your own validation help. |
| Issued SSL Message | Text shown to the client once the certificate is issued. Empty: the message from Settings. A good place for a link to your installation guide. |

Save the configuration here rather than in the WHMCS product's Module Settings tab.

## Product actions

| Action | What it does |
|--------|-------------|
| Hide / Show | Hide removes the product from the order form for a while. Clients with a direct link can still order it. Show puts it back. |
| Retire / Un-retire | The product is discontinued: nobody can order it, and clients who have it get a "Product discontinued" notice with their renewal invoice. Existing services keep working. Un-retire makes it orderable again but leaves it hidden; use Show to offer it. |
| Replacement product | Shown in the product configuration (pencil icon) of a product GoGetSSL no longer sells. Choose a product of the same provider and category that is still sold: renewals and new orders of services on the old product are then placed as the replacement, while the client keeps the WHMCS product and its price. Differences the client may notice (validation level, wildcard, additional domains, terms) are listed under the selector. No "Product discontinued" notice is sent while a replacement is set. **None** renews as the old product. |
| Fix options | Shown only with the badge **Check options**: updates the configurable options to what GoGetSSL allows. |
| Cancel all renewals | Creates a WHMCS cancellation request (end of billing period) for every active service of the product, so none renews. Use it before you stop selling a product for good. |
| Sell as product addon | Creates a WHMCS product addon that sells this certificate with the same name and prices, and opens it in WHMCS so you can choose which products it is offered with. See below. |

## Catalogue changes and re-sync

GoGetSSL adds, changes and withdraws products over time. The module checks the catalogue every day, updates what it safely can and tells you about the rest. The **Catalogue changes** tab and the **Re-Sync Products** button are explained on [Catalogue Sync](Catalogue-Sync).

## Sell a certificate as a product addon

With **Sell as product addon** you can offer a certificate as an addon of another WHMCS product, for example "Add SSL" on your hosting plans. It's an easy way to sell more certificates: the client ticks a box during the hosting order. This works for SSL and S/MIME certificates, not for subscriptions or code signing.

- When the addon is paid, the client gets the certificate as its own service (free, billed on the addon). Configuration, validation, reissue, AutoInstall and downloads work as for any certificate.
- Suspend, unsuspend, terminate and renew of the addon are done on the certificate. The addon's due date follows the certificate's, and the term follows the addon's billing cycle (a 2-year addon orders a 2-year certificate).
- Product addons cannot carry configurable options: the certificate has only its included SANs. Extra SANs cannot be bought for it.
- Addon prices follow the product's prices until you change them by hand. Hiding or retiring the product hides or retires the addon too.

## Product types

| Type | Where to read more |
|------|-------------------|
| SSL/TLS certificates: DV, OV, EV, single domain, wildcard, multi-domain | [How It Works](How-It-Works), [Certificate Lifecycle](Certificate-Lifecycle), [Domain Validation](Domain-Validation) |
| Public IP SSL | [Public IP SSL](Public-IP-SSL-and-X9) |
| ACME subscriptions (Automated SSL) | [ACME and Plan + Automate](ACME-and-Plan-Automate) |
| Plan + Automate (AutoInstall SSL subscriptions) | [ACME and Plan + Automate](ACME-and-Plan-Automate) |
| S/MIME certificates | [S/MIME Certificates](S-MIME-Certificates) |
| Code signing certificates | [Code Signing](Code-Signing) |
| LEI codes | [LEI Codes](LEI-Codes) |
| CodeGuard (through a connected TheSSLStore account) | [CodeGuard](CodeGuard) |
| Mark certificates VMC / CMC (through a connected TheSSLStore account) | [Mark Certificates](Mark-Certificates) |

Products the module cannot sell (for example cloud code signing, document signing and mark certificates from GoGetSSL) are not listed.

## Common questions

**Can I rename a product or change its description?** Yes, in the product configuration (pencil icon). The GoGetSSL product behind it stays the same.

**Hide or Retire, what's the difference?** Hide is temporary: the product disappears from the order form, but clients with a direct link can still order it. Retire is final: nobody can order it, and existing clients are told at renewal that it is discontinued.

**A product shows "Check options".** GoGetSSL changed the SAN limits. Click **Fix options** so clients can't order more domains than the product allows.

## Related pages

- [Pricing](Pricing) and [Pricing Strategy](Pricing-Strategy)
- [Catalogue Sync](Catalogue-Sync)
- [Settings – Products](Settings-Products)
