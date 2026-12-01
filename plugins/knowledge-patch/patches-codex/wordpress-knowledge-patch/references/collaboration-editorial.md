# Collaboration and editorial behavior

Version and batch attributions are attached to the guidance they qualify.

## Editor canvas and extension compatibility

### Post editor iframe behavior and legacy meta boxes

**Post editor iframe compatibility (7.0-guide).**

The post editor uses an iframe when every block inserted in the current post uses Block API version 3 or later. Inserting a block that uses an earlier API version makes the editor run outside the iframe for that post.

**Post editor iframe for all themes (7.1).**

The post editor now runs its canvas in an iframe for all themes. Viewport units and media queries in content styles resolve against the editor canvas.

**Legacy meta boxes in the iframed post editor (7.1-guide).**

The post editor keeps its canvas in the iframe when plugins register legacy meta boxes. Use the canvas document for content DOM access and load content styles inside the iframe.

### Editor component spacing

*Attribution: 7.0-guide.*

Editor components now default to margin-free styles. Set spacing explicitly wherever a custom editor interface relied on component bottom margins.

### Custom Site Editor pages

*Attribution: 7.0.*

Plugins can build custom Site Editor pages with the `wordpress/boot` package. The Site Editor provides routing and route validation.

### React upgrade deferred beyond 7.1

*Attribution: core-field-guides.*

WordPress deferred the core React 19 upgrade beyond 7.1. The Gutenberg plugin carries the React 19 experiment.

### Editor JavaScript linting

*Attribution: 7.0-guide.*

The bundled code editor uses Espree in place of Esprima, which enables ES6 syntax in JavaScript linting.

## Review and feedback

### Block Notes, inline conversations, and canvas Notes

**Block Notes (6.9).**

In the post editor, collaborators can attach feedback to individual blocks in posts and pages.

**Inline Notes and mentions (7.1).**

Attach a note to selected text or start multiple conversations on a single block. Notes support rich text and links, and typing `@` lets you mention and notify a collaborator.

**Notes in the editor canvas in 7.2 Beta 1 (2026-10-wordpress-release-notes).**

Notes appear in the canvas margin, so editors can keep them open alongside the block settings sidebar. Open Notes from the editor toolbar and use emoji reactions on notes. [WordPress 7.2 Beta 1 release](https://wordpress.org/news/2026/10/wordpress-7-2-beta-1-is-ready-for-download-and-testing/)

### Visual Revisions

*Attribution: 7.0-guide.*

Use the slider in the post or page editor to compare two saved revisions. Select a change in the document inspector to jump to its location.

## Post editing and notifications

### Per-post-type autosave support in 6.6

*Attribution: core-field-guides.*

Autosave can be disabled independently of support for the editor. Update a post type after it has been registered.

```php
remove_post_type_support( 'my_post_type', 'autosave' );
```

### Saving custom fields in Bulk Edit in 6.3

*Attribution: core-field-guides.*

Use the `bulk_edit_posts` action to save additional data after WordPress processes the bulk edit. The hook runs before WordPress returns the results, so custom fields can be saved as part of the same request.

### Final control over post-author notifications

*Attribution: 7.1-guide.*

The `notify_post_author` filter now has the final say on whether WordPress sends a post-author notification. This disables those notifications site-wide.

```php
add_filter( 'notify_post_author', '__return_false' );
```
