---
name: medusa-knowledge-patch
description: "Medusa"
---

# Medusa knowledge patch

## References

- [Compatibility and migrations](references/compatibility-and-migrations.md)
- [Authentication, runtime, and query](references/auth-runtime-and-query.md)
- [Carts, orders, workflows, and events](references/carts-orders-workflows-and-events.md)
- [Fulfillment, inventory, shipping, and tax](references/fulfillment-inventory-shipping-and-tax.md)
- [Payments, pricing, and promotions](references/payments-pricing-and-promotions.md)
- [Modules, models, and extensions](references/modules-models-and-extensions.md)
- [Admin, storefront, and tooling](references/admin-storefront-and-tooling.md)

## Breaking changes, deprecations, and upgrades

- [Required MikroORM 6 upgrade](references/compatibility-and-migrations.md#required-mikroorm-6-upgrade), [Bundled core dependencies](references/compatibility-and-migrations.md#bundled-core-dependencies), [Framework-owned Zod imports](references/compatibility-and-migrations.md#framework-owned-zod-imports), [Zod 4 for custom validators](references/compatibility-and-migrations.md#zod-4-for-custom-validators), [React 19 for direct Icons consumers](references/compatibility-and-migrations.md#react-19-for-direct-icons-consumers), [HTTP TypeScript declarations aligned with validators](references/compatibility-and-migrations.md#http-typescript-declarations-aligned-with-validators), [Corrected 2.22.5 package release](references/compatibility-and-migrations.md#corrected-2225-package-release)
- [Link and query API deprecations](references/auth-runtime-and-query.md#link-and-query-api-deprecations), [Query entry-point declaration filename](references/auth-runtime-and-query.md#query-entry-point-declaration-filename), [Application route overrides and middleware stacking](references/auth-runtime-and-query.md#application-route-overrides-and-middleware-stacking), [Legacy cache modules](references/auth-runtime-and-query.md#legacy-cache-modules), [Monorepo scaffolding](references/admin-storefront-and-tooling.md#monorepo-scaffolding), [Search correlation flag](references/auth-runtime-and-query.md#search-correlation-flag)
- [JavaScript SDK user creation](references/auth-runtime-and-query.md#javascript-sdk-user-creation), [Password reset token header](references/auth-runtime-and-query.md#password-reset-token-header), [Password reset event actor type](references/auth-runtime-and-query.md#password-reset-event-actor-type), [Field filtering without RBAC](references/auth-runtime-and-query.md#field-filtering-without-rbac)
- [Payment Module fields](references/payments-pricing-and-promotions.md#payment-module-fields), [Payment session request context](references/payments-pricing-and-promotions.md#payment-session-request-context), [Invalid promotion codes return HTTP 400](references/payments-pricing-and-promotions.md#invalid-promotion-codes-return-http-400)
- [Product update ordering regression](references/modules-models-and-extensions.md#product-update-ordering-regression), [Nullable Store variant inventory](references/fulfillment-inventory-shipping-and-tax.md#nullable-store-variant-inventory), [Fulfillment and payment status filters](references/carts-orders-workflows-and-events.md#fulfillment-and-payment-status-filters), [Unused order IDs in HTTP request types](references/carts-orders-workflows-and-events.md#unused-order-ids-in-http-request-types), [Line items in order lists](references/carts-orders-workflows-and-events.md#line-items-in-order-lists), [Shipping required at checkout](references/carts-orders-workflows-and-events.md#shipping-required-at-checkout)
- [Inventory location-level batch payload](references/fulfillment-inventory-shipping-and-tax.md#inventory-location-level-batch-payload), [Delivery marking request body](references/fulfillment-inventory-shipping-and-tax.md#delivery-marking-request-body), [Required product shipping profiles](references/fulfillment-inventory-shipping-and-tax.md#required-product-shipping-profiles), [Base64 payloads for Admin uploads](references/admin-storefront-and-tooling.md#base64-payloads-for-admin-uploads), [Shipping option type relation](references/fulfillment-inventory-shipping-and-tax.md#shipping-option-type-relation), [File size in S3 presigned upload URLs](references/admin-storefront-and-tooling.md#file-size-in-s3-presigned-upload-urls)

## Common workflows

- [Database migrations and restores](references/compatibility-and-migrations.md#database-migrations-and-restores)
- [OAuth and CORS](references/auth-runtime-and-query.md#oauth-and-cors), [Caching](references/auth-runtime-and-query.md#caching), [Experimental cross-module filters](references/auth-runtime-and-query.md#experimental-cross-module-filters), [Search Module and storefront search](references/auth-runtime-and-query.md#search-module-and-storefront-search)
- [Cart workflow validation hooks](references/carts-orders-workflows-and-events.md#cart-workflow-validation-hooks), [Draft order API and workflows](references/carts-orders-workflows-and-events.md#draft-order-api-and-workflows), [Workflow execution and recovery](references/carts-orders-workflows-and-events.md#workflow-execution-and-recovery), [Events and subscribers](references/carts-orders-workflows-and-events.md#events-and-subscribers)
- [Inventory and stock locations](references/fulfillment-inventory-shipping-and-tax.md#inventory-and-stock-locations), [Shipping options and profiles](references/fulfillment-inventory-shipping-and-tax.md#shipping-options-and-profiles)
- [Payment collections, sessions, and webhooks](references/payments-pricing-and-promotions.md#payment-collections-sessions-and-webhooks), [Workflow pricing context](references/payments-pricing-and-promotions.md#workflow-pricing-context), [Open-source Loyalty plugin](references/payments-pricing-and-promotions.md#open-source-loyalty-plugin)
- [Plugin development](references/modules-models-and-extensions.md#plugin-development), [Module links](references/modules-models-and-extensions.md#module-links), [Admin extensions and views](references/admin-storefront-and-tooling.md#admin-extensions-and-views)
