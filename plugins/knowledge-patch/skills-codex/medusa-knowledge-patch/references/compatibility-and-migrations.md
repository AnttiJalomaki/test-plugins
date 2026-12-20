# Compatibility and migrations

## Dependency and runtime compatibility

### React 19 peer dependency support
Version boundary: Changed in 2.2.0

The UI and icon packages include React 19 and its release candidate in their React peer dependency ranges.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.2.0>

### Required MikroORM 6 upgrade
Version boundary: Changed in 2.4.0

Update the MikroORM entries in `package.json` alongside the Medusa packages. Run your package manager's install command to update the lockfile.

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

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.4.0>

### Vite peer dependency
Version boundary: Changed in 2.6.0

Either Vite 5 or Vite 6 can satisfy the Vite peer dependency.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.6.0>

### Bundled core dependencies
Version boundary: Changed in 2.11.0

Medusa now installs its core dependencies internally via `@medusajs/deps`. To upgrade, remove `@mikro-orm/core`, `@mikro-orm/knex`, `@mikro-orm/migrations`, `@mikro-orm/postgresql`, `awilix`, and `pg` from your dependencies and `@mikro-orm/cli` from your dev dependencies. Reinstall dependencies, save the release's codemod as `replace-imports.js` at the application root, run `node replace-imports.js`, and start the application.

Explicit imports and `require` calls move from `@mikro-orm/<subpath>` to `@medusajs/framework/mikro-orm/<subpath>`, from `awilix` to `@medusajs/framework/awilix`, and from `pg` to `@medusajs/framework/pg`. The codemod also maps the OpenTelemetry packages `instrumentation-pg`, `resources`, `sdk-node`, and `sdk-trace-node` to the corresponding `@medusajs/framework/opentelemetry/<subpath>` imports.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### Framework-owned Zod imports
Version boundary: Changed in 2.13.0

The framework now supplies Zod through `@medusajs/framework/zod`, including for pnpm projects with strict dependency isolation. Most existing `zod` imports can still resolve through a direct or transitive dependency.

```ts
import { z } from "@medusajs/framework/zod"
```

After upgrading, you can migrate imports with the codemod.

```bash
npx medusa codemod replace-zod-imports
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.13.0>

### React Router dependency upgrade
Version boundary: Changed in 2.13.0

Medusa upgrades `react-router-dom` to `6.30.3` for a security fix. If your project installs `react-router-dom` directly, upgrade it to `6.30.3`.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.13.0>

### Next.js storefront runtime
Version boundary: unversioned, documented as of 2026-01-22

The Next.js storefront is incompatible with Node.js 25.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.13.0>

### Zod 4 for custom validators
Version boundary: Changed in 2.14.0

Medusa upgrades from Zod 3 to Zod 4. Custom schemas and code that uses Zod types may need migration, including an explicit update to `zod@4.2.0` if the backend installs Zod directly.

- Use the unified `error` option in place of `required_error`, `invalid_type_error`, and `errorMap`. For dynamic refinement messages, pass `{ error: (issue) => … }` as the second argument to `.refine()`. Refinement predicates no longer narrow types, and `ctx.path` is unavailable.
- The migration guide in the release uses `z.treeifyError(err)` in place of `.format()` and `.flatten()`. `ZodType` now has two type parameters, `Output` and `Input`.
- Use `z.record(z.string(), valueSchema)` for a string-keyed record. An array with `.nonempty()` still rejects empty input, but its inferred type is an array.
- Use `z.uuid()` for strict RFC 9562 validation or `z.guid()` for lenient matching. Replace `z.string().ip()` with `z.ipv4()` or `z.ipv6()`, and `z.string().cidr()` with `z.cidrv4()` or `z.cidrv6()`. Base64url validation rejects padding.
- Replace `.deepPartial()` with an explicit schema where needed, and use `.extend(other.shape)` or spread shapes in place of `.merge(other)`.

Run `medusa build` after migrating custom code to check TypeScript compatibility.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### React 19 for direct Icons consumers
Version boundary: Changed in 2.14.0

If you install the Icons package directly and still use an earlier React version, you may need to upgrade React to 19 or pin Icons to an earlier release.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### JavaScript SDK support for native ESM
Version boundary: Changed in 2.14.0

The JavaScript SDK now uses explicit `.js` extensions for relative imports, making its output compatible with Node.js ESM resolution.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Tailwind CSS 4 support
Version boundary: Added in 2.22.3

Medusa UI and its UI preset support Tailwind CSS 4.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.3>

## HTTP TypeScript declarations

### HTTP TypeScript declarations aligned with validators
Version boundary: Changed in 2.14.0

The HTTP types exported by `@medusajs/framework/types` now match the existing API route validators. Update custom code that relies on these declarations.

- Rename `InventoryLevel` to `AdminInventoryLevel` and `AdminPricePreferenceParams` to `AdminGetPricePreferenceParams`.
- `AdminCreatePricePreference.attribute` and `.value` are required strings. `AdminCreateProductVariantInventoryKit.required_quantity` is required.
- The declarations remove `AdminProductCategoryListParams.name`, `BaseClaimListParams.q` (also affecting `AdminClaimListParams`), and `StoreCustomerAddressFilters.company` and `.province`.
- `AdminCreateProductVariantPrice.rules` is a record and rejects `null`. `AdminUpdateProductVariant.prices` uses `AdminUpdateProductVariantPrice[]`.
- `AdminInventoryItemsParams.location_levels` has the type `{ location_id?: string | string[] }`.
- `metadata` accepts `null` in `AdminCreateCollection`, `AdminUpdateCollection`, `AdminCreateOrderFulfillment`, `AdminCreateOrderShipment`, `AdminCreateProductCategory`, and `AdminUpdateProductCategory`.
- `AdminCreateFulfillmentItem.line_item_id` and `.inventory_item_id` change from `string | undefined` to `string | null`. The same change applies to the address fields `first_name`, `last_name`, `phone`, `company`, `address_1`, `address_2`, `city`, `country_code`, `province`, `postal_code`, and `address_name` in `StoreAddAddress`, `OrderAddress`, `AdminFulfillmentDeliveryAddress`, `BaseCreateCustomerAddress`, and `BaseUpdateCustomerAddress`.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

## Database migrations and restores

### Cross-module data migration scripts
Version boundary: Added in 2.3.0

`medusa db:migrate` automatically runs files in `src/migration-scripts` from the project, plugins, and Medusa core. Each file should export a default function with access to the dependency container, and a script runs only once if it succeeds.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.3.0>

### Order line-item adjustment migration
Version boundary: Changed in 2.12.0

Run migrations after upgrading. Along with the schema changes, a data migration sets each existing order line-item adjustment's new `version` column to the latest version of its order.

```sh
npx medusa db:migrate
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.12.0>

### Skipping migrations
Version boundary: Changed in 2.21.1

The `--skip-migrations` flag now skips migrations as requested.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.21.1>

### Modules without a migrations folder
Version boundary: Changed in 2.22.1

The migration runner skips modules that have no migrations folder.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

### Cloud redeploy after database restore or import
Version boundary: unversioned, documented as of 2026-10-23

The Cloud documentation calls for a redeploy after restoring or importing a database.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

## Package releases and licensing

### Corrected 2.22.5 package release
Version boundary: Changed in 2.22.6

2.22.6 supersedes 2.22.5, which shipped with missing package files. The corrected release includes build output when the Draft Order and Loyalty plugins are packed with Yarn.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.6>

### Core package licensing
Version boundary: Changed in 2.23.1

Medusa’s core packages are licensed solely under MIT.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.23.1>
