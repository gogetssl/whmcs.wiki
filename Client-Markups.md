# Client Markups

## What this is for

Sometimes one price list isn't enough. A web agency that buys 50 certificates a year deserves a discount, a high-touch client might pay a premium, and you may want one product a little more expensive for everyone without touching your base prices. **Markups** (**More > Markups**) add or subtract a percentage at checkout, for chosen clients, chosen products, or both. Your base prices on the [Pricing](Pricing) page stay as they are.

![Markups page](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/markups.png)
*Markup rules per client and product, as a percentage on top of the base price.*

## When to use it

| Situation | Rule |
|-----------|------|
| A reseller or agency client gets 10% off everything | Client = that client, Product = All SSL products, Markup = **-10** |
| One client pays 15% more for a premium EV certificate | Client = that client, Product = the EV product, Markup = **15** |
| Everybody pays 5% more for one product, without changing its base price | Client = All clients, Product = that product, Markup = **5** |

> **Tip:** for permanent price changes that apply to everybody, change the base price or margin instead (see [Pricing Strategy](Pricing-Strategy)). Markups are best for exceptions.

## How to add a markup

1. Open **More > Markups**.
2. Choose a **Client** (or **All clients**).
3. Choose a **Product** (or **All SSL products**).
4. Enter the **Markup %**: `10` makes the price 10% higher, `-5` gives a 5% discount.
5. Click **Add / change**.

The client sees the marked-up price in the cart and at checkout (standard and Lagom order forms). It is calculated from the Pricing page value for each billing cycle and currency.

## Which rule wins

When several rules match, the most specific one is used:

1. client + product
2. client + all products
3. all clients + product
4. all clients + all products

> **Watch out:** a rule for **All clients** and **All SSL products** changes every price for every client. Use it with care, and check the "client pays" line on the [Pricing](Pricing) page afterwards.

## Existing services

Markups apply when a client orders. Existing services keep the price they were ordered at, unless **Existing services renew at** in [Settings – Finance](Settings-Finance) moves them to the current price (which includes the client's markup).

## Common questions

**Do markups apply to additional domains (SANs)?** No. The markup applies to the certificate price only; SAN options are charged at their normal price.

**Where can I see which markups exist?** On the Markups page, and as a summary at the top of [Settings – Finance](Settings-Finance).

**A client says they pay more than my price list.** A markup applies to them, or a WHMCS tax. The Pricing page shows the "client pays" price under each price.

## Related pages

- [Pricing](Pricing)
- [Pricing Strategy](Pricing-Strategy)
- [Settings – Finance](Settings-Finance)
