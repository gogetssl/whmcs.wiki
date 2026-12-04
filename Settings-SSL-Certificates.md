# Settings: SSL Certificates

## What this is for

After paying, the client must configure the certificate: give a CSR, choose how to prove they own the domain, accept the certificate authority's agreement, and later download the certificate. This screen decides how easy that is for them, and what they read along the way.

The better these settings fit your clients, the fewer "what is a CSR?" and "which file do I install?" tickets you get.

The lower half of this screen (**Renewals** and **Recurring and One-time Orders**) has its own page: [SSL Certificates: Renewals](Settings-SSL-Renewals).

![Settings: SSL Certificates](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/settings-ssl.png)
*Validation, CSR generator, ordering, downloads, client messages and renewals of certificates.*

## When to change it

- Your clients are not technical: turn on the CSR generator and the profile pre-fill.
- You install certificates for your clients yourself: use fixed technical details.
- You want your own support link or install guide in the messages clients see.
- You sell to clients on a single platform (for example only cPanel): offer only the download formats they need.

## Recommended setup

| Setting | Recommended | Why |
|---------|-------------|-----|
| Enable CSR Generator | **Yes** | It is **off by default**. When it is off, a client who orders without AutoInstall must paste a CSR of their own, or they can't submit the form. |
| Use Profile Details For CSR | Yes | Fewer fields to type. |
| Auto Admin/Tech Details For DV Orders | Yes | DV certificates check only the domain, not the contacts. |
| Require Agreement | Yes | The certificate authorities require the subscriber agreement to be accepted. |
| Disable Email Validation | No | E-mail is the easiest method for clients without DNS or web server access. |
| Certificate Delivery | Keep all on | Clients find the format their server needs. |
| Processing Guide / Issued message | Add your own support link | Clients know where to get help installing. |

> **Watch out:** a private key made by the CSR generator can be downloaded **only within 1 hour, in the same browser session**. Tell clients to save it right away. The module keeps an encrypted copy only for **Install on server** and deletes it when the order is cancelled or terminated.

## Field reference

### SSL Validation

| Setting | What it does | Default | Recommended |
|---------|-------------|---------|-------------|
| Disable Email Validation | E-mail validation is not offered for any SSL certificate; only HTTP/HTTPS file and DNS. | No | No |
| Auto Admin/Tech Details For DV Orders | DV orders use the client's profile for the administrative and technical contacts, so the client doesn't have to fill them in. | No | Yes |
| Use Fixed Technical Details | Sends the same technical contact (you) with every order. When it's on, fill in every field: First Name, Last Name, Organization Name, Job Title, Email Address, Address, City, Zip Code, State/Region, Postal Code and Country. | No | Yes if you handle installs for your clients |

### CSR Generator

| Setting | What it does | Default | Recommended |
|---------|-------------|---------|-------------|
| Enable CSR Generator | Clients can let the module generate the CSR and private key during configuration. | **No** | **Yes** |
| Use Profile Details For CSR | On: the generator starts filled in with the client's profile (country, state, city, company, e-mail), the order's domain as the common name and "IT" as the department. The client can change every field. Off: the form starts empty, with only the Default CSR Country selected. | No | Yes |
| Default CSR Country | The country the generator selects first while Use Profile Details is off. | The client's own country | Keep |

### Ordering And Agreement

