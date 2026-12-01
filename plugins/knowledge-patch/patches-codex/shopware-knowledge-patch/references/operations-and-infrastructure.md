# Operations and infrastructure

## Installation, platform compatibility and upgrades

### Composer installation and updates

(Source: `2026-11-shopware-shopware-release-notes-3`.)

Use 6.7.16.2 for Composer installs and updates on the 6.7 line. Composer's Twig security filtering and the cap in `shopware/conflicts` 0.6.3 leave 6.7.15.0 through 6.7.16.1 without an installable Twig version. 6.7.16.2 resolves this with `shopware/conflicts` 0.6.4 and `twig/twig` `^3.31.1`.

### Composer polyfill resolution

(Source: `2026-09-shopware-shopware-release-notes-1`.)

`shopware/core` and `shopware/platform` no longer declare that they replace Symfony polyfills or `paragonie/random_compat`, so Composer installs them when dependencies require them. Keep `symfony/polyfill-mbstring` available on PHP 8.2 and 8.3, where Core uses its `mb_ltrim()`.

### Local setup with Shopware CLI

(Source: `developer-release-notes-index`.)

With Docker and Shopware CLI installed, create a project interactively, then start the local environment and initialize the shop and its database.

```sh
shopware-cli project create mystore
cd mystore && make up
make setup
```

Open `http://127.0.0.1:8000` for the Storefront or `http://127.0.0.1:8000/admin` for the Administration. The local Admin login is `admin` with password `shopware`.

### Long-running request runtimes

(Source: `upgrade-guide-6.7`.)

FrankenPHP and RoadRunner deployments reset services implementing Symfony's `ResetInterface` between requests without additional configuration.

### Migration command option alias

(Source: `2026-09-shopware-shopware-release-notes-2`.)

Use `-a` as the short alias for the migration command's `all` option in 6.7.14.0.

### Read replica connections between requests

(Source: `2026-10-shopware-shopware-release-notes`.)

With `DATABASE_REPLICA_*_URL` configured, workers switch back to the replica between HTTP requests and Messenger messages and may hold both replica and primary connections open. Add `?keepReplica=0` to `DATABASE_URL` to restore the earlier behavior.

### Read-only deployments

(Source: `upgrade-guide-6.7`.)

On a read-only filesystem such as Shopware PaaS, set `SHOPWARE_SKIP_WEBINSTALLER=1` to bypass web installer and `install.lock` checks without creating `install.lock` or public `.htaccess`. Any non-empty value enables the bypass.

### Security update for 6.6

(Source: `2026-09-shopware-shopware-release-notes-2`.)

6.6.10.25 fixes webhook access control and sensitive payload exposure, unsafe range aggregation inputs, privilege enforcement in user and Sync API integration administration, and newsletter double opt-in enforcement.

### Security update for the 6.6 branch

(Source: `2026-11-shopware-shopware-release-notes-3`.)

Upgrade 6.6 installations to 6.6.10.32 for the November security fixes and consult that release's `UPGRADE-6.6.md` for branch-specific technical changes.

### System install completion

(Source: `2026-10-shopware-shopware-release-notes`.)

Subscribe to `Shopware\Core\Framework\Event\SystemInstallCompletedEvent` for the CLI `Context` after a successful `bin/console system:install`. If Elasticsearch indexing is enabled and reachable, install creates empty Storefront indices and aliases. Populate them with `es:index`.

### Tested platform combinations

(Source: `6.6.10.21`.)

6.6.10.21 was tested on PHP 8.2 and 8.4, and on MySQL 8 and MariaDB 11.

(Source: `6.7.12.2`.)

6.7.12.2 was tested on PHP 8.5.

(Source: `2026-09-shopware-shopware-release-notes-1`.)

6.7.14.0 was tested on MySQL 9.7 and MariaDB 12 in addition to MySQL 8 and MariaDB 11.

### Twig compatibility

(Source: `2026-09-shopware-shopware-release-notes-2`.)

6.6.10.27 is compatible with Twig 3.29.

## Media storage, validation and asset delivery

### Admin API media downloads

(Source: `6.7.13.0`.)

`GET /api/_action/media/{mediaId}/download` streams the binary or redirects to a download URL, depending on storage and download strategy. Use `GET /api/_action/media/{mediaId}/download/prepare` with `media:read` to determine whether to open an external URL or fetch an authenticated blob.

### Apache policy for static media

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Deploy the updated Shopware section from `.htaccess.dist`. Merge it manually if the deployed `.htaccess` lacks the Shopware update markers. The new Content Security Policy blocks scripts, objects, frames, base URL overrides and form submissions in served SVG files and existing HTML under `public/media` and `public/thumbnail`.

