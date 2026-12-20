# Custom Integration Development

- [Config flows and registries](#config-flows-and-registries)
- [Integration and entity APIs](#integration-and-entity-apis)
- [Actions events and selectors](#actions-events-and-selectors)
- [Frontend and tooling](#frontend-and-tooling)

## Config flows and registries

### FlowResult typed dictionary
Version boundary: Removed in 2025.8

The `FlowResult` typed dictionary drops its `result` key.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Config entry unique IDs
Version boundary: Changed in 2026.1.3

Config entries are migrated to string unique IDs.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Config entry listeners with flow reload methods
Version boundary: Deprecated in 2026.6

Using a config entry listener together with reloading methods in a config flow is deprecated.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Advanced mode in data entry flows
Version boundary: Deprecated in 2026.6

Use of advanced mode in data entry flows is deprecated.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

## Integration and entity APIs

### Frozen UnitSystem
Version boundary: Changed in 2025.4

The `UnitSystem` dataclass is now frozen, so custom integrations cannot assign to its fields in place.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Device entry suggested area
Version boundary: Deprecated in 2025.9

The `DeviceEntry.suggested_area` attribute is deprecated and will be removed.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Temperature interval conversion
Version boundary: Deprecated in 2025.11

`TemperatureConverter.convert_interval` is deprecated.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Update coordinator retriggering
Version boundary: Changed in 2025.11

A custom integration can now retrigger an update through its update coordinator.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### MQTT subscription status callback
Version boundary: Added in 2025.12

Custom integrations can supply a status callback for an MQTT subscription.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Data Update Coordinator retry delays
Version boundary: Added in 2025.12

Custom integrations can use Retry After with the Data Update Coordinator to defer a retry.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Store serialization in a worker thread
Version boundary: Changed in 2025.12

Serializing `Store` data in a worker thread now requires opting in.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### CalculatedState capability attributes
Version boundary: Removed in 2025.12

The `capability_attributes` field has been removed from `CalculatedState`.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Labs listener deprecation
Version boundary: Deprecated in 2026.3

The Labs `async_listen` helper is deprecated.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Serial library migration
Version boundary: Changed in 2026.5

Home Assistant moved its serial handling from `pyserial` to the async-first `serialx`. Custom integrations that communicate over serial can migrate to `serialx` to support the new connection types, including ESPHome serial proxies.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Legacy device tracker platform API
Version boundary: Deprecated in 2026.5

The legacy platform API for custom integrations that provide device trackers is deprecated.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### BrowseMediaSource domain
Version boundary: Changed in 2026.6

Custom integration code that constructs a `BrowseMediaSource` must supply its domain.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Zeroconf discovery announcement
Version boundary: Removed in 2026.7

The `_home-assistant._tcp` mDNS announcement omits `requires_api_password`. Third-party discovery clients that read it need to tolerate its absence.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Vacuum battery property removals
Version boundary: Removed in 2026.8

The `battery_level` vacuum property has been removed from LG ThinQ, Neato, Romy, Shark IQ, SwitchBot Cloud, Template, TP-Link, and Xiaomi Miio. Use the vacuum’s battery sensor in automations, scripts, and dashboards that relied on the property.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Base vacuum battery property
Version boundary: Removed in 2026.9

Custom vacuum integrations can no longer report battery level through the base vacuum entity's `battery_level` property. Expose a separate battery sensor.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

## Actions events and selectors

### Integration entry selectors
Version boundary: Changed in 2025.2.2

The config entry selectors for Habitica, Nord Pool, and Transmission now list only entries for the respective integration.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Device selector model ID filter
Version boundary: Added in 2025.4

Blueprint device selectors can filter devices by model ID.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Object selector fields and multiple selections
Version boundary: Added in 2025.7

Object selectors in blueprints and integrations can define fields and allow multiple selections.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Service helper hass argument
Version boundary: Deprecated in 2025.10

For custom integrations, the `hass` argument in service helpers is deprecated.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Target selector device filter
Version boundary: Removed in 2025.11

The target selector dropped support for device filters.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Service API translations
Version boundary: Removed in 2025.11

The WebSocket `get_services` command and the REST `/api/services` endpoint dropped service translations from their responses.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Service action description placeholders
Version boundary: Added in 2025.12

Custom integrations can use placeholders in translations of service action descriptions.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Choose selector
Version boundary: Added in 2026.1

Integration developers can use the choose selector to let users pick among different input types in the UI.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Blueprint WebSocket permissions
Version boundary: Changed in 2026.1.2

Blueprint WebSocket commands now require administrator permissions.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Area selector ordering
Version boundary: Added in 2026.3.2

The area selector supports reordering selected areas.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Startup flag for integration triggers
Version boundary: Deprecated in 2026.7

The `home_assistant_start` flag of `async_initialize_triggers` is deprecated.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

## Frontend and tooling

### Theme CSS tokens after Polymer removal
Version boundary: Changed in 2025.5

Home Assistant removes Polymer components and their `--paper-*` CSS variables. Update custom cards and themes to the replacement tokens where available, with new typography tokens in use in parts of the UI in this release.

- Replace `--paper-item-icon-color` with `--state-icon-color` and `--code-font-family` with `--ha-font-family-code`.
- For legacy `display1`, `headline`, `title`, `subhead`, and `body1` typography, use `--ha-font-family-body` and sizes `--ha-font-size-4xl`, `--ha-font-size-2xl`, `--ha-font-size-xl`, `--ha-font-size-l`, and `--ha-font-size-m`, respectively.
- Use `--ha-font-weight-medium` for `title` and `--ha-font-weight-normal` for the other four. Use `--ha-line-height-condensed` for `display1` and `headline`, `--ha-line-height-normal` for the other three, and `--ha-font-smoothing` for their font smoothing tokens.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Range-based icon translations
Version boundary: Added in 2025.6

Custom integrations can use ranges in their icon translations.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Brand images in custom integrations
Version boundary: Added in 2026.3

Custom integrations can ship their own brand images.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Custom dashboard strategy registration
Version boundary: Added in 2026.5

Register a custom dashboard strategy from a custom integration or a frontend module to generate a dashboard dynamically.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Custom panel safe area
Version boundary: Added in 2026.8.2

Set `handle_safe_area: false` on a `panel_custom` panel to opt out of automatic safe-area handling.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### hassfest Docker manifest discovery
Version boundary: Changed in 2026.8.2

hassfest limits Docker `manifest.json` discovery to documented locations.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>
