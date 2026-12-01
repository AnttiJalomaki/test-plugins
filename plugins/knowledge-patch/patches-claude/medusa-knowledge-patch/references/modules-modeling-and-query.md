# Modules, data modeling, catalog, and Query

## Module services, types, and links

### Link and query configuration deprecations (2.2.0)

Replace `remoteLink` with `link` and `remoteQueryConfig` with `queryConfig`. Update references to the generated declaration file from `remote-query-entry-points.d.ts` to `query-entry-points.d.ts`.

### Generated types for custom modules (2.2.0)

Register the custom module in `medusa-config.ts` and start the server in development mode to generate `.medusa/types/module-bindings.d.ts`. If the module is registered as `brand`, `req.scope.resolve("brand")` then returns the typed module service.

### Inferred inputs for custom module services (2.5.0)

Generated create and update methods infer input properties from their data models. Every inferred property is optional in TypeScript, so callers still need to provide fields required by the database.

### Generated service return types (2.10.0)

Generated `MedusaService` create and update methods return one record for a single record input and an array for an array input. An update that uses `{ selector, data }` always returns an array, even if the selector matches a single record.

```ts
const brands = await brandService.updateBrands({
  selector: { country_of_origin: "France" },
  data: { language: "French" },
})
```

### Module link cardinality (2.7.0)

`link.create` now enforces the cardinality declared by `defineLink` in the application layer. With the default one-to-one definition, reusing either record in another pair throws. Set `isList: true` on the related model to let a product link to several of its records while each related record links to one product. Set it on both sides for many-to-many links.

```ts
export default defineLink(ProductModule.linkable.product, {
  linkable: CustomModule.linkable.customModel,
  isList: true,
})
```

### One-to-one uniqueness after soft deletion (2.4.0)

One-to-one relations in the Data Model API now use a unique index that excludes soft-deleted rows. You can insert a replacement with the same foreign key after soft-deleting the old row.

### Product image links (2.8.0)

