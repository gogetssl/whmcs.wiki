# Mark certificates: VMC and CMC (through TheSSLStore)

A mark certificate lets a company show its logo next to its e-mails in inboxes that support BIMI (Gmail, Apple Mail, Yahoo and others). DigiCert issues two kinds:

- **VMC (Verified Mark Certificate):** for a registered trademark. Gmail also shows its blue checkmark.
- **CMC (Common Mark Certificate):** for a logo the company has used publicly for at least a year, without a registered trademark. Shows the logo, no checkmark.

GoGetSSL does not sell them itself. With a TheSSLStore reseller account connected, the module sells both next to your GoGetSSL products. Available from version 2.1.1.

## Connecting TheSSLStore

1. Open [Settings > API Settings](Settings-API) and use **Connect TheSSLStore products**.
2. On the [Products](Products) page, import **Verified Mark Certificate** and **DigiCert Common Mark Certificates** like any other product. They are sold for 1, 2 or 3 years.

The same connection also offers [CodeGuard](CodeGuard).

## How it works for the client

There is no order form in WHMCS. The client enters everything on the certificate authority's enrolment page, because TheSSLStore takes these details only there.

1. After payment the module orders the certificate and the client gets "Mark Certificate Enrolment" with the enrolment link.
2. On that page the client enters the organization, uploads the logo (SVG Tiny Portable/Secure, as BIMI requires), gives the trademark details (VMC) and the contact for the validation.
3. The certificate authority verifies the organization and the mark. This usually takes several days.
4. The module checks the order from time to time. The service page shows the steps of the order (paid, enrolment, validation, issued) and where the order is: waiting for the enrolment (with a **Complete enrolment** button), being verified, or issued with its validity dates.

### Additional domains

If the product has an additional domains option, the domains the client pays for are ordered with the certificate (from 2.3.0). The client names them on the enrolment page; the service page shows how many were ordered.

### While the order is validated

A **Validation in progress** card explains what is being checked (the organization, the mark and every domain) and lists each domain with its status: **Approved** or **Waiting**. The domain owners receive the approval requests by e-mail from the certificate authority.

### Mark and logo

From 2.3.0 the service page has a **Mark and logo** card as soon as the logo was uploaded:

- the logo, the mark type (registered, government, prior use or modified registered mark), the registration (number, country, state, locality) and the citation;
- once the certificate is issued, the links to the certificate authority's **hosted logo** and **hosted certificate**, which you need for the BIMI DNS record;
- **Download logo** saves the SVG; **Change logo** opens the logo step of the enrolment page. A new logo appears on the page after the next status check.

The module keeps the logo in its own table and shows it only as an image, never as page code: an SVG file can contain scripts. The logo is removed when the service is deleted.

### Organization and contacts

From 2.4.0 the service page has an **Organization and contacts** card once the client has filled in the enrolment page:

- the organization: name, trading name, department, address, phone and D-U-N-S number (the fields the client entered);
- the **Administrator** and, when there is one, the **Technical contact**: name, title, e-mail and phone.

The certificate authority checks the organization in official business records and may call or e-mail the administrator to confirm the order, so the client can see here whom it will contact. Changes are made on the enrolment page, not in WHMCS.

If ordering failed when the service was created, the service page offers **Order now**.

> **Tip** - Tell your clients before they buy that they need the logo as an SVG Tiny Portable/Secure file and, for a VMC, the registration number of the trademark. Put it in the product description.

## Admin service tab

The [module tab](Admin-Service-Tab) shows the TheSSLStore order, its status, the enrolment link while the client has not completed it, and the validity. From 2.3.0 it also shows the link to the logo step, the additional domains, every domain with its approval, the mark and its registration, the hosted logo and certificate links, and the logo itself with **Download SVG**. From 2.4.0 it also shows the organization (with the certificate authority's organization ID), the administrator and the technical contact.

## Renewal and cancellation

- **Renewal:** a mark certificate is validated again every time, so a paid renewal orders a new certificate and the client gets a new enrolment link.
- **Terminate** cancels the order with TheSSLStore.

## Related pages

- [Other Products](Other-Products)
- [Settings > API](Settings-API)
- [Email Templates](Email-Templates)
