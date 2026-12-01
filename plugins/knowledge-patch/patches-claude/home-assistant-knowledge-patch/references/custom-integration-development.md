# Custom Integration Development

Guidance is grouped by task. Parenthesized labels attribute the source batch; changes from different releases keep their version-specific scope.

## Contents

- [APIs, storage and development tooling](#apis-storage-and-development-tooling)

- [Configuration, discovery and lifecycle](#configuration-discovery-and-lifecycle)

- [Entities, services and presentation](#entities-services-and-presentation)

## APIs, storage and development tooling

### App build migration

(2026.5) App maintainers should migrate their builds to Docker BuildKit. [BuildKit migration](https://developers.home-assistant.io/blog/2026/04/02/builder-migration)

### Backup agent API

(2025.3) If your custom integration implements a backup agent, check it against the updated `BackupAgent` API. [Backup agent API changes](https://developers.home-assistant.io/blog/2025/03/04/backup-agent-api-changes)

### Brand images in custom integrations

(2026.3) Custom integrations can package their own brand images. [Brands proxy API](https://developers.home-assistant.io/blog/2026/02/24/brands-proxy-api)

### CalculatedState field removal

(2025.12) Remove accesses to `CalculatedState.capability_attributes` in custom integrations. [CalculatedState change](https://developers.home-assistant.io/blog/2025/11/10/calculated-state-capability-attributes-removed)

### Custom integration deprecations

(2026.5) The legacy Device Tracker platform API is deprecated. Update custom integrations that assign entity IDs whose domain prefix differs from the entity's actual domain, since those IDs are also deprecated. [Device Tracker API](https://developers.home-assistant.io/blog/2026/04/20/legacy-device-tracker-deprecation) · [Entity ID domains](https://developers.home-assistant.io/blog/2026/04/07/entity-id-mismatched-domain-deprecated)

### Data Update Coordinator retry delays

(2025.12) A custom integration can specify a retry delay for a failed Data Update Coordinator refresh. [Coordinator Retry After](https://developers.home-assistant.io/blog/2025/11/17/retry-after-update-failed)

### Device identification button category

(2025.12) Device identification buttons are now classified as diagnostic entities. [Identification button category](https://developers.home-assistant.io/blog/2025/11/21/identify-buttons-diagnostic-category)

### EDL21 dependency compatibility

(2026-10-home-assistant-core-release-notes) Core 2026.10.3 constrains `bitstring` to versions below 5 because of a `pysml` incompatibility. Respect the `bitstring<5` constraint when managing dependencies for an EDL21 installation. [EDL21 dependency constraint](https://github.com/home-assistant/core/pull/186985)

### HTTP client header limits

(2026-10-home-assistant-core-release-notes) Core 2026.10.4 raises its aiohttp client header limits to 64 KiB. Integrations using that client can accept larger response headers. [HTTP client header limit](https://github.com/home-assistant/core/pull/188329)

### Integration development hooks

(2026.2) The project switched its Git hook runner from `pre-commit` to `prek`. [Hook runner migration](https://developers.home-assistant.io/blog/2026/01/13/replace-pre-commit-with-prek/)

### MQTT subscription status callback

(2025.12) Custom integrations can use a status callback to track MQTT subscription status. [MQTT subscription status](https://developers.home-assistant.io/blog/2025/11/23/mqtt-subscribe-wait)

### OAuth 2.0 token request errors

(2026.3-update-2) Review exception handling around OAuth 2.0 token requests when updating a custom integration for 2026.3. The helper's error handling changed, and the 2026.3.2 changes to August and Yale show how integrations adapted their handlers. [OAuth helper changes](https://developers.home-assistant.io/blog/2026/02/19/oauth-token-request-error-handling) · [August migration](https://github.com/home-assistant/core/pull/165397) · [Yale setup](https://github.com/home-assistant/core/pull/165430)

### Store serialization

(2025.12) Custom integrations must opt in to serializing `Store` data in a worker thread. [Store serialization](https://developers.home-assistant.io/blog/2025/11/25/storage-helper-opt-in-serialize-in-executor)

### String unique IDs for config entries

(2026.1-update-2) Home Assistant 2026.1.3 migrates stored config entry unique IDs to strings. Compare migrated `unique_id` values as strings in custom integrations. [Config entry migration](https://github.com/home-assistant/core/pull/161370)

### Temperature interval conversion deprecation

(2025.11) `TemperatureConverter.convert_interval` is deprecated. [Temperature interval conversion](https://developers.home-assistant.io/blog/2025/11/04/convert-interval-deprecation/)

### Update coordinator retriggering

(2025.11) The update coordinator now supports retriggering a refresh. [Coordinator retriggering](https://developers.home-assistant.io/blog/2025/10/05/coordinator-retrigger)

## Configuration, discovery and lifecycle

### Choose selector

(2026.1) Use the choose selector in an integration to let users pick among different input types. [Choose selector](https://www.home-assistant.io/blog/2026/01/07/release-20261/#other-noteworthy-changes)

### Config entry and flow compatibility

(2025.3) Custom integrations can use config subentries. Check existing integrations for changes to config-entry state transitions and new checks on config flow unique IDs. [Config subentries](https://developers.home-assistant.io/blog/2025/02/16/config-subentries) · [State transitions](https://developers.home-assistant.io/blog/2025/02/19/new-config-entry-states) · [Unique ID checks](https://developers.home-assistant.io/blog/2025/03/01/config-flow-unique-id/)

### Config flow reload listeners

(2026.6) Using a config-entry listener together with config-flow reloading methods is deprecated. [Config flow listener deprecation](https://developers.home-assistant.io/blog/2026/05/07/config-entry-listener-together-with-reloading-methods)

### Config subentry flow API

(2025.4) Review custom integrations that implement `ConfigSubentryFlow` against the API changes in this release. [ConfigSubentryFlow changes](https://developers.home-assistant.io/blog/2025/03/24/config-subentry-flow-changes)

### Custom integration device areas

(2025.9) `DeviceEntry.suggested_area` is deprecated and scheduled for removal. Update custom integrations that read this attribute. [Device registry deprecation](https://developers.home-assistant.io/blog/2025/08/01/suggested-area-removed-from-deviceentry/)

### Custom integration flow results

(2025.8) Update custom integrations that rely on a `result` field on the base `FlowResult` TypedDict. The field has been removed from that type. [FlowResult type change](https://developers.home-assistant.io/blog/2025/07/31/result-removed-from-flowresult/)

### Device tracker location accuracy type

(2025.5) Custom integrations that set location accuracy on `TrackerEntity` should check the changed attribute type. [Device tracker API change](https://developers.home-assistant.io/blog/2025/04/24/device-tracker-accuracy)

### Discovery model imports

(2025.2) The DHCP, SSDP, USB, and Zeroconf `ServiceInfo` models moved. Update imports in custom integrations that use these discovery types. [ServiceInfo migration](https://developers.home-assistant.io/blog/2025/01/15/service-info)

### Docker manifest discovery in hassfest

(2026.8-2) Starting in 2026.8.2, hassfest discovers Docker `manifest.json` files only in documented locations. Move manifests from custom locations if hassfest needs to discover them. [Manifest discovery change](https://github.com/home-assistant/core/pull/178265)

### Labs listener deprecation

(2026.3) The Labs `async_listen` helper is deprecated. Update custom integrations that register Labs listeners using the helper. [Labs migration](https://developers.home-assistant.io/blog/2026/02/16/labs-async-listen-deprecation)

### Target selector device filters

(2025.11) Remove device filters from target selector definitions. [Target selector change](https://developers.home-assistant.io/blog/2025/10/14/device-filter-removed-from-target-selector)

### Trigger initialization flag deprecation

(2026.7) The `home_assistant_start` flag on `async_initialize_triggers` is deprecated for custom integrations. [Trigger initialization deprecation](https://developers.home-assistant.io/blog/2026/06/30/async-initialize-triggers-home-assistant-start-deprecated)

### Webhook helper reconfiguration

(2026.3) Custom integrations that use the webhook helper can now support reconfiguration. [Webhook helper changes](https://developers.home-assistant.io/blog/2026/02/18/reconfiguration-support-for-webhook-helper)

## Entities, services and presentation

### Action description translation placeholders

(2025.12) Service action translations can now use placeholders in descriptions. [Action translation placeholders](https://developers.home-assistant.io/blog/2025/11/27/service-translation-placeholders/)

### BrowseMediaSource domain

(2026.6) Supply `domain` when constructing a `BrowseMediaSource` in a custom integration. [Media source API change](https://developers.home-assistant.io/blog/2026/05/20/browse-media-source-root-class)

### Custom integration service helpers

(2025.10) Passing `hass` to service helpers is deprecated. [Service helper deprecation](https://developers.home-assistant.io/blog/2025/09/22/deprecate-hass-argument-service-helpers)

### Frozen unit systems

(2025.4) `UnitSystem` is now a frozen dataclass. Custom integrations that need different values must create a new unit system instead of assigning to fields. [UnitSystem change](https://developers.home-assistant.io/blog/2025/03/25/frozen-unit-system)

### Icon translation ranges

(2025.6) Custom integrations can use ranges in icon translations to select icons by value. [Range-based icons](https://developers.home-assistant.io/blog/2025/05/22/range-based-icons/)

### Platform entity service registration

(2025.10) Custom integrations can use the updated registration API for platform entity services. [Entity service registration](https://developers.home-assistant.io/blog/2025/09/25/entity-services-api-changes/)

### Service translations in API responses

(2025.11) WebSocket `get_services` and REST `/api/services` no longer return service translations. [Service API change](https://developers.home-assistant.io/blog/2025/10/24/service-web-api-changes)

### Vacuum battery property removal

(2026.9) The base vacuum entity's `battery_level` property has been removed. Publish the reading from a separate battery sensor in custom vacuum integrations. [Vacuum entity change](https://github.com/home-assistant/core/pull/175682)
