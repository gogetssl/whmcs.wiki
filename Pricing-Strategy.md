# Pricing Strategy

## What this is for

Your profit is the difference between what GoGetSSL charges you and what your client pays. GoGetSSL's costs change, exchange rates move, and a catalogue of dozens of products with 1-, 2- and 3-year terms is too much to price by hand. The module can do it for you, but only with rules you set. This page explains where a price comes from and suggests a setup that protects your margin.

## Where a client's price comes from

```mermaid
flowchart LR
    A[Reseller cost<br>GoGetSSL, USD] --> B[Convert to<br>your currency]
    B --> C[+ margin<br>+ minimum profit<br>+ rounding]
    C --> D[Base price<br>stored in WHMCS]
    D --> E[+ client markup<br>at checkout]
    E --> F[+ WHMCS promotions<br>and taxes]
```

1. **Reseller cost**: the GoGetSSL price of the product and term, in USD.
2. **Conversion**: to each WHMCS currency, with the WHMCS exchange rates (or the module's own rate when WHMCS has no USD currency).
3. **Margin, minimum profit and rounding** from [Settings – Finance](Settings-Finance), or the product's own margin. This applies when **Auto** pricing is on; with Auto off, your hand-typed price is used instead.
4. **Base price**: what the [Pricing](Pricing) page shows and WHMCS stores.
5. **Markup**: an optional percentage for chosen clients or products, added at checkout ([Client Markups](Client-Markups)).
6. **WHMCS**: promotions and taxes, as for any product.

## The one trap to avoid

> **Watch out:** every imported product starts with **Auto** pricing on. The daily price update reprices it with the product's own margin or, when it has none, the **Default margin**. **An empty Default margin counts as 0%.** If you imported with a 40% margin but left the Default margin empty, your products sell at cost from the next day.
>
> Set the Default margin in [Settings – Finance](Settings-Finance) **before** you import, and make it the same as the margin you choose in the Import dialog.

## Recommended setup

These are suggestions to start from, not defaults. Adjust them to your market.

| Rule | Default | Suggested | Why |
|------|---------|-----------|-----|
| Default margin | empty (= 0%) | 30–50% | Your normal profit on every product with Auto on. |
| Minimum profit per certificate | 0 (off) | about 5 USD | A percentage of a cheap DV certificate is only cents. This guarantees a minimum. |
| Lower margin per extra year | 0 | 0–5 points | A slightly lower margin on 2- and 3-year terms makes them more attractive and locks clients in for longer. |
| Price rounding | none | up to .99 or .95 | Tidy, deliberate-looking prices. Rounding only goes up. |
| When a price is below cost | Tell me only | Raise the price automatically, if you don't read admin e-mails daily | Stops you from losing money on every sale after a cost increase. |
| Existing services renew at | Keep the ordered price | **Update only when below cost** | Loyal clients keep their price; you never renew at a loss. |
| Currency safety buffer | 0 | 2–3% for shops that don't sell in USD | Covers exchange-rate moves between two daily updates. |

The field reference for these rules is on [Settings – Finance](Settings-Finance).

## Auto or manual prices?

| | Auto pricing (default) | Manual prices |
|-|-----------------------|---------------|
| How | Ticked **Auto** on the Pricing page | Unticked **Auto**, type the prices |
| Follows cost changes | Yes, daily | No, unless "Keep margin when costs change" is on |
| Good for | Most of the catalogue | A few products with a deliberate price, for example a loss leader or a round promo price |
| Risk | The trap above | Falling below cost after a price rise; the below-cost check warns you |

> **Tip:** a common mix is Auto for everything, with a product margin (Products page, **Profit Margin (%)**) for the few products where you want a different margin. That way you never have to type prices.

## Price changes and existing clients

When you change a price, WHMCS keeps charging existing services the price they were ordered at. The **Existing services renew at** setting decides what happens at their next renewal:

- **Keep the ordered price** (default): kindest to clients, but after a GoGetSSL price rise you may renew below cost.
- **Update only when below cost** (recommended): the price stays until it no longer covers your cost.
- **Always the current price**: every renewal uses today's price list, up and down.

With **E-mail the client before a price goes up** on, clients are told before a higher renewal price applies. That avoids surprised clients and cancellations.

## Common questions

**My prices changed overnight.** That's the daily price update with Auto pricing; see the trap above.

**I want one price everywhere, for example 9.99.** Untick Auto for that product and type the price. Turn on the below-cost e-mail so you know if GoGetSSL's cost ever goes above it.

**Should I show the 2- and 3-year terms?** Usually yes. Clients who pay for several years renew less often, so fewer of them are lost at renewal. Reissues inside a multi-year order are free, and the client is reminded when one is due.

## Related pages

- [Pricing](Pricing): the pricing grid, manual prices, CSV
- [Settings – Finance](Settings-Finance): all pricing rules, currencies and balance warnings
- [Client Markups](Client-Markups)
