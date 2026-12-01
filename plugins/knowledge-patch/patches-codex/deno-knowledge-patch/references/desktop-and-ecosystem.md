# Desktop and Ecosystem

## Desktop windows, bindings, and framework projects

### Binary values in desktop bindings (2.9.6)

`Uint8Array` values passed as desktop binding arguments or returned as binding results retain their type across the webview boundary. [Release change](https://github.com/denoland/deno/pull/36573)

### Default desktop window title (2.9.1-update-2)

A desktop app's default window title is its application name. [Release change](https://github.com/denoland/deno/pull/35541)

### Desktop APIs (2.9-guide)

Use `Deno.BrowserWindow` to control a window and expose runtime functions with `window.bind("doThing", fn)`, then call them from page JavaScript as `bindings.doThing()`. Desktop apps also expose `Deno.Tray` for tray icons and panels, `Deno.Dock` on macOS, and `Deno.autoUpdate()` for polling and applying binary updates, and render `prompt()`, `alert()`, and `confirm()` as native dialogs.

### Desktop backend configuration (2.9.2)

Set `{"desktop":{"backend":"cef"}}` in `deno.json` to select the CEF backend for `deno desktop`. [Release change](https://github.com/denoland/deno/pull/35815)

### Desktop clipboard access (2.9.6)

Deno desktop apps can access the system clipboard through the new desktop clipboard API. [Release change](https://github.com/denoland/deno/pull/35750)

### Desktop menu item options (2.9.6)

Desktop menu items accept `checked`, `icon`, and `tooltip` options. Set `checked: true` to show a check mark. [Release change](https://github.com/denoland/deno/pull/36649)

### Desktop project configuration (2.9.1-update-2)

`deno desktop .` discovers `deno.json` in the project directory. [Release change](https://github.com/denoland/deno/pull/35660)

### Desktop type checking (2.9.1-update-2)

Run `deno check --desktop main.ts` to type-check an entry point with the Deno desktop APIs. [Release change](https://github.com/denoland/deno/pull/35644)

### Desktop window opacity and transparency (2.9.2)

The `Deno.BrowserWindow` API supports controlling a desktop window's opacity and transparency. [Release change](https://github.com/denoland/deno/pull/35646)

### Experimental desktop apps (2.9-guide)

Run `deno desktop main.ts` to open a native window, with the entry point's `Deno.serve()` automatically binding to the port the webview opens. Run `deno desktop` without an entry point to detect and build a supported framework project, with `--hmr` available for development.

```ts
Deno.serve(() => new Response("<h1>Hello</h1>", {
  headers: { "content-type": "text/html" },
}));
```

### Hot reload for React Router desktop apps (2.9.4)

Run `deno desktop --hmr` from a React Router framework project to use hot module replacement in the desktop window. [Release change](https://github.com/denoland/deno/pull/35900)

### Hot reload for Vite and Nuxt desktop apps (2.9.2)

Run `deno desktop --hmr` in a Vite or Nuxt project to use the framework's development server for hot module replacement. [Vite and Nuxt support](https://github.com/denoland/deno/pull/35851) [Development server](https://github.com/denoland/deno/pull/35722)

### Native addons in Linux desktop apps (2026-09-denoland-deno-release-notes)

The Linux desktop runtime exports the Node-API symbols used by native addons. [Release change](https://github.com/denoland/deno/pull/36718)

### Native Wayland desktop windows (2.9.0)

On Wayland systems, desktop apps use native Wayland with both the webview and CEF backends. [Wayland support](https://github.com/denoland/deno/pull/35425) [Backend selection](https://github.com/denoland/deno/pull/35485)

### React Router desktop projects (2.9.2)

Run `deno desktop` from a React Router framework project to have Deno detect the framework and build the desktop app. [Release change](https://github.com/denoland/deno/pull/35557)

### SvelteKit desktop projects (2.9.1-update-2)

`deno desktop` detects SvelteKit projects using `@sveltejs/adapter-node` and reports an error for unsupported adapters. [Release change](https://github.com/denoland/deno/pull/35533)

### Tray icons for macOS apps launched from Finder (2.9.1)

A bundled macOS `.app` can display its `Deno.Tray` icon when opened from Finder. [Release change](https://github.com/denoland/deno/pull/35626)

### TypeScript types for desktop bindings (2.9.4)

Bindings exposed through `Deno.BrowserWindow` can be typed in TypeScript. [Release change](https://github.com/denoland/deno/pull/35907)

### Vite desktop projects (2.9.0)

`deno desktop` recognizes Vite projects during framework auto-detection. [Release change](https://github.com/denoland/deno/pull/35470)

### Vite HMR server runtime (2.9.6)

Vite-based HMR development servers now run inside the Deno desktop runtime. [Release change](https://github.com/denoland/deno/pull/36488)

## Desktop packaging and distribution

### AppImage filesystem compression (2.9.1)

Linux `.AppImage` bundles use Zstandard compression for their SquashFS filesystem. External tools that unpack the filesystem need Zstandard support. [Release change](https://github.com/denoland/deno/pull/35506)

### Bluetooth permissions in macOS desktop bundles (2.9.0-update-2)

macOS bundles generated by `deno desktop` include Bluetooth usage descriptions in `Info.plist` for the system permission prompt. [Release change](https://github.com/denoland/deno/pull/35472)

### Deep links in desktop bundles (2.9.1-update-2)

`deno desktop` registers the app's custom URL schemes when it builds the bundle, so matching links can launch the installed app. [Release change](https://github.com/denoland/deno/pull/35466)

### Desktop app identifier (2026-09-denoland-deno-release-notes)

Set `desktop.app.identifier` in the project configuration. [Release change](https://github.com/denoland/deno/pull/36774)

```json
{
  "desktop": {
    "app": {
      "identifier": "com.example.myapp"
    }
  }
}
```

### Desktop app name collisions (2.9.1)

`deno desktop` preserves existing user directories whose names collide with the application name. [Release change](https://github.com/denoland/deno/pull/35513)

### Desktop app names derived from the runtime (2.9.4)

Deno strips the runtime filename extension when deriving the desktop app name from that filename. [Release change](https://github.com/denoland/deno/pull/36060)

### Desktop backends and packaging (2.9-guide)

Desktop apps use the system webview by default, with `--backend cef` available to bundle Chromium. Select a distribution format by extension (`.app` or `.dmg` on macOS, `.exe` or `.msi` on Windows, `.AppImage`, `.deb`, or `.rpm` on Linux), with `--compress` available for self-extracting builds.

```sh
deno desktop --output MyApp.dmg main.ts
deno desktop --target x86_64-pc-windows-msvc main.ts
deno desktop --all-targets main.ts
```

### Desktop installer version and license (2.9.6)

Set `version` and `license` in `deno.json` to carry those values into packaged desktop installers. [Release change](https://github.com/denoland/deno/pull/36577)

### Dots in desktop app names (2.9.6)

Deno preserves dots in the desktop app name when locating its runtime library. [Release change](https://github.com/denoland/deno/pull/36006)

### Excluding unused npm packages from desktop builds (2.9.2)

Run `deno desktop --exclude-unused-npm main.ts` to apply the compiler's unused npm dependency exclusion when packaging the app. [Release change](https://github.com/denoland/deno/pull/35740)

### macOS desktop signatures during update checks (2.9.6)

The desktop updater preserves the existing macOS bundle signature unless it applies an update. [Release change](https://github.com/denoland/deno/pull/36574)

### Symlinked Linux desktop launchers (2.9.1-update-2)

Desktop apps installed from `.deb` or `.rpm` packages can find their webview backend when started through a symlink to the launcher. [Release change](https://github.com/denoland/deno/pull/35632)

## Fresh, Sandbox, Deploy, Subhosting, and KV

### Built-in observability dashboards on Deno Deploy (release-and-news-index)

Use the Deno Deploy dashboards to inspect logs, traces, and metrics for a deployed application. [Deno Deploy observability walkthrough](https://deno.com/blog/build-a-game-with-deno-6)

### Content Security Policy nonces in Fresh 2.3 (release-and-news-index)

Fresh 2.3 supports Content Security Policy nonces, so a page's policy can authorize specific inline scripts. [Fresh 2.3 release](https://deno.com/blog/fresh-2.3)

### Domain associations through the Subhosting API (release-and-news-index)

Manage custom domains and wildcard domains programmatically. Subdomains can point to different deployments. [Subhosting domain associations](https://deno.com/blog/subhosting-flexible-domain-association)

### Fresh 2.3 pages without client JavaScript (release-and-news-index)

Fresh 2.3 can serve pages without sending any client-side JavaScript by default. [Fresh 2.3 release](https://deno.com/blog/fresh-2.3)

### IP filtering in Fresh 2.3 (release-and-news-index)

Fresh 2.3 supports filtering requests by client IP address. [Fresh 2.3 release](https://deno.com/blog/fresh-2.3)

### JSR dependencies with pnpm and Yarn (release-and-news-index)

Projects managed with pnpm or Yarn can add packages from JSR through their existing package manager. [JSR package installation](https://deno.com/blog/add-jsr-with-pnpm-yarn)

### KV backups through the Subhosting API (release-and-news-index)

Configure a Subhosting KV database through the API to back up to S3-compatible object storage you control. [Subhosting KV backups](https://deno.com/blog/subhosting-kv-backup)

### Linux microVMs in Deno Sandbox (release-and-news-index)

Deno Sandbox runs untrusted code in isolated Linux microVMs. [Sandbox announcement](https://deno.com/blog/introducing-deno-sandbox)

### Optional Vite integration in Fresh 2.0 (release-and-news-index)

Fresh 2.0 introduced optional Vite integration in beta. The integration supports hot reloading, React aliasing, and Vite plugins. [Fresh and Vite](https://deno.com/blog/fresh-and-vite)

### Self-hosted Deno KV and continuous backups (release-and-news-index)

Deno KV can be self-hosted and supports replicas. Continuous backups can use S3 or GCS. [Deno KV hosting and backups](https://deno.com/blog/kv-is-open-source-with-continuous-backup)

### Temporal in Fresh 2.3 islands (release-and-news-index)

Fresh 2.3 supports `Temporal` values in islands. [Fresh 2.3 release](https://deno.com/blog/fresh-2.3)

### Terraform for Deploy and Subhosting (release-and-news-index)

Terraform can provision and manage Deno Deploy and Deno Subhosting projects. [Terraform walkthrough](https://deno.com/blog/terraform)

### View Transitions in Fresh 2.3 (release-and-news-index)

Fresh 2.3 supports browser View Transitions for animated page navigation. [Fresh 2.3 release](https://deno.com/blog/fresh-2.3)
