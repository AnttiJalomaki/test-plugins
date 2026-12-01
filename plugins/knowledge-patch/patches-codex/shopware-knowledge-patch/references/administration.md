# Administration

## Builds, components and composition APIs

### Administration component overrides

(Source: `2026-11-shopware-shopware-release-notes-1`.)

Overrides retain their methods and props across component builds.

### Administration deprecation guards

(Source: `2026-11-shopware-shopware-release-notes-2`.)

`Shopware.Feature.triggerDeprecationOrThrow(majorFlag, message)` warns in development and throws when the given major flag is active. Component and prop `deprecated` options now also throw in the corresponding major mode.

### Administration mixin replacements

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Use `Shopware.Composables` or import from `shopware:composables` and call the composables in `setup()`. The imports require `shopware/administration >=6.7.16.0` and are experimental until 6.9. The SFC codemod emits these imports. Migrate the `cms-element` mixin manually to `useCmsElement` because its deprecated replacement is unavailable to extensions.

```ts
import { useListing } from 'shopware:composables';

const { page, limit, total } = useListing({ getList });
```

### Administration plugin builds

(Source: `upgrade-guide-6.7`.)

Migrate Administration build customizations from `webpack.config.js` to `vite.config.js` and publish a separate Administration plugin build for 6.7.

### Administration SFC migration codemod

(Source: `2026-09-shopware-shopware-release-notes-1`.)

`codemod:sfc-migration` emits native-setup SFCs with `swDefinePublic()` in place of `createExtendableSetup()`. Preview is read-only, `--write` creates validated drafts, and `--replace-originals` explicitly replaces eligible entry points while preserving Twig templates. Partial drafts contain `TODO(sfc-migration)` comments, and the codemod reports skipped mixin and `Component.extend()` components.

### Administration stores

(Source: `upgrade-guide-6.7`.)

For built-in stores, use `Shopware.Store.get()` in place of `Shopware.State`. Register new Pinia stores with `Shopware.Store.register({ id, state, getters, actions })`.
Plugins retaining custom Vuex stores should use the renamed helpers `mapVuexState`, `mapVuexMutations`, `mapVuexGetters` and `mapVuexActions`.

### Administration virtual imports

(Source: `2026-11-shopware-shopware-release-notes-2`.)

The experimental `shopware:*` modules stabilize in 6.8. Utilities and data use named exports at their roots. Mixins and registered stores use subpaths, with store imports exposing composables. For registrations made at runtime by an extension, use `Shopware.Store.get()` or `Shopware.Mixin.getByName()`.

```ts
import { Criteria } from 'shopware:data';
import swFormFieldMixin from 'shopware:mixins/sw-form-field';
import useSwOrderDetailStore from 'shopware:stores/swOrderDetail';
```

### Asynchronous Administration components

(Source: `upgrade-guide-6.7`.)

Most Administration components now load asynchronously. Wait for `@vue:mounted` or check the template ref before using it.

### Meteor Administration components

(Source: `upgrade-guide-6.7`.)

Use plain `v-model` or `:model-value` with `@update:model-value` on migrated fields. For example, `<mt-select v-model="selected" :options="[{ label: 'One', value: 1 }]" label="Choice" />` supplies options and labels through props. To keep the legacy implementation on both 6.6 and 6.7 during migration, use the `deprecated` prop on supported wrappers, such as `<sw-button deprecated />`.

- `mt-floating-ui` uses `isOpened` for visibility. `mt-tabs` takes `items` with `name` and `label`, emits `new-item-active` to drive externally rendered content, and uses `vertical`.
- `mt-button` replaces `danger` with `critical` and uses the separate `ghost` prop. Handle navigation in the click handler. For `mt-icon`, replace `small` or `large` with `size="16px"` or `size="32px"`.
- `mt-switch` uses `checked` for a one-way checked value and `removeTopMargin` to omit its top margin. `mt-checkbox` uses `partial` for the indeterminate state. Tooltip content supports plain text or standard HTML. Replace inline Vue components in it with HTML.

### Meteor field markup and input attributes

(Source: `2026-11-shopware-shopware-release-notes-2`.)

