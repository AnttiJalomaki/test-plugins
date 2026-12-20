# Modules, models, and extensions

## Custom models, generated services, and links

### Generated types for custom modules

*(2.2.0)*

Register the custom module in `medusa-config.ts` and start the server in development mode to generate `.medusa/types/module-bindings.d.ts`. If the module is registered as `brand`, `req.scope.resolve("brand")` then returns the typed module service.

### Inferred inputs for custom module services

*(2.5.0)*

Generated create and update methods infer input properties from their data models. Every inferred property is optional in TypeScript, so callers still need to provide fields required by the database.

### Generated service return types

*(2.10.0)*

Generated `MedusaService` create and update methods return one record for a single record input and an array for an array input. An update that uses `{ selector, data }` always returns an array, even if the selector matches a single record.

```ts
const brands = await brandService.updateBrands({
  selector: { country_of_origin: "France" },
  data: { language: "French" },
})
```

### One-to-one uniqueness after soft deletion

*(2.4.0)*

One-to-one relations in the Data Model API now use a unique index that excludes soft-deleted rows. You can insert a replacement with the same foreign key after soft-deleting the old row.

### Module link cardinality

*(2.7.0)*

`link.create` now enforces the cardinality declared by `defineLink` in the application layer. With the default one-to-one definition, reusing either record in another pair throws. Set `isList: true` on the related model to let a product link to several of its records while each related record links to one product. Set it on both sides for many-to-many links.

```ts
export default defineLink(ProductModule.linkable.product, {
  linkable: CustomModule.linkable.customModel,
  isList: true,
})
```

### Product image links

*(2.8.0)*

`ProductImage` is exported as a target for custom links, such as a link to a model that stores image alt text. [Image export](https://github.com/medusajs/medusa/pull/12357)

### Cascade deletion for linked variant records

*(2026-10-medusajs-medusa-release-notes)*

Variant deletion now honors cascade deletion for linked custom records. [Variant cascade deletion](https://github.com/medusajs/medusa/pull/17462)

## Product and collection extensions

### Product category workflow hooks

*(2.4.0)*

Product category workflows expose hooks for running custom logic during category operations.

*(2.6.0)*

Product category workflow hooks now receive the operation's additional data.

### Product collection updates

*(2.8.0)*

Admin collection operations accept `additional_data` for workflow extensions. The Product Module now returns updated collection records from collection updates. [Additional data](https://github.com/medusajs/medusa/pull/12345) · [Updated collections](https://github.com/medusajs/medusa/pull/12354)

### External IDs for product organization

*(2.14.0)*

Use `external_id` on product categories, collections, tags, and types to store identifiers from an external system. [Categories](https://github.com/medusajs/medusa/pull/14799) · [Collections, tags, and types](https://github.com/medusajs/medusa/pull/14855)

### Product-scoped variant deletion

*(2026-10-medusajs-medusa-release-notes)*

A variant delete request through a product is rejected if the variant belongs to a different product. [Variant ownership check](https://github.com/medusajs/medusa/pull/17449)

## Plugins and packaged Admin extensions

### Backend capabilities in plugins

*(2.4.0)*

An npm-distributed plugin can define HTTP routes and workflows, register subscribers, export custom modules, and define links between modules.

### Plugin CLI tooling

*(2.3.0)*

`create-medusa-app` can scaffold a plugin. The CLI adds plugin development and database migration generation support, plus `plugin:publish` and `plugin:add`.

### Admin extensions in plugins

*(2.3.0)*

`medusa build:plugin` includes a plugin's Admin extensions. The Admin can also load extensions directly from plugin source.

### Packaged Admin extensions

*(2.7.0)*

Publish a `./admin` export in a plugin's `package.json` so Admin can load its compiled extensions. The build emits ESM and CommonJS entry points. The root app and sources with `medusa-plugin-options.json` continue to load as local extensions.

```json
{
  "exports": {
    "./admin": {
      "import": "./.medusa/server/src/admin/index.mjs",
      "require": "./.medusa/server/src/admin/index.js",
      "default": "./.medusa/server/src/admin/index.js"
    }
  }
}
```

### Plugin Admin environment variables

*(2.11.0)*

The Admin bundler now forwards environment variables to plugin Admin extensions. [Plugin build support](https://github.com/medusajs/medusa/pull/13634)

### Server assets in plugin builds

*(2.14.0)*

Plugin builds now include server assets in the compiled output. [Plugin build change](https://github.com/medusajs/medusa/pull/15110)

### Enabled plugin discovery

*(2.7.0)*

The API exposes a route that reports enabled plugins. [Enabled plugins route](https://github.com/medusajs/medusa/pull/11876)

## File uploads and provider contracts

### Direct file uploads

*(2.8.0)*

The File Module and its provider interface now support direct client uploads to storage. [Provider methods](https://github.com/medusajs/medusa/pull/12325) · [Direct upload](https://github.com/medusajs/medusa/pull/12328)

### Base64 payloads for Admin uploads

*(2.11.0)*

`/admin/uploads` now passes base64-encoded content to file providers. Decode it in custom providers and retain binary handling if the provider also receives binary uploads. The built-in Local Storage and S3 providers already handle the new encoding. [Provider example](https://github.com/medusajs/medusa/blob/febf3c173342ac8e1e5b81101176dbc32f64cf56/packages/modules/providers/file-s3/src/services/s3-file.ts#L124-L134)

### File size in S3 presigned uploads

*(2026-11-medusajs-medusa-release-notes)*

Request the presigned upload URL with the actual file size and upload exactly that many bytes. The S3 provider signs the size into the URL, and S3 rejects uploads with a different content length. [Presigned upload size](https://github.com/medusajs/medusa/pull/17923)

## Experimental Translations and localized data

### Data-model-driven translation settings

*(2.13.0)*

For experimental Translations, mark eligible text fields with `.translatable()` to expose the entity in Admin, where merchants select the fields to translate. If you previously registered custom entities with the Translation Module's `entities` option in `medusa-config.ts`, remove that option, mark the fields in the data model, and select them in Admin. [Enable Translations](https://docs.medusajs.com/resources/commerce-modules/translation#content) · [Model modifier](https://github.com/medusajs/medusa/pull/14494) · [Admin settings](https://github.com/medusajs/medusa/pull/14541)

```ts
import { model } from "@medusajs/framework/utils"

const Store = model.define("store", {
  name: model.text().translatable(),
  description: model.text().translatable(),
})
```

### Persian translation locale

*(2026-10-medusajs-medusa-release-notes)*

The Translation Module now seeds Persian (`fa-IR`) as a default locale. [Default locale seed](https://github.com/medusajs/medusa/pull/17198)

### Store product option localization

*(2026-11-medusajs-medusa-release-notes)*

Store product option routes now apply the request locale when returning translated data. [Product option locale handling](https://github.com/medusajs/medusa/pull/17638)
