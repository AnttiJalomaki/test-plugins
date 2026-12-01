# Dashboards, Visualizations, and Reporting

## Reporting and analytics

### Dashboard analytics identifiers

(11.5.0)

Enterprise Analytics Views deprecates the `:dashboardID` endpoint forms in favor of `uid/:dashboardUID`. Analytics Summaries deprecates `dashboard_id` endpoint forms in favor of `dashboard_uid`.

### Enterprise reporting controls

(11.5.0)

A recipient domain allowlist can restrict reporting email. Reporting enables its API server by default and deprecates internal report IDs.

### Report email subjects

(11.6.0)

Enterprise reports support a custom email subject.

### Report creation with a Never schedule

(12.1.0)

Creating an Enterprise report with the **Never** schedule leaves the report unsent.

### Enterprise reports for Schema V2 dashboards

(12.3.0)

Enterprise Reporting supports dashboards stored in Schema V2.

### Streaming CSV reports

(12.3.0-update-2)

Enterprise Reporting waits for streaming results to finish before exporting them to CSV.

### Enterprise reporting

(12.4.0)

The report form can edit dashboard variables for Schema V2 dashboards. The new PDF renderer is stable and the `newPDFRendering` flag has been removed.

### Enterprise report PDFs

(13.0.0)

Report settings let you toggle the PDF header and configure the footer.

### Enterprise report recipients

(13.1.0)

A configuration option restricts recipients of scheduled report emails to members of the organization.

### Enterprise report variables

(13.2.0)

Reports accept dashboard template variables without a variable type allowlist.

## Transformations and field calculations

### Extract fields formats

(11.5.0)

The Extract fields transformation supports `Delimiter` and `RegExp` formats for splitting delimited values or extracting fields with a regular expression.

### Transformation input filtering

(11.5.0)

A transformation's filter can select multiple query reference IDs. Starting in 11.5.1, it can also target outputs from earlier transformations.

### Zero fill in grouping to matrix

(11.5.0)

The Grouping to matrix transformation can fill missing row-column combinations with `0`.

### Dashboard variables in transformations

(11.6.0)

All transformations support dashboard variables in their settings.

### Rounding in field calculations

(11.6.0-update-2)

The **Add field from calculation** transformation supports `round()` in **Unary operation** mode to round values in the selected field.

### Transformation options

(12.1.0)

Organize fields has an **Auto** mode. The Regression transformation reached general availability.

### Transpose empty values

(12.2.0)

The Transpose transformation lets you choose how it handles empty values in the output.

### Grouping to matrix row field

(12.2.0-update-2)

The Grouping to matrix transformation preserves the configured row field (`keyRowField`).

### String-to-number conversion

(13.1.0)

The Convert field type transformation preserves nulls and empty strings during string-to-number conversion.

### Merge transformation inputs

(13.2.0)

**Merge series/tables** remains available when the query returns a single series.

## Dashboard models, layouts, and navigation

### Scripted dashboards

(11.5.0)

Version 11.5.2 restores scripted dashboards.

(13.2.0)

Scripted dashboards are deprecated and disabled by default. Instances that still use them need to opt in.

### Dashboard validation

(12.0.0)

Dashboard schema validation is available. Create the destination folder before saving a dashboard there.

### Panel series limits

(12.0.0)

A server setting can cap how many series a panel renders. Users can opt in to render all series.

### Dashboard configuration and recovery

(12.0.0)

An experimental GitHub integration supports dashboard configuration management. Experimental dashboard restoration under the `dashboardRestore` flag has been removed.

### Kiosk mode

(12.0.0-update-2)

Open the profile menu to enter kiosk mode.

### Dashboard browser sorting

(12.0.0-update-2)

Choosing a sort order in the dashboard browser switches the results to list view.

### Dashboard Schema V2 exports

(12.1.0)

Use the `V1Resource` export mode to automatically convert a Schema V2 dashboard to the V1 resource format.

### Library panel search by folder

(12.1.0)

Search by folder name when looking up a library panel.

### Dashboard restore search

(12.1.0-update-2)

Search or filter the list of deleted dashboards to find the dashboard you want to restore.

### Repeated panel links

(12.2.0)

