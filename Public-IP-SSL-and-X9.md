# Public IP SSL and X9 PKI

Two products that are ordered almost like a normal SSL certificate, with a few differences worth knowing.

## Public IP SSL

Public IP certificates secure public IP addresses, with or without additional domain names. They suit servers, devices and services that clients reach by IP rather than by a domain name.

- The client pastes a CSR **without a common name**, or ticks **Generate CSR automatically** (when the CSR generator is enabled in [Settings > SSL Certificates](Settings-SSL-Certificates)).
- They enter the public IP addresses or domain names, one per line. The first becomes the main name of the certificate.
- IP addresses are validated by **file** only (HTTP or HTTPS) on the web server of each address. See [Domain Validation](Domain-Validation).
- Reissue works the same way: a CSR without common name; the main name stays.
- AutoInstall is not offered for Public IP certificates.

> **Tip** - Make sure each IP answers on port 80 (or 443) before the client orders: without a web server on the address, file validation cannot succeed.

## X9 PKI

GoGetSSL X9 PKI certificates appear in the product list when your GoGetSSL account offers them, and are ordered, validated and delivered like SSL certificates. Everything in [Certificate Lifecycle](Certificate-Lifecycle) applies.

## Related pages

- [Other Products](Other-Products)
- [Domain Validation](Domain-Validation)
