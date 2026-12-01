# History and Caching

## Full-page history restoration

On a history cache miss, the restoration request carries `HX-History-Restore-Request: true` and expects a full page. If the server uses `HX-Request` to choose between a full page and a fragment, set `htmx.config.historyRestoreAsHxRequest = false` to omit `HX-Request` from restoration requests. [History support](https://htmx.org/docs/#history)

## Separate GET cache entries

When you cannot set `Vary: HX-Request`, set `htmx.config.getCacheBusterParam = true` to make htmx GETs use separate cache entries from browser navigations to the same URL. htmx appends `org.htmx.cache-buster=<target-id>` to the GET URL. [Caching](https://htmx.org/docs/#caching) · [Configuration reference](https://htmx.org/reference/#config)

## Client and server cache bypass

The `no-cache` extension bypasses client caches and sends an `hx-no-cache` request header that the server can use to bypass its cache. [no-cache](https://github.com/craigharman/htmx-ext-no-cache/blob/master/README.md)

## Server-backed history restoration (November 2025 roadmap)

The roadmap replaces default DOM snapshots with a network request on history restoration, so pushed URLs must serve restorable content. Local snapshot caching is planned as an opt-in extension. [History restoration](https://htmx.org/essays/the-fetchening/#no-locally-cached-history)
