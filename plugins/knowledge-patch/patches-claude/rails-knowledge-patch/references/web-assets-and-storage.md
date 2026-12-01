# Web, Assets, and Storage

## Requests, routes, and controller actions

### Browser version guards (7.2)

New applications set `allow_browser versions: :modern` in `ApplicationController`, and custom guards accept a hash of per-browser minimum versions or `false` to block a browser. The guard allows unknown browsers and requests without a User-Agent header and serves `public/406-unsupported-browser.html` with HTTP 406 for blocked requests.

```ruby
class MessagesController < ApplicationController
  allow_browser versions: { safari: 16.4, ie: false }, only: :show
end
```

### Query-string parsing and redirects (8.1)

Leading brackets are preserved in parameter names (`[foo][bar]=baz` becomes `{ "[foo]" => { "bar" => "baz" } }`). Only `&` separates query parameters, and `config.action_dispatch.ignore_leading_brackets` is deprecated. New apps enable verbose development redirect logs, which existing apps can enable with `config.action_dispatch.verbose_redirect_logs = true` in `config/environments/development.rb`.

### Controller actions with leading underscores (8.1.1)

Public controller methods whose names begin with `_` can serve as actions again. For example, `get "/reports/preview", to: "reports#_preview"` can route to `ReportsController#_preview`.

### Unknown HTTP methods (2026-09-rails-rails-release-notes)

Rails 7.2.4 maps `ActionController::UnknownHttpMethod` to HTTP 405 Method Not Allowed.

### Blank optional route segments (2026-09-rails-rails-release-notes)

`url_for` omits optional route segments whose value is a blank string, just as it does for `nil`. Required segments retain their existing handling.

### Lazy loading of mounted route helpers (2026-09-rails-rails-release-notes)

Calling `main_app` or an engine’s mounted route proxy triggers route drawing on first use. Check `Rails.application.routes_reloader.loaded` to see whether routes have been loaded.

## Templates, forms, and response formats

### Generated PWA templates (7.2)

New applications generate manifest and service worker templates under `app/views/pwa` that can render dynamically with ERB. The generated routes file defines their routes at the application root.

### Markdown responses (8.1-guide)

Use `format.md` in `respond_to` to handle Markdown requests. `render markdown:` can take an object whose `to_markdown` method returns the response body.

```ruby
class Page < ApplicationRecord
  def to_markdown
    body
  end
end

class PagesController < ApplicationController
  def show
    page = Page.find(params[:id])
    respond_to do |format|
      format.md { render markdown: page }
    end
  end
end
```

### Autocomplete on hidden form-builder fields (8.1.1)

With `config.action_view.remove_hidden_field_autocomplete = true`, calls such as `form.hidden_field :draft_id` now omit Rails’ default `autocomplete="off"` attribute.

### HTML safety of `SafeBuffer#%` (7.2.3.1)

Formatting an unsafe `ActiveSupport::SafeBuffer` with `%` now preserves its unsafe status. The result still reports `html_safe?` as `false`.

### Blank names in tag attributes (7.2.3.1)

Action View tag helpers now omit attributes with blank names when rendering HTML.

### Multiline strict locals (2026-09-rails-rails-release-notes)

Rails 7.2.4 accepts a strict-locals declaration split across lines in an ERB template.

```erb
<%# locals: (title:,
              subtitle: nil) %>
```

## Propshaft assets and JavaScript compatibility

### Rails UJS removal (7.2)

Action View removed the deprecated `@rails/ujs` in favor of Turbo.

### Propshaft asset URLs in JavaScript (8.0-guide)

Use `RAILS_ASSET_URL` inside JavaScript processed by Propshaft to resolve a logical asset path to its digested URL.

```js
const iconUrl = RAILS_ASSET_URL("/icons/trash.svg");
```

### Propshaft pre-digested filenames (8.0-guide)

Name an already fingerprinted file `bundle-abc12345.digested.js` to keep its filename through precompilation. This lets a bundle and its source map preserve their references to each other.

### Propshaft subresource integrity (8.0-guide)

Set `config.assets.integrity_hash_algorithm = "sha384"` and pass `integrity: true` to `stylesheet_link_tag` or `javascript_include_tag`. Propshaft also accepts `sha256` and `sha512`, and omits the generated hashes on production HTTP responses.

```erb
<%= stylesheet_link_tag :app, integrity: true %>
```

`:app` includes stylesheets under `app/assets`. Use `:all` to include stylesheets across the load path.

## Turbo refreshes and Action Cable

### Morphing source-backed frames (hotwire-morphing)

