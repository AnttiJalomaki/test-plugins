---
name: medusa-knowledge-patch
description: Release-specific guidance for upgrading Medusa and developing Medusa applications.
---

# Medusa

Load this skill when upgrading Medusa or checking which behavior applies to a release.

## Reference index

- [Admin, plugins, and UI](references/admin-plugins-and-ui.md)
- [API, authentication, HTTP types, and SDK](references/api-auth-and-sdk.md)
- [Carts, orders, and workflows](references/carts-orders-and-workflows.md)
- [Events, notifications, and files](references/events-notifications-and-files.md)
- [Fulfillment, inventory, shipping, and tax](references/fulfillment-inventory-shipping-and-tax.md)
- [Modules, data modeling, catalog, and Query](references/modules-modeling-and-query.md)
- [Payments, pricing, and promotions](references/payments-pricing-and-promotions.md)
- [Upgrades, runtime, configuration, and CLI](references/upgrades-runtime-and-cli.md)

## Breaking changes and upgrade checks

- [Required MikroORM 6 upgrade](references/upgrades-runtime-and-cli.md#required-mikroorm-6-upgrade), [Bundled core dependencies](references/upgrades-runtime-and-cli.md#bundled-core-dependencies), [Corrected 2.22.5 package release](references/upgrades-runtime-and-cli.md#corrected-2225-package-release)
- [Required product shipping profiles](references/fulfillment-inventory-shipping-and-tax.md#required-product-shipping-profiles), [Order line-item adjustment migration](references/carts-orders-and-workflows.md#order-line-item-adjustment-migration), [Shipping required at checkout](references/carts-orders-and-workflows.md#shipping-required-at-checkout)
- [Payment Module fields](references/payments-pricing-and-promotions.md#payment-module-fields), [Typed payment provider inputs and errors](references/payments-pricing-and-promotions.md#typed-payment-provider-inputs-and-errors), [Payment session request context](references/payments-pricing-and-promotions.md#payment-session-request-context), [Customer payment account holders](references/payments-pricing-and-promotions.md#customer-payment-account-holders)
- [Inventory location-level batch payload](references/fulfillment-inventory-shipping-and-tax.md#inventory-location-level-batch-payload), [Delivery marking request body](references/fulfillment-inventory-shipping-and-tax.md#delivery-marking-request-body), [Shipping option type relation](references/fulfillment-inventory-shipping-and-tax.md#shipping-option-type-relation)
- [JavaScript SDK user creation](references/api-auth-and-sdk.md#javascript-sdk-user-creation), [Password reset token header](references/api-auth-and-sdk.md#password-reset-token-header), [Password reset event actor type](references/events-notifications-and-files.md#password-reset-event-actor-type)
- [Fulfillment and payment status filters](references/api-auth-and-sdk.md#fulfillment-and-payment-status-filters), [Unused order IDs in HTTP request types](references/api-auth-and-sdk.md#unused-order-ids-in-http-request-types), [HTTP TypeScript declarations aligned with validators](references/api-auth-and-sdk.md#http-typescript-declarations-aligned-with-validators)
- [Product update ordering regression](references/modules-modeling-and-query.md#product-update-ordering-regression), [Invalid promotion codes return HTTP 400](references/payments-pricing-and-promotions.md#invalid-promotion-codes-return-http-400), [Nullable Store variant inventory](references/fulfillment-inventory-shipping-and-tax.md#nullable-store-variant-inventory)
- [Object arguments for entity refetching](references/modules-modeling-and-query.md#object-arguments-for-entity-refetching), [Zod 4 for custom validators](references/api-auth-and-sdk.md#zod-4-for-custom-validators)
- [React Router dependency upgrade](references/admin-plugins-and-ui.md#react-router-dependency-upgrade), [React 19 for direct Icons consumers](references/admin-plugins-and-ui.md#react-19-for-direct-icons-consumers), [Field filtering without RBAC](references/api-auth-and-sdk.md#field-filtering-without-rbac)

## Deprecations

- [Link and query API deprecations](references/modules-modeling-and-query.md#link-and-query-api-deprecations), [Application route overrides and middleware stacking](references/api-auth-and-sdk.md#application-route-overrides-and-middleware-stacking)
- [Early-preview caching](references/upgrades-runtime-and-cli.md#early-preview-caching), [Legacy cache modules](references/upgrades-runtime-and-cli.md#legacy-cache-modules)
- [Monorepo scaffolding](references/upgrades-runtime-and-cli.md#monorepo-scaffolding)

## Common workflows

- [Scaffolding and CLI](references/upgrades-runtime-and-cli.md#scaffolding-and-cli), [Migrations and Medusa Cloud](references/upgrades-runtime-and-cli.md#migrations-and-medusa-cloud)
- [Plugin development and packaging](references/admin-plugins-and-ui.md#plugin-development-and-packaging), [Admin routes and UI dependencies](references/admin-plugins-and-ui.md#admin-routes-and-ui-dependencies)
- [Authentication and customer accounts](references/api-auth-and-sdk.md#authentication-and-customer-accounts), [Routes, middleware, and permissions](references/api-auth-and-sdk.md#routes-middleware-and-permissions)
- [Module links, data models, and generated types](references/modules-modeling-and-query.md#module-links-data-models-and-generated-types), [Query and Index](references/modules-modeling-and-query.md#query-and-index), [Search Module](references/modules-modeling-and-query.md#search-module)
- [Carts and checkout](references/carts-orders-and-workflows.md#carts-and-checkout), [Draft orders](references/carts-orders-and-workflows.md#draft-orders), [Workflow execution, retries, and locking](references/carts-orders-and-workflows.md#workflow-execution-retries-and-locking)
- [Payment webhooks and checkout](references/payments-pricing-and-promotions.md#payment-webhooks-and-checkout), [Pricing rules, context, price lists, and currencies](references/payments-pricing-and-promotions.md#pricing-rules-context-price-lists-and-currencies), [Promotion rules, discounts, budgets, and codes](references/payments-pricing-and-promotions.md#promotion-rules-discounts-budgets-and-codes)
- [Shipping profiles and options](references/fulfillment-inventory-shipping-and-tax.md#shipping-profiles-and-options), [Stock locations and inventory reservations](references/fulfillment-inventory-shipping-and-tax.md#stock-locations-and-inventory-reservations)
- [Event emission and processing](references/events-notifications-and-files.md#event-emission-and-processing), [Notification delivery](references/events-notifications-and-files.md#notification-delivery), [File uploads and providers](references/events-notifications-and-files.md#file-uploads-and-providers)
