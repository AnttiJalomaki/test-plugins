# Dashboards and User Interface

- [Navigation and settings](#navigation-and-settings)
- [Dashboard layouts and editing](#dashboard-layouts-and-editing)
- [Cards, badges, and controls](#cards-badges-and-controls)
- [Energy dashboard](#energy-dashboard)
- [Activity, history, and media](#activity-history-and-media)
- [Entity and device management](#entity-and-device-management)
- [Dashboard, Marketplace, and theme changes](breaking-changes.md#dashboard-marketplace-and-theme-changes)

## Navigation and settings

- [HACS migration to Marketplace](breaking-changes.md#hacs-migration-to-marketplace)

### Experimental Areas dashboard
Version boundary: Added in 2025.4

In **Settings > Dashboards > Add Dashboard**, choose **Areas (experimental)** to generate an overview and a page for each configured area, with entities grouped by domain. You can reorder, show, or hide areas and entities, and configure temperature and humidity badges in each area's settings.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Sidebar preferences across devices
Version boundary: Changed in 2025.6

Sidebar item order and visibility are saved to your user profile and follow you across devices. The customization dialog lets you drag items into order and toggle visibility with the eye icon.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Home dashboard layout
Version boundary: Changed in 2025.11

The Home dashboard groups areas by floor and combines favorites and suggested entities. Lights, Climate, and Security are separate dashboards under **Settings** > **Dashboards** and also include devices without an assigned area.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Home Assistant Labs
Version boundary: Added in 2025.12

**Settings** > **System** > **Labs** offers opt-in previews that may change or disappear. You can take a backup before enabling a preview and disable it without restarting.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Home dashboard navigation on mobile
Version boundary: Changed in 2026.1

The mobile Home dashboard replaces tabs with summary cards at the top, followed by favorites and areas.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Devices without an area on the Home dashboard
Version boundary: Added in 2026.1

Open the Home dashboard's **Devices** page to find and control devices that have no area assignment.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Protocol dashboards in Settings
Version boundary: Changed in 2026.1

Find protocol dashboards in the protocols section immediately after core settings on the **Settings** page. Each entry appears only when its corresponding integration is set up.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Device and area management from Overview
Version boundary: Added in 2026.2

Add newly discovered devices from **For You**, or use the prompts on **Devices** to assign devices to areas. The **Edit** button on an area page now links to its settings, where you can change the primary temperature and humidity sensors.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Device analytics sharing
Version boundary: Added in 2026.2

Opt in from **Settings** > **System** > **Labs** to share aggregated, anonymized device information with the Open Home Foundation device database. Enabling the Labs feature reveals **Device analytics** in Home Assistant Analytics, where you can use **Preview device analytics** to inspect what is sent and opt out at any time.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Quick search
Version boundary: Changed in 2026.2

Open Quick search with `⌘+K` on macOS or `Ctrl+K` on Windows and Linux, or assign it to a gesture on mobile. Search across Navigate, Commands, Entities, Devices, and Areas, or open directly with the Entities, Devices, or Commands filter selected using `e`, `d`, or `c`, respectively.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Maintenance dashboard
Version boundary: Added in 2026.5

The built-in Maintenance dashboard automatically groups battery entities by area and highlights low batteries.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Device firmware column
Version boundary: Added in 2026.6

Enable the **Firmware** column from the Devices table options to see installed firmware versions. The column is hidden by default.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Label filters in configuration tables
Version boundary: Added in 2026.6

Filter the Helpers, Automations, Scenes, and Scripts tables by label.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Device, area, and label navigation
Version boundary: Changed in 2026.6

Device pages group related automations, scripts, and scenes in a **Related** card. Area pages link to tables and dashboards filtered to that area, and label navigation now includes scripts and scenes alongside automations.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Infrared and radio frequency settings panels
Version boundary: Added in 2026.7

Use the Infrared and Radio Frequency panels in **Settings** to find configured proxies and transmitters. Each panel appears only when there are devices of its type.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Related items in search
Version boundary: Changed in 2026.8.0

A device or entity search can surface related groups, people associated with a person entity, and items that share a label or area.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Connectivity settings
Version boundary: Added in 2026.9

Open **Settings** → **Connectivity** to find Matter, Zigbee, Z-Wave, KNX, MQTT, Thread, Bluetooth, Serial, Infrared, Radio frequency, Insteon, and Tags. Existing links still work.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Marketplace catalog installation fallback
Version boundary: Changed in 2026.11.3

Marketplace keeps the content already resolved when a catalog installation falls back.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.3>

### Built-in Marketplace
Version boundary: Added in 2026.11

Administrators can browse community integrations, dashboard cards, themes, and templates under **Settings** > **Marketplace**. Accept the notice to install or update catalog projects without a GitHub account. Installing an integration opens its setup flow without a restart, while updates still require a restart and surface under **Settings** > **Updates** through each project's update entity.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#browse-and-install>

### Marketplace custom repositories
Version boundary: Added in 2026.11

Choose **Add from link** to add a project outside the catalog by repository URL. Custom repositories require GitHub device sign-in, which grants Marketplace access to public information only. Private repositories are unsupported.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#custom-repositories>

### Marketplace download sources
Version boundary: Added in 2026.11

Marketplace uses GitHub by default. Change it under **Settings** > **Marketplace** > **⋮** > **Download source** to use the Home Assistant China community mirrors, which may fall back to a third-party proxy for both catalog and project downloads. Migrating from the Chinese version of HACS selects these mirrors automatically.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#where-your-downloads-come-from>

## Dashboard layouts and editing

### Dashboard background image controls
Version boundary: Added in 2025.1

Dashboard settings now let you set the background image’s tiling, transparency, size, and alignment, and choose whether it scrolls with the page or stays fixed.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### Dashboard view headers
Version boundary: Added in 2025.3

Dashboard view headers accept Markdown and templates for titles and other text. Alignment defaults to responsive and can be fixed to left or center, and badges can be moved above the text from their default position below it.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Dashboard header badge overflow
Version boundary: Added in 2025.5

A dashboard view header can scroll its badges. Wrapping is the default.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Experimental Areas dashboard sections
Version boundary: Changed in 2025.6

The experimental dashboard puts scripts, automations, and scenes in **Actions**, and adds number and button entities, counters, and timers to **Others**. The **Entertainment** section is now **Media players**.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Experimental Areas dashboard overview
Version boundary: Changed in 2025.7

The experimental dashboard's overview now uses Area cards to control main devices by room and open each area's detailed view. The overview may change and may not always work as intended.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Areas dashboard card visuals
Version boundary: Added in 2025.8

In the Areas dashboard editor, choose whether an area card shows the first camera in the area, the area's image, or its icon.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Experimental Home dashboard
Version boundary: Added in 2025.9

To try the optional experimental dashboard, add a new **Home** dashboard in dashboard settings. It offers area views, summaries for lights, climate, security, and media, and a Favorites section where you can pin any entity.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Suggested controls in dashboard sections
Version boundary: Added in 2025.10

The experimental Home dashboard suggests controls based on past interactions and the hour of the day. To add the same suggestions to a manual Sections dashboard, use this YAML as the entire configuration of a new section.

```yaml
strategy:
  type: common-controls
  title: Common controls
```

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Entity names on dashboard cards
Version boundary: Added in 2025.11

Choose the entity, device, area, or floor name, or combine them on a card. You can still enter a custom name, and names drawn from entities and devices update when those entities or devices are renamed.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Integration-provided dashboard backgrounds
Version boundary: Added in 2025.11

A dashboard background can use an image from any integration that provides images.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Floor and area ordering
Version boundary: Added in 2025.12

Use **Reorder floors and areas** under **Settings** > **Areas, labels & zones** to drag floors and areas into the desired order. The order applies immediately across built-in dashboards that show them.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Dashboard editor undo and redo
Version boundary: Added in 2025.12

The dashboard editor can undo and redo up to 75 changes.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Dashboard section colors
Version boundary: Added in 2026.4

Turn on **Background** in the section settings to choose a preset or custom hex color and set its opacity. Sections without a background automatically align with adjacent sections that have one on the same row.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Automatic card height and section spacing
Version boundary: Changed in 2026.4

The card layout editor offers **Auto height**, and Heading cards now use it by default, making headings between other cards about half a grid row tall while headings at the top of a section keep their existing layout. The default row gap between sections increased from 8 to 24 pixels, and you can restore the old spacing with this theme setting.

```yaml
ha-view-sections-row-gap: 8px
```

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Entity-first dashboard card picker
Version boundary: Changed in 2026.6

The add-card dialog opens on **By entity** and shows live previews with your entity data after you select an entity. On mobile, entity and card selection are separate steps, and you can browse cards directly from **By card**.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Custom card suggestions
Version boundary: Added in 2026.6

A custom card can opt in to entity-based suggestions by adding a `getEntitySuggestion` function to its `window.customCards` entry. Suggestions for installed cards that opt in appear under **Community** in the card picker.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Dashboard card favorites
Version boundary: Added in 2026.8

In the card picker’s **By Card** tab, use a card’s corner star to pin it near the top. Select the star again to remove it from favorites.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Active alerts and favorites on the Security dashboard
Version boundary: Added in 2026.9

Use the built-in Security dashboard editor to pin favorite entities and select which entities can raise an **Alert** or a **Warning**. The **Active alerts** section appears only while a configured entity needs attention.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Dashboard background editor
Version boundary: Added in 2026.9

Use the **Background** tab in a dashboard's detail editor to set its background from the UI.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Automatic Device and Entities dashboard sections
Version boundary: Added in 2026.11

Choose **Automatic section** to show one device's entities or to keep a section updated with selected entity types across chosen areas, floors, devices, or labels. On a device page, **Add to…** > **Add to a dashboard** creates a Device section in a Sections view or an Entities card in other views. **Convert to manual section** keeps the currently generated cards and stops automatic updates.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/>

## Cards, badges, and controls

- [Entity display names and voice aliases](breaking-changes.md#entity-display-names-and-voice-aliases)

### Inline Tile card features
Version boundary: Added in 2025.3

In the Tile card settings, choose bottom to display features below the tile or inline to display a feature to the right of the icon. Inline placement shows only the first configured feature.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Tile card counter controls
Version boundary: Added in 2025.3

A Tile card for a counter helper can expose buttons to increment, decrement, or reset the counter directly.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Map card marker clustering
Version boundary: Added in 2025.3

Map cards group nearby entity locations by default. Zooming in spreads bundled markers out with lines back to their original locations, and the map toggle temporarily disables clustering.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Clock card options
Version boundary: Added in 2025.4

The Clock dashboard card can use a chosen time zone, show seconds, and display time in a 12-hour or 24-hour format at a configurable size.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Hold and double-tap actions in the card editor
Version boundary: Added in 2025.4

You can configure hold and double-tap actions on dashboard cards through the UI.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Media player grouping from a dashboard
Version boundary: Added in 2025.6

Use the media player card to join or leave a group when the media players support grouping.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Area card controls and layout
Version boundary: Changed in 2025.7

Existing Area cards need their controls reconfigured. In a Sections view, use the compact icon-and-name layout or a detailed layout with a camera feed and reorderable controls, which now support covers.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Individual light and cover group controls
Version boundary: Added in 2025.8

Open a light or cover group's entity information dialog to see and control its individual members.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Tile card trend chart
Version boundary: Added in 2025.9

Add a trend chart feature to a Tile card to show 24 hours of history for an entity.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Tile card media player controls
Version boundary: Added in 2025.9

Tile cards for media players can show playback and volume controls.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Tile card bar gauge
Version boundary: Added in 2025.9

Use the bar gauge feature on Tile cards for sensors whose unit of measurement is `%`.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Tile card fan controls
Version boundary: Added in 2025.9

Tile cards for fans can control direction and oscillation.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Tile card buttons
Version boundary: Added in 2025.9

Tile cards for automation, script, and button entities can show a button with standard or custom text.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Tile card valve controls
Version boundary: Added in 2025.9

Tile cards for valves can show open and close controls and a position control.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Tile card date picker
Version boundary: Added in 2025.9

Tile cards can show a date-setting control for date and datetime entities, including Input Datetime helpers.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Analog Clock card
Version boundary: Added in 2025.9

The Clock dashboard card can display the time in a customizable analog style.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Water heaters in the thermostat card
Version boundary: Added in 2025.10

A thermostat dashboard card can target a `water_heater` entity.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Tile card bar gauge bounds
Version boundary: Added in 2025.12

Set the Tile card's bar gauge feature options `min` and `max` to control the gauge's range.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Custom names for state badges in picture elements
Version boundary: Added in 2026.1

Set `name` on a `state-badge` element to give it a custom name.

```yaml
type: state-badge
entity: sensor.living_room_temperature
name: Living room
style:
  top: 20%
  left: 20%
```

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Distribution dashboard card
Version boundary: Added in 2026.2

The Distribution card displays a proportional bar for entities that share a domain and device class, and it can combine compatible units such as W and kW. Toggle entities in the legend to recalculate the shares, or select a bar segment to open that entity’s more-info dialog.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Heading card button badges
Version boundary: Added in 2026.2

Heading cards can display button badges with an icon, text, or both, and can configure tap, hold, and double-tap actions. Visibility conditions can show or hide a button based on entity state.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Area card entity controls and actions
Version boundary: Added in 2026.2

Choose individual entities as Area card control buttons. The card also supports separate tap actions for the card and its image.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Calendar card colors
Version boundary: Added in 2026.2

You can set a color per calendar for display in dashboard calendar cards. Google Calendar supports this feature.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Entity card actions
Version boundary: Added in 2026.2

You can configure tap, hold, and double-tap actions on the dashboard Entity card.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Sticky footer cards in Sections views
Version boundary: Added in 2026.3

Add a footer card to a Sections view to keep it at the bottom of the viewport.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Annual periods in statistics graphs
Version boundary: Added in 2026.3

Select **Year** in the Statistics graph card editor to display annual periods.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Window covers on the Security dashboard
Version boundary: Added in 2026.3

Window-type covers now appear on the Security dashboard alongside window and door sensors.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Markdown card actions
Version boundary: Added in 2026.4

Markdown cards accept tap, hold, and double-tap actions, so a card can navigate, open a URL, or call an action.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Map card visual configuration
Version boundary: Added in 2026.4

The Map card's visual editor exposes all card-level and per-entity options, including label mode, color, and attribute selection.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Favorite colors and positions on cards
Version boundary: Added in 2026.4

Tile and Light cards can show saved light colors and color temperatures as buttons, up to what fits on the card. For covers and valves, save favorite positions in the more-info dialog and add them as a card feature, and use the favorites menu to copy favorites to entities that support the same modes.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Security dashboard activity sidebar
Version boundary: Added in 2026.5

With Logbook enabled, the built-in Security dashboard automatically shows a live 24-hour activity sidebar on wider screens. The log covers security-related entities including cameras, locks, alarm panels, covers, door and window sensors, and people's arrivals and departures.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Shortcut card and badge
Version boundary: Added in 2026.5

Use a Shortcut card or badge to navigate to a dashboard, view, area, or device page, open a URL in a new tab, launch Assist, or perform an action. Navigation picks up the destination's title, icon, and color by default, and the card can use a horizontal or vertical layout.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Media player Tile controls
Version boundary: Changed in 2026.5

Media player Tiles can show **Select source** and **Select sound mode** dropdowns. The **Playback** feature lets you choose and reorder on/off, play, pause, play/pause, stop, previous-track, and next-track buttons.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Card visibility using the current entity or an attribute
Version boundary: Added in 2026.5

A card's state and numeric state visibility conditions can use **Current entity** to follow the card's assigned entity. Both condition types can also check an entity attribute.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Vacuum area cleaning from the more-info dialog
Version boundary: Added in 2026.5

Open **Clean by area** in a compatible vacuum's more-info dialog to start cleaning one or more mapped Home Assistant areas. The dialog offers to set up the mapping when the vacuum has none.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Tile weather forecasts
Version boundary: Added in 2026.6

Weather Tiles support **Temperature forecast** and **Precipitation forecast** features, with the latter showing amount or probability according to the provider's data. The features pick the best available daily, twice-daily, or hourly resolution by default, and you can pin a resolution or toggle day and hour labels in the card editor.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Media player Tile filters and controls
Version boundary: Changed in 2026.6

The **Volume slider** and **Volume buttons** features can show **Mute**, and **Playback** can include shuffle, repeat, volume up, volume down, and mute. Filter the **Source** and **Sound mode** dropdowns to the entries you want to show.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Graph card colors by entity
Version boundary: Added in 2026.6

Choose a custom color per entity on the Statistics graph and History graph cards through the visual editor or YAML.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Timestamp formats in card and badge editors
Version boundary: Added in 2026.7

For a timestamp entity on a Tile card, Entities card, or entity badge, choose **Time format** in the visual editor. Relative time has short and long styles.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Per-entity statistics graph editing
Version boundary: Added in 2026.7

Use the sub-editor in the Statistics graph card’s visual editor to configure each entity separately.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Picture Elements tap targets
Version boundary: Changed in 2026.8

Tapping a Picture Elements card targets the nearest icon or label. Tapping the text of a label always targets that label.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Tile controls for light effects and vacuum fan speeds
Version boundary: Added in 2026.9

Add **Light effect** to a light Tile card to select and preview effects, or **Vacuum fan speed** to a vacuum Tile card to select a fan speed.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Target humidity on Climate Tile cards
Version boundary: Changed in 2026.9

The Tile card's **Target humidity** feature also works with Climate entities that support humidity control. It uses the device's reported step size.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Multiple inline Tile features
Version boundary: Changed in 2026.9

When **Feature position** is **Inline**, the first feature sits beside the entity name and the remaining features appear below in two columns.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Keyboard and screen reader access to charts
Version boundary: Added in 2026.9

Tab into a line or bar chart and use the arrow keys to move through points, with screen reader announcements of times and values and tones during keyboard navigation. Press **H** for shortcuts. Timelines, Sankey diagrams, and network graphs are outside this support.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

## Energy dashboard

### Energy dashboard device hierarchy
Version boundary: Added in 2025.4

In the energy configuration, set a parent for a separately metered device whose use is already included in the parent's reading. For example, assign a water heater to its heat pump so their overlapping energy readings are counted only once.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Energy dashboard flow visualization
Version boundary: Added in 2025.8

The Energy dashboard includes a flow diagram showing where energy comes from and where it goes.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Energy dashboard pie chart and period totals
Version boundary: Added in 2025.11

Use the icon in the top-right corner of the devices energy graph to switch between bar and pie layouts. The other energy cards show the total for the selected period in that corner.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Victron solar forecasts on the Energy dashboard
Version boundary: Added in 2025.11

The Energy dashboard can use Victron Remote Monitoring to show the solar production forecast for the day.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Power sensors in the Energy dashboard
Version boundary: Added in 2025.12

Configure power sensors alongside energy sensors for each source or device. The dashboard can show live power flows, including grid import and export, and graphs of power throughout the day.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Downstream water meters
Version boundary: Added in 2025.12

Add downstream water meters in the Energy dashboard to break out separate uses such as irrigation or a pool. The water Sankey card shows how consumption is distributed.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Energy dashboard tabs
Version boundary: Changed in 2025.12

Configuring water, gas, or power splits the Energy dashboard into tabs. A setup that tracks only energy keeps the existing layout.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Energy dashboard date picker
Version boundary: Changed in 2026.1

The date picker stays at the bottom of the screen while you scroll, so you can switch periods while viewing a graph.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Energy dashboard power sensor formats
Version boundary: Added in 2026.2

For grid or battery power, the Energy dashboard can use a single sensor with inverted polarity or two separate positive sensors for import and export or for charge and discharge. These formats can be configured without a template sensor.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Energy dashboard views and settings
Version boundary: Changed in 2026.3

The **Now** view displays live power use, gas flow rate, and water flow rate badges and a water Sankey chart. The **Energy** tab is now **Electricity**, and energy settings are split into **Electricity**, **Gas**, and **Water** tabs.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Energy dashboard battery charge
Version boundary: Added in 2026.6

In **Settings** > **Dashboards** > **Energy**, select a percentage state-of-charge sensor for your home battery. The charge level appears on the battery node of the energy distribution card and in a badge on the Energy dashboard.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Custom Energy source names
Version boundary: Added in 2026.6

Give grid, solar, battery, gas, and water sources custom names in the Energy dashboard configuration. The names carry through to cards, charts, and statistics.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Capacity-weighted battery charge
Version boundary: Added in 2026.8

Set battery capacities in the Energy dashboard to weight combined state of charge by battery size. Batteries without a configured capacity use the plain average.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

## Activity, history, and media

### Logbook card targets
Version boundary: Added in 2025.1

Choose which events a Logbook card shows by targeting entities, devices, areas, floors, or labels.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### Graph legends and zoom
Version boundary: Changed in 2025.3

Graphs show as many legend entries as fit and put the rest behind the ellipsis. Dashboard cards can keep the full legend visible, and you can double-click a graph to zoom or hold Ctrl or Cmd while selecting a range.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Synchronized History chart zoom
Version boundary: Changed in 2025.10

Zooming in on one chart in the History panel also zooms all the other charts in the panel, so you can compare entities over the same time range.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Activity card state filter
Version boundary: Added in 2025.12

The Activity card can filter entries by state.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Android Companion widgets and Android Auto favorites
Version boundary: Added in 2025.11

Starting with Android Companion app 2025.11, use **Add to** in the entity's more-info dialog to add it to a home screen widget or Android Auto favorites. The options depend on the entity type.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Statistics graph card links to History
Version boundary: Added in 2026.1

The link in a statistics graph card's header opens History with the same entities and time range already selected.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Activity timeline and timestamps
Version boundary: Changed in 2026.7

Activity groups entries by day and shows what triggered an automation or who initiated a change. In compact views such as the more-info dialog, device and area pages, and cards, select an entry's timestamp to switch between absolute and relative time.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Media browser search
Version boundary: Added in 2026.8

Integrations that supply media can offer search inside the media browser. Immich can search photos by their contents, and Overseerr can search for and request movies and shows.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Activity panel export and reset
Version boundary: Added in 2026.8

The Activity panel can download its data as CSV and offers a clear-and-reset action.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### History and Activity source filters
Version boundary: Added in 2026.9

Use **Sources** in History or Activity to select floors, areas, devices, or entities and filter by domain, device class, or integration. The panel remembers filters, and Activity can apply them without a selected target while History requires a selection before drawing a chart.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Activity details and automation traces
Version boundary: Added in 2026.9

Select an Activity row to see the initiating event, intervening automations or scripts, and resulting state change with millisecond timestamps. Select a step to open its entity or go directly to the automation's trace.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Media browser search across player libraries
Version boundary: Changed in 2026.9

Media browser search also searches players with their own libraries, including Music Assistant, Sonos, Squeezebox, and Jellyfin.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Collection image from media sources
Version boundary: Added in 2026.9

Collection image picks a random picture from a media-source folder and exposes it as an image entity for a dashboard or view background.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Activity filter by cause
Version boundary: Added in 2026.11

Use **Triggered by** in Activity to filter by a person, automation or script, or integration. Non-person accounts such as Node-RED count as integrations, and unknown causes appear under **Other**.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#see-what-triggered-it>

## Entity and device management

### Entity picker context and entity IDs
Version boundary: Changed in 2025.5

Entity pickers show device and area names, use them in search, and hide entity IDs by default. To show the IDs, enable **Display entity IDs in picker** in your user settings.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Area, device, and other picker search
Version boundary: Changed in 2025.6

The improved entity search now applies to area, category, floor, label, user, and device pickers. The device picker also shows the device's area and integration.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Restore original entity IDs
Version boundary: Added in 2025.6

Use the reset icon next to **Entity ID** in an entity's configuration to restore its original ID. To reset every entity ID on a device, choose **Recreate entity IDs** from the device page's three-dot menu.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Restoring customizations on re-add
Version boundary: Changed in 2025.7

Home Assistant restores user customizations when a deleted device or entity is added again.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Search across data table columns
Version boundary: Changed in 2025.11

A single search in a data table can match across multiple columns.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Entity ID ordering
Version boundary: Added in 2026.8

When renaming an entity ID in the UI, you can choose the order of its parts.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Device entries per integration
Version boundary: Changed in 2026.8

Each device entry now belongs to one config entry and at most one subentry, and the upgrade automatically splits devices shared across integrations and moves their entities. Home Assistant still routes actions to the correct devices, and you may need to review direct device-ID references or follow a repair.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Entity filters for device details
Version boundary: Added in 2026.8

Filter entities by their device’s manufacturer, model, or model ID.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>
