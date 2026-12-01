# Search and Engagement

## Index migration, filters, and caching

### Index migration and full sync (2026-11-mercurjs-mercur-release-notes)

For v2.4.1, run `medusa db:migrate` to create and backfill the writable `offer_seller` and `offer_product` links and hash existing member invites. Then trigger a full index sync with `POST /admin/index/sync` to ingest existing sellers and offers.

### Product and offer index filters (2026-11-mercurjs-mercur-release-notes)

Admin, Vendor, and Store product lists and the Store offer list use the Medusa index for cross-module filters including seller allowlists, sales channels, seller status, and scheduled closures. Indexed Admin and Vendor product lists return an exact `count`. The API app and basic template declare `@medusajs/index` and `@medusajs/caching-redis` as direct dependencies.

### Caching enabled by default (2026-11-mercurjs-mercur-release-notes)

In v2.4.1, `withMercur` enables the Medusa Caching Module, with product-list TTLs of 300 seconds for Store and 60 seconds for Admin and Vendor. Caching defaults to an in-memory store per instance, and `projectConfig.redisUrl` enables shared Redis caching across instances.

Disable caching with this config.

```ts
withMercur({ featureFlags: { caching: false } })
```

## Algolia synchronization

### Product and inventory index updates

Mercur integrates Algolia for product search and synchronizes product updates to the search index (0.9.0). Modifying inventory items also triggers an Algolia index update (1.0.0).

## Merchandising and seller promotion scope

### Vendor merchandising (0.9.0)

Vendors can manage their own promotions, campaigns, and price lists. Mercur also supports customer groups.

### Promotion filtering (1.0.0)

When a seller creates a promotion, product selection is limited to that seller's own products. Promotions also support filtering customer groups.

### Seller promotion scope (2026-10-mercurjs-mercur-release-notes)

Every cart refresh limits seller promotions to the issuing seller's items, including automatic promotions and promotions without seller-specific target rules.

## Email, conversations, and saved products

### Resend email (0.9.0)

Mercur integrates Resend for sending email.

### TalkJS conversations (0.9.0)

Mercur exposes a conversation endpoint for TalkJS integration.

### Wishlists (0.9.0)

Mercur includes a wishlist module for customers to save products.

## Customer reviews

### Seller and product reviews; order limit

The review system supports reviews of both sellers and products (0.9.0). Mercur allows one review per order (1.0.0).
