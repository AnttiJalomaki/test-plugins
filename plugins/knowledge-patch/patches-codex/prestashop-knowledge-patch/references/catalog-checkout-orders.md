# Catalog, Checkout, and Orders

## Back-office catalog editing

### Back-office rendering and product editor (9.0.0)

The back office now renders through Symfony and Twig, including Login, Products, Orders, Attributes, and Statuses. The legacy product editor has been removed.

### Symfony Tags management (9.1.0)

The back-office Tags page uses Symfony for its grid, filters, create and edit forms, and bulk actions. [Tags grid](https://github.com/PrestaShop/PrestaShop/pull/39516) · [Tag forms](https://github.com/PrestaShop/PrestaShop/pull/39649) · [Bulk deletion](https://github.com/PrestaShop/PrestaShop/pull/39977)

### Product feature value sorting (9.0.0)

Product feature values can be ordered manually or sorted automatically.

### Product feature values (9.1.5)

Staff can select custom feature values even when a feature has no predefined values. The Feature Values grid shows predefined values, and the Features grid defaults to sorting by position. [Custom values](https://github.com/PrestaShop/PrestaShop/pull/41736) · [Feature Values grid](https://github.com/PrestaShop/PrestaShop/pull/41735) · [Default sort](https://github.com/PrestaShop/PrestaShop/pull/41570)

### Manual special prices and unit prices (9.1.5)

The product editor preserves comma-formatted manual special prices. Unit-price ratio calculations handle currency conversion and specific prices. [Special price input](https://github.com/PrestaShop/PrestaShop/pull/41919) · [Unit-price calculation](https://github.com/PrestaShop/PrestaShop/pull/41713)

### Multistore stock and combination changes (9.1.5)

Stock behavior can now be changed in multistore, and `reserved_quantity` updates when **Share available quantities for sale** is enabled. Converting a product with combinations to a standard product resets `cache_default_attribute` for every shop. [Stock behavior](https://github.com/PrestaShop/PrestaShop/pull/41923) · [Shared stock](https://github.com/PrestaShop/PrestaShop/pull/40898) · [Default combination cache](https://github.com/PrestaShop/PrestaShop/pull/41468)

### Product cover images (9.1.5)

`Image::getCover()` resolves the cover within the current shop. Back-office product and combination cover URLs use the `small_default` thumbnail. [Cover scope](https://github.com/PrestaShop/PrestaShop/pull/41899) · [Cover URLs](https://github.com/PrestaShop/PrestaShop/pull/41871)

## Checkout and country eligibility

### Guest checkout and manual orders (9.0.0)

Shoppers can check out as guests even if they already have a customer account. Staff can create guest customers directly in the back office for manual orders.

### Checkout country eligibility (9.1.0)

Cart and order flows check that the selected country is enabled. In multistore, storefront country lists are limited to countries served by active carriers. [Country validation](https://github.com/PrestaShop/PrestaShop/pull/39788) · [Multistore country lists](https://github.com/PrestaShop/PrestaShop/pull/40044)

### Concurrent checkout (8.2.9 and 9.2.1)

PrestaShop 8.2.9 and 9.2.1 prevent concurrent checkouts of the same cart from creating duplicate orders.

### Native One Page Checkout (9.2 beta)

The PrestaShop 9.2 beta includes `ps_onepagecheckout`, a native module that puts the entire storefront checkout on one page. [One Page Checkout](https://build.prestashop-project.org/news/2026/introducing-one-page-checkout/)

## Discounts and cart rules

### Experimental discount system (9.1.0)

Enable the redesigned discounts under **Advanced Parameters > New & Experimental Features** for testing outside production. In this mode, Catalog, Cart, Free Shipping, and Free Gift discounts replace legacy cart rules, with priorities, validity dates, usage and eligibility limits, and automatic or promo-code application. [Discount system](https://build.prestashop-project.org/news/2026/improved-discounts-system/)

### Discount conditions and gifts (9.1.0)

In the experimental system, a discount can combine conditions for products and specific combinations, categories, brands, suppliers, countries, attributes, and features. Free Gift discounts exclude customizable products. [Combined conditions](https://github.com/PrestaShop/PrestaShop/pull/39979)

### Experimental discount editing (9.1.5)

With the discount feature flag enabled, the back office uses `GET /discount-types`. The Discount V2 form offers the highlight option and lets staff change the discount status on the edit page. [Discount types](https://github.com/PrestaShop/PrestaShop/pull/41944) · [Highlight option](https://github.com/PrestaShop/PrestaShop/pull/41573) · [Discount status](https://github.com/PrestaShop/PrestaShop/pull/41552)

### Legacy cart-rule compatibility selections (9.1.5)

Saving a cart rule preserves compatibility selections even when the remaining pages of the compatibility list have yet to load. [Cart rule selections](https://github.com/PrestaShop/PrestaShop/pull/40099)

### Cart free-shipping label (9.1.0)

The cart labels a discount as free shipping only when the discount grants it. A zero reduction amount on its own does not trigger the label. [Cart discount label](https://github.com/PrestaShop/PrestaShop/pull/40614)

### Cart-rule quantities at checkout (8.2.9 and 9.2.1)

In PrestaShop 8.2.9 and 9.2.1, order validation claims cart-rule quantity when it checks availability.

## Shipments, orders, payments, and invoices

### Experimental multi-carrier shipping (9.1.0)

Enable multi-carrier shipping under **Advanced Parameters > New & Experimental Features** for testing outside production. One order can contain shipments with different carriers, and staff can change a shipment's carrier, merge shipments, or split shipments that have no tracking number. [Shipments](https://build.prestashop-project.org/news/2026/introducing-shipments/) · [Tracking restriction](https://github.com/PrestaShop/PrestaShop/pull/39579)

### Order payments and tax totals (9.1.0)

Moving an order to a paid status records a payment even when invoicing is disabled. The back-office order summary always shows the tax total. [Payment registration](https://github.com/PrestaShop/PrestaShop/pull/40743) · [Tax total](https://github.com/PrestaShop/PrestaShop/pull/40554)

### Order status changes with deleted combinations (9.1.5)

In a single-shop installation, staff can change the status of an order containing a deleted product combination. [Order status update](https://github.com/PrestaShop/PrestaShop/pull/41652)

### Invoice display and filenames (9.1.5)

Invoices show the payment method even when no payment is recorded, and the order view displays the invoice prefix in the employee's language. Invoice downloads use a sanitized invoice number in the filename. [Payment method](https://github.com/PrestaShop/PrestaShop/pull/41611) · [Invoice prefix](https://github.com/PrestaShop/PrestaShop/pull/41665) · [Invoice filenames](https://github.com/PrestaShop/PrestaShop/pull/41457)

### Permission to add products to an order (8.2.9 and 9.2.1)

In PrestaShop 8.2.9 and 9.2.1, employees need order edit permission to add a product to an existing order.

### Back-office order message order (9.2.1)

PrestaShop 9.2.1 preserves the creation order of order messages recorded in the same second.

## Assistant availability

### Ask AI assistant (9.2 beta)

The Ask AI assistant is available to test in the PrestaShop 9.2 beta. [9.2 beta announcement](https://build.prestashop-project.org/news/2026/prestashop-9-2-beta1/)

## Source attributions

The 8.2.9 and 9.2.1 release-note items are attributed to **2026-11-prestashop-prestashop-release-notes**.

The beta feature news and Hummingbird design news, where present, are attributed to **build-release-news**.
