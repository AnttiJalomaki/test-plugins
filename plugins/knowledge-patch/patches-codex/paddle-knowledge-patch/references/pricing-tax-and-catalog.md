# Pricing, Tax, and Catalog

## Tax localization and credits

### Automatic tax localization

Prices can display tax-inclusive or tax-exclusive amounts based on the customer's location. Set automatic tax localization as the account default in the dashboard to apply it to new prices.

### Tax after credits

Use the tax-after-credits field in transaction totals to read the tax the customer was charged after applying credits.

## Discounts

### One-off transaction discounts

Pass a discount object when creating or updating a transaction to apply a discount without creating a catalog entry.

### Discount groups

Use the API to create groups and assign discounts to them. Groups can also be fetched by ID, renamed, and archived.

### Case-insensitive discount codes

Treat different casings of the same discount code as equivalent in both the API and checkout.

## Non-catalog items and catalog snapshots

### Non-catalog charge items

Supply price or product attributes to charge non-catalog items on transactions and one-time subscription charges. Recurring non-catalog items can also be added when updating a subscription.

### Product and price snapshots

A subscription item's product and complete price objects represent the state at the time the item was added. Fetch the catalog entities separately if the current data is needed.
