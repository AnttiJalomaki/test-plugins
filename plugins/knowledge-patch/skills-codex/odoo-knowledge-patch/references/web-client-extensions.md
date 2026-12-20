# Web client extensions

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

## Field widgets and number input

### Decimal display options
Version boundary: unversioned, documented as of 2026-12-20

On a float field, `<field name="amount" options="{'min_display_digits': 3}"/>` pads the display to at least three decimal places. The `float`, `monetary`, and `statinfo` widgets accept `options="{'hide_trailing_zeros': True}"` to display `1.20` as `1.2`. The option defaults to `False`.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/frontend/javascript_reference.html>

### Stored units for `float_time`
Version boundary: unversioned, documented as of 2026-12-20

`unit` tells `float_time` how to interpret the stored number. It accepts `hours` (the default), `minutes`, or `seconds`. With `unit` set to `seconds`, seconds are always shown and `show_seconds` is ignored. For example, `<field name="duration" widget="float_time" options="{'unit': 'minutes'}"/>` treats a stored value of `90` as 90 minutes.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/frontend/javascript_reference.html>

### Date warnings and datetime display
Version boundary: unversioned, documented as of 2026-12-20

Date and datetime fields accept `options="{'warning': 'past'}"` to warn about values before today. The other modes are `future` and `none` (the default). On datetime fields, `options="{'show_date': False}"` hides the date portion while the field still accepts datetime values.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/frontend/javascript_reference.html>

### Relative date widget
Version boundary: unversioned, documented as of 2026-12-20

Use `<field name="deadline" widget="relative_date"/>` on a date or datetime field. In read-only mode it displays relative text in days through 30 days from today, lets Luxon choose the unit from 31 through 99 days, and displays the formatted date beyond 99 days. In edit mode it uses the regular date or datetime widget.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/frontend/javascript_reference.html>

### Domain editor options
Version boundary: unversioned, documented as of 2026-12-20

For a `char` field using `widget="domain"`, `options="{'in_dialog': True, 'count_limit': 500}"` opens the editor in a dialog and caps its matching-record count at 500. The default editor opens inline and the default count limit is 10,000.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/frontend/javascript_reference.html>

### Clickable badges for selection and Many2one fields
Version boundary: unversioned, documented as of 2026-12-20

`badges_selection` can filter choices using `allowed_selection_field`, which names a field on the same record holding a list of selection keys, and map keys to icons with `icon_mapping`. `badges_many2one` can read an icon class from `related_icon_field` on the related model. Both support `default_icon` and use `badgeLimit` as the maximum badge count before collapsing into a dropdown.

```xml
<field name="state" widget="badges_selection"
       options="{'badgeLimit': 5, 'allowed_selection_field': 'available_states'}"/>
<field name="category_id" widget="badges_many2one"
       options="{'badgeLimit': 4, 'related_icon_field': 'icon'}"/>
```

Source: <https://www.odoo.com/documentation/20.0/developer/reference/frontend/javascript_reference.html>

### Many2many tag clicks and display limit
Version boundary: unversioned, documented as of 2026-12-20

`many2many_tags` defaults to eight displayed tags and `on_tag_click='do_nothing'`. Set `tag_limit` to `0` to show all tags, or use `on_tag_click='open_form'` to open the related form. `on_tag_click='edit_color'` opens the color picker when `color_field` is set. The numeric field named by `color_field` should be present in the view.

```xml
<field name="category_ids" widget="many2many_tags"
       options="{'tag_limit': 0, 'on_tag_click': 'open_form'}"/>
```

Source: <https://www.odoo.com/documentation/20.0/developer/reference/frontend/javascript_reference.html>

### Many2many checkbox limit
Version boundary: unversioned, documented as of 2026-12-20

`many2many_checkboxes` displays at most 100 choices. The limit cannot be configured.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/frontend/javascript_reference.html>

### Decimal input
Version boundary: Changed in 20.0

Users can type either a period or a comma as the decimal separator regardless of their profile localization.

Source: <https://www.odoo.com/odoo-20-release-notes>

## Owl components and QWeb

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

### QWeb markup safety across runtimes
Version boundary: unversioned, documented as of 2026-12-20

The only markup output QWeb treats as safe across both runtimes is the result of `t-call` or a body-form `t-set` such as `<t t-set="label"><strong>Ready</strong></t>` followed by `<t t-out="label"/>`. `t-set` with `t-value` or `t-valuef` does not carry that cross-runtime guarantee.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/frontend/qweb.html>

## Push notifications and icons

### Push notification provider
Version boundary: Changed in 20.0

Odoo's own push tools now handle push notifications. Odoo dropped Firebase for this purpose.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Material Symbols icons
Version boundary: Changed in 20.0

Material Symbols replaces Font Awesome as the icon set.

Source: <https://www.odoo.com/odoo-20-release-notes>
