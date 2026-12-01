# Dashboards and provisioning

## Dashboard APIs, schemas, and identifiers

### Dashboard analytics identifiers

(11.5.0)

Enterprise Analytics Views deprecates the `:dashboardID` endpoint forms in favor of `uid/:dashboardUID`. Analytics Summaries deprecates `dashboard_id` endpoint forms in favor of `dashboard_uid`.

### Kubernetes dashboard and folder APIs

(12.0.0)

`kubernetesClientDashboardsFolders` is enabled by default, and dashboard requests under `/apis` use fine-grained access checks.

### Dashboard validation

(12.0.0)

Dashboard schema validation is available. Create the destination folder before saving a dashboard there.

### Dashboard Schema V2 exports

(12.1.0)

Use the `V1Resource` export mode to automatically convert a Schema V2 dashboard to the V1 resource format.

### Dashboard references by UID

(12.1.0)

Home-dashboard preferences and dashboard-linked annotations use dashboard UIDs in place of numeric dashboard IDs.

### Dashboard and folder feature toggles

(12.2.0)

`kubernetesDashboards` is enabled by default. The feature toggle for nested folders has been removed.

### Dashboard star API

(12.2.0)

The deprecated dashboard star endpoints that take internal numeric IDs have been removed. Use the UID-based endpoints.

### Dashboard version pagination

(12.2.0)

Starting in 12.2.7, the Kubernetes dashboard backend honors `start` when listing dashboard versions.

### Dashboard preload through the API

(12.3.0)

The dashboard `/v1beta1` API now persists the `preload` field.

### Schema V2 dashboard provisioning

(12.4.0)

Dashboard provisioning accepts Schema V2 definitions. Provisioned dashboards can also be edited through the JSON model where provisioning allows edits.

### Dashboard diff API removal

(12.4.0-update-2)

The experimental `/dashboards/calculate-diff` endpoint has been removed.

### Dashboard and folder API versions

(13.0.0)

The Kubernetes-style dashboard and folder APIs graduate to `v1`. The dashboard API also adds `v2` with updated transformation and dashboard preference schemas.

### Dashboard request and response formats

(13.0.0)

`POST /api/dashboards/db` accepts a Kubernetes-style dashboard resource. Dashboard responses omit organization annotation permissions.

### Dashboard schema editing

(13.0.0)

The dashboard editor has an **As Code** view with schema validation. Schema V2 dashboard imports support labels.

### Dashboard star status

(13.1.0)

The dashboard DTO no longer includes `isStarred`. Code that reads the DTO should obtain star status separately.

### Dashboard annotation mutations

(13.1.0)

The dashboard mutation API supports creating, reading, updating, and deleting annotations.

### Panel screenshot API

(13.1.0)

The panel screenshot API lets integrations capture an individual dashboard panel.

### Dashboard version metric

(13.1.0)

The dashboard version metric has been removed. Review monitoring that depends on it.

### Classic dashboard save format

(2026-10-grafana-grafana-release-notes)

In 13.3.0, saving a provisioned Classic dashboard returns Classic dashboard JSON.

## Dashboard recovery, scripted dashboards, and navigation

### Scripted dashboards

(11.5.0)

Version 11.5.2 restores scripted dashboards.

(13.2.0)

Scripted dashboards are deprecated and disabled by default. Instances that still use them need to opt in.

### Dashboard configuration and recovery

(12.0.0)

An experimental GitHub integration supports dashboard configuration management. Experimental dashboard restoration under the `dashboardRestore` flag has been removed.

### Dashboard restore search

(12.1.0-update-2)

Search or filter the list of deleted dashboards to find the dashboard you want to restore.

### Dashboard recovery and Datagrid

(13.0.0)

Dashboard restoration is enabled by default. The deprecated Datagrid panel has been removed.

### Dashboard browser sorting

(12.0.0-update-2)

Choosing a sort order in the dashboard browser switches the results to list view.

### Team folders

(13.0.0)

Team folders can be created during team creation. Find them in the team's **Folders** tab or use the owner filter in the dashboard browser.

### Unified homepage

(13.2.0)

The unified homepage is enabled for all users, and its feature toggle has been removed.

### Short terms in Unified Search

(2026-11-grafana-grafana-release-notes)

In 13.2.6, Unified Search can return matches when every word in the query is shorter than three characters.

## Dashboard variables and layout

### Dashboard variable usage

(11.5.0-update-2)

The dashboard variables list shows where variables are used.

### Boolean URL parameters

(12.1.0)

URL parameters serialize a boolean `true` explicitly as `key=true`, so a dashboard variable set to true survives URL serialization.

