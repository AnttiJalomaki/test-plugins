# Views and search

## Dialogs, list columns, and relative edits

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

### Relative mass edits in list views
Version boundary: Added in 19.0

When bulk-editing a numeric field in a list, enter `+=`, `-=`, `*=`, or `/=` followed by a number to apply the operation to each selected record's current value. For example, enter `*=1.1` in the price field to raise each selected product's price by 10%.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Relative edits on duration fields
Version boundary: Added in 20.0

Duration fields accept `+=`, `-=`, `*=`, and `/=`. For example, entering `+=2` on a duration of 10 hours sets it to 12 hours.

Source: <https://www.odoo.com/odoo-20-release-notes>

## Search filters and search panels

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

## Calendar, Gantt, and map views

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

### Gantt scheduling
Version boundary: Added in 20.0

Enable **Scheduling** on a Gantt view in Studio. Drag a record from the side panel into the Gantt chart to schedule it, or drag it back into the side panel to unschedule it.

Source: <https://www.odoo.com/odoo-20-release-notes>