### Asset replacement on delayed-delete storage

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Forced asset installs and installs with a missing manifest overwrite current files before cleaning obsolete files. Plugin deactivation drops the manifest entry and keeps public files until uninstall. Theme compilation likewise uploads replacement images and fonts before deleting obsolete assets.

### Filesystem visibility

(Source: `upgrade-guide-6.7`.)

Set `filesystems.<name>.visibility` at the same level as `type`. Adapter-level `config.visibility` is deprecated.

### GLB upload validation

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Upload binary glTF 2.0 models with embedded buffers and images. Invalid containers and external buffer or image URIs fail with `CONTENT__MEDIA_INVALID_FILE`. Embedded `data:` URIs are accepted.

### HTML sanitizer formatting

(Source: `2026-09-shopware-shopware-release-notes-2`.)

The HTML sanitizer allows `<strong>` and `<em>` in 6.6.10.24.

### Immutable media visibility

(Source: `2026-11-shopware-shopware-release-notes-3`.)

Set `media.private` when creating the media entity. Updates can resend the stored value, but changing visibility is rejected. The DAL `Immutable` flag now also enforces immutability for falsy values such as `false`, `0` and `''`.

### Media path and name writes

(Source: `2026-11-shopware-shopware-release-notes-3`.)

Use media upload actions or presigned uploads for files in shop storage. Admin API and Sync API writes of a relative path or `null` to `media.path` or `media_thumbnail.path` return HTTP 400 with `CONTENT__MEDIA_ILLEGAL_PATH`. Use a plain absolute HTTP or HTTPS URL with a host for an external media link or thumbnail. The `media.fileName` field follows upload filename validation (`CONTENT__MEDIA_ILLEGAL_FILE_NAME`), and writes can resend a stored path or name. The Admin API clone action validates these fields in explicit overwrites, including nested associations and extensions, with HTTP 400 and `FRAMEWORK__API_INVALID_CLONE_OVERWRITE` on invalid values. Audit stored paths that fall outside the configured path strategy before deleting or replacing media.

### Media path and remote thumbnail hooks

(Source: `upgrade-guide-6.7`.)

Write paths and timestamps onto `ResolveRemoteThumbnailUrlExtension::$mediaEntity`. Replace `MediaPathChangedEvent::media()` and `thumbnail()` with `mediaWithMimeType()` and `thumbnailWithMimeType()` respectively before the deprecated entry points are removed.

### Passive SVG assets

(Source: `6.7.13.0`.)

The media validator accepts more passive SVG elements and attributes, including inline fonts, safe animation attributes and known editor namespaces. It also accepts public SVG doctypes without internal subsets and embedded raster image data URIs. External references, entity definitions and `foreignObject` are rejected.

### Presigned media upload privileges

(Source: `2026-11-shopware-shopware-release-notes-3`.)

Grant `media:update` for `POST /api/_action/media/presign-upload` and `POST /api/_action/media/{mediaId}/finalize-upload`. Preparing a new media record by omitting `mediaId` also requires `media:create`. Missing privileges return HTTP 403 with `FRAMEWORK__MISSING_PRIVILEGE_ERROR`. If finalization of new media fails, cleanup of the entity and file requires `media:delete`. Otherwise the media entity is left without a file.

### Private S3 media

(Source: `2026-09-shopware-shopware-release-notes-2`.)

6.7.14.0 supports storing private media on S3.

### Production JavaScript sourcemaps

(Source: `6.7.13.0`.)

Set `GENERATE_SOURCEMAPS=true` when building with `NODE_ENV=production` to emit sourcemaps for the Storefront webpack build and the Vite builds for Administration, extensions and Storefront components. Production sourcemaps default to off, and non-production builds always emit them.

```sh
GENERATE_SOURCEMAPS=true NODE_ENV=production composer build:js:admin
GENERATE_SOURCEMAPS=true NODE_ENV=production composer build:js:storefront
```

### Public HTML media uploads

(Source: `2026-11-shopware-shopware-release-notes-3`.)

The default `shopware.filesystem.allowed_extensions` excludes `html`, so public HTML uploads return `CONTENT__MEDIA_FILE_TYPE_NOT_SUPPORTED`. HTML is still accepted as private media, and previously uploaded public HTML is still served. For an intentional public HTML deployment, add `html` to the allowlist and serve it from a separate domain or with `Content-Security-Policy: sandbox`.

### Remote media timeouts

(Source: `2026-10-shopware-shopware-release-notes`.)