### Dashboard variable controls

(12.2.0)

Dashboard variables can be grouped under a dropdown in the dashboard controls.

### Dashboard Switch variables

(12.3.0)

Use the **Switch** variable type to add a two-state control to a dashboard.

### Dashboard variable regex

(12.4.0-update-2)

A dashboard variable's regex can be applied to the displayed option text.

### Section-level dashboard variables

(13.0.0)

Variables can be scoped to a dashboard section to let sections use independent values.

### Dashboard layout and thresholds

(13.2.0)

Dashboards support four levels of nesting, including tabs within tabs. Panel thresholds support interpolation.

### Dashboard Auto grid default

(2026-10-grafana-grafana-release-notes)

Auto grid is the default layout for new dashboards in 13.3.0.

### Dashboard namespace variable

(2026-10-grafana-grafana-release-notes)

13.3.0 adds the global variable `$__namespace` for the dashboard's namespace.

### Panel description subtitles

(2026-10-grafana-grafana-release-notes)

13.3.0 can display the panel description as a subtitle. The subtitle setting is preserved when saving the V2 dashboard model.

### Applied dashboard spec settings

(2026-10-grafana-grafana-release-notes)

In 13.3.0, applying a dashboard spec preserves the spec's variable values and time settings when the URL contains different values.

### Dashboard variable data sources on UI import

(2026-09-grafana-grafana-release-notes)

In 12.4.10 and 13.2.1, importing a dashboard through the UI correctly assigns data sources to ad hoc filter and group-by variables.

### Query variable refresh on Schema V2 import

(2026-09-grafana-grafana-release-notes)

In 13.0.9, 13.1.6, and 13.2.2, importing a Schema V2 dashboard preserves its query variables' configured refresh settings.

## Time ranges, annotations, and panel controls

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

### Public dashboard annotation time ranges

(12.1.0)

Starting in 12.1.7, public dashboards with time selection disabled use the dashboard's time range for annotation queries.

### Repeated panel links

(12.2.0)

Full-screen and solo embedding routes support repeated panels and the new dashboard layouts. Repeated panels no longer use clone keys.

### Dashboard Inspect links

(12.2.0)

The Inspect drawer no longer opens from a URL. Open it from the panel menu.

### Dashboard time ranges across time zones

(12.2.0-update-2)

Copying and pasting a dashboard time range across time zones preserves the original start and end timestamps.

### Panel time settings in view mode

(12.3.0)

Change a panel’s time range settings from dashboard view mode. You can also save the panel’s time comparison window.

### Annotation controls

(12.3.0-update-2)

Open the dashboard controls menu to access annotation controls.

### Time range panning and zoom

(12.4.0-update-2)

Time range panning and zoom controls are enabled by default. In a Time series panel, click and drag the x-axis to pan. Use `t =` or `t +` to zoom in.

### Panel view controls

(13.2.0)

The new panel view controls are enabled by default. Panel view keeps the fanout option in sync with the URL.

## Kiosk mode, sharing, and snapshots

### Kiosk mode

(12.0.0-update-2)

Open the profile menu to enter kiosk mode.

### Kiosk mode on refresh

(12.2.0-update-2)

Refreshing the page preserves dashboard kiosk mode.

### Kiosk error notifications

(12.3.0-update-2)

Dashboard kiosk mode suppresses error notifications.

### Snapshots with repeated panels

(12.2.0-update-2)

Dashboard snapshots support saving and viewing repeated panels.

### Short URL expiration

(12.4.0)

Short URLs now have no expiration by default.

### Public dashboard feature toggle

(13.1.0)

Remove `publicDashboardsScene` from feature-toggle settings. The toggle has been removed.

## Library panels and playlists

### Library panels and variables

(12.1.0)

Library panel RBAC is always enabled, and the `libraryPanelRBAC` feature toggle has been removed. The option to mark a library element as a library variable has also been removed.

### Library panel search by folder

(12.1.0)

Search by folder name when looking up a library panel.

### Library panel names

(12.3.0)

Library panels can share the same name. Account for duplicates when matching panels by name.

### Library Elements folder filter

(12.4.0-update-2)

Use `folderFilterUIDs` to filter Library Elements API results by folder UID. The `folderFilter` query parameter is deprecated.

### Playlists API

(12.4.0-update-2)

The Playlists API has graduated to stable `v1`.

## Panel limits and value formatting

### Stat panel percent-change text size

(11.5.0-update-2)

Stat panels let you set the text size for the percent-change value explicitly.

### Native histograms

(11.6.0)

A Histogram visualization can handle multiple native histograms.

### Panel series limits

(12.0.0)