With Meteor Component Library 5.8.0, text-entry fields forward `autocomplete` to the input. The `mt-select` search input uses the field name or a generated ID and opts out of autofill. Update datetime `mt-datepicker` hint styles for `mt-field-hint`. The hint retains `data-testid="time-zone-hint"`. `mt-divider` and `mt-help-text` are now globally available in Administration templates.

### Native Administration block scope

(Source: `2026-11-shopware-shopware-release-notes-3`.)

Native `sw-block` names are scoped to the Administration component that defines them. Separate components can reuse a block name.

### Native-setup SFCs, exposure, models and tooling

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Extension builds support experimental native-setup SFCs. Use `my-counter.vue` or `my-counter/index.vue` for the base and `my-counter.override.vue` for its override. Each extension-owned SFC needs `<script setup>` and the appropriate marker, with an empty object when needed. Overrides use `useSwPreviousState()` and require a native-setup base.

```vue
<!-- my-counter.vue -->
<script setup lang="ts">
import { ref } from 'vue';

const count = ref(2);
swDefinePublic({ count });
</script>

<template>
    <span>{{ count }}</span>
</template>
```

```vue
<!-- my-counter.override.vue -->
<script setup lang="ts">
import { computed } from 'vue';

const previous = useSwPreviousState();
const count = computed(() => previous.count.value * 2);
swDefineOverride({ count });
</script>
```

(Source: `2026-10-shopware-shopware-release-notes`.)

`swDefinePublic({ opened })` makes `opened` available through a parent's component ref. Props are exposed read-only, and explicit `defineExpose()` calls are rejected in native-setup bases and overrides. Run `composer admin:setup-extension-tooling` or `bin/console administration:setup-extension-tooling` to generate macro ESLint globals and types. Remove copied configs such as `custom/eslint.config.mjs` and `custom/plugins/<PluginName>/tsconfig.json` when migrating to the generated tooling.

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Base components can use Vue's `defineModel()` with named models, modifiers and defaults. Expose the model with `swDefinePublic()` when overrides or parent refs need access. Override components still declare neither props nor emits. Inside `<sw-block extends>`, update forwarded bindings from an override setup handler. A direct `v-model` write to a forwarded binding is rejected, while member writes such as `v-model="form.name"` work.

```vue
<script setup lang="ts">
const modelValue = defineModel<string>();

swDefinePublic({ modelValue });
</script>
```

## Screen, shell and CMS extension points

### Administration empty state components and overrides

(Source: `2026-10-shopware-shopware-release-notes`.)

Product detail Advanced pricing and Cross Selling now render `mt-empty-state`. Their old image, icon and description blocks are empty and deprecated for 6.8. Drop the old slot wrappers when overriding `sw_product_detail_cross_selling_empty_state_icon` or `sw_product_detail_cross_selling_empty_state_actions`. The add button lives in `sw_product_detail_cross_selling_empty_state_actions_add` in the `button` slot. Target `.mt-empty-state__link` for the parent link and use `Shopware.Filter.getByName('asset')` in place of the deprecated `assetFilter`.

Extension listing and store landing screens also use `mt-empty-state`. Move landing copy overrides to `sw-extension-store.landing-page.activationHeadline` and `.activationDescription`. The extension-page `assetFilter` is deprecated for 6.9. The app module error page uses `sw-extension.sw-extension-app-module-error-page.error.description` in place of `.error.phrase` and `.error.info`, and `static/img/error-pages/app-error.svg` was removed. The sidebar collapse snippet `global.sidebar.buttonCollapse` was also removed.

(Source: `2026-11-shopware-shopware-release-notes-2`.)

`sw-empty-state` stays available in 6.8 and is removed in 6.9. In lists and cards now using `mt-empty-state`, override the surrounding `*_empty_state` block to set the component's `icon` prop. Blocks inside customer group, flow and rule listings only render when those listings are visible. In promotion code empty states, update `sw_promotion_v2_individual_codes_behavior_empty_state_actions` overrides from `#actions` to `#button`.

### Administration product selector Twig blocks

(Source: `6.7.13.0`.)

Migrate overridden blocks before the deprecated names are removed in 6.8.

