# Admin, storefront, and tooling

## Admin extensions and views

### Admin extensions in plugins
Version boundary: Added in 2.3.0

Medusa can load Admin extensions from plugins and from source. Plugin builds include Admin extensions.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.3.0>

### DataTable component
Version boundary: Added in 2.4.0

`@medusajs/ui` exports `DataTable`, an opinionated component built on `Table` and `@tanstack/react-table` that supports pagination, sorting, filtering, row selection, and commands.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.4.0>

### Admin extensions in packaged plugins
Version boundary: Changed in 2.7.0

Authors of packaged Admin extensions must add the `./admin` export to the plugin's `package.json` so the dashboard can import the built extensions. The root app and sources containing `medusa-plugin-options.json` still load as local extensions through a virtual module.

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

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.7.0>

### Admin route extension subpaths
Version boundary: Changed in 2.7.0

Admin route extensions accept empty subpaths.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.7.0>

### View configuration APIs
Version boundary: Added in 2.10.0

Medusa adds feature-flagged view configuration routes and an API for column introspection.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.10.0>

### Environment variables in plugin Admin extensions
Version boundary: Added in 2.11.0

The Admin bundler forwards environment variables to Admin extensions supplied by plugins.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### Additional columns in entity views
Version boundary: Added in 2.11.0

Admin entity views support configuring additional columns.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### Custom Admin route matching
Version boundary: Added in 2.12.0

Custom Admin routes support React Router splat and optional segments. Admin also supports ranking custom routes.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.12.0>

## Admin settings and customer records

### Admin metadata forms
Version boundary: Added in 2.5.0

Merchants can edit metadata on the Product Collection and Order pages in Admin.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.5.0>

### Admin defaults for sales channels and stock locations
Version boundary: Added in 2.5.0

Admins can update the default sales channel and default stock location from the dashboard.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.5.0>

### Customer addresses in Admin
Version boundary: Added in 2.7.0

Admins can add customer addresses from the dashboard, with JavaScript SDK support for customer addresses.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.7.0>

### Locations & Shipping pagination
Version boundary: Changed in 2.11.0

The Locations & Shipping settings page can browse beyond the first 20 locations.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

## Localization and translations

### Additional Admin languages
Version boundary: Added in 2.4.0

Medusa Admin adds Macedonian, Romanian, Simplified Chinese, Persian, Czech, Arabic, and Mongolian.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.4.0>

### Greek Admin locale
Version boundary: Added in 2.5.0

Medusa Admin is available in Greek.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.5.0>

### Additional Admin languages
Version boundary: Added in 2.7.0

The dashboard adds Lithuanian, Vietnamese, and Korean translations.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.7.0>

### Right-to-left Admin layouts
Version boundary: Added in 2.11.0

The Admin dashboard supports right-to-left layouts.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### Admin localization
Version boundary: Added in 2.12.0

Admin menu item extensions support translated labels. Admin also registers the Portuguese (Portugal) locale (`pt-PT`).

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.12.0>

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

### Tax-line translations
Version boundary: Added in 2.13.0

The experimental translation feature supports tax lines.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.13.0>

### Default locales
Version boundary: Added in 2.13.0

Lithuanian (`lt-LT`) and Mongolian (`mn-MN`) are in the default locale list.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.13.0>

### Admin languages and date formatting
Version boundary: Added in 2.14.0

Admin adds Croatian and a British English option for European-style date and time formatting. The Turkish translation is now complete.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Finnish and Swedish Admin locales
Version boundary: Added in 2.21.1

Admin is available in Finnish (`fi`) and Swedish (`sv`).

Source: <https://github.com/medusajs/medusa/releases/tag/v2.21.1>

### Persian default locale
Version boundary: Added in 2.22.1

The Translation Module seeds `fa-IR` as a default locale.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

### Request locale for Store product options
Version boundary: Changed in 2.22.3

Store API product option routes use the request locale.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.3>

## Product catalog APIs

### Store product type and tag endpoints
Version boundary: Added in 2.4.0

The Store API exposes endpoints for product types and product tags.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.4.0>

### Variant query parameters
Version boundary: Changed in 2.5.0

Variant query parameters accept `sku`. In `StoreGetProductsParams`, the fields under `variants.options` are optional.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.5.0>

### Store collection ID filter
Version boundary: Added in 2.11.0

The Store collections endpoint accepts an `id` filter.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### Variant identifier filters
Version boundary: Added in 2.14.0

Both the Store and Admin APIs support filtering by variant `sku`, `barcode`, `ean`, and `upc`.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Deprecated options in Admin product updates
Version boundary: Changed in 2.21.2

Admin product update requests may omit deprecated options.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.21.2>

## Product CSV imports and exports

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

## File uploads

### Direct file uploads
Version boundary: Added in 2.8.0

The File Module and its providers add methods for direct uploads, allowing clients to upload directly to a supported file provider.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.8.0>

### Base64 payloads for Admin uploads
Version boundary: Changed in 2.11.0

`/admin/uploads` now passes base64-encoded file contents to file providers. The bundled local and S3 providers handle the change. Custom providers must accept base64, and the release recommends supporting both base64 and the previous binary encoding.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### Admin upload size limit
Version boundary: Changed in 2.12.0

The Admin dashboard limits file uploads to 1 MB.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.12.0>

### File size in S3 presigned upload URLs
Version boundary: Changed in 2.23.1

The S3 file provider signs the file size into the presigned upload URL. S3 rejects uploads whose content length differs from the signed size.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.23.1>

## Notifications

### Notification sender and provider data
Version boundary: Added in 2.12.0

The notification model can store a `from` value and provider-specific data.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.12.0>

### Admin notification channel
Version boundary: Changed in 2.13.0

The Admin notification drawer fetches notifications with a fixed `channel=feed` filter. Use the `feed` channel for notifications intended for the drawer.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.13.0>

### SendGrid notification arguments
Version boundary: Added in 2.14.0

The SendGrid notification provider supports custom arguments on email notifications.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

## Project scaffolding and tooling

### Project names with dots
Version boundary: Changed in 2.9.0

`create-medusa-app` rejects project names containing a dot.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.9.0>

### Package manager selection for new projects
Version boundary: Changed in 2.13.0

`create-medusa-app` installs with the package manager used to launch it. Override the selection with `--use-npm`, `--use-yarn`, or `--use-pnpm`.

```bash
npx create-medusa-app@latest --use-pnpm
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.13.0>

### Build with a missing configuration file
Version boundary: Changed in 2.13.0

`medusa build` tolerates a missing Medusa configuration file.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.13.0>

### Monorepo scaffolding
Version boundary: Changed in 2.14.0

Both `create-medusa-app` and `medusa new` now scaffold the `dtc-starter` monorepo with separate backend and storefront packages. The `medusa-starter-default` and Next.js Starter Storefront repositories are deprecated in favor of the unified starter.

```bash
yarn dlx create-medusa-app@latest my-medusa-store
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Versioned OpenAPI output
Version boundary: Added in 2.14.0

The OpenAPI CLI supports versioning its generated specifications.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Medusa MCP write access
Version boundary: unversioned, documented as of 2026-11-26

Medusa MCP supports write access and has **MCP and Connectors** settings.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.23.1>
