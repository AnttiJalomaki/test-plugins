# Catalog, Transactions, and Tax

## Product and price snapshots

A subscription item's product and complete price objects represent the state at the time the item was added. Fetch the catalog entities separately if the current data is needed.

## Non-catalog charge items

Supply price or product attributes to charge non-catalog items on transactions and one-time subscription charges. Recurring non-catalog items can also be added when updating a subscription.

## One-off transaction discounts

Pass a discount object when creating or updating a transaction to apply a discount without creating a catalog entry.

## Discount groups

Use the API to create groups and assign discounts to them. Groups can also be fetched by ID, renamed, and archived.

## Case-insensitive discount codes

Treat different casings of the same discount code as equivalent in both the API and checkout.

## Subscription proration and signed totals

Prorated subscription changes are recorded on transactions. Transaction item quantities, item amounts, and totals can be negative.

## Automatic tax localization

Prices can display tax-inclusive or tax-exclusive amounts based on the customer's location. Set automatic tax localization as the account default in the dashboard to apply it to new prices.

## Tax after credits

Use the tax-after-credits field in transaction totals to read the tax the customer was charged after applying credits.

## Tax-exclusive partial refunds

Set `tax_mode` on a partial refund adjustment to specify that the amounts exclude tax. The service calculates tax on those amounts.

## Full-transaction adjustments

Create a refund or credit for the transaction grand total without enumerating its items.

## Adjustment webhook tax breakdown

Read `tax_rates_used` on adjustment webhooks for subtotals, taxes, and totals grouped by tax rate.

## Completed-transaction documents

Revise customer or business names, supplement address details, or add a tax or VAT number on PDFs for completed transactions. The PDF URL operation can request either inline browser display or an attachment download.
