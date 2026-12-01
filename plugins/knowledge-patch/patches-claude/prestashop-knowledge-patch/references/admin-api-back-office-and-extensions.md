# Admin API, Back Office, and Extensions

## Admin API and custom data

### Admin API endpoint coverage (9.0.0)

The Admin API is still under development in 9.0.0. Check that the release exposes each resource and operation your integration needs. [Admin API usage guide](https://devdocs.prestashop-project.org/9/admin-api/how-to-use/)

### Admin API resources (9.1.0)

The Admin API adds a `discountType` endpoint and support for position updates, and changes the product-combination endpoints. [Discount type](https://github.com/PrestaShop/PrestaShop/pull/40536) · [Position updates](https://github.com/PrestaShop/PrestaShop/pull/40243) · [Combination endpoints](https://github.com/PrestaShop/PrestaShop/pull/40563)

### Image-types list endpoint (9.1.5)

The image-types list endpoint now serves list requests that previously returned HTTP 405. [Image-types listing](https://github.com/PrestaShop/PrestaShop/pull/41760)

### Extra Properties

The PrestaShop 9.2 beta introduces native custom fields for any entity without requiring overrides. Extra Properties supports multistore and multilingual data across the back office, storefront, and Admin API. [Extra Properties](https://build.prestashop-project.org/news/2026/extra-properties-custom-data-fields/)

## Module integration and service access

### Front-office Symfony container (9.0.0)

The front office exposes an experimental Symfony container that developers can use to access services.

### Module lifecycle and configuration hooks (9.1.0)

Modules can react to module enable, disable, and upgrade events and to changes made through `Configuration::updateValue()`. [Module lifecycle hooks](https://github.com/PrestaShop/PrestaShop/pull/38839) · [Configuration hook](https://github.com/PrestaShop/PrestaShop/pull/38956)

### Product combination and storefront extension points (9.1.0)

Use `actionUpdateDefaultCombinationAfter` to react when a product's default combination is set. The release also adds hooks for free-shipping price calculation and extension points for storefront country and currency selection. [Combination hook](https://github.com/PrestaShop/PrestaShop/pull/40720) · [Shipping price hooks](https://github.com/PrestaShop/PrestaShop/pull/40730) · [Country and currency selection](https://github.com/PrestaShop/PrestaShop/pull/40403)

### Doctrine discovery in modules (9.1.0)

Module entity auto-mapping now picks up entities in multiple subdirectories under `src/Entity`. [Doctrine auto-mapping change](https://github.com/PrestaShop/PrestaShop/pull/40094)

### Module entity placeholders (9.1.5)

Automatic cleanup of module `src/Entity` directories now removes `index.php` placeholders in nested subdirectories too. [Entity directory cleanup](https://github.com/PrestaShop/PrestaShop/pull/41727)

### Storefront 404 hook (9.1.5)

Register `actionNotFound` in a module to react when the storefront handles a 404. [Hook](https://github.com/PrestaShop/PrestaShop/pull/41824)

### Nullable storefront product lookup (9.1.5)

`ProductController::getProduct()` can return `null`. Code using the result should check that a product was found. [Return type](https://github.com/PrestaShop/PrestaShop/pull/42000)

## Back-office rendering and navigation

### Back-office rendering and product editor (9.0.0)

The back office now renders through Symfony and Twig, including Login, Products, Orders, Attributes, and Statuses. The legacy product editor has been removed.

### Symfony Tags management (9.1.0)

The back-office Tags page uses Symfony for its grid, filters, create and edit forms, and bulk actions. [Tags grid](https://github.com/PrestaShop/PrestaShop/pull/39516) · [Tag forms](https://github.com/PrestaShop/PrestaShop/pull/39649) · [Bulk deletion](https://github.com/PrestaShop/PrestaShop/pull/39977)

### HTMLPurifier cache directory (9.1.5)

HTMLPurifier now honors the configured cache directory when used through the Twig extension. [Twig extension](https://github.com/PrestaShop/PrestaShop/pull/41675) · [Cache directory handling](https://github.com/PrestaShop/PrestaShop/pull/41842)

### Back-office links for subfolder installations (9.1.0)

The admin login's HTTP-to-HTTPS redirect and Quick Access links now preserve the shop's installation subfolder. [Login redirect](https://github.com/PrestaShop/PrestaShop/pull/40050) · [Quick Access links](https://github.com/PrestaShop/PrestaShop/pull/39854)

### Ask AI assistant

The Ask AI assistant is available to test in the PrestaShop 9.2 beta. [9.2 beta announcement](https://build.prestashop-project.org/news/2026/prestashop-9-2-beta1/)

## Product editing and multistore stock

### Product feature value sorting (9.0.0)

Product feature values can be ordered manually or sorted automatically.

### Product feature values (9.1.5)

Staff can select custom feature values even when a feature has no predefined values. The Feature Values grid shows predefined values, and the Features grid defaults to sorting by position. [Custom values](https://github.com/PrestaShop/PrestaShop/pull/41736) · [Feature Values grid](https://github.com/PrestaShop/PrestaShop/pull/41735) · [Default sort](https://github.com/PrestaShop/PrestaShop/pull/41570)

### Manual special prices and unit prices (9.1.5)

The product editor preserves comma-formatted manual special prices. Unit-price ratio calculations handle currency conversion and specific prices. [Special price input](https://github.com/PrestaShop/PrestaShop/pull/41919) · [Unit-price calculation](https://github.com/PrestaShop/PrestaShop/pull/41713)

### Multistore stock and combination changes (9.1.5)

Stock behavior can now be changed in multistore, and `reserved_quantity` updates when **Share available quantities for sale** is enabled. Converting a product with combinations to a standard product resets `cache_default_attribute` for every shop. [Stock behavior](https://github.com/PrestaShop/PrestaShop/pull/41923) · [Shared stock](https://github.com/PrestaShop/PrestaShop/pull/40898) · [Default combination cache](https://github.com/PrestaShop/PrestaShop/pull/41468)

## Orders, payments, and invoices

### Order payments and tax totals (9.1.0)

Moving an order to a paid status records a payment even when invoicing is disabled. The back-office order summary always shows the tax total. [Payment registration](https://github.com/PrestaShop/PrestaShop/pull/40743) · [Tax total](https://github.com/PrestaShop/PrestaShop/pull/40554)

### Order status changes with deleted combinations (9.1.5)

In a single-shop installation, staff can change the status of an order containing a deleted product combination. [Order status update](https://github.com/PrestaShop/PrestaShop/pull/41652)

### Invoice display and filenames (9.1.5)

Invoices show the payment method even when no payment is recorded, and the order view displays the invoice prefix in the employee's language. Invoice downloads use a sanitized invoice number in the filename. [Payment method](https://github.com/PrestaShop/PrestaShop/pull/41611) · [Invoice prefix](https://github.com/PrestaShop/PrestaShop/pull/41665) · [Invoice filenames](https://github.com/PrestaShop/PrestaShop/pull/41457)

### Back-office order message order (9.2.1)

PrestaShop 9.2.1 preserves the creation order of order messages recorded in the same second.

## Experimental shipments

### Experimental multi-carrier shipping (9.1.0)

Enable multi-carrier shipping under **Advanced Parameters > New & Experimental Features** for testing outside production. One order can contain shipments with different carriers, and staff can change a shipment's carrier, merge shipments, or split shipments that have no tracking number. [Shipments](https://build.prestashop-project.org/news/2026/introducing-shipments/) · [Tracking restriction](https://github.com/PrestaShop/PrestaShop/pull/39579)

## Experimental discounts and legacy cart rules

### Experimental discount system (9.1.0)

Enable the redesigned discounts under **Advanced Parameters > New & Experimental Features** for testing outside production. In this mode, Catalog, Cart, Free Shipping, and Free Gift discounts replace legacy cart rules, with priorities, validity dates, usage and eligibility limits, and automatic or promo-code application. [Discount system](https://build.prestashop-project.org/news/2026/improved-discounts-system/)

### Discount conditions and gifts (9.1.0)

In the experimental system, a discount can combine conditions for products and specific combinations, categories, brands, suppliers, countries, attributes, and features. Free Gift discounts exclude customizable products. [Combined conditions](https://github.com/PrestaShop/PrestaShop/pull/39979)

### Experimental discount editing (9.1.5)

With the discount feature flag enabled, the back office uses `GET /discount-types`. The Discount V2 form offers the highlight option and lets staff change the discount status on the edit page. [Discount types](https://github.com/PrestaShop/PrestaShop/pull/41944) · [Highlight option](https://github.com/PrestaShop/PrestaShop/pull/41573) · [Discount status](https://github.com/PrestaShop/PrestaShop/pull/41552)

### Legacy cart-rule compatibility selections (9.1.5)

Saving a cart rule preserves compatibility selections even when the remaining pages of the compatibility list have yet to load. [Cart rule selections](https://github.com/PrestaShop/PrestaShop/pull/40099)

## Source attribution

Guidance attributed to 9.2.1 comes from batch `2026-11-prestashop-prestashop-release-notes`.

The linked news guidance comes from batch `build-release-news`. Features described as part of the 9.2 beta retain that beta scope.