Configure `shopware.media.url_upload_timeout` for remote URL uploads and `shopware.media.external_link_timeout` for external-media checks. Values are in seconds and default to `0.0` for unlimited requests.

### Remote thumbnail fallback sizes

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Set `shopware.media.remote_thumbnails.fallback_sizes` to supply remote sizes for media in known folders with `createThumbnails: true` and no configured sizes. Folders with thumbnail creation disabled and media without a known folder receive no fallback URLs.

```yaml
shopware:
    media:
        remote_thumbnails:
            fallback_sizes:
                - { width: 400, height: 400 }
```

### S3 write batch size

(Source: `upgrade-guide-6.7`.)

Set `shopware.filesystem.batch_write_size` in `config/packages/shopware.yaml` to lower the number of files per batch if S3 writes hit the system's open-file limit. The default is 250 files per batch.

### Stable media paths

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Set `shopware.cdn.path_cache_buster: false` to keep paths stable on future media uploads and replacements while retaining the `?ts=` cache buster. Include query strings in the CDN cache key. The default is `true` and existing paths stay as stored.

### Thumbnail post-processing

(Source: `6.7.13.0`.)

Subscribe to `Shopware\Core\Content\Media\Event\ThumbnailGeneratedEvent` to process each thumbnail after it is written. The event provides the media ID, thumbnail ID, path, MIME type and `FilesystemOperator` for reading and overwriting the file. Batch generation logs failures and cleans up partial files for the affected media, then continues with the remaining media. Direct calls to `ThumbnailService::updateThumbnails()` propagate failures, including subscriber exceptions.

### Thumbnail regeneration and cleanup

(Source: `2026-09-shopware-shopware-release-notes-1`.)

`bin/console media:generate-thumbnails --force` regenerates existing thumbnails in place and can be combined with `--async`. Purge browser or CDN caches if the old contents persist at the same URLs, and add the optional `$force` parameter to `ThumbnailService::updateThumbnails()` overrides for 6.8.

`bin/console media:delete-local-thumbnails --orphans` removes only unreferenced files. The separate `--force` mode deletes the records and whole thumbnail directory even when remote thumbnails are disabled. The two flags are mutually exclusive.

### Upload extension and content matching

(Source: `2026-11-shopware-shopware-release-notes-3`.)

Both regular and presigned uploads require the extension to match HTML, XHTML, SVG or other XML content. A mismatch returns `CONTENT__MEDIA_INVALID_FILE`.

### UTF-8 metadata for text media

(Source: `6.7.13.0`.)

Server uploads and presigned direct-to-S3 uploads now set `charset=utf-8` on the stored object's `Content-Type` for `text/plain`, `text/csv`, `text/html`, `text/xml`, `application/json` and `application/xml`. Read the bare MIME type from the media entity's `mimeType` field.

### WebVTT media uploads

(Source: `2026-09-shopware-shopware-release-notes-2`.)

6.6.10.24 accepts WebVTT files with the `.vtt` extension.

## Services and translation deployment

### Admin API translation management

(Source: `6.7.13.0`.)

Translation download operations are available under `/api/_action/translation` and use the `system:translation` ACL privilege.

- `GET /api/_action/translation/list` uses `read` and returns `{ total, items: [{ locale, name, lastUpdate, progress }] }` for configured locales.
- `POST /api/_action/translation/install` uses `create`. Send `{"locales":["de-DE"],"activate":false}` to install a locale without activating the created language. Set `all` to `true` to install every configured locale. Language activation defaults to `true`.
- `POST /api/_action/translation/update` uses `update` and refreshes installed locales.
- `DELETE /api/_action/translation/{locale}` uses `delete` and removes downloaded files and metadata. Manage `language`, `locale` and `snippet_set` records through their own entity endpoints.

Install and update return `{ updated, skipped, unavailable }` and process locales synchronously. A failed locale can leave earlier locales installed. The API and `translation:*` CLI share two events. `Shopware\Core\System\Snippet\Event\TranslationLoadedEvent` carries the locale and context after a locale's downloaded translations are installed. `Shopware\Core\System\Snippet\Event\TranslationRemovedEvent` carries the locale after removal.

### Country-agnostic snippets

(Source: `upgrade-guide-6.7`.)

Use language-only translation filenames such as `en` in place of `en-GB` and update corresponding `snippet_set.base_file` values when renaming existing base files. Country-specific files remain compatible. Replace `bin/console snippets:validate` with `bin/console translation:validate`.

### Daily service revisions, activation and permissions

(Source: `6.7.13.0`.)

