# Blocks, editor, and styles

## Building blocks and patterns

### PHP blocks and patterns

**PHP-only blocks and patterns**

*Attribution: `7.0`.*

Build blocks and patterns entirely in PHP on the server and use the Block API to register them automatically.

**PHP block auto-registration**

*Attribution: `7.0-guide`.*

Set `supports.autoRegister` together with a PHP render callback to expose a server-registered block in the editor. The editor can generate DataForm inspector controls from its attributes.

```php
add_action( 'init', static function () {
    register_block_type( 'example/message', array(
        'supports'        => array( 'autoRegister' => true ),
        'render_callback' => static function () {
            return '<p>Hello from PHP.</p>';
        },
    ) );
} );
```

### Callback-generated block variations in 6.5

*Attribution: `core-field-guides`.*

`WP_Block_Type` can generate variations through its `variation_callback`. Use `get_block_type_variations` to filter the returned list instead of modifying a block type's variations by reference.

### Content-only defaults for patterns

*Attribution: `7.0-guide`.*

Unsynced patterns default to `contentOnly` editing, so declare `"role": "content"` on editable attributes in a nested custom block's `block.json` to keep them available. Set `disableContentOnlyForUnsyncedPatterns` to restore unrestricted editing for unsynced patterns.

```php
add_filter( 'block_editor_settings_all', static function ( $settings ) {
    $settings['disableContentOnlyForUnsyncedPatterns'] = true;
    return $settings;
} );
```

### Block inspector list view

*Attribution: `7.0-guide`.*

Declare `"supports": { "listView": true }` in `block.json` to add a List View tab for the block to its inspector.

### DataForm block inspector in 7.2 Beta 1

*Attribution: `2026-10-wordpress-release-notes`.*

