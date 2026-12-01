# Static Assets and Pages Migration

## Asset routing, fallbacks, and URL prefixes

### Pages middleware on static asset requests

(pages-to-workers)

Workers serves matching static assets before invoking the script by default. When migrating `_routes.json` or Pages middleware that ran checks before serving files, configure `assets.run_worker_first` so those requests still reach the code.

### Navigation requests prefer static assets

(2025)

From 2025-04-01, `assets_navigation_prefers_asset_serving` makes requests with `Sec-Fetch-Mode: navigate` prefer asset handling, including SPA and custom 404 fallbacks. Use `assets_navigation_has_no_effect` to retain the earlier behavior or `assets.run_worker_first = true` to give the Worker priority.

### Selective Worker-first routing

(static-assets)

Set `assets.run_worker_first` to an array of path patterns to run the Worker before serving assets on selected routes. A leading `!` excludes matching paths from Worker-first routing.

```toml
[assets]
directory = "./dist"
run_worker_first = ["/api/*", "!/api/docs/*"]
```

### Nearest custom 404 page

(static-assets)

Set `assets.not_found_handling = "404-page"` to serve the nearest `404.html` with HTTP status 404 when asset handling finds no match. For example, a missing `/docs/missing` uses `/docs/404.html` when that file exists.

### SPA fallback after migration

(static-assets-migration)

Pages infers fallback behavior from `index.html` and `404.html`. Set `assets.not_found_handling = "single-page-application"` explicitly to preserve the SPA fallback, which serves `index.html` with HTTP 200 on an asset miss handled by the fallback.

```toml
name = "my-spa"
compatibility_date = "2026-12-01"

[assets]
directory = "./dist"
not_found_handling = "single-page-application"
```

### Static assets under a URL prefix

(2026-11-cloudflare-workers-release-notes)

Use `assets.base_path` in Wrangler 4.148.0 or later, or `worker.assets.basePath` in `cf` 1.0.0-beta.13 or later, to mount the existing asset directory at a prefix. Use the full public path in `_headers`, `_redirects`, and `run_worker_first`. Set Vite's `base` to `"/blog/"` for this example. Requests outside the prefix go to the Worker if one is configured.

```toml
[assets]
directory = "./dist"
base_path = "/blog"
```

## Move Pages scripts, bindings, and assets

### Asset upload exclusions

(pages-to-workers)

To carry over Pages' automatic exclusions for `node_modules`, `.DS_Store`, and `.git`, put an `.assetsignore` file in the directory configured by `assets.directory`.

```text
**/node_modules
**/.DS_Store
**/.git
```

### Advanced-mode `_worker.js`

(pages-to-workers)

Point Wrangler's `main` at the Pages `_worker.js` entrypoint and exclude it from the asset upload. Move it outside `assets.directory` or add `_worker.js` to that directory's `.assetsignore`.

### Compile file-based Pages Functions

(pages-to-workers)

Compile the Pages `functions/` tree before deploying it to Workers. Set `main = "./dist/worker/index.js"` in `wrangler.toml` to use the generated entrypoint.

```sh
npx wrangler pages functions build --outdir=./dist/worker/
```

### Pages Plugins in compiled Functions

(static-assets-migration)

Pages Plugins used by file-based Pages Functions can ship as part of the compiled Worker script.

### Static asset binding

(pages-to-workers)

Pages supplied `ASSETS` automatically. Set `assets.binding = "ASSETS"` in `wrangler.toml` to preserve calls to `env.ASSETS.fetch(request)` in migrated code.

### Local development port

(static-assets-migration)

`wrangler dev` defaults to port 8787. Run `wrangler dev --port 8788` to keep the default Pages development URL after migration.

## Build and domain migration

### Build-time variables

(pages-to-workers)

Workers Builds has its own build environment variables. Copy any Pages variables needed by the build into Workers Builds and configure runtime variables separately in Wrangler.

### Workers Builds deploy hooks

(pages-to-workers)

Workers Builds supports deploy hooks for triggering builds after migrating a repository from Pages.

### Preview builds and branch aliases

(pages-to-workers)

Keep `preview_urls = true` and enable non-production branch builds in Workers Builds to recreate Pages branch previews. Workers Builds support for Pages-style custom branch aliases is pending.

### Separate preview bindings

(static-assets-migration)

To give preview builds their own runtime bindings, define a named Wrangler environment with those bindings and configure Workers Builds to use it for non-production branches.

### Early Hints

(pages-to-workers; static-assets-migration)

Workers Static Assets requires a workaround for projects that rely on the built-in Early Hints support in Pages.

Enable Early Hints for the zone and have the Worker send the appropriate `Link` response headers for the resources to preload.

### Custom domain requirements

(pages-to-workers)

Workers custom domains require the domain's nameservers to be managed on the platform. Pages projects using an externally managed CNAME need to account for this requirement when moving the domain.

## Image transformation URLs

### Worker-scoped image transformation URLs

(2026-11-cloudflare-workers-release-notes)

Enable `images.url_transformations` in Wrangler or `worker.images.urlTransformations` in `cf` to serve URLs such as `/cdn-cgi/image/format=auto,width=400/image.png` on `workers.dev`, custom domains, and in local development. The Worker settings override zone settings. Source images default to the same zone, and `allowed_origins` or `allowedOrigins` accepts up to 10 hostnames for external sources. Configure each named Wrangler environment separately and deploy `enabled = false` to turn the feature off, since removing the configuration leaves the deployed settings active.

```toml
[images.url_transformations]
enabled = true
allowed_origins = ["images.example.com"]
```