- `sw-cms-el-config-buy-box.html.twig` replaces `sw_cms_element_buy_box_config_product_variant_label` with `sw_cms_element_buy_box_config_product_selection_label` and `sw_entity_single_select_base_results_list_result_label` with `sw_cms_element_buy_box_config_product_select_result_item_inner`.
- `sw-cms-el-config-cross-selling.html.twig` replaces `sw_entity_single_select_variant_selected_item`, `sw_entity_single_select_variant_result_item` and `sw_entity_single_select_base_results_list_result_label` with `sw_cms_element_cross_selling_config_content_products_selection_label`, `sw_cms_element_cross_selling_config_content_products_select_result_item` and `sw_cms_element_cross_selling_config_content_products_select_result_item_inner`, respectively.
- `sw-cms-el-config-product-box.html.twig` replaces `sw_entity_single_select_base_results_list_result_label` with `sw_cms_element_product_box_config_product_select_result_item_inner` and adds `sw_cms_element_product_box_config_product_selection_label` and `sw_cms_element_product_box_config_product_select_result_item`.
- `sw-cms-el-config-product-description-reviews.html.twig` replaces `sw_entity_single_select_variant_selected_item`, `sw_entity_single_select_variant_result_item` and `sw_entity_single_select_base_results_list_result_label` with `sw_cms_element_product_description_reviews_config_product_selection_label`, `sw_cms_element_product_description_reviews_config_product_select_result_item` and `sw_cms_element_product_description_reviews_config_product_select_result_item_inner`, respectively.
- `sw-cms-el-config-product-slider.html.twig` replaces `sw_entity_single_select_base_results_list_result_label` with `sw_cms_element_product_slider_config_content_products_select_result_item_inner` and adds `sw_cms_element_product_slider_config_content_products_selection_label` and `sw_cms_element_product_slider_config_content_products_select_result_item`.
- `sw-product-cross-selling-assignment.html.twig` replaces `sw_entity_single_select_base_results_list_result_label` with `sw_product_cross_selling_assignment_select_result_item_inner` and adds `sw_product_cross_selling_assignment_select_result_item`.

### Administration SDK dashboard and notifications

(Source: `upgrade-guide-6.7`.)

Dashboard extensions should register component sections at `sw-dashboard__before-content` and `sw-dashboard__after-content`. The chart sections and `sw-dashboard-detail__todayOrderData` and `sw-dashboard-detail__statisticDateRanges` data sets were removed, so fetch dashboard data through the Admin API.
Use `Shopware\Core\Framework\Notification` for `NotificationCollection`, `NotificationDefinition` and `NotificationEntity`. The notification controller moved to Core and became internal.

### Administration shell extension points

(Source: `2026-10-shopware-shopware-release-notes`.)

Render sidebar user actions as `mt-action-menu-group` and `mt-action-menu-item` inside `sw_admin_menu_user_actions_items`. In `sw-page.html.twig`, `sw_page_top_bar` now wraps the top bar and `sw_page_top_bar_actions` sits outside `sw_page_search_bar`. `sw_page_smart_bar` now renders a `div.sw-page__smart-bar`. Migrate `#smart-bar-back` overrides to an `mt-button is="a"` fed by a custom router-link's `href` and `navigate` slot bindings.

```twig
{% block sw_admin_menu_user_actions_items %}
    {% parent %}
    <mt-action-menu-group>
        <mt-action-menu-item icon="regular-cog" @click="onMyAction">My entry</mt-action-menu-item>
    </mt-action-menu-group>
{% endblock %}
```

The shell removes the following Twig blocks.

- `sw-admin-menu` loses `sw_admin_menu_toggle_sidebar`, `sw_admin_menu_toggle_sidebar_icon`, `sw_admin_menu_toggle_sidebar_text`, `sw_admin_menu_user_actions`, `sw_admin_menu_user_actions_label` and `sw_admin_menu_user_actions_list`.
- `sw-admin-menu-item` loses `sw_admin_menu_item_arrow_indicato`, `sw_admin_menu_item_arrow_indicator`, `sw_admin_menu_item_external_arrow_indicato`, `sw_admin_menu_item_external_icon` and `sw_admin_menu_item_external_text`.
- `sw-version` loses `sw_version_name`, `sw_version_name_text`, `sw_version_status` and `sw_version_status_badge`. `sw-search-bar` loses `sw_search_bar_version_display`, and the sales channel menu loses `sw_sales_channel_menu_context_button_collapsed`.