Full-screen and solo embedding routes support repeated panels and the new dashboard layouts. Repeated panels no longer use clone keys.

### Dashboard Inspect links

(12.2.0)

The Inspect drawer no longer opens from a URL. Open it from the panel menu.

### Excel-compatible downloads

(12.2.0)

Use **Excel compatibility mode** for panel data downloads that need to preserve UTF-8 characters in Excel.

### Kiosk mode on refresh

(12.2.0-update-2)

Refreshing the page preserves dashboard kiosk mode.

### Snapshots with repeated panels

(12.2.0-update-2)

Dashboard snapshots support saving and viewing repeated panels.

### Library panel names

(12.3.0)

Library panels can share the same name. Account for duplicates when matching panels by name.

### Kiosk error notifications

(12.3.0-update-2)

Dashboard kiosk mode suppresses error notifications.

### Dashboard schema editing

(13.0.0)

The dashboard editor has an **As Code** view with schema validation. Schema V2 dashboard imports support labels.

### Dashboard recovery and Datagrid

(13.0.0)

Dashboard restoration is enabled by default. The deprecated Datagrid panel has been removed.

### Team folders

(13.0.0)

Team folders can be created during team creation. Find them in the team's **Folders** tab or use the owner filter in the dashboard browser.

### Dashboard layout and thresholds

(13.2.0)

Dashboards support four levels of nesting, including tabs within tabs. Panel thresholds support interpolation.

### Panel view controls

(13.2.0)

The new panel view controls are enabled by default. Panel view keeps the fanout option in sync with the URL.

### Unified homepage

(13.2.0)

The unified homepage is enabled for all users, and its feature toggle has been removed.

### Query variable refresh on Schema V2 import

(2026-09-grafana-grafana-release-notes)

In 13.0.9, 13.1.6, and 13.2.2, importing a Schema V2 dashboard preserves its query variables' configured refresh settings.

### Dashboard Auto grid default

(2026-10-grafana-grafana-release-notes)

Auto grid is the default layout for new dashboards in 13.3.0.

### Panel description subtitles

(2026-10-grafana-grafana-release-notes)

13.3.0 can display the panel description as a subtitle. The subtitle setting is preserved when saving the V2 dashboard model.

### Applied dashboard spec settings

(2026-10-grafana-grafana-release-notes)

In 13.3.0, applying a dashboard spec preserves the spec's variable values and time settings when the URL contains different values.

### Short terms in Unified Search

(2026-11-grafana-grafana-release-notes)

In 13.2.6, Unified Search can return matches when every word in the query is shorter than three characters.

## Variables, time ranges, and annotations

### Dashboard variable usage

(11.5.0-update-2)

The dashboard variables list shows where variables are used.

### Variable-driven panel time overrides

(11.5.0-update-2)

Panels update their relative time range (`timeFrom`) and time shift (`timeShift`) when the dashboard variables used in those settings change.

### Custom dashboard time ranges

(11.6.0)

The dashboard model can define custom quick ranges for the time picker.

### Dashboard week-start type

(11.6.0)

Dashboard code now uses `WeekStart | undefined` for the week-start setting in place of an arbitrary string.

### Cron-based time regions

(11.6.0)

Time regions accept cron schedules for recurring periods.

### Server-wide dashboard quick ranges

(12.1.0)

Configure dashboard time picker quick ranges at the server level.

### Boolean URL parameters

(12.1.0)

URL parameters serialize a boolean `true` explicitly as `key=true`, so a dashboard variable set to true survives URL serialization.

### Public dashboard annotation time ranges

(12.1.0)

Starting in 12.1.7, public dashboards with time selection disabled use the dashboard's time range for annotation queries.

### Dashboard variable controls

(12.2.0)

Dashboard variables can be grouped under a dropdown in the dashboard controls.

### Dashboard time ranges across time zones

(12.2.0-update-2)

Copying and pasting a dashboard time range across time zones preserves the original start and end timestamps.

### Dashboard Switch variables

(12.3.0)

Use the **Switch** variable type to add a two-state control to a dashboard.

### Panel time settings in view mode

(12.3.0)

Change a panel’s time range settings from dashboard view mode. You can also save the panel’s time comparison window.

### Annotation controls

(12.3.0-update-2)

