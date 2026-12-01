# Ecosystem SDK and Styled Components

Use the topic sections below; parenthetical labels preserve the source context for version-specific guidance and examples.

## Component installation and shared styling

### Accessible component primitives (0.7.0)

The unstyled primitives provide keyboard interactions and ARIA behavior on web, desktop, and mobile. Use `dx components` to manage components copied into your project for local styling and customization.

### Installing styled components (ecosystem-sdk-components)

`dx components add button` places the styled source files in the project's `components` directory. On the first add, DX prompts you to link `/assets/dx-components.css` at the app root to load the theme.

```sh
dx components add button
```

### Installing components on 0.8 alpha (2026-10-dioxus-release-notes-alpha)

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

On alpha.3, `dx components list`, `add`, and `update` fail with `there is no TLS stream available`. The default branch used by `dx components add` also targets Dioxus 0.7, which prevents dependency resolution on both alpha.2 and alpha.3. [Alpha.3 known issues](https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.3#known-issues)

Copy the component sources and theme stylesheet from the components repository's `0.8` branch, then use that branch for `dioxus-primitives`. [Component sources](https://github.com/DioxusLabs/components/tree/0.8/preview/src/components) · [Theme CSS](https://github.com/DioxusLabs/components/blob/0.8/preview/assets/dx-components-theme.css)

```toml
[dependencies]
dioxus-primitives = { git = "https://github.com/DioxusLabs/components", branch = "0.8", default-features = false }
```

### HTTPS and SSH component registries (2026-11-dioxus-release-notes-alpha)

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Use `cargo binstall` or `install.sh` to install the prebuilt alpha.4 DX binaries for cloning HTTPS and SSH registries with `dx components`. A source build from `cargo install dioxus-cli@0.8.0-alpha.4` still lacks the registry transport fix. [Registry transport fix](https://github.com/DioxusLabs/dioxus/pull/6161)

### Styling native form elements (ecosystem-sdk-components)

The styled controls can use native RSX elements with theme classes. Use `dx-button` with `data-style` and `data-size` for buttons, `dx-input` for inputs, and `dx-textarea` with `data-style` for textareas.

```rust
rsx! {
    button { class: "dx-button", "data-style": "outline", "data-size": "default", "Save" }
    input { class: "dx-input", aria_label: "Title" }
    textarea { class: "dx-textarea", "data-style": "default", aria_label: "Notes" }
}
```

### Building attribute lists with `attributes!` (ecosystem-sdk-components)

The `dioxus_attributes::attributes!` macro builds a `Vec<Attribute>` from element syntax, including event handlers and quoted custom attributes, for spreading onto another RSX element.

```rust
use dioxus::prelude::*;
use dioxus_attributes::attributes;

fn Example() -> Element {
    let attrs = attributes!(button {
        class: "primary",
        "data-action": "save",
        onclick: |_| println!("clicked"),
    });
    rsx! { button { ..attrs, "Save" } }
}
```

## SDK packages, persistence, and native utilities

### Selecting Dioxus SDK crates (ecosystem-sdk-components)

Match the umbrella crate's minor release to Dioxus for the documented 0.5, 0.6, and 0.7 lines, then enable `geolocation`, `storage`, `time`, `window`, `notification`, `sync`, or `util` as needed. Each package can also be added directly as `dioxus-sdk-<feature>`, with its own version, and unsupported targets typically return `Err(Unsupported)` at runtime.

```toml
[dependencies]
dioxus-sdk = { version = "0.7", features = ["storage", "time"] }
```

### SDK synchronization and window utilities (ecosystem-sdk-components)

The `sync` package exposes `channel`, and the SDK lists `use_root_scroll` under `util`. The `window` package covers window size and provides theme support on web, Windows, and macOS.

### Initializing geolocation (ecosystem-sdk-components)

On web and Windows, call `init_geolocator(PowerMode::High)` before reading coordinates with `use_geolocation()`. The hook can return `Error::NotInitialized` while initialization is pending.

```rust
use dioxus::prelude::*;
use dioxus_sdk_geolocation::{init_geolocator, use_geolocation, PowerMode};

#[component]
fn Location() -> Element {
    let _geolocator = init_geolocator(PowerMode::High).unwrap();
    match use_geolocation() {
        Ok(coords) => rsx! { p { "{coords.latitude}, {coords.longitude}" } },
        Err(error) => rsx! { p { "{error}" } },
    }
}
```

### Persistent component state (ecosystem-sdk-components)

Use `dioxus_sdk_storage::use_persistent(key, initializer)` to read and update a stored value through signal-style `.read()` and `.write()` methods.

```rust
use dioxus::prelude::*;
use dioxus_sdk_storage::use_persistent;

#[component]
fn Counter() -> Element {
    let mut count = use_persistent("count", || 0);
    rsx! {
        button { onclick: move |_| *count.write() += 1, "Count: {*count.read()}" }
    }
}
```

### Desktop notifications (ecosystem-sdk-components)

Add `dioxus-sdk-notification` to send system notifications from Windows, macOS, or Linux, and call `.show()` on the configured `Notification` builder.

```rust
use dioxus_sdk_notification::Notification;

Notification::new()
    .app_name("Build monitor".to_string())
    .summary("Build finished".to_string())
    .body("The output is ready.".to_string())
    .show()
    .unwrap();
```

### Cross-platform timers (ecosystem-sdk-components)

`dioxus-sdk-time` provides `sleep`, `use_timeout`, `use_interval`, and `use_debounce`. Trigger a debounced callback through the handle's `.action(payload)` method, which schedules it after the latest call.

```rust
use dioxus::prelude::*;
use dioxus_sdk_time::{use_debounce, use_interval};
use std::time::Duration;

#[component]
fn Timer() -> Element {
    let mut count = use_signal(|| 0);
    use_interval(Duration::from_secs(1), move || count += 1);
    let mut reset = use_debounce(Duration::from_secs(2), move |value| count.set(value));
    rsx! { button { onclick: move |_| reset.action(0), "Reset {count}" } }
}
```

### Timer crate migration (2026-11-dioxus-release-notes-alpha)

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Move imports of `use_interval`, `use_timeout`, `use_debounce`, and `sleep` from `dioxus_sdk_time` to `dioxus_timers`. Add `dioxus-timers` as a direct dependency for alpha.4, since the published `dioxus` crate gains the `timers` re-export feature in a later release. The crate uses browser timers on WebAssembly and Tokio timers on native targets. [Timer crate](https://github.com/DioxusLabs/dioxus/pull/6162)

### Translation helpers (docsite-guides-tools-utilities)

Add `dioxus-i18n` for translation helpers in multilingual Dioxus apps. [Desktop example](https://github.com/dioxus-community/dioxus-i18n/blob/main/examples/dioxus-desktop.rs)

## Navigation, selection, and form components

### Indexed accordion and tab items (ecosystem-sdk-components)

Give each `AccordionItem` a zero-based `index` inside `Accordion`. For `Tabs`, use indexes for focus order and pair each `TabTrigger` with its `TabContent` by giving them the same unique `value`.

```rust
Tabs {
    TabList {
        TabTrigger { index: 0, value: "details", "Details" }
    }
    TabContent { index: 0, value: "details", "Item details" }
}
```

### Calendar view and selection (ecosystem-sdk-components)

`Calendar` tracks `selected_date` separately from the visible month in `view_date`. The styled `Calendar` and `RangeCalendar` compose navigation and the date grid, and `month_count` controls how many month views to show.

```rust
Calendar {
    selected_date,
    view_date,
    on_date_change: |date: Option<CalendarDate>| { /* update selection */ },
    on_view_change: |date: CalendarDate| { /* update visible month */ },
    month_count: 2,
}
```

### Date picker input and calendar (ecosystem-sdk-components)

The styled `DatePicker` and `DateRangePicker` compose the input, trigger, and calendar popover. In `DatePicker`, `on_value_change` receives `Option<Date>` for either a keyboard entry or a calendar selection, and the fields take individual placeholder formatters.

```rust
DatePicker {
    selected_date,
    on_value_change: |date: Option<Date>| { /* update selection */ },
    month_count: 1,
    on_format_day_placeholder: || "D",
    on_format_month_placeholder: || "M",
    on_format_year_placeholder: || "Y",
}
```

### Custom color picker popovers (ecosystem-sdk-components)

The color callback receives `Hsv<encoding::Srgb, f64>`. Children of `ColorPicker` appear after its default controls inside the popover, and composing the root, trigger, and popover directly lets you supply the entire popover body.

```rust
ColorPickerRoot {
    color,
    on_color_change: |next: Hsv<encoding::Srgb, f64>| { /* update color */ },
    ColorPickerTrigger { label: "Pick" }
    ColorPickerPopover { p { "Custom color controls" } }
}
```

### Combobox selection, query, and ranking (ecosystem-sdk-components)

`Combobox<T>` lets you control the optional selected value and the query independently. Filtering preserves option order, so for query-based ranking sort the data yourself and assign each `ComboboxOption<T>` its index in the sorted list.

```rust
let mut value = use_signal(|| None::<String>);
let mut query = use_signal(String::new);
rsx! {
    Combobox::<String> {
        value: Some(value.into()),
        on_value_change: move |next: Option<String>| value.set(next),
        query: Some(query()),
        on_query_change: move |next| query.set(next),
        placeholder: "Pick a language",
        aria_label: "Language",
        list_aria_label: "Languages",
        ComboboxEmpty { "No matches" }
        ComboboxOption::<String> {
            index: 0usize,
            value: "rs".to_string(),
            text_value: "Rust",
            "Rust"
        }
    }
}
```

### Menu order and actions (ecosystem-sdk-components)

`ContextMenuItem` and `DropdownMenuItem` take an `index` for ordering, while `Menubar` and `Navbar` order their `MenubarMenu` and `NavbarNav` groups by index. The selectable items in all four menus pass their `value` as a `String` to the item's `on_select` callback.

### Typed select options (ecosystem-sdk-components)

Use the same type parameter for `Select<T>` and `SelectOption<T>`, and give the options an `index` within the select structure. The root receives selection changes through `on_value_change`.

```rust
Select::<String> {
    value: "rs",
    on_value_change: |value: String| { /* update selection */ },
    SelectGroup {
        SelectGroupLabel { "Languages" }
        SelectOption::<String> { index: 0, value: "rs", "Rust" }
    }
}
```

### Sidebar state and collapse modes (ecosystem-sdk-components)

`SidebarProvider` supplies shared state and the Command/Ctrl+B toggle. Choose `SidebarCollapsible::Offcanvas` to hide the sidebar, `Icon` to keep an icon strip, or `None` for a static panel, and spread the supplied attributes when rendering a custom trigger or menu button through `as`.

```rust
SidebarProvider {
    Sidebar {
        side: SidebarSide::Left,
        variant: SidebarVariant::Inset,
        collapsible: SidebarCollapsible::Icon,
        SidebarHeader { SidebarTrigger {} }
        SidebarContent { "Navigation" }
    }
    SidebarInset { "Main content" }
}
```

### Two-thumb sliders (ecosystem-sdk-components)

Use `RangeSlider` for two endpoints. Its value is a `std::ops::Range<f64>`, with the thumb positions available as `.start` and `.end`.

```rust
RangeSlider {
    default_value: 20.0..80.0,
    on_value_change: |range: std::ops::Range<f64>| { /* read endpoints */ },
}
```

### Keyboard-accessible sortable lists (ecosystem-sdk-components)

`DragAndDropList` supports vertical sorting with pointer, touch, or keyboard input. Pass the entries as `items` and use `is_removable: true` to allow removal.

### Selectable and removable tags (ecosystem-sdk-components)

`TagGroup` supports single selection with `value: Some(value.into())` and an `on_value_change` callback. Inside `TagList`, give each `Tag` an index and value, and compose a `RemoveButton` inside a tag to make it removable.

```rust
TagGroup {
    value: Some(value.into()),
    on_value_change: move |next| value.set(next),
    TagGroupLabel { "Labels" }
    TagList {
        TagGroupEmpty { "No tags" }
        Tag { index: 0usize, value: "bug", "Bug" RemoveButton {} }
    }
}
```

## Dialogs, overlays, notifications, and lists

### Controlled confirmation dialogs (ecosystem-sdk-components)

`AlertDialog` renders its backdrop and panel, with `open` and `on_open_change` connecting it to application state. Both `AlertDialogAction` and `AlertDialogCancel` close the dialog and can invoke an `on_click` callback.

```rust
let mut open = use_signal(|| false);
rsx! {
    button { onclick: move |_| open.set(true), "Show confirmation" }
    AlertDialog { open: open(), on_open_change: move |next| open.set(next),
        AlertDialogTitle { "Confirm changes" }
        AlertDialogDescription { "Apply the edits to this item?" }
        AlertDialogActions {
            AlertDialogCancel { "Cancel" }
            AlertDialogAction { "Apply" }
        }
    }
}
```

### Observing avatar image state (ecosystem-sdk-components)

`ImageAvatar` takes fallback initials as children and reports image loading, success, and failure through `on_state_change: |state: AvatarState| { … }`. For a custom composition, put `AvatarImage` and `AvatarFallback` inside `Avatar`.

### Anchored content placement (ecosystem-sdk-components)

Set `side: ContentSide::…` and `align: ContentAlign::…` on `PopoverContent`, `HoverCardContent`, or `TooltipContent` to position it relative to its trigger. The popover uses `PopoverRoot` to wrap its trigger and content.

```rust
PopoverRoot {
    PopoverTrigger { "Options" }
    PopoverContent {
        side: ContentSide::Bottom,
        align: ContentAlign::Start,
        p { "Display options" }
    }
}
```

### Sheet placement and close behavior (ecosystem-sdk-components)

Set `"data-side": SheetSide::Left.as_str()` on `Sheet` to open from the left edge, or use `Top`, `Bottom`, or the default `Right`. When customizing `SheetClose` through `as`, spread the supplied attributes onto the element to retain the built-in close handler.

```rust
SheetClose {
    as: |attributes| rsx! {
        a { href: "#", ..attributes, "Close" }
    }
}
```

### Toast context and options (ecosystem-sdk-components)

Place `ToastProvider` above the UI that sends toasts, then call `consume_toast()` from a descendant handler. Configure a toast with `ToastOptions`, and press F6 to move keyboard focus to the toast area.

```rust
ToastProvider {
    button {
        onclick: |_| {
            consume_toast().error(
                "Save failed".to_string(),
                ToastOptions::new()
                    .description("Please try again.")
                    .duration(std::time::Duration::from_secs(5))
                    .permanent(false),
            );
        },
        "Show toast"
    }
}
```

### Rendering virtual list rows (ecosystem-sdk-components)

`VirtualList` takes the total row `count`, an approximate `buffer` above and below the viewport, and a `render_item` callback that receives the absolute row index. It supports rows of varying height.

```rust
VirtualList {
    count: 2_000usize,
    buffer: 8usize,
    render_item: move |index: usize| rsx! {
        article { key: "{index}", "Row {index}" }
    },
}
```
