# Features and Release Policy

## Editor migrations, feature flags, and block registration

### Product editor component removal, deprecation, and retirement

**Experimental product editor components removed (9.7.0).**

Remove dependencies on `__experimentalWooProductFieldItem`, `__experimentalWooProductSectionItem`, `__experimentalWooProductTabItem`, `__experimentalProductSectionLayout`, and `__experimentalProductFieldSection` from `@woocommerce/components`.

**Experimental product editor deprecated (10.1.0).**

The block-based product editor is deprecated and its feature toggle is hidden for most users. Stores that already enabled the editor can still use it in 10.1. [Deprecation notice](https://developer.woocommerce.com/2025/08/12/woocommerce-10-1/#h-other-important-information)

**Block-based Product Editor on WordPress 6.9 in 10.4.2 (10.4.0).**

WooCommerce 10.4.2 restores the **Full editor** action in the **Description** section of the block-based Product Editor on WordPress 6.9. [Product Editor compatibility fix](https://github.com/woocommerce/woocommerce/pull/62428)

**Product Editor Beta retirement (11.0.0).**

WooCommerce 11.0 completes the deprecation of the Product Editor Beta. Move integrations that depend on the beta editor to the classic product editor. [Product Editor Beta retirement](https://developer.woocommerce.com/2026/06/02/product-editor-beta-retiring/)

### Retired WooCommerce Admin feature flags (11.1.0)

Some stable WooCommerce Admin features now load directly. For the affected flags, `Features::is_enabled()` and `window.wcAdminFeatures` return compatibility values and emit deprecation warnings, so remove extension gates that rely on those flags. [Feature flag retirement advisory](https://developer.woocommerce.com/2026/08/31/retiring-stable-feature-flags/)

### Experimental Settings UI (11.0.0)

The new Settings UI is available as an experimental feature in WooCommerce 11.0. [Settings UI announcement](https://developer.woocommerce.com/2026/07/08/settings-ui/)

### Conditional block registration (11.1.0)

WooCommerce skips block type and pattern registration on requests that cannot render or edit blocks, including Store API and REST requests, and handles product and variation descriptions on demand. Extensions that render blocks on these requests can opt back in with `woocommerce_should_register_blocks`. [Block registration advisory](https://developer.woocommerce.com/2026/08/31/block-registration-skips-11-1/)

```php
add_filter( 'woocommerce_should_register_blocks', '__return_true' );
```

### Shared block editor assets (11.1.0)

An experimental feature replaces per-block editor scripts and styles with shared JavaScript and CSS bundles. It is disabled by default in 11.1 and applies only to block editor assets. [Editor bundles](https://github.com/woocommerce/woocommerce/pull/66200)

### Block theme detection (9.9.0)

WooCommerce 9.9 deprecates `wc_current_theme_is_fse_theme()`. Use WordPress core’s `wp_is_block_theme()`. [Developer advisory](https://developer.woocommerce.com/2025/05/12/developer-advisory-deprecation-of-wc_current_theme_is_fse_theme/)

### Block styles in classic themes in 9.9.5 (9.9.0)

Styles declared in metadata for dynamically rendered interactive blocks load only when the corresponding block appears on the page, including in classic themes. [Block style loading change](https://github.com/woocommerce/woocommerce/pull/58993)

### Breadcrumb filter accepts a null context (10.6.0)

With the WordPress Core Breadcrumbs block, the second argument passed to `woocommerce_get_breadcrumb` can be `null`. Check it before calling methods on the breadcrumb object in an existing callback. [Breadcrumbs advisory](https://developer.woocommerce.com/2026/02/23/second-parameter-of-woocommerce_get_breadcrumb-may-be-null-for-core-breadcrumbs-block-in-woocommerce-10-6/)

## Store templates and product forms

### Coming Soon templates (9.8.0)

Coming Soon mode offers five designs that merchants can customize in the WordPress block editor. [Coming Soon page settings](https://woocommerce.com/document/configuring-woocommerce-settings/coming-soon-mode/#customizing-the-coming-soon-page)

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

### Block template registration (10.2.0)

WooCommerce adopts the Template Registration API introduced in WordPress 6.7 for its block templates. To customize templates such as Single Product or the category, tag, or brand product listings, open **Site Editor → All Templates → Add Template**. [Block template release notes](https://developer.woocommerce.com/2025/09/17/woocommerce-10-2-a-faster-cart-and-more-ways-to-showcase-products/#h-simplified-block-templates)

## Product collections, filters, and catalog styling

### Default sorting for Product Collection (9.8.0)

The Product Collection block exposes **Order by** when its query type is **Default**, including in catalog and category templates. Changing this order affects every Product Collection block that uses the default query.

### Product Filters block (9.9.0)

Place the new Product Filters block inside a Product Collection to filter that collection without reloading the page. The filters appear in a modal on mobile. [Product Filters release notes](https://developer.woocommerce.com/2025/06/09/woocommerce-9-9-its-fast-period/#h-new-block-product-filters)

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

### Product collections by category or tag (10.1.0)

Choose **Products by Category** or **Products by Tag** in the Product Collection block and use its inline taxonomy controls to build a grid for the selected category or tag. [Collection variations](https://github.com/woocommerce/woocommerce/pull/58440)

### Product Collection carousel (10.2.0)

Choose the Carousel layout in the Product Collection block for a manually scrollable display. The block lets you style and reposition the navigation arrows. [Carousel release notes](https://developer.woocommerce.com/2025/09/17/woocommerce-10-2-a-faster-cart-and-more-ways-to-showcase-products/#h-product-collection-carousel) · [Carousel scrolling behavior](https://developer.woocommerce.com/2025/09/17/woocommerce-10-2-a-faster-cart-and-more-ways-to-showcase-products/#comment-100343)

### Cart Cross-Sells moves to Product Collection (10.2.0)

New stores and newly inserted Cart blocks use the Product Collection block’s Cross-Sells collection by default. The soft-deprecated Cart Cross-Sells block is hidden from the inserter, and existing instances can switch to the new collection through the block’s **Transform** control. [Cross-Sells developer advisory](https://developer.woocommerce.com/2025/08/28/developer-advisory-product-collection-blocks-cross-sells-replaces-the-cart-cross-sells/)

### Category, Brand, and Tag filters (10.2.0)

Use the Category, Brand, and Tag Taxonomy Filter blocks with Product Collection to let shoppers combine filters across these taxonomies. [Taxonomy Filter release notes](https://developer.woocommerce.com/2025/09/17/woocommerce-10-2-a-faster-cart-and-more-ways-to-showcase-products/#h-new-taxonomy-filter-block)

### Product Collection carousel controls (10.4.0)

The Product Collection carousel displays its next and previous buttons on mobile and at zoomed layouts. The buttons now have labels that identify their direction. [Carousel accessibility changes](https://developer.woocommerce.com/2025/12/10/woocommerce-10-4-the-interactivity-api-mini-cart-goes-live/#h-accessibility-improvements)

### Product Collection pickers (10.6.0)

Choose **Products by Brand** in the Product Collection block to build a collection for a selected brand. When adding a Handpicked Products, Products by Brand, Products by Category, or Products by Tag collection, the editor opens the corresponding product or taxonomy picker first. [Handpicked products](https://github.com/woocommerce/woocommerce/pull/62989) · [Brand picker](https://github.com/woocommerce/woocommerce/pull/63023) · [Category and tag pickers](https://github.com/woocommerce/woocommerce/pull/62993)

### Menu order in Product Filters (10.6.0)

Choose the `menu_order` sort option in the taxonomy filter block to display categories or brands in the custom order set by dragging and dropping terms in the admin. [Taxonomy filter ordering](https://github.com/woocommerce/woocommerce/pull/62940)

### Featured Product and Featured Category inner blocks (10.4.0)

Customize the contents and layout of Featured Product and Featured Category using inner blocks in place of the old visibility toggles. Featured Category adds **Category Title** and **Category Description** inner blocks. [Featured block changes](https://github.com/woocommerce/woocommerce/pull/60779)

### Sale badge text in blocks (10.0.0)

Use the frontend filter `woocommerce_sale_badge_text` to change the block-based sale badge label. The filter passes the product object as its second argument. [Sale badge filter](https://github.com/woocommerce/woocommerce/pull/57914)

```php
add_filter( 'woocommerce_sale_badge_text', function ( $text, $product ) {
    return $product->is_type( 'variable' ) ? 'Options on sale' : $text;
}, 10, 2 );
```

### On-Sale Badge display options (2026-11-woocommerce-release-notes)

In the block editor, set the On-Sale Badge to show the discount amount, discount percentage, or custom text. Use its built-in styling controls in product collections and galleries. [Release notes](https://developer.woocommerce.com/2026/11/11/woocommerce-11-3-0-release-notes/)

### Catalog block styling (2026-11-woocommerce-release-notes)

The Product, Featured Product, Featured Category, and Product Categories List blocks have expanded color, spacing, and border controls in the block editor. The available controls vary by block. [Release notes](https://developer.woocommerce.com/2026/11/11/woocommerce-11-3-0-release-notes/)

### Featured Category in Terms Query (2026-11-woocommerce-release-notes)

Place a Featured Category block inside Terms Query to display a collection of product categories using the same design for each category. [Release notes](https://developer.woocommerce.com/2026/11/11/woocommerce-11-3-0-release-notes/)

## Product galleries and images

### Product Gallery layout controls (9.8.0)

The beta Product Gallery block moves layout configuration to layout blocks and removes the duplicate layout options from its inspector.

### Product Gallery beta controls (9.9.0)

The beta Product Gallery has scrollable thumbnails. On mobile, thumbnails sit below the main image and navigation arrows are hidden. [Product Gallery release notes](https://developer.woocommerce.com/2025/06/09/woocommerce-9-9-its-fast-period/#h-first-looks)

### Reinsert pre-10.0 Product Gallery beta blocks (10.0.0)

The Product Gallery beta now uses the Product Image block internally. Delete and reinsert galleries placed before 10.0 in the editor because the compatibility bridge was scheduled for removal in 10.2. [Product Gallery change](https://github.com/woocommerce/woocommerce/pull/58651)

### Product Gallery beta image aspect ratio (10.2.0)

In the Single Product template, replace **Product Image Gallery** with **Product Gallery (Beta)** to configure the main Product Image block’s aspect ratio. You can keep the image’s original proportions or crop it to the selected ratio. [Gallery aspect ratio change](https://github.com/woocommerce/woocommerce/pull/59790)

### Full-resolution gallery images in 10.2.2 (10.2.0)

WooCommerce 10.2.2 restores the intended full-resolution gallery images in the Product Gallery and Classic Template blocks. [10.2.2 release notes](https://developer.woocommerce.com/2025/09/29/woocommerce-10-2-2-dot-release/)

### Product Image block lazy loading (10.6.0)

The Product Image block lazy-loads images by default. Use `woocommerce_product_image_loading_attr` to override its loading attribute. [Lazy-loading advisory](https://developer.woocommerce.com/2026/02/20/product-images-are-now-lazy-loaded-by-default-in-woocommerce-10-6/)

### Native variation image galleries (11.1.0)

Variation image galleries are enabled for every store, and the Additional Variation Images extension is being retired. The experimental toggle is gone, and database update `11.1.0-1` enables galleries even on stores that previously opted out. [Gallery rollout](https://github.com/woocommerce/woocommerce/pull/67884) · [Extension retirement](https://developer.woocommerce.com/2026/09/01/additional-variation-images/)

### Product gallery videos (beta) (11.1.0)

Enable **WooCommerce → Settings → Advanced → Features → Product gallery videos** to use locally uploaded videos in classic and block-based product galleries. The experiment is disabled by default. [Gallery video support](https://github.com/woocommerce/woocommerce/pull/65396)

### Mobile Product Gallery swipes (2026-11-woocommerce-release-notes)

The Product Gallery block now uses native scrolling with scroll snap on mobile. Images follow the swipe and scroll with momentum after a quick flick. [Release notes](https://developer.woocommerce.com/2026/11/11/woocommerce-11-3-0-release-notes/)

## Mini Cart implementation and request caching

### Interactivity API Mini Cart rollout and caching

**Experimental Interactivity API Mini-Cart (10.1.0).**

Enable the Interactivity API Mini-Cart under **WooCommerce → Settings → Advanced → Features** to try it with existing Mini-Cart blocks. Cart changes appear in the Mini-Cart immediately. [Experimental Mini-Cart release notes](https://developer.woocommerce.com/2025/08/12/woocommerce-10-1/#h-experimental-beta-features)

**Interactivity API Mini Cart by default (10.4.0).**

Upgrading to WooCommerce 10.4 automatically switches existing Mini Cart blocks to the Interactivity API implementation in development and production. Test extensions that customize Mini Cart behavior against the new implementation. [Mini Cart release notes](https://developer.woocommerce.com/2025/12/10/woocommerce-10-4-the-interactivity-api-mini-cart-goes-live/#h-interactivity-api-mini-cart-is-now-the-default) · [Upgrade behavior](https://developer.woocommerce.com/2025/12/10/woocommerce-10-4-the-interactivity-api-mini-cart-goes-live/#comment-176661)

**Mini Cart request caching in 10.4.2 (10.4.0).**

The Interactivity API cart uses `cache: 'no-store'` for cart fetches in WooCommerce 10.4.2, so the Mini Cart can show newly added items when browsers would otherwise reuse stale Store API responses. [Cart request caching](https://github.com/woocommerce/woocommerce/pull/62403)

## Email templates, previews, and editor workflows

### Email Improvements rollout and defaults

**Email Improvements beta (9.7.0).**

Enable **Email Improvements** under **WooCommerce → Settings → Advanced → Features** to try modernized email styling and richer previews. Account previews include usernames, and order previews include payment and shipping methods, discounts, variations, and customer notes where applicable.

**Email Improvements defaults (9.8.0).**

New installations enable the modernized email templates by default. The Emails settings page shows the preview even when Email Improvements is disabled. Extensions with custom email templates can use the [email preview integration guide](https://developer.woocommerce.com/docs/email-preview-integration/) to support both changes.

**Modernized email templates on existing stores (9.9.0).**

The initial 9.9 rollout targeted existing stores with uncustomized emails for automatic opt-in and offered a one-click revert. In 9.9.4, automatic opt-in was paused, so remaining stores receive a manual opt-in prompt and stores already opted in keep the new templates. [Initial rollout](https://developer.woocommerce.com/2025/06/09/woocommerce-9-9-its-fast-period/#h-more-new-features-and-updates) · [9.9.4 rollout update](https://github.com/woocommerce/woocommerce/pull/58828)

### Email preview links in 10.1.2 (10.1.0)

Links in email previews under **WooCommerce → Settings → Emails** open in new tabs, including links added through the **Additional content** field. [Email preview change](https://github.com/woocommerce/woocommerce/pull/60524)

### Email table markup (10.4.0)

WooCommerce email templates use `<th scope="row">` for data table row headers and `role="presentation"` on layout tables so screen readers can distinguish the two. [Email accessibility changes](https://developer.woocommerce.com/2025/12/10/woocommerce-10-4-the-interactivity-api-mini-cart-goes-live/#h-accessibility-improvements)

### Experimental block email rendering (10.7.0)

With the block-based email editor enabled, email blocks support `alignfull`. WordPress embeds render as rich cards with a featured image, title, excerpt, and site icon, up to five cards per email. [Full-width blocks](https://github.com/woocommerce/woocommerce/pull/63752) · [Rich embeds](https://github.com/woocommerce/woocommerce/pull/63542)

### Experimental email editor workflow filters (10.7.0)

Use `woocommerce_email_block_template_html` to customize the template HTML restored by a reset. Use `woocommerce_email_editor_send_button_disabled` to keep Send disabled while an autosave is pending. [Template reset filter](https://github.com/woocommerce/woocommerce/pull/63558) · [Send button filter](https://github.com/woocommerce/woocommerce/pull/63722)

### Customer review request email (10.8.0)

Enable **Customer Review Request** in the store's feature settings to try this opt-in email, then configure the send delay under **WooCommerce → Settings → Emails**. Action Scheduler queues it after order completion and cancels it if the order is cancelled, refunded, or trashed. The database update creates a tokenized **Review Order** page where customers submit verified-buyer reviews for purchased items, excluding fully refunded items. [Review request email](https://github.com/woocommerce/woocommerce/pull/64701) · [Review Order page migration](https://github.com/woocommerce/woocommerce/pull/64628)

### Generated coupons in block emails (10.8.0)

In the email editor's Coupon Code block, select auto-generation and set the discount type, amount, and expiry. WooCommerce generates a unique code for each recipient when the email is sent. [Coupon code auto-generation](https://github.com/woocommerce/woocommerce/pull/64342)

### Block email template sync and reset (10.8.0)

Use the editor's reset action or the server-side reset endpoint to restore an email post to the current plugin template and stamp its sync metadata. The database upgrade backfills sync metadata on existing block email posts so WooCommerce can detect divergence from the source template. [Template reset](https://github.com/woocommerce/woocommerce/pull/64355) · [Sync metadata backfill](https://github.com/woocommerce/woocommerce/pull/64364)

```http
POST /wp-json/woocommerce-email-editor/v1/emails/123/reset
```

### Transactional email logging (10.9.0)

Open **WooCommerce → Status → Logs** to review transactional email send attempts, whether they succeeded, and any available local failure details. [Email logging](https://developer.woocommerce.com/2026/06/03/transactional-email-logging/)

### Experimental Abandoned Cart emails (11.0.0)

WooCommerce 11.0 adds experimental Abandoned Cart emails for following up with shoppers who leave items in their carts. [Release notes](https://developer.woocommerce.com/2026/08/04/woocommerce-11-0/)

## MCP, GraphQL, and Agentic Commerce integrations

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

## Release availability, security, and update recovery

### First stable 9.9 release (9.9.0)

WooCommerce 9.9.3 was the first stable release in the 9.9 series. [Dot release notes](https://developer.woocommerce.com/2025/06/09/woocommerce-9-9-1-9-9-3-dot-release/)

### First stable 10.0 release (10.0.0)

WooCommerce 10.0.2 became the first stable release in the 10.0 series on July 14, 2025. [Dot release notes](https://developer.woocommerce.com/2025/07/14/woocommerce-10-0-1-10-0-2-dot-release/)

### First stable 10.2 release (10.2.0)

WooCommerce 10.2.1 was the first stable release in the 10.2 series, on September 22, 2025. [10.2.1 release notes](https://developer.woocommerce.com/2025/09/22/woocommerce-10-2-1-dot-release/)

### Stable core release and security coverage (developer-releases)

The release index marks WooCommerce 11.1.0, listed for September 3, 2026, as stable. Use the latest core release for security updates, since the index considers only the latest version fully secure. [Release index](https://developer.woocommerce.com/releases/) · [11.1.0 ZIP](https://downloads.wordpress.org/plugin/woocommerce.11.1.0.zip)

### Store API guest order data exposure in 10.4.3 (10.4.0)

WooCommerce 8.1 through 10.4.2 can expose guest order details to authenticated users through the Store API. Upgrade to WooCommerce 10.4.3 or later for the fix. [Security advisory](https://developer.woocommerce.com/2025/12/22/store-api-vulnerability-patched-in-woocommerce-8-1/)

### Dashboard update availability (10.9.0)

The WordPress.org Plugin Directory's 24-hour release cooldown can delay the dashboard update for 10.9.0. The release is available through WordPress.org for manual updates during that window. [Release clarification](https://developer.woocommerce.com/2026/06/23/woocommerce-10-9/#comment-187927) · [Plugin Directory policy](https://wordpress.org/news/2026/06/pts/)

### Temporary errors during updates (10.9.0)

WordPress can display a fatal-error notice or send a recovery email while updating WooCommerce to 10.9.0. After the update finishes, reload the admin page and, if the error persists, clear the site or server cache or ask your host to restart PHP or flush OPcache. [Release notes](https://developer.woocommerce.com/2026/06/23/woocommerce-10-9/) · [Update reports](https://github.com/woocommerce/woocommerce/issues/66031)
