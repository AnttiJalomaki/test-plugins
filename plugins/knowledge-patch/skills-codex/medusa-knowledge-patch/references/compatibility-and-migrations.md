# Compatibility and migrations

## Dependency and runtime upgrades

### MikroORM dependencies and framework exports

*(2.4.0)*

When upgrading to 2.4.0, update the MikroORM entries in `package.json` alongside the application packages. Run your package manager's install command to refresh the lockfile.

```json
{
  "dependencies": {
    "@mikro-orm/core": "6.4.3",
    "@mikro-orm/knex": "6.4.3",
    "@mikro-orm/migrations": "6.4.3",
    "@mikro-orm/postgresql": "6.4.3"
  },
  "devDependencies": {
    "@mikro-orm/cli": "6.4.3"
  }
}
```

*(2.11.0)*

When upgrading, remove `@mikro-orm/core`, `@mikro-orm/knex`, `@mikro-orm/migrations`, `@mikro-orm/postgresql`, `@mikro-orm/cli`, `awilix`, and `pg` from your project's dependencies and reinstall. The runtime supplies these through `@medusajs/deps`. [Dependency bundling](https://github.com/medusajs/medusa/pull/13439)

Update imports and `require` calls to use `@medusajs/framework/mikro-orm/<subpath>`, `@medusajs/framework/awilix`, and `@medusajs/framework/pg`. For OpenTelemetry's `instrumentation-pg`, `resources`, `sdk-node`, and `sdk-trace-node`, use the corresponding `@medusajs/framework/opentelemetry/<subpath>` exports.

```ts
import { Migration } from "@medusajs/framework/mikro-orm/migrations"
import { asValue } from "@medusajs/framework/awilix"
```

### Framework Zod imports and validator migration

*(2.13.0)*

