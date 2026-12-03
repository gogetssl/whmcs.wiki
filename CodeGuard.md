# CodeGuard (through TheSSLStore)

CodeGuard is a website backup service: it keeps copies of your clients' websites so they can restore them when something goes wrong. GoGetSSL does not sell it itself, but if you also have a TheSSLStore reseller account, the module can sell it from there next to your GoGetSSL products.

## Connecting TheSSLStore

1. Open [Settings > API Settings](Settings-API) and use **Connect TheSSLStore products**.
2. The Products page then also lists the TheSSLStore products GoGetSSL does not sell. Products both sell are never offered twice, and trial certificates are not offered.
3. Import CodeGuard like any other product on the [Products](Products) page.

Good to know:

- The stored credentials are reused, so reconnecting later only needs the switch.
- You cannot disconnect while WHMCS products of that account exist.
- The products that can be imported this way are **CodeGuard** and, from 2.1.1, the [mark certificates](Mark-Certificates) VMC and CMC. The connect box also names SiteLock and cWatch; they are not listed for import yet.
- Orders, API errors and the low balance e-mail of these services name TheSSLStore as their vendor, and the dashboard checks the connection and the balance of both accounts.

> **Tip** - Keep the TheSSLStore connection off unless you sell CodeGuard or mark certificates: one account less to fund and monitor.

## How it works for the client

- When WHMCS creates the service, the module orders the licence right away from the client's name and e-mail address; there is nothing for the client to fill in. The client gets "CodeGuard Licence Ready".
- The service page shows the licence status, product, subscription period and contact, the licence figures (storage, backup period, last backup) and **Open CodeGuard dashboard**. The client can change the contact.
- If ordering the licence failed, the service waits and the client page offers to order again.

## Renewal

From 2.2.0 a CodeGuard licence is billed like a subscription, as [ACME and Plan + Automate](ACME-and-Plan-Automate) are:

- The service's next due date follows the licence's renewal date at TheSSLStore.
- The renewal invoice is created by the subscription settings in [Settings > SSL Renewals](Settings-SSL-Renewals).
- **Paid:** nothing more to do; TheSSLStore renews the licence itself, the module makes no API call.
- **Not paid:** the day before the renewal date the module deletes the licence at TheSSLStore, so you are not charged for another period, terminates the service and cancels the open renewal invoice (WHMCS 9: with a credit note, as the admin's Cancel does).

## Plan changes

Importing CodeGuard products adds WHMCS upgrade paths from each plan to every dearer plan, so clients can move up a plan. Plan changes, suspension and termination are carried out at the vendor.

## Related pages

- [Other Products](Other-Products)
- [Settings > API](Settings-API)
