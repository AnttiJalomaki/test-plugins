# Themes and Storefront

## Theme development, defaults, and packaging

### Hummingbird theme development (9.0.0)

The optional Hummingbird theme uses Bootstrap 5, TypeScript, and BEM class names, with a new directory layout replacing `_dev`. Its SCSS uses CSS `@layer`, separates Bootstrap styles from shop-specific styles, and exposes Bootstrap dark mode through an SCSS variable.

### Hummingbird 2.0 installation default (9.1.0)

Fresh 9.1 installations use Hummingbird 2.0. Modules that need the distribution's default theme can call `Theme::getDefaultTheme()`, and theme activation can unhook designated modules. [Default theme accessor](https://github.com/PrestaShop/PrestaShop/pull/40295) · [Unhooking on activation](https://github.com/PrestaShop/PrestaShop/pull/40572)

### Hummingbird version (9.2.0)

PrestaShop 9.2.0 updates its Composer dependency for Hummingbird to version 2.1.2. Use that version when testing storefront compatibility against the release. [9.2.0 release notes](https://github.com/PrestaShop/PrestaShop/releases/tag/9.2.0)

### Theme framework compatibility (9.1.5)

Core provides a helper for checking whether a theme's framework is compatible. [Theme compatibility helper](https://github.com/PrestaShop/PrestaShop/pull/40654)

### Hummingbird release packaging (9.1.5)

The release package omits Hummingbird's development files. Use the theme's development sources when rebuilding its assets. [Packaging change](https://github.com/PrestaShop/PrestaShop/pull/41761)

### Hummingbird design reference

Hummingbird has an official Figma file that theme developers can use as a storefront design reference. [June Core Monthly](https://build.prestashop-project.org/news/2026/core-monthly-2026-06-01-2026-06-30/)

## Rendering, image formats, and prices

### Storefront image formats (9.0.0)

The storefront supports WebP and AVIF images natively.

### Storefront presenters (9.0.0)

Categories, manufacturers, suppliers, and stores are now rendered through Presenters, which standardize the data used to render those pages.

### Storefront price variants (9.1.5)

Storefront templates can use the price variants supplied by core directly for display. [Template prices](https://github.com/PrestaShop/PrestaShop/pull/40977)

### Product cover images (9.1.5)

`Image::getCover()` resolves the cover within the current shop. Back-office product and combination cover URLs use the `small_default` thumbnail. [Cover scope](https://github.com/PrestaShop/PrestaShop/pull/41899) · [Cover URLs](https://github.com/PrestaShop/PrestaShop/pull/41871)

## URLs, breadcrumbs, and redirects

### Product URLs and breadcrumbs (9.0.0)

Default product URLs omit the category segment. Product breadcrumbs follow the category through which the shopper reached the product.

### Default-language URLs (9.0.0)

Shops can omit the default language's URL prefix so adding another language does not require redirects for the original language's URLs.

### Category redirects and filtered listings (9.0.0)

Inactive categories can use either permanent (301) or temporary (302) redirects. Filtered product listing pages are excluded from indexing.

### Per-shop URL schemas (9.1.5)

The **Schema of URLs** settings can be saved for an individual shop in multistore. [Shop URL settings](https://github.com/PrestaShop/PrestaShop/pull/41394)

### Generated storefront URLs (9.1.5)

CMS page, CMS category, manufacturer, and supplier URLs omit the meta title. Product URLs omit an empty EAN-13 segment. [Meta titles](https://github.com/PrestaShop/PrestaShop/pull/41808) · [Empty EAN-13](https://github.com/PrestaShop/PrestaShop/pull/41750)

## Search and indexing

### Storefront search and indexing (9.1.0)

Storefront search accepts special characters in queries. Ajax controllers are marked `noindex`. [Search queries](https://github.com/PrestaShop/PrestaShop/pull/39433) · [Ajax indexing](https://github.com/PrestaShop/PrestaShop/pull/38785)

### Search indexing of HTML (9.1.5)

Search indexing preserves word boundaries when stripping HTML from indexable content. [Search index text](https://github.com/PrestaShop/PrestaShop/pull/41840)

## Cart, checkout, and country eligibility

### Guest checkout and manual orders (9.0.0)

Shoppers can check out as guests even if they already have a customer account. Staff can create guest customers directly in the back office for manual orders.

### Product already in cart (9.0.0)

Shops can display a notification on the product page when the shopper already has that product in their cart.

### Checkout country eligibility (9.1.0)

Cart and order flows check that the selected country is enabled. In multistore, storefront country lists are limited to countries served by active carriers. [Country validation](https://github.com/PrestaShop/PrestaShop/pull/39788) · [Multistore country lists](https://github.com/PrestaShop/PrestaShop/pull/40044)

### Cart free-shipping label (9.1.0)

The cart labels a discount as free shipping only when the discount grants it. A zero reduction amount on its own does not trigger the label. [Cart discount label](https://github.com/PrestaShop/PrestaShop/pull/40614)

### Native One Page Checkout

The PrestaShop 9.2 beta includes `ps_onepagecheckout`, a native module that puts the entire storefront checkout on one page. [One Page Checkout](https://build.prestashop-project.org/news/2026/introducing-one-page-checkout/)

### Concurrent checkout (8.2.9 and 9.2.1)

Both releases prevent concurrent checkouts of the same cart from creating duplicate orders.

### Cart-rule quantities at checkout (8.2.9 and 9.2.1)

In both releases, order validation claims cart-rule quantity when it checks availability.

## Source attribution

Guidance attributed to 8.2.9 and 9.2.1 comes from batch `2026-11-prestashop-prestashop-release-notes`; items specific to 9.2.1 are labeled accordingly.

Guidance attributed to 9.2.0 comes from batch `2026-09-prestashop-prestashop-release-notes`.

The linked news guidance comes from batch `build-release-news`. Features described as part of the 9.2 beta retain that beta scope.
