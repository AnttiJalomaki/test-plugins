---
name: ratatui-knowledge-patch
description: Ratatui
version: "0.31.0"
license: MIT
metadata:
  author: Nevaberry
---


# Ratatui compatibility and implementation guide

Load this skill when migrating Ratatui APIs, selecting Cargo features, implementing
widgets or backends, or working on layout, terminal events, and rendering tests.
Use the quick reference for migration decisions and the topic files for details
and examples.

## Reference index

| Reference | Topics |
| --- | --- |
| [Migration and configuration](references/migration-and-configuration.md) | Crate dependencies, Rust requirements, feature selection, embedded builds, serialization, imports |
| [Architecture, state, and testing](references/architecture-state-and-testing.md) | Components, chained updates, template events, borrowed widgets, state, snapshots, bounded drawing |
| [Layout, text, and style](references/layout-text-and-style.md) | Constraints, flex, rectangles, alignment, text construction, Unicode width, styles, colors |
| [Terminal, backends, and events](references/terminal-backends-and-events.md) | Setup and cleanup, viewports, buffer presentation, cell diffs, backend integration, asynchronous input |
| [Widgets and selection](references/widgets-and-selection.md) | Blocks, shadows, tables, lists, tabs, scrollbars, paragraphs, calendars, area widgets |
| [Charts, canvas, and symbols](references/charts-canvas-and-symbols.md) | Sparklines, grouped bars, area plots, canvas markers, gauges, border symbols, symbol merging |

## Breaking changes and deprecations

### Imports, titles, and styling

- The `widgets::block` module and its `Title` type are no longer public.
  Pass strings or `Line` values to `Block::title`; use `title_top` or
  `title_bottom` for placement. Import `widgets::TitlePosition` for the former
  `block::Position`, and `widgets::BlockExt` for the extension trait.
- Use `ratatui::layout::HorizontalAlignment` in place of `Alignment`.
  The layout module also provides `VerticalAlignment`.
- Replace `Table::highlight_style` with `Table::row_highlight_style`.
  Serialized `TableState` includes `selected_column`; update manual parsers.
- Replace `LineGauge::line_set` with `filled_symbol` and `unfilled_symbol`.
  Replace `LineGauge::gauge_style` with `filled_style` and `unfilled_style`.
- Replace method-style `some_style.reset()` calls with `Style::reset()`.
  `Style` exposes shorthand methods directly, including in const contexts;
  review generic `Styled` bounds that previously accepted `Style` itself.
- With `palette`, `Color::from_hsl` takes one `ratatui::palette::Hsl` value
  instead of three scalars. HSL saturation and lightness clamp to `0.0..=1.0`;
  HSLuv saturation and lightness clamp to `0.0..=100.0`.

### Widget implementations and inference

- Migrate an `impl WidgetRef for MyWidget` relying on the old blanket
  implementation to `impl Widget for &MyWidget`, moving drawing into
  `render(self, area, buf)`.
- To retain frame calls to `render_widget_ref` or `render_stateful_widget_ref`,
  enable `unstable-widget-ref` and import `ratatui::widgets::FrameExt`.
- `StatefulWidget::State` and `StatefulWidgetRef::State` are `?Sized`.
- `List::highlight_symbol` accepts `Into<Line>` and is no longer const.
  Pass the original string or an explicit `Line` if conversion is ambiguous.
- `Bar::label` and `BarGroup::label` accept `Into<Line>`; pass strings directly
  when `.into()` becomes ambiguous. Apply the same inference fix to
  `Bar::text_value` by passing the string directly.
- If `Tabs::select(index.into())` is ambiguous, convert to `usize` explicitly.
  Give `Line::from` inputs concrete types when its added conversions cause
  ambiguity. For ambiguous `AsRef`-bounded calls in 0.30.1, give the widget an
  explicit type and check downstream blanket implementations.
- `Sparkline::data` is no longer const; configure data at runtime.
- Add a wildcard arm to matches on the non-exhaustive `ratatui::symbols::Marker`.
  Unused constants were also removed from `ratatui::symbols::braille`.

### Layout and backend changes

- Switch previous `Flex::SpaceAround` layouts to `Flex::SpaceEvenly` to retain
  equal interior and edge gaps. `SpaceAround` now makes interior gaps twice
  the edge spacing.
- `Rect::area()` returns `u32`; independently clamped rectangle dimensions
  allow areas greater than `u16::MAX`.
- Rectangle iterator fields are private. Use `rect.positions()` for cells
  and public constructors for `Columns` and `Rows`.
- A custom `Backend` must define `type Error` and implement `clear_region`.
  Generic forwarding code can return `Result<(), B::Error>` for `B: Backend`;
  `TestBackend::Error` is `core::convert::Infallible`.
- With `scrolling-regions`, custom backends need `scroll_region_up` and
  `scroll_region_down`. Each should restore the default scrolling region.
- Custom shadow `CellEffect` implementations must be `Send + Sync`.
  Captured state passed to `Shadow::custom` must satisfy the same bounds.

## Dependencies and feature selection

Third-party widget crates can depend on `ratatui-core` for `Widget`,
`StatefulWidget`, `Buffer`, and `Rect`; use `ratatui-widgets` when built-in
widgets are also needed. Ratatui 0.30 requires Rust 1.86.0; Ratatui 0.30.1
requires Rust 1.88.0.

