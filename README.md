# AI GTM Price Ledger: open data

Public prices and price changes for AI sales and marketing (go-to-market) software, published by [Awesome Marketing Agents](https://awesomemarketingagents.com/). Snapshot: 2026-12-23.

| File (CSV and JSON) | What is in it | Rows |
| --- | --- | --- |
| `ai-gtm-prices` | List prices, unit prices, withdrawn prices, marketplace listings, contract terms and third-party estimates for 12 vendors. Each row has a source link and a date. | 54 |
| `price-changes` | Price changes seen in 2026, with the date, price and evidence before and after. Evidence is a Wayback Machine link or the SHA-256 hash of our saved copy. | 10 |
| `category-pricing-benchmarks` | 25th percentile, median and 75th percentile of the cheapest paid monthly plan, in 9 categories. `numeric_floor_tools` is the number of tools behind each row. | 9 |

## Before you use it

- These are published prices and terms, not what a given buyer paid. No row comes from a submitted quote.
- Prices are text, because the billing terms matter. Read the whole `value`, `before_price` or `after_price`, not only the first number.
- `as_of` is the date the price applies to or was last seen. Vendors change prices without notice, so open the source link before you rely on a row.
- Withdrawn prices, and prices before a change, come from the archived copy linked in the row. We did not reopen those copies for this snapshot.
- Known conflict: Profound's FAQ, read on 2026-12-22, gives $399 and $499 for its retired plans. Our rows say $99 and $399, from the archived pricing page of 2026-09-14.
- Rows with only a SHA-256 hash rest on our own saved copy, which is not in this repository.
- The benchmarks are category figures. We do not publish a source link for each tool behind them.

How we collect and check prices: [methodology](https://awesomemarketingagents.com/methodology/). Readable versions: [prices](https://awesomemarketingagents.com/prices/) and [price changes](https://awesomemarketingagents.com/price-changes/).

## License and citation

[CC BY 4.0](LICENSE). You may reuse the data, including commercially, if you credit the source with a link:

> Awesome Marketing Agents, AI GTM Price Ledger, 2026-12-23, https://awesomemarketingagents.com/prices/

The license covers our data, not the vendors' own pages, names or trademarks.

To report a mistake, email hello@awesomemarketingagents.com with the row and a source.
