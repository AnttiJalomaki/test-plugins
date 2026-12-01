# Media and administration

Version and batch attributions are attached to the guidance they qualify.

## Media editing, processing, and delivery

### Media editor

*Attribution: 7.1.*

The Crop button now opens a media editor dialog with freeform and aspect-ratio cropping, horizontal and vertical flipping, fine and snap rotation, and metadata editing.

### Browser media processing and REST image sizes

**Browser-based media processing (7.1).**

Image compression, resizing, and thumbnail generation now run in the browser. The media workflow supports AVIF, HEIC, and HDR gain maps and offers opt-in GIF-to-video conversion.

**REST support for browser-generated image sizes (7.1-guide).**

The REST sideload endpoint can validate image dimensions and register a single sideloaded file under multiple image sizes. Attachment responses expose encoding quality by size so clients can generate variants before upload.

### Browser-based Media Library uploads in 7.2 Beta 1

*Attribution: 2026-10-wordpress-release-notes.*

Uploads through the Media Library can resize, compress, and convert images in the browser before sending them to WordPress. [Media Library processing ticket](https://core.trac.wordpress.org/ticket/65661)

### Media filenames during transformations in 7.2 RC3

*Attribution: 2026-11-wordpress-release-notes.*

The block editor preserves filenames during media transformations. [WordPress 7.2 RC3 release](https://wordpress.org/news/2026/11/wordpress-7-2-release-candidate-3/)

### Filesize metadata in REST attachment responses

*Attribution: 7.1-guide.*

The REST attachments controller now tolerates non-integer filesize metadata when building attachment responses.

### Progressive intermediate images in 6.5

*Attribution: core-field-guides.*

Intermediate JPEG sizes use baseline output by default. To request progressive encoding when supported by the image editor, enable `image_save_progressive`.

```php
add_filter( 'image_save_progressive', '__return_true' );
```

### Image alt text from IPTC

*Attribution: 7.0-guide.*

Use `wp_get_image_alttext()` to read alt text from an image's IPTC metadata.

### Media Library pagination

*Attribution: 7.1.*

The Media Library defaults to infinite scrolling. Each user can switch back to pagination.

## Media blocks, fonts, and SVG icons

### Gallery lightbox slideshows

*Attribution: 7.0.*

The Gallery block can open its images as a lightbox slideshow.

### Responsive Gallery settings in 7.2 Beta 1

*Attribution: 2026-10-wordpress-release-notes.*

The Gallery block lets editors set columns, image cropping, and aspect ratios for different viewport sizes. [Responsive Gallery settings](https://github.com/WordPress/gutenberg/pull/82003)

### Playlist block

*Attribution: 7.1.*

Combine multiple audio tracks in a Playlist block and optionally display a waveform during playback.

### Video embeds in the Cover block in 7.0

*Attribution: core-field-guides.*

The Cover block can use a video embed as a section background.

### Font management across themes

*Attribution: 7.0.*

Use the dedicated font management page to install, upload, and manage fonts in block, hybrid, and classic themes.

### Public SVG Icon API

*Attribution: 7.1.*

Use `wp_register_icon_collection()` and `wp_register_icon()` to make custom SVG icons available in the editor’s icon library. Use `wp_get_icon()` to retrieve an icon in PHP.

## Dashboard navigation and interface extensions

### Command Palette access

**Dashboard-wide Command Palette (6.9).**

Open the Command Palette from any dashboard screen, including Plugins, to navigate to other admin screens or jump to an editor.

**Command Palette button in 7.0 (core-field-guides).**

Logged-in dashboard users can open the Command Palette from the `⌘K` or `Ctrl+K` button in the top admin bar.

### Admin bar in editors and toolbar navigation

**Admin bar in editors (7.1).**

The admin bar now stays visible across all editors, including the post editor and Site Editor.

**Toolbar extensions during editor navigation (7.1-guide).**

Custom admin-bar items can encounter client-side navigation in the editors. Refresh screen-specific item state when the screen changes.

### Admin interface theming

*Attribution: 7.1.*

Use the `ThemeProvider` React component and semantic design tokens to style custom admin interfaces, including color, corner roundness, and cursor styles.

### Modern admin color scheme in 7.0

*Attribution: core-field-guides.*

The color scheme picker offers Modern, which also supplies styles for the Customizer and multisite signup.

### Dashboard view transitions in 7.0

*Attribution: core-field-guides.*

Cross-document transitions run when navigation changes the active wp-admin submenu. The transitions respect the operating system's reduced-motion preference.

### Accessible admin tooltips

*Attribution: 7.1.*

Use `wp_get_tooltip()` and `wp_get_toggletip()` to add accessible tooltips and toggletips in admin interfaces.

### Admin bar skip link in 7.2 RC1

*Attribution: 2026-11-wordpress-release-notes.*

The WordPress admin bar includes a skip link for keyboard navigation. [WordPress 7.2 RC1 release](https://wordpress.org/news/2026/11/wordpress-7-2-release-candidate-1/)

### Post list table row headers

*Attribution: 7.1-guide.*

Post list tables use updated row-header markup. Check custom CSS and JavaScript selectors that target those headers.

### Settings API section heading IDs

*Attribution: 7.1-guide.*

Section titles generated by the Settings API now have HTML IDs that plugins can target with links or selectors.

### Plugin list status tabs

*Attribution: 7.0-guide.*

Custom statuses added through `plugins_list` appear as filter tabs on the Plugins screen. Use `plugins_list_status_text` to customize the tab labels.

### Bundled jQuery UI

*Attribution: 7.1-guide.*

Core ships jQuery UI 1.14.2. Check custom widgets and CSS overrides that depend on its behavior or styling.

### Admin icons in 7.2 Beta 1

*Attribution: 2026-10-wordpress-release-notes.*

The admin bar and sidebar switch from Dashicons to the WordPress icon library. This affects plugin CSS and JavaScript that target core Dashicon elements in those areas. [Admin icon changes](https://github.com/WordPress/wordpress-develop/pull/12270)

### Admin asset loading in 7.2 Beta 1

*Attribution: 2026-10-wordpress-release-notes.*

WordPress loads admin scripts and stylesheets individually. It can also prefetch resources for a likely next admin screen before the user navigates there. [Admin asset loading ticket](https://core.trac.wordpress.org/ticket/57548)

## Accounts, privacy requests, and update management

### Default roles for new users

*Attribution: 7.0-guide.*

The default-role selector in Settings > General excludes Administrator and Editor, and Site Health flags existing sites that use one of those defaults. Customize the exclusions with `default_role_dropdown_excluded_roles`.

### Multisite spam status

*Attribution: 7.0-guide.*

On Multisite, flag spam accounts and their sites separately. WordPress no longer marks a site as spam when its account is flagged.

### Scheduled personal-data request cleanup

*Attribution: 7.1-guide.*

WordPress now runs personal-data request cleanup through WP-Cron.

### User ID type for personal-data requests

*Attribution: 7.1-guide.*

`WP_User_Request` now returns its user ID as the documented type. Review strict comparisons that relied on the previously returned type.

### Selective translation updates in 7.2 Beta 4

*Attribution: 2026-11-wordpress-release-notes.*

Dashboard > Updates lists available translation updates individually, so administrators can select which ones to install. [Translation update management](https://core.trac.wordpress.org/ticket/42281)

### Application password creation emails in 7.2 Beta 5

*Attribution: 2026-11-wordpress-release-notes.*

WordPress sends an email notification when an application password is created. This affects sites that provision credentials for integrations through application passwords. [WordPress 7.2 Beta 5 release](https://wordpress.org/news/2026/11/wordpress-7-2-beta-5/)
