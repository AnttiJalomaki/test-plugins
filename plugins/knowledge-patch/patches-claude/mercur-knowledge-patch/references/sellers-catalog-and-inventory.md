# Sellers, Catalog, and Inventory

## Seller lifecycle and access permissions

### Seller lifecycle administration (1.0.0)

Mercur adds a seller management API. The platform can invite sellers to join and suspend existing sellers.

### Seller lifecycle and data permissions (2026-11-mercurjs-mercur-release-notes)

Use the lifecycle endpoints for `status` and `status_reason`, which were removed from `POST /admin/sellers/:id`. Changes to `is_premium` require `sellers.premium:edit`, and vendor access to payment and professional details uses `GET /vendor/sellers/:id` with `store:view`. Suspended or terminated sellers can access only `GET /vendor/sellers/me` in the Vendor API.

### Opt-in seller roles and permissions (2026-09-mercurjs-mercur-release-notes)

Starting in v2.3.4, enable RBAC explicitly if your marketplace uses seller roles and permissions.

```ts
withMercur({ featureFlags: { rbac: true } })
```

### Vendor API seller authorization (2026-10-mercurjs-mercur-release-notes)

Seller authorization applies to nested `fields` selections, product drafts, payment captures on split carts, and offer or inventory requests that reference items or locations.

### Vendor ownership and request validation (2026-11-mercurjs-mercur-release-notes)

Vendor routes check seller ownership across sales channels, collections, promotions, shipping options, price lists, returns, claims, exchanges, and reservations. Vendor order edits ignore client-supplied prices, vendor uploads accept images only, and vendor stock-location validators drop `address_id`.

### Invite tokens and response fields (2026-11-mercurjs-mercur-release-notes)

Member invites store single-purpose token hashes in `member_invite.token_hash`, and only create and resend responses return the token. Store `fields` selections exclude invite tokens, member emails, and bank and tax details. `GET /vendor/feature-flags` exposes an allowlist.

## Registration, team access, and onboarding

### Seller onboarding and team access (0.9.0)

Sellers can register and go through onboarding. Seller teams can invite members and use role-based access.

### Vendor registration and invitation fields (2026-10-mercurjs-mercur-release-notes)

Plugins can extend the vendor registration and invitation forms. Validate registration through `createSellerAccountWorkflow`'s `validate` hook. Invite acceptance accepts `additional_data` and exposes `validate` and `memberInviteAccepted` on `acceptMemberInviteWorkflow`.

### Vendor onboarding steps and handle (2026-11-mercurjs-mercur-release-notes)

Use the seller `onboarding` form zone in the custom-fields config to add, remove, reorder, or make step tabs optional. The store handle is now required and checked through `GET /vendor/sellers/handle-availability`.

### Vendor store access and currencies (2026-09-mercurjs-mercur-release-notes)

Since v2.3.3, pre-seller members can read vendor stores during onboarding. In v2.3.5, `GET /vendor/stores` returns the supported currencies used by the Vendor panel's onboarding Currency selector on Medusa 2.20.

### Seller email fallback (1.0.0)

When no seller email is set, Mercur uses the member's email address.

## Region assignments

### Seller region assignments (2026-11-mercurjs-mercur-release-notes)

Set the default region for new sellers under Settings → Store, and assign existing sellers explicitly from the seller page or with `POST /admin/sellers/:id/regions` and `{ "add": ["reg_…"] }`. `GET /vendor/regions` lists assigned regions only, `GET /vendor/regions/:id` returns `404` for unassigned regions, and setting vendor offer or shipping prices there returns `400`.

## Catalog, attributes, and approval workflows

### Global product catalog and brands (0.9.0)

Mercur has a global product catalog with settings in the Admin panel. Brands are a dedicated catalog entity that can be managed separately.

### Product attributes (1.0.0)

The catalog supports product attributes for recording properties of products.

### Product attribute batch updates (2026-09-mercurjs-mercur-release-notes)

Product attribute batch updates accept `value_ids`.

### Product drafts and approval requests (0.9.0)

Products can be saved as drafts and imported or exported. The Admin panel has a Requests area for product creation and edit approvals, and product imports can create approval requests.

### Product changes inbox (2026-11-mercurjs-mercur-release-notes)

With `product_request` enabled, Products → Inbox lists new proposals and pending edits or deletions via `GET /admin/product-changes`, with search, Type, Store, and date filters, sorting, and pagination. The Vendor list starts newest-first, and it and the detail page show the operator's Changes requested message until resubmission. Edits to draft and proposed products apply immediately.

### Vendor product-edit validation (2026-09-mercurjs-mercur-release-notes)

Vendor product-edit workflows expose a `validate` hook for custom validation.

### Product-change action status (2026-09-mercurjs-mercur-release-notes)

Product-change actions stay unapplied when Mercur has no handler for them.