`sw-page` and `sw-meteor-page` now create CSS containing blocks and stacking contexts with `container-type: inline-size`. Review fixed-position content and z-index overrides. `ui.sidebar.close()` deactivates the sidebar after the close animation, immediately with reduced motion. Module icon colors default to **Neutral** and can be restored with **Profile settings > User interface > Module colors** (`core.userModuleIconColors`). Search color props apply only in **Colored** mode.

### CMS block component names

(Source: `upgrade-guide-6.7`.)

Administration CMS rendering honors the block config's `component` property, falling back to `sw-cms-block-<type>`.

### Conditional app tab visibility

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Pass `visible` to `sw.ui.tabs(position).addTabItem()` for a context-dependent tab. Calling it again with the same `componentSectionId` updates the existing label and visibility. Visibility defaults to `true`.

```js
sw.ui.tabs('sw-order-detail').addTabItem({
    label: 'my-app.tabTitle',
    componentSectionId: 'my-app-order-tab',
    visible: order.stateMachineState.technicalName === 'open',
});
```

### Global Administration snackbars

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Administration plugins can call `Shopware.Service('snackbarService').addSnackbar(config)` with a Meteor snackbar config and `removeSnackbar(id)` to dismiss it. Composition API extensions can use experimental `useSnackbar()`, which becomes stable in 6.8.

### Sales channel domain snippet overrides

(Source: `2026-11-shopware-shopware-release-notes-2`.)

In `sw-sales-channel-detail-domains`, the `sw_sales_channel_detail_domains_input_snippet_set` block now uses `sw-grouped-single-select`. Replace overrides of `snippetSetCriteria` with `snippetSetOptions`, which groups options by language. Language selection keeps the current set if it matches the language, otherwise preferring the exact locale and then the first set in that language.

### Shopping Experiences default layout extensions

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Override `sw-cms-list.isDefaultLayout(page)` to identify a custom default layout and protect it from deletion. Extend the default action through `sw_cms_list_listing_list_item_option_set_as_default` in grid view or `sw_cms_list_listing_list_data_grid_actions_set_as_default` in list view.

```js
Shopware.Component.override('sw-cms-list', {
    methods: {
        isDefaultLayout(page) {
            return this.myDefaultLayoutId === page.id || this.$super('isDefaultLayout', page);
        },
    },
});
```

## Configuration, translations and shared data

### Administration custom-field set loader

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Use `Shopware.Service('customFieldDataProviderService').getCustomFieldSets(entityName)` to load renderable custom-field sets. Existing loader computed properties such as `customFieldSetRepository` and `customFieldSetCriteria` on detail and bulk-edit components are deprecated for 6.8. In `sw-customer-detail-base`, the `repositoryFactory` injection used by the legacy loader is also removed in 6.8.

### Administration data caching

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Use `Shopware.Service('userConfigService').search([key])` and `upsert({ [key]: value })` for shared per-user configuration. Repository searches can opt into shared caching with a stable `cacheKey` and millisecond `ttl`. Use `forceReload: true` to refresh on a read, or invalidate by prefix with the cache service.

```js
const cacheKey = ['my-plugin', 'currencies', Shopware.Context.api.languageId ?? 'default'];
const repository = Shopware.Service('repositoryFactory').create('currency');
const currencies = await repository.search(
    new Shopware.Data.Criteria(1, 25),
    Shopware.Context.api,
    { cacheKey, ttl: 300_000 },
);

Shopware.Service('cacheService').invalidateCaches({ cacheKey: ['my-plugin', 'currencies'] });
```

### Administration plural translations

(Source: `upgrade-guide-6.7`.)

In 6.7, `$tc` delegates to vue-i18n's `$t` and may behave differently for some overloads. The removal target is 6.9, with migration details below.

(Source: `2026-11-shopware-shopware-release-notes-2`.)

`$tc()`, root `$tc()` and `Shopware.Snippet.tc()` remain available in 6.8. Migrate to `$t(key, namedParameters, plural)` and `Shopware.Snippet.t()`. For a locale override, use `$t(key, plural, { locale })`. The legacy argument order `$t(key, plural, namedParameters)` is temporarily normalized and warns. Run `bin/console administration:check-extensions -- --only=MyPlugin --fix` to apply the available fixes from `sw-core-rules/no-tc-translation`, and migrate Twig interpolations manually.