A server setting can cap how many series a panel renders. Users can opt in to render all series.

### Date and time precision

(12.0.0)

Standard datetime units support precision down to milliseconds.

### Financial currency formatting

(12.1.0)

Choose the `financial` currency format to display full values without magnitude abbreviations.

### State timeline special values

(12.1.0)

State timeline displays `false` and empty strings as values and supports value mappings for `NaN` and `null`. Both State timeline and Bar chart use `noValue` for the empty-data message.

### Time fields in XY charts

(12.1.0)

Select a time field as the X axis of an XY chart.

### Trend and Time series display

(12.2.0)

**Show values** can label data points in Trend and Time series panels. Trend also supports a logarithmic X axis.

### Time series X-axis units

(12.3.0)

Time series panels support custom time units on the X axis.

## Table panels and data downloads

### Table pill cells

(12.1.0)

Table panels can display cell values using the pill cell type.

### Table display options

(12.2.0)

Table panels can freeze columns, cap the height of variable-height rows, and take cell tooltip text from another field. Starting in 12.2.2, Pill and JSON cells support formatting.

### Excel-compatible downloads

(12.2.0)

Use **Excel compatibility mode** for panel data downloads that need to preserve UTF-8 characters in Excel.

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

## Canvas, Geomap, and other visualizations

### Canvas interactions

(11.6.0)

Canvas links and actions support single-click activation. Visualization actions can display a confirmation message before running.

### Node graph layout

(12.0.0-update-2)

Choose a layout algorithm in the Node graph panel options to change how the graph is arranged.

### Geomap high-DPI basemap

(12.1.0-update-2)

The **CARTO** basemap supports high-DPI displays.

### Infinity authentication for actions

(12.2.0)

Visualization actions can use authentication configured on an Infinity data source.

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

### Geomap XYZ tiles

(12.4.0-update-2)

XYZ tile layers support dashboard variables and configurable minimum and maximum zoom levels.

### Datagrid panel

(12.4.0-update-2)

The Datagrid visualization is deprecated.

### Canvas plugin default

(2026-10-grafana-grafana-release-notes)

13.3.0 loads the standalone Canvas plugin by default.

## Transformations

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

## Git Sync repositories and credentials

### Git repository provisioning

(12.1.0)

Git-backed provisioning supports a plain Git repository type. Git Sync also offers an experimental `nanogit` mode.

### Git Sync secrets

(12.2.0)

Git Sync repository configuration now uses inline secrets. Supply repository credentials inline when updating a repository definition.

### Git Sync defaults

(13.0.0)

Provisioning and Git Sync are enabled by default, including folder metadata for provisioned folders.

### Git Sync repository validation

(13.0.0)

Git Sync checks branch protection and rulesets on GitHub repositories and checks write permissions on repositories configured for writes. Plain Git repository URLs can omit the `.git` suffix, and Git submodules are ignored.

### Git Sync repository settings

(13.0.0)

The repository spec accepts a custom webhook base URL. Repository-managed folders reject changes that set `ownerReferences`, and provisioning protects unmanaged resources from being overwritten.

### Git Sync repository uniqueness

(13.1.0)

Registered repositories are unique by the combination of URL, branch, and path. The same URL and branch can be registered for distinct paths.

### Git Sync credentials on URL changes

(13.1.0)

Supply a new token when changing a provisioning repository URL.

### Provisioning public URL

(13.1.0)

Set the instance’s `public_root_url` to control the external URLs generated by provisioning.

### Git Sync providers

(13.2.0)

The GitHub Enterprise provider is enabled by default and supports dashboard previews. Enterprise adds webhook support for GitHub Enterprise, GitLab, and Bitbucket, and OAuth app connections for GitLab and Bitbucket.

### Git Sync OAuth connections

(2026-10-grafana-grafana-release-notes)

13.3.0 supports generic Git OAuth app connections, including setup through the provisioning UI.

### Connection-backed repository URLs

(2026-11-grafana-grafana-release-notes)

13.0.13, 13.1.10, 13.2.6, and 13.3.1 allow a provisioning repository backed by a connection to change its URL while keeping the same host.

## Git Sync commits, previews, and conventions

### Git Sync commit signing

(13.1.0)

Configure GPG, SSH, or S/MIME commit signing through the provisioning UI.

### Git Sync commit authors

(13.2.0)

You can override the Git Sync commit author or use the configured signer as the author.

### Git Sync job attribution

(13.2.0)

User attribution is enabled by default, and recent jobs show who triggered them and where they originated. In Enterprise, webhook-triggered jobs are attributed to the webhook sender.

### Git Sync preview diffs

