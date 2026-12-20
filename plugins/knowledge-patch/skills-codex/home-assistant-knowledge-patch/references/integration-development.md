# Custom Integration and Frontend Development

- [Config flows, selectors, and discovery](#config-flows-selectors-and-discovery)
- [Entities, actions, and APIs](#entities-actions-and-apis)
- [Dependencies and runtime](#dependencies-and-runtime)
- [Frontend extensions and themes](#frontend-extensions-and-themes)
- [Custom integration and frontend APIs](breaking-changes.md#custom-integration-and-frontend-apis)

## Config flows, selectors, and discovery

### Integration entry selectors
Version boundary: Changed in 2025.2.2

The config entry selectors for Habitica, Nord Pool, and Transmission now list only entries for the respective integration.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Device selector model ID filter
Version boundary: Added in 2025.4

Blueprint device selectors can filter devices by model ID.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Integration sub-entries
Version boundary: Added in 2025.7

Add a sub-entry on the integration page to reuse its parent configuration entry's credentials, and use that page to see the devices and services belonging to each entry or sub-entry. Anthropic, Google Generative AI, MQTT, Ollama, OpenAI Conversation, and Telegram Bot support sub-entries, including separate AI agents and MQTT devices configured through the UI.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Object selector fields and multiple selections
Version boundary: Added in 2025.7

Object selectors in blueprints and integrations can define fields and allow multiple selections.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Discovery events for immediate setup
Version boundary: Changed in 2025.11.2

A discovery flow skips the discovery event when it creates a configuration entry immediately.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Choose selector
Version boundary: Added in 2026.1

Integration developers can use the choose selector to let users pick among different input types in the UI.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Blueprint WebSocket permissions
Version boundary: Changed in 2026.1.2

Blueprint WebSocket commands now require administrator permissions.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Config entry unique IDs
Version boundary: Changed in 2026.1.3

Config entries are migrated to string unique IDs.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Area selector ordering
Version boundary: Added in 2026.3.2

The area selector supports reordering selected areas.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Dynamic ports for OAuth loopback redirects
Version boundary: Changed in 2026.10.1

OAuth clients can use dynamic ports with registered loopback redirect URIs.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>

### IndieAuth client ID response headers
Version boundary: Changed in 2026.11.3

Home Assistant accepts large response headers when fetching the IndieAuth `client_id`.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.3>

### Conditional configuration fields and blueprint inputs
Version boundary: Added in 2026.11

An integration form field can depend on another field's value. While hidden, it is optional and its value is not saved. Blueprint inputs and whole input groups can also depend on earlier answers.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/>

## Entities, actions, and APIs

### Frozen UnitSystem
Version boundary: Changed in 2025.4

The `UnitSystem` dataclass is now frozen, so custom integrations cannot assign to its fields in place.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Sensor device class and units
Version boundary: Added in 2025.6

Sensors have a reactive energy device class with corresponding units. Energy distance accepts `Wh/km`, concentration accepts `mg/m³`, and gas volume accepts liters.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Trend unique IDs in YAML
Version boundary: Added in 2025.7

Trend sensors configured in YAML can have a unique ID.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### MQTT subscription status callback
Version boundary: Added in 2025.12

Custom integrations can supply a status callback for an MQTT subscription.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Data Update Coordinator retry delays
Version boundary: Added in 2025.12

Custom integrations can use Retry After with the Data Update Coordinator to defer a retry.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Device identification button category
Version boundary: Changed in 2025.12

Device identification buttons are now classified as diagnostic.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Service action description placeholders
Version boundary: Added in 2025.12

Custom integrations can use placeholders in translations of service action descriptions.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Store serialization in a worker thread
Version boundary: Changed in 2025.12

Serializing `Store` data in a worker thread now requires opting in.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### ESPHome action responses
Version boundary: Added in 2026.1

Home Assistant can receive structured JSON from ESPHome device actions using API action responses, introduced in ESPHome 2025.12. Automations can use the returned data to query device information or read sensor values on demand.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Brand images in custom integrations
Version boundary: Added in 2026.3

Custom integrations can ship their own brand images.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Configuration values in schema logs
Version boundary: Changed in 2026.11.2

`empty_config_schema` omits configuration values from its log output.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.2>

## Dependencies and runtime

### hassfest Docker manifest discovery
Version boundary: Changed in 2026.8.2

hassfest limits Docker `manifest.json` discovery to documented locations.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### aiohttp client header limits
Version boundary: Changed in 2026.10.4

The aiohttp client header limits in Home Assistant increase to 64 KiB.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.4>

## Frontend extensions and themes

### Range-based icon translations
Version boundary: Added in 2025.6

Custom integrations can use ranges in their icon translations.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Custom dashboard strategy registration
Version boundary: Added in 2026.5

Register a custom dashboard strategy from a custom integration or a frontend module to generate a dashboard dynamically.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Custom panel safe area
Version boundary: Added in 2026.8.2

Set `handle_safe_area: false` on a `panel_custom` panel to opt out of automatic safe-area handling.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Marketplace card gzip permissions
Version boundary: Changed in 2026.11.3

The gzipped copy of a Marketplace card uses the same file mode as the card.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.3>
