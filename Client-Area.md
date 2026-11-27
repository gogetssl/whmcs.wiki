# Client area

This page shows what your clients see in the WHMCS client area and what they can do there, from the moment they have paid until the certificate is issued and renewed. The pages follow the WHMCS theme you use; the module adds its own service pages, an SSL summary, an SSL menu in the sidebar and optional pages for certificates by domain and SSL tools. Texts are available in English, German, French, Spanish, Czech and Danish (see [Translations](Translations)).

## SSL summary and menu

- **Client home page**: an "SSL Certificates" panel with counts: All, Unpaid, Awaiting Configuration, Processing and Expires Soon. Switch it with **SSL Summary** in [Settings > General](Settings#general).
- **Sidebar**: an "SSL Certificates" menu with the same filters, **By Domain** and **SSL Tools**. Choose the pages it appears on with **Show the SSL menu on**.
- **My SSL Certificates** (`index.php?m=GGSModule`): the list of the client's certificates with domain, product, status, valid till and next due date, and **Manage** or **Pay Invoice** buttons. Status labels: Issued, Processing, Pending, Awaiting Configuration, Cancelled, Terminated, Expired, Rejected, Revoked.
- **SSL Certificates by Domain** (`index.php?m=GGSModule&page=domains`): every domain with its current certificate and the history of the earlier ones.
- **SSL Tools** (`index.php?m=GGSModule&page=tools`): CSR and certificate decoder, key match (certificate, CSR, private key), format converter (including PFX), CSR generator and SSL checker. They run on your server and call no API.

"Expires Soon" uses the **Expires Soon (days)** setting (30 by default).

## Step by step: an SSL certificate

### 1. After payment: "ready for set up"

The service page says "Your <product> certificate is ready for set up", with the order number and a **Set Up SSL** button. It also shows the **Certificate token**: the certificate is already bought, and the client can use this token in GoGetSSL's cPanel, Plesk and other plugins to complete the order there instead. The page asks the client to keep it private.

The client also received the "Configuration Required" e-mail with a link to this page.

### 2. Enter details

At the top the client sees the four steps: **Order paid**, **Enter details**, **Validate domain**, **Certificate issued**. Then they answer "How do you want to install the certificate?":

- **Autoinstall (via cPanel)** - "We generate the CSR, validate and install automatically. WHM/cPanel servers only." The client picks one of the domains of their cPanel accounts with you (or **My domain is not listed** to switch to manual). See [AutoInstall SSL](AutoInstall-SSL).
- **Manual Enrollment** - "Works with any server." The client pastes their CSR, or ticks **Generate CSR automatically** and enters the common name (the CSR details may be pre-filled from the client profile).

Then, depending on the product:

- **Additional domains (SAN)**, one per line, up to the number paid for. A note says whether the www name of the main domain is included automatically or must be added as an additional domain.
- **Domain Validation Method**: Email (with **Approver email**), HTTP File, HTTPS File, DNS - CNAME record or DNS - TXT record. See [Domain Validation](Domain-Validation).
- **Administrative Contact**, and for OV/EV the organization.
- **Web server** (only when you ask for it in Settings).
- The **subscriber agreement** checkbox of the certificate authority.

The client clicks **Submit**. If the CSR was generated, the next page says "Your certificate order has been submitted" with **Download Private Key**: the key is needed to install the certificate and can be downloaded only there.

### 3. Validation

The service page now says "Your <product> is ready for validation" and shows:

- the validation status: CSR status, DCV status, and for OV/EV the organization status;
- per domain: the method and what to do (approver address, DNS record type/host/value, or file URL and content);
- actions: **Revalidate**, **Resend DCV email**, **Change Approval Method**, **Download Auth File**, **Download CSR**;
- the **Processing Guide** text you set in [Settings > SSL Certificates](Settings#client-messages);
- a CAA warning when a DNS record blocks the certificate authority.

### 4. Certificate issued

The page says "Your <product> is issued and ready for installation" (or "issued and installed"). It shows:

- a status bar with the validity (valid from / valid till), the days left and, for longer orders, when the next reissue is due;
- **Certificate details** and **Order & billing**;
- **Manage certificate**: **Reissue SSL**, **Renew SSL** (when allowed), **Buy Extra SANs**, **Send certificate by email**, **Cancel Certificate**, **Install on server** (when the client has a cPanel account with you);
- **Download files**: the formats you enabled (all formats ZIP, certificate, CA bundle, full chain, Nginx, Apache, IIS/Tomcat), and **View Certificate**;
- tabs with the **Contacts** and the **Configurable options**;
- the Issued SSL message with a link to the installation guides of the brand.

## Other actions

| Action | What happens |
|--------|-------------|
| Reissue SSL | Opens the reissue form: new CSR (or generate), the current SANs pre-filled, validation methods. AutoInstall services can keep the automatic installation. |
| Renew SSL | Creates the renewal invoice ("The invoice for renewal has been generated successfully"). Shown before or after expiry depending on your renewal settings. One-time services cannot be renewed here. |
| Buy Extra SANs | Opens the WHMCS upgrade page for the SAN options. After payment the client reissues with the new domains. |
| Send certificate by email | Sends the "Send Certificate" e-mail again. |
| Cancel Certificate | Asks for confirmation ("an issued certificate stops working and cannot be used again"), then cancels the order at GoGetSSL. |
| Contact Details | Shows the contacts of the order. |

When a service is cancelled or terminated, the page says the certificate is no longer available and downloads, reissue and validation are turned off.

## Renewals in the client area

- The client gets the reminder and invoice e-mails described in [Certificate Lifecycle](Certificate-Lifecycle#renewal).
- After paying, with **Renew With The Same Order Details** on, nothing is needed: the client gets "Certificate Autorenewed".
- Otherwise the client gets "Renewal Details Required" and the service page shows the setup form again, with a notice: "This is the renewal of your certificate. Your current certificate stays valid and can be downloaded until <date>."

## Other product types

S/MIME, code signing, LEI, ACME and Plan + Automate services have their own service pages. They are described in [Other Products](Other-Products) and [ACME and Plan + Automate](ACME-and-Plan-Automate).

## Messages the client may see

| Message | Meaning for you |
|---------|----------------|
| "We are sending your order to the vendor. It should be accepted within minutes." | Normal right after the order. |
| "The order is still unpaid on the vendor's side. Please contact our Support team." | GoGetSSL did not take the payment from your account: check your balance. |
| "Something is wrong with this order ... Please contact our Support team" | GoGetSSL could not process the order. Check the admin service tab and contact GoGetSSL support. |
| "This certificate is being moved to our new SSL system ..." | A migration is running; it disappears when the migration ends. |
| "This certificate was moved from our previous system and is kept for your records ..." | A migrated certificate kept as a record (see [Migration](Migration-from-the-Legacy-Module#products-without-an-equivalent)). |
