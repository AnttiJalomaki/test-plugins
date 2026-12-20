# Views and widgets

## Dialogs and lists

### View dialog sizes
Version boundary: unversioned, documented as of 2026-12-20

Set `dialog_size` on the view root, for example `<form dialog_size="xl">`. The accepted sizes are `sm`, `md`, `lg`, `xl`, `fs`, and `fullscreen`, and the setting applies only when the view is opened in a dialog, including `target="new"` actions and relational field dialogs.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html>

### Stacked list columns
Version boundary: unversioned, documented as of 2026-12-20

A `<column>` inside a list stacks multiple fields in a single cell. The first field supplies the label and width by default, and `column_invisible` applies to the stack only when set on `<column>`.

```xml
<list>
    <column string="Contact" column_invisible="context.get('hide_contact')">
        <field name="name"/>
        <field name="email"/>
    </column>
</list>
```

Source: <https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html>

### List column width bounds
Version boundary: unversioned, documented as of 2026-12-20

Use `width="40px"` for a fixed width, `width="[40px]"` for a minimum, or `width="[40px,70px]"` for both bounds on a list field or stacked column. The values are in pixels even if `px` is omitted, and the column width also includes the cell's left and right padding.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html>

### Conditional create and delete controls in relational lists
Version boundary: unversioned, documented as of 2026-12-20

In a One2many or Many2many list, `<control>` accepts regular view buttons, conditional `<create>` entries, and at most one `<delete>` entry. A `<create>` condition can use `parent` and `context`, while `<delete invisible="...">` can also inspect the current row and hide its delete icon.

```xml
<control>
    <create string="Add a line" invisible="parent.state != 'draft'"/>
    <delete invisible="parent.state != 'draft'"/>
</control>
```

Source: <https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html>

## Search filters and panels

### Date range search filters
Version boundary: unversioned, documented as of 2026-12-20

`<filter name="period" string="Period" date="date_start" end_date="date_stop"/>` matches records whose date range overlaps the selected period, treating a missing end date as the start date. Set `string` to describe the range because the default label comes from the `date` field alone.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html>

### Default relative periods in date filters
Version boundary: unversioned, documented as of 2026-12-20

A date filter active at view initialization can use `default_period="this_week"` or another navigable period (`today`, `this_month`, `this_quarter`, `this_year`). To default to a nested custom filter, prefix its name with `custom_`, as in `default_period="custom_recent"` for `name="recent"`.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html>

### Lazy-loaded search filter options
Version boundary: unversioned, documented as of 2026-12-20

Nest a Selection, Many2one, or Many2many `<field>` in a `<filter>` to fetch its choices on first expansion. The child field's `domain` restricts the choices for relational fields only, the outer filter's `domain` combines with the selected option's domain, and lazy-loaded filters cannot be used as search defaults.

```xml
<filter name="sales_teams" string="Sales Teams" domain="[('user_id', '=', uid)]">
    <field name="team_id" domain="[('user_id', '=', uid)]"/>
</filter>
```

Source: <https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html>

### Search panel hierarchy depth
Version boundary: unversioned, documented as of 2026-12-20

For a hierarchical Many2one search panel field with `select="one"`, set a nonzero `depth` to unfold the hierarchy through that level. For example, `<field name="categ_id" select="one" depth="2"/>` unfolds through level two, and the default is `0`.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html>

## Field widgets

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

### Studio typeahead threshold
Version boundary: Added in 19.0

Studio can set how many characters a user must type before search triggers on Many2one and Many2many tag fields.

Source: <https://www.odoo.com/odoo-19-release-notes>

## Cards and popovers

### Reusable card views
Version boundary: unversioned, documented as of 2026-12-20

Define a standalone `<card>` architecture with a root `t-name="card"` inside `<templates>`, then pass its numeric view ID as `card_id` on `<kanban>` to use those templates in place of inline templates. Card templates use JavaScript QWeb, where Owl directives such as `t-on-click` are unavailable.

```xml
<record id="partner_card" model="ir.ui.view">
    <field name="name">res.partner.card</field>
    <field name="model">res.partner</field>
    <field name="arch" type="xml">
        <card>
            <templates>
                <t t-name="card"><field name="name"/></t>
            </templates>
        </card>
    </field>
</record>
<record id="partner_kanban" model="ir.ui.view">
    <field name="name">res.partner.kanban</field>
    <field name="model">res.partner</field>
    <field name="arch" type="xml">
        <kanban card_id="%(partner_card)d"/>
    </field>
</record>
```

Source: <https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html>

### Studio Kanban fold field
Version boundary: Added in 19.0

When customizing the Kanban view of a custom model, select a boolean field on the grouping record to control whether its column folds.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Shared record popovers
Version boundary: unversioned, documented as of 2026-12-20

Calendar, Enterprise Gantt, and Enterprise Map accept one `<popover>` directly under the view root, with optional `popover-header`, `popover-body`, and `popover-footer` templates. Without a `popover-body` template, the body comes from the card referenced by `card_id` if supplied or from the view's default content otherwise, and `replace="0"` on the footer template appends content after the default Edit or View button.

```xml
<popover>
    <templates>
        <t t-name="popover-body"><field name="name"/></t>
        <t t-name="popover-footer" replace="0">
            <button type="object" name="action_confirm" string="Confirm"/>
        </t>
    </templates>
</popover>
```

Source: <https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html>

## Calendar, Gantt, and Map

### Calendar filter aggregates
Version boundary: unversioned, documented as of 2026-12-20

Use `aggregate="expected_revenue:sum"` on `<calendar>` to display aggregated values beside sidebar filters. The field's aggregator is used when the suffix is omitted, and the supported suffixes are `sum`, `avg`, `min`, `max`, `count`, and `count_distinct`.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html>

### Calendar scheduling sidebar
Version boundary: unversioned, documented as of 2026-12-20

Set `schedule="True"` on `<calendar>` to let users drag events with both start and stop dates unset from the sidebar into the calendar. Enterprise Gantt exposes the scheduling option through the same root attribute, and both views default it to `False`.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html>

### Calendar batch creation and deletion
Version boundary: unversioned, documented as of 2026-12-20

Set `multi_create_view` on `<calendar>` to a form view reference to enable batch creation and deletion in month mode. Creation uses values from that form in the sidebar and makes one record per selected cell and active filter value, using only the first filter section when there are several, while delete mode removes all records displayed in the selected cells.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html>

### Gantt scheduling
Version boundary: Added in 20.0

Enable **Scheduling** on a Gantt view in Studio. Drag a record from the side panel into the Gantt chart to schedule it, or drag it back into the side panel to unschedule it.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Gantt buffers
Version boundary: unversioned, documented as of 2026-12-20

In Enterprise Gantt, `buffer_start` and `buffer_stop` name fields that hold durations as floats in hours and draw separate margins before and after the main pill.

```xml
<gantt date_start="start" date_stop="stop"
       buffer_start="setup_hours" buffer_stop="cleanup_hours"/>
```

Source: <https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html>

### Map routing modes
Version boundary: unversioned, documented as of 2026-12-20

On Enterprise Map, `routing="ordered"` follows the view's `default_order`, and `routing="optimized"` minimizes total travel time. Routing is off by default and requires a valid Mapbox token plus at least two located records, or one located record if the user's location is provided.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html>
