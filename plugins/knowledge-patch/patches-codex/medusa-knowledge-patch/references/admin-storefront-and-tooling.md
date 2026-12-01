# Admin, storefront, and tooling

## Admin components, views, and routes

### DataTable component

*(2.4.0)*

`@medusajs/ui` adds `DataTable` for tables with pagination, sorting, filtering, row selection, and commands.

### View configuration APIs

*(2.10.0)*

View configuration is feature-flagged and adds a Settings Module, API routes for view configuration, and an API for column introspection. [Feature flag](https://github.com/medusajs/medusa/pull/13171) · [View configuration routes](https://github.com/medusajs/medusa/pull/13177) · [Column introspection](https://github.com/medusajs/medusa/pull/13183)

### Additional columns in entity views

*(2.11.0)*

Admin entity views support configurable additional columns. [Entity view columns](https://github.com/medusajs/medusa/pull/13566)

### Admin route extension subpaths

*(2.7.0)*

Admin route extensions now accept an empty subpath. [Route extension change](https://github.com/medusajs/medusa/pull/12030)

### Admin extension routes

*(2.12.0)*

Custom Admin routes support React Router's splat and optional segments. Admin also supports custom route ranking. [Route segments](https://github.com/medusajs/medusa/pull/13547) · [Route ranking](https://github.com/medusajs/medusa/pull/13946)

### Right-to-left Admin layouts

*(2.11.0)*

The Admin dashboard supports right-to-left layouts. [Dashboard layout](https://github.com/medusajs/medusa/pull/11252)

## Admin editing and operations

### Admin metadata forms

*(2.5.0)*

Edit metadata from the Product Collection and Order pages in Admin.

### Product tag metadata

*(2.10.0)*

Add and edit metadata on product tags from Admin. [Product tag metadata](https://github.com/medusajs/medusa/pull/13272)

### Stock location metadata in Admin

*(2.14.0)*

Edit `metadata` from the stock-location form in Admin. [Stock location metadata](https://github.com/medusajs/medusa/pull/15025)

### Admin defaults for sales channels and stock locations

*(2.5.0)*

Admins can change the default sales channel and the default stock location in the dashboard.

### Customer addresses in Admin

*(2.7.0)*

Manage customer addresses from Admin or use the JS SDK's customer-address operations. [Customer address support](https://github.com/medusajs/medusa/pull/11871)

### Admin user deletion

*(2.12.0)*

Admin users can delete other users. [User deletion](https://github.com/medusajs/medusa/pull/13960)

### Locations and Shipping pagination

*(2.11.0)*

The Locations and Shipping settings can now display more than 20 locations. [Location listing](https://github.com/medusajs/medusa/pull/13571)

### Admin upload size limit

*(2.12.0)*

The Admin dashboard limits file uploads to 1 MB per file. [Dashboard upload limit](https://github.com/medusajs/medusa/pull/13981)

### Admin notification channel

*(2.13.0)*

The Admin notification drawer fetches notifications with `channel=feed`. Custom notifications intended for the drawer must use the `feed` channel and supply content in the format it expects. [Drawer filter](https://github.com/medusajs/medusa/pull/14549)

## Store and Admin product queries

### Store product type and tag endpoints

*(2.4.0)*

Store API clients can now access product types and tags through dedicated endpoints.

### Variant query inputs

*(2.5.0)*

Variant query parameters accept `sku`. In `StoreGetProductsParams`, the fields under `variants.options` are optional.

### Variant search by product properties

*(2.8.0)*

Product Module variant searches can now match properties of the parent product. [Variant search](https://github.com/medusajs/medusa/pull/12391)

### Variant identifier filters

*(2.14.0)*

The Store and Admin APIs can filter by variant `barcode`, `ean`, and `upc` alongside `sku`. [Variant filters](https://github.com/medusajs/medusa/pull/14826)

### Store collection filtering

*(2.11.0)*

Filter `GET /store/collections` by `id` to fetch specific collections. [Collection filters](https://github.com/medusajs/medusa/pull/13555)

### Deprecated options in Admin product updates

*(2026-09-medusajs-medusa-release-notes)*

In 2.21.2, Admin product update requests can omit the deprecated `options` field. [Product update request](https://github.com/medusajs/medusa/pull/16959)

## Product CSV import and export

### Product CSV metadata

*(2.10.0)*

Product CSV imports now accept metadata for products and variants. [CSV metadata handling](https://github.com/medusajs/medusa/pull/13304)

### Product CSV export

*(2.14.0)*

Product exports now include variant images and handle the `sales_channel_id` filter. [Variant images](https://github.com/medusajs/medusa/pull/14886) · [Sales channel filter](https://github.com/medusajs/medusa/pull/14450)

### Region prices in product CSV imports

*(2026-10-medusajs-medusa-release-notes)*

A product CSV export's region price columns can be imported back into Medusa. [Region price import](https://github.com/medusajs/medusa/pull/17464)

### Filters on Admin product exports

*(2026-10-medusajs-medusa-release-notes)*

Exporting products from the Admin product list applies the active list filters to the export. [Filtered product exports](https://github.com/medusajs/medusa/pull/17469)

## Admin languages, menu localization, and locales

### Admin translations

*(2.4.0)*

Admin adds Macedonian, Romanian, Simplified Chinese, Persian, Czech, Arabic, and Mongolian.

*(2.5.0)*

Admin adds a Greek translation.

*(2.7.0)*

Admin adds Lithuanian, Vietnamese, and Korean translations.

*(2.14.0)*

Admin adds British English for European-style date and time formatting, adds Croatian, and completes the Turkish translation. [British English](https://github.com/medusajs/medusa/pull/14902) · [Croatian](https://github.com/medusajs/medusa/pull/14919) · [Turkish](https://github.com/medusajs/medusa/pull/14991)

*(2026-09-medusajs-medusa-release-notes)*

Admin adds Finnish (`fi`) and Swedish (`sv`) in 2.21.1. [Finnish](https://github.com/medusajs/medusa/pull/16746) · [Swedish](https://github.com/medusajs/medusa/pull/16808)

### Admin menu localization

*(2.12.0)*

Admin menu item extensions support translated labels, and Admin registers a European Portuguese (`pt-PT`) locale. [Translated menu labels](https://github.com/medusajs/medusa/pull/13843) · [European Portuguese locale](https://github.com/medusajs/medusa/pull/13935)

### Mongolian locale

*(2.13.0)*

The default locale list now includes `mn-MN`. [Locale registration](https://github.com/medusajs/medusa/pull/14487)

## Project scaffolding, API specifications, and MCP

### Project names cannot contain dots

*(2.9.0)*

`create-medusa-app` now rejects project names containing a dot. [Project name validation](https://github.com/medusajs/medusa/pull/13042)

### Package manager selection for new projects

*(2.13.0)*

`create-medusa-app` installs dependencies with the package manager used to launch it. Override the choice with `--use-npm`, `--use-yarn`, or `--use-pnpm`. [Package manager support](https://github.com/medusajs/medusa/pull/14443)

```sh
pnpm dlx create-medusa-app@latest
```

### Monorepo scaffolding

*(2.14.0)*

`create-medusa-app` and `medusa new` now scaffold `dtc-starter` with separate backend and storefront packages. The standalone `medusa-starter-default` and `nextjs-starter-medusa` templates are deprecated. [Scaffolding change](https://github.com/medusajs/medusa/pull/14999)

### Versioned OpenAPI output

*(2.14.0)*

The OpenAPI CLI can version generated specifications. [OpenAPI output versioning](https://github.com/medusajs/medusa/pull/15123)

### MCP write access

*(2026-11-medusajs-medusa-release-notes)*

Medusa MCP supports write access through the **MCP and Connectors** settings. [MCP access settings](https://github.com/medusajs/medusa/pull/18010)

### Docs MCP authentication

*(2026-11-medusajs-medusa-release-notes)*

The Docs MCP server can be accessed without authentication. [Docs MCP access](https://github.com/medusajs/medusa/pull/17981)