### Descriptions in entity select results

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Pass `descriptionProperty`, `descriptionFormatter` and optional `descriptionFormatterArgs` to `sw-entity-single-select` or `sw-entity-multi-select`, or supply them to `RuleConfig::entitySelectField()`. The formatter names a registered filter. The `breadcrumb` filter joins breadcrumb segments with ` / ` by default.

```php
$ruleConfig->entitySelectField('categoryIds', CategoryDefinition::ENTITY_NAME, true, [
    'descriptionProperty' => 'breadcrumb',
    'descriptionFormatter' => 'breadcrumb',
]);
```

### Empty values in Administration forms

(Source: `2026-10-shopware-shopware-release-notes`.)

The changeset generator preserves an empty string on fields marked both `Required` and `AllowEmptyString`, allowing fields such as `snippet.value` and `app_administration_snippet.value` to be cleared.

### ExtensionAPI repository write results

(Source: `2026-11-shopware-shopware-release-notes-3`.)

Await the ExtensionAPI repository operations `save`, `saveAll` and `delete` to detect success. Remove reads of their raw HTTP responses.

### Restore snippet inheritance

(Source: `6.7.13.0`.)

In **Settings > Snippets**, use **Restore inheritance** on an overridden field and save. This deletes the database override so future changes to the underlying JSON language file flow through.

### System configuration scope in custom components

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Read `currentSalesChannelId` from the `card-element`, `card-element-last`, `beforeElements`, or `afterElements` slot of `sw-system-config`. Descendants can inject the read-only ref as `swSystemConfigCurrentSalesChannelId`. The value starts from the initial `salesChannelId` prop, tracks the switcher, and is `null` for global scope. The form body can remount when switching to an unloaded channel.

```js
import { inject, ref } from 'vue';

const salesChannelId = inject('swSystemConfigCurrentSalesChannelId', ref(null));
```

