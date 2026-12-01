# Dashboards and User Interface

## Activity and synchronized History charts

(2025.10)

Open **Activity** for the timeline previously labeled **Logbook**. In the History panel, zooming one chart now applies the same zoom to the other charts for comparison. [Activity](https://www.home-assistant.io/blog/2025/10/01/release-202510/#other-noteworthy-changes) · [History charts](https://www.home-assistant.io/blog/2025/10/01/release-202510/#sync-zooming-charts-in-the-history-panel)

## Activity card state filter

(2025.12)

Filter the Activity card by state to show only matching events. [Activity card](https://www.home-assistant.io/dashboards/logbook/)

## Activity details and trace links

(2026.9)

Select an Activity row to see the sequence from the initiating event through any automations or scripts to the resulting entity change, with millisecond timestamps. Select a step to open its entity or jump directly to the automation trace. [Activity details](https://www.home-assistant.io/blog/2026/09/02/release-20269/#from-what-changed-to-why-it-changed)

## Activity filter by cause

(2026-11-home-assistant-documentation)

Use **Triggered by** in Activity to filter changes by person, automation or script, or integration. Service accounts count as integrations and entries without a known cause appear under **Other**. [Activity filter](https://www.home-assistant.io/blog/2026/11/04/release-202611/#see-what-triggered-it)

## Activity timeline timestamps and causes

(2026.7)

The Activity timeline groups entries by day and shows the user, automation trigger, or integration behind a change when available. Select a timestamp in a compact view, such as a card or entity dialog, to switch between absolute and relative time. [Activity timeline](https://www.home-assistant.io/blog/2026/07/01/release-20267/#activity-logbook)

## Advanced mode removed

(2026.6)

Features previously gated by the user profile's **Advanced mode** toggle are now available by default. Custom data entry flows that depend on advanced mode should account for its deprecation. [Advanced mode](https://www.home-assistant.io/blog/2026/06/03/release-20266/#other-noteworthy-changes) · [Data entry flows](https://developers.home-assistant.io/blog/2026/05/26/advanced-mode-config-flow-deprecation)

## Alert card colors

(2026-11-home-assistant-documentation)

In a manually configured Alert card, replace `color` with `alert_color` and use `clear_color` for the clear state. Red is the default alert color, `alert_color: none` disables it, and pulsing applies only during an alert. [Alert card migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

```yaml
alert_color: none
clear_color: green
```

## Android widgets and Android Auto favorites

(2025.12)

With the Android Companion app 2025.11 or later, open an entity’s more-info dialog and choose **Add to** to create a widget or add an Android Auto favorite. The choices depend on the entity type. [Android entity shortcuts](https://www.home-assistant.io/blog/2025/12/03/release-202512/#add-entities-to-android-widgets-and-favorites)

## Annual periods in statistics graphs

(2026.3-update-2)

Choose **Year** as the period in the Statistics graph card editor to display annual statistics. [Dashboard changes](https://www.home-assistant.io/blog/2026/03/04/release-20263/#other-noteworthy-changes)

## Area card control migration

(2025.7)

Reconfigure controls on existing Area cards after upgrading. The card now supports compact and detailed layouts in Sections dashboards, lets you choose and reorder controls, and can operate covers. [Area card changes](https://www.home-assistant.io/blog/2025/07/02/release-20257/#redesigned-area-card)

## Area card entity controls

(2026.2)

Select individual entities to show as control buttons on an area card. The card also supports separate tap actions for the card and its image. [Area card controls](https://www.home-assistant.io/blog/2026/02/04/release-20262/#pick-specific-entities-in-your-area-card)

## Automatic dashboard sections

(2026-11-home-assistant-documentation)

Choose **Automatic section** in a Sections view to add common controls, entities from one device, or entities that match selected types and targets. **Convert to manual section** keeps the current cards and stops automatic updates. [2026.11 release notes](https://www.home-assistant.io/blog/2026/11/04/release-202611/)

## Bluetooth connection graph

(2025.6)

Use the graph in the Bluetooth integration to see which devices connect directly and which use a Bluetooth proxy. It also shows in-range devices that Home Assistant has yet to identify. [Bluetooth visualization](https://www.home-assistant.io/blog/2025/06/11/release-20256/#making-sense-of-bluetooth)

## Built-in Areas, Home, and Overview dashboards

(2025.4)

In **Settings > Dashboards > Add Dashboard**, choose **Areas (experimental)** to generate an overview and one page per configured area, with entities grouped by domain. You can show, hide, or reorder areas and entities, and choose the temperature and humidity sensors for each area's badges in its area settings. [Areas dashboard](https://www.home-assistant.io/dashboards/dashboards/#areas-dashboard)

(2025.6)

Find scripts, automations, and scenes in **Actions**, and number and button entities, counters, and timers in **Others**. The former **Entertainment** section is now **Media players**. [Areas dashboard changes](https://www.home-assistant.io/blog/2025/06/11/release-20256/#iterations-of-the-experimental-area-dashboard)

(2025.7)

The experimental Areas dashboard now generates its overview with Area cards. Use the controls on each card to operate room devices from the overview or open the area's detailed view. [Areas dashboard overview](https://www.home-assistant.io/blog/2025/07/02/release-20257/#improving-the-areas-dashboard-overview)

(2025.8)

In the generated Areas dashboard editor, choose whether an area card shows the first camera in the area, the area image, or the area icon. [Area dashboard editor](https://www.home-assistant.io/blog/2025/08/06/release-20258/#area-dashboard-improvements)

(2025.9)

Add a **Home** dashboard manually in **Settings > Dashboards**. It provides light, climate, security, and media summaries, browsing by area, weather and energy cards, and Favorites that can pin any entity at the top. [Home dashboard](https://www.home-assistant.io/blog/2025/09/03/release-20259/#introducing-the-home-dashboard)

(2025.11)

The Home dashboard combines suggestions and favorites and groups areas by floor. Find the dedicated Lights, Climate, and Security dashboards under **Settings > Dashboards**, where they also show devices without an assigned area. [Home dashboard](https://www.home-assistant.io/blog/2025/11/05/release-202511/#the-new-home-dashboard-keeps-getting-smarter)

(2025.12)

The built-in **Home** dashboard appears in the dashboard list and stays hidden by default. Existing **Areas** dashboards still work, but creation is closed. Re-add any favorites that disappear when Home migrates from a strategy to a built-in dashboard. [Built-in dashboards](https://www.home-assistant.io/blog/2025/12/03/release-202512/#experimental-dashboards-have-graduated) · [Favorites migration](https://www.home-assistant.io/blog/2025/12/03/release-202512/#home-dashboard-improvements)

(2026.1)

On mobile, summary cards appear above favorites and areas in the main view. Open the Home dashboard’s **Devices** page to find and control devices without an assigned area. [Mobile navigation](https://www.home-assistant.io/blog/2026/01/07/release-20261/#streamlined-mobile-navigation) · [Devices page](https://www.home-assistant.io/blog/2026/01/07/release-20261/#new-devices-page)

(2026.2)

The former Home dashboard is now called **Overview**, with a default on new installations and a suggestion to switch for existing users who never customized their default view. To build a dashboard using the previous layout, choose **Settings > Dashboards > Create > Overview (legacy)**. [Overview migration](https://www.home-assistant.io/blog/2026/02/04/release-20262/#a-new-way-to-view-your-home)

(2026.2)

Add discovered devices from **For You**, assign unassigned devices to rooms from **Devices**, or use the **Edit** menu on an area page to change its primary temperature or humidity sensor. [Overview controls](https://www.home-assistant.io/blog/2026/02/04/release-20262/#discovered-devices-at-a-glance)

## Card and entity naming

(2025.11)

Where a card offers entity naming options, choose the entity, device, area, or floor name, or combine them. The generated label follows renames, and you can still enter a fixed custom label. [Dashboard entity naming](https://www.home-assistant.io/blog/2025/11/05/release-202511/#naming-entities-on-your-dashboard)

(2026.1)

Set `name` on a `state-badge` element to override the displayed entity name. [State badge](https://www.home-assistant.io/dashboards/picture-elements/#state-badge)

```yaml
type: picture-elements
image: /local/floorplan.png
elements:
  - type: state-badge
    entity: sensor.hall_temperature
    name: Hall temperature
    style:
      top: 50%
      left: 50%
```

(2026-11-home-assistant-documentation)

Cards, badges, and rows without an explicit name now combine the device and entity names, and the old displayed name becomes a voice alias if migration changes it. Use **Main entity of the device** to display the device name for its primary entity or set a name on the card, and replace template reads of the soon-to-be-deprecated `friendly_name` attribute with `entity_name()`, `device_name()`, or `area_name()` as appropriate. [Entity name migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## Card auto height and section spacing

(2026.4)

Enable **Auto height** in a card's layout settings to size it to its contents. Heading cards now use auto height by default, and the default gap between section rows is 24 px, so set `ha-view-sections-row-gap: 8px` in your theme to restore the previous spacing. [Card layout changes](https://www.home-assistant.io/blog/2026/04/01/release-20264/#auto-height-for-cards)

## Card picker favorites

(2026.8)

Star a card in the card picker's **By card** tab to move it to the top of the list. [Card picker favorites](https://www.home-assistant.io/changelogs/#find-your-favorite-cards-faster)

## Card visibility conditions

(2026.5)

In a card's state or numeric state visibility condition, choose **Current entity** to follow the entity configured on the card. Either condition type can check an entity attribute. [Visibility conditions](https://www.home-assistant.io/blog/2026/05/06/release-20265/#other-noteworthy-changes)

## Clock card display

(2025.4)

Add a Clock card to display the time on a dashboard. In the card editor you can choose its size, time zone, whether to display seconds, and a 12- or 24-hour format. [Clock card](https://www.home-assistant.io/dashboards/clock/)

(2025.9)

Choose the analog style in the Clock card editor to display a customizable clock face. [Analog clock](https://www.home-assistant.io/blog/2025/09/03/release-20259/#analog-clock)

(2026.8-2)

Enable the date on a Clock card to display it alongside the time. [Clock card](https://www.home-assistant.io/blog/2026/08/05/release-20268/#other-noteworthy-changes)

## Custom dashboard strategies

(2026.5)

Register a custom dashboard strategy from an integration or frontend module to generate a dashboard for the user's installation. [Strategy registration](https://developers.home-assistant.io/blog/2026/04/21/registering-custom-dashboard-strategies)

## Custom Energy source names

(2026.6)

Set names for grid, solar, battery, gas, and water sources in Energy configuration. The names appear on cards, charts, and statistics. [Energy source names](https://www.home-assistant.io/blog/2026/06/03/release-20266/#a-clearer-view-of-your-homes-energy)

## Dashboard backgrounds

(2025.1)

Background image settings now cover tiling, transparency, size, and alignment. Choose whether the image scrolls with the page or stays fixed.

(2025.11)

Dashboard backgrounds can use images supplied by an integration. [Dashboard backgrounds](https://www.home-assistant.io/blog/2025/11/05/release-202511/#other-noteworthy-changes)

(2026.4)

Enable **Background** in the settings of an individual dashboard section to pick a preset or custom hex color and set its opacity. [Section backgrounds](https://www.home-assistant.io/blog/2026/04/01/release-20264/#background-color-for-your-dashboard-sections)

(2026.9)

Set a dashboard-wide background from the **Background** tab in the dashboard's detail editor. [Dashboard background](https://www.home-assistant.io/blog/2026/09/02/release-20269/#other-noteworthy-changes)

## Dashboard card actions

(2025.4)

Configure hold and double-tap actions through the dashboard card editor.

(2026.2)

Configure tap, hold, and double-tap actions directly on an Entity card. [Card actions](https://www.home-assistant.io/blog/2026/02/04/release-20262/#other-noteworthy-changes)

(2026.4)

Markdown cards now support tap, hold, and double-tap actions, so the card can navigate, open a URL, or call an action. [Dashboard changes](https://www.home-assistant.io/blog/2026/04/01/release-20264/#other-noteworthy-changes)

```yaml
type: markdown
content: Kitchen controls
tap_action:
  action: navigate
  navigation_path: /lovelace/kitchen
```

## Dashboard card suggestions

(2026.6)

**Add card** opens on **By entity**, where selecting an entity shows compatible card configurations with live previews. Open **By card** to choose a card type directly, and add `getEntitySuggestion` to a custom card's `window.customCards` entry to contribute suggestions under **Community**. [Card picker](https://www.home-assistant.io/blog/2026/06/03/release-20266/#a-friendlier-way-to-add-cards-to-your-dashboard) · [Custom card suggestions](https://developers.home-assistant.io/blog/2026/05/27/custom-card-suggestions)

## Dashboard favorite colors and positions

(2026.4)

Add the favorite-colors feature to Tile or Light cards to expose saved light colors and color temperatures. Save cover and valve positions in the entity's more-info dialog, then add them as a card feature, or copy favorites to other entities that support the same modes. [Dashboard favorites](https://www.home-assistant.io/blog/2026/04/01/release-20264/#favorites-on-your-dashboard)

## Dashboard view headers

(2025.3)

Add a Markdown header to a dashboard view, with template support and responsive, left, or center alignment. Badges appear below the text by default and can be moved above it, and Sections views can optionally add extra top margin.

## Data table search

(2025.11-update-2)

Use a data table’s search field to search across multiple columns at once. [Data table search](https://www.home-assistant.io/blog/2025/11/05/release-202511/#other-noteworthy-changes)

## Derived totals in the Energy dashboard

(2026-11-home-assistant-documentation)

When adding home consumption, a solar panel, or an individual device, select a power sensor and save to generate or reuse its derived energy sensor. Gas and water flow-rate sensors can likewise generate total sensors. [2026.11 release notes](https://www.home-assistant.io/blog/2026/11/04/release-202611/)

## Developer Tools and theme locations

(2026.2)

Open **Developer Tools** from **Settings**, where the template editor now previews results inline as you type. Select a theme from **User profile** to apply it across devices signed in as that user. [Developer Tools and template previews](https://www.home-assistant.io/blog/2026/02/04/release-20262/#other-noteworthy-changes) · [Theme settings](https://www.home-assistant.io/blog/2026/02/04/release-20262/#ux-and-visual-upgrades)

## Developer tools States columns

(2026.7-update-2)

Hide the **Device** and **Area** columns from the **States** tab in Developer tools. [States table columns](https://www.home-assistant.io/blog/2026/07/01/release-20267/#other-noteworthy-changes)

## Device and Assist shortcuts

(2025.1)

Press `d` to open the device Quickbar or `a` to open Assist.

## Device firmware column

(2026.6-update-2)

Enable the **Firmware** column in the Devices table options to see installed firmware versions. The column is hidden by default. [Devices table](https://www.home-assistant.io/blog/2026/06/03/release-20266/#other-noteworthy-changes)

## Devices and services on the integration page

(2025.7-update-2)

Open an integration’s page to see the devices and services provided by each configuration entry and which belong to each sub-entry. [Integration page](https://www.home-assistant.io/blog/2025/07/02/release-20257/#integration-page-gets-an-overhaul)

## Distribution card

(2026.2)

Use the **Distribution** card to compare numeric entities that share a domain and device class in a proportional bar, with support for mixing compatible units such as W and kW. Toggle entities in the legend to recalculate the proportions or select a bar segment to open its entity details. [Distribution card](https://www.home-assistant.io/blog/2026/02/04/release-20262/#a-brand-new-card-the-distribution-card)

## Downstream water meters

(2025.12)

Add downstream water meters in the Energy dashboard to break out usage for individual consumers such as irrigation or a pool. Use the water Sankey card to see where measured water is used. [Downstream water meters](https://www.home-assistant.io/blog/2025/12/03/release-202512/#downstream-water-meters)

## Energy chart layouts and period totals

(2025.11)

Use the icon in the top-right of the devices energy graph to switch between bar and pie layouts. Other energy graphs show the total for the date range selected in the dashboard. [Energy dashboard charts](https://www.home-assistant.io/blog/2025/11/05/release-202511/#energy-pie)

## Energy dashboard date picker

(2026.1)

Use the date picker fixed at the bottom of the Energy dashboard to switch periods while keeping a graph in view. [Energy dashboard date picker](https://www.home-assistant.io/blog/2026/01/07/release-20261/#energy-dashboard-date-picker)

## Energy dashboard device hierarchy

(2025.4)

In the energy configuration, assign a device to its upstream meter when the meter already includes that device's consumption. The Energy dashboard uses the parent-child relationship to avoid counting the child's energy twice.

## Energy dashboard device labels

(core-changelogs)

Individual device labels use device names in the graphs, Sankey diagrams, and configuration list, so readings from devices with identically named sensors are distinguishable. [Energy dashboard labels](https://www.home-assistant.io/changelogs/#other-noteworthy-changes)

## Energy dashboard live flow

(2026.3)

The **Now** view shows live power, gas flow, and water flow badges and a Sankey chart for water. The dashboard’s **Energy** tab is now **Electricity**, and energy settings have separate **Electricity**, **Gas**, and **Water** tabs. [Energy dashboard](https://www.home-assistant.io/blog/2026/03/04/release-20263/#energy-dashboard-improvements)

## Energy dashboard power and battery flow

(2025.8)

Use the Energy dashboard’s new Sankey-style view to trace energy from its sources to where it is used. [Energy flow](https://www.home-assistant.io/blog/2025/08/06/release-20258/#energy-flow-on-your-energy-dashboard)

(2025.12)

Configure power sensors alongside energy sensors for each source or device to show instantaneous consumption and export, with graphs of power throughout the day. [Real-time power monitoring](https://www.home-assistant.io/blog/2025/12/03/release-202512/#real-time-power-monitoring)

(2026.2)

The Energy dashboard can use a single inverted-polarity power sensor for the grid or battery. It also accepts separate positive power sensors for grid import and export or for battery charge and discharge. [Energy power sensor formats](https://www.home-assistant.io/blog/2026/02/04/release-20262/#other-noteworthy-changes)

(2026.6)

In **Settings > Dashboards > Energy**, add the battery's percentage state-of-charge sensor to show its current charge on the distribution card's **Battery** node and in a dashboard badge. [Battery state of charge](https://www.home-assistant.io/blog/2026/06/03/release-20266/#a-clearer-view-of-your-homes-energy)

(2026.8)

Set individual battery capacities in the Energy dashboard configuration to weight their contribution to the combined state of charge by size. Without capacity settings, the dashboard uses the arithmetic mean. [Combined battery charge](https://www.home-assistant.io/changelogs/#a-combined-battery-level-you-can-trust)

## Energy dashboard tabs

(2025.12)

The Energy dashboard splits into tabs when water, gas, or power is configured. An energy-only setup keeps the single dashboard. [Energy dashboard layout](https://www.home-assistant.io/blog/2025/12/03/release-202512/#new-energy-layout)

## Entity filters by device metadata

(2026.8-2)

Narrow an entity list by manufacturer, model, or model ID using the entity filter. [Entity filters](https://www.home-assistant.io/blog/2026/08/05/release-20268/#other-noteworthy-changes)

## Entity ID editing

(2026.8)

Edit entity IDs directly in the UI and choose the order of their name components to fit your naming convention. [Entity ID editing](https://www.home-assistant.io/changelogs/#your-entity-ids-your-choice)

## Entity IDs on first addition

(2025.7-update-2)

Starting in 2025.7.2, Home Assistant uses the supplied `object_id` as the basis for the initial `entity_id`. [Initial entity ID generation](https://github.com/home-assistant/core/pull/148484)

## Entity picker context and IDs

(2025.5)

Entity pickers show device and area names and use that context for search. To show entity IDs again, enable **Display entity IDs in picker** in your user profile. [Entity picker](https://www.home-assistant.io/blog/2025/05/07/release-20255/#picking-entities)

## Floor and area ordering

(2025.12)

Use **Settings > Areas, labels & zones > Reorder floors and areas** to drag floors and areas into the order used immediately by all built-in dashboards that show them. [Floor and area ordering](https://www.home-assistant.io/blog/2025/12/03/release-202512/#reorder-areas-and-floors)

## Graph interactions and visual settings

(2025.1)

Hold Ctrl (Command on macOS) and scroll to zoom a chart, then click and drag to pan.

(2025.3)

Use the ellipsis to expand an abbreviated legend, or enable the card option to keep the full legend visible. Double-click the graph to zoom, or hold Ctrl (Command on macOS) and select the range to zoom to.

(2026.6)

Set a color for each entity in History graph and Statistics graph cards through the visual card editor or YAML. [Graph card colors](https://www.home-assistant.io/blog/2026/06/03/release-20266/#other-noteworthy-changes)

(2026.7-update-2)

Open an entity's sub-editor in the Statistics graph card's visual editor to adjust its settings. [Statistics graph editor](https://www.home-assistant.io/blog/2026/07/01/release-20267/#other-noteworthy-changes)

(2026.9)

Tab into a line or bar chart and use the arrow keys to step through data points. A screen reader announces each timestamp and value, and the tone pitch follows the value. Press `H` on the chart to see its shortcuts. [Chart accessibility](https://www.home-assistant.io/blog/2026/09/02/release-20269/#accessibility-for-charts)

## Grouping from the media player card

(2025.6)

Use the media player card to join or leave a group directly from the dashboard when the player supports grouping. [Media player grouping](https://www.home-assistant.io/blog/2025/06/11/release-20256/#joinunjoin-groups-of-media-players)

## Heading card button badges

(2026.2)

Add buttons alongside heading text with an icon, text, or both. Each button can have a custom color, tap, hold, and double-tap actions, and visibility conditions based on entity states. [Heading card badges](https://www.home-assistant.io/blog/2026/02/04/release-20262/#add-buttons-to-your-heading-card)

## Helper deletion from the list

(2025.12-update-2)

Delete helpers directly from the Helpers panel. [Helper management](https://www.home-assistant.io/blog/2025/12/03/release-202512/#other-noteworthy-changes)

## Individual energy device order

(2025.1)

Reorder individual devices in the Energy dashboard settings to control their display order.

## Inline Tile card features

(2025.3)

Choose inline placement in the Tile card editor to put a feature to the right of the icon. Inline placement displays only the first configured feature, so use bottom placement when you need several controls visible.

(2026.9)

With **Feature position** set to **Inline**, the first feature appears beside the entity name and any additional features appear below in two columns. [Inline features](https://www.home-assistant.io/blog/2026/09/02/release-20269/#new-tile-card-features)

## Integration detail search

(2026.5-update-2)

Use the search box on an integration's detail page to find entries and devices by entry title, device name, manufacturer, model, or area. [Integration search](https://www.home-assistant.io/blog/2026/05/06/release-20265/#other-noteworthy-changes)

## Label filtering in configuration tables

(2026.6-update-2)

Filter the Helpers, Automations, Scenes, and Scripts tables by label from their search bars. [Label filters](https://www.home-assistant.io/blog/2026/06/03/release-20266/#other-noteworthy-changes)

## Logbook card targets

(2025.1)

Configure a Logbook card to show events for selected entities, devices, areas, floors, or labels.

## Maintenance dashboard

(2026.5)

The built-in Maintenance dashboard discovers battery entities automatically, groups them by area, and highlights low batteries. [Maintenance dashboard](https://www.home-assistant.io/blog/2026/05/06/release-20265/#stay-on-top-of-your-batteries-with-the-new-maintenance-dashboard)

## Map card visual configuration

(2026.4)

The Map card editor now exposes card-level and per-entity options, including label mode, color, and which attribute to use. [Dashboard changes](https://www.home-assistant.io/blog/2026/04/01/release-20264/#other-noteworthy-changes)

## Map marker clustering

(2025.3)

The Map card groups nearby entity markers and spreads them out as you zoom in. Use the map toggle to temporarily disable clustering.

## Media player libraries in browser search

(2026.9)

Search in the media browser to include libraries exposed by media players, such as Music Assistant, Sonos, Squeezebox, and Jellyfin. [Media browser search](https://www.home-assistant.io/blog/2026/09/02/release-20269/#other-noteworthy-changes)

## Member controls for light and cover groups

(2025.8)

Open a light or cover group’s entity information dialog to control its members individually. The group editor also lets you reorder members. [Member controls](https://www.home-assistant.io/blog/2025/08/06/release-20258/#control-individual-members-of-a-group) · [Group ordering](https://www.home-assistant.io/blog/2025/08/06/release-20258/#other-noteworthy-changes)

## Network graph search

(2026.4-update-2)

Use the search box in the ZHA, Z-Wave, or Bluetooth network visualization to locate a device in the graph. [Network visualization](https://www.home-assistant.io/blog/2026/04/01/release-20264/#other-noteworthy-changes)

## Per-calendar dashboard colors

(2026.2)

Set colors per calendar for display on dashboard calendar cards. Google Calendar supports this feature. [Calendar colors](https://www.home-assistant.io/blog/2026/02/04/release-20262/#other-noteworthy-changes)

## Picker search beyond entities

(2025.6)

The improved search also applies to the area, category, floor, label, user, and device pickers. Device results show the device’s area and integration. [Picker changes](https://www.home-assistant.io/blog/2025/06/11/release-20256/#improving-all-the-pickers)

## Picture Elements tap targets

(2026.8-2)

Taps on the Picture Elements card go to the nearest icon or label. Tapping the text of a label triggers that label's action. [Picture Elements tap handling](https://www.home-assistant.io/blog/2026/08/05/release-20268/#taps-that-land-where-you-mean-them)

## Profile-wide sidebar preferences

(2025.6)

Sidebar order and visibility now follow your user profile across devices. Long-press **Home Assistant** at the top of the sidebar or open the profile’s sidebar settings, then drag entries to reorder them or use the eye icons to hide them. [Sidebar settings](https://www.home-assistant.io/blog/2025/06/11/release-20256/#sidebar-improvements)

## Protocol dashboards in Settings

(2026.1)

Open the protocols section just below the main settings to reach dashboards for Matter, Zigbee, Z-Wave, Thread, Bluetooth, KNX, and Insteon. A shortcut appears once its integration is set up. [Protocol dashboards](https://www.home-assistant.io/blog/2026/01/07/release-20261/#easier-navigation-to-protocol-dashboards)

## Quick search

(2026.2)

Open Quick search with `⌘K` on macOS, `Ctrl+K` on Windows and Linux, or a configured mobile gesture to search navigation, commands, entities, devices, and areas in one panel. The `e`, `d`, and `c` shortcuts open with the Entities, Devices, and Commands filters selected. [Quick search](https://www.home-assistant.io/blog/2026/02/04/release-20262/#quick-search-the-fastest-way-to-anything)

## Related items in device and entity search

(2026.8.0)

Search or open a device or entity to find related scenes, scripts, groups, people associated with person entities, and items that share a label or area. [Related items](https://www.home-assistant.io/blog/2026/08/05/release-20268/#and-a-few-more)

## Restore customizations when re-adding devices and entities

(2025.7)

Home Assistant restores user customizations such as names and settings when a deleted device or entity is added again. [Restored customizations](https://www.home-assistant.io/blog/2025/07/02/release-20257/#other-noteworthy-changes)

## Restoring entity IDs

(2025.6)

Use the reset icon beside the entity ID in the entity settings to restore that entity’s original ID. To reset all IDs for a device, choose **Recreate entity IDs** in its three-dot menu. [Entity ID restoration](https://www.home-assistant.io/blog/2025/06/11/release-20256/#resetrestore-entity-ids)

## Security dashboard activity

(2026.5)

With Logbook enabled, the built-in Security dashboard automatically shows a live 24-hour Activity sidebar on wider screens. It includes activity from security entities and people arriving or leaving. [Security activity](https://www.home-assistant.io/blog/2026/05/06/release-20265/#activity-log-on-the-security-dashboard)

## Security dashboard alerts and favorites

(2026.9)

Edit the built-in Security dashboard to pick which entities can raise an **Alert** or a **Warning**, and which entities to pin in **Favorites**. **Active alerts** appears only while a configured entity needs attention. [Security dashboard](https://www.home-assistant.io/blog/2026/09/02/release-20269/#active-alerts-and-favorites-for-the-security-dashboard)

## Shortcut card and badge

(2026.5)

Add a Shortcut card or badge to navigate to a dashboard, view, area, or device page, open a URL in a new tab, launch Assist, or perform an action. Navigation shortcuts can inherit the destination's title, icon, and color. [Shortcut setup](https://www.home-assistant.io/blog/2026/05/06/release-20265/#introducing-the-shortcut-card)

## Sources pane in History and Activity

(2026.9)

Select floors, areas, devices, or entities and filter them by domain, device class, or integration in **Sources**. Filters are remembered between visits. History requires a target to draw a chart, while Activity also accepts filters on their own. [Sources pane](https://www.home-assistant.io/blog/2026/09/02/release-20269/#a-new-sources-pane-for-history-and-activity)

## Statistics graph link to History

(2026.1)

Select the link in the Statistics graph card header to open History with the same entities and time range already selected. [Statistics graph card](https://www.home-assistant.io/dashboards/statistics-graph/)

## Sticky Sections view footers

(2026.3)

Add a footer card to a Sections view to keep that card at the bottom of the viewport. [Dashboard changes](https://www.home-assistant.io/blog/2026/03/04/release-20263/#other-noteworthy-changes)

## Suggested dashboard controls

(2025.10)

The Home dashboard suggests controls based on prior interactions by hour of day. To add the same suggestions to a manual Sections dashboard, replace the YAML of an entire section with this configuration. [Suggested controls](https://www.home-assistant.io/blog/2025/10/01/release-202510/#dashboards-get-smarter---let-your-home-suggest-what-to-show)

```yaml
strategy:
  type: common-controls
  title: Common controls
```

## System and user default dashboards

(2025.12)

Choose the system default from a dashboard’s menu in **Settings > Dashboards**. Existing per-device defaults reset, and a **User profile** override applies across that user’s devices. Assign a wall tablet its own user if it needs a different default. [Default dashboards](https://www.home-assistant.io/blog/2025/12/03/release-202512/#set-a-system-wide-default-dashboard)

## Thermostat card for water heaters

(2025.10)

Use a `water_heater` entity in a Thermostat card to control it from a dashboard. [Thermostat card](https://www.home-assistant.io/dashboards/thermostat/)

## Tile bar gauge range

(2025.12)

Set `min` and `max` on a Tile card’s bar gauge feature to control the gauge’s displayed range. [Bar gauge options](https://www.home-assistant.io/dashboards/features/#bar-gauge)

```yaml
min: 0
max: 50
```

## Tile card controls

(2025.1)

Add the volume slider feature to a Tile card for a media player entity to adjust its volume directly from the dashboard.

(2025.3)

Add a Switch toggle feature to operate a switch entity directly. For a counter helper, add Counter actions to show increment, decrement, or reset buttons.

(2025.9)

Tile features now include media playback controls, fan direction and oscillation, and valve open/close and position. Add a button with standard or custom text for an automation, script, or button entity, or a date picker for date and datetime entities, including `input_datetime` helpers. [Tile card features](https://www.home-assistant.io/blog/2025/09/03/release-20259/#new-tile-card-features)

(2026.9)

Add **Light effect** to select effects and **Vacuum fan speed** to set fan speed from a tile. **Target humidity** also works with climate entities that support humidity control, using the step size reported by the entity. [Tile card features](https://www.home-assistant.io/blog/2026/09/02/release-20269/#new-tile-card-features)

(2026.5)

Add **Select source** or **Select sound mode** to a media player tile when the player supports them. In the **Playback** feature, choose which controls appear and reorder them. [Media player tile features](https://www.home-assistant.io/blog/2026/05/06/release-20265/#new-tile-card-features-for-media-players)

(2026.6)

**Volume slider** and **Volume buttons** gain mute, and **Playback** can include shuffle, repeat, volume up, volume down, and mute. Filter the **Source** and **Sound mode** dropdowns to the options you want available on the tile. [Media player tile additions](https://www.home-assistant.io/blog/2026/06/03/release-20266/#turning-the-media-player-tile-into-a-real-remote)

## Tile card icon actions

(2025.3-update-2)

A circular background on a Tile card icon indicates that tapping the icon directly performs an action such as toggling a light. [Tile card icon actions](https://www.home-assistant.io/blog/2025/03/05/release-20253/#making-tile-card-interactions-clearer)

## Tile card keyboard navigation

(2025.3-update-2)

Use Tab and Shift+Tab to move keyboard focus through Tile cards. [Tile card keyboard navigation](https://www.home-assistant.io/blog/2025/03/05/release-20253/#tiny-interaction-improvements)

## Tile card trend charts and bar gauges

(2025.9)

Add a trend chart to display an entity’s last 24 hours of history. The bar gauge accepts sensors whose unit of measurement is `%`. [Trend chart](https://www.home-assistant.io/blog/2025/09/03/release-20259/#trend-chart) · [Bar gauge](https://www.home-assistant.io/blog/2025/09/03/release-20259/#bar-gauge)

## Timestamp entity display formats

(2026.7)

Use **Time format** in the visual editor for a timestamp entity on a Tile card, Entities card, or entity badge. Relative timestamps offer short and long formats. [Time formats](https://www.home-assistant.io/blog/2026/07/01/release-20267/#time-format-selection)

## Tools and template editor

(2026.8)

Open **Tools**, the new name for **Developer Tools**, to test templates, inspect states, or reload configuration. The template editor remembers whether you use a side-by-side or stacked split, and you can drag the divider to resize it. [Tools rename](https://www.home-assistant.io/changelogs/#just-tools-no-developer-required) · [Template editor](https://www.home-assistant.io/changelogs/#a-roomier-template-editor)

## Undo and redo in the dashboard editor

(2025.12)

The dashboard editor can undo and redo up to 75 changes. [Dashboard editor](https://www.home-assistant.io/blog/2025/12/03/release-202512/#undo-and-redo-in-the-dashboard-editor)

## Victron solar forecast in the Energy dashboard

(2025.11-update-2)

The Energy dashboard can display today’s solar production forecast from Victron Remote Monitoring. [Victron Remote Monitoring](https://www.home-assistant.io/integrations/victron_remote_monitoring)

## Weather tile forecasts

(2026.6)

Add **Temperature forecast** or **Precipitation forecast** to a weather entity's tile. The editor can pin a supported daily, twice-daily, or hourly resolution and toggle day and hour labels, while the precipitation feature can display probability when the provider supplies only that. [Weather tile features](https://www.home-assistant.io/blog/2026/06/03/release-20266/#your-forecast-right-where-you-check-the-weather)

## Window covers on the Security dashboard

(2026.3-update-2)

The Security dashboard displays automated windows represented by window-type cover entities alongside window and door sensors. [Dashboard changes](https://www.home-assistant.io/blog/2026/03/04/release-20263/#other-noteworthy-changes)

## Wrapping or scrolling dashboard badges

(2025.5)

In the dashboard view header settings, choose whether badges wrap onto another line or scroll horizontally. Wrap remains the default. [Dashboard badge behavior](https://www.home-assistant.io/blog/2025/05/07/release-20255/#badges-on-the-dashboard-can-now-be-wrapped-or-scrolled)