Open the dashboard controls menu to access annotation controls.

### Dashboard variable regex

(12.4.0-update-2)

A dashboard variable's regex can be applied to the displayed option text.

### Time range panning and zoom

(12.4.0-update-2)

Time range panning and zoom controls are enabled by default. In a Time series panel, click and drag the x-axis to pan. Use `t =` or `t +` to zoom in.

### Section-level dashboard variables

(13.0.0)

Variables can be scoped to a dashboard section to let sections use independent values.

### Dashboard variable data sources on UI import

(2026-09-grafana-grafana-release-notes)

In 12.4.10 and 13.2.1, importing a dashboard through the UI correctly assigns data sources to ad hoc filter and group-by variables.

### Dashboard namespace variable

(2026-10-grafana-grafana-release-notes)

13.3.0 adds the global variable `$__namespace` for the dashboard's namespace.

## Visualization options and interactions

### Stat panel percent-change text size

(11.5.0-update-2)

Stat panels let you set the text size for the percent-change value explicitly.

### Native histograms

(11.6.0)

A Histogram visualization can handle multiple native histograms.

### Canvas interactions

(11.6.0)

Canvas links and actions support single-click activation. Visualization actions can display a confirmation message before running.

### Date and time precision

(12.0.0)

Standard datetime units support precision down to milliseconds.

### Flame graph units

(12.0.0-update-2)

Set the display unit for flame graph values under the panel's standard options.

### Node graph layout

(12.0.0-update-2)

Choose a layout algorithm in the Node graph panel options to change how the graph is arranged.

### Financial currency formatting

(12.1.0)

Choose the `financial` currency format to display full values without magnitude abbreviations.

### State timeline special values

(12.1.0)

State timeline displays `false` and empty strings as values and supports value mappings for `NaN` and `null`. Both State timeline and Bar chart use `noValue` for the empty-data message.

### Table pill cells

(12.1.0)

Table panels can display cell values using the pill cell type.

### Time fields in XY charts

(12.1.0)

Select a time field as the X axis of an XY chart.

### Geomap high-DPI basemap

(12.1.0-update-2)

The **CARTO** basemap supports high-DPI displays.

### Infinity authentication for actions

(12.2.0)

Visualization actions can use authentication configured on an Infinity data source.

### Table display options

(12.2.0)

Table panels can freeze columns, cap the height of variable-height rows, and take cell tooltip text from another field. Starting in 12.2.2, Pill and JSON cells support formatting.

### Trend and Time series display

(12.2.0)

**Show values** can label data points in Trend and Time series panels. Trend also supports a logarithmic X axis.

### Canvas connections and tooltips

(12.2.0)

Canvas supports dynamic connection direction and lets you disable tooltips for one-click elements.

### Pie chart slice ordering

(12.2.0-update-2)

Pie chart panel options let you sort slices in ascending or descending order or leave them unsorted.

### Ad hoc filtering in P2P Filter

(12.2.0-update-2)

P2P Filter has a toggle for its ad hoc filter option.

### Geomap MapLibre basemap

(12.3.0)

Choose the MapLibre style base layer to use a MapLibre style as a Geomap basemap.

### Canvas background image fields

(12.3.0)

Canvas can use a non-icon data field as the source for a background image.

### Time series X-axis units

(12.3.0)

Time series panels support custom time units on the X axis.

### Table sparkline links and actions

(12.3.0)

Sparkline cells support data links and actions.

### Table pills for array fields

(12.3.0)

Use the Pill cell type for array values in a field of type `FieldType.other`.

### Table ad hoc filter field names

(12.3.0)

Ad hoc filters created from table cells use the underlying field `name`, even when the displayed field has a different `displayName`.

### Safari 26 table behavior

(12.3.0-update-2)

On Safari 26, Table panels disable virtualization, hover overflow, and scrollbar width resizing.

### Geomap XYZ tiles

(12.4.0-update-2)

XYZ tile layers support dashboard variables and configurable minimum and maximum zoom levels.

### Datagrid panel

(12.4.0-update-2)

The Datagrid visualization is deprecated.

### Canvas plugin default

(2026-10-grafana-grafana-release-notes)

13.3.0 loads the standalone Canvas plugin by default.
