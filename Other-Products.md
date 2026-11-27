# Other products

Besides SSL/TLS certificates and subscriptions, the GoGetSSL Module sells S/MIME certificates, code signing certificates, LEI codes and Public IP certificates from your GoGetSSL account, and CodeGuard website backup through a connected TheSSLStore account. Each of these has its own client page, because the client enters different details (an e-mail address, an organization, a legal entity) and no web server CSR is needed. You import them on the [Products](Products) page like any other product.

| Product | Sold through | Client enters | Delivered as |
|---------|--------------|---------------|--------------|
| [S/MIME](#smime-certificates) | GoGetSSL | E-mail address(es), organization for OV | Certificate collected by e-mail, or for the client's own CSR |
| [Code signing](#code-signing) | GoGetSSL | Organization, administrator, delivery | Hardware token shipped, existing token, or own HSM |
| [LEI codes](#lei-codes) | GoGetSSL | Legal entity, parents, signing person | LEI number |
| [Public IP SSL](#public-ip-ssl) | GoGetSSL | CSR without common name, IP addresses | SSL certificate |
| [X9 PKI](#x9-pki) | GoGetSSL | As an SSL certificate | SSL certificate |
| [CodeGuard](#cross-vendor-products-codeguard) | TheSSLStore (connected) | Nothing | Licence and dashboard link |

---

## S/MIME certificates

S/MIME certificates secure and sign e-mail.

**Client steps**

1. After payment the client gets "S/MIME Configuration Required" and opens the service ("Waiting for your order details").
2. They enter the **Email address to secure** and, where the product allows more, **Additional email addresses** (one per line).
3. For OV products they also enter the **Organization** (name, division, DUNS number, LEI code, phone, address) and the **Administrator contact**; the certificate authority validates the organization and contacts that person.
4. Optional: a **CSR**, only if they created the private key themselves. Left empty, the certificate authority e-mails them how to collect the certificate and its key.
5. **Order certificate**.

**After the order**: the certificate authority e-mails each address to confirm the mailbox. The page shows each address as Confirmed or Awaiting confirmation. While a mailbox is not confirmed, the client gets "S/MIME Mailbox Not Confirmed" after 2 and 7 days. Once issued ("S/MIME Certificate Issued"), the certificate authority e-mails the certificate (or a link to collect it) to the address of the certificate.

**Renewal**: after a paid renewal, with **Renew With The Same Order Details** on, the next certificate is ordered with the previous details; otherwise the client enters the address again. "S/MIME Expiration" reminds the client before expiry.

---

## Code signing

Code signing certificates sign software. The private key must live on a hardware token or an HSM.

### Certificate delivery (and token shipping)

When you import a code signing product, the module adds a **Certificate Delivery** configurable option to it. The client chooses it on the order form:

| Choice | Meaning | Price |
|--------|---------|-------|
| New hardware token (with a shipping option) | The certificate authority ships a new token with the certificate after validation. | The token and shipping fee, as a one-time charge, because GoGetSSL charges you for them. |
| Existing token | The client already has a compatible token (SafeNet eToken 5110 FIPS, 5110 CC or 5110+ FIPS). | No extra charge |
| My own HSM | The client generates the key on their own HSM and sends a CSR. | No extra charge |

> Certificates for 2 or 3 years can be installed only on the client's own HSM. With a hardware token, choose a 1-year billing cycle. The cart refuses other combinations with a clear message.

A renewal reuses the token: there is no shipping fee on the renewal invoice.

### Client steps

1. After payment the client gets "Code Signing Configuration Required".
2. On the service page they confirm the **Certificate delivery** chosen with the order and enter what it needs: the **Token model** for an existing token, or the **CSR from your HSM**.
3. They enter the **Organization** (legal name and registered address exactly as in official records) and the **Administrator contact** (the certificate authority contacts this person by e-mail and phone).
4. For a new token: the **Token shipping address** (or "Ship the token to the administrator at the organization address").
5. **Order certificate**.

The certificate authority validates the organization ("Validation in progress"); the client also gets "Organization Validation Required". When issued ("Code Signing Certificate Issued"):

- new token: the token is shipped with the certificate to the shipping address;
- existing token: the administrator gets instructions to install it on the token;
- HSM: the administrator gets instructions to download it for the HSM.

The admin service tab shows the organization, the delivery, and where the certificate authority provides one, the token initialization code (also shown to the client).

---

## LEI codes

A Legal Entity Identifier (LEI) is a 20-character code that identifies a company in financial transactions. GoGetSSL sells LEI codes for 1 to 5 years.

**Client steps**

1. After payment the client gets "LEI Configuration Required".
2. They search the company: by default in GLEIF (entities that have or had an LEI). With **Company Register Search** on in [Settings > General](Settings#lei-codes) and an OpenCorporates API token, the search also covers the company registers of most countries. They can also enter the company by hand.
3. They complete the legal entity, its addresses, the parent companies (level 2 data) and the signing authority, and confirm the submitted data.
4. The service page shows the stage of the order. When the LEI is issued, the client gets "LEI Issued" and the LEI number links to its GLEIF record (also on the admin tab).

**Renewal** is offered inside the renewal window, also with the same details. **Terminate** cancels the LEI order. LEI transfers from another issuer are not offered.

---

## Public IP SSL

Public IP certificates secure public IP addresses, with or without additional domain names.

- The client pastes a CSR **without a common name**, or ticks **Generate CSR automatically**.
- They enter the public IP addresses or domain names, one per line. The first becomes the main name of the certificate.
- IP addresses are validated by **file** only (HTTP or HTTPS) on the web server of each address.
- Reissue works the same way: a CSR without common name; the main name stays.

---

## X9 PKI

GoGetSSL X9 PKI certificates appear in the product list when your GoGetSSL account offers them and are ordered, validated and delivered like SSL certificates.

---

## Cross-vendor products: CodeGuard

Some products are not sold by GoGetSSL itself. If you also have a TheSSLStore reseller account, you can connect it in [Settings > API Settings](Settings#connect-thesslstore-products) ("Connect TheSSLStore products"). The Products page then also lists the TheSSLStore products GoGetSSL does not sell; products both sell are never offered twice, and trial certificates are not offered. The stored credentials are reused, so reconnecting later only needs the switch. You cannot disconnect while WHMCS products of that account exist.

In this version the product that can be imported this way is **CodeGuard** (website backup). The connect box also names SiteLock and cWatch; they are not listed for import yet.

### CodeGuard

- When WHMCS creates the service, the module orders the licence right away from the client's name and e-mail address; there is nothing for the client to fill in. The client gets "CodeGuard Licence Ready".
- The service page shows the licence status, product, subscription period and contact, the licence figures (storage, backup period, last backup) and **Open CodeGuard dashboard**. The client can change the contact.
- Importing CodeGuard products adds WHMCS upgrade paths from each plan to every dearer plan, so clients can move up a plan. Plan changes, suspension and termination are carried out at the vendor.
- If ordering the licence failed, the service waits and the client page offers to order again.

Orders, API errors and the low balance e-mail of these services name TheSSLStore as their vendor, and the dashboard checks the connection and the balance of both accounts.