On shops with Services enabled, the daily `services.install` task now updates installed services to the latest revision advertised by the registry as well as installing newly registered services. This catches up shops that missed a push to `POST /api/services/trigger-update`.

(Source: `2026-10-shopware-shopware-release-notes`.)

The daily `services.install` task repairs activation and permissions even when no new revision is available. Account-bound services stay active while permissions follow the current account state. The task respects permitted manual deactivation.

### Production service registry host

(Source: `2026-09-shopware-shopware-release-notes-1`.)

With `APP_ENV=prod`, `SERVICE_REGISTRY_URL` accepts only `shopware.io` and its subdomains. Other hosts fall back to `https://registry.services.shopware.io`. Other environments can still use a custom registry.

### Scheduled and per-language translation updates

(Source: `6.7.13.0`.)

The `translation.update` task checks for updates to installed locales daily and downloads changed translations. Set `scheduled_task.run_interval` to adjust the frequency, or disable automatic updates with `bin/console scheduled-task:deactivate translation.update`. With zero installed locales, the task skips the remote request.

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Set `language.translationAutoUpdate` to `false` via the API or turn off **Snippet updates** in the language details to opt that language out of the daily task. The flag defaults to `true` and the task considers only locales with an installed, linked community translation.

### Services bundle registration

(Source: `upgrade-guide-6.7`.)

Projects with a manually maintained `config/bundles.php` must register `Shopware\Core\Service\Service::class => ['all' => true]` to enable Services. The Symfony Flex recipe applies the change during upgrade.

### Snippet files on the private filesystem

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Place Administration snippets at `snippets/administration/<source>/<language-or-locale>.json` or Storefront snippets at `snippets/storefront/<source>/<name>.<language-or-locale>.json` relative to `shopware.filesystem.private` (default `files/`). Storefront base files may end in `.base.json`. These files supply the lowest-priority values, and the Storefront source directory names the snippet author and technical name. Use a source name distinct from generated theme directories. Run `cache:clear` after edits, or invalidate `admin-snippet` for Administration files alone.

### Translation files and offline installation

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Set `shopware.translation.use_local_filesystem: true`, run `bin/console translation:download` during the build, and ship `var/translation` in the release. The command populates files without creating language or snippet-set records. Set `shopware.translation.scheduled_task.enabled: false` when updates are build-only.

(Source: `2026-10-shopware-shopware-release-notes`.)

`bin/console translation:install --offline --locales=es-ES,fr-FR` creates language and snippet-set records from pre-provisioned files without repository or metadata access. Explicit locales are installed as a unit after checking all files. With `--offline --all`, install processes the available locales and reports missing ones. `--all` excludes pseudo-locales such as `ach-UG`, which can still be selected explicitly.

Regular CLI and API installs now restore language and snippet-set records even for current files. The CLI exits nonzero when no requested locale can be installed. The API's `skipped` list reports requested locales installed without a download. Decorators observing installation through `AbstractTranslationLoader::load()` should also decorate `link()`. Installs now use `download()` and `link()`, updates still use `load()`, and `link()` dispatches `TranslationLoadedEvent`.

### Translation system overrides

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Override built-in translations via `shopware.translation` in `config/packages`. Unset options use the shipped defaults, but setting `plugins`, `excluded_locales`, `pseudo_locales`, `plugin_mapping`, or `languages` replaces its entire list, and `[]` clears it. A decorator that fully replaces `AbstractTranslationConfigLoader::load()` bypasses these overrides.

```yaml
shopware:
    translation:
        repository_url: 'https://example.com/translations'
        metadata_url: 'https://example.com/crowdin-metadata.json'
        community_translations_url: 'https://translate.shopware.com'
        documentation_url_snippet_key: 'sw-settings-language.addModal.docsUrl'
        completeness_threshold: 90
        plugins: ['MyPlugin']
        plugin_mapping:
            - { plugin: 'MyPlugin', name: 'MySnippetName' }
        languages:
            - { name: 'Deutsch', locale: 'de-DE' }
```

## Caching, maintenance and invalidation

### Cache compression configuration compatibility

(Source: `6.7.12.2`.)

Existing setups that rely on the legacy cache compression keys continue to work when only the new keys are configured.

### Cache indexer metadata

(Source: `2026-09-shopware-shopware-release-notes-1`.)

`GET /api/_action/cache_info` returns an `indexers` map for normal refreshes, including optional child updaters. The map excludes post-update-only indexers.

### Cache policy query parameters

(Source: `2026-10-shopware-shopware-release-notes`.)

