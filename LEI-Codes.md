# LEI codes

A Legal Entity Identifier (LEI) is a 20-character code that identifies a company in financial transactions; banks and regulators ask for it. GoGetSSL sells LEI codes for 1 to 5 years, and the module lets your clients order and renew them from the client area.

## Recommended setup

- The client searches the company in GLEIF by default. If you sell LEI codes often, switch on **Company Register Search** in [Settings > General](Settings-General) with an OpenCorporates API token: the search then also covers the company registers of most countries, so clients type less and make fewer mistakes.

## What the client does

1. After payment the client gets "LEI Configuration Required".
2. They search the company: by default in GLEIF (entities that have or had an LEI), and with **Company Register Search** on, also in the company registers. They can also enter the company by hand.
3. They complete the legal entity, its addresses, the parent companies (level 2 data) and the signing authority, and confirm the submitted data.
4. When the LEI issuer has prepared the registration, the service page asks the client to check the data and click **Verify LEI code**. Nothing is registered until they do; if the data is wrong, they contact support instead (submitted data can not be changed in the client area).
5. The service page shows the stage of the order. When the LEI is issued, the client gets "LEI Issued" and the LEI number links to its GLEIF record (also on the [admin service tab](Admin-Service-Tab)).

## Renewal and cancellation

- **Renewal** is offered inside the renewal window, also with the same details. The client gets "LEI Issued" again when it is renewed.
- **Terminate** cancels the LEI order.
- LEI transfers from another issuer are not offered.

## Related pages

- [Other Products](Other-Products)
- [Renewals](Renewals)