`ProductImage` is exported as a target for custom links, such as a link to a model that stores image alt text. [Image export](https://github.com/medusajs/medusa/pull/12357)

## Catalog workflows and queries

### Product-update ordering regression (2.8.0)

Upgrade to 2.8.1 if you update products on 2.8.0. The Product Module can return products out of order, breaking positional assumptions in workflows such as `updateProductsWorkflow` when they apply subsequent price updates.

### Product category workflow hooks

(2.4.0)

Product category workflows expose hooks for running custom logic during category operations.

(2.6.0)

Product category workflow hooks now receive the operation's additional data.

### Product collection updates (2.8.0)

Admin collection operations accept `additional_data` for workflow extensions. The Product Module now returns updated collection records from collection updates. [Additional data](https://github.com/medusajs/medusa/pull/12345) · [Updated collections](https://github.com/medusajs/medusa/pull/12354)

### Deprecated options in Admin product updates

(2026-09-medusajs-medusa-release-notes)

In 2.21.2, Admin product update requests can omit the deprecated `options` field. [Product update request](https://github.com/medusajs/medusa/pull/16959)

### External IDs for product organization (2.14.0)

Use `external_id` on product categories, collections, tags, and types to store identifiers from an external system. [Categories](https://github.com/medusajs/medusa/pull/14799) · [Collections, tags, and types](https://github.com/medusajs/medusa/pull/14855)

### Store product type and tag endpoints (2.4.0)

Store API clients can now access product types and tags through dedicated endpoints.

### Store collection filtering (2.11.0)

Filter `GET /store/collections` by `id` to fetch specific collections. [Collection filters](https://github.com/medusajs/medusa/pull/13555)

### Variant query inputs (2.5.0)

Variant query parameters accept `sku`. In `StoreGetProductsParams`, the fields under `variants.options` are optional.

### Variant search by product properties (2.8.0)

Product Module variant searches can now match properties of the parent product. [Variant search](https://github.com/medusajs/medusa/pull/12391)

### Variant identifier filters (2.14.0)

The Store and Admin APIs can filter by variant `barcode`, `ean`, and `upc` alongside `sku`. [Variant filters](https://github.com/medusajs/medusa/pull/14826)

### Product-scoped variant deletion

(2026-10-medusajs-medusa-release-notes)

A variant delete request through a product is rejected if the variant belongs to a different product. [Variant ownership check](https://github.com/medusajs/medusa/pull/17449)

### Cascade deletion for linked variant records

(2026-10-medusajs-medusa-release-notes)

Variant deletion now honors cascade deletion for linked custom records. [Variant cascade deletion](https://github.com/medusajs/medusa/pull/17462)

## Product CSV import and export

### Product CSV metadata (2.10.0)

Product CSV imports now accept metadata for products and variants. [CSV metadata handling](https://github.com/medusajs/medusa/pull/13304)

### Product CSV export (2.14.0)

Product exports now include variant images and handle the `sales_channel_id` filter. [Variant images](https://github.com/medusajs/medusa/pull/14886) · [Sales channel filter](https://github.com/medusajs/medusa/pull/14450)

### Region prices in product CSV imports

(2026-10-medusajs-medusa-release-notes)

A product CSV export's region price columns can be imported back into Medusa. [Region price import](https://github.com/medusajs/medusa/pull/17464)

### Filters on Admin product exports

(2026-10-medusajs-medusa-release-notes)

Exporting products from the Admin product list applies the active list filters to the export. [Filtered product exports](https://github.com/medusajs/medusa/pull/17469)

## Experimental cross-module Index queries

### Experimental cross-module queries (2.8.0)

Install `@medusajs/index` and add `{ resolve: "@medusajs/index", options: {} }` to `modules` in `medusa-config.ts`. Set `MEDUSA_FF_INDEX_ENGINE=true`, run `npx medusa db:migrate`, then start the server to ingest products, variants, prices, and sales channels.

Use `query.index` with the same query shape as `query.graph` to filter across indexed entities. The result count is a PostgreSQL estimate and can be inaccurate for small result sets.

### Indexing custom module links (2.8.0)

Set `filterable` on the linked model to ingest those custom fields and make them available to cross-module filters. For a Product–Brand link, mark `id` and `name` filterable, then query products by `brand.name`.

```ts
import { defineLink } from "@medusajs/framework/utils"
import ProductModule from "@medusajs/medusa/product"
import BrandModule from "../modules/brand"

export default defineLink(
  { linkable: ProductModule.linkable.product, isList: true },
  { linkable: BrandModule.linkable.brand, filterable: ["id", "name"] }
)
```

```ts
const { data: products, metadata } = await query.index({
  entity: "product",
  fields: ["id", "title", "brand.*"],
  filters: { brand: { name: "Hermes" } },
})
```

### Logical filters in Index queries (2.9.0)

`query.index` accepts `$and` and `$or` in `filters`, including nested conditions on indexed links. This release also restores indexing for custom module entities.

```ts
const { data: products } = await query.index({
  entity: "product",
  filters: {
    $and: [
      { status: "published" },
      {
        $or: [
          { brand: { name: { $ilike: "%outdoor%" } } },
          { brand: { name: { $ilike: "%trail%" } } },
        ],
      },
    ],
  },
})
```

### Negated Index filters (2.10.0)

`query.index` now supports `$nin` and `$not` in filters. Use `$nin` to exclude a list of values. [Index operators](https://github.com/medusajs/medusa/pull/13289)

```ts
const { data } = await query.index({
  entity: "product",
  fields: ["id", "title"],
  filters: { id: { $nin: ["prod_1234", "prod_5678"] } },
})
```

### Admin Index routes when disabled

(2026-10-medusajs-medusa-release-notes)

The `/admin/index` routes return HTTP 404 when the Index engine is disabled. [Disabled Index response](https://github.com/medusajs/medusa/pull/17442)

## Search indexes and storefront results

### Search flags and schema restrictions

(2026-09-medusajs-medusa-release-notes)

2.20.1 removes the `correlated` search flag pending support and disallows JSON in schema index specifications. [Search flag](https://github.com/medusajs/medusa/pull/16703) · [Schema restriction](https://github.com/medusajs/medusa/pull/16692)

### Search Module indexes

(2026-09-medusajs-medusa-release-notes)

From 2.21.1, use `defineSearchIndex` to index products or any other data model, and enable storefront access to query the index through `/store/search`. The built-in PostgreSQL provider filters out vector fields, and Medusa Cloud offers a managed search provider. [Search setup](https://docs.medusajs.com/resources/infrastructure-modules/search) · [PostgreSQL provider](https://docs.medusajs.com/resources/infrastructure-modules/search/providers/postgres) · [Vector fields](https://github.com/medusajs/medusa/pull/16891) · [Managed search](https://docs.medusajs.com/cloud/search)

```ts
import { defineSearchIndex, graphConsume, graphSeed, search } from "@medusajs/framework/utils"

const source = { fields: ["id", "title", "categories.name"] }

export const productIndex = defineSearchIndex({
  name: "product",
  entity: "product",
  fields: search.define({
    id: search.keyword().filterable(),
    title: search.text().searchable({ weight: 3 }),
    categories: search.object({
      name: search.keyword().searchable().facetable(),
    }).array(),
  }),
  events: ["product.created", "product.updated", "product.deleted"],
  consume: graphConsume(source),
  seed: graphSeed(source),
})
```

### Search graph helper options

(2026-09-medusajs-medusa-release-notes)

In 2.21.1, the Search Module's graph helpers accept a `load` property and can pass search context through to the graph query. [Load option](https://github.com/medusajs/medusa/pull/16905) · [Search context](https://github.com/medusajs/medusa/pull/16903)

### Store search returns only indexed fields

(2026-09-medusajs-medusa-release-notes)

From 2.21.2, `/store/search` returns only fields declared on the selected index. Add fields needed in search results to the index definition or fetch them separately because the route no longer hydrates extra fields through `query.graph`. [Store search field restriction](https://github.com/medusajs/medusa/pull/17044)

### PostgreSQL keyword search facet counts

(2026-10-medusajs-medusa-release-notes)

The PostgreSQL Search provider applies `min_score` to keyword search facet counts. The counts reflect the same score threshold as the results. [Facet count threshold](https://github.com/medusajs/medusa/pull/17437)

## Preview caching and invalidation

### Preview caching with automatic invalidation (2.11.0)

Enable `featureFlags.caching` and register the Redis provider in `medusa-config.ts`. The caching packages ship with `@medusajs/medusa`. This preview deprecates `@medusajs/cache`, `@medusajs/cache-redis`, and `@medusajs/cache-inmemory`.

```ts
import { defineConfig } from "@medusajs/framework/utils"

export default defineConfig({
  featureFlags: { caching: true },
  modules: [{
    resolve: "@medusajs/medusa/caching",
    options: {
      providers: [{
        id: "caching-redis",
        resolve: "@medusajs/caching-redis",
        options: { redisUrl: process.env.REDIS_URL },
      }],
    },
  }],
})
```

Set `options.cache.enable` on a graph query to generate cache keys and invalidation tags automatically. Module service mutations invalidate matching entries. With caching enabled, cart operations also cache regions, promotion codes, variant price sets, variants, shipping options, sales channels, and customers. [Automatic invalidation](https://docs.medusajs.com/resources/infrastructure-modules/caching/concepts#automatic-cache-invalidation)

```ts
const { data } = await query.graph({
  entity: "product",
  fields: ["id", "title"],
  filters: { id: "prod_1234" },
  options: { cache: { enable: true } },
})
```

### Cache tags for numeric IDs

(2026-10-medusajs-medusa-release-notes)

Cache tag generation supports numeric entity IDs. [Numeric IDs in cache tags](https://github.com/medusajs/medusa/pull/17457)

## Translations and locale settings

### Data-model-driven translation settings (2.13.0)

For experimental Translations, mark eligible text fields with `.translatable()` to expose the entity in Admin, where merchants select the fields to translate. If you previously registered custom entities with the Translation Module's `entities` option in `medusa-config.ts`, remove that option, mark the fields in the data model, and select them in Admin. [Enable Translations](https://docs.medusajs.com/resources/commerce-modules/translation#content) · [Model modifier](https://github.com/medusajs/medusa/pull/14494) · [Admin settings](https://github.com/medusajs/medusa/pull/14541)

```ts
import { model } from "@medusajs/framework/utils"

const Store = model.define("store", {
  name: model.text().translatable(),
  description: model.text().translatable(),
})
```

### Tax-line translations (2.13.0)

The experimental Translations feature now supports tax lines. [Tax-line support](https://github.com/medusajs/medusa/pull/14359)

### Store product option localization

(2026-11-medusajs-medusa-release-notes)

Store product option routes now apply the request locale when returning translated data. [Product option locale handling](https://github.com/medusajs/medusa/pull/17638)

### Mongolian locale (2.13.0)

The default locale list now includes `mn-MN`. [Locale registration](https://github.com/medusajs/medusa/pull/14487)

### Persian translation locale

(2026-10-medusajs-medusa-release-notes)

The Translation Module now seeds Persian (`fa-IR`) as a default locale. [Default locale seed](https://github.com/medusajs/medusa/pull/17198)