With `CACHE_REWORK`, cacheable Storefront and Store API responses default to `No-Vary-Search: key-order`. Override it per policy with `headers.no_vary_search`, for example `'key-order, params=("gclid")'`. Specify only a single line of printable ASCII and exclude content-changing parameters from the ignored set. A policy without the key removes the header, including any earlier controller value.

### Cache-control hooks deprecated

(Source: `6.7.13.0`.)

`Shopware\Core\Framework\Adapter\Cache\Http\Event\BeforeCacheControlEvent` and `AdministrationController::CACHE_ID_HEADER` and `AdministrationController::CACHE_ID_ADMINISTRATION` are scheduled for removal in 6.8. Under `CACHE_REWORK`, which becomes the default in 6.8, the response exposes its `Cache-Control` header to the client.

### Delayed cache invalidation

(Source: `upgrade-guide-6.7`.)

Cache invalidation is delayed by default and `shopware.cache.invalidation.delay` is removed. Adjust the five-minute default through the `shopware.invalidate_cache` scheduled task. Send `sw-force-cache-invalidate: 1` with an API write that requires immediate invalidation.
Flush the delayed queue with `bin/console cache:clear:delayed` or `DELETE /api/_action/cache-delayed`. Inspect queued tags with `bin/console cache:watch:delayed`.

### Named Redis connections

(Source: `upgrade-guide-6.7`.)

Define each distinct Redis DSN as a named connection and reference that name under `shopware.cache.invalidation.delay_options.connection`, `shopware.increment.<increment_name>.config.connection`, `shopware.number_range.config.connection` or `cart.storage.config.connection`. The corresponding legacy DSN and URL keys are deprecated.

### Removed cache tagging and SQL settings

(Source: `upgrade-guide-6.7`.)

Remove `shopware.cache.tagging.each_config`, `shopware.cache.tagging.each_snippet` and `shopware.cache.tagging.each_theme_config`. The `SQL_SET_DEFAULT_SESSION_VARIABLES` environment setting is obsolete because the MySQL connection setup applies the session tweaks directly.

### Rule-dependent Storefront cache keys

(Source: `upgrade-guide-6.7`.)

With `CACHE_REWORK` enabled in 6.7 and by default in 6.8, `sw-cache-hash` includes only rules relevant to product prices in the default setup. If extension output varies with another rule, add the rule ID or append its area to `$extension->ruleAreas` in the `.pre` event of `ResolveCacheRelevantRuleIdsExtension`. Use the DAL `RuleAreas` flag on the custom rule association to assign its area.

### Sales channel maintenance IP allowlist

(Source: `6.7.13.0`.)

Migrate DAL data and entity accessors to `maintenanceIpAllowlist` and `getMaintenanceIpAllowlist()` / `setMaintenanceIpAllowlist()`. Use `SalesChannelRequest::ATTRIBUTE_SALES_CHANNEL_MAINTENANCE_IP_ALLOWLIST` and `HttpCacheKernel::MAINTENANCE_ALLOWLIST_HEADER` for request handling. The new `sales_channel.maintenance_ip_allowlist` column syncs with `maintenance_ip_whitelist` until the legacy field and column are removed in 6.8.

### Store API route cache

(Source: `upgrade-guide-6.7`.)

The separate Store API route cache and its `Cached*Route` classes were removed. Update decorators and services that referenced those classes to work with the underlying routes.

### Varnish cache tags

(Source: `upgrade-guide-6.7`.)

Enable the Varnish XKeys module. Remove `shopware.http_cache.reverse_proxy.use_varnish_xkey` and `shopware.http_cache.reverse_proxy.redis_url`, since the Varnish path now requires XKeys for tag invalidation.

## Queues, logging and telemetry

### Queue message size limit

(Source: `upgrade-guide-6.7`.)

Queue messages larger than 256 KB are rejected by default. Pass entity IDs to message handlers or turn off the limit with `shopware.messenger.enforce_message_size: false`.

### System activity logging

(Source: `2026-11-shopware-shopware-release-notes-2`.)

System activities emit Monolog records at `info` on the `system_activity` channel. The buffered business-event handler writes them to `log_entry` by default. Configure a Monolog handler for that channel to route activity to another destination.

### Telemetry metrics

(Source: `2026-11-shopware-shopware-release-notes-2`.)

With `TELEMETRY_METRICS` enabled, update dashboards for the `shopware.platform` prefix and the `result=success|failed` label of `cart.calculation.duration`. `http.server.request.duration` now measures client-facing latency. `Telemetry::instrument()` records failed callbacks, and `Telemetry::isMetricEnabled()` and `Meter::isEnabled()` can guard costly label computation.
