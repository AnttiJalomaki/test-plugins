# Modules, models, and extensions

## Custom modules, services, and schemas

### Generated types for custom modules
Version boundary: Added in 2.2.0

Start the server in development mode with a working module registered in `medusa-config.ts` to generate `.medusa/types/module-bindings.d.ts`. The generated bindings type container lookups such as `req.scope.resolve("brand")`.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.2.0>

### One-to-one uniqueness after soft deletion
Version boundary: Changed in 2.4.0

One-to-one relations defined with the Data Model API now generate a unique index that applies only to rows that have not been soft-deleted. A new row can reuse the foreign key of a soft-deleted row.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.4.0>

### Inferred inputs for custom module services
Version boundary: Changed in 2.5.0

Generated create and update methods infer approximate input types from their data models. All input properties are optional in TypeScript, even when the database requires them.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.5.0>

### Framework resource files
Version boundary: Changed in 2.6.0

The framework resource loader only loads JavaScript and TypeScript files.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.6.0>

### Generated `MedusaService` return types
Version boundary: Changed in 2.10.0

Generated create and update methods return `T` for a single record input and `T[]` for an array input. An update with `{ selector, data }` also returns `T[]`, even when the selector matches one record.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.10.0>

### JSON in schema index specifications
Version boundary: Changed in 2.20.1

Schema index specifications disallow JSON.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.20.1>

## Module links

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

### Custom product image links
Version boundary: Added in 2.8.0

The Product Module exports `ProductImage` for custom links, such as a link to a record storing alt text for an image.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.8.0>

### Custom records linked to deleted variants
Version boundary: Changed in 2.22.1

Deleting a product variant cascades to custom records linked to that variant.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

## Product models and workflows

### Product category hooks
Version boundary: Added in 2.4.0

Product category operations expose hooks for custom logic.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.4.0>

### Product update ordering regression
Version boundary: Changed in 2.8.0

The Product Module service can return products out of order, breaking workflows such as `updateProductsWorkflow` that rely on the returned order to apply price updates. Upgrade to 2.8.1 as soon as possible to avoid the regression.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.8.0>

### Variant search by product properties
Version boundary: Added in 2.8.0

The Product Module can search variants by properties of their parent products.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.8.0>

### Product collection updates
Version boundary: Changed in 2.8.0

The Product Module returns the updated collections after an update, and the Admin collections API accepts additional data.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.8.0>

### Product tag metadata
Version boundary: Added in 2.10.0

Product tags support metadata, and merchants can create and edit those values in Admin.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.10.0>

### External IDs on product organization records
Version boundary: Added in 2.14.0

Product categories, tags, collections, and types support an `external_id` field for identifiers from another system.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Product scope for variant deletion
Version boundary: Changed in 2.22.1

Deleting a variant through a product is rejected if the variant belongs to a different product.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

## Plugin development

### Plugin development commands
Version boundary: Added in 2.3.0

The CLI supports plugin development, builds, database migration generation, and the `plugin:publish` and `plugin:add` commands. Use `create-medusa-app` to scaffold a plugin.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.3.0>

### Backend capabilities in plugins
Version boundary: Added in 2.4.0

A plugin distributed as an npm package can define HTTP routes and workflows, register subscribers, export custom modules, and define links between modules.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.4.0>

### Enabled plugins API
Version boundary: Added in 2.7.0

An API route lists the enabled plugins.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.7.0>

### Server assets in plugin builds
Version boundary: Changed in 2.14.0

Plugin builds now include server assets in their output.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>