(13.2.0)

Git Sync previews compare changes against the merge base, including GitLab merge request previews in Enterprise.

### Git Sync conventions

(13.2.0)

Git Sync conventions are enabled by default in public preview.

### Git Sync preview branches

(2026-10-grafana-grafana-release-notes)

Saving from a branch preview defaults to the previewed branch in 13.0.12, 13.1.9, 13.2.5, and 13.3.0. In 13.3.0, a preview with a deleted pull-request branch can be saved to a new branch.

### Git Sync preview eligibility

(2026-10-grafana-grafana-release-notes)

13.2.4 and 13.3.0 allow resource previews in unsynced folders, skip previews for pull requests from forks, and stop pull-request previews if their refs disappear. Pull-request dashboard previews support deployments served from a subpath in 13.2.5 and 13.3.0.

## Git Sync webhooks

### Provisioning webhook method

(13.1.0)

The provisioning webhook connector no longer accepts `GET`.

### Provisioning webhook secret rotation

(13.1.0)

Provisioning periodically rotates webhook secrets.

### Git Sync webhook creation

(13.1.1)

Git Sync can retry GitHub webhook creation when the webhook already exists without leaving the repository stuck unhealthy with HTTP 422.

### Git Sync webhook controls

(13.2.0)

Webhooks can be disabled at the repository or connection level.

## Provisioning sync and folder metadata

### File-system provisioning

(12.3.0)

File-system provisioning can watch source files and pick up changes automatically.

### Git Sync validation warnings

(13.1.0)

Invalid resources cause sync jobs to report warnings. Folder validation failures such as overlong UIDs are included in those warnings.

### Git Sync folder metadata

(13.1.0)

Creating or moving a dashboard into a new folder writes a `_folder.json` metadata file for that folder.

(2026-10-grafana-grafana-release-notes)

13.3.0 always interprets folder metadata when listing resources and syncing, and protects it from direct file writes. Removing `_folder.json` preserves the folder when its resulting UID is the same.

### Provisioning write timeout

(13.1.1)

Provisioning sync now lets you configure how long it waits for each individual resource write before timing out.

### Git Sync reconciliation

(13.2.0)

The Resources tab can filter to out-of-sync resources. You can force a full pull when you need to reconcile the entire repository.

### Folderless Git Sync

(13.2.0)

In folderless mode, Git Sync is available when saving an item at the root or creating a folder there.

### Provisioned folder renames during full sync

(2026-09-grafana-grafana-release-notes)

In 13.1.6 and 13.2.2, a full provisioning sync can reconcile renamed folders without hitting a folder UID collision.

### Provisioned folder permissions

(2026-10-grafana-grafana-release-notes)

13.3.0 allows permission updates on provisioned folders.

### Git Sync folder documentation

(2026-10-grafana-grafana-release-notes)

In 13.3.0, a provisioned folder's README can appear as a documentation tab with Mermaid diagrams and links to Grafana pages.

### Git Sync hidden paths

(2026-10-grafana-grafana-release-notes)

13.2.5 and 13.3.0 ignore hidden paths in repository scans and diffs.

### Git Sync root folder preservation

(2026-10-grafana-grafana-release-notes)

Incremental sync preserves the repository root folder in 13.2.5 and 13.3.0.

### Git Sync polling status

(2026-10-grafana-grafana-release-notes)

13.2.4 and 13.3.0 honor the polling interval after checking unchanged refs. Pull status shows the last check time.

### Repository timeouts and branch outages

(2026-11-grafana-grafana-release-notes)

13.2.6 adds provisioning handling for repository build timeouts and branch outages.

### Provisioned folder identity

(2026-11-grafana-grafana-release-notes)

In 13.3.2, creating children under an existing provisioned folder preserves the folder's identity.

## Cloud Migration and GitOps migration

### Cloud Migration default and permissions

(11.5.0)

The Cloud Migration feature toggle is enabled by default. A dedicated RBAC role is available for the migration assistant.

### Cloud Migration resource selection

(12.0.0)

Select which resource types to migrate and sort or filter snapshot results to find errors. The `onPremToCloudMigrations` toggle reached general availability.

### Cloud Migration notification policy dependencies

(12.1.0)

Migrating notification policies also includes the mute timings those policies depend on.

### Cloud Migration configuration

(12.4.0)

The Cloud Migration feature toggle was removed. Use the server configuration setting to disable Cloud Migration.

### Migrate to GitOps

(13.2.0)

The migration wizard lets you choose the target branch and migrate playlists. It exports v0 dashboards as v1 and skips SLO-managed dashboards.

## Enterprise reporting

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
