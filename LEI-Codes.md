# LEI codes

A Legal Entity Identifier (LEI) is a 20-character code that identifies a company in financial transactions; banks and regulators ask for it. GoGetSSL sells LEI codes for 1 to 5 years, and the module lets your clients order, transfer and renew them from the client area.

## Recommended setup

- The client searches the company in GLEIF by default. If you sell LEI codes often, switch on **Company Register Search** in [Settings > General](Settings-General) with an OpenCorporates API token: the search then also covers the company registers of most countries, so clients type less and make fewer mistakes.

## What the client does

1. After payment the client gets "LEI Configuration Required".
2. They choose **Register a new LEI**, or **Transfer an existing LEI** when the company already has one (see [Transferring an existing LEI](#transferring-an-existing-lei)). For a new LEI they search the company: by default in GLEIF (entities that have or had an LEI), and with **Company Register Search** on, also in the company registers. They can also enter the company by hand.
3. For a new LEI they complete the legal entity, its addresses, the parent companies (level 2 data) and the signing authority, and confirm the submitted data.
4. When the LEI issuer has prepared a new registration, the service page asks the client to check the data and click **Verify LEI code**. Nothing is registered until they do; if the data is wrong, they contact support instead (submitted data can not be changed in the client area).
5. The service page shows the stage of the order. When the LEI is issued, the client gets "LEI Issued" and the LEI number links to its GLEIF record (also on the [admin service tab](Admin-Service-Tab)).

## Transferring an existing LEI

Since 2.10.0 a company that already has an LEI from another issuer can move it to GoGetSSL instead of registering a new one.

- On the order form the client chooses **Transfer an existing LEI** and enters the LEI code and the signatory (name, e-mail and phone). A company search result that already has an LEI offers **Transfer this LEI**, which fills the code in.
- The same LEI service orders the transfer: the LEI is moved to GoGetSSL and renewed for 12 months (GoGetSSL product 165). Later renewals are normal LEI renewals.
- Before ordering, the module checks the code and looks it up in GLEIF. It refuses codes with wrong check digits, codes GLEIF does not know, LEIs GLEIF lists as retired, annulled, duplicate, merged or transferred, and LEIs that RapidLEI (GoGetSSL's LEI issuer) already manages.
- The legal entity data comes from GLEIF, so the client does not enter it. There is no confirmation step: the order goes from processing to active once the issuer has imported the LEI, and the due date follows the next GLEIF renewal date.
- If the issuer refuses the transfer (for example because the jurisdiction is not supported), the service shows it as failed and asks the client to contact support. The reason is only visible to GoGetSSL support.

## Renewal and cancellation

- **Renewal** is offered inside the renewal window, also with the same details. The client gets "LEI Issued" again when it is renewed.
- **Terminate** cancels the LEI order.

## Related pages

- [Other Products](Other-Products)
- [Renewals](Renewals)
