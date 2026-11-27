# Import existing orders

The **Import** page (**More > Import**) brings certificates that were ordered outside WHMCS, for example directly in your GoGetSSL account, into WHMCS. Each order becomes a service of the client you choose and stays linked to its certificate, so from then on the module syncs, renews and reissues it like any other service. You can import one order at a time or many from a CSV file.

![Import page](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/import.png)
*Single order and From CSV tabs, with the CSV template download.*

## Before you import

- **The product must be imported first.** The GoGetSSL product of the order must be a WHMCS product of the module ([Products](Products)). Otherwise the import of that order fails with a log entry.
- **The API must be connected** (setup wizard finished).
- An order that is already linked to a WHMCS service is not imported again.

## How to import a single order

1. Open the **Single Order** tab.
2. Enter the GoGetSSL **Order ID**.
3. Choose the **Client**.
4. Optional: **Attach To Existing Service ID** - the ID of an existing service of that client (with a GoGetSSL Module product) to link the order to, instead of creating a new service.
5. Choose the **Payment Method** of the new service.
6. **Generate Invoice**: on creates an invoice for the service (without sending the invoice e-mail); off imports it without an invoice. Off is the usual choice for orders the client already paid.
7. Click **Import**.

## How to import from CSV

1. Open the **From CSV** tab and click **Download CSV Template**.
2. Fill in one row per order. The columns are:

   | Column | Content |
   |--------|---------|
   | API order ID | The GoGetSSL order ID. |
   | Customer ID | The WHMCS client ID. |
   | Payment method | The system name of the WHMCS payment method, for example `banktransfer`. |
   | Service ID | Optional: an existing service to attach the order to. |

   Example:

   ```csv
   API order ID,Customer ID,Payment method,Service ID
   1234567,12,banktransfer,
   1234568,15,paypal,301
   ```

3. Choose the file, set **Generate Invoice**, and click **Import**.

## After the import

- "Import completed successfully", or "Errors occurred during import, please check logs for details": open [Logs](Certificate-Log-and-Logs) and search for the order ID.
- Open an imported service and check the [admin service tab](Admin-Service-Tab): order ID, status and validity. Click **Sync Certificate** if anything looks out of date.
- Check the billing cycle, price and next due date of the new service in WHMCS before its first renewal.
- The client does not get a "Configuration Required" e-mail for an imported order.
