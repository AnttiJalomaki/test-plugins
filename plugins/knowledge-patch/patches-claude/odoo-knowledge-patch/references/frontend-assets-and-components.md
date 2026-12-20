# Frontend assets and components

## JavaScript modules and assets

### JavaScript module transpilation defaults
Version boundary: unversioned, documented as of 2026-12-20

Odoo transpiles JavaScript under `static/src` and `static/tests` by default. Put `/** @odoo-module ignore **/` on the first line to opt out. In other folders, put `/** @odoo-module **/` on the first line to opt in.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/frontend/javascript_modules.html>

### Native module syntax limits
Version boundary: unversioned, documented as of 2026-12-20

Only whitespace can precede `import` or `export` on the same line. A line inside a multiline string or comment cannot start with either keyword, and an export list cannot contain comments. Odoo interprets names containing `/` as paths. If these limits get in the way, you can and should keep using classic `odoo.define` modules, which are still supported and can coexist with native modules in the same addon.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/frontend/javascript_modules.html>

### Lazy asset loading
Version boundary: unversioned, documented as of 2026-12-20

`loadAssets` accepts `jsLibs` and `cssLibs` arrays of URLs. In an Owl component, `useAssets` accepts the same object and loads the assets in `onWillStart`.

```js
import { loadAssets } from "@web/core/assets";

export async function loadStackTraceLibrary() {
    await loadAssets({ jsLibs: ["/web/static/lib/stacktracejs/stacktrace.js"] });
}
```

Source: <https://www.odoo.com/documentation/20.0/developer/reference/frontend/assets.html>

### Conditional asset records
Version boundary: unversioned, documented as of 2026-12-20

For conditional assets such as website style options, the dedicated `<asset id="…">` XML syntax is preferred for defining `ir.asset` records. For `include` the record's `path` is the bundle name, and for `remove` it is the target asset. Only `before`, `after`, and `replace` take a separate `target`.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/frontend/assets.html>

## QWeb and Owl components

### QWeb markup safety across runtimes
Version boundary: unversioned, documented as of 2026-12-20

The only markup output QWeb treats as safe across both runtimes is the result of `t-call` or a body-form `t-set` such as `<t t-set="label"><strong>Ready</strong></t>` followed by `<t t-out="label"/>`. `t-set` with `t-value` or `t-valuef` does not carry that cross-runtime guarantee.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/frontend/qweb.html>

### Owl dropdown slots and controls
Version boundary: unversioned, documented as of 2026-12-20

Put the toggle in the default slot and the menu in `content`. The menu renders in the document overlay, so use `menuClass` and the item's `class` to target it with CSS. A `DropdownItem` closes all ancestor dropdowns by default. Set `closingMode` to `closest` to close just the direct parent, or `none` to keep it open.

```xml
<Dropdown>
    <button type="button">Options</button>
    <t t-set-slot="content">
        <DropdownItem closingMode="'none'" onSelected="selectItem">Select</DropdownItem>
    </t>
</Dropdown>
```

For programmatic control, pass the object returned by `useDropdownState()` from `@web/core/dropdown/dropdown_hooks` to the `state` prop and use its `open()`, `close()`, and `isOpen` members. Set `manual="true"` alongside `state` to disable the default toggle click handlers.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/frontend/owl_components.html>

### Grouped dropdown hover behavior
Version boundary: unversioned, documented as of 2026-12-20

When one dropdown in a `DropdownGroup` is open, hovering another toggle in the group opens its menu without a click. Wrap the dropdowns in one `DropdownGroup` from `@web/core/dropdown/dropdown_group`, or use separate wrappers with the same `group` key, such as `group="'file-actions'"`.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/frontend/owl_components.html>

### SelectMenu slot data and multiple selection
Version boundary: unversioned, documented as of 2026-12-20

`SelectMenu` from `@web/core/select_menu/select_menu` requires an array of selected choice values for `value` when `multiSelect` is enabled. Its `choice` slot exposes the option on `data`, and its `bottomArea` slot exposes the search text on `data.searchValue`.

```xml
<SelectMenu choices="choices" multiSelect="true" value="selected" searchable="true">
    <t t-set-slot="choice" t-slot-scope="choice">
        <strong t-esc="choice.data.label"/>
    </t>
    <t t-set-slot="bottomArea" t-slot-scope="menu">
        <span t-esc="menu.data.searchValue"/>
    </t>
</SelectMenu>
```

Source: <https://www.odoo.com/documentation/20.0/developer/reference/frontend/owl_components.html>

### Swipe actions in right-to-left layouts
Version boundary: unversioned, documented as of 2026-12-20

`ActionSwiper` swaps left and right actions in RTL. Each configured direction must supply `action`, `icon`, and `bgColor`. The optional `swipeDistanceRatio` sets the minimum fraction of the element's width that the user must swipe before releasing to trigger the action.

```xml
<ActionSwiper swipeDistanceRatio="0.35"
              onRightSwipe="{ action: () => this.markAsRead(), icon: 'fa-check-circle', bgColor: 'bg-success' }">
    <div>New message</div>
</ActionSwiper>
```

Source: <https://www.odoo.com/documentation/20.0/developer/reference/frontend/owl_components.html>

## Icons and notifications

### Material Symbols icons
Version boundary: Changed in 20.0

Material Symbols replaces Font Awesome as the icon set.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Push notification provider
Version boundary: Changed in 20.0

Odoo's own push tools now handle push notifications. Odoo dropped Firebase for this purpose.

Source: <https://www.odoo.com/odoo-20-release-notes>