### Admin product deletion and offer cleanup (2026-10-mercurjs-mercur-release-notes)

`DELETE /admin/products/:id` goes through the product change pipeline and returns an error while the product has a pending change. Deleting the product soft-deletes its seller offers.

### Seller catalog visibility (2026-10-mercurjs-mercur-release-notes)

A published, allowlisted product restricted to other stores is hidden from its creator once the restriction applies.

### Deleted linked entities (1.0.0)

Results that include linked entities filter out records that have been deleted.

## Offer eligibility, prices, and cart validation

### Offer creation and seller allowlists (2026-11-mercurjs-mercur-release-notes)

`createOffersWorkflow` rejects products restricted to other sellers and products rejected by the operator. Products without a seller link remain open to all sellers.

### Offer price validation (2026-09-mercurjs-mercur-release-notes)

Offer prices must be greater than zero, and offer price fields accept a decimal comma. The Vendor panel's Create offers form skips variants without a price.

### Offer-derived cart line prices (2026-09-mercurjs-mercur-release-notes)

In v2.3.5, `POST /store/carts/:id/line-items` returns `400` if the request includes `unit_price` or `compare_at_unit_price`. Remove both fields from storefront and integration requests, as Mercur derives line prices from the offer.

### Offer availability and cart validation (2026-11-mercurjs-mercur-release-notes)

`GET /store/offers` reports availability after subtracting reserved stock. Add-to-cart checks the cart's combined demand per inventory item, and v2.4.1 rejects adding a second offer for a variant already in the cart.

## Offer handling time

### Marketplace lead time default (2026-11-mercurjs-mercur-release-notes)

`GET /store/offers` returns `effective_leadtime_to_ship`, using the offer value, the seller store value, then the marketplace default in Settings → Marketplace. New sellers start with `default_leadtime_to_ship: null` and inherit the marketplace default, which existing sellers can inherit by clearing their current value. Restore any explicit values of `2` cleared by the v2.3.9 canary migration.

### Offer handling time (2026-09-mercurjs-mercur-release-notes)

Set `leadtime_to_ship` on an offer to specify the number of business days until handoff to the carrier. When the offer omits it, Mercur uses the seller's `default_leadtime_to_ship`, which defaults to `2`.

## Offer conditions

### Offer conditions (2026-10-mercurjs-mercur-release-notes)

Run the v2.3.7 migrations to add `offer_condition` and `offer.condition_id` and seed a default `new` condition. Operators manage conditions via `/admin/offer-conditions` with `code`, `label`, `is_active`, and `rank`. Sellers set an active `condition_id` when creating or updating an offer. Admin, Vendor, and Store offer APIs return `condition` with `id`, `code`, and `label`, and support filtering by `condition_id`.

Deletion is refused while offers use a condition. Deactivating a condition preserves existing assignments and blocks new assignments. The create, update, and delete workflows expose hooks, including hooks on `createOfferConditionsWorkflow`, and condition changes emit `offer_condition.*` events.

### Offer condition controls (2026-11-mercurjs-mercur-release-notes)

Operators manage conditions under Settings → Offer Conditions, and vendors can select a condition when creating or editing an offer in the Vendor panel.

## Inventory, reservations, and ownership checks

### Seller inventory and reservations (0.9.0)

Inventory items link to sellers, and sellers have their own stock locations. Inventory supports batch stock edits and reservation management.

### Offer inventory attributes (2026-10-mercurjs-mercur-release-notes)

Offer inventory items inherit shipping and customs attributes from the associated product variant.

### Vendor variant ownership checks (2026-09-mercurjs-mercur-release-notes)

`POST` and `DELETE` on `/vendor/products/:id/variants/:variant_id` return `404` for a variant outside the product named in the path.

### Vendor customer group membership checks (2026-09-mercurjs-mercur-release-notes)

Every customer ID in `add` and `remove` must be linked to the seller. `POST /vendor/customer-groups/:id/customers` returns `404` if any ID fails that check.

## Events, hooks, statistics, and synchronization

### Offer price and refund hooks (2026-11-mercurjs-mercur-release-notes)

Use `offerPricesUpserted` to react to offer price updates, and read previous values, snapshots, and `updated_by` from the other offer hooks. The `paymentRefunded` hook adds `is_replay`.

### Seller and offer statistics and delta sync (2026-11-mercurjs-mercur-release-notes)

Use `getStatistics` on the seller or offer module, or call `GET /admin/sellers/statistics` or `GET /admin/offers/statistics`. Admin seller and offer lists support `deleted_at` and `with_deleted` for syncing removals.

### Product and seller events (2026-11-mercurjs-mercur-release-notes)

Admin publication emits `product.published`. Seller `created` and `updated` events fire again in v2.4.1 for subscribers and cache invalidation.