| Setting | What it does | Default | Recommended |
|---------|-------------|---------|-------------|
| Skip the web server question | Yes: clients are not asked which web server they use ("Other" is recorded). No: clients choose their web server from the WHMCS list; the choice is shown on the service. The certificate is the same either way. | Yes | Yes |
| Require Agreement | The client has to accept the subscriber agreement of the product's certificate authority before the order is placed. The agreement is chosen automatically from the product's brand. | On | On |
| Let clients choose the DCV scope | Only for TheSSLStore DigiCert products with one domain: the client chooses whether DigiCert validates the base domain or only the exact name ordered. GoGetSSL products don't take a DCV scope, so this setting changes nothing for them. | Off | Off |
| Sectigo agreement | For Sectigo, Comodo, PositiveSSL, InstantSSL, EssentialSSL: **Agreement link** (opened from the checkbox; empty = the name without a link) and **Text above the checkbox** (optional, HTML allowed). | Link to the Sectigo legal page | Keep |
| DigiCert agreement | The same for DigiCert, GeoTrust, RapidSSL and Thawte. | Link to the DigiCert legal repository | Keep |
| GoGetSSL agreement | The same for GoGetSSL-brand products. | Link to the GoGetSSL legal page | Keep |
| Text above the checkbox (other certificate authorities) | Used for any other authority, and for the authorities above that have no text of their own. | Empty | Optional |

### Certificate Delivery

The download buttons clients see once their certificate is issued. Each one gives the same certificate, packed the way a type of server expects. Turn off the ones your clients don't need. If all are off, the ZIP is offered.

| Format | Content | Default |
|--------|---------|---------|
| Everything in one ZIP | All files below in one ZIP. The safe choice when you don't know the client's server. | On |
| Certificate only | The certificate alone (.crt). For control panels with separate fields for certificate and CA bundle (cPanel, Plesk, DirectAdmin). | On |
| Intermediate certificates (CA bundle) | Only the intermediates (.ca-bundle). | On |
| Certificate with intermediates (full chain) | Certificate and intermediates in one file (.fullchain.crt). For most modern servers, load balancers, Caddy, newer Apache. | On |
| Nginx | Same content as the full chain, named for Nginx (.chained.crt). | On |
| Apache | A ZIP with certificate and CA bundle as two files. | On |
| Windows IIS / Tomcat | Certificate and intermediates in one PKCS#7 file (.p7b). | On |

### Client Messages

| Setting | What it does | Default | Recommended |
|---------|-------------|---------|-------------|
| Processing Guide | Shown to the client while the certificate is validated (HTML allowed). Can be replaced per product. | Empty | Add what to expect and your support link |
| Issued SSL Message for | Choose **General (other certificates)**, **Sectigo SSL** or **DigiCert SSL**, and a **Language**, to see and edit that message. | | |
| Show this message (Sectigo / DigiCert) | On: clients get the brand's message in their language, with a link to the installation guide. Off: the General message. | On (Off on an install that already had its own General message) | On |
| Issued SSL Message - brand (language) | The built-in text, which you can change (HTML allowed). Left unchanged, it follows the module's wording in future updates. Languages without a built-in translation show the English text: translate it for your clients. | Built-in text | Translate for your languages |
| Issued SSL Message (General) | Shown once the certificate is issued when no brand message applies: S/MIME, code signing, other brands, or a brand whose message is off. Can be replaced per product. | Empty | Add install help or your support link |
| Certificate Email Template | The e-mail that sends the issued certificate as attachments. Besides the module template you can choose your own: create a **Product/Service** e-mail template in WHMCS and use `{$crt_code}` for the certificate and `{$ssl_certyficate}` for the CA bundle. A template of another type is not used. | Module template | Module template |

## Common questions

**A client can't submit the configuration form: "CSR required".**
The CSR generator is off, so they must paste a CSR of their own. Turn on **Enable CSR Generator**.

**The client lost the private key.**
It can't be recovered; nobody else has it. The client generates a new CSR and key and [reissues](Issue-Install-Reissue) the certificate. A reissue is free.

**Why doesn't my client see e-mail validation?**
Either **Disable Email Validation** is on, or the certificate authority doesn't offer e-mail for that product. See [Domain Validation](Domain-Validation).

## Related pages

- [SSL Certificates: Renewals](Settings-SSL-Renewals)
- [Ordering and Configuration](Ordering-and-Configuration)
- [Domain Validation](Domain-Validation)
- [Client Area](Client-Area)
- [Email Templates](Email-Templates)
