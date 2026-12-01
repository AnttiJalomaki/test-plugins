# Dashboards, Cards, and Energy

Guidance is grouped by task. Parenthesized labels attribute the source batch; changes from different releases keep their version-specific scope.

## Contents

- [Cards and controls](#cards-and-controls)

- [Charts, history and activity](#charts-history-and-activity)

- [Dashboards, views and sections](#dashboards-views-and-sections)

- [Energy, power and water](#energy-power-and-water)

- [Navigation, names and interface tools](#navigation-names-and-interface-tools)

## Cards and controls

### Analog clock card

(2025.9) Choose the analog style in the Clock card editor to display a customizable clock face. [Analog clock](https://www.home-assistant.io/blog/2025/09/03/release-20259/#analog-clock)

### Area card control migration

(2025.7) Reconfigure controls on existing Area cards after upgrading. The card now supports compact and detailed layouts in Sections dashboards, lets you choose and reorder controls, and can operate covers. [Area card changes](https://www.home-assistant.io/blog/2025/07/02/release-20257/#redesigned-area-card)

### Area card entity controls

(2026.2) Select individual entities to show as control buttons on an area card. The card also supports separate tap actions for the card and its image. [Area card controls](https://www.home-assistant.io/blog/2026/02/04/release-20262/#pick-specific-entities-in-your-area-card)

### Card auto height and section spacing

(2026.4) Enable **Auto height** in a card's layout settings to size it to its contents. Heading cards now use auto height by default, and the default gap between section rows is 24 px, so set `ha-view-sections-row-gap: 8px` in your theme to restore the previous spacing. [Card layout changes](https://www.home-assistant.io/blog/2026/04/01/release-20264/#auto-height-for-cards)

### Card picker favorites

(2026.8) Star a card in the card picker's **By card** tab to move it to the top of the list. [Card picker favorites](https://www.home-assistant.io/changelogs/#find-your-favorite-cards-faster)

### Card visibility conditions

(2026.5) In a card's state or numeric state visibility condition, choose **Current entity** to follow the entity configured on the card. Either condition type can check an entity attribute. [Visibility conditions](https://www.home-assistant.io/blog/2026/05/06/release-20265/#other-noteworthy-changes)

### Clock card

(2025.4) Add a Clock card to display the time on a dashboard. In the card editor you can choose its size, time zone, whether to display seconds, and a 12- or 24-hour format. [Clock card](https://www.home-assistant.io/dashboards/clock/)

### Contextual names on dashboard cards

(2025.11) Where a card offers entity naming options, choose the entity, device, area, or floor name, or combine them. The generated label follows renames, and you can still enter a fixed custom label. [Dashboard entity naming](https://www.home-assistant.io/blog/2025/11/05/release-202511/#naming-entities-on-your-dashboard)

### Custom theme and card CSS variables

(2025.5) Migrate custom themes and cards off the removed Polymer `--paper-*` tokens. For example, replace `--paper-item-icon-color` with `--state-icon-color`, `--paper-font-title_-_font-size` with `--ha-font-size-xl`, and `--code-font-family` with `--ha-font-family-code`. The release notes list the full mappings and removed tokens. [Theme token migration](https://www.home-assistant.io/blog/2025/05/07/release-20255/#backward-incompatible-changes)

### Dashboard card hold and double-tap actions

(2025.4) Configure hold and double-tap actions through the dashboard card editor.

### Dashboard card suggestions

(2026.6) **Add card** opens on **By entity**, where selecting an entity shows compatible card configurations with live previews. Open **By card** to choose a card type directly, and add `getEntitySuggestion` to a custom card's `window.customCards` entry to contribute suggestions under **Community**. [Card picker](https://www.home-assistant.io/blog/2026/06/03/release-20266/#a-friendlier-way-to-add-cards-to-your-dashboard) · [Custom card suggestions](https://developers.home-assistant.io/blog/2026/05/27/custom-card-suggestions)

### Date on the Clock card

(2026.8-2) Enable the date on a Clock card to display it alongside the time. [Clock card](https://www.home-assistant.io/blog/2026/08/05/release-20268/#other-noteworthy-changes)

### Distribution card

(2026.2) Use the **Distribution** card to compare numeric entities that share a domain and device class in a proportional bar, with support for mixing compatible units such as W and kW. Toggle entities in the legend to recalculate the proportions or select a bar segment to open its entity details. [Distribution card](https://www.home-assistant.io/blog/2026/02/04/release-20262/#a-brand-new-card-the-distribution-card)

### Entity card actions

(2026.2) Configure tap, hold, and double-tap actions directly on an Entity card. [Card actions](https://www.home-assistant.io/blog/2026/02/04/release-20262/#other-noteworthy-changes)

### Grouping from the media player card

(2025.6) Use the media player card to join or leave a group directly from the dashboard when the player supports grouping. [Media player grouping](https://www.home-assistant.io/blog/2025/06/11/release-20256/#joinunjoin-groups-of-media-players)

### Heading card button badges

(2026.2) Add buttons alongside heading text with an icon, text, or both. Each button can have a custom color, tap, hold, and double-tap actions, and visibility conditions based on entity states. [Heading card badges](https://www.home-assistant.io/blog/2026/02/04/release-20262/#add-buttons-to-your-heading-card)

### Inline Tile card features

(2025.3) Choose inline placement in the Tile card editor to put a feature to the right of the icon. Inline placement displays only the first configured feature, so use bottom placement when you need several controls visible.

(2026.9) With **Feature position** set to **Inline**, the first feature appears beside the entity name and any additional features appear below in two columns. [Inline features](https://www.home-assistant.io/blog/2026/09/02/release-20269/#new-tile-card-features)

### Logbook card targets

(2025.1) Configure a Logbook card to show events for selected entities, devices, areas, floors, or labels.

### Map card visual configuration

(2026.4) The Map card editor now exposes card-level and per-entity options, including label mode, color, and which attribute to use. [Dashboard changes](https://www.home-assistant.io/blog/2026/04/01/release-20264/#other-noteworthy-changes)

### Markdown card actions

(2026.4) Markdown cards now support tap, hold, and double-tap actions, so the card can navigate, open a URL, or call an action. [Dashboard changes](https://www.home-assistant.io/blog/2026/04/01/release-20264/#other-noteworthy-changes)

```yaml
type: markdown
content: Kitchen controls
tap_action:
  action: navigate
  navigation_path: /lovelace/kitchen
```

### Media player tile controls

(2026.5) Add **Select source** or **Select sound mode** to a media player tile when the player supports them. In the **Playback** feature, choose which controls appear and reorder them. [Media player tile features](https://www.home-assistant.io/blog/2026/05/06/release-20265/#new-tile-card-features-for-media-players)

### Media player tile controls and filters

(2026.6) **Volume slider** and **Volume buttons** gain mute, and **Playback** can include shuffle, repeat, volume up, volume down, and mute. Filter the **Source** and **Sound mode** dropdowns to the options you want available on the tile. [Media player tile additions](https://www.home-assistant.io/blog/2026/06/03/release-20266/#turning-the-media-player-tile-into-a-real-remote)

### Picture Elements state badge names

(2026.1) Set `name` on a `state-badge` element to override the displayed entity name. [State badge](https://www.home-assistant.io/dashboards/picture-elements/#state-badge)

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

### Picture Elements tap targets

(2026.8-2) Taps on the Picture Elements card go to the nearest icon or label. Tapping the text of a label triggers that label's action. [Picture Elements tap handling](https://www.home-assistant.io/blog/2026/08/05/release-20268/#taps-that-land-where-you-mean-them)

### Shortcut card and badge

(2026.5) Add a Shortcut card or badge to navigate to a dashboard, view, area, or device page, open a URL in a new tab, launch Assist, or perform an action. Navigation shortcuts can inherit the destination's title, icon, and color. [Shortcut setup](https://www.home-assistant.io/blog/2026/05/06/release-20265/#introducing-the-shortcut-card)

### Switch and counter Tile card features

(2025.3) Add a Switch toggle feature to operate a switch entity directly. For a counter helper, add Counter actions to show increment, decrement, or reset buttons.

### Tile bar gauge range

(2025.12) Set `min` and `max` on a Tile card’s bar gauge feature to control the gauge’s displayed range. [Bar gauge options](https://www.home-assistant.io/dashboards/features/#bar-gauge)

```yaml
min: 0
max: 50
```

### Tile card controls

(2025.9) Tile features now include media playback controls, fan direction and oscillation, and valve open/close and position. Add a button with standard or custom text for an automation, script, or button entity, or a date picker for date and datetime entities, including `input_datetime` helpers. [Tile card features](https://www.home-assistant.io/blog/2025/09/03/release-20259/#new-tile-card-features)

(2026.9) Add **Light effect** to select effects and **Vacuum fan speed** to set fan speed from a tile. **Target humidity** also works with climate entities that support humidity control, using the step size reported by the entity. [Tile card features](https://www.home-assistant.io/blog/2026/09/02/release-20269/#new-tile-card-features)

### Tile card icon actions

(2025.3-update-2) A circular background on a Tile card icon indicates that tapping the icon directly performs an action such as toggling a light. [Tile card icon actions](https://www.home-assistant.io/blog/2025/03/05/release-20253/#making-tile-card-interactions-clearer)

### Tile card keyboard navigation

(2025.3-update-2) Use Tab and Shift+Tab to move keyboard focus through Tile cards. [Tile card keyboard navigation](https://www.home-assistant.io/blog/2025/03/05/release-20253/#tiny-interaction-improvements)

### Tile card volume slider

(2025.1) Add the volume slider feature to a Tile card for a media player entity to adjust its volume directly from the dashboard.

### Weather tile forecasts

(2026.6) Add **Temperature forecast** or **Precipitation forecast** to a weather entity's tile. The editor can pin a supported daily, twice-daily, or hourly resolution and toggle day and hour labels, while the precipitation feature can display probability when the provider supplies only that. [Weather tile features](https://www.home-assistant.io/blog/2026/06/03/release-20266/#your-forecast-right-where-you-check-the-weather)

### Wrapping or scrolling dashboard badges

(2025.5) In the dashboard view header settings, choose whether badges wrap onto another line or scroll horizontally. Wrap remains the default. [Dashboard badge behavior](https://www.home-assistant.io/blog/2025/05/07/release-20255/#badges-on-the-dashboard-can-now-be-wrapped-or-scrolled)

## Charts, history and activity

### Activity and synchronized History charts

(2025.10) Open **Activity** for the timeline previously labeled **Logbook**. In the History panel, zooming one chart now applies the same zoom to the other charts for comparison. [Activity](https://www.home-assistant.io/blog/2025/10/01/release-202510/#other-noteworthy-changes) · [History charts](https://www.home-assistant.io/blog/2025/10/01/release-202510/#sync-zooming-charts-in-the-history-panel)

### Activity card state filter

(2025.12) Filter the Activity card by state to show only matching events. [Activity card](https://www.home-assistant.io/dashboards/logbook/)

### Activity details and trace links

(2026.9) Select an Activity row to see the sequence from the initiating event through any automations or scripts to the resulting entity change, with millisecond timestamps. Select a step to open its entity or jump directly to the automation trace. [Activity details](https://www.home-assistant.io/blog/2026/09/02/release-20269/#from-what-changed-to-why-it-changed)

### Activity filter by cause

(2026-11-home-assistant-documentation) Use **Triggered by** in Activity to filter changes by person, automation or script, or integration. Service accounts count as integrations and entries without a known cause appear under **Other**. [Activity filter](https://www.home-assistant.io/blog/2026/11/04/release-202611/#see-what-triggered-it)

### Activity timeline timestamps and causes

(2026.7) The Activity timeline groups entries by day and shows the user, automation trigger, or integration behind a change when available. Select a timestamp in a compact view, such as a card or entity dialog, to switch between absolute and relative time. [Activity timeline](https://www.home-assistant.io/blog/2026/07/01/release-20267/#activity-logbook)

### Annual periods in statistics graphs

(2026.3-update-2) Choose **Year** as the period in the Statistics graph card editor to display annual statistics. [Dashboard changes](https://www.home-assistant.io/blog/2026/03/04/release-20263/#other-noteworthy-changes)

### Chart zoom and pan

(2025.1) Hold Ctrl (Command on macOS) and scroll to zoom a chart, then click and drag to pan.

### Graph card entity colors

(2026.6) Set a color for each entity in History graph and Statistics graph cards through the visual card editor or YAML. [Graph card colors](https://www.home-assistant.io/blog/2026/06/03/release-20266/#other-noteworthy-changes)

### Graph legend and zoom controls

(2025.3) Use the ellipsis to expand an abbreviated legend, or enable the card option to keep the full legend visible. Double-click the graph to zoom, or hold Ctrl (Command on macOS) and select the range to zoom to.

### Keyboard and audio navigation for charts

(2026.9) Tab into a line or bar chart and use the arrow keys to step through data points. A screen reader announces each timestamp and value, and the tone pitch follows the value. Press `H` on the chart to see its shortcuts. [Chart accessibility](https://www.home-assistant.io/blog/2026/09/02/release-20269/#accessibility-for-charts)

### Network graph search

(2026.4-update-2) Use the search box in the ZHA, Z-Wave, or Bluetooth network visualization to locate a device in the graph. [Network visualization](https://www.home-assistant.io/blog/2026/04/01/release-20264/#other-noteworthy-changes)

### Security dashboard activity

(2026.5) With Logbook enabled, the built-in Security dashboard automatically shows a live 24-hour Activity sidebar on wider screens. It includes activity from security entities and people arriving or leaving. [Security activity](https://www.home-assistant.io/blog/2026/05/06/release-20265/#activity-log-on-the-security-dashboard)

### Sources pane in History and Activity

(2026.9) Select floors, areas, devices, or entities and filter them by domain, device class, or integration in **Sources**. Filters are remembered between visits. History requires a target to draw a chart, while Activity also accepts filters on their own. [Sources pane](https://www.home-assistant.io/blog/2026/09/02/release-20269/#a-new-sources-pane-for-history-and-activity)

### Statistics graph link to History

(2026.1) Select the link in the Statistics graph card header to open History with the same entities and time range already selected. [Statistics graph card](https://www.home-assistant.io/dashboards/statistics-graph/)

### Statistics graph per-entity editor

(2026.7-update-2) Open an entity's sub-editor in the Statistics graph card's visual editor to adjust its settings. [Statistics graph editor](https://www.home-assistant.io/blog/2026/07/01/release-20267/#other-noteworthy-changes)

### Tile card trend charts and bar gauges

(2025.9) Add a trend chart to display an entity’s last 24 hours of history. The bar gauge accepts sensors whose unit of measurement is `%`. [Trend chart](https://www.home-assistant.io/blog/2025/09/03/release-20259/#trend-chart) · [Bar gauge](https://www.home-assistant.io/blog/2025/09/03/release-20259/#bar-gauge)

## Dashboards, views and sections

### Area dashboard previews

(2025.8) In the generated Areas dashboard editor, choose whether an area card shows the first camera in the area, the area image, or the area icon. [Area dashboard editor](https://www.home-assistant.io/blog/2025/08/06/release-20258/#area-dashboard-improvements)

### Automatic dashboard sections

(2026-11-home-assistant-documentation) Choose **Automatic section** in a Sections view to add common controls, entities from one device, or entities that match selected types and targets. **Convert to manual section** keeps the current cards and stops automatic updates. [2026.11 release notes](https://www.home-assistant.io/blog/2026/11/04/release-202611/)

### Built-in Home dashboard migration

(2025.12) The built-in **Home** dashboard appears in the dashboard list and stays hidden by default. Existing **Areas** dashboards still work, but creation is closed. Re-add any favorites that disappear when Home migrates from a strategy to a built-in dashboard. [Built-in dashboards](https://www.home-assistant.io/blog/2025/12/03/release-202512/#experimental-dashboards-have-graduated) · [Favorites migration](https://www.home-assistant.io/blog/2025/12/03/release-202512/#home-dashboard-improvements)

### Controls on the Areas dashboard overview

(2025.7) The experimental Areas dashboard now generates its overview with Area cards. Use the controls on each card to operate room devices from the overview or open the area's detailed view. [Areas dashboard overview](https://www.home-assistant.io/blog/2025/07/02/release-20257/#improving-the-areas-dashboard-overview)

### Custom dashboard strategies

(2026.5) Register a custom dashboard strategy from an integration or frontend module to generate a dashboard for the user's installation. [Strategy registration](https://developers.home-assistant.io/blog/2026/04/21/registering-custom-dashboard-strategies)

### Dashboard background controls

(2025.1) Background image settings now cover tiling, transparency, size, and alignment. Choose whether the image scrolls with the page or stays fixed.

### Dashboard background editor

(2026.9) Set a dashboard-wide background from the **Background** tab in the dashboard's detail editor. [Dashboard background](https://www.home-assistant.io/blog/2026/09/02/release-20269/#other-noteworthy-changes)

### Dashboard favorite colors and positions

(2026.4) Add the favorite-colors feature to Tile or Light cards to expose saved light colors and color temperatures. Save cover and valve positions in the entity's more-info dialog, then add them as a card feature, or copy favorites to other entities that support the same modes. [Dashboard favorites](https://www.home-assistant.io/blog/2026/04/01/release-20264/#favorites-on-your-dashboard)

### Dashboard view headers

(2025.3) Add a Markdown header to a dashboard view, with template support and responsive, left, or center alignment. Badges appear below the text by default and can be moved above it, and Sections views can optionally add extra top margin.

### Experimental Areas dashboard

(2025.4) In **Settings > Dashboards > Add Dashboard**, choose **Areas (experimental)** to generate an overview and one page per configured area, with entities grouped by domain. You can show, hide, or reorder areas and entities, and choose the temperature and humidity sensors for each area's badges in its area settings. [Areas dashboard](https://www.home-assistant.io/dashboards/dashboards/#areas-dashboard)

### Experimental Areas dashboard sections

(2025.6) Find scripts, automations, and scenes in **Actions**, and number and button entities, counters, and timers in **Others**. The former **Entertainment** section is now **Media players**. [Areas dashboard changes](https://www.home-assistant.io/blog/2025/06/11/release-20256/#iterations-of-the-experimental-area-dashboard)

### Experimental Home dashboard

(2025.9) Add a **Home** dashboard manually in **Settings > Dashboards**. It provides light, climate, security, and media summaries, browsing by area, weather and energy cards, and Favorites that can pin any entity at the top. [Home dashboard](https://www.home-assistant.io/blog/2025/09/03/release-20259/#introducing-the-home-dashboard)

### Floor and area ordering

(2025.12) Use **Settings > Areas, labels & zones > Reorder floors and areas** to drag floors and areas into the order used immediately by all built-in dashboards that show them. [Floor and area ordering](https://www.home-assistant.io/blog/2025/12/03/release-202512/#reorder-areas-and-floors)

### Home dashboard navigation

(2026.1) On mobile, summary cards appear above favorites and areas in the main view. Open the Home dashboard’s **Devices** page to find and control devices without an assigned area. [Mobile navigation](https://www.home-assistant.io/blog/2026/01/07/release-20261/#streamlined-mobile-navigation) · [Devices page](https://www.home-assistant.io/blog/2026/01/07/release-20261/#new-devices-page)

### Home dashboard organization

(2025.11) The Home dashboard combines suggestions and favorites and groups areas by floor. Find the dedicated Lights, Climate, and Security dashboards under **Settings > Dashboards**, where they also show devices without an assigned area. [Home dashboard](https://www.home-assistant.io/blog/2025/11/05/release-202511/#the-new-home-dashboard-keeps-getting-smarter)

### Integration images as dashboard backgrounds

(2025.11) Dashboard backgrounds can use images supplied by an integration. [Dashboard backgrounds](https://www.home-assistant.io/blog/2025/11/05/release-202511/#other-noteworthy-changes)

### Maintenance dashboard

(2026.5) The built-in Maintenance dashboard discovers battery entities automatically, groups them by area, and highlights low batteries. [Maintenance dashboard](https://www.home-assistant.io/blog/2026/05/06/release-20265/#stay-on-top-of-your-batteries-with-the-new-maintenance-dashboard)

### Overview replaces Home as the built-in dashboard name

(2026.2) The former Home dashboard is now called **Overview**, with a default on new installations and a suggestion to switch for existing users who never customized their default view. To build a dashboard using the previous layout, choose **Settings > Dashboards > Create > Overview (legacy)**. [Overview migration](https://www.home-assistant.io/blog/2026/02/04/release-20262/#a-new-way-to-view-your-home)

### Per-calendar dashboard colors

(2026.2) Set colors per calendar for display on dashboard calendar cards. Google Calendar supports this feature. [Calendar colors](https://www.home-assistant.io/blog/2026/02/04/release-20262/#other-noteworthy-changes)

### Section background colors

(2026.4) Enable **Background** in the settings of an individual dashboard section to pick a preset or custom hex color and set its opacity. [Section backgrounds](https://www.home-assistant.io/blog/2026/04/01/release-20264/#background-color-for-your-dashboard-sections)

### Security dashboard alerts and favorites

(2026.9) Edit the built-in Security dashboard to pick which entities can raise an **Alert** or a **Warning**, and which entities to pin in **Favorites**. **Active alerts** appears only while a configured entity needs attention. [Security dashboard](https://www.home-assistant.io/blog/2026/09/02/release-20269/#active-alerts-and-favorites-for-the-security-dashboard)

### Sticky Sections view footers

(2026.3) Add a footer card to a Sections view to keep that card at the bottom of the viewport. [Dashboard changes](https://www.home-assistant.io/blog/2026/03/04/release-20263/#other-noteworthy-changes)

### Suggested dashboard controls

(2025.10) The Home dashboard suggests controls based on prior interactions by hour of day. To add the same suggestions to a manual Sections dashboard, replace the YAML of an entire section with this configuration. [Suggested controls](https://www.home-assistant.io/blog/2025/10/01/release-202510/#dashboards-get-smarter---let-your-home-suggest-what-to-show)

```yaml
strategy:
  type: common-controls
  title: Common controls
```

### System and user default dashboards

(2025.12) Choose the system default from a dashboard’s menu in **Settings > Dashboards**. Existing per-device defaults reset, and a **User profile** override applies across that user’s devices. Assign a wall tablet its own user if it needs a different default. [Default dashboards](https://www.home-assistant.io/blog/2025/12/03/release-202512/#set-a-system-wide-default-dashboard)

### Undo and redo in the dashboard editor

(2025.12) The dashboard editor can undo and redo up to 75 changes. [Dashboard editor](https://www.home-assistant.io/blog/2025/12/03/release-202512/#undo-and-redo-in-the-dashboard-editor)

### Window covers on the Security dashboard

(2026.3-update-2) The Security dashboard displays automated windows represented by window-type cover entities alongside window and door sensors. [Dashboard changes](https://www.home-assistant.io/blog/2026/03/04/release-20263/#other-noteworthy-changes)

## Energy, power and water

### Battery charge on the Energy dashboard

(2026.6) In **Settings > Dashboards > Energy**, add the battery's percentage state-of-charge sensor to show its current charge on the distribution card's **Battery** node and in a dashboard badge. [Battery state of charge](https://www.home-assistant.io/blog/2026/06/03/release-20266/#a-clearer-view-of-your-homes-energy)

### Built-in Energy flow diagram

(2025.8) Use the Energy dashboard’s new Sankey-style view to trace energy from its sources to where it is used. [Energy flow](https://www.home-assistant.io/blog/2025/08/06/release-20258/#energy-flow-on-your-energy-dashboard)

### Capacity-weighted battery charge

(2026.8) Set individual battery capacities in the Energy dashboard configuration to weight their contribution to the combined state of charge by size. Without capacity settings, the dashboard uses the arithmetic mean. [Combined battery charge](https://www.home-assistant.io/changelogs/#a-combined-battery-level-you-can-trust)

### Custom Energy source names

(2026.6) Set names for grid, solar, battery, gas, and water sources in Energy configuration. The names appear on cards, charts, and statistics. [Energy source names](https://www.home-assistant.io/blog/2026/06/03/release-20266/#a-clearer-view-of-your-homes-energy)

### Derived totals in the Energy dashboard

(2026-11-home-assistant-documentation) When adding home consumption, a solar panel, or an individual device, select a power sensor and save to generate or reuse its derived energy sensor. Gas and water flow-rate sensors can likewise generate total sensors. [2026.11 release notes](https://www.home-assistant.io/blog/2026/11/04/release-202611/)

### Downstream water meters

(2025.12) Add downstream water meters in the Energy dashboard to break out usage for individual consumers such as irrigation or a pool. Use the water Sankey card to see where measured water is used. [Downstream water meters](https://www.home-assistant.io/blog/2025/12/03/release-202512/#downstream-water-meters)

### Energy chart layouts and period totals

(2025.11) Use the icon in the top-right of the devices energy graph to switch between bar and pie layouts. Other energy graphs show the total for the date range selected in the dashboard. [Energy dashboard charts](https://www.home-assistant.io/blog/2025/11/05/release-202511/#energy-pie)

### Energy dashboard date picker

(2026.1) Use the date picker fixed at the bottom of the Energy dashboard to switch periods while keeping a graph in view. [Energy dashboard date picker](https://www.home-assistant.io/blog/2026/01/07/release-20261/#energy-dashboard-date-picker)

### Energy dashboard device hierarchy

(2025.4) In the energy configuration, assign a device to its upstream meter when the meter already includes that device's consumption. The Energy dashboard uses the parent-child relationship to avoid counting the child's energy twice.

### Energy dashboard device labels

(core-changelogs) Individual device labels use device names in the graphs, Sankey diagrams, and configuration list, so readings from devices with identically named sensors are distinguishable. [Energy dashboard labels](https://www.home-assistant.io/changelogs/#other-noteworthy-changes)

### Energy dashboard live flow

(2026.3) The **Now** view shows live power, gas flow, and water flow badges and a Sankey chart for water. The dashboard’s **Energy** tab is now **Electricity**, and energy settings have separate **Electricity**, **Gas**, and **Water** tabs. [Energy dashboard](https://www.home-assistant.io/blog/2026/03/04/release-20263/#energy-dashboard-improvements)

### Energy dashboard tabs

(2025.12) The Energy dashboard splits into tabs when water, gas, or power is configured. An energy-only setup keeps the single dashboard. [Energy dashboard layout](https://www.home-assistant.io/blog/2025/12/03/release-202512/#new-energy-layout)

### Grid and battery power sensor polarity

(2026.2) The Energy dashboard can use a single inverted-polarity power sensor for the grid or battery. It also accepts separate positive power sensors for grid import and export or for battery charge and discharge. [Energy power sensor formats](https://www.home-assistant.io/blog/2026/02/04/release-20262/#other-noteworthy-changes)

### Individual energy device order

(2025.1) Reorder individual devices in the Energy dashboard settings to control their display order.

### Real-time power in the Energy dashboard

(2025.12) Configure power sensors alongside energy sensors for each source or device to show instantaneous consumption and export, with graphs of power throughout the day. [Real-time power monitoring](https://www.home-assistant.io/blog/2025/12/03/release-202512/#real-time-power-monitoring)

### Thermostat card for water heaters

(2025.10) Use a `water_heater` entity in a Thermostat card to control it from a dashboard. [Thermostat card](https://www.home-assistant.io/dashboards/thermostat/)

### Victron solar forecast in the Energy dashboard

(2025.11-update-2) The Energy dashboard can display today’s solar production forecast from Victron Remote Monitoring. [Victron Remote Monitoring](https://www.home-assistant.io/integrations/victron_remote_monitoring)

## Navigation, names and interface tools

### Android widgets and Android Auto favorites

(2025.12) With the Android Companion app 2025.11 or later, open an entity’s more-info dialog and choose **Add to** to create a widget or add an Android Auto favorite. The choices depend on the entity type. [Android entity shortcuts](https://www.home-assistant.io/blog/2025/12/03/release-202512/#add-entities-to-android-widgets-and-favorites)

### Collection image helper

(2026.9) Use a folder from a media source to create an image entity that picks a random picture from the folder. Use the entity on a dashboard or as a view background. [Collection image](https://www.home-assistant.io/integrations/collection_image)

### Custom panel safe area

(2026.8) Starting in 2026.8.2, set `handle_safe_area: false` on a custom panel if the panel handles safe-area insets itself. [Custom panel option](https://github.com/home-assistant/core/pull/178598)

```yaml
panel_custom:
  - name: my-panel
    url_path: my-panel
    module_url: /local/my-panel.js
    handle_safe_area: false
```

### Data table search

(2025.11-update-2) Use a data table’s search field to search across multiple columns at once. [Data table search](https://www.home-assistant.io/blog/2025/11/05/release-202511/#other-noteworthy-changes)

### Device and area management from Overview

(2026.2) Add discovered devices from **For You**, assign unassigned devices to rooms from **Devices**, or use the **Edit** menu on an area page to change its primary temperature or humidity sensor. [Overview controls](https://www.home-assistant.io/blog/2026/02/04/release-20262/#discovered-devices-at-a-glance)

### Device firmware column

(2026.6-update-2) Enable the **Firmware** column in the Devices table options to see installed firmware versions. The column is hidden by default. [Devices table](https://www.home-assistant.io/blog/2026/06/03/release-20266/#other-noteworthy-changes)

### Devices and services on the integration page

(2025.7-update-2) Open an integration’s page to see the devices and services provided by each configuration entry and which belong to each sub-entry. [Integration page](https://www.home-assistant.io/blog/2025/07/02/release-20257/#integration-page-gets-an-overhaul)

### Entity filters by device metadata

(2026.8-2) Narrow an entity list by manufacturer, model, or model ID using the entity filter. [Entity filters](https://www.home-assistant.io/blog/2026/08/05/release-20268/#other-noteworthy-changes)

### Entity picker context and IDs

(2025.5) Entity pickers show device and area names and use that context for search. To show entity IDs again, enable **Display entity IDs in picker** in your user profile. [Entity picker](https://www.home-assistant.io/blog/2025/05/07/release-20255/#picking-entities)

### Full-screen YAML and template editing

(2025.7) Use the maximize button in the upper-right corner of a code editor to enter or exit full-screen mode. This works throughout the UI, including automation, script, and template editors. [Full-screen editors](https://www.home-assistant.io/blog/2025/07/02/release-20257/#full-screen-code-editors)

### Integration detail search

(2026.5-update-2) Use the search box on an integration's detail page to find entries and devices by entry title, device name, manufacturer, model, or area. [Integration search](https://www.home-assistant.io/blog/2026/05/06/release-20265/#other-noteworthy-changes)

### Live condition testing inside actions

(2026.7) Live condition results now cover conditions nested inside actions, and the dashboard visibility editor shows its condition indicator on mobile. [Live condition testing](https://www.home-assistant.io/blog/2026/07/01/release-20267/#other-noteworthy-changes)

### Map marker clustering

(2025.3) The Map card groups nearby entity markers and spreads them out as you zoom in. Use the map toggle to temporarily disable clustering.

### Member controls for light and cover groups

(2025.8) Open a light or cover group’s entity information dialog to control its members individually. The group editor also lets you reorder members. [Member controls](https://www.home-assistant.io/blog/2025/08/06/release-20258/#control-individual-members-of-a-group) · [Group ordering](https://www.home-assistant.io/blog/2025/08/06/release-20258/#other-noteworthy-changes)

### Picker search beyond entities

(2025.6) The improved search also applies to the area, category, floor, label, user, and device pickers. Device results show the device’s area and integration. [Picker changes](https://www.home-assistant.io/blog/2025/06/11/release-20256/#improving-all-the-pickers)

### Profile-wide sidebar preferences

(2025.6) Sidebar order and visibility now follow your user profile across devices. Long-press **Home Assistant** at the top of the sidebar or open the profile’s sidebar settings, then drag entries to reorder them or use the eye icons to hide them. [Sidebar settings](https://www.home-assistant.io/blog/2025/06/11/release-20256/#sidebar-improvements)

### Related items in device and entity search

(2026.8.0) Search or open a device or entity to find related scenes, scripts, groups, people associated with person entities, and items that share a label or area. [Related items](https://www.home-assistant.io/blog/2026/08/05/release-20268/#and-a-few-more)

### Timestamp entity display formats

(2026.7) Use **Time format** in the visual editor for a timestamp entity on a Tile card, Entities card, or entity badge. Relative timestamps offer short and long formats. [Time formats](https://www.home-assistant.io/blog/2026/07/01/release-20267/#time-format-selection)