Use `@medusajs/framework/zod` in custom code to share the framework's Zod version and resolve it under pnpm's dependency isolation. The CLI can rewrite existing imports after you upgrade. [Framework export](https://github.com/medusajs/medusa/pull/14441) · [Codemod](https://github.com/medusajs/medusa/pull/14520)

```ts
import { z } from "@medusajs/framework/zod"
```

```sh
npx medusa codemod replace-zod-imports
```

*(2.14.0)*

Medusa upgrades its validators to Zod v4, and backends declaring `zod` directly should install `4.2.0`. Migrate custom schemas to the unified `error` option, pass an explicit key schema to `z.record`, and use `z.treeifyError(err)` for nested validation errors. [Zod v4 migration guide](https://zod.dev/v4/changelog)

```ts
import { z } from "@medusajs/framework/zod"

const schema = z.object({
  email: z.email({ error: "Enter a valid email address" }),
  labels: z.record(z.string(), z.string()),
})
```

### React and Icons compatibility

*(2.2.0)*

The UI and Icons packages now accept React 19 and React 19 release candidates as peer dependencies.

*(2.14.0)*

If your application installs `@medusajs/icons` directly and uses an earlier React version, upgrade to React 19 or pin the Icons package to an earlier release. [Icons upgrade](https://github.com/medusajs/medusa/pull/14791)

### Vite peer compatibility

*(2.6.0)*

The Vite peer dependency now accepts either Vite 5 or Vite 6.

### React Router dependency upgrade

*(2.13.0)*

If your project declares `react-router-dom` directly, update it to `6.30.3` when upgrading. [Security advisory](https://github.com/advisories/GHSA-2w69-qvjg-hvjx)

### Next.js storefront runtime

*(2.13.0)*

Use a supported Node.js version for Next.js storefronts. Node.js 25 is incompatible. [Storefront compatibility](https://github.com/medusajs/medusa/pull/14538)

### Tailwind CSS 4 support

*(2026-11-medusajs-medusa-release-notes)*

`@medusajs/ui` and `@medusajs/ui-preset` support Tailwind CSS 4. [Tailwind compatibility](https://github.com/medusajs/medusa/pull/17631)

### DOMPurify security update

*(2026-10-medusajs-medusa-release-notes)*

2.22.1 updates DOMPurify to 3.4.17 with fixes for GHSA-cg2g-xh64-v4q7, GHSA-mrv2-3pqr-j5jr, and GHSA-c6gr-qvv4-5v3f. [Dependency security update](https://github.com/medusajs/medusa/pull/17467)

### Corrected 2.22.6 packages

*(2026-11-medusajs-medusa-release-notes)*

Upgrade from 2.22.5 to 2.22.6 to get the security hardening with complete package files. The corrected release includes the missing build output for the Yarn-packed Draft Order and Loyalty plugins. [2.22.6 release](https://github.com/medusajs/medusa/releases/tag/v2.22.6) · [Plugin packaging fix](https://github.com/medusajs/medusa/pull/17734)

### Core package licensing

*(2026-11-medusajs-medusa-release-notes)*

As of 2.23.1, the core packages are distributed under the MIT license. [Core package license](https://github.com/medusajs/medusa/pull/17990)

## Database and data migrations

### Cross-module data migration scripts

*(2.3.0)*

Place a default-exported function in a file under `src/migration-scripts` to migrate data across modules through the dependency container. `medusa db:migrate` discovers these scripts in the project, plugins, and core and records successful runs so each script runs only once successfully.

### Migration skipping

*(2026-09-medusajs-medusa-release-notes)*

From 2.21.1, passing `--skip-migrations` skips migration execution. [CLI flag fix](https://github.com/medusajs/medusa/pull/16467)

### Modules without migration folders

*(2026-10-medusajs-medusa-release-notes)*

Migration runs skip modules that have no migrations directory. [Migration discovery](https://github.com/medusajs/medusa/pull/17441)

### Stock location address migration

*(2.2.0)*

A stock location now has a one-to-one relationship with its address, and updating the location updates its existing address. Apply the migration when upgrading.

```sh
npx medusa db:migrate
```

### Required product shipping profiles

*(2.5.0)*

Assign a shipping profile when creating a product. During upgrades, the data migration assigns all products to the default shipping profile if it finds a profile with `default` in its name, ignoring case.

```sh
medusa db:migrate
```

To defer data scripts, run `medusa db:migrate --skip-scripts` first and rerun `medusa db:migrate` when ready.

### Order line-item adjustment migration

*(2.12.0)*

Run migrations with data scripts enabled after upgrading. The data migration sets each existing order line-item adjustment's new `version` column to the latest version of its order, and order previews now compute virtual adjustments. [Order adjustment changes](https://github.com/medusajs/medusa/pull/13306)

```sh
npx medusa db:migrate
```

### Currency code normalization

*(2.14.0)*

Currency codes are normalized consistently across commerce modules and APIs, including carts, orders, payments, and pricing. Run the upgrade migrations to normalize stored codes. [Currency normalization](https://github.com/medusajs/medusa/pull/13975)

### Cloud database restores and imports

*(2026-10-medusajs-medusa-release-notes)*

Redeploy the Cloud environment after restoring or importing its database. [Database restore and import guidance](https://github.com/medusajs/medusa/pull/17396)

## API and SDK compatibility

### Link and query configuration deprecations

*(2.2.0)*

Replace `remoteLink` with `link` and `remoteQueryConfig` with `queryConfig`. Update references to the generated declaration file from `remote-query-entry-points.d.ts` to `query-entry-points.d.ts`.

### HTTP TypeScript declarations

*(2.14.0)*

The HTTP declarations in `@medusajs/framework/types` now match the existing route validators. Update custom code that uses the affected types. [HTTP type changes](https://github.com/medusajs/medusa/pull/15017)

- Rename `InventoryLevel` to `AdminInventoryLevel` and `AdminPricePreferenceParams` to `AdminGetPricePreferenceParams`.
- Supply string `attribute` and `value` in `AdminCreatePricePreference` and `required_quantity` in `AdminCreateProductVariantInventoryKit`.
- Remove `name` from `AdminProductCategoryListParams`, `q` from `BaseClaimListParams` and `AdminClaimListParams`, and `company` and `province` from `StoreCustomerAddressFilters`.
- Use a `Record` for `AdminCreateProductVariantPrice.rules` and `AdminUpdateProductVariantPrice[]` for `AdminUpdateProductVariant.prices`. `AdminInventoryItemsParams.location_levels` is `{ location_id?: string | string[] }`.
- Handle `Record | null` metadata in `AdminCreateCollection`, `AdminUpdateCollection`, `AdminCreateOrderFulfillment`, `AdminCreateOrderShipment`, `AdminCreateProductCategory`, and `AdminUpdateProductCategory`.
- Handle `string | null` for `AdminCreateFulfillmentItem.line_item_id` and `.inventory_item_id`. Address strings such as `first_name`, `phone`, and `postal_code` also use `string | null` in `StoreAddAddress`, `OrderAddress`, `AdminFulfillmentDeliveryAddress`, `BaseCreateCustomerAddress`, and `BaseUpdateCustomerAddress`.

### JS SDK user creation removed

*(2.5.0)*

The JS SDK removed its user-creation method.

### Removed `order_id` request properties

*(2.9.0)*

Some API request types drop the unused `order_id` property. Remove it where the updated request types reject it. [API request types](https://github.com/medusajs/medusa/pull/13185)

### Object arguments for entity refetching

*(2.11.0)*

Replace positional calls to `refetchEntity` and `refetchEntities` with an object containing `entity`, `idOrFilter`, `scope`, and `fields`. Both accept `options`. The plural helper also accepts `pagination` and `withDeleted`.

```ts
const product = await refetchEntity({
  entity: "product",
  idOrFilter: req.params.id,
  scope: req.scope,
  fields: req.queryConfig.fields,
})
```

### JavaScript SDK in native ESM

*(2.14.0)*

The SDK's relative imports now include `.js` extensions, so it can resolve in native Node.js ESM environments. [SDK ESM support](https://github.com/medusajs/medusa/pull/15037)

## Product update regression

### Product-update ordering regression

*(2.8.0)*

Upgrade to 2.8.1 if you update products on 2.8.0. The Product Module can return products out of order, breaking positional assumptions in workflows such as `updateProductsWorkflow` when they apply subsequent price updates.
