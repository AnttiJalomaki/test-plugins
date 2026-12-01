# Admin API and Extensions

## Admin API resources and client access

### Admin API endpoint coverage (9.0.0)

The Admin API is still under development in 9.0.0. Check that the release exposes each resource and operation your integration needs. [Admin API usage guide](https://devdocs.prestashop-project.org/9/admin-api/how-to-use/)

### Admin API resources (9.1.0)

The Admin API adds a `discountType` endpoint and support for position updates, and changes the product-combination endpoints. [Discount type](https://github.com/PrestaShop/PrestaShop/pull/40536) · [Position updates](https://github.com/PrestaShop/PrestaShop/pull/40243) · [Combination endpoints](https://github.com/PrestaShop/PrestaShop/pull/40563)

### Image-types list endpoint (9.1.5)

The image-types list endpoint now serves list requests that previously returned HTTP 405. [Image-types listing](https://github.com/PrestaShop/PrestaShop/pull/41760)

### Admin API client access (9.2.1)

In 9.2.1, disabling or deleting an API client revokes its Admin API access. The release also restricts scope assignment on API clients.

## Module lifecycle and storefront hooks

### Module lifecycle and configuration hooks (9.1.0)

Modules can react to module enable, disable, and upgrade events and to changes made through `Configuration::updateValue()`. [Module lifecycle hooks](https://github.com/PrestaShop/PrestaShop/pull/38839) · [Configuration hook](https://github.com/PrestaShop/PrestaShop/pull/38956)

### Product combination and storefront extension points (9.1.0)

Use `actionUpdateDefaultCombinationAfter` to react when a product's default combination is set. The release also adds hooks for free-shipping price calculation and extension points for storefront country and currency selection. [Combination hook](https://github.com/PrestaShop/PrestaShop/pull/40720) · [Shipping price hooks](https://github.com/PrestaShop/PrestaShop/pull/40730) · [Country and currency selection](https://github.com/PrestaShop/PrestaShop/pull/40403)

### Storefront 404 hook (9.1.5)

Register `actionNotFound` in a module to react when the storefront handles a 404. [Hook](https://github.com/PrestaShop/PrestaShop/pull/41824)

## Services and module entities

### Front-office Symfony container (9.0.0)

The front office exposes an experimental Symfony container that developers can use to access services.

### Doctrine discovery in modules (9.1.0)

Module entity auto-mapping now picks up entities in multiple subdirectories under `src/Entity`. [Doctrine auto-mapping change](https://github.com/PrestaShop/PrestaShop/pull/40094)

### Module entity placeholders (9.1.5)

Automatic cleanup of module `src/Entity` directories now removes `index.php` placeholders in nested subdirectories too. [Entity directory cleanup](https://github.com/PrestaShop/PrestaShop/pull/41727)

## Custom fields and multistore access

### Extra Properties (9.2 beta)

The PrestaShop 9.2 beta introduces native custom fields for any entity without requiring overrides. Extra Properties supports multistore and multilingual data across the back office, storefront, and Admin API. [Extra Properties](https://build.prestashop-project.org/news/2026/extra-properties-custom-data-fields/)

### Multistore Webservice access (8.2.9 and 9.2.1)

In PrestaShop 8.2.9 and 9.2.1, Webservice keys can be used only in the shops they are allowed to access. Record access is also limited to those shops.

## Source attributions

The 8.2.9 and 9.2.1 release-note items are attributed to **2026-11-prestashop-prestashop-release-notes**.

The beta feature news and Hummingbird design news, where present, are attributed to **build-release-news**.
