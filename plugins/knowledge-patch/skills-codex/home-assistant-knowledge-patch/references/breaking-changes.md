# Breaking Changes and Migrations

- [Installation, updates, and access](#installation-updates-and-access)
- [Automation and template migrations](#automation-and-template-migrations)
- [Dashboard, Marketplace, and theme changes](#dashboard-marketplace-and-theme-changes)
- [Assist and conversation changes](#assist-and-conversation-changes)
- [Custom integration and frontend APIs](#custom-integration-and-frontend-apis)
- [Removed integrations](#removed-integrations)
- [Integration setup and compatibility](#integration-setup-and-compatibility)
- [Connectivity and protocol compatibility](#connectivity-and-protocol-compatibility)
- [Device entities, actions, and states](#device-entities-actions-and-states)

## Installation, updates, and access

### Authentication failure notifications
Version boundary: Removed in 2025.4

Integration authentication failures no longer create persistent notifications with `notification_id` set to `config_entry_reconfigure`. Automations triggered by those notifications stop firing for authentication failures.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Core and Supervised installations and 32-bit architectures
Version boundary: Deprecated in 2025.6

The Core and Supervised installation methods and the `i386`, `armhf`, and `armv7` architectures are deprecated. Affected systems get a repair issue with migration guidance after upgrading. Support lasts until 2025.12, when updates and official assistance end, though existing installations can still run.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Core logs on Home Assistant OS
Version boundary: Removed in 2025.11

Home Assistant OS stopped writing the duplicate Core log to the configuration directory. View or download the Core logs in **Settings** > **System** > **Logs**, or run `ha core logs --help` for CLI options.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Container server host setting
Version boundary: Changed in 2026.1.3

The deprecation of `server_host` was reverted for Container installations.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Python runtime upgrade
Version boundary: Changed in 2026.3

Home Assistant runs on Python 3.14. A normal Home Assistant upgrade updates Python automatically on all officially supported installation methods.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Container image compression
Version boundary: Changed in 2026.3

Home Assistant container images now use `zstd` compression. Docker 23.0.0 or later and containerd 1.5.0 or later support it. If you run an older version of either, verify that your runtime supports `zstd` before upgrading.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Local-only user access
Version boundary: Changed in 2026.4.4

Home Assistant validates the `local_only` user restriction during WebSocket authentication and for signed requests.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Supervisor app endpoint access
Version boundary: Changed in Supervisor 2026.03.2

This Supervisor release fixes unintended local-network exposure of unauthenticated app (add-on) endpoints under host networking (CVE-2026-34205).

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Supervisor action failures
Version boundary: Changed in 2026.5

Supervisor integration actions now raise on failure, stopping the calling script or automation. Set `continue_on_error: true` on an action step if the sequence should continue after that action fails.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Default web address on new Home Assistant OS installations
Version boundary: Changed in 2026.8

New Home Assistant OS installations use a default web address that omits `:8123`.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Web server settings and YAML migration
Version boundary: Changed in 2026.8

Manage the port, listening network connection, and trusted proxies in the UI, which imports existing web server YAML on the first startup after upgrading. If new settings fail to apply, Home Assistant falls back immediately, and if they go unconfirmed for five minutes, it restores the prior settings and restarts.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Administrator access for update actions
Version boundary: Changed in 2026.9

Installing, skipping, or clearing a skipped update now requires an administrator account. Automations run without a user context and are unaffected, while scripts inherit the initiating user's context, so start a script that performs these actions as an administrator or trigger it from an automation.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### HTTP TLS profile defaults
Version boundary: Changed in 2026.11

The HTTP integration defaults to **Intermediate v6**. Choose **Modern v6** to accept TLS 1.3 only. A repair offers the current profile when the instance uses an older one.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/>

### Sign-in at non-local IP addresses
Version boundary: Changed in 2026.11

When signing in through a non-local IP address, including public IPs, global IPv6, and Tailscale addresses, the browser URL's scheme, host, and port must match the request as Home Assistant sees it or sign-in fails with **Invalid client id**. Home Assistant uses the forwarded scheme and host when the reverse proxy is configured as trusted in the HTTP integration.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Python dependency installation for standalone Core
Version boundary: Removed in 2026.11

Standalone Core outside a virtual environment no longer installs Python packages into the configuration directory's `deps` folder. Run standalone Core in a virtual environment to install packages there. You can remove `deps` after upgrading.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

## Automation and template migrations

- [Triggers and conditions](automation-templates.md#triggers-and-conditions)
- [Template entities](automation-templates.md#template-entities)

### Automation and script variable scope
Version boundary: Changed in 2025.3

The `wait` variable and variables set via `response_variable` now propagate out of an inner scope even if it contains a `variables` action. A `response_variable` set inside a `parallel` sequence now also propagates to the outer scope.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Required value for number.set_value
Version boundary: Changed in 2025.3.3

The `number.set_value` action now requires `data.value`.

```yaml
actions:
  - action: number.set_value
    target:
      entity_id: number.humidity_target
    data:
      value: 50
```

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Automation and script variable assignment
Version boundary: Changed in 2025.4

An inner `variables` action can update an existing outer-scope variable and creates a previously undefined variable at the top level of the run. Use distinct names where previously isolated scopes reused the same variable name.

```yaml
actions:
  - variables:
      count: 1
  - sequence:
      - variables:
          count: 2
          status: ready
  - action: persistent_notification.create
    data:
      message: "{{ count }} {{ status }}" # 2 ready
```

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Legacy template migration
Version boundary: Changed in 2025.12.2

The patch corrects handling of the legacy `entity_id` field during template migration and fixes support for multiple top-level sections of the Template integration.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Light color-temperature arguments and attributes
Version boundary: Removed in 2026.3

Use `color_temp_kelvin` in action data to set a light's color temperature. The former mired-based `color_temp` argument is no longer supported. For light entity state, replace `color_temp` and `kelvin` with `color_temp_kelvin`, `min_mireds` with `max_color_temp_kelvin`, and `max_mireds` with `min_color_temp_kelvin`.

```yaml
data:
  color_temp_kelvin: 3000
```

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Person and device tracker home triggers and conditions
Version boundary: Removed in 2026.5

Home Assistant removes the Labs triggers `entered_home` and `left_home` and the conditions `is_home` and `is_not_home` from Person and Device Tracker. Until the cross-domain replacements arrive, use regular state triggers and conditions against `home`.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Mismatched entity ID domains
Version boundary: Deprecated in 2026.5

Entity IDs whose prefix differs from their entity's domain are deprecated.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Shorthand template conditions in choose actions
Version boundary: Changed in 2026.5.3

A `choose` branch can use a template directly as its `conditions` value. The patch fixes the failure that could affect all automations when this shorthand was used.

```yaml
actions:
  - choose:
      - conditions: "{{ is_state('sun.sun', 'below_horizon') }}"
        sequence:
          - action: light.turn_on
            target:
              entity_id: light.porch
```

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Legacy template platform syntax
Version boundary: Removed in 2026.6

Move legacy template definitions under the top-level `template:` key. The removal affects `alarm_control_panel`, `binary_sensor`, `cover`, `fan`, `light`, `lock`, `sensor`, `switch`, `vacuum`, and `weather`.

```yaml
template:
  - binary_sensor:
      - name: Porch light on
        state: "{{ is_state('light.porch', 'on') }}"
```

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Purpose-specific automations by default
Version boundary: Changed in 2026.7

Purpose-specific triggers and conditions leave Labs and become the default starting point in the automation editor, with YAML support. Integrations, including custom ones, can supply their own triggers and conditions, and purpose-specific triggers handle `unknown` and `unavailable` in the way appropriate to that trigger.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Purpose-specific trigger and condition keys
Version boundary: Changed in 2026.7

The old keys no longer work. Re-select the affected trigger or condition in the automation or script editor and save, or replace its key in YAML.

- Triggers: `battery.low` → `battery.became_low`, `battery.not_low` → `battery.no_longer_low`, `lawn_mower.docked` → `lawn_mower.returned_to_dock`, `schedule.turned_off` → `schedule.block_ended`, `schedule.turned_on` → `schedule.block_started`, `timer.time_remaining` → `timer.remaining_time_reached`, `update.update_became_available` → `update.became_available`, and `vacuum.docked` → `vacuum.returned_to_dock`.
- Conditions: `climate.target_humidity` → `climate.is_target_humidity` and `climate.target_temperature` → `climate.is_target_temperature`.

```yaml
triggers:
  - trigger: vacuum.returned_to_dock
    target:
      entity_id: vacuum.downstairs
```

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Device tracker battery attributes
Version boundary: Removed in 2026.7

The `battery_level` attribute was removed from iCloud, StarLine, and Tractive device trackers. Use their dedicated battery sensors in automations and scripts.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Vacuum battery property removals
Version boundary: Removed in 2026.8

The `battery_level` vacuum property has been removed from LG ThinQ, Neato, Romy, Shark IQ, SwitchBot Cloud, Template, TP-Link, and Xiaomi Miio. Use the vacuum’s battery sensor in automations, scripts, and dashboards that relied on the property.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Deprecated device config entry attributes in templates
Version boundary: Changed in 2026.10.1

The deprecated device config entry attributes continue to work in templates.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>

### Signed sun and calendar trigger offsets
Version boundary: Changed in 2026.11

For `sun.*`, `calendar.event_started`, and `calendar.event_ended`, a negative `offset` fires before the event and a positive one fires after. Flip the sign in existing YAML that sets `offset` without `offset_type` to preserve the trigger time.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

## Dashboard, Marketplace, and theme changes

### Logbook UI name
Version boundary: Changed in 2025.10

The UI now calls the Logbook **Activity**.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### System and user dashboard defaults
Version boundary: Changed in 2025.12

Set the system-wide default from the dashboard's three-dot menu and use the user profile to override it across that user's devices. Previous per-device dashboard choices revert to the default, so use a separate user profile for a wall tablet that needs its own default.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Built-in Home dashboard and existing Areas dashboards
Version boundary: Changed in 2025.12

Home is now a built-in dashboard listed in dashboard settings and remains hidden by default, and its migration may require re-adding favorites. Existing Areas dashboards continue to work, but you can no longer create them.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Overview dashboard default
Version boundary: Changed in 2026.2

The former Home dashboard is now called **Overview** and is the default for new installations. Existing users who never customized their default view get a suggestion to switch, and **Settings** > **Dashboards** lists the new Overview and offers **Overview (legacy)** under **Create**.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Apps in Settings
Version boundary: Changed in 2026.2

Home Assistant OS add-ons are now called **Apps** and are managed under **Settings** > **Apps**.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Developer tools location
Version boundary: Changed in 2026.2

Open **Developer tools** from **Settings**.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Advanced mode profile setting
Version boundary: Removed in 2026.6

The user profile's **Advanced mode** toggle has been removed. Features previously gated by the toggle are available by default.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Tools menu label
Version boundary: Changed in 2026.8

**Developer Tools** is now labeled **Tools**.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### HACS migration to Marketplace
Version boundary: Changed in 2026.11

The first startup after upgrading automatically migrates HACS projects, custom repositories, and update entities. Existing HACS links open Marketplace, and the standalone HACS installer no longer supports this release.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#thank-you-hacs>

### Alert card colors and visual editor
Version boundary: Changed in 2026.11

The Alert card has a visual editor for alarm control panels, binary sensors, covers, and locks. In a hand-written Alert card, replace `color` with `alert_color`, which defaults to red during alerts and accepts `none`. Use `clear_color` for the non-alert state. The card pulses only during an alert if pulsing is enabled.

```yaml
alert_color: red
clear_color: green
```

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

## Assist and conversation changes

### Expired Home Assistant Cloud subscriptions
Version boundary: Added in 2025.6

The Home Assistant Cloud integration raises a repair issue when your subscription expires.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Alexa Devices speech notifications for WHA devices
Version boundary: Removed in 2025.6.1

The Alexa Devices integration excludes WHA devices from its speak notification entities.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Google Generative AI default model
Version boundary: Changed in 2025.7

Google Generative AI now defaults to Gemini 2.5 Flash.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Punctuation in Assist entity names
Version boundary: Changed in 2025.9.1

The default Assist agent recognizes entity names that contain punctuation.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Stopping covers and valves through Google Assistant
Version boundary: Changed in 2025.12.4

The Google Assistant integration treats a cover or valve as running when its state is assumed or its position is reported, so Google Assistant can stop it.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### LLM tool names in custom prompts
Version boundary: Changed in 2026.9

LLM tool names now start with the domain of the integration that provides them, followed by two underscores. Update literal names in custom prompts, for example from `GetLiveContext` to `homeassistant__GetLiveContext` and from `HassTurnOn` to `intent__HassTurnOn`.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Entity display names and voice aliases
Version boundary: Changed in 2026.11

Dashboard cards, badges, and rows without a name now show the device name followed by the entity name. Rename the device to change its entities' shared prefix, set a card name to override the display, or enable **Main entity of the device** to use the device name and area for its primary entity. The migration carries over user-set names and retains any changed display name as a voice alias and in `friendly_name` until the name is changed. Deprecation of `friendly_name` is planned.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

## Custom integration and frontend APIs

### Theme CSS tokens after Polymer removal
Version boundary: Changed in 2025.5

Home Assistant removes Polymer components and their `--paper-*` CSS variables. Update custom cards and themes to the replacement tokens where available, with new typography tokens in use in parts of the UI in this release.

- Replace `--paper-item-icon-color` with `--state-icon-color` and `--code-font-family` with `--ha-font-family-code`.
- For legacy `display1`, `headline`, `title`, `subhead`, and `body1` typography, use `--ha-font-family-body` and sizes `--ha-font-size-4xl`, `--ha-font-size-2xl`, `--ha-font-size-xl`, `--ha-font-size-l`, and `--ha-font-size-m`, respectively.
- Use `--ha-font-weight-medium` for `title` and `--ha-font-weight-normal` for the other four. Use `--ha-line-height-condensed` for `display1` and `headline`, `--ha-line-height-normal` for the other three, and `--ha-font-smoothing` for their font smoothing tokens.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### FlowResult typed dictionary
Version boundary: Removed in 2025.8

The `FlowResult` typed dictionary drops its `result` key.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Device entry suggested area
Version boundary: Deprecated in 2025.9

The `DeviceEntry.suggested_area` attribute is deprecated and will be removed.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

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

### Temperature interval conversion
Version boundary: Deprecated in 2025.11

`TemperatureConverter.convert_interval` is deprecated.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Update coordinator retriggering
Version boundary: Changed in 2025.11

A custom integration can now retrigger an update through its update coordinator.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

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

### Config entry listeners with flow reload methods
Version boundary: Deprecated in 2026.6

Using a config entry listener together with reloading methods in a config flow is deprecated.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Advanced mode in data entry flows
Version boundary: Deprecated in 2026.6

Use of advanced mode in data entry flows is deprecated.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Zeroconf discovery announcement
Version boundary: Removed in 2026.7

The `_home-assistant._tcp` mDNS announcement omits `requires_api_password`. Third-party discovery clients that read it need to tolerate its absence.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Startup flag for integration triggers
Version boundary: Deprecated in 2026.7

The `home_assistant_start` flag of `async_initialize_triggers` is deprecated.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Base vacuum battery property
Version boundary: Removed in 2026.9

Custom vacuum integrations can no longer report battery level through the base vacuum entity's `battery_level` property. Expose a separate battery sensor.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Configurator integration
Version boundary: Deprecated in 2026.9

The Configurator integration is deprecated for use by custom integrations.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Minimum frontend browser versions
Version boundary: Changed in 2026.11

The frontend requires Chrome 67, Safari 15.4 including iOS and iPadOS 15.4, or Firefox 98 or newer. Fire tablets running Amazon WebView 59 also lose access, including through kiosk browsers that use that WebView.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

## Removed integrations

### Removed integrations
Version boundary: Removed in 2025.1

DTE Energy Bridge, Simulated, and Stookalert are removed. Stookwijzer can provide the same information as Stookalert.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### Oncue by Kohler
Version boundary: Removed in 2025.5

The Oncue by Kohler integration was removed after its companion app was discontinued.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### RTSPtoWebRTC integration
Version boundary: Removed in 2025.6

Home Assistant removes RTSPtoWebRTC. The replacement integration is go2rtc.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### JuiceNet integration
Version boundary: Removed in 2025.7

JuiceNet was removed after its API services shut down.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Uonet+ Vulcan integration
Version boundary: Removed in 2025.9

The Uonet+ Vulcan integration is no longer available. Vulcan changed its API and prohibits access from unofficial software.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Removed integrations
Version boundary: Removed in 2025.11

Vultr, IBM Watson IoT Platform, and Plum Lightpad are no longer available after their upstream APIs or services were shut down.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Removed integrations
Version boundary: Removed in 2025.12

Dominos Pizza and Flick Electric have been removed. Bluetooth Tracker, CUPS, Decora, dlib Face Detect, dlib Face Identify, Eddystone Temperature, GStreamer, Keyboard, LIRC, Pandora, Raspberry Pi Camera, SMS, Snips, and TensorFlow were also removed because they are incompatible with supported installation methods.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Removed integrations
Version boundary: Removed in 2026.4

BMW Connected Drive / Mini Connected, Duke Energy, and Tfiac have been removed. For EU-registered BMW vehicles, a custom integration is available for BMW's CarData API.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### LANnouncer integration
Version boundary: Removed in 2026.5

LANnouncer was deprecated in 2025.10 and has been removed. Switch to another notification integration if you still reference it.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Konnected integration
Version boundary: Removed in 2026.6

The legacy Konnected.io integration was deprecated in 2025.10 and has been removed. To keep using existing Konnected hardware, migrate it by flashing ESPHome firmware.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Gitter and MS Teams integrations
Version boundary: Removed in 2026.7

Use the Matrix integration to connect to Gitter now that the standalone Gitter integration has been removed. The MS Teams integration has been removed following the retirement of Office 365 Connectors.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Permobil and Volvo On Call integrations
Version boundary: Removed in 2026.8

Permobil has no replacement. For supported cars, migrate from Volvo On Call to the Volvo integration.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### VLC integration
Version boundary: Removed in 2026.9

The VLC integration that accessed local audio hardware has been removed. The separate VLC via Telnet integration remains available on any installation method.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Flipr integration removal
Version boundary: Removed in 2026.11

Flipr keeps only a stub that shows configuration alerts. You can remove the integration from your setup.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#farewell-to-the-following>

## Integration setup and compatibility

### Tesla Fleet bundled OAuth credentials
Version boundary: Removed in 2025.1

Tesla Fleet no longer ships included OAuth application credentials. Tesla ended open-source application registrations and is moving to pay-per-use pricing.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### Minimum Zabbix version
Version boundary: Changed in 2025.1

The Zabbix integration now requires Zabbix 5.0 or later.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### SmartThings sign-in and push updates
Version boundary: Changed in 2025.3

Set up SmartThings by signing in with your Samsung account, without creating a developer account or access token. Push updates work without inbound port routing or exposing Home Assistant to the internet.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Home Connect configuration entries
Version boundary: Changed in 2025.3

Home Connect now allows only one configuration entry. Appliances connected to the same Home Connect account share that entry.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Reolink password length
Version boundary: Changed in 2025.4

Reolink passwords are limited to 31 characters. If an existing password exceeds the limit, the integration opens a reauthentication flow asking you to change it.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### La Marzocco gateway firmware compatibility
Version boundary: Changed in 2025.5

The integration now requires gateway firmware v5, which drops local communication. This release lacks steam and coffee boiler temperatures, the shot timer sensor, scale support, the steam temperature number, and the prebrew and preinfusion numbers.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Met Office DataHub migration
Version boundary: Changed in 2025.6

Met Office moves from DataPoint to DataHub. To keep the integration working, subscribe to DataHub's **Global spot dataset** and provide a new API key. The free tier's 360 calls per day are sufficient.

The weather entity's hourly forecast now has one entry per hour. The integration uses a single set of sensors in place of the daily and three-hourly sets, replaces the old visibility sensors with one `visibility` sensor in meters, and drops the `Site ID`, `Site name`, and `Sensor ID` attributes.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Traccar client compatibility
Version boundary: Changed in 2025.6.2

The Traccar integration handles the new JSON payload from Traccar clients.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### UniFi Protect minimum version and API credentials
Version boundary: Changed in 2025.8

UniFi Protect requires version 6.0.0 or later as the integration moves to the Public API. If the configured user has sufficient permissions, the integration attempts to create an API key automatically. If this fails, reauthentication requires re-entering the password and supplying the API key manually.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Husqvarna Automower BLE setup PIN
Version boundary: Changed in 2025.9

Setting up the Husqvarna Automower BLE integration requires the mower’s PIN.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### XMPP servers without TLS
Version boundary: Changed in 2025.9.2

The XMPP integration works with non-TLS servers again.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### SharkIQ authentication
Version boundary: Changed in 2025.9.2

The SharkIQ integration uses an updated authentication method.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Official support for Zabbix 5.0
Version boundary: Removed in 2025.10

Zabbix 5.0 connections can still work. Future integration updates omit compatibility checks for that version.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### London Underground setup
Version boundary: Changed in 2025.11

The London Underground integration can now be set up from the Home Assistant UI.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Minimum Mealie version
Version boundary: Changed in 2025.11

The `mealie` integration requires Mealie 2 or later.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Traccar Server API token
Version boundary: Changed in 2025.11

Existing Traccar Server setups must reauthenticate using an API token. Generate the token in the Traccar server’s user settings, then enter it under **Settings** > **Devices & services** > **Traccar Server** > **Reconfigure**.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Self-hosted Sentry minimum version
Version boundary: Changed in 2026.2

If you use self-hosted Sentry, you must upgrade the Sentry server to 20.6.0 or later before updating Home Assistant because the SDK now uses the `/envelope` endpoint.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Tesla Fleet partner registration regions
Version boundary: Changed in 2026.2.2

Tesla Fleet partner registration uses all regions.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### TP-Link Omada API compatibility
Version boundary: Changed in 2026.3.4

The TP-Link Omada integration accommodates breaking changes in the Omada API.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Nanoleaf Essentials connection compatibility
Version boundary: Changed in 2026.3

Newer Nanoleaf Essentials devices affected by authorization errors can now connect through the Nanoleaf integration.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### pyLoad API compatibility
Version boundary: Removed in 2026.4

The integration drops support for the legacy pyLoad 0.4.x API. Users of the deprecated pyLoad 0.4.x should switch to pyLoad-ng 0.5.0.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Tesla Fleet charge-current and reauthentication scopes
Version boundary: Changed in 2026.4.1

Tesla Fleet refreshes OAuth scopes on reauthentication and corrects scope handling for charge-current control.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### BSB-LAN firmware compatibility
Version boundary: Changed in 2026.7

Devices with firmware that only speaks the version 1 JSON API need firmware that supports version 2. A repair notification flags affected devices.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### AquaLogic and OpenWrt setup
Version boundary: Changed in 2026.8

AquaLogic and OpenWrt (luci) can now be set up from the UI.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Paperless-ngx minimum server version
Version boundary: Changed in 2026.8

Paperless-ngx requires server version 2.19 or later and supports 3.0. Update servers running 2.18 or earlier before upgrading Home Assistant.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### UniFi Protect console versions
Version boundary: Changed in 2026.8

The integration requires UniFi Protect 7.1 or later to set up. UniFi Protect 7.2 or later is required for USL Entry, USL Environmental, and USL GlassBreak sensors.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### UniFi Protect minimum version
Version boundary: Changed in 2026.9

UniFi Protect 7.2.105 or later is required for the integration to set up. Update UniFi Protect on the console and then reload the integration.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### UniFi Protect API-key-only setup
Version boundary: Added in 2026.9

Choose **API key only (limited feature set)** with a UniFi OS Console API key when adding the integration, or switch an existing entry to it. This mode needs no local user account and supports the alarm panel, camera streams and snapshots, and lights, with sensors, switches, events, and media browsing still unavailable.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### SSL option on older FRITZ!Box Tools entries
Version boundary: Changed in 2026.11.3

FRITZ!Box Tools handles older configuration entries that lack the SSL option.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.3>

### FRITZ!Box Tools switch migration
Version boundary: Changed in 2026.11.3

FRITZ!Box Tools avoids duplicate unique IDs when migrating switches.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.3>

### AdGuard Home setup with HTTPS
Version boundary: Changed in 2026.11

If AdGuard Home forces HTTPS, setup fails for an integration configured without SSL. Remove the integration and add it again with SSL enabled.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Bitcoin integration setup
Version boundary: Changed in 2026.11

On the first restart, Home Assistant imports `currency` from `configuration.yaml` into a UI configuration entry and keeps existing sensor names and entity IDs. It creates all 21 sensors because `display_options` is no longer supported.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Integration-specific polling overrides
Version boundary: Removed in 2026.11

Control4, Hive, Keenetic NDMS2 Router, Kraken, Plaato, and Risco ignore previously configured polling intervals and use their defaults. Control4 polls every five seconds. For a different Control4 interval, disable polling in the integration's system options and schedule `homeassistant.update_entity` in an automation.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### iRobot Roomba and Braava connection settings
Version boundary: Removed in 2026.11

The **Continuous** and **Delay** options are gone. Home Assistant always keeps a connection open, so the iRobot app uses the cloud while Home Assistant is connected, even if you previously disabled **Continuous** for local app access.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Tomorrow.io API key and location entries
Version boundary: Changed in 2026.11

Tomorrow.io automatically consolidates locations sharing an API key into one configuration entry, with a subentry and device for each location. Change the nowcast timestep with **Reconfigure** on the location.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Minimum Uptime Kuma version
Version boundary: Changed in 2026.11

Upgrade Uptime Kuma to at least 2.0.0 before upgrading Home Assistant.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

## Connectivity and protocol compatibility

### 1-Wire and RFXtrx counter units
Version boundary: Removed in 2025.1

1-Wire and RFXtrx counters no longer report `count` as their unit of measurement.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### KNX State Updater
Version boundary: Changed in 2025.2

With **State Updater** disabled, KNX reads a `state_address` once when the connection is established. With it enabled, KNX also reads the address if it has received no value for an hour.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### MQTT publish templates
Version boundary: Removed in 2025.2

The `mqtt.publish` action drops `topic_template` and `payload_template`. Use `topic` and `payload` for both literal values and templates in automations and scripts.

```yaml
actions:
  - action: mqtt.publish
    data:
      topic: home/hall/temperature
      payload: "{{ states('sensor.hall_temperature') }}"
```

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### MQTT JSON light color mode
Version boundary: Removed in 2025.3

MQTT JSON lights drop legacy `color_mode` support, which was flagged through Repairs for YAML setups. Discovery still accepts configurations that use the removed parameters and logs a warning.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### EC keys in MQTT client setup
Version boundary: Changed in 2025.4.2

MQTT client setup accepts elliptic curve private keys for client certificates.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### MQTT device discovery with a node ID
Version boundary: Changed in 2025.4.3

MQTT device discovery now works when the discovery topic includes a `node_id` segment.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### FRITZ!SmartHome device registry entries
Version boundary: Changed in 2025.5

The integration merges a physical device's units into one device registry entry. The migration can remove old entries and create new ones, so check device references in automations and scripts.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### HomeKit Bridge names for child accessories
Version boundary: Changed in 2025.5

Names configured in Home Assistant take precedence for fan preset switches, media player source switches, power-strip outlets, and stateless programmable switches for triggers. Change the name in Home Assistant where applicable.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### ZHA event unique IDs
Version boundary: Changed in 2025.5.2

ZHA strips the `_CLIENT` suffix from event `unique_id` values. If an event trigger filters for an ID with that suffix, remove it from the filter.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Z-Wave controller migration and NVM restore
Version boundary: Changed in 2025.5.3

Z-Wave updates the configuration entry's unique ID during a controller migration and after restoring an NVM backup.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Z-Wave Indicator and idle notification entities
Version boundary: Changed in 2025.6.2

Z-Wave Indicator Command Class entities are disabled by default. This patch also disables the Z-Wave idle notification button.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Z-Wave USB migration
Version boundary: Changed in 2025.7.4

The Z-Wave USB migration flow now includes a confirmation step.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Minimum Z-Wave JS server versions
Version boundary: Changed in 2025.8

Z-Wave requires `zwave-js-server` 3.2.1 or later (schema 44). The minimum versions are 0.20.0 for the Z-Wave JS add-on, 4.8.0 for the Z-Wave JS UI add-on, and 10.11.0 for the Z-Wave JS UI Docker container.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Minimum ESPHome version for stable BLE
Version boundary: Changed in 2025.8.3

The minimum ESPHome version for stable BLE support is 2025.8.0.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### 1-Wire raw value attribute
Version boundary: Removed in 2025.9

The 1-Wire integration removes the previously deprecated `raw_value` attribute.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### KNX scene state on bus activation
Version boundary: Changed in 2025.9

KNX scene entities also update their state when a scene is activated externally on the KNX bus.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Matter nitrogen dioxide sensor device class
Version boundary: Removed in 2025.9.2

Matter nitrogen dioxide sensors no longer have a device class.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Supported color modes for on/off MQTT JSON lights
Version boundary: Changed in 2025.9.2

On/off lights using the MQTT JSON schema report the `supported_color_modes` attribute.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### ZHA cover target attributes
Version boundary: Removed in 2025.10

ZHA removed two extra attributes from its cover entities, `target_lift_position` and `target_tilt_position`.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### ESPHome entity ID generation
Version boundary: Changed in 2025.12

Home Assistant now generates ESPHome entity IDs using its standard entity ID rules.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Z-Wave idle notification binary sensor
Version boundary: Changed in 2026.1.1

Z-Wave no longer creates a notification binary sensor for the idle state.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Z-Wave fan speed percentages
Version boundary: Changed in 2026.3

Reported fan speeds can differ slightly after the update. For example, 67% can become 66%. Automations that match exact percentages may need to be updated.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Legacy Z-Wave cover movement states
Version boundary: Changed in 2026.3.3

Z-Wave covers using Multilevel Switch Command Class versions 1 through 3 no longer report moving states.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### MQTT device tracker overrides
Version boundary: Changed in 2026.3.2

MQTT device tracker overrides supplied through JSON state attributes now work without a reset.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### MQTT entity ID configuration
Version boundary: Removed in 2026.4

Use `default_entity_id` in place of the removed `object_id` option to suggest an MQTT entity ID. MQTT discovery continues to process messages that contain `object_id` and ignores that option.

```yaml
mqtt:
  sensor:
    - name: Hall temperature
      state_topic: home/hall/temperature
      default_entity_id: sensor.hall_temperature
```

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Z-Wave Installer panel
Version boundary: Removed in 2026.4

The hidden Z-Wave Installer panel is removed. Use Z-Wave JS UI in the Z-Wave app for the same functionality.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Z-Wave cover movement reporting
Version boundary: Changed in 2026.4.3

Z-Wave uses a cover's current position and capabilities to determine its moving state.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Shared MQTT device discovery options
Version boundary: Changed in 2026.5.2

MQTT device discovery applies the shared QoS and encoding options to discovered entities.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### ZBT-1 and ZBT-2 unique IDs
Version boundary: Changed in 2026.5.2

Home Assistant migrates ZBT-1 and ZBT-2 unique IDs to use the adapter serial number.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### MQTT device reconfiguration
Version boundary: Changed in 2026.5.2

When you reconfigure an MQTT device, the flow recalls the stored device settings from its device subentry.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### ZHA minor-version downgrades
Version boundary: Changed in 2026.5.4

ZHA allows minor-version downgrades that it previously blocked.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Bluetooth scanning default
Version boundary: Changed in 2026.6

The Bluetooth integration defaults to **Auto**, which switches to active scanning only when an integration needs it and on only one scanner at a time. If you have problems after upgrading, open the adapter's **Configure** dialog under **Settings** > **Devices & services** > **Bluetooth** and select **Active**.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### ESPHome and Shelly Bluetooth scanner migration
Version boundary: Changed in 2026.6

ESPHome Bluetooth proxies default to **Auto**, and existing ESPHome proxies and Shelly scanners set to **Active** migrate to **Auto**. ESPHome proxies set to **Passive** keep that setting, and you can change the scanning mode in the device options under **Settings** > **Devices & services**.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Matter device setup
Version boundary: Changed in 2026.6

Matter setup prompts you to name the device and assign an area, and lets you choose what a contact sensor or cover is attached to. On iOS, the pre-filled name and device-class selection require an upcoming app update, and the previous behavior applies until then.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Default Thread 1.4 in OpenThread Border Router
Version boundary: Changed in 2026.6

The OpenThread Border Router app ships Thread 1.4 by default, including OpenThread's built-in mDNS implementation.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### User-disabled MQTT entities
Version boundary: Changed in 2026.6.3

MQTT discovery leaves entities disabled when the user has disabled them.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Z-Wave JS server minimum versions
Version boundary: Changed in 2026.7

Z-Wave JS requires `zwave-js-server` 3.9.0 or newer (schema 49). Use at least version 1.4.0 of the Z-Wave JS app or 11.19.1 of the Z-Wave JS UI Docker container.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### KNX telegram history migration
Version boundary: Changed in 2026.7.1

The patch fixes migration of KNX telegram history from 2026.3 and earlier.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Administrator access for Z-Wave JS lock actions
Version boundary: Changed in 2026.9

The Z-Wave JS lock actions `set_user`, `delete_user`, `delete_all_users`, `set_credential`, `delete_credential`, and `delete_all_credentials` now require an administrator account.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Matter concentration sensor units
Version boundary: Changed in 2026.11

New sensors use their reported unit. Existing sensors retain a convertible display unit and convert the reading, so 189 ppb previously mislabeled as 189 ppm now reads 0.189 ppm. Select the device's unit in entity settings or update automations that compare the value. TVOC sensors reporting µg/m³ or mg/m³ switch to the **Volatile organic compounds** device class, and in **Settings** > **Tools** > **Statistics** you can relabel their old unit without converting it or delete the old statistics.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Matter climate power and mode
Version boundary: Changed in 2026.11

Turning a Matter climate entity on resumes its last supported non-off HVAC mode and also powers on devices with a separate power switch. `climate.turn_on` preserves the active mode on a running device or on a device that retained its mode while powered off.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Matter tilt-only cover actions
Version boundary: Changed in 2026.11

Tilt-only Matter covers now use `cover.open_cover_tilt`, `cover.close_cover_tilt`, `cover.stop_cover_tilt`, and `cover.toggle_cover_tilt`. Update standard cover calls for those entities in automations, scripts, and device actions. Voice commands to open or close them may stop working.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### MQTT device registration requires a unique ID
Version boundary: Changed in 2026.11

An MQTT entity without a `unique_id` ignores its `device` configuration, including a `via_device` reference that previously created a device registry entry. Add a `unique_id` to link an entity to a device.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Xiaomi BLE S400 impedance sensors
Version boundary: Changed in 2026.11

`impedance_low` now reports the actual low-frequency measurement and the new `impedance_high` sensor reports the high-frequency one. The old `impedance` entity stops updating and can be removed.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Minimum Z-Wave JS versions
Version boundary: Changed in 2026.11

Use Z-Wave JS app 1.9.0 or newer, Z-Wave JS UI Docker container 11.24.2 or newer, or `zwave-js-server` 3.11.0 or newer for a self-managed installation.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Z-Wave child devices for labeled endpoints
Version boundary: Changed in 2026.11

Non-root endpoints described as separate parts in the Z-Wave JS device database now get child devices when they have an endpoint label or belong to an endpoint group. Parent device targets still reach those entities. The redundant endpoint-2 slat cover is removed for Fibaro FGR223 and Shelly Qubino Wave Shutter QNSH-001P10.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### ZHA group devices
Version boundary: Changed in 2026.11

ZHA moves group entities from the coordinator to a device named after each group, carrying over entity IDs and custom names and areas. Replace coordinator device targets with the group device or entity, and assign an area to the group device or entity if it previously relied on the coordinator's area.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

## Device entities, actions, and states

### Denon HEOS grouping validation
Version boundary: Changed in 2025.1

Every member passed to a HEOS grouping action must be a valid HEOS player. An unknown or invalid member now causes the action to raise an exception.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### devolo Home Control URL override
Version boundary: Removed in 2025.1

The integration no longer offers the development option to set a custom mydevolo URL.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### HomeWizard Energy water-use unit
Version boundary: Changed in 2025.1

The Water usage sensor changes from `l/min` to `L/min`, so automations, scripts, or templates that rely on the old unit may need updating. Long-term statistics are preserved, and Repairs prompts you to update their unit.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### LIFX action color temperature
Version boundary: Changed in 2025.1

Use `color_temp_kelvin` in LIFX action data. The old `color_temp` and `kelvin` arguments are no longer valid.

```yaml
data:
  color_temp_kelvin: 3000
```

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### UniFi Network Device State values
Version boundary: Changed in 2025.1

Update direct state comparisons in automations, scripts, and templates to the new lowercase values, such as `firmware_mismatch` in place of `Firmware Mismatch`. The affected values are `connected`, `pending`, `firmware_mismatch`, `upgrading`, `provisioning`, `heartbeat_missed`, `adopting`, `deleting`, `inform_error`, `adoption_failed`, `isolated`, and `unknown`.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### Ecovacs vacuum lifespan attributes
Version boundary: Removed in 2025.2

The vacuum entity drops the main brush, side brush, and filter lifespan attributes. Use the dedicated sensor entities for those readings.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Home Connect power entities
Version boundary: Changed in 2025.2

An appliance may lose its power entity if the API does not report its power setting.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### IMGW-PIB flood entities
Version boundary: Removed in 2025.2

IMGW-PIB no longer provides the flood alarm and flood warning binary sensors or the corresponding flood alarm level and flood warning level sensors.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Litter-Robot vacuum attributes
Version boundary: Removed in 2025.2

Litter-Robot vacuum entities drop their extra state attributes. The values were previously moved to sensor entities.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Pentair ScreenLogic state values
Version boundary: Changed in 2025.2

Update references to pH and ORP dosing states to `dosing`, `mixing`, and `monitoring`. For climate `preset_mode`, use `solar`, `solar_preferred`, `heater`, and `dont_change`.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Lutron Caseta Pico Paddle Remote trigger
Version boundary: Removed in 2025.2.1

Lutron Caseta drops the `PaddleSwitchPico` device trigger for the Pico Paddle Remote.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Tuya Water Detector alarm state
Version boundary: Changed in 2025.2.5

The Tuya integration recognizes a Water Detector value of `1` as an alarm state.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### SmartThings renamed entity states
Version boundary: Changed in 2025.3

SmartThings renamed states for dishwasher, oven, washer, and dryer jobs, oven mode, media source and playback, and robot cleaner movement and turbo mode. Automations and other configuration that compare those states may need updating.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Home Connect action keys
Version boundary: Changed in 2025.3

Home Connect actions no longer accept program or option keys absent from the API documentation. To request support for an undocumented key, open an issue or pull request with the required key in `aiohomeconnect`.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### GPSD main sensor attributes
Version boundary: Removed in 2025.3

GPSD removes the deprecated state attributes from its main sensor. Read the dedicated sensors that replaced the attributes in 2024.9.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Proximity distance to the zone boundary
Version boundary: Changed in 2025.3

Proximity now measures distance to the edge of a monitored zone and accounts for its radius. Existing automations based on distance from the center may need new thresholds.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Synology DSM polling interval
Version boundary: Removed in 2025.3

Synology DSM drops its scan interval option and uses the 15-minute default. Use Home Assistant's general custom polling interval configuration if needed.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### TechnoVE status sensor state
Version boundary: Changed in 2025.3

Update references to the TechnoVE status sensor state `high_charge_period` to use `high_tariff_period`.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### SmartThings oven setpoint units
Version boundary: Changed in 2025.3.4

The oven setpoint gained a unit of measurement in 2025.3.3 and follows the SmartThings temperature unit starting in 2025.3.4.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### 17TRACK state attributes
Version boundary: Removed in 2025.5

17TRACK entities drop their previously deprecated state attributes. Update automations and scripts to use the dedicated sensors.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### FRITZ!SmartHome climate attributes
Version boundary: Deprecated in 2025.5

The extra climate state attributes have moved to dedicated entities and are scheduled for removal in 2025.11. Update automations and scripts that read those attributes to use the dedicated sensors.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Generic Thermostat activation thresholds
Version boundary: Changed in 2025.5

Generic Thermostat can turn on its target switch only when the temperature is strictly outside the target range defined by the target temperature and tolerances.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Google Maps Travel Time attributes and polling
Version boundary: Changed in 2025.5

The switch to the Routes API removes the `Destination addresses` and `Origin addresses` state attributes. The sensor now refreshes every 10 minutes.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Network UPS Tools status format
Version boundary: Changed in 2025.5

The status sensor reports the UPS display state. It separates multiple statuses with commas, so parsers that split status values on spaces need updating.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Network UPS Tools scan interval
Version boundary: Removed in 2025.5

The NUT integration's scan interval option is removed. Scans default to every 60 seconds, and you can use Home Assistant's general custom polling interval method to change that.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Opower energy exports and compensation
Version boundary: Changed in 2025.5

If you export energy to the grid, set `Opower {utility name} elec {account number} return` as **Return to grid** on the Energy dashboard. Use the separate `Opower {utility name} elec {account number} compensation` statistic to track what you are paid for those exports.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Overkiz towel dryer modes
Version boundary: Changed in 2025.5

On Atlantic Electrical Towel Dryers, Home Assistant's `auto` HVAC mode now selects Overkiz's `auto` mode. Select `prog` through presets.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Total Connect alarm panel state attributes
Version boundary: Removed in 2025.5

The Total Connect alarm control panel drops its previously deprecated state attributes. Update automations and scripts to use the dedicated sensors.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Rachio calendar event addresses
Version boundary: Removed in 2025.6.2

Rachio calendar events no longer contain address information.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Google Calendar event creation
Version boundary: Removed in 2025.7

The deprecated Google Calendar `add_event` action was removed. Automations and scripts that call it need to use the entity-based `create_event` action instead.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Meater probe cook states
Version boundary: Changed in 2025.7

Update automations and scripts that compare the Meater probe's cook state to use these values.

```text
Not Started        -> not_started
Configured         -> configured
Started            -> started
Ready For Resting  -> ready_for_resting
Resting            -> resting
Slightly Underdone -> slightly_underdone
Finished           -> finished
Slightly Overdone  -> slightly_overdone
OVERCOOK!          -> overcooked
```

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Miele hob plate states
Version boundary: Changed in 2025.7

Update automations, scripts, and templates that compare hob plate states. Numeric states `0` through `18` become `plate_step_0` through `plate_step_18`, `110` and `220` become `plate_step_warm`, and `117`, `118`, and `217` become `plate_step_boost`. These changes require action only where the raw states are used.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Plex client scanning
Version boundary: Removed in 2025.7

The deprecated `plex.scan_for_clients` action was removed. Update automations and scripts to press the **Scan Clients** button entity.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Initial entity IDs
Version boundary: Changed in 2025.7.2

An entity's `object_id` is used as the basis for its `entity_id` when the entity is first added.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Nibe Heat Pump binary coil mappings
Version boundary: Changed in 2025.7.2

The Nibe Heat Pump integration handles binary coils that use non-default mappings.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Telegram Bot webhook secrets
Version boundary: Changed in 2025.7.4

The Telegram Bot integration handles multiple webhook secrets.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Reolink Wi-Fi signal strength units
Version boundary: Changed in 2025.8

The Wi-Fi signal strength sensor can now report any value from −85 to −30 dBm, replacing the 0–4 bar scale. For threshold migration, old values 0, 1, 2, 3, and 4 map roughly to −85, −75, −65, −55, and −45 dBm, respectively.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Media players moving from standby to off
Version boundary: Changed in 2025.8

With the deprecation of media player `standby`, Android Debug Bridge, Apple TV, Cambridge Audio, LOOKin, Mediaroom, Roku, Snapcast, and Sony PlayStation 4 now report `off` in the same situations. Update automations and scripts that match `standby` for these integrations.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Vacuum battery sensor migration
Version boundary: Removed in 2025.8

Ecovacs, Matter, Miele, Roborock, and Tuya vacuum entities drop the battery property and expose a battery level sensor in its place. Update automations, scripts, and cards that read the property to use the sensor.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Husqvarna Automower calendar event summaries
Version boundary: Changed in 2025.8

Husqvarna Automower prefixes calendar event summaries with the device name. This may affect automations that match the previous summary format.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Whirlpool washer and dryer door state
Version boundary: Changed in 2025.8

Washer and dryer door state moves to a dedicated binary sensor, and the main machine state sensor reports only cycle states. Update door-state automations and scripts to use the binary sensor.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### SIA alarm status CF
Version boundary: Changed in 2025.9

SIA alarm status code `CF` (armed with malfunctions) changes from `armed_custom_bypass` to `armed_away`.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### SwitchBot Bluetooth vacuum battery sensor
Version boundary: Removed in 2025.9

SwitchBot Bluetooth replaces the vacuum entity’s battery property with a battery level sensor. Update automations, scripts, and dashboards that read the property to use the sensor.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Tractive switches in energy-saving zones
Version boundary: Changed in 2025.9.2

Tractive switch entities are marked unavailable when the tracker is in an energy-saving zone.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Vodafone Station tracker retention
Version boundary: Changed in 2025.9.2

Vodafone Station preserves `device_tracker` entities that have no associated device.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Home Connect Alarm clock time entity
Version boundary: Removed in 2025.10

The Alarm clock entity was removed from the time platform. Use the number entity for the alarm clock instead.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Shelly Gas and Shelly Air attributes
Version boundary: Removed in 2025.10

For Shelly Gas, migrate from the Gas entity's Detected attribute to the Gas detected entity, and from the Operation entity's Self test attribute to the Self test entity. For Shelly Air, use a template entity if you still need the Operational hours value removed from the Lamp Life entity.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Slide Local inverted cover state
Version boundary: Changed in 2025.10

The **Invert position** option now inverts the reported open or closed state as well as the position. If an automation uses an inverted cover's state, you must update it for the new behavior.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### SmartThings WindFree preset value
Version boundary: Changed in 2025.10

The air conditioner preset value changed from `windFree` to `wind_free`. Update automations that use the old value.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Tibber price intervals and attributes
Version boundary: Changed in 2025.10

Starting October 1, `tibber.get_prices` returns 15-minute electricity prices in place of hourly prices. The `price_level` attribute was removed, and `intraday_price_ranking` now uses a 0-to-1 scale.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### ZhongHong fan-mode values
Version boundary: Changed in 2025.10

ZhongHong climate entities normalize values in the `set_fan_mode` action to lowercase. Update automations that expect uppercase values.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Nord Pool 15-minute price intervals
Version boundary: Changed in 2025.10.1

Nord Pool correctly handles 15-minute price intervals.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### AsusWRT reachability timestamp
Version boundary: Removed in 2025.11

The `asuswrt` device tracker dropped its `last_time_reachable` attribute. Use `last_changed` in automations that referred to it.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### LG webOS TV media player state
Version boundary: Changed in 2025.11

When a powered-off LG webOS TV has no automation trigger to turn it on, its media player state changes from `off` to `unavailable`.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Motion Blinds tilt positions
Version boundary: Changed in 2025.11

Tilt now uses `0` for fully closed and `100` for fully open. Update automations that use `current_tilt_position` by converting old positions with `100 - old`, and swap calls to `open_cover_tilt` and `close_cover_tilt` to preserve their previous effects.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Mobile App custom zone states
Version boundary: Changed in 2025.11

With **Location Sent** set to **Zone Name Only**, the Mobile App tracker and corresponding `person` entity now use the custom zone’s friendly name, as they do with **Exact**. An automation that matched `kids_school` for `zone.kids_school` should match `School` if that is the zone’s friendly name.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Nederlandse Spoorwegen timestamp
Version boundary: Changed in 2025.11

The Nederlandse Spoorwegen entity changed from a string to a timestamp. Update automations and scripts that use its value.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### OralB state and attribute values
Version boundary: Changed in 2025.11

Update automations to use `flight_menu`, `selection_menu`, `final_test`, and `pcb_test` for toothbrush states, and `daily_clean`, `gum_care`, `tongue_cleaning`, `super_sensitive`, and `deep_clean` for brushing modes. Pressure values are `power_button_pressed` and `button_pressed`, and sector values are `no_sector` and `sector_1` through `sector_4`.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Xbox account and activity sensors
Version boundary: Removed in 2025.11

The Xbox integration removed the **Account tier** and **Gold tenure** sensors and the **In party** and **In multiplayer** binary sensors.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Hive alarm control panel
Version boundary: Removed in 2025.12

Hive's alarm control panel entity has been removed because the Hive APIs no longer support its security products.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### UniFi Protect vehicle detection
Version boundary: Changed in 2025.12

Use the **Vehicle Detection Event** entity in place of the removed legacy license plate event sensor. The event fires after a three-second delay for thumbnail and license plate data quality and can provide license plate recognition, vehicle type, color, and confidence scores.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Xbox media-source identifiers
Version boundary: Changed in 2025.12

The Xbox media browser now supports multiple accounts and uses a new media-source identifier format.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Xbox following and follower counts
Version boundary: Changed in 2025.12

Friends are no longer included in the **Following** and **Followers** sensor counts.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Coolmaster medium fan mode
Version boundary: Changed in 2026.1

Coolmaster climate entities use `medium` in place of `med`. Update automations that set or check this fan mode.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Tailscale hairpinning sensor
Version boundary: Removed in 2026.1

The **Supports hairpinning** binary sensor was removed because the Tailscale API no longer tracks the value and always returns null for it.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### UniFi Protect select values
Version boundary: Changed in 2026.1

Update automations, scripts, and templates that check or set UniFi Protect select states to use the new `snake_case` values. Affected selects include chime type, recording mode, infrared mode, status light mode, HDR mode, doorbell text, and LCD message.

- Chime type `Mechanical` and `Digital` become `mechanical` and `digital`.
- Recording mode `Always`, `Detections`, and `Never` become `always`, `detections`, and `never`.
- Infrared mode `Auto`, `On`, and `AutoNoLEDsOn` become `auto`, `on`, and `auto_no_leds_on`.
- Status light mode `On`, `Off`, and `OnWhenDark` become `on`, `off`, and `on_when_dark`.
- HDR mode `Auto`, `On`, and `Off` become `auto`, `on`, and `off`.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Telegram Bot action parameters
Version boundary: Removed in 2026.1

Telegram Bot actions no longer accept undefined parameters. Remove any such parameters from your automations and scripts.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Enphase Envoy battery device class
Version boundary: Changed in 2026.1.1

Some Enphase Envoy battery entities now use the `energy_storage` device class.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Sensor group availability and numeric members
Version boundary: Changed in 2026.2

A sensor group is `unavailable` when every member is unavailable or missing from the state machine. For other groups, the default `ignore_non_numeric: false` calculates the configured aggregate only when every member is present and numeric, and reports `unknown` otherwise.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Tractive activity, calorie, and sleep sensors
Version boundary: Removed in 2026.2

The Tractive API dropped support for the `activity`, `calories burned`, and `sleep` sensors. You must update any automations or scripts that use these entities.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Tuya duplicate HVAC modes
Version boundary: Changed in 2026.2

Tuya now exposes duplicate HVAC modes as presets. Automations and scripts that use those modes may need to switch from `set_hvac_mode` to `set_preset_mode`.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### VeSync sleep preset
Version boundary: Changed in 2026.2

If your automations or scripts use the VeSync preset `advanced_sleep`, you must change them to use `sleep`.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Redundant Tuya climate off preset
Version boundary: Removed in 2026.2.1

Tuya climate entities no longer expose the redundant `off` preset.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### BSB-Lan water heater mode
Version boundary: Changed in 2026.3

The water heater operation mode state changes from `on` to `performance`. Update automations and scripts that use the old state.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Satel Integra startup states
Version boundary: Changed in 2026.3

Binary sensors and switches initially report `unknown` until the alarm panel reports their states. This can be visible on larger installations or slower connections.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Snapcast group entities and actions
Version boundary: Removed in 2026.3

Snapcast group media player entities and Snapcast-specific grouping actions have been removed. Update any automations or scripts that use them.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### StarLine ignition and autostart
Version boundary: Removed in 2026.3

Use the new binary sensors in automations and scripts that read the engine switch's removed `ignition` and `autostart` attributes.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Tado mobile device tracking
Version boundary: Removed in 2026.3

The integration no longer provides mobile devices or their associated device tracker entities.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### WeatherFlow Tempest battery readings
Version boundary: Changed in 2026.3

The WeatherFlow integration now reports battery level as a percentage for Tempest stations.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### LIFX pulse color temperature
Version boundary: Removed in 2026.3

The `lifx.effect_pulse` action requires `color_temp_kelvin` when you set a color temperature. Replace any mired-based `color_temp` argument.

```yaml
action: lifx.effect_pulse
target:
  entity_id: light.living_room
data:
  color_temp_kelvin: 3000
```

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### JVC Projector picture and HDR settings
Version boundary: Changed in 2026.4

Update references to the deprecated Picture Mode and HDR Processing sensors to use `select.jvc_projector_picture_mode` and `select.jvc_projector_hdr_processing`. Home Assistant removes legacy sensors from the registry if they are disabled and unreferenced by automations or scripts, and keeps sensors it detects in use with a Repair issue.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Litter-Robot 4 night-light mode
Version boundary: Removed in 2026.4

The deprecated night-light mode switch is removed for Litter-Robot 4. Update automations and scripts to use the select entity introduced in 2025.10.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Motion Blinds tilt commands
Version boundary: Changed in 2026.4

For tilt-capable devices that do not report their tilt position, tilt open and tilt close now send jog-up and jog-down commands in place of absolute 0° and 180° targets. Automations that relied on absolute movement may need adjustment.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Roth Touchline climate presets
Version boundary: Changed in 2026.4

Update automations and scripts to use `none` for `Normal`, `sleep` for `Night`, `away` for `Holiday`, and `program_1`, `program_2`, and `program_3` for `Pro 1`, `Pro 2`, and `Pro 3`, respectively.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Tuya valve switches
Version boundary: Removed in 2026.4

Tuya drops the deprecated switch entities used to control valves. Update automations and scripts to target the corresponding valve entities.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Transmission port forwarding sensor
Version boundary: Removed in 2026.4.1

The Transmission integration removes its port forward sensor.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Ring doorbell event type
Version boundary: Changed in 2026.5

Update Ring automations that match `ding` to use the standard `ring` event type. The Labs preview's **Doorbell rang** trigger works with doorbell event entities that use this standard.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Duco ventilation sensors
Version boundary: Changed in 2026.5.2

Duco gains target flow level and mode end time sensors, and removes its temperature sensors.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### CalDAV calendar event identifiers
Version boundary: Changed in 2026.5.3

CalDAV populates `uid` and `recurrence_id` in calendar events.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### SleepIQ timer units
Version boundary: Changed in 2026.5.3

SleepIQ treats core climate and foot warmer timer values as minutes.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Overkiz unknown cover state
Version boundary: Changed in 2026.5.1

When an Overkiz cover reports `unknown`, its `is_closed` value is `None`.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Certificate Expiry no-error value
Version boundary: Changed in 2026.6

When there is no error, the Certificate Expiry sensor's `error` attribute is `None`. Replace comparisons with the string `"None"` with the Jinja `is none` test.

```jinja
{{ state_attr('sensor.example_certificate_expiry', 'error') is none }}
```

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### ONVIF continuous PTZ movement
Version boundary: Changed in 2026.6

With `continuous_duration: 0`, `onvif.ptz` skips the automatic Stop command after ContinuousMove, so you can stop the camera with a separate call. Set a positive duration in seconds in the action data if the camera should stop automatically.

```yaml
continuous_duration: 3
```

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### SmartThings media player sources
Version boundary: Changed in 2026.6

SmartThings media players use standardized values in the `source` attribute, including `digital_input` for `D.IN` and `bluetooth` for `BT`. Update automations, dashboards, and templates that compare those values.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Tuya sensor unit precedence
Version boundary: Changed in 2026.6

A unit supplied by the Tuya API takes precedence over Home Assistant's default. If a device reports an invalid or unexpected unit, report the device details and its reported unit.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Velux gateway reboot action
Version boundary: Removed in 2026.6

Replace calls to the deprecated `velux.reboot_gateway` action with the Velux gateway's reboot button entity.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Zinvolt maximum output when unlocked
Version boundary: Changed in 2026.6.2

The maximum output is set to 2 kW when the Zinvolt device is unlocked.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Elk-M1 configurable settings
Version boundary: Changed in 2026.6

Elk-M1 Control exposes dedicated number entities for configurable settings such as timers that were previously shown in a single sensor.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### EcoNet fan mode option type
Version boundary: Changed in 2026.6.4

The EcoNet fan mode select entity's return type changed from integer to string.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Rabbit Air fan preset values
Version boundary: Changed in 2026.7

Use `auto`, `manual`, and `pollen` in automations, scripts, templates, and action calls that used `Auto`, `Manual`, or `Pollen`.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Reolink Duo lens sub-devices
Version boundary: Changed in 2026.7

Duo PoE and Duo WiFi move camera and motion/AI sensor entities with `lens 0` or `lens 1` name suffixes to per-lens sub-devices and drop those suffixes. Update automations that target the parent camera device to target the appropriate lens sub-device.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### HomeKit doorbell event type
Version boundary: Changed in 2026.7.1

The HomeKit Device doorbell event entity uses `ring` as its event type.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### AirNow station radius
Version boundary: Removed in 2026.8

AirNow no longer offers a station radius option because its API no longer uses a distance parameter. Existing entries are updated automatically and the saved radius is discarded.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Gardena Bluetooth valve activation reason
Version boundary: Changed in 2026.8

The valve’s `activation_reason` sensor reports a fixed set of values. Update automations, scripts, and templates that match the old text values.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Ohme energy sensor
Version boundary: Removed in 2026.8

The Ohme energy sensor has been removed. Use an Integration (Riemann sum) helper with a power sensor to estimate charger energy.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### ScreenLogic polling interval
Version boundary: Removed in 2026.8

ScreenLogic now polls at a fixed interval and no longer provides an integration-specific polling interval option. Use Home Assistant’s custom polling setup or call `homeassistant.update_entity` when you need a different update frequency.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### UniFi Protect AI Port
Version boundary: Removed in 2026.8

The upgrade automatically removes AI Port devices and their diagnostic sensors from Home Assistant. The devices can still be configured in UniFi Protect.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### UniFi Protect detection entities
Version boundary: Changed in 2026.8

Detection binary sensors lose the `event_score` attribute, so automations that filter on the score need another condition. Event IDs and detected types are now available on the **Motion detection**, **Smart detection**, and **Sound detection** event entities.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### SmartThings air conditioner setpoint range
Version boundary: Changed in 2026.8.1

SmartThings air conditioners use the cooling setpoint range.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Teslemetry streamed sensor units
Version boundary: Changed in 2026.8.2

Streamed tire pressure and isolation resistance readings are converted to their sensors’ declared units.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Flexit Nordic BACnet fireplace mode
Version boundary: Removed in 2026.9

Replace calls to the removed `switch.<device>_fireplace_mode` entity in automations and scripts with `climate.set_preset_mode` on the Flexit climate entity.

```yaml
action: climate.set_preset_mode
target:
  entity_id: climate.flexit
data:
  preset_mode: fireplace
```

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### OmniLogic polling interval
Version boundary: Removed in 2026.10.1

The OmniLogic integration no longer exposes a user-configurable polling interval.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>

### iCloud completed reminders
Version boundary: Changed in 2026.11

The iCloud integration no longer fetches completed Reminders by default.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Besen pending charge state
Version boundary: Changed in 2026.11

The **Charging status** sensor reports `scheduled` for a pending scheduled start. Update automations, scripts, and templates that used `canceled` to detect that state.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Bluesound grouping actions
Version boundary: Removed in 2026.11

Replace `bluesound.join` and `bluesound.unjoin` with `media_player.join` and `media_player.unjoin` in automations and scripts.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Network device trackers are disabled by default
Version boundary: Changed in 2026.11

Trackers from network-scanning integrations such as FRITZ!Box Tools, UniFi Network, NETGEAR, and Nmap Tracker now always belong to a device, whose name prefixes customized tracker names. Newly discovered trackers are added disabled even when another integration knows their MAC address. The migration preserves existing trackers' enabled or disabled settings.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### DoorBird event payloads
Version boundary: Changed in 2026.11

The `entity_id` in a DoorBird event now points to the last ring image for a doorbell event or the last motion image for a motion event. Other events omit `entity_id`. Update automations that read it to use the corresponding image entity.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### GTFS time-zone offsets
Version boundary: Changed in 2026.11

GTFS now handles the offset between the feed's time zone and Home Assistant's time zone automatically. An existing manual `offset` may overcorrect stop times.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Swedish holidays and Workday
Version boundary: Changed in 2026.11

Swedish Holiday calendars omit ordinary Sundays and still include named Sunday holidays. If you enabled Sunday as a workday and relied on the holiday calendar to exclude it, add Sunday to the excluded days in Workday options.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Evohome reset and override actions
Version boundary: Removed in 2026.11

Use the controller's **Reset** button in place of `evohome.reset_system` and the controller climate entity's **Reset** preset. Use the zone's **Reset** button in place of `evohome.clear_zone_override`.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Nanoleaf touch gesture triggers
Version boundary: Removed in 2026.11

Replace single tap, double tap, and swipe device triggers with the **Touch gesture** event entity. Use an `event.received` trigger on the entity and filter on its `event_type` attribute.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### NINA warning attributes
Version boundary: Removed in 2026.11

Use the dedicated sensors for `headline`, `sender`, `severity`, `sent`, `start`, and `expires`, plus **More information URL** for `web`. Use `nina.get_details` for `description`, `recommended_actions`, and the full `affected_areas` list, or the **Affected areas** sensor for the shortened list.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Rituals Perfume Genie sensor states
Version boundary: Changed in 2026.11

**Fill** is a numeric percentage and is unknown when no measurement is available. Use a numeric comparison in automations or scripts and use the new **Cartridge** binary sensor for cartridge presence, since **Perfume** is now unknown without a cartridge.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### SMTP fails on unreadable attachments
Version boundary: Changed in 2026.11

The SMTP notify action errors and does not send the message if it cannot read an attachment. Check attachment paths or build the list from files that exist when attaching optional files in automations or scripts.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Legacy Telegram notifications
Version boundary: Removed in 2026.11

Add each chat ID as a Telegram Bot subentry and send messages through its notify entity with `notify.send_message`. Use `telegram_bot` actions for photos, documents, or keyboards. Remove `platform: telegram` entries under `notify` in `configuration.yaml`, which otherwise raise a repair.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Tuya child devices and channel names
Version boundary: Changed in 2026.11

Each channel of a multi-channel Tuya device has a **Channel** child device that inherits the parent's area until assigned its own. Targeting the parent still includes the channels' entities. Update consumers of display names or `friendly_name` for changes such as **Socket 1** becoming **Channel 1 Socket**, or **Socket** on a single-channel device.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### UniFi Protect HDR and UP Sense entities
Version boundary: Removed in 2026.11

Use the HDR mode select in place of the old HDR switch. Replace deprecated read-only UP Sense settings with the matching switches or the **Motion sensitivity** number. Repairs identify automation or script references to removed entities, including references to an enabled HDR switch.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Watergate Sonic backflow measurements
Version boundary: Changed in 2026.11

**Water meter volume** and **Water meter duration** now report forward flow, with reverse flow exposed by separate negative volume and duration sensors. At the first update, devices with recorded backflow show a one-time increase equal to the lifetime backflow, which you can correct with **Settings** > **Tools** > **Statistics** > **Adjust a statistic**. Firmware that only reports a differential meter still uses that measurement and has no negative sensors.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Xiaomi Miio actions require explicit targets
Version boundary: Changed in 2026.11

Add an explicit target to the following `xiaomi_miio` actions. Calls without a target fail validation.

- Light: `light_set_scene`, `light_set_delayed_turn_off`, `light_reminder_on`, `light_reminder_off`, `light_night_light_mode_on`, `light_night_light_mode_off`, `light_eyecare_mode_on`, `light_eyecare_mode_off`
- Switch: `switch_set_wifi_led_on`, `switch_set_wifi_led_off`, `switch_set_power_mode`, `switch_set_power_price`
- Fan: `fan_reset_filter`, `fan_set_extra_features`

```yaml
action: xiaomi_miio.fan_reset_filter
target:
  entity_id: fan.air_purifier
```

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>
