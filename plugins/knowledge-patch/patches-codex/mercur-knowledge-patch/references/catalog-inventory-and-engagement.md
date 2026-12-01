# Catalog, inventory, and engagement

## Catalog entities and product changes

### Global product catalog and brands

(0.9.0) Mercur has a global product catalog with settings in the Admin panel. Brands are a dedicated catalog entity that can be managed separately.

### Product attributes and batch updates

(1.0.0) The catalog supports product attributes for recording properties of products.

(2026-09-mercurjs-mercur-release-notes) Product attribute batch updates accept `value_ids`.

### Product drafts and approval requests

(0.9.0) Products can be saved as drafts and imported or exported. The Admin panel has a Requests area for product creation and edit approvals, and product imports can create approval requests.

### Vendor product-edit validation

(2026-09-mercurjs-mercur-release-notes) Vendor product-edit workflows expose a `validate` hook for custom validation.

### Product-change action status

(2026-09-mercurjs-mercur-release-notes) Product-change actions stay unapplied when Mercur has no handler for them.

### Admin product deletion and offer cleanup

(2026-10-mercurjs-mercur-release-notes) `DELETE /admin/products/:id` goes through the product change pipeline and returns an error while the product has a pending change. Deleting the product soft-deletes its seller offers.

### Seller catalog visibility

(2026-10-mercurjs-mercur-release-notes) A published, allowlisted product restricted to other stores is hidden from its creator once the restriction applies.

### Product changes inbox

(2026-11-mercurjs-mercur-release-notes) With `product_request` enabled, Products → Inbox lists new proposals and pending edits or deletions via `GET /admin/product-changes`, with search, Type, Store, and date filters, sorting, and pagination. The Vendor list starts newest-first, and it and the detail page show the operator's Changes requested message until resubmission. Edits to draft and proposed products apply immediately.

### Product and seller events

(2026-11-mercurjs-mercur-release-notes) Admin publication emits `product.published`. Seller `created` and `updated` events fire again in v2.4.1 for subscribers and cache invalidation.

## Offers, inventory, and availability

### Offer creation and seller allowlists

(2026-11-mercurjs-mercur-release-notes) `createOffersWorkflow` rejects products restricted to other sellers and products rejected by the operator. Products without a seller link remain open to all sellers.

### Offer price validation

(2026-09-mercurjs-mercur-release-notes) Offer prices must be greater than zero, and offer price fields accept a decimal comma. The Vendor panel's Create offers form skips variants without a price.

### Handling time and marketplace inheritance

(2026-09-mercurjs-mercur-release-notes) Set `leadtime_to_ship` on an offer to specify the number of business days until handoff to the carrier. When the offer omits it, Mercur uses the seller's `default_leadtime_to_ship`, which defaults to `2`.

(2026-11-mercurjs-mercur-release-notes) `GET /store/offers` returns `effective_leadtime_to_ship`, using the offer value, the seller store value, then the marketplace default in Settings → Marketplace. New sellers start with `default_leadtime_to_ship: null` and inherit the marketplace default, which existing sellers can inherit by clearing their current value. Restore any explicit values of `2` cleared by the v2.3.9 canary migration.

### Seller inventory and reservations

(0.9.0) Inventory items link to sellers, and sellers have their own stock locations. Inventory supports batch stock edits and reservation management.

### Offer inventory attributes

(2026-10-mercurjs-mercur-release-notes) Offer inventory items inherit shipping and customs attributes from the associated product variant.

### Offer conditions and panel controls

(2026-10-mercurjs-mercur-release-notes) Run the v2.3.7 migrations to add `offer_condition` and `offer.condition_id` and seed a default `new` condition. Operators manage conditions via `/admin/offer-conditions` with `code`, `label`, `is_active`, and `rank`. Sellers set an active `condition_id` when creating or updating an offer. Admin, Vendor, and Store offer APIs return `condition` with `id`, `code`, and `label`, and support filtering by `condition_id`.

Deletion is refused while offers use a condition. Deactivating a condition preserves existing assignments and blocks new assignments. The create, update, and delete workflows expose hooks, including hooks on `createOfferConditionsWorkflow`, and condition changes emit `offer_condition.*` events.

(2026-11-mercurjs-mercur-release-notes) Operators manage conditions under Settings → Offer Conditions, and vendors can select a condition when creating or editing an offer in the Vendor panel.

### Offer availability and cart validation

(2026-11-mercurjs-mercur-release-notes) `GET /store/offers` reports availability after subtracting reserved stock. Add-to-cart checks the cart's combined demand per inventory item, and v2.4.1 rejects adding a second offer for a variant already in the cart.

### Offer price and refund hooks

(2026-11-mercurjs-mercur-release-notes) Use `offerPricesUpserted` to react to offer price updates, and read previous values, snapshots, and `updated_by` from the other offer hooks. The `paymentRefunded` hook adds `is_replay`.

## Search, indexing, and synchronization

### Algolia product and inventory updates

(0.9.0) Mercur integrates Algolia for product search and synchronizes product updates to the search index.

(1.0.0) Modifying inventory items now triggers an Algolia index update.

### Index migration and full sync

(2026-11-mercurjs-mercur-release-notes) For v2.4.1, run `medusa db:migrate` to create and backfill the writable `offer_seller` and `offer_product` links and hash existing member invites. Then trigger a full index sync with `POST /admin/index/sync` to ingest existing sellers and offers.

### Product and offer index filters

(2026-11-mercurjs-mercur-release-notes) Admin, Vendor, and Store product lists and the Store offer list use the Medusa index for cross-module filters including seller allowlists, sales channels, seller status, and scheduled closures. Indexed Admin and Vendor product lists return an exact `count`. The API app and basic template declare `@medusajs/index` and `@medusajs/caching-redis` as direct dependencies.

### Seller and offer statistics and delta sync

(2026-11-mercurjs-mercur-release-notes) Use `getStatistics` on the seller or offer module, or call `GET /admin/sellers/statistics` or `GET /admin/offers/statistics`. Admin seller and offer lists support `deleted_at` and `with_deleted` for syncing removals.

### Deleted linked entities

(1.0.0) Results that include linked entities filter out records that have been deleted.

## Merchandising and customer engagement

### Vendor merchandising

(0.9.0) Vendors can manage their own promotions, campaigns, and price lists. Mercur also supports customer groups.

### Promotion selection and cart scope

(1.0.0) When a seller creates a promotion, product selection is limited to that seller's own products. Promotions also support filtering customer groups.

(2026-10-mercurjs-mercur-release-notes) Every cart refresh limits seller promotions to the issuing seller's items, including automatic promotions and promotions without seller-specific target rules.

### Seller and product reviews and review limit

(0.9.0) The review system supports reviews of both sellers and products.

(1.0.0) Mercur allows one review per order.

### Wishlists

(0.9.0) Mercur includes a wishlist module for customers to save products.

### Resend email

(0.9.0) Mercur integrates Resend for sending email.

### TalkJS conversations

(0.9.0) Mercur exposes a conversation endpoint for TalkJS integration.
