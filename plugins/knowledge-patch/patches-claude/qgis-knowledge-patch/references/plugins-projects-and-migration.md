# Plugins, projects, and migration

## Plugin compatibility and removed interfaces

### Removal of `supportsQt6` (qgis4-plugin-migration)

QGIS core dropped support for the temporary `supportsQt6=True` field. Remove it from `metadata.txt` and declare compatibility through the version fields.

### QGIS 4 Ready version ranges (qgis4-plugin-migration)

The plugin repository lists a plugin as QGIS 4 Ready when either `qgisMinimumVersion` or `qgisMaximumVersion` is at least `4.0`. Omitting the maximum limits compatibility to the major version line of the minimum, so keep the existing minimum and set an explicit maximum to advertise both QGIS 3 and QGIS 4 support.

```ini
[general]
qgisMinimumVersion=3.22
qgisMaximumVersion=4.99
```

### Plugin upload compatibility report (qgis4-plugin-migration)

On upload, the plugin repository runs `pyqgis4-checker` and reports affected files and lines in the **Qt6 Check** tab. The report is advisory, and a plugin version with an eligible range appears in QGIS 4 Ready after approval.

### Removed Processing widget wrappers (2026-11-qgis-release-notes)

Plugins using the removed deprecated `WidgetWrapper` subclasses must migrate to the C++ Processing GUI API. [QEP 427](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-427-remove-deprecated-processing-gui-api.md)

### DB Manager moved to a separate plugin (2026-11-qgis-release-notes)

Install the **DB Manager Community Edition** plugin to use DB Manager in QGIS 4.4. The former built-in entry directs users to the replacement. [Plugin listing](https://plugins.qgis.org/plugins/db_manager_community)

## Settings, startup, and templates

### QGIS 4 settings and profile migration

QGIS 4 uses a separate settings store (4.0). On first startup, QGIS 4 copies the loaded QGIS 3 profile once, and later changes to each profile are independent. Point automated installers, profile-management scripts, and enterprise deployments at the QGIS 4 settings directory (4.2).

### Welcome page and startup projects (2026-11-qgis-release-notes)

The startup settings control welcome-page visibility independently of opening a project template or reloading the last project.

### Multiple project template directories (2026-11-qgis-release-notes)

Configure multiple project template directories to combine local and shared templates. The welcome page shows them as separate sections, and the template submenu appears once any configured directory contains a template.

### Selecting a qgis_process profile (2026-11-qgis-release-notes)

Use `--profile NAME` to load an existing Desktop profile and `--profiles-path PATH` (or `-S PATH`) to set the parent of `profiles/`, overriding `QGIS_CUSTOM_CONFIG_PATH`. With only a profiles path, QGIS uses the default recorded in that root's `profiles.ini`, and an unknown explicit profile name exits with status 1.

```sh
qgis_process --profiles-path "/srv/qgis config" --profile batch --help
```

## Application integration and project execution

### QGIS application lifecycle calls (3.42)

The running QGIS application blocks `initQgis()` and `exitQgis()` calls. Plugins and console scripts can use the application's existing QGIS session.

### Application themes from plugins (4.0)

Plugins can supply application themes and custom application styles through the plugin API.

### Project trust for embedded Python (4.0)

Use the project trust dialog to preview and control execution of embedded macros, expression functions, actions, and attribute form initialization code. Settings can allow or deny execution by project or path.

## Project display and metadata

### Project scale calculation method (3.44)

Choose the top, middle, bottom, or horizontal average of the map extent, or **Scale at equator** for a degree-based CRS. The project method supplies the default for new layout scale bars and affects `@map_scale`, scale-dependent visibility, and map rendering in Processing and QGIS Server. The equatorial method always uses the equator's latitude.

### Nominatim country filter (3.44)

To restrict results in the Nominatim Geocoder Locator, set the country filter to comma-separated two-letter codes such as `de,fr`.

### Localized project and layer metadata (4.0)

The project translation system can translate supported project and layer metadata values used in layout labels and map decorations.
