# Modules, data modeling, catalog, and Query

## Module links, data models, and generated types

### Generated types for custom modules
Version boundary: Added in 2.2.0

Start the server in development mode with a working module registered in `medusa-config.ts` to generate `.medusa/types/module-bindings.d.ts`. The generated bindings type container lookups such as `req.scope.resolve("brand")`.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.2.0>

### Link and query API deprecations
Version boundary: Deprecated in 2.2.0

Use `link` in place of `remoteLink` and `queryConfig` in place of `remoteQueryConfig`. The old names still work in 2.2.0 and will be removed in a later release.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.2.0>

### Query entry-point declaration filename
Version boundary: Changed in 2.2.0

The `remote-query-entry-points.d.ts` declaration file is now named `query-entry-points.d.ts`.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.2.0>

### One-to-one uniqueness after soft deletion
Version boundary: Changed in 2.4.0

One-to-one relations defined with the Data Model API now generate a unique index that applies only to rows that have not been soft-deleted. A new row can reuse the foreign key of a soft-deleted row.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.4.0>

### Inferred inputs for custom module services
Version boundary: Changed in 2.5.0

Generated create and update methods infer approximate input types from their data models. All input properties are optional in TypeScript, even when the database requires them.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.5.0>

### Module link cardinality
Version boundary: Changed in 2.7.0

Medusa adds a `hasMany` flag for application-layer uniqueness checks and rejects a `link.create` call that would violate the link's cardinality. In `defineLink`, set `isList: true` on one linkable for a one-to-many link or on both linkables for a many-to-many link, and omit it on both for a one-to-one link.

```ts
// Each product can link to several custom records.
// Each custom record can link to only one product.
export default defineLink(ProductModule.linkable.product, {
  linkable: CustomModule.linkable.customModel,
  isList: true,
})
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.7.0>

### Generated `MedusaService` return types
Version boundary: Changed in 2.10.0

Generated create and update methods return `T` for a single record input and `T[]` for an array input. An update with `{ selector, data }` also returns `T[]`, even when the selector matches one record.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.10.0>

### JSON in schema index specifications
Version boundary: Changed in 2.20.1

Schema index specifications disallow JSON.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.20.1>

## Catalog data and Store API filters

### Store product type and tag endpoints
Version boundary: Added in 2.4.0

The Store API exposes endpoints for product types and product tags.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.4.0>

### Product category hooks
Version boundary: Added in 2.4.0

Product category operations expose hooks for custom logic.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.4.0>

### Variant query parameters
Version boundary: Changed in 2.5.0

Variant query parameters accept `sku`. In `StoreGetProductsParams`, the fields under `variants.options` are optional.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.5.0>

### Product update ordering regression
Version boundary: Changed in 2.8.0

The Product Module service can return products out of order, breaking workflows such as `updateProductsWorkflow` that rely on the returned order to apply price updates. Upgrade to 2.8.1 as soon as possible to avoid the regression.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.8.0>

### Variant search by product properties
Version boundary: Added in 2.8.0

The Product Module can search variants by properties of their parent products.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.8.0>

### Custom product image links
Version boundary: Added in 2.8.0

The Product Module exports `ProductImage` for custom links, such as a link to a record storing alt text for an image.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.8.0>

### Product collection updates
Version boundary: Changed in 2.8.0

The Product Module returns the updated collections after an update, and the Admin collections API accepts additional data.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.8.0>

### Product tag metadata
Version boundary: Added in 2.10.0

Product tags support metadata, and merchants can create and edit those values in Admin.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.10.0>

### Store collection ID filter
Version boundary: Added in 2.11.0

The Store collections endpoint accepts an `id` filter.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### External IDs on product organization records
Version boundary: Added in 2.14.0

Product categories, tags, collections, and types support an `external_id` field for identifiers from another system.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Variant identifier filters
Version boundary: Added in 2.14.0

Both the Store and Admin APIs support filtering by variant `sku`, `barcode`, `ean`, and `upc`.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Deprecated options in Admin product updates
Version boundary: Changed in 2.21.2

Admin product update requests may omit deprecated options.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.21.2>

### Product scope for variant deletion
Version boundary: Changed in 2.22.1

Deleting a variant through a product is rejected if the variant belongs to a different product.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

### Custom records linked to deleted variants
Version boundary: Changed in 2.22.1

Deleting a product variant cascades to custom records linked to that variant.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

### Request locale for Store product options
Version boundary: Changed in 2.22.3

Store API product option routes use the request locale.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.3>

## Catalog imports and exports

### Product and variant metadata in CSV imports
Version boundary: Changed in 2.10.0

Product CSV imports now handle product and variant metadata when those values are present.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.10.0>

### Product export behavior
Version boundary: Changed in 2.14.0

Product exports include variant images and support the `sales_channel_id` filter.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Region prices in product CSV imports
Version boundary: Changed in 2.22.1

Product imports accept the region price columns generated by product exports.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

### Product list filters in Admin exports
Version boundary: Changed in 2.22.1

Admin applies the active product list filters to product exports.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

## Query and Index

### Experimental cross-module filters
Version boundary: Added in 2.8.0

The experimental `@medusajs/index` module enables `query.index` to filter across ingested modules using the same query semantics as `query.graph`. The initial version ingests products, variants, prices, and sales channels at startup. The result count is a PostgreSQL planner estimate that can be very inaccurate on small data sets.

Install with `yarn add @medusajs/index`, add the module to `medusa-config.ts`, set `MEDUSA_FF_INDEX_ENGINE=true` in `.env`, and run `npx medusa db:migrate` before starting the server.

```ts
modules: [{ resolve: "@medusajs/index", options: {} }]
```

To ingest and filter on a custom model, add `filterable` to its side of the link. For example, with a registered Brand module, expose `id` and `name` on the brand side.

```ts
import { defineLink } from "@medusajs/framework/utils"
import ProductModule from "@medusajs/medusa/product"
import BrandModule from "../modules/brand"

