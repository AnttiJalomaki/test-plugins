# Core and Storefront

Parenthesized heading labels identify the source batch; the text retains specific dot-release and product qualifications.

## Runtime requirements and upgrade compatibility

### WordPress version requirements (10.8.0)

WooCommerce 10.8 requires WordPress 6.9 or later. On WordPress 7.0, WooCommerce aligns admin controls and notices with core styling, and its legacy Select2 and address autocomplete styles follow the configured admin color scheme. [Minimum version](https://github.com/woocommerce/woocommerce/pull/65211) · [WordPress 7.0 admin styling](https://developer.woocommerce.com/2026/05/26/woocommerce-10-8-0-release/#h-ready-for-wordpress-7-0)

### First stable 9.9 release (9.9.0)

WooCommerce 9.9.3 was the first stable release in the 9.9 series. [Dot release notes](https://developer.woocommerce.com/2025/06/09/woocommerce-9-9-1-9-9-3-dot-release/)

### First stable 10.0 release (10.0.0)

WooCommerce 10.0.2 became the first stable release in the 10.0 series on July 14, 2025. [Dot release notes](https://developer.woocommerce.com/2025/07/14/woocommerce-10-0-1-10-0-2-dot-release/)

### First stable 10.2 release (10.2.0)

WooCommerce 10.2.1 was the first stable release in the 10.2 series, on September 22, 2025. [10.2.1 release notes](https://developer.woocommerce.com/2025/09/22/woocommerce-10-2-1-dot-release/)

### Stable core release and security coverage

The release index marks WooCommerce 11.1.0, listed for September 3, 2026, as stable. Use the latest core release for security updates, since the index considers only the latest version fully secure. [Release index](https://developer.woocommerce.com/releases/) · [11.1.0 ZIP](https://downloads.wordpress.org/plugin/woocommerce.11.1.0.zip)

### Dashboard update availability (10.9.0)

The WordPress.org Plugin Directory's 24-hour release cooldown can delay the dashboard update for 10.9.0. The release is available through WordPress.org for manual updates during that window. [Release clarification](https://developer.woocommerce.com/2026/06/23/woocommerce-10-9/#comment-187927) · [Plugin Directory policy](https://wordpress.org/news/2026/06/pts/)

### Temporary errors during updates (10.9.0)

WordPress can display a fatal-error notice or send a recovery email while updating WooCommerce to 10.9.0. After the update finishes, reload the admin page and, if the error persists, clear the site or server cache or ask your host to restart PHP or flush OPcache. [Release notes](https://developer.woocommerce.com/2026/06/23/woocommerce-10-9/) · [Update reports](https://github.com/woocommerce/woocommerce/issues/66031)

### Disabled PHP system information in 9.9.4 (9.9.0)

WooCommerce 9.9.4 uses a fallback message when the host disables `php_uname()`, allowing it to run in environments that block the function. [PHP fallback](https://github.com/woocommerce/woocommerce/pull/58734)

### Right-to-left price display in 10.2.1 (10.2.0)

WooCommerce 10.2.1 restores the correct display direction for prices on right-to-left storefronts affected by the 10.2.0 CSS change. [RTL price fix](https://github.com/woocommerce/woocommerce/pull/61000)

### Gutenberg 21.2 compatibility in 10.0.4 (10.0.0)

WooCommerce 10.0.4 restores affected Analytics screens on sites running the Gutenberg 21.2 plugin. [Compatibility fix](https://github.com/woocommerce/woocommerce/pull/59846)

### AMP plugin compatibility in 10.2.1 (10.2.0)

WooCommerce 10.2.1 downgrades Emogrifier to resolve a conflict with the WordPress AMP plugin. The conflict came from incompatible major versions of `sabberworm/php-css-parser`. [AMP compatibility fix](https://github.com/woocommerce/woocommerce/pull/60997) · [Dependency details](https://developer.woocommerce.com/2025/09/17/woocommerce-10-2-a-faster-cart-and-more-ways-to-showcase-products/#comment-98477)

### WordPress 7.0 admin compatibility in 10.6.2 (10.6.0)

WooCommerce 10.6.2 corrects WordPress 7.0 layout issues in Analytics, dashboard cards, and order screens, and fixes a re-render loop in the Activity panel. [10.6.2 release notes](https://developer.woocommerce.com/2026/03/31/woocommerce-10-6-2-dot-release/)

### Shop pages edited with Divi Builder (10.5.1)

WooCommerce reverts a 10.5 change that could trigger PHP warnings and prevent products from appearing on shop pages edited with Divi Builder. [Divi compatibility rollback](https://github.com/woocommerce/woocommerce/pull/63202)

## Database updates and scheduled work

### Automatic database updates (9.9.0)

Database updates and migrations run in the background by default on all stores. Return `false` from `woocommerce_enable_auto_update_db` to opt out. [Automatic database update release notes](https://developer.woocommerce.com/2025/06/09/woocommerce-9-9-its-fast-period/#h-automatic-database-updates)

```php
add_filter( 'woocommerce_enable_auto_update_db', '__return_false' );
```

### Database updates

**10.0.0** — The 10.0 database update changes the multisite visibility setting via `wc_update_1000_multisite_visibility_setting` and removes the Patterns Toolkit transient via `wc_update_1000_remove_patterns_toolkit_transient`. [Visibility update](https://github.com/woocommerce/woocommerce/pull/58613) · [Transient cleanup](https://github.com/woocommerce/woocommerce/pull/58528)

**10.4.0** — The 10.4 database upgrade runs `wc_update_1040_add_idx_date_paid_status_parent` to add the paid date, status, and parent index and `wc_update_1040_cleanup_legacy_ptk_patterns_fetching` to clean up legacy Patterns Toolkit fetching. [Index migration](https://github.com/woocommerce/woocommerce/pull/61263) · [Pattern cleanup](https://github.com/woocommerce/woocommerce/pull/61749)

### Comments table database update

**10.3.0** — The 10.3 database upgrade adds a date and type index to the comments table via `wc_update_1030_add_comments_date_type_index`. [Database migration](https://github.com/woocommerce/woocommerce/pull/61288)

**10.6.0** — The 10.6 database upgrade runs `wc_update_1060_add_woo_idx_comment_approved_type_index` to add an index on comment approval and type. [Database migration](https://github.com/woocommerce/woocommerce/pull/62805)

### Database update

**10.9.0** — WooCommerce 10.9.0 includes a database update. [Release notes](https://developer.woocommerce.com/2026/06/23/woocommerce-10-9/)

**11.0.0** — Upgrading to WooCommerce 11.0.0 includes a database update. [Release notes](https://developer.woocommerce.com/2026/08/04/woocommerce-11-0/)

**2026-11-woocommerce-release-notes** — Upgrading to WooCommerce 11.3.0 includes a database update. [Release notes](https://developer.woocommerce.com/2026/11/11/woocommerce-11-3-0-release-notes/)

### Action Scheduler 4.0.0 (11.0.0)

WooCommerce 11.0 bundles Action Scheduler 4.0.0. Extensions that use the bundled scheduler should verify their scheduled jobs against this version. [Action Scheduler 4.0.0 changes](https://developer.woocommerce.com/2026/06/17/changes-to-action-scheduler/)

## Product editor migrations and lifecycle hooks

### Experimental product editor components removed (9.7.0)

Remove dependencies on `__experimentalWooProductFieldItem`, `__experimentalWooProductSectionItem`, `__experimentalWooProductTabItem`, `__experimentalProductSectionLayout`, and `__experimentalProductFieldSection` from `@woocommerce/components`.

### Experimental product editor deprecated (10.1.0)

The block-based product editor is deprecated and its feature toggle is hidden for most users. Stores that already enabled the editor can still use it in 10.1. [Deprecation notice](https://developer.woocommerce.com/2025/08/12/woocommerce-10-1/#h-other-important-information)

### Block-based Product Editor on WordPress 6.9 in 10.4.2 (10.4.0)

WooCommerce 10.4.2 restores the **Full editor** action in the **Description** section of the block-based Product Editor on WordPress 6.9. [Product Editor compatibility fix](https://github.com/woocommerce/woocommerce/pull/62428)

### Product Editor Beta retirement (11.0.0)

WooCommerce 11.0 completes the deprecation of the Product Editor Beta. Move integrations that depend on the beta editor to the classic product editor. [Product Editor Beta retirement](https://developer.woocommerce.com/2026/06/02/product-editor-beta-retiring/)

### Product save and reorder hooks

WooCommerce 11.2 changes product lifecycle hooks for saving and reordering products. Test extensions that rely on callbacks during either operation before upgrading. [Product lifecycle hooks advisory](https://developer.woocommerce.com/2026/08/25/product-lifecycle-hooks/)

## Theme integration, scripts, and block registration

### Block theme detection (9.9.0)

WooCommerce 9.9 deprecates `wc_current_theme_is_fse_theme()`. Use WordPress core’s `wp_is_block_theme()`. [Developer advisory](https://developer.woocommerce.com/2025/05/12/developer-advisory-deprecation-of-wc_current_theme_is_fse_theme/)

### WooCommerce script handles (10.3.0)

Declare WooCommerce script dependencies explicitly using the new `wc-` handles, such as `wc-accounting` and `wc-jquery-payment`. WooCommerce 10.3.3 provides compatibility aliases for legacy frontend and admin handles, 10.3.4 removes their general deprecation notices, and 10.3.5 removes the remaining `accounting` warning from the Price Filter widget. [Handle changes](https://github.com/woocommerce/woocommerce/pull/60536) · [Compatibility aliases](https://github.com/woocommerce/woocommerce/pull/61599) · [Notice removal](https://github.com/woocommerce/woocommerce/pull/61693) · [Price Filter widget](https://github.com/woocommerce/woocommerce/pull/61844)

### Conditional block registration (11.1.0)

WooCommerce skips block type and pattern registration on requests that cannot render or edit blocks, including Store API and REST requests, and handles product and variation descriptions on demand. Extensions that render blocks on these requests can opt back in with `woocommerce_should_register_blocks`. [Block registration advisory](https://developer.woocommerce.com/2026/08/31/block-registration-skips-11-1/)

```php
add_filter( 'woocommerce_should_register_blocks', '__return_true' );
```

### Block styles in classic themes in 9.9.5 (9.9.0)

Styles declared in metadata for dynamically rendered interactive blocks load only when the corresponding block appears on the page, including in classic themes. [Block style loading change](https://github.com/woocommerce/woocommerce/pull/58993)

### Legacy assets in block themes in 10.3.5 (10.3.0)

Block themes using the **Classic Template** or **Product Image Gallery** block can use `remove_theme_support()` to control legacy WooCommerce script and style loading. [Theme asset loading](https://github.com/woocommerce/woocommerce/pull/61837)

### Block template registration (10.2.0)

WooCommerce adopts the Template Registration API introduced in WordPress 6.7 for its block templates. To customize templates such as Single Product or the category, tag, or brand product listings, open **Site Editor → All Templates → Add Template**. [Block template release notes](https://developer.woocommerce.com/2025/09/17/woocommerce-10-2-a-faster-cart-and-more-ways-to-showcase-products/#h-simplified-block-templates)

### WordPress 6.9 editor compatibility in 10.2.1 (10.2.0)

WooCommerce 10.2.1 moves editor calls from deprecated `core/edit-site` methods to the `core/editor` API and updates template recognition when registering product blocks for WordPress 6.9 and upcoming Gutenberg releases. [Editor compatibility change](https://github.com/woocommerce/woocommerce/pull/61009)

### Database-stored template parts in 10.2.2 (10.2.0)

WooCommerce 10.2.2 prevents a fatal error when plugins modify the default template query parameters and it returns database-stored `wp_template_part` entries. The loader checks for a filesystem `path` before trying to read a template part from disk. [Template part compatibility fix](https://github.com/woocommerce/woocommerce/pull/61171)

### Storefront accessibility and theme support (10.0.0)

The release reports WCAG 2.2 AA conformance for WooCommerce 10.0 with a core WordPress or accessibility-ready theme. It updates semantic markup, form feedback, and keyboard focus in storefront blocks including Cart, Checkout, and Product Gallery. [Accessibility release notes](https://developer.woocommerce.com/2025/07/14/woocommerce-10-0-investing-in-accessibility/#h-frontend-accessibility-improvements)

### Shared block editor assets (11.1.0)

An experimental feature replaces per-block editor scripts and styles with shared JavaScript and CSS bundles. It is disabled by default in 11.1 and applies only to block editor assets. [Editor bundles](https://github.com/woocommerce/woocommerce/pull/66200)

### Admin brand colors can affect storefront styles (9.6.1)

In WooCommerce 9.6.1, the new admin palette can change storefront colors in themes that rely on default WooCommerce styles, including notices (`.woocommerce-error`, `.woocommerce-info`, `.woocommerce-message`), classic payment boxes (`.payment_box`), the price slider widget, and link hover states. Upgrade to 9.6.2 to restore the intended theme colors on affected stores.

### Store Notice follows theme switches (9.7.0)

Switching to a block theme automatically disables an active Store Notice. Switching back to a classic theme restores it if it was previously enabled. Manage the notice in the Customizer (`/wp-admin/customize.php`).

### Product Image block lazy loading (10.6.0)

The Product Image block lazy-loads images by default. Use `woocommerce_product_image_loading_attr` to override its loading attribute. [Lazy-loading advisory](https://developer.woocommerce.com/2026/02/20/product-images-are-now-lazy-loaded-by-default-in-woocommerce-10-6/)

### Breadcrumb filter accepts a null context (10.6.0)

With the WordPress Core Breadcrumbs block, the second argument passed to `woocommerce_get_breadcrumb` can be `null`. Check it before calling methods on the breadcrumb object in an existing callback. [Breadcrumbs advisory](https://developer.woocommerce.com/2026/02/23/second-parameter-of-woocommerce_get_breadcrumb-may-be-null-for-core-breadcrumbs-block-in-woocommerce-10-6/)

## Admin settings, onboarding, and policy pages

### Removed onboarding settings keys (9.8.0)

Admin scripts that read `wcSettings.admin.onboarding` must stop relying on its `euCountries` and `local_Info` keys. Both keys were removed.

### Retired WooCommerce Admin feature flags (11.1.0)

Some stable WooCommerce Admin features now load directly. For the affected flags, `Features::is_enabled()` and `window.wcAdminFeatures` return compatibility values and emit deprecation warnings, so remove extension gates that rely on those flags. [Feature flag retirement advisory](https://developer.woocommerce.com/2026/08/31/retiring-stable-feature-flags/)

### Order Attribution banner database update (9.8.0)

The database update removes the `woocommerce_order_attribution_install_banner_dismissed` option. The installation banner’s dismissal status is now stored in user meta.

### Blueprints for store settings (9.9.0)

Import and export core WooCommerce settings under **WooCommerce → Settings → Advanced → Blueprints** or through WP-CLI. Use the existing data import and export tools for products, orders, and customers. [Blueprints documentation](https://woocommerce.com/document/woocommerce-blueprints/)

### Coming Soon templates (9.8.0)

Coming Soon mode offers five designs that merchants can customize in the WordPress block editor. [Coming Soon page settings](https://woocommerce.com/document/configuring-woocommerce-settings/coming-soon-mode/#customizing-the-coming-soon-page)

### Empty product catalog onboarding (9.8.0)

**Products → All Products** redirects to the **Add product** task when the store has no products. The task lets merchants choose a product type or import sample products.

### Admin dashboard reviews widget (10.5.1)

WooCommerce restores the legacy admin dashboard reviews widget to resolve errors some stores encountered after upgrading to 10.5. [Reviews widget rollback](https://github.com/woocommerce/woocommerce/pull/63168)

### Admin network-loss notices (10.8.0)

WooCommerce admin shows a banner when the browser loses its connection and reports save requests that fail because of network loss. [Admin network notices](https://github.com/woocommerce/woocommerce/pull/64334)

### Setup guidance in the admin (10.9.0)

The task list reminder bar was removed from most WooCommerce admin pages. Find setup guidance on the WooCommerce dashboard or in the activity panel. [Release notes](https://developer.woocommerce.com/2026/06/23/woocommerce-10-9/)

### Experimental Settings UI (11.0.0)

The new Settings UI is available as an experimental feature in WooCommerce 11.0. [Settings UI announcement](https://developer.woocommerce.com/2026/07/08/settings-ui/)

### Refund and returns policy page (2026-11-woocommerce-release-notes)

Select the store’s refund and returns policy page in WooCommerce settings. WooCommerce labels the selected page in the WordPress Pages list and links to it in structured data. [Release notes](https://developer.woocommerce.com/2026/11/11/woocommerce-11-3-0-release-notes/)

## Product Collection, filters, and catalog styling

### Default sorting for Product Collection (9.8.0)

The Product Collection block exposes **Order by** when its query type is **Default**, including in catalog and category templates. Changing this order affects every Product Collection block that uses the default query.

### Client-side navigation for Product Collection (9.9.0)

Product Collection uses block support declarations to determine compatibility with client-side navigation. Third-party blocks that support it can opt in through `supports.interactivity.clientNavigation` in `block.json`. [Product Collection release notes](https://developer.woocommerce.com/2025/06/09/woocommerce-9-9-its-fast-period/#h-more-new-features-and-updates)

```json
{
  "supports": {
    "interactivity": {
      "clientNavigation": true
    }
  }
}
```

### Product Filters block (9.9.0)

Place the new Product Filters block inside a Product Collection to filter that collection without reloading the page. The filters appear in a modal on mobile. [Product Filters release notes](https://developer.woocommerce.com/2025/06/09/woocommerce-9-9-its-fast-period/#h-new-block-product-filters)

### Category, Brand, and Tag filters (10.2.0)

Use the Category, Brand, and Tag Taxonomy Filter blocks with Product Collection to let shoppers combine filters across these taxonomies. [Taxonomy Filter release notes](https://developer.woocommerce.com/2025/09/17/woocommerce-10-2-a-faster-cart-and-more-ways-to-showcase-products/#h-new-taxonomy-filter-block)

### Menu order in Product Filters (10.6.0)

Choose the `menu_order` sort option in the taxonomy filter block to display categories or brands in the custom order set by dragging and dropping terms in the admin. [Taxonomy filter ordering](https://github.com/woocommerce/woocommerce/pull/62940)

### Product collections by category or tag (10.1.0)

Choose **Products by Category** or **Products by Tag** in the Product Collection block and use its inline taxonomy controls to build a grid for the selected category or tag. [Collection variations](https://github.com/woocommerce/woocommerce/pull/58440)

### Product Collection pickers (10.6.0)

Choose **Products by Brand** in the Product Collection block to build a collection for a selected brand. When adding a Handpicked Products, Products by Brand, Products by Category, or Products by Tag collection, the editor opens the corresponding product or taxonomy picker first. [Handpicked products](https://github.com/woocommerce/woocommerce/pull/62989) · [Brand picker](https://github.com/woocommerce/woocommerce/pull/63023) · [Category and tag pickers](https://github.com/woocommerce/woocommerce/pull/62993)

### Product Collection carousel (10.2.0)

Choose the Carousel layout in the Product Collection block for a manually scrollable display. The block lets you style and reposition the navigation arrows. [Carousel release notes](https://developer.woocommerce.com/2025/09/17/woocommerce-10-2-a-faster-cart-and-more-ways-to-showcase-products/#h-product-collection-carousel) · [Carousel scrolling behavior](https://developer.woocommerce.com/2025/09/17/woocommerce-10-2-a-faster-cart-and-more-ways-to-showcase-products/#comment-100343)

### Product Collection carousel controls (10.4.0)

The Product Collection carousel displays its next and previous buttons on mobile and at zoomed layouts. The buttons now have labels that identify their direction. [Carousel accessibility changes](https://developer.woocommerce.com/2025/12/10/woocommerce-10-4-the-interactivity-api-mini-cart-goes-live/#h-accessibility-improvements)

### Cart Cross-Sells moves to Product Collection (10.2.0)

New stores and newly inserted Cart blocks use the Product Collection block’s Cross-Sells collection by default. The soft-deprecated Cart Cross-Sells block is hidden from the inserter, and existing instances can switch to the new collection through the block’s **Transform** control. [Cross-Sells developer advisory](https://developer.woocommerce.com/2025/08/28/developer-advisory-product-collection-blocks-cross-sells-replaces-the-cart-cross-sells/)

### Featured Product and Featured Category inner blocks (10.4.0)

Customize the contents and layout of Featured Product and Featured Category using inner blocks in place of the old visibility toggles. Featured Category adds **Category Title** and **Category Description** inner blocks. [Featured block changes](https://github.com/woocommerce/woocommerce/pull/60779)

### Featured Category in Terms Query (2026-11-woocommerce-release-notes)

Place a Featured Category block inside Terms Query to display a collection of product categories using the same design for each category. [Release notes](https://developer.woocommerce.com/2026/11/11/woocommerce-11-3-0-release-notes/)

### Catalog block styling (2026-11-woocommerce-release-notes)

The Product, Featured Product, Featured Category, and Product Categories List blocks have expanded color, spacing, and border controls in the block editor. The available controls vary by block. [Release notes](https://developer.woocommerce.com/2026/11/11/woocommerce-11-3-0-release-notes/)

### Sale badge text in blocks (10.0.0)

Use the frontend filter `woocommerce_sale_badge_text` to change the block-based sale badge label. The filter passes the product object as its second argument. [Sale badge filter](https://github.com/woocommerce/woocommerce/pull/57914)

```php
add_filter( 'woocommerce_sale_badge_text', function ( $text, $product ) {
    return $product->is_type( 'variable' ) ? 'Options on sale' : $text;
}, 10, 2 );
```

### On-Sale Badge display options (2026-11-woocommerce-release-notes)

In the block editor, set the On-Sale Badge to show the discount amount, discount percentage, or custom text. Use its built-in styling controls in product collections and galleries. [Release notes](https://developer.woocommerce.com/2026/11/11/woocommerce-11-3-0-release-notes/)

### Layered navigation cache limit (10.8.0)

Layered navigation filter caches are now capped by default to limit their growth in `wp_options`. [Layered navigation cache change](https://developer.woocommerce.com/2026/05/26/woocommerce-10-8-0-release/#h-storefront-performance)

## Product details, galleries, and variation controls

### Brands in the Single Product template (9.8.0)

The default Single Product template for block themes displays `product_brand` terms in the product metadata.

### Quantity stepper for Add to Cart with Options (9.7.0)

In **Site Editor → Templates → Single Product**, select the **Add to Cart with Options** block and choose the stepper layout in its **Quantity Selector** settings.

### Add to Cart + Options beta (10.0.0)

In block themes, use **Add to Cart + Options** in the Single Product template or inside a Single Product block to customize the form's inner blocks per product type, including a **Pills** display for variations. The block adds items without a page reload and syncs quantities with the Mini-Cart and Product Collection blocks. [Beta rollout](https://github.com/woocommerce/woocommerce/pull/58602)

### Variation selection updates related blocks (10.3.0)

Selecting a variation in **Add to Cart + Options (Beta)** updates related product blocks. The **Product Gallery** can scroll to the variation image, and **Product Quantity** hides when the selected variation is sold individually. [Block release notes](https://developer.woocommerce.com/2025/10/22/woocommerce-10-3-cogs-comes-to-core-and-mcp-beta/#h-more-new-features-and-updates)

### Variable-product add-to-cart button (10.5.1)

WooCommerce initially disables the Add to cart button for variable products only when `wc-add-to-cart-variation` is enqueued. Themes and extensions that dequeue the script can manage variation selection and the button state themselves. [Variation script compatibility](https://github.com/woocommerce/woocommerce/pull/63171)

### Variable product options in 10.6.1 and 10.6.2 (10.6.0)

WooCommerce 10.6.1 fixes incorrectly disabled options in the Add to Cart with Options block for hyphenated attribute slugs. WooCommerce 10.6.2 extends the fix to attribute names with special characters and custom slugs that differ from normalized names. [10.6.1 attribute fix](https://github.com/woocommerce/woocommerce/pull/63647) · [10.6.2 follow-up](https://github.com/woocommerce/woocommerce/pull/63771)

### Product Details accordion layout (10.0.0)

New Product Details blocks use an Accordion layout, and 10.0.3 preserves existing tabbed blocks when editing the Single Product template. If saving the template in an earlier 10.0 release already converted a block, delete its nested **Accordion Group** and save the template to restore tabs on the storefront. [Editor workaround](https://developer.woocommerce.com/2025/07/14/woocommerce-10-0-investing-in-accessibility/#comment-86457) · [10.0.3 fix](https://github.com/woocommerce/woocommerce/pull/59698)

### Product Gallery layout controls (9.8.0)

The beta Product Gallery block moves layout configuration to layout blocks and removes the duplicate layout options from its inspector.

### Reinsert pre-10.0 Product Gallery beta blocks (10.0.0)

The Product Gallery beta now uses the Product Image block internally. Delete and reinsert galleries placed before 10.0 in the editor because the compatibility bridge was scheduled for removal in 10.2. [Product Gallery change](https://github.com/woocommerce/woocommerce/pull/58651)

### Product Gallery beta controls (9.9.0)

The beta Product Gallery has scrollable thumbnails. On mobile, thumbnails sit below the main image and navigation arrows are hidden. [Product Gallery release notes](https://developer.woocommerce.com/2025/06/09/woocommerce-9-9-its-fast-period/#h-first-looks)

### Product Gallery beta image aspect ratio (10.2.0)

In the Single Product template, replace **Product Image Gallery** with **Product Gallery (Beta)** to configure the main Product Image block’s aspect ratio. You can keep the image’s original proportions or crop it to the selected ratio. [Gallery aspect ratio change](https://github.com/woocommerce/woocommerce/pull/59790)

### Full-resolution gallery images in 10.2.2 (10.2.0)

WooCommerce 10.2.2 restores the intended full-resolution gallery images in the Product Gallery and Classic Template blocks. [10.2.2 release notes](https://developer.woocommerce.com/2025/09/29/woocommerce-10-2-2-dot-release/)

### Native variation image galleries (11.1.0)

Variation image galleries are enabled for every store, and the Additional Variation Images extension is being retired. The experimental toggle is gone, and database update `11.1.0-1` enables galleries even on stores that previously opted out. [Gallery rollout](https://github.com/woocommerce/woocommerce/pull/67884) · [Extension retirement](https://developer.woocommerce.com/2026/09/01/additional-variation-images/)

### Product gallery videos (beta) (11.1.0)

Enable **WooCommerce → Settings → Advanced → Features → Product gallery videos** to use locally uploaded videos in classic and block-based product galleries. The experiment is disabled by default. [Gallery video support](https://github.com/woocommerce/woocommerce/pull/65396)

### Mobile Product Gallery swipes (2026-11-woocommerce-release-notes)

The Product Gallery block now uses native scrolling with scroll snap on mobile. Images follow the swipe and scroll with momentum after a quick flick. [Release notes](https://developer.woocommerce.com/2026/11/11/woocommerce-11-3-0-release-notes/)

## Cart and Checkout blocks, fields, and layout

### Block checkout saves fields during entry (9.8.0)

The Checkout block saves additional field values, order notes, and the selected payment method to the order as shoppers fill out the form. The values persist when the shopper reloads checkout.

### Required checkout checkboxes (9.8.0)

The Additional Checkout Fields API supports required checkboxes and lets extensions customize the error shoppers see when a required checkbox is unchecked. [Required checkbox implementation](https://github.com/woocommerce/woocommerce/pull/53591)

### Experimental additional checkout field rules (9.8.0)

The Store API can evaluate experimental rules that hide additional checkout fields. Both the Store API and frontend forms can evaluate experimental validation rules for those fields. [Visibility rules](https://github.com/woocommerce/woocommerce/pull/55570) · [Validation rules](https://github.com/woocommerce/woocommerce/pull/55047)

### Conditionally required checkout fields (9.9.0)

The Additional Checkout Fields API accepts JSON Schema conditions in PHP to make a field required based on cart, order, or customer data. Checkout omits fields hidden by a rule from the submission. [Conditional checkout field schema](https://developer.woocommerce.com/docs/block-development/cart-and-checkout-blocks/additional-checkout-fields#conditional-visibility-and-validation-via-json-schema)

### Checkout address autocomplete (10.3.0)

Both the Checkout block and the checkout shortcode support address suggestions from providers supplied by extensions. The WooPayments rollout for eligible accounts under **WooCommerce → Settings → General** was temporarily paused, and 10.3.4 makes autocomplete scripts load only when the feature is explicitly enabled. [10.3 release notes](https://developer.woocommerce.com/2025/10/22/woocommerce-10-3-cogs-comes-to-core-and-mcp-beta/#h-address-autocomplete-for-checkout-blocks-and-shortcode) · [Provider integration](https://developer.woocommerce.com/docs/features/address-autocomplete) · [10.3.4 script loading](https://github.com/woocommerce/woocommerce/pull/61684)

### Checkout shipping loading indicators (10.0.0)

The Checkout block shows the shipping options loading state when the shipping country, state, postcode, or city changes. [Checkout loading change](https://github.com/woocommerce/woocommerce/pull/57374)

### Checkout block loading states (10.1.0)

The Checkout block renders the page structure immediately and uses skeletons while dynamic sections such as totals, shipping, and payment options load. Selecting a shipping method or applying a coupon can show a loading state in the affected parts of the order summary. [Checkout block release notes](https://developer.woocommerce.com/2025/08/12/woocommerce-10-1/#h-a-faster-checkout-just-getting-started)

### Cart block loading states (10.2.0)

The Cart block shows skeletons for items, totals, and express payment options while live data loads. Applying a discount or choosing shipping can put individual parts of the cart into a loading state. [Cart block change](https://github.com/woocommerce/woocommerce/pull/59667)

### Cart and Checkout container queries (10.0.0)

Style descendants of the Cart and Checkout blocks with CSS `@container` queries that respond to the enclosing container's width. Existing styles that use JavaScript-generated size classes such as `.is-large` are compatible with 10.0. [Developer advisory](https://developer.woocommerce.com/2025/07/03/cart-and-checkout-block-container-query-support-in-woocommerce-10-0/)

### Shipping moves out of Cart block totals (10.0.0)

The Cart block removes the shipping calculator, so shoppers enter their address to get rates or choose available Local Pickup at checkout. The cart can display a shipping rate the shopper has already selected. [Cart block change](https://github.com/woocommerce/woocommerce/pull/58066)

### Fractional quantities in the Store API and blocks (10.1.0)

The Store API and block-based Cart and Checkout accept fractional quantities again when an extension enables them. The Store API honors classic quantity input hooks such as `woocommerce_quantity_input_args`, so extensions can use one hook for both classic and block-based carts. [Fractional quantity support](https://github.com/woocommerce/woocommerce/pull/58693)

### HTML in cart item data (10.4.0)

Cart product item data fields now accept HTML tags, so extensions can include markup in item details. [Cart item data change](https://github.com/woocommerce/woocommerce/pull/61437)

### Cart item controls (10.6.0)

The Cart block uses a trash icon beside the quantity picker to remove an item and shows the sale badge next to the item price. [Remove button](https://github.com/woocommerce/woocommerce/pull/62965) · [Sale badge](https://github.com/woocommerce/woocommerce/pull/63012)

### Cart shortcode Undo in 10.4.3 (10.4.0)

WooCommerce 10.4.3 restores the **Undo** link for removed items in the cart shortcode after it stopped restoring items in 10.4.2. [Cart shortcode fix](https://github.com/woocommerce/woocommerce/pull/62529)

### Experimental Interactivity API Mini-Cart (10.1.0)

Enable the Interactivity API Mini-Cart under **WooCommerce → Settings → Advanced → Features** to try it with existing Mini-Cart blocks. Cart changes appear in the Mini-Cart immediately. [Experimental Mini-Cart release notes](https://developer.woocommerce.com/2025/08/12/woocommerce-10-1/#h-experimental-beta-features)

### Interactivity API Mini Cart by default (10.4.0)

Upgrading to WooCommerce 10.4 automatically switches existing Mini Cart blocks to the Interactivity API implementation in development and production. Test extensions that customize Mini Cart behavior against the new implementation. [Mini Cart release notes](https://developer.woocommerce.com/2025/12/10/woocommerce-10-4-the-interactivity-api-mini-cart-goes-live/#h-interactivity-api-mini-cart-is-now-the-default) · [Upgrade behavior](https://developer.woocommerce.com/2025/12/10/woocommerce-10-4-the-interactivity-api-mini-cart-goes-live/#comment-176661)

### Mini Cart request caching in 10.4.2 (10.4.0)

The Interactivity API cart uses `cache: 'no-store'` for cart fetches in WooCommerce 10.4.2, so the Mini Cart can show newly added items when browsers would otherwise reuse stale Store API responses. [Cart request caching](https://github.com/woocommerce/woocommerce/pull/62403)

### Cart nonce initialization (10.7.0)

The cart block data store fetches a fresh Store API nonce on initialization and waits for it before issuing POST requests. [Cart nonce handling](https://github.com/woocommerce/woocommerce/pull/62892)

### Customer Account dropdown navigation (10.8.0)

Enable dropdown navigation in the Customer Account block to display account links in a collapsible menu on desktop and mobile. [Customer Account block dropdown](https://github.com/woocommerce/woocommerce/pull/63301)

## Sessions and checkout links

### Session handler compatibility (10.0.0)

WooCommerce 10.0.1 fixes a session-handler fatal error that could occur on newer PHP versions when code called `wp_nonce_url()` with its default action. WooCommerce 10.0.2 restores the previous behavior of `WC_Session_Handler::init_session_cookie()` for extensions that override the core session handler, including WooPayments. [10.0.1 fix](https://github.com/woocommerce/woocommerce/pull/59479) · [10.0.2 fix](https://github.com/woocommerce/woocommerce/pull/59530)

### Logged-in sessions and persistent carts (10.1.0)

In 10.1.0, logged-in sessions are stored only in the session table, with a maximum retention of 30 days. WooCommerce 10.1.2 restores persistent cart storage in user metadata for logged-in shoppers. [Session advisory](https://developer.woocommerce.com/?p=8768810) · [10.1.2 release notes](https://developer.woocommerce.com/2025/08/27/woocommerce-10-1-2-dot-release/)

### Custom session handlers in 10.3.3 (10.3.0)

WooCommerce 10.3.3 restores cart compatibility with custom `WC_Session` implementations that lack `get_session_data()`. [Session handler compatibility](https://github.com/woocommerce/woocommerce/pull/61561)

### Clearing empty guest sessions (10.3.0)

Opt in to the experimental **Clear Customer Sessions When Empty** feature to remove the WooCommerce session cookie for logged-out shoppers when their session is empty. This lets page caches serve more guest requests. [Session advisory](https://developer.woocommerce.com/2025/10/06/experimental-clearing-empty-sessions-10-3/)

### Shareable checkout URLs (10.0.0)

Build a `/checkout-link/` URL with a comma-separated list of `ID:quantity` pairs in `products`, using variation IDs for specific variations. Opening the link adds those items to the cart, applies the optional `coupon` code, and redirects to checkout. [Checkout URL support](https://github.com/woocommerce/woocommerce/pull/58140)

```text
https://example.com/checkout-link/?products=123:2,456:1&coupon=SPRING10
```

## Store API requests, security, and pagination

### Cross-origin cart tokens (9.8.0)

Cross-origin browser clients can now read the `Cart-Token` response header.

### Store API batch requests (9.8.0)

All Store API endpoints support batching, and `GET` is now accepted as a subrequest method.

### Store API batch path validation (10.5.3-release)

WooCommerce 10.5.3 closes a nonce-check bypass in the Store API batch endpoint by validating the parsed URL path and restricting subrequests to `/wc/store` routes. Update to 10.5.3 for the fix on the 10.5 release line. [Release notes](https://developer.woocommerce.com/2026/03/02/woocommerce-10-5-3-dot-release/) · [Security advisory for WooCommerce 5.4+](https://developer.woocommerce.com/2026/03/02/store-api-vulnerability-patched-in-woocommerce-5-4/)

### Variation attribute slugs in the Store API (9.8.0)

Store API clients can use an attribute slug to identify a variation attribute in `cart/add-item` requests. [Attribute slug support](https://github.com/woocommerce/woocommerce/pull/55317)

### Product brands in the Store API (9.8.0)

The Store API now supports product brands. [Store API brand support](https://github.com/woocommerce/woocommerce/pull/55305)

### Rate-limit grouping filter (9.8.0)

Extensions can filter the key used to group rate-limited requests, overriding the default IP address or user ID. [Rate-limit grouping filter](https://github.com/woocommerce/woocommerce/pull/55209)

### Store API checkout rate limiting (10.4.0)

When Store API checkout rate limiting is enabled, only `POST` requests to the checkout endpoint count toward the limit. Payment method switches and checkout data updates use `PUT`. [Checkout rate limiting](https://github.com/woocommerce/woocommerce/pull/62076)

### Store API product and review pagination (10.6.0)

The Store API product and product review collection endpoints require `per_page` to be at least `1`. Replace `per_page=0` with a positive page size and fetch the remaining pages using `page`. [Pagination advisory](https://developer.woocommerce.com/2026/02/23/restricting-per_page-for-product-and-productreview-store-api-requests-in-woocommerce-10-6/)

### Store API guest order data exposure in 10.4.3 (10.4.0)

WooCommerce 8.1 through 10.4.2 can expose guest order details to authenticated users through the Store API. Upgrade to WooCommerce 10.4.3 or later for the fix. [Security advisory](https://developer.woocommerce.com/2025/12/22/store-api-vulnerability-patched-in-woocommerce-8-1/)

## Product and customer APIs, CSV import and export

### Product variation REST API filters (9.7.0)

The variation list endpoint accepts `include_status` and `exclude_status` to filter by status, plus the boolean filters `virtual` and `downloadable`.

```http
GET /wp-json/wc/v3/products/123/variations?include_status%5B%5D=publish&virtual=true&downloadable=true
```

### REST API variation listing (10.3.0)

List variations through the new REST API route without supplying a parent product ID in the path. [Variations endpoint](https://github.com/woocommerce/woocommerce/pull/60727)

```http
GET /wp-json/wc/v3/variations
```

### Private and draft product names in API responses (10.3.0)

Allow for product names to be omitted from API responses for private or draft products. [Product visibility change](https://github.com/woocommerce/woocommerce/pull/60892)

### REST API product catalog (10.4.0)

The `/products/catalog` endpoint is available in REST API v3 when its feature flag is enabled. [Product catalog endpoint](https://github.com/woocommerce/woocommerce/pull/61332)

### Product field visibility in the v4 REST API (10.8.0)

The v4 Products REST API omits download details, cost of goods sold, and purchase notes for callers without product management capabilities. [Product field visibility](https://github.com/woocommerce/woocommerce/pull/63895)

### Product publication webhook (10.8.0)

Use the `product.published` webhook topic to receive an event when a product is published. [Product publication topic](https://github.com/woocommerce/woocommerce/pull/63555)

### Selective product CSV exports (9.9.0)

The product list can export selected products with their variations. Set the `include` query argument through `woocommerce_product_export_product_query_args` to limit the export to specific product IDs from PHP. [Selective export release notes](https://developer.woocommerce.com/2025/06/09/woocommerce-9-9-its-fast-period/#h-selective-product-exports)

```php
add_filter( 'woocommerce_product_export_product_query_args', function ( $args ) {
    $args['include'] = array( 10, 20, 30 );
    return $args;
} );
```

### HTML in product CSV imports (10.0.0)

The built-in product CSV importer accepts files with HTML in product descriptions and preserves formatting such as tables and bold text with MIME checks enabled. [CSV importer change](https://github.com/woocommerce/woocommerce/pull/58016)

### Hierarchical brand imports in 10.3.5 (10.3.0)

Use `Parent Brand > Child Brand` in the product CSV’s brand field to import a child brand under its parent. [CSV brand hierarchy](https://github.com/woocommerce/woocommerce/pull/61873)

### Multisite customer data access (9.7.0)

On newly created WooCommerce sites in a multisite network, cross-site customer data access through affected REST endpoints and the order editor’s customer search requires the `manage_network_users` capability.

### Customers v4 REST API (10.4.0)

The v4 Customers endpoint supports sorting by `name`, `email`, `registered_date`, `orders_count`, and `total_spend`. [Customers v4 endpoint](https://github.com/woocommerce/woocommerce/pull/61336) · [Customer sorting](https://github.com/woocommerce/woocommerce/pull/61507)

### Customer credentials in API requests (10.7.0)

Customer `username` and `password` are always optional when creating customers through the API. WooCommerce generates either value when it's omitted or empty. [Customer API change](https://github.com/woocommerce/woocommerce/pull/63536)

### Experimental REST API caching coverage (10.6.0)

When experimental REST API caching is enabled, it also applies to the taxes, currencies, countries, and continents endpoints. [10.6 API updates](https://developer.woocommerce.com/2026/03/10/woocommerce-10-6-enhanced-blocks-and-a-faster-dashboard/#h-api-updates)

### Tooltip sanitization in 10.0.3 (10.0.0)

WooCommerce 10.0.3 sanitizes content passed to jQuery tooltips on both admin and storefront pages. [Security update](https://github.com/woocommerce/woocommerce/pull/59830)

## MCP, code, and GraphQL integrations

### MCP beta (10.3.0)

MCP clients can discover store operations as tools, subject to authentication and store permissions. WooCommerce 10.3.6 adds compatibility with the WordPress 6.9 Abilities API hooks and ships MCP Adapter 0.3.0. [MCP integration](https://developer.woocommerce.com/docs/features/mcp/) · [WordPress 6.9 compatibility](https://github.com/woocommerce/woocommerce/pull/62105) · [Adapter update](https://github.com/woocommerce/woocommerce/pull/62090)

### MCP product, order, and extension abilities (10.9.0)

WooCommerce 10.9 rebuilds the canonical abilities for querying, creating, and updating products, querying orders, updating order status, and adding order notes. Extensions can expose their own read-only abilities for data such as subscriptions, payment account details, shipping rules, product add-ons, gift cards, automation workflows, and marketing status. [Product and order abilities](https://developer.woocommerce.com/2026/05/12/mcp-abilities-api-10-9/) · [Extension abilities](https://developer.woocommerce.com/2026/06/01/expanding-abilities-across-woocommerce-extensions/)

### MCP connection migration (2026-11-woocommerce-release-notes)

WooCommerce 11.3 changes how MCP clients connect to a store. Follow the migration guide when updating an existing connection. [MCP migration guide](https://developer.woocommerce.com/2026/10/21/woocommerce-11-3-mcp/)

### Code and GraphQL APIs (10.8.0)

WooCommerce adds a code and GraphQL API with an externally usable GraphQL engine. The GraphQL settings under **WooCommerce → Settings → Advanced** include a toggle for its GET endpoint. [Code and GraphQL API](https://github.com/woocommerce/woocommerce/pull/63772) · [GraphQL settings](https://github.com/woocommerce/woocommerce/pull/64293) · [External engine access](https://github.com/woocommerce/woocommerce/pull/64390)

### Agentic Commerce checkout sessions (10.4.0)

The experimental Agentic Commerce integration adds a checkout sessions route, a `complete` endpoint, and support for protocol webhooks. [Checkout sessions](https://github.com/woocommerce/woocommerce/pull/61216) · [Checkout completion](https://github.com/woocommerce/woocommerce/pull/61271) · [Webhooks](https://github.com/woocommerce/woocommerce/pull/61325)

## Email templates, previews, and editor workflows

### Email Improvements beta (9.7.0)

Enable **Email Improvements** under **WooCommerce → Settings → Advanced → Features** to try modernized email styling and richer previews. Account previews include usernames, and order previews include payment and shipping methods, discounts, variations, and customer notes where applicable.

### Email Improvements defaults (9.8.0)

New installations enable the modernized email templates by default. The Emails settings page shows the preview even when Email Improvements is disabled. Extensions with custom email templates can use the [email preview integration guide](https://developer.woocommerce.com/docs/email-preview-integration/) to support both changes.

### Modernized email templates on existing stores (9.9.0)

The initial 9.9 rollout targeted existing stores with uncustomized emails for automatic opt-in and offered a one-click revert. In 9.9.4, automatic opt-in was paused, so remaining stores receive a manual opt-in prompt and stores already opted in keep the new templates. [Initial rollout](https://developer.woocommerce.com/2025/06/09/woocommerce-9-9-its-fast-period/#h-more-new-features-and-updates) · [9.9.4 rollout update](https://github.com/woocommerce/woocommerce/pull/58828)

### Email preview links in 10.1.2 (10.1.0)

Links in email previews under **WooCommerce → Settings → Emails** open in new tabs, including links added through the **Additional content** field. [Email preview change](https://github.com/woocommerce/woocommerce/pull/60524)

### Email table markup (10.4.0)

WooCommerce email templates use `<th scope="row">` for data table row headers and `role="presentation"` on layout tables so screen readers can distinguish the two. [Email accessibility changes](https://developer.woocommerce.com/2025/12/10/woocommerce-10-4-the-interactivity-api-mini-cart-goes-live/#h-accessibility-improvements)

### MailPoet forms in block themes in 10.4.2 (10.4.0)

WooCommerce 10.4.2 confines the stateless `Post_Content` renderer behavior to email contexts, restoring MailPoet form rendering on affected block themes. [Renderer compatibility fix](https://github.com/woocommerce/woocommerce/pull/62420)

### Experimental block email rendering (10.7.0)

With the block-based email editor enabled, email blocks support `alignfull`. WordPress embeds render as rich cards with a featured image, title, excerpt, and site icon, up to five cards per email. [Full-width blocks](https://github.com/woocommerce/woocommerce/pull/63752) · [Rich embeds](https://github.com/woocommerce/woocommerce/pull/63542)

### Experimental email editor workflow filters (10.7.0)

Use `woocommerce_email_block_template_html` to customize the template HTML restored by a reset. Use `woocommerce_email_editor_send_button_disabled` to keep Send disabled while an autosave is pending. [Template reset filter](https://github.com/woocommerce/woocommerce/pull/63558) · [Send button filter](https://github.com/woocommerce/woocommerce/pull/63722)

### Generated coupons in block emails (10.8.0)

In the email editor's Coupon Code block, select auto-generation and set the discount type, amount, and expiry. WooCommerce generates a unique code for each recipient when the email is sent. [Coupon code auto-generation](https://github.com/woocommerce/woocommerce/pull/64342)

### Block email template sync and reset (10.8.0)

Use the editor's reset action or the server-side reset endpoint to restore an email post to the current plugin template and stamp its sync metadata. The database upgrade backfills sync metadata on existing block email posts so WooCommerce can detect divergence from the source template. [Template reset](https://github.com/woocommerce/woocommerce/pull/64355) · [Sync metadata backfill](https://github.com/woocommerce/woocommerce/pull/64364)

```http
POST /wp-json/woocommerce-email-editor/v1/emails/123/reset
```

### Customer review request email (10.8.0)

Enable **Customer Review Request** in the store's feature settings to try this opt-in email, then configure the send delay under **WooCommerce → Settings → Emails**. Action Scheduler queues it after order completion and cancels it if the order is cancelled, refunded, or trashed. The database update creates a tokenized **Review Order** page where customers submit verified-buyer reviews for purchased items, excluding fully refunded items. [Review request email](https://github.com/woocommerce/woocommerce/pull/64701) · [Review Order page migration](https://github.com/woocommerce/woocommerce/pull/64628)

### Transactional email logging (10.9.0)

Open **WooCommerce → Status → Logs** to review transactional email send attempts, whether they succeeded, and any available local failure details. [Email logging](https://developer.woocommerce.com/2026/06/03/transactional-email-logging/)

### Experimental Abandoned Cart emails (11.0.0)

WooCommerce 11.0 adds experimental Abandoned Cart emails for following up with shoppers who leave items in their carts. [Release notes](https://developer.woocommerce.com/2026/08/04/woocommerce-11-0/)

## Analytics reports, exports, and imports

### Analytics report export hooks (9.8.0)

Use `woocommerce_export_report_controller_map` to register custom report controllers and `woocommerce_export_report_data_endpoint` to add or replace the endpoints that supply export data. [Report export filters](https://github.com/woocommerce/woocommerce/pull/55812)

### Analytics CSV export filters and query parameters (10.7.0)

Background export jobs receive the currency and custom filters from the report's URL query. Export column and row filters let extensions customize individual report types, such as revenue stats. [Analytics export changes](https://github.com/woocommerce/woocommerce/pull/63618)

```php
add_filter( 'woocommerce_report_revenue_stats_export_columns', function ( $columns ) {
    $columns['my_custom_column'] = __( 'My Column', 'my-plugin' );
    return $columns;
} );

add_filter( 'woocommerce_report_revenue_stats_prepare_export_item', function ( $item, $row ) {
    $item['my_custom_column'] = $row['my_data'] ?? '';
    return $item;
}, 10, 2 );
```

### Analytics CSV exports with page sizes over 50 (10.2.0)

Analytics CSV exports for variations, customers, taxes, and coupons avoid duplicating rows when the page size exceeds 50. [Analytics release notes](https://developer.woocommerce.com/2025/09/17/woocommerce-10-2-a-faster-cart-and-more-ways-to-showcase-products/#h-more-new-features-and-updates)

### Analytics refunds and database backfill (10.2.0)

Full refunds are reflected in the Revenue, Product, and Order reports, including returns, net sales, tax, and shipping totals. The database migration `wc_update_1020_add_old_refunded_order_items_to_product_lookup_table` backfills old refunded line items, and 10.2.1 prevents the update routine from failing when a related order no longer exists. [Refund backfill](https://github.com/woocommerce/woocommerce/pull/58744) · [10.2.1 migration fix](https://github.com/woocommerce/woocommerce/pull/61022)

### On-demand Analytics REST API loading (10.4.0)

The `wc-admin` and `wc-analytics` REST API namespaces now load on demand. Extensions that rely on these controllers being available on every REST request should test against the new loading behavior. [Analytics REST API advisory](https://developer.woocommerce.com/2025/12/10/developer-advisory-lazy-loading-of-woocommerce-analytics-rest-api/)

### Analytics import preference migration (10.8.0)

The `wc_update_1080_migrate_analytics_import_option` database update restores the scheduled Analytics import preference lost when the option was renamed in WooCommerce 10.5.0. [Analytics preference migration](https://github.com/woocommerce/woocommerce/pull/63808)

### Retrying historical Analytics imports (11.0.0)

Analytics now surfaces failed historical data imports and lets merchants retry them. [Release notes](https://developer.woocommerce.com/2026/08/04/woocommerce-11-0/)