### Tabs in plugin system configuration

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Plugin configuration cards can be grouped into optional tabs. Cards outside a tab appear under **General**. [Configuration example](https://github.com/shopware/shopware/blob/v6.7.16.0/RELEASE_INFO-6.7.md#system-configuration-tabs)

## Rule Builder components

### Boolean custom fields in Rule Builder

(Source: `2026-11-shopware-shopware-release-notes-3`.)

Rules can match falsy values on switch and checkbox custom fields, so an unchecked field can be an explicit rule value.

### Generic Rule Builder category conditions

(Source: `upgrade-guide-6.7`.)

`cartLineItemInCategory` now uses `sw-condition-generic`, and `sw-condition-line-item-in-category`, `sw-condition-line-item-purchase-price` and `sw-condition-is-net-select` are deprecated for removal in 6.8.

### Product stream filter blocks

(Source: `upgrade-guide-6.7`.)

Move overrides of `sw_product_stream_filter` and `sw_product_stream_filter_container` to `sw_condition_base` and `sw_condition_base_content` respectively before 6.8.

### Rule Builder condition errors

(Source: `upgrade-guide-6.7`.)

Custom condition components should read errors from the `rule_condition` entity error store and inherit `currentError` from `sw-condition-base`. The per-condition `conditionValue*Error` properties, `generic-condition.mixin.ts`'s `currentError` and the type selector's `hasError` prop were removed.

### Rule Builder line item matching

(Source: `6.7.13.0`.)

A line item condition's `getConfig()` now controls whether the **all / at least one** toggle is shown via `isMatchAny`.

### Rule Builder purchase price type

(Source: `6.7.13.0`.)

`LineItemPurchasePriceRule` (`cartLineItemPurchasePrice`) now stores `type` with value `gross` or `net`. Update integrations that write the old `isNet` boolean. The Administration now renders this condition with `sw-condition-generic`.

## Media management extensions

### Digital product upload restrictions

(Source: `6.7.13.0`.)

The Administration now reads effective private upload MIME metadata from `/api/_info/config`. Configure allowed extensions through `shopware.filesystem.private_allowed_extensions` or `MediaFileExtensionWhitelistEvent` to have the digital product upload UI honor them.

### Media folder datasets for app extensions

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Meteor Admin SDK apps extending `sw-media-modal-folder-settings` can read and modify `sw-media-modal-folder-settings__mediaFolder` and `sw-media-modal-folder-settings__configuration`. Changes such as custom field edits on the configuration entity can persist via the modal's native save.

### Media Manager bulk app actions

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Register an Admin SDK action with `entity: 'media'` and `view: 'list'` for the multiselect sidebar. The optional case-insensitive `fileTypes` filter must match every selection, and the callback receives the full selected list with `id`, `url`, `fileName`, `mimeType`, and `fileSize`.

### Media Quick info extension point

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Register content at `sw-media-quickinfo-metadata`. The reactive `sw-media-quickinfo__item` dataset tracks the selected item, and iframe apps must select the fields they need.

```js
const { data: media } = useDataset('sw-media-quickinfo__item', {
    selectors: ['id', 'fileName', 'fileExtension', 'mimeType'],
});
```

### Product media grid overrides

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Extend `sw-product-media-form.galleryItems` to insert entries in the media grid and render them through `sw_product_media_form_grid_item`, delegating standard media to the parent block. Override `moveGalleryItem(item, position)` when the additional entries share positions with the media, including on drag or selection as cover.

## Orders, products and extension management

### Administration order confirmation mail

(Source: `2026-10-shopware-shopware-release-notes`.)

The order creation options include **Send order confirmation email to customer**, enabled by default. Clear it to create the order without sending that confirmation.

### Administration order state selectors

(Source: `2026-11-shopware-shopware-release-notes-2`.)

`sw-order-state-select-v2` uses `mt-select`. Pass the current state's technical name as `stateName` to render its status dot, and use `:small="false"` for regular size. Update styles targeting the old `sw-single-select` markup.

### Administration update availability

(Source: `2026-10-shopware-shopware-release-notes`.)

The update wizard recommends `shopware-cli project upgrade` and also offers the web installer. With `shopware.deployment.cluster_setup: true`, web recovery is disabled and `GET /api/_action/update/download-recovery` returns HTTP 403 with `FRAMEWORK__UPDATE_CLUSTER_SETUP_NOT_SUPPORTED`. Set `shopware.auto_update.hide_module: true` or `SHOPWARE_AUTO_UPDATE_HIDE_MODULE=1` to hide the wizard and notifications and make GET update actions return HTTP 403 with `FRAMEWORK__UPDATE_MODULE_HIDDEN`. `GET /api/_info/config` exposes this as `settings.hideUpdateModule`. When `shopware.auto_update.enabled` is false, `download-recovery` and `deactivate-plugins` return HTTP 403 with `FRAMEWORK__AUTO_UPDATE_DISABLED`.

### Bulk extension management

(Source: `2026-10-shopware-shopware-release-notes`.)

Select entries in **My Extensions** to install, activate, deactivate, update or uninstall applicable extensions together. Bulk actions use the existing `system.plugin_maintain` privilege and extension-management setting.

### Development domain license checks

(Source: `2026-11-shopware-shopware-release-notes-1`.)

The Administration skips license checks on `ddev.site` development domains.

### Digital product deliverability settings

(Source: `2026-11-shopware-shopware-release-notes-2`.)

The Administration can save a digital product with external file assignment enabled and no uploaded files. On edit, that option defaults to enabled for products without downloads. The deliverability card also exposes **Allow multiple units per order** to edit `minPurchase`, `purchaseSteps` and `maxPurchase`. Turning it off sets a one-unit limit, and bulk edit exposes these fields for digital products.

### GARAN fields in product bulk edit

(Source: `2026-11-shopware-shopware-release-notes-3`.)

Use the Administration's product bulk edit to update GARAN fields across selected products.

### Linked shipping prices

(Source: `2026-10-shopware-shopware-release-notes`.)

New shipping price matrix entries link gross and net by default and calculate net from gross using the method's tax rate. Adapt overrides of `sw_settings_shipping_price_matrix_price_grid_currencies_list` and the removed `.sw-settings-shipping-price-matrix__price-input` selector to the `sw-price-field` markup.

### Order line item pagination in the Administration

(Source: `2026-11-shopware-shopware-release-notes-2`.)

`sw-order-line-items-grid` renders `paginatedLineItems`, with 10 top-level items per page by default. Continue using `orderLineItems` when an extension needs all matching items. The pagination block is `sw_order_line_items_grid_pagination`.

### Order transaction bulk edits

(Source: `2026-11-shopware-shopware-release-notes-1`.)

Changing the payment status in Administration order bulk edit updates the current transaction for each order.