For `no_std`, disable default features and select compatible features.
Enable `portable-atomic` for targets without native atomics; targets with
native atomics can leave it disabled, and `std` builds use standard atomics.
The feature guidance distinguishes the earlier `std` requirement for `palette`
and `serde` from their later availability without `std`. A layout cache with
`std` disabled needs a target-appropriate `critical-section` implementation.

On `std` builds with defaults disabled, enable `layout-cache` to use
`Layout::init_cache` or `Layout::DEFAULT_CACHE_SIZE`. The cache is opt-in in
`ratatui-core`. The initializer takes a nonzero capacity and returns `()`.

With defaults disabled, enable `macros` for `span!`, `line!`, and `text!`;
enable `widget-calendar` for the calendar or `all-widgets` for the widget group.
The calendar is enabled by default. In `no_std`, supply the date from the
application because `CalendarEventStore::today()` requires `std`.
If enabling the calendar and pinning `time`, use 0.3.37 or later.

Select Crossterm with `crossterm_0_28` or `crossterm_0_29`; the latest is the
default and wins when both are enabled. Use backend APIs through
`ratatui::crossterm`, `ratatui::termion`, or `ratatui::termwiz` with the
corresponding feature. Enable `termina` for the `ratatui-termina` backend.

## Terminal setup, drawing, and input

`ratatui::run` initializes the default terminal, passes a `&mut DefaultTerminal`
to the callback, restores the terminal when it completes, and returns its result.
`ratatui::init()` installs a panic hook that restores the terminal;
`ratatui::restore()` returns `()` and reports restoration errors to stderr.

With `crossterm`, use `ratatui::try_init` or `try_init_with_options` for fallible
setup and `try_restore` for fallible restoration. Save the drawing result before
restoring so a draw error still reaches cleanup.

`Terminal::try_draw` takes a callback returning `Result<(), E>`, with `E`
convertible to the backend error type. A callback error returns before the new
frame is presented, after any required autoresize.

Use `Terminal::apply_buffer()` to apply and flush writes to the current buffer
when rendering outside `Terminal::draw`. The terminal reference also gives the
manual presentation sequence for ratatui-core 0.1.0.

`Terminal::insert_before(height, draw_fn)` only affects `Viewport::Inline`.
Its callback gets a writable buffer with the requested rows; inserted lines
push the viewport down and then move content above it into scrollback.
Enable `scrolling-regions` to avoid flicker during insertion.

For asynchronous Crossterm input, enable `event-stream` on the same Crossterm
version Ratatui selects. Create one `EventStream` and await `StreamExt::next()`.
The component template defaults to four ticks and 60 render events per second,
forwards only key presses, and opts into mouse capture and paste explicitly.

## Layout, text, and selection

Constraints take priority in this order: `Min`, `Max`, `Length`, `Percentage`,
`Ratio`, then `Fill`. `Constraint::Ratio` takes `u32` operands.
Use `area.layout(&layout)` for an inferred fixed array, `area.try_layout(&layout)`
or `layout.try_areas(area)` to handle count mismatches, and
`area.layout_vec(&layout)` when the count varies at runtime.

`Layout::spacing(-1)` overlaps neighboring segments by one cell; the last border
drawn overwrites a shared cell. `Cell::merge_symbol` with `MergeStrategy::Exact`
combines overlapping box-drawing glyphs. `Layout::split_with_spacers(area)`
returns segment and spacer rectangles, including gaps at the ends.

`left += right` appends text lines, preserving their styles and alignment while
retaining the left-hand `Text`'s top-level style and alignment.
With `UnicodeWidthStr` in scope, use `width_cjk()` for wide ambiguous-width
characters. Measure joined emoji as a whole; Ratatui counts halfwidth dakuten
and handakuten as one cell each, so `unicode-width` alone may differ.

Use `TableState::select_column` or `select_cell` for column or cell selection.
Highlights apply in row, column, then cell order; later settings win for the same
style property. `HighlightSpacing::Always` keeps columns stationary as selection
changes. A cell's `column_span` defaults to one and can span multiple columns.

`Tabs::select(None)` clears tab selection. A styled `Line` passed to
`List::highlight_symbol` can style the symbol independently.
Read a `ScrollbarState` with `get_position()`; `position(index)` remains a setter.
Use separate scrollbar states for each axis and pass paragraph offsets in
`(vertical_offset, horizontal_offset)` order.

## Rendering patterns and visual data

Implement `Widget` for `&mut MyWidget` to mutate the same widget during rendering.
A parent `StatefulWidget` can retain child state and pass its field and the same
buffer to the child's render method. `Option<W>` implements `Widget` when `W`
does, and `None` leaves the area untouched.

For sparklines, `Option<u64>` distinguishes missing values from zeroes;
`SparklineBar` allows per-bar styling. `BarChart::grouped` accepts groups with
labels and bars together. For filled chart areas, use `GraphType::Area` and
the dataset's `fill_to_y`; canvas area drawing uses `canvas::FilledLine`.

Canvas quadrant, sextant, and octant markers provide 2×2, 2×3, and 2×4 pixels
per cell. Custom marker glyphs are supported. `Chart` axis labels render only
when at least two labels are supplied.

For direct buffer writes, intersect the render area with `buf.area`, zip lines
with the clipped rows, and pass each row's width to `Buffer::set_line`.
Snapshot a fixed-size draw through `TestBackend` with `insta::assert_snapshot!`.
Its displayed rows capture glyphs and spacing; color-only or modifier-only
changes leave that snapshot unchanged.