The editor introduces a DataForm-powered block settings inspector. Test custom block controls and inspector extensions against it. [DataForm inspector testing guide](https://make.wordpress.org/core/2026/09/17/call-for-testing-dataform-editor-inspector/)

### Editable blocks in Custom HTML

*Attribution: `7.1-guide`.*

Supported blocks can remain editable inside the Custom HTML block's preview.

### Bindings and Pattern Overrides

**Pattern Overrides for custom blocks**

*Attribution: `7.0-guide`.*

Use `block_bindings_supported_attributes` to opt custom block attributes into bindings and Pattern Overrides. For static blocks with complex bound attributes the HTML API cannot apply, use a render callback to write the bound values into the markup.

**Per-block binding attributes in 6.9**

*Attribution: `core-field-guides`.*

Use `block_bindings_supported_attributes_{$block_type}` to change the attributes eligible for bindings on one block type. For example, use `block_bindings_supported_attributes_core/paragraph` to target the Paragraph block.

**Binding source formats**

*Attribution: `7.0-guide`.*

Available binding sources can be filtered by attribute format. The Navigation Link block can use a dynamic URL.

### Block Hooks for custom post types

*Attribution: `7.0-guide`.*

Block Hooks now run through the REST controller for content-like custom post types, so REST responses for those types can include hooked blocks.

### Per-post-type autosave support in 6.6

*Attribution: `core-field-guides`.*

Autosave can be disabled independently of support for the editor. Update a post type after it has been registered.

```php
remove_post_type_support( 'my_post_type', 'autosave' );
```

### Streaming block parsing in 6.9

*Attribution: `core-field-guides`.*

Use `WP_Block_Processor` to walk serialized block markup and inspect its structure, including nested blocks and decoded attributes, while preserving the document text.

## Templates, queries, and navigation

### Main query in singular block templates in 6.4

*Attribution: `core-field-guides`.*

WordPress wraps singular block template output, such as `single.html` and `page.html`, in the main query loop. Blocks inside those templates can use the current post context directly.

### Excluding sticky posts from Query Loop

*Attribution: `6.8`.*

The Query Loop block can exclude sticky posts, so a separate featured-posts section can display them without duplicating them in the main list.

### Excluding the current post from Query Loop

*Attribution: `7.1-guide`.*

Enable the Query Loop option to exclude the post being viewed, for example when showing related posts on a single-post template.

### Breadcrumbs and Icons blocks

*Attribution: `7.0`.*

Use the Breadcrumbs block to add hierarchical site navigation and the Icons block to insert icons in a layout.

### Breadcrumb trail filters in 7.0

*Attribution: `core-field-guides`.*

The Breadcrumbs block exposes filters to add, remove, or modify trail items and choose which taxonomy and terms appear. [Breadcrumb block filters](https://make.wordpress.org/core/2026/03/04/breadcrumb-block-filters/)

### Block-based navigation overlays

*Attribution: `7.0`.*

Build a navigation menu overlay from blocks or patterns. The overlay can have its own layout, typography, and close button.

### Calendar support for custom post types

*Attribution: `6.8-guide`.*

`get_calendar()` can display entries for a custom post type. Use the `get_calendar_args` filter to adjust its arguments.

### Random post redirects in 7.2 Beta 1

*Attribution: `2026-10-wordpress-release-notes`.*

WordPress provides a dedicated URL that redirects visitors to a randomly selected post. [Random content redirect ticket](https://core.trac.wordpress.org/ticket/64498)

## Theme styles, typography, and responsive layouts

### Style Book in classic themes

*Attribution: `6.8`.*

Classic themes that declare `editor-styles` support or provide a `theme.json` file can use the Style Book under Appearance > Design. It previews how CSS and Customizer changes affect theme styles.

### Font management across themes

*Attribution: `7.0`.*

Use the dedicated font management page to install, upload, and manage fonts in block, hybrid, and classic themes.

### Per-block CSS in the post editor

*Attribution: `7.0`.*

Add custom CSS to individual blocks directly in the post or page editor.

### Fit text to container

*Attribution: `6.9`.*

Enable Fit text to container in the Typography settings of a Paragraph or Heading block to scale its font size automatically to fill the container.

### Responsive styles and visibility

**Responsive styles in the Site Editor**

*Attribution: `7.1`.*

Set styles for different screen sizes in Global Styles or in an individual block’s settings. Preview the changes at different viewport sizes in the editor.

**Theme-defined breakpoints**

*Attribution: `7.1`.*

Block themes can set mobile and tablet breakpoints in `theme.json`. These override the defaults used by responsive styling and block visibility.

**Responsive block visibility**

*Attribution: `7.0`.*

Use a block's visibility controls to hide it at selected device sizes while keeping it visible at other sizes.

### Dimensions and button interaction states

**Dimension presets and button states**

*Attribution: `7.0-guide`.*

Block supports now include width and height, and `theme.json` can define reusable presets for width, height, and minimum height. Styles for `core/button` in `theme.json` can target `:hover`, `:focus`, `:focus-visible`, and `:active`.

**Button interaction styles in the editor**

*Attribution: `7.1`.*

Set hover, focus, and active styles in the editor’s style controls for an individual Button block or for all buttons.

**Minimum width block support**

*Attribution: `7.1-guide`.*

Custom blocks can opt into minimum-width controls through their block metadata.

### Paragraph typography

*Attribution: `7.0-guide`.*

Paragraph text can flow into columns. Custom blocks can opt into the `textIndent` typography support.

### Custom style states

*Attribution: `7.1-guide`.*

Global Styles supports custom block style states in addition to standard interaction states.

### Text shadows and presets

**Text shadows in Global Styles**

*Attribution: `7.1-guide`.*

Themes can set text shadows through Global Styles.

**Text shadow presets and block controls in 7.2 Beta 1**

*Attribution: `2026-10-wordpress-release-notes`.*

Set text shadows in individual block settings or define reusable text shadow presets in `theme.json`. [WordPress 7.2 Beta 1 release](https://wordpress.org/news/2026/10/wordpress-7-2-beta-1-is-ready-for-download-and-testing/)

### Background gradient block support

*Attribution: `7.1-guide`.*

Opt a custom block into background gradient controls with `supports.background.gradient` in `block.json`.

```json
{
  "supports": {
    "background": {
      "gradient": true
    }
  }
}
```

### Global Styles controls in 7.2 Beta 1

*Attribution: `2026-10-wordpress-release-notes`.*

Use the Customized filter to find blocks with modified styles. The block inspector displays inherited Global Styles values, and Global Styles adds controls for styling form elements. [WordPress 7.2 Beta 1 release](https://wordpress.org/news/2026/10/wordpress-7-2-beta-1-is-ready-for-download-and-testing/)

### Ipsum default theme in the 7.2 prereleases

*Attribution: `2026-11-wordpress-release-notes`.*

Ipsum is the new default theme for WordPress 7.2. As of Beta 5, its view transitions respect the visitor’s reduced-motion preference. [WordPress 7.2 Beta 5 release](https://wordpress.org/news/2026/11/wordpress-7-2-beta-5/)

## Gallery, audio, tabbed content, and video

### Gallery lightbox slideshows

*Attribution: `7.0`.*

The Gallery block can open its images as a lightbox slideshow.

### Responsive Gallery settings in 7.2 Beta 1

*Attribution: `2026-10-wordpress-release-notes`.*

The Gallery block lets editors set columns, image cropping, and aspect ratios for different viewport sizes. [Responsive Gallery settings](https://github.com/WordPress/gutenberg/pull/82003)

### Playlist block

*Attribution: `7.1`.*

Combine multiple audio tracks in a Playlist block and optionally display a waveform during playback.

### Tabs block

*Attribution: `7.1`.*

Use the Tabs block to group related content into panels readers can switch between.

### Video embeds in the Cover block in 7.0

*Attribution: `core-field-guides`.*

The Cover block can use a video embed as a section background.

## Reviewing content and collaborating

### Visual Revisions

*Attribution: `7.0-guide`.*

Use the slider in the post or page editor to compare two saved revisions. Select a change in the document inspector to jump to its location.

### Notes and conversations

**Block Notes**

*Attribution: `6.9`.*

In the post editor, collaborators can attach feedback to individual blocks in posts and pages.

**Inline Notes and mentions**

*Attribution: `7.1`.*

Attach a note to selected text or start multiple conversations on a single block. Notes support rich text and links, and typing `@` lets you mention and notify a collaborator.

**Notes in the editor canvas in 7.2 Beta 1**

*Attribution: `2026-10-wordpress-release-notes`.*

Notes appear in the canvas margin, so editors can keep them open alongside the block settings sidebar. Open Notes from the editor toolbar and use emoji reactions on notes. [WordPress 7.2 Beta 1 release](https://wordpress.org/news/2026/10/wordpress-7-2-beta-1-is-ready-for-download-and-testing/)
