# Ecosystem SDK and Styled Components

- [SDK crates and platform services](#sdk-crates-and-platform-services)
- [Timers and debounced actions](#timers-and-debounced-actions)
- [Component installation and registry](#component-installation-and-registry)
- [Composition, dialogs, and navigation](#composition-dialogs-and-navigation)
- [Pickers, menus, and lists](#pickers-menus-and-lists)

## SDK crates and platform services

### Selecting SDK crates
Version boundary: unversioned, documented as of 2026-12-20

Use an SDK crate directly or enable its feature on `dioxus-sdk`. The features are `geolocation`, `storage`, `time`, `window`, `notification`, `sync`, and `util`, and in most cases unsupported targets return `Err(Unsupported)` at runtime.

```toml
[dependencies]
dioxus-sdk = { version = "0.7", features = ["storage", "geolocation"] }
```

Source: dioxus-sdk-docs.md

### Initializing geolocation
Version boundary: unversioned, documented as of 2026-12-20

On web and Windows, initialize `dioxus-sdk-geolocation` with `init_geolocator(PowerMode::High)` before reading coordinates with `use_geolocation()`. The hook can return `Error::NotInitialized` while initialization is pending.

```rust
use dioxus_sdk_geolocation::{init_geolocator, use_geolocation, PowerMode};

let _geolocator = init_geolocator(PowerMode::High).unwrap();
let coords = use_geolocation();
```

Source: dioxus-sdk-docs.md

### Persistent state by storage key
Version boundary: unversioned, documented as of 2026-12-20

In `dioxus-sdk-storage`, `use_persistent` takes a storage key and an initializer. Read and update the resulting state through its signal methods.

```rust
use dioxus::prelude::*;
use dioxus_sdk_storage::use_persistent;

#[component]
fn Counter() -> Element {
    let mut count = use_persistent("count", || 0);
    rsx! {
        button { onclick: move |_| *count.write() += 1, "{count}" }
    }
}
```

Source: dioxus-sdk-docs.md

### Desktop notifications
Version boundary: unversioned, documented as of 2026-12-20

`dioxus-sdk-notification` supports Windows, macOS, and Linux. Build a `Notification` with its app name, summary, and body, then call `show()`.

```rust
use dioxus_sdk_notification::Notification;

Notification::new()
    .app_name("Notes".to_string())
    .summary("Saved".to_string())
    .body("Your note was saved.".to_string())
    .show()
    .unwrap();
```

Source: dioxus-sdk-docs.md

## Timers and debounced actions

### Scheduling intervals and debounced actions
Version boundary: unversioned, documented as of 2026-12-20

`use_interval` takes a `Duration` and a callback to run repeatedly. `use_debounce` returns a handle whose `action(value)` schedules the callback with that value after the delay measured from the latest call.

```rust
use dioxus::prelude::*;
use dioxus_sdk_time::{use_debounce, use_interval};
use std::time::Duration;

#[component]
fn Counter() -> Element {
    let mut count = use_signal(|| 0);
    use_interval(Duration::from_secs(1), move || count += 1);
    let mut reset = use_debounce(Duration::from_secs(2), move |()| count.set(0));

    rsx! {
        button { onclick: move |_| reset.action(()), "Reset {count}" }
    }
}
```

Source: dioxus-sdk-docs.md

### Timer crate and imports

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.4

`use_interval`, `use_timeout`, `use_debounce`, and `sleep` move from `dioxus-sdk-time` to `dioxus-timers`, which uses browser timers on WASM and `tokio::time` elsewhere. Depend on `dioxus-timers` directly for this alpha because the published `dioxus` crate does not yet expose the `timers` re-export feature.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

## Component installation and registry

### Installing styled components and their theme
Version boundary: unversioned, documented as of 2026-12-20

`dx components add` writes styled component files into the project's `components` directory. On the first add, the CLI prompts you to link `/assets/dx-components.css` at the app root to provide the theme.

```sh
dx components add button
```

Source: dioxus-components-docs.md

### Component registry branches on the 0.7 CLI
Version boundary: Changed in 0.7.11

`dx components` defaults its built-in registry to the `v0.7` branch to keep components compatible with Dioxus 0.7. This release also fixes remote branch checkout, refspec fetching in `dx components update`, and cache cleanup after a failed clone.

Only `dioxus-cli` is published at 0.7.11. The rest of Dioxus stays at 0.7.10. Use `cargo binstall dioxus-cli@0.7.11` for the prebuilt CLI, or install it from source.

```sh
cargo install dioxus-cli@0.7.11 --locked
```

Source: <https://github.com/DioxusLabs/dioxus/releases>

### Using components from the 0.8 branch

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.3

`dx components list`, `add`, and `update` fail with `there is no TLS stream available` because the `git2` build used to clone the registry lacks HTTPS support. In both alpha.2 and alpha.3, `dx components add` also selects `dioxus-primitives` from the default branch, which targets Dioxus 0.7 and cannot resolve in a 0.8 project.

Copy the needed components and theme stylesheet from the components repository's `0.8` branch, then add the matching primitives dependency. [Component sources](https://github.com/DioxusLabs/components/tree/0.8/preview/src/components) · [dx-components-theme.css](https://github.com/DioxusLabs/components/blob/0.8/preview/assets/dx-components-theme.css)

```toml
[dependencies]
dioxus-primitives = { git = "https://github.com/DioxusLabs/components", branch = "0.8", default-features = false }
```

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.3>

### Registry cloning in `dx components`

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.4

Prebuilt CLI binaries can clone HTTPS and SSH component registries. The crates.io source used by `cargo install dioxus-cli@0.8.0-alpha.4` lacks the fix, so prefer `cargo binstall` or `install.sh` to get the prebuilt binary.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

## Composition, dialogs, and navigation

### Building spreadable attributes with `attributes!`
Version boundary: unversioned, documented as of 2026-12-20

`dioxus_attributes::attributes!` uses RSX element syntax to build a `Vec<Attribute>` that can include custom attributes and event handlers. Spread the resulting vector into an element with `..attrs`.

```rust
use dioxus::prelude::*;
use dioxus_attributes::attributes;

fn Example() -> Element {
    let attrs = attributes!(div {
        "data-state": "ready",
        onclick: |_| println!("clicked"),
    });
    rsx! { div { ..attrs, "Ready" } }
}
```

Source: dioxus-components-docs.md

### Indexes for accordions, tabs, and radio groups
Version boundary: unversioned, documented as of 2026-12-20

`AccordionItem` requires an `index` starting at zero for placement, and `RadioItem` uses `index` for order and a string `value` for selection. In `Tabs`, `TabTrigger` and `TabContent` use `index` for focus order, and each trigger needs a unique `value` that matches its content panel.

Source: dioxus-components-docs.md

### Confirmation dialog actions
Version boundary: unversioned, documented as of 2026-12-20

Control `AlertDialog` with `open` and `on_open_change` and place its confirmation and dismissal controls inside `AlertDialogActions`. Both `AlertDialogAction` and `AlertDialogCancel` close the dialog and call their optional `on_click` handler.

```rust
let mut open = use_signal(|| false);
rsx! {
    button { onclick: move |_| open.set(true), "Show confirmation" }
    AlertDialog { open: open(), on_open_change: move |next| open.set(next),
        AlertDialogTitle { "Continue?" }
        AlertDialogDescription { "Confirm your choice." }
        AlertDialogActions {
            AlertDialogCancel { "Cancel" }
            AlertDialogAction { "Continue" }
        }
    }
}
```

Source: dioxus-components-docs.md

### Replacing a color picker popover
Version boundary: unversioned, documented as of 2026-12-20

Pass children to `ColorPicker` to append them after the default popover controls, or compose `ColorPickerRoot`, `ColorPickerTrigger`, and `ColorPickerPopover` to replace the popover UI. The color change callback receives `Hsv<encoding::Srgb, f64>`.

```rust
ColorPickerRoot {
    color,
    on_color_change: |_: Hsv<encoding::Srgb, f64>| {},
    ColorPickerTrigger { label: "Pick" }
    ColorPickerPopover { div { "Custom controls" } }
}
```

Source: dioxus-components-docs.md

### Trigger-relative placement
Version boundary: unversioned, documented as of 2026-12-20

`PopoverContent`, `HoverCardContent`, and `TooltipContent` take a `ContentSide` (`Top`, `Right`, `Bottom`, or `Left`) and a `ContentAlign` (`Start`, `Center`, or `End`) to position content relative to their triggers.

```rust
PopoverRoot {
    PopoverTrigger { "Options" }
    PopoverContent { side: ContentSide::Bottom, align: ContentAlign::Start,
        "Display options"
    }
}
```

Source: dioxus-components-docs.md

### Sheet placement and custom close elements
Version boundary: unversioned, documented as of 2026-12-20

Set the sheet edge with `"data-side": SheetSide::Left.as_str()` or another `SheetSide`, with right as the default. `SheetClose` normally renders a button, and its `as` callback can render another element by spreading the supplied attributes to retain the close handler.

```rust
Sheet {
    open: open(),
    "data-side": SheetSide::Left.as_str(),
    SheetClose {
        as: |attributes| rsx! { a { href: "#", ..attributes, "Close" } }
    }
}
```

Source: dioxus-components-docs.md

### Sidebar state and collapse modes
Version boundary: unversioned, documented as of 2026-12-20

`SidebarProvider` supplies state and the Cmd/Ctrl+B toggle. Set the `Sidebar` collapse mode to `SidebarCollapsible::Offcanvas` to hide the rail, `Icon` to keep an icon strip, or `None` for a static sidebar.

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

Source: dioxus-components-docs.md

### Custom sidebar controls
Version boundary: unversioned, documented as of 2026-12-20

`SidebarTrigger`, `SidebarGroupLabel`, `SidebarGroupAction`, `SidebarMenuButton`, `SidebarMenuAction`, and `SidebarMenuSubButton` accept an `as` renderer. Spread its attributes into the custom element to keep merged attributes, state data, and handlers.

```rust
SidebarMenuButton {
    is_active: true,
    as: |attrs| rsx! { a { href: "/inbox", ..attrs, "Inbox" } }
}
```

Source: dioxus-components-docs.md

### Toast context and keyboard focus
Version boundary: unversioned, documented as of 2026-12-20

Wrap the calling UI with `ToastProvider` and obtain its API with `consume_toast()` to send a toast with `ToastOptions`. Users can focus toast messages with F6.

```rust
ToastProvider {
    button {
        onclick: |_| {
            consume_toast().error(
                "Save failed".to_string(),
                ToastOptions::new().description("Try again"),
            );
        },
        "Show error"
    }
}
```

Source: dioxus-components-docs.md

## Pickers, menus, and lists

### Observing avatar image state
Version boundary: unversioned, documented as of 2026-12-20

`ImageAvatar` takes fallback content as children and reports loading, loaded, and failed states through `on_state_change: |state: AvatarState| { /* … */ }`.

Source: dioxus-components-docs.md

### Calendar selection and displayed month
Version boundary: unversioned, documented as of 2026-12-20

`Calendar` separates `selected_date` and its `on_date_change` callback (`Option<CalendarDate>`) from `view_date` and `on_view_change` (`CalendarDate`). Styled `Calendar` and `RangeCalendar` render the full month UI by default, and `Calendar` accepts `month_count` to configure the number of views.

```rust
Calendar {
    selected_date,
    on_date_change: |_: Option<CalendarDate>| {},
    view_date,
    on_view_change: |_: CalendarDate| {},
    month_count: 2,
}
```

Source: dioxus-components-docs.md

### Date picker input and calendar
Version boundary: unversioned, documented as of 2026-12-20

Styled `DatePicker` and `DateRangePicker` render the input, trigger, popover, and calendar by default. On `DatePicker`, `on_value_change` receives `Option<Date>` for keyboard entry or calendar selection, and the optional placeholder callbacks format the day, month, and year fields.

```rust
DatePicker {
    selected_date,
    on_value_change: |_: Option<Date>| {},
    month_count: 1,
    on_format_day_placeholder: || "D",
    on_format_month_placeholder: || "M",
    on_format_year_placeholder: || "Y",
}
```

Source: dioxus-components-docs.md

### Combobox selection, query, and ranking
Version boundary: unversioned, documented as of 2026-12-20

`Combobox<T>` handles the selected `Option<T>` through `value` and `on_value_change`, and exposes the input separately through `query` and `on_query_change`. Filtering preserves option order, so for query-dependent ranking, control the query, sort the data before rendering, and assign each `ComboboxOption` an `index` from the sorted list.

```rust
let mut value = use_signal(|| None::<String>);
let mut query = use_signal(String::new);
rsx! {
    Combobox::<String> {
        value: Some(value.into()),
        on_value_change: move |next: Option<String>| value.set(next),
        query: Some(query()),
        on_query_change: move |next| query.set(next),
        ComboboxEmpty { "No matches" }
        ComboboxOption::<String> {
            index: 0usize,
            value: "next".to_string(),
            text_value: "Next.js",
            "Next.js"
        }
    }
}
```

Source: dioxus-components-docs.md

### Menu ordering and action values
Version boundary: unversioned, documented as of 2026-12-20

Set `index` on `ContextMenuItem` and `DropdownMenuItem` to order actions, or on `MenubarMenu` and `NavbarNav` to order the menus themselves. In all four families, the item-level `on_select` receives the item's string `value`.

Source: dioxus-components-docs.md

### Typed select options
Version boundary: unversioned, documented as of 2026-12-20

Use the same value type for `Select` and `SelectOption`. Options take an `index` and pass their typed `value` to the root's `on_value_change`.

```rust
Select::<String> {
    value: "daily",
    on_value_change: |_: String| {},
    SelectGroup {
        SelectGroupLabel { "Frequency" }
        SelectOption::<String> { index: 0, value: "daily", "Daily" }
    }
}
```

Source: dioxus-components-docs.md

### Two-thumb range sliders
Version boundary: unversioned, documented as of 2026-12-20

Use `RangeSlider` for two thumbs. Its initial range and the range returned by `on_value_change` use `std::ops::Range<f64>`.

```rust
RangeSlider {
    default_value: 20.0..80.0,
    on_value_change: |range: std::ops::Range<f64>| {
        println!("{} to {}", range.start, range.end);
    },
}
```

Source: dioxus-components-docs.md

### Sortable lists with touch and keyboard input
Version boundary: unversioned, documented as of 2026-12-20

`DragAndDropList` takes `items` for a vertically sortable list that supports drag and drop, touch, and keyboard input. Set `is_removable` to allow item removal.

Source: dioxus-components-docs.md

### Selectable and removable tags
Version boundary: unversioned, documented as of 2026-12-20

`TagGroup` provides keyboard navigation and optional selection and removal. For single selection, bind `value` and `on_value_change`, put indexed `Tag` entries inside `TagList`, and include `RemoveButton` inside removable entries.

```rust
TagGroup {
    value: Some(value.into()),
    on_value_change: move |next| value.set(next),
    TagGroupLabel { "Labels" }
    TagList {
        TagGroupEmpty { "No tags" }
        Tag { index: 0usize, value: "bug", "Bug" RemoveButton {} }
        Tag { index: 1usize, value: "feature", disabled: true, "Feature" }
    }
}
```

Source: dioxus-components-docs.md

### Rendering virtual list rows by index
Version boundary: unversioned, documented as of 2026-12-20

`VirtualList` supports dynamic-height rows, takes the total `count`, and uses `buffer` as the approximate row count to render above and below the viewport. The `render_item` callback receives the absolute row index.

```rust
VirtualList {
    count: 2000usize,
    buffer: 8usize,
    render_item: |idx: usize| rsx! {
        article { key: "{idx}", "Row {idx}" }
    },
}
```

Source: dioxus-components-docs.md
