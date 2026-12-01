# Catalog, orders, and inventory

## Item properties and kitchen displays

### Alcoholic catalog items (connect-api-2025)

Use `CatalogItem.is_alcoholic` to identify alcoholic items.

### Kitchen display fields (connect-api-2026)

Use `kitchen_name` on `CatalogItem`, `CatalogItemVariation`, and `CatalogModifier` to supply kitchen display names. `CatalogItem` also exposes `buyer_facing`. [Kitchen display names](https://developer.squareup.com/docs/catalog-api/manage-menus#kitchen-display-names)

### KDS modifier colors (Beta) (2026-11-square-release-notes)

Set `CatalogModifier.kitchen_color` to a value from `CatalogModifierColor` to change the modifier’s text color on the kitchen display. The color applies only to the display. [API updates](https://developer.squareup.com/docs/changelog/connect-logs/2026-11-18#api-updates)

## Modifier rules and nesting

### Catalog modifier quantities and overrides (connect-api-2025)

Set quantity and selection rules at the list level with `CatalogModifierList.allow_quantities`, `min_selected_modifiers`, and `max_selected_modifiers`. Use `hidden_from_customer` for list visibility and migrate from the deprecated `selection_type` and `max_quantity`.
- `CatalogModifier` gains `hidden_online` and `on_by_default` for modifier defaults.
- `CatalogItemModifierListInfo` gains `allow_quantities`, `is_conversational`, and `hidden_from_customer_override`. Migrate from `hidden_from_customer`.
- `CatalogModifierOverride` uses `hidden_online_override` and `on_by_default_override` in place of its deprecated `hidden_online` and `on_by_default` fields. [Catalog modifiers](https://developer.squareup.com/docs/catalog-api/enable-modifiers-on-items)

### Nested catalog modifiers (Beta) (connect-api-2026; 2026-11-square-release-notes)

Follow `CatalogModifier.child_modifier_list_ids` for multi-step modifier choices. Set `include_options` on `BatchRetrieveCatalogObjects`, `SearchCatalogItems`, or `SearchCatalogObjects` to return related modifier lists for requested items, variations, and modifier lists. [Nested modifiers](https://developer.squareup.com/docs/catalog-api/manage-nested-modifiers)

`CatalogModifier.child_modifier_list_ids` now accepts up to 15 child modifier lists per modifier, up from 5. [Manage nested modifiers](https://developer.squareup.com/docs/catalog-api/manage-nested-modifiers)

## Orders, charges, and fulfillment

### Order service charges and taxes (connect-api-2026)

Use `OrderLineItem.blocked_service_charges` to exclude a line item from ad hoc service charges. `OrderLineItemAppliedTax.auto_applied` identifies automatically applied taxes, and `OrderReturnServiceCharge.type` exposes the returned service charge type. [January API updates](https://developer.squareup.com/docs/changelog/connect-logs/2026-01-22#api-updates)

### In-store order fulfillment (Closed Beta) (connect-api-2026)

Use the `IN_STORE` fulfillment type for orders buyers receive at the seller's location at the time of sale. Writing these fulfillments requires enrollment in the closed beta. [July API updates](https://developer.squareup.com/docs/changelog/connect-logs/2026-07-15#api-updates)

## Inventory movements, costs, and history

### Cross-location inventory adjustments (connect-api-2026)

Starting with API version `2026-07-15`, handle cross-location movements as `ADJUSTMENT` records with `from_location_id` and `to_location_id` after the retirement of `TRANSFER`, `InventoryTransfer`, `RetrieveInventoryTransfer`, and `InventoryAdjustment.location_id`. Inventory responses now also expose the `UNTRACKED` state and system-generated inferred and component adjustments. [July API updates](https://developer.squareup.com/docs/changelog/connect-logs/2026-07-15#api-updates)

### Transfer Orders API (connect-api-2025)

The beta Transfer Orders API manages and tracks inventory movements between a seller's locations. [Transfer Orders API reference](https://developer.squareup.com/reference/square/transfer-order-api)

### Catalog variation vendor information (Beta) (connect-api-2026)

Use `CatalogItemVariation.vendor_information` to access the default unit cost, vendor, and vendor code for an item variation. [Vendor information](https://developer.squareup.com/docs/catalog-api/manage-vendor-information)

### Stock receiving costs and corrections (Beta) (connect-api-2026)

Record `cost_money` and `vendor_id` on stock-receiving adjustments with an active Retail Plus, Restaurants Plus, or Restaurants Premium subscription. Use `UpdateInventoryAdjustment` to edit `quantity`, `cost_money`, `vendor_id`, or `reason_id` on an existing adjustment. [Inventory costs and vendors](https://developer.squareup.com/docs/inventory-api/track-costs-and-vendors)

### Inventory adjustment reasons (Beta) (connect-api-2026)

Set `InventoryAdjustment.reason_id` to categorize an adjustment with a standard or seller-defined reason, and filter change history by `reason_ids`. The `/v2/inventory/adjustment-reasons` endpoints support listing, retrieving, creating, updating, deleting, and restoring reasons. [Inventory adjustment reasons](https://developer.squareup.com/docs/inventory-api/adjustment-reasons)

### Inventory change sorting (Beta) (connect-api-2026)

Pass `sort` to `BatchRetrieveInventoryChanges` to order results by `occurred_at`. [July API updates](https://developer.squareup.com/docs/changelog/connect-logs/2026-07-15#api-updates)
