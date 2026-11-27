# Glossary

The words used across this wiki, in plain language. When a word has a menu label in the module, the label is in **bold**.

| Word | What it means |
|------|---------------|
| **ACME** | A standard protocol that lets software (for example Certbot) request and renew certificates automatically. An ACME subscription gives your client an ACME account. See [ACME and Plan + Automate](ACME-and-Plan-Automate). |
| **Approver e-mail** | The address (for example `admin@example.com`) the certificate authority writes to when a domain is validated by e-mail. |
| **Auto Setup** | The WHMCS product setting that decides when WHMCS creates the service. Because the module buys the certificate at that moment, "after the first payment" is the right choice. |
| **AutoInstall SSL** | The module's automatic installation on cPanel hosting: it creates the key and CSR, validates, installs, reissues and renews. See [AutoInstall SSL](AutoInstall-SSL). |
| **CA (certificate authority)** | The company that issues the certificate: Sectigo, DigiCert (with GeoTrust, RapidSSL, Thawte) or GoGetSSL's own brand. |
| **CA bundle** | The intermediate certificates that link the certificate to a trusted root. Servers need it next to the certificate. |
| **CAA record** | A DNS record that lists which certificate authorities may issue for a domain. If it leaves out the product's authority, nothing can be issued. |
| **Certificate** | The file that is installed on the server. Valid for a shorter time than the order; reissued inside it. |
| **Certificate token** | A code GoGetSSL gives for a bought but not yet configured certificate. With it, your client can also finish the order in GoGetSSL's cPanel, Plesk and other plugins. |
| **Configurable options** | WHMCS options on a product. The module uses them for extra domains (SANs), wildcard SANs and, for code signing, the delivery choice. |
| **Cron** | A scheduled task on your server. The module needs one cron line every 5 minutes. See [CRON Jobs](CRON-Jobs). |
| **CSR** | Certificate Signing Request: a block of text made with the private key, containing the domain. The client pastes it, or the module's CSR generator makes it. |
| **DCV** | Domain Control Validation: proof that the client controls a domain, by e-mail, DNS record or a file on the website. See [Domain Validation](Domain-Validation). |
| **DV / OV / EV** | Validation levels. DV checks the domain only (minutes). OV also checks the organization, EV checks it more strictly (days). |
| **EAB keys** | External Account Binding: the key pair that connects an ACME client to the ACME account. |
| **Lead (days)** | How many days before the order ends the renewal invoice is created. At most 30. |
| **Margin** | The percentage the module adds to your reseller cost to calculate the selling price. |
| **Markup** | An extra percentage (or discount) for chosen clients or products, added at checkout. See [Markups](Client-Markups). |
| **Module Create** | The WHMCS action that creates a service at the provider. For this module it buys the certificate. |
| **Order** | What the client paid for: 1, 2 or 3 years of a product. Renewals count from the end of the order. |
| **Payment term** | Days between the creation of a renewal invoice and its due date. |
| **Plan + Automate** | A yearly subscription where GoGetSSL's AutoInstall SSL agent installs and renews the certificate on the client's server. |
| **Private key** | The secret half of the certificate. It must stay on the client's server; whoever has it can use the certificate. |
| **Reissue** | A new certificate inside the same order, at no cost: new key, changed domains, or because the old certificate nears its end. |
| **Renewal** | A new order period after the current one ends, paid by the client. |
| **Reseller balance** | The money (or credit) on your GoGetSSL account that pays for every order. |
| **Reseller cost** | What GoGetSSL charges you for a product and term, in USD. |
| **SAN** | Subject Alternative Name: an extra domain on the same certificate. "Additional SAN" options let clients buy more. |
| **Service** | The WHMCS record of what the client bought (one per order). The module adds its own tab to it. See [Admin Service Tab](Admin-Service-Tab). |
| **Subscription** | A yearly ACME or Plan + Automate product that GoGetSSL renews and charges by itself on the renewal date. |
| **Wildcard** | A certificate for all subdomains of one level, written `*.example.com`. Validated by DNS or e-mail only. |

## Related pages

- [How It Works](How-It-Works)
- [Quick Start](Quick-Start)
