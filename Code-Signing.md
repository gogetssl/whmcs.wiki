# Code signing

Code signing certificates let your clients sign software, so operating systems and browsers show their verified company name instead of an "unknown publisher" warning. The private key must live on a hardware token or an HSM, so the order also decides how the certificate is delivered.

## Certificate delivery (and token shipping)

When you import a code signing product, the module adds a **Certificate Delivery** configurable option to it. The client chooses it on the order form:

| Choice | Meaning | Price |
|--------|---------|-------|
| New hardware token (with a shipping option) | The certificate authority ships a new token with the certificate after validation. | The token and shipping fee, as a one-time charge, because GoGetSSL charges you for them. |
| Existing token | The client already has a compatible token (SafeNet eToken 5110 FIPS, 5110 CC or 5110+ FIPS). | No extra charge |
| My own HSM | The client generates the key on their own HSM and sends a CSR. | No extra charge |

> **Watch out** - Certificates for 2 or 3 years can be installed only on the client's own HSM. With a hardware token, choose a 1-year billing cycle. The cart refuses other combinations with a clear message.

A renewal reuses the token: there is no shipping fee on the renewal invoice.

## What the client does

1. After payment the client gets "Code Signing Configuration Required".
2. On the service page they confirm the **Certificate delivery** chosen with the order and enter what it needs: the **Token model** for an existing token, or the **CSR from your HSM**.
3. They enter the **Organization** (legal name and registered address exactly as in official records) and the **Administrator contact** (the certificate authority contacts this person by e-mail and phone).
4. For a new token: the **Token shipping address** (or "Ship the token to the administrator at the organization address").
5. **Order certificate**.

> **Tip** - Organization details that do not match official records are the most common cause of delays. Ask clients to copy them from their company register entry.

## After the order

The certificate authority validates the organization ("Validation in progress"); the client also gets "Organization Validation Required". When issued ("Code Signing Certificate Issued"):

- new token: the token is shipped with the certificate to the shipping address. The e-mail carries the shipment tracking link when the certificate authority provides one, and a link to DigiCert's guide for setting up the token;
- existing token: the administrator gets instructions to install it on the token;
- HSM: the administrator gets instructions to download it for the HSM.

The [admin service tab](Admin-Service-Tab) shows the organization, the delivery, and where the certificate authority provides one, the token initialization code (also shown to the client). For a shipped token, the client's service page and the admin tab also show a **Token set-up** link to DigiCert's eToken set-up guide once the certificate is issued. "Code Signing Expiration" reminds the client before expiry.

## Related pages

- [Other Products](Other-Products)
- [Renewals](Renewals)
