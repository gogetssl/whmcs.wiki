# Client area

This page shows what your clients see in the WHMCS client area, from the moment they have paid until the certificate is issued and renewed. Knowing these screens helps you answer "what do I click now?" questions, and decide which optional pages and messages to switch on.

The pages follow the WHMCS theme you use. The module adds its own service pages, an SSL summary, an SSL menu in the sidebar, and optional pages for certificates by domain and SSL tools. Texts are available in English, German, French, Spanish, Czech and Danish (see [Translations](Translations)).

## Recommended setup

- Keep **SSL Summary**, **By Domain** and **SSL Tools** on in [Settings > General](Settings-General) (all on by default). Clients find their certificates faster and decode or check certificates themselves.
- Switch on the **CSR generator** in [Settings > SSL Certificates](Settings-SSL-Certificates). It is off by default; without it, clients must paste their own CSR.
- Write a short **Processing Guide** and add your support link to the **Issued SSL message** (also in Settings > SSL Certificates).

## SSL summary and menu

- **Client home page**: an "SSL Certificates" panel with counts: All, Unpaid, Awaiting Configuration, Processing and Expires Soon. Switch it with **SSL Summary** in [Settings > General](Settings-General).
- **Sidebar**: an "SSL Certificates" menu with the same filters, **By Domain** and **SSL Tools**. Choose the pages it appears on with **Show the SSL menu on**.
- **My SSL Certificates** (`index.php?m=GGSModule`): the list of the client's certificates with domain, product, status, valid till and next due date, and **Manage** or **Pay Invoice** buttons. Status labels: Issued, Processing, Pending, Awaiting Configuration, Cancelled, Terminated, Expired, Rejected, Revoked.
- **SSL Certificates by Domain** (`index.php?m=GGSModule&page=domains`): every domain with its current certificate and the history of the earlier ones.
- **My Organizations** (`index.php?m=GGSModule&page=organizations`, link in the sidebar): the organizations the client uses on OV and EV orders. The client adds organizations, edits one until it is used on an order, and removes them. See [Ordering and Configuration](Ordering-and-Configuration#organizations-ov-and-ev).
- **SSL Tools** (`index.php?m=GGSModule&page=tools`): CSR and certificate decoder, key match (certificate, CSR, private key), format converter (including PFX), CSR generator and SSL checker. They run on your server and call no API.

"Expires Soon" uses the **Expires Soon (days)** setting (30 by default). Set it to the same number as your first renewal reminder.

## Step by step: an SSL certificate

### 1. After payment: "Ready to set up"

![Service ready to set up](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/client-ready-to-setup.png)
*The service right after payment: the certificate token, the Set Up SSL button, and the certificate and billing details.*

The service page shows the product with the **Ready to set up** badge and the **Set Up SSL** button, and the **Certificate details** (order number, still no domain or validity) and **Order & billing** boxes. It also shows the **Certificate token**: the certificate is already bought, and the client can use this token to complete the order in GoGetSSL's cPanel, Plesk and other plugins instead. The page asks the client to keep it private: anyone who has it can manage the certificate.

The client also received the "Configuration Required" e-mail with a link to this page. Why the certificate is already bought is explained on [Ordering and Configuration](Ordering-and-Configuration#2-the-module-buys-the-certificate).

### 2. Enter details

![SSL setup form](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/client-setup-form.png)
*The setup form of a single-domain DV certificate: CSR, validation method, administrative contact and the subscriber agreement.*

At the top the client sees the four steps: **Order paid**, **Enter details**, **Validate domain**, **Certificate issued**. Clients with a cPanel hosting service with you are first asked "How do you want to install the certificate?":

- **Autoinstall (via cPanel)** - "We generate the CSR, validate and install automatically. WHM/cPanel servers only." The client picks one of the domains of their cPanel accounts with you (or **My domain is not listed** to switch to manual). See [AutoInstall SSL](AutoInstall-SSL).
- **Manual Enrollment** - "Works with any server."

In manual enrollment the client pastes their CSR into **Your CSR Code** (the domain is read from it), or, when the CSR generator is enabled, ticks **Generate CSR automatically** and enters the common name; the **CSR Details** (country, state, city, organization ...) may then be pre-filled from the client profile.

Then, depending on the product:

- **Additional domains (SAN)**, one per line, up to the number paid for. A note says whether the www name of the main domain is included automatically or must be added as an additional domain.
- **Domain Validation Method**: Email (with **Approver email**), HTTP File, HTTPS File, DNS - CNAME record or DNS - TXT record. See [Domain Validation](Domain-Validation).
- **Administrative Contact** (pre-filled from the client profile), and for OV/EV the organization: pick one from **My Organizations** or **Add a new organization** (saved to the list for the next order).
- **Web server** (only when you ask for it in Settings).
- The **subscriber agreement** checkbox of the certificate authority (for example "I have read and accept the Sectigo Subscriber Agreement").

The client clicks **Submit**. If the CSR was generated, the next page says "Your certificate order has been submitted" with **Download Private Key**: the key can be downloaded within one hour, in the same browser session (see [Ordering and Configuration](Ordering-and-Configuration#the-private-key-of-a-generated-csr)).

### 3. Validation

![Service validating](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/client-validating.png)
*After submitting: the "Validating..." badge, the domain, the order numbers and the new actions in the sidebar.*

The service page now shows the **Validating...** badge with the domain and "Your <product> is ready for validation", and the sidebar gets the actions **Download CSR**, **Contact Details**, **Download Auth File** (file validation) and **Change Approval Method**. **Certificate details** now include the order numbers (Store/API Order, Vendor Order ID). The client can still **Cancel Certificate**.

![Validation details](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/client-validation-details.png)
*The Order validation block: the status of each step and exactly what the client must publish, here a file for HTTP validation.*

Below, the **Order validation** block shows:

- the **Validation Status**: CSR status, DCV status and the vendor status (and for OV/EV the organization status);
- what to do for the main domain: for HTTP/HTTPS the **File URL** and **File Content**, for DNS the record type, host and value, for e-mail the approver address;
- **SAN validation**: the same per additional domain (for example the free www name) with its status;
- the buttons **Download CSR**, **Download Auth File**, **Change Approval Method** and **Revalidate** (and **Resend DCV email** for e-mail validation);
- the **Admin Details** and **Technical Details** contacts;
- the **Processing Guide** text you set in [Settings > SSL Certificates](Settings-SSL-Certificates);
- a CAA warning when a DNS record blocks the certificate authority.

**Change Approval Method** opens a page where the client picks a method per domain or one for all; see the screenshot on [Domain Validation](Domain-Validation#how-the-client-changes-the-method).

### 4. Certificate issued

![Certificate issued](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/client-issued.png)
*The issued certificate: validity bar with the next reissue, download button and the actions on the left.*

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
| Reissue SSL | Opens the reissue form: new CSR (or generate), the current SANs pre-filled, validation methods. AutoInstall services can keep the automatic installation. See [Reissue](Issue-Install-Reissue#reissue). |
| Renew SSL | Creates the renewal invoice ("The invoice for renewal has been generated successfully"). Shown before or after expiry depending on your renewal settings (both off by default). One-time services cannot be renewed here. |
| Buy Extra SANs | Opens the WHMCS upgrade page for the SAN options. After payment the client reissues with the new domains. |
| Send certificate by email | Sends the "Send Certificate" e-mail again. |
| Cancel Certificate | Asks for confirmation ("an issued certificate stops working and cannot be used again"), then cancels the order at GoGetSSL. With **Clients Cancel Certificates At Once** off in [Settings > General](Settings-General), it opens the WHMCS cancellation request instead. |
| Contact Details | Shows the contacts of the order. |

When a service is cancelled or terminated, the page says the certificate is no longer available and downloads, reissue and validation are turned off.

## Users of a client account

In WHMCS a client account can have more users than its owner. The owner can do everything. Since 2.15.0 every other user needs the matching WHMCS permission to change a service:

| Action | WHMCS permission |
|--------|------------------|
| Renew, buy extra SANs or domains | Place New Orders/Upgrades/Cancellations |
| Set up, validate, reissue, install or cancel a certificate or subscription, send it by e-mail | View & Modify Product Passwords |
| Open the CodeGuard dashboard | Perform Single Sign-On |

Without the permission the client sees "Your user account may not do this for this service. Ask the owner of the account for the permission." The owner gives permissions in the client area under **User Management**.

## Renewals in the client area

- The client gets the reminder and invoice e-mails described in [Renewals](Renewals).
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

## Related pages

- [Admin Service Tab](Admin-Service-Tab) - the same service from your side
- [Ordering and Configuration](Ordering-and-Configuration)
- [Domain Validation](Domain-Validation)