During a morphing page refresh, Turbo reloads a frame marked `refresh="morph"` from its `src` and morphs the frame contents. This lets content fetched after the initial page render, such as a paginated list, refresh from its own endpoint.

```html
<turbo-frame id="results" src="/results?page=2" refresh="morph"></turbo-frame>
```

### Per-stream refresh settings (hotwire-morphing)

A Turbo Stream with `action="refresh"` triggers a refresh of the current page. Set `method` to `morph` or `replace` and `scroll` to `preserve` or `reset` to control how that refresh renders and handles scroll position.

```html
<turbo-stream action="refresh" method="morph" scroll="preserve"></turbo-stream>
```

### Debounced refresh broadcasts (hotwire-morphing)

Declare `broadcasts_refreshes` on a model and subscribe to the record with `turbo_stream_from`. Changes to an associated record can trigger the parent's refresh broadcast through `touch: true`, and consecutive refresh broadcasts are debounced so that only the last signal in a burst reaches subscribers.

```ruby
class Board < ApplicationRecord
  broadcasts_refreshes
end

class Card < ApplicationRecord
  belongs_to :board, touch: true
end
```

```erb
<%= turbo_stream_from @board %>
```

### Redis 6 client support in Action Cable (2026-09-rails-rails-release-notes)

The Action Cable Redis subscription adapter supports version 6 of the `redis` gem.

## Streaming response state and IO

### Live streaming execution state (8.1)

Since 8.1.2, set `config.action_controller.live_streaming_excluded_keys = [:active_record_connected_to_stack]` to give the `ActionController::Live` streaming thread its own database role and shard context. By default the streaming thread shares all execution-state keys from the parent thread.

### Action Controller Live load hook (2026-09-rails-rails-release-notes)

Register streaming extensions with `ActiveSupport.on_load(:action_controller_live) { ... }` to apply them when `ActionController::Live` loads.

### Copying IO to a response stream (2026-09-rails-rails-release-notes)

`IO.copy_stream(source_io, response.stream)` works with both ordinary response buffers and `ActionController::Live` streams. Their `write` methods return the number of bytes accepted.

## Active Storage metadata, ranges, keys, and authorization

### Direct-upload metadata filtering (7.2.3.1)

Active Storage filters client-supplied blob metadata when creating direct uploads. Set application-controlled metadata on the server.

### Blob range limits and disk key handling (7.2.3.1; 8.1)

(7.2.3.1) Applications can configure the maximum size of a byte range that Active Storage streams for a blob.

(8.1) Rails 8.1.2.1 accepts a single byte range per request and defaults to a 100 MB limit on blob ranges. Disk keys containing dot segments or resolving outside the storage root raise `InvalidKeyError`, and `DiskService#delete_prefixed` treats glob characters literally.

(7.2.3.1) Disk storage keys containing null bytes or incompatible encodings now consistently raise `InvalidKeyError`. `DiskController` catches that exception and returns an HTTP error response.

### GCS IAM authorization (8.1)

Rails 8.1.2 restores Application Default Credentials for GCS IAM URL signing. Set `ActiveStorage::Blob.service.iam_client.authorization = credentials` to supply credentials scoped to Active Storage's GCS IAM client.

### Attachment proxy JSON (2026-09-rails-rails-release-notes)

A `has_one_attached` proxy’s `as_json` returns the attachment record’s JSON or `nil` when empty. A `has_many_attached` proxy returns an array of attachment records’ JSON.

## Image processing formats and dependencies

### libvips restrictions and backend gems (8.1; 7.2.3.2-8.1.3.1-security; 2026-09-rails-rails-release-notes)

(8.1) Rails 8.1.3.1 blocks libvips loaders and savers marked untrusted, so variants of BMP, ICO, and PSD attachments can raise `Vips::Error`. Remove the affected MIME types from `config.active_storage.variable_content_types` to skip variant generation for them. If ruby-vips is installed, boot requires libvips 8.13+ and ruby-vips 2.2.1+.

(7.2.3.2-8.1.3.1-security) Rails 7.2.3.2 and 8.0.5.1 also apply the libvips restrictions process-wide at boot whenever `ruby-vips` is installed, even when `:mini_magick` handles variants.
With libvips, image analysis omits `width` and `height` for formats such as BMP, ICO, PSD, SVG, JPEG XL, JPEG 2000, and Netpbm, and variant output that needs a blocked saver, such as FITS, JXL, or a format delegated to ImageMagick, raises `Vips::Error`.

(2026-09-rails-rails-release-notes) With `image_processing` 2.x, install `ruby-vips` for Vips or `mini_magick` for MiniMagick. These dependencies are optional in the gem, and Rails 8.1.4 warns at boot if the configured backend gem is missing.