export default defineLink(
  { linkable: ProductModule.linkable.product, isList: true },
  { linkable: BrandModule.linkable.brand, filterable: ["id", "name"] },
)
```

```ts
const { data: products } = await query.index({
  entity: "product",
  fields: ["id", "title", "brand.*"],
  filters: { brand: { name: "Hermes" } },
})
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.8.0>

### Logical operators in Index filters
Version boundary: Added in 2.9.0

Use `$and` and `$or` in `query.index` filters. The operators can be nested and combined with field filters.

```ts
const { data: products } = await query.index({
  entity: "product",
  filters: {
    $and: [
      { status: "published" },
      {
        $or: [
          { brand: { name: { $ilike: "%adidas%" } } },
          { brand: { name: { $ilike: "%puma%" } } },
        ],
      },
    ],
  },
})
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.9.0>

### Negation operators in Index filters
Version boundary: Added in 2.10.0

Index filters support `$nin` for non-membership and `$not` for negation.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.10.0>

### Object arguments for entity refetching
Version boundary: Changed in 2.11.0

`refetchEntity` and `refetchEntities` now take one object with `entity`, `idOrFilter`, `scope`, `fields`, and `options`. Use the `entity` key for the old `entryPoint` argument. The plural helper also takes `pagination` and `withDeleted` in the object.

```ts
await refetchEntity({
  entity: "product",
  idOrFilter: productId,
  scope,
  fields: ["id"],
  options,
})
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### Admin Index routes when Index is disabled
Version boundary: Changed in 2.22.1

The `/admin/index` routes return HTTP 404 when Index is disabled.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

### Index data sync after type generation failure
Version boundary: Changed in 2.22.1

Index data synchronization still runs if type generation fails.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

### Filtering and sorting by linked data models
Version boundary: unversioned, documented as of 2026-11-26

Medusa Query supports filtering and sorting by linked data models.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.3>

## Search Module

### Search correlation flag
Version boundary: Removed in 2.20.1

The search `correlated` flag is removed until correlation is supported.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.20.1>

### Search Module and storefront search
Version boundary: Added in 2.21.1

Define a search index for any Medusa data model with `defineSearchIndex`, declare its searchable, filterable, or facetable fields with `search.define`, and wire up seeding and event-driven updates with `graphSeed` and `graphConsume`. Once storefront searching is enabled for the index, query it through `/store/search`.

```ts
import {
  defineSearchIndex,
  graphConsume,
  graphSeed,
  search,
} from "@medusajs/framework/utils"

const source = { fields: ["id", "title"] }

export const productIndex = defineSearchIndex({
  name: "product",
  entity: "product",
  fields: search.define({
    id: search.keyword().filterable(),
    title: search.text().searchable({ weight: 3 }),
  }),
  events: ["product.created", "product.updated", "product.deleted"],
  consume: graphConsume(source),
  seed: graphSeed(source),
})
```

Source: <https://github.com/medusajs/medusa/releases/tag/v2.21.1>

### Built-in search providers
Version boundary: Added in 2.21.1

Medusa provides a PostgreSQL Search Module provider and Medusa Search for Medusa Cloud users. The PostgreSQL provider filters out vector fields.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.21.1>

### Search graph helper inputs
Version boundary: Changed in 2.21.1

The search graph helpers accept a `load` property and can receive context.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.21.1>

### Fields returned by storefront search
Version boundary: Changed in 2.21.2

`/store/search` only returns fields defined on the index being searched. It no longer expands non-indexed fields through `query.graph`.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.21.2>

### PostgreSQL keyword search facet counts
Version boundary: Changed in 2.22.1

The PostgreSQL search provider applies `min_score` to facet counts for keyword searches.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

## Data model translations

### Translation settings for custom data models
Version boundary: Changed in 2.13.0

Translations remains experimental. Marking any text property with `.translatable()` makes its entity available in Admin, where merchants select which fields to translate.

```ts
const Store = model.define("store", {
  name: model.text().translatable(),
})
```

If you already translate custom data models, remove the discontinued `entities` option from the Translation Module in `medusa-config.ts`, mark the applicable fields with `.translatable()`, and configure the entities in the new Admin management view. Existing translations are preserved on upgrade.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.13.0>

### Default locales
Version boundary: Added in 2.13.0

Lithuanian (`lt-LT`) and Mongolian (`mn-MN`) are in the default locale list.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.13.0>

### Persian default locale
Version boundary: Added in 2.22.1

The Translation Module seeds `fa-IR` as a default locale.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>
