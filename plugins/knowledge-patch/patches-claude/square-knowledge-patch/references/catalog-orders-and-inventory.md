# Catalog, orders, and inventory

## Modifier quantities, defaults, and visibility

Set list-level quantity and selection rules with
`CatalogModifierList.allow_quantities`, `min_selected_modifiers`, and
`max_selected_modifiers`. Use `hidden_from_customer` for list visibility and
migrate from deprecated `selection_type` and `max_quantity`. (connect-api-2025)

- `CatalogModifier` gains `hidden_online` and `on_by_default` for modifier defaults.
- `CatalogItemModifierListInfo` gains `allow_quantities`, `is_conversational`, and
  `hidden_from_customer_override`. Migrate from its `hidden_from_customer` field.
- `CatalogModifierOverride` uses `hidden_online_override` and
  `on_by_default_override` in place of its deprecated `hidden_online` and
  `on_by_default` fields.

[Catalog modifiers](https://developer.squareup.com/docs/catalog-api/enable-modifiers-on-items)

## Nested modifiers (Beta)

Follow `CatalogModifier.child_modifier_list_ids` for multi-step modifier choices.
Set `include_options` on `BatchRetrieveCatalogObjects`, `SearchCatalogItems`, or
`SearchCatalogObjects` to return related modifier lists for requested items,
variations, and modifier lists. (connect-api-2026)

`CatalogModifier.child_modifier_list_ids` now accepts up to 15 child modifier
lists per modifier, up from 5. This limit is also beta.
(2026-11-square-release-notes)

[Nested modifiers](https://developer.squareup.com/docs/catalog-api/manage-nested-modifiers)

## Item and kitchen display fields

Use `CatalogItem.is_alcoholic` to identify alcoholic items. (connect-api-2025)

Use `kitchen_name` on `CatalogItem`, `CatalogItemVariation`, and `CatalogModifier`
to supply kitchen display names. `CatalogItem` also exposes `buyer_facing`.
(connect-api-2026)

[Kitchen display names](https://developer.squareup.com/docs/catalog-api/manage-menus#kitchen-display-names)

### KDS modifier colors (Beta)

Set `CatalogModifier.kitchen_color` to a value from `CatalogModifierColor` to
change the modifier's text color on the kitchen display. The color applies only
to the display. (2026-11-square-release-notes)

[KDS color API update](https://developer.squareup.com/docs/changelog/connect-logs/2026-11-18#api-updates)

## Order service charges and taxes

Use `OrderLineItem.blocked_service_charges` to exclude a line item from ad hoc
service charges. `OrderLineItemAppliedTax.auto_applied` identifies automatically
applied taxes, and `OrderReturnServiceCharge.type` exposes the returned service
charge type. (connect-api-2026)

[Order API updates](https://developer.squareup.com/docs/changelog/connect-logs/2026-01-22#api-updates)

## In-store order fulfillment (Closed Beta)

Use `IN_STORE` for orders buyers receive at the seller's location at the time
of sale. Writing these fulfillments requires enrollment in the closed beta.
(connect-api-2026)

[Fulfillment API update](https://developer.squareup.com/docs/changelog/connect-logs/2026-07-15#api-updates)

## Variation vendor information (Beta)

Use `CatalogItemVariation.vendor_information` to access the default unit cost,
vendor, and vendor code for an item variation. (connect-api-2026)

[Vendor information](https://developer.squareup.com/docs/catalog-api/manage-vendor-information)

## Stock receiving costs and corrections (Beta)

Record `cost_money` and `vendor_id` on stock-receiving adjustments with an active
Retail Plus, Restaurants Plus, or Restaurants Premium subscription.
Use `UpdateInventoryAdjustment` to edit `quantity`, `cost_money`, `vendor_id`, or
`reason_id` on an existing adjustment. (connect-api-2026)

[Inventory costs and vendors](https://developer.squareup.com/docs/inventory-api/track-costs-and-vendors)

## Inventory adjustment reasons (Beta)

Set `InventoryAdjustment.reason_id` to categorize an adjustment with a standard
or seller-defined reason, and filter change history by `reason_ids`.
The `/v2/inventory/adjustment-reasons` endpoints support listing, retrieving,
creating, updating, deleting, and restoring reasons. (connect-api-2026)

[Inventory adjustment reasons](https://developer.squareup.com/docs/inventory-api/adjustment-reasons)

## Inventory change sorting (Beta)

Pass `sort` to `BatchRetrieveInventoryChanges` to order results by `occurred_at`.
(connect-api-2026)

[Inventory sorting API update](https://developer.squareup.com/docs/changelog/connect-logs/2026-07-15#api-updates)

## Cross-location inventory adjustments

Starting with API version `2026-07-15`, handle cross-location movements as
`ADJUSTMENT` records with `from_location_id` and `to_location_id` after retirement
of `TRANSFER`, `InventoryTransfer`, `RetrieveInventoryTransfer`, and
`InventoryAdjustment.location_id`.
Inventory responses now also expose the `UNTRACKED` state and system-generated
inferred and component adjustments. (connect-api-2026)

[Cross-location inventory API update](https://developer.squareup.com/docs/changelog/connect-logs/2026-07-15#api-updates)

## Channels and transfer orders

Use the Channels API to look up the marketing, sales, and fulfillment channels
through which a seller's catalog items are sold and delivered. (connect-api-2025)

[Channels API reference](https://developer.squareup.com/reference/square/channels-api)

**Beta:** The Transfer Orders API manages and tracks inventory movements between
a seller's locations. (connect-api-2025)

[Transfer Orders API reference](https://developer.squareup.com/reference/square/transfer-order-api)
