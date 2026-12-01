# Phoenix and LiveView

## Project setup and development

### Erlang/OTP requirement

Attribution: `phoenix-1.8.0`.

Phoenix 1.8 requires Erlang/OTP 25 or later.

### Bootstrap Elixir and a Phoenix project

Attribution: `liveview-1.0.0`.

The Phoenix bootstrap endpoint installs Elixir and generates a project. On macOS or Linux, put the project name in the URL.

```sh
curl https://new.phoenixframework.org/myapp | sh
```

In Windows PowerShell, download and run the batch file.

```powershell
curl.exe -fsSO https://new.phoenixframework.org/app.bat; .\app.bat
```

### Development port override

Attribution: `phoenix-1.8`.

New projects read `PORT` for the development server, so `PORT=4001 mix phx.server` selects port 4001.

### Git initialization

Attribution: `phoenix-1.8`.

`mix phx.new` initializes a repository when Git is installed.

### Installer usage rules

Attribution: `phoenix-1.8`.

The installer includes a `usage_rules` folder for syncing generic Phoenix rules into new projects. The generated `AGENTS.md` is compatible with `usage_rules`.

## Controllers, routing, and endpoint configuration

### Secure browser headers

Attribution: `phoenix-1.8`.

`put_secure_browser_headers` adds `content-security-policy: base-uri 'self'; frame-ancestors 'self';` when the response has no CSP header, restricting the base URL and framing to the same origin. Set an explicit CSP if a third-party site needs to embed the app. The default header set drops `x-download-options` and `x-frame-options`.

### Controller formats and view options

Attribution: `phoenix-1.8`.

`use Phoenix.Controller` requires `:formats`, which can be `[]` if formats are determined later. The `:namespace` and `:put_default_views` options now emit deprecation warnings.

```elixir
use Phoenix.Controller, formats: [:html, :json]
```

### Module-qualified layouts

Attribution: `phoenix-1.8`.

Pass the layout module and name together to `put_layout/2`. Bare layout names are deprecated, including inside per-format options.

```elixir
put_layout(conn, html: {MyAppWeb.Layouts, :print})
```

### Router trailing slash option

Attribution: `phoenix-1.8`.

The `Phoenix.Router` option `:trailing_slash` is deprecated. Use `Phoenix.VerifiedRoutes` to generate paths.

### Endpoint compile-time configuration

Attribution: `phoenix-1.8`.

`Phoenix.Endpoint` drops the injected `config` variable. Read endpoint configuration at compile time with `Application.compile_env/3`.

```elixir
defmodule MyAppWeb.Endpoint do
  use Phoenix.Endpoint, otp_app: :my_app
  @endpoint_config Application.compile_env(:my_app, __MODULE__, [])
end
```

## Layouts, themes, and flash controls

### Generated layouts

Attribution: `phoenix-1.8`.

The generated `root.html.heex` wraps the render pipeline. Templates call other layouts, such as `app.html.heex`, explicitly as function components.

```heex
<Layouts.app flash={@flash}>
  <h1>Posts</h1>
</Layouts.app>
```

### Generated themes

Attribution: `phoenix-1.8.0`.

New applications include light and dark daisyUI themes and a layout toggle, with theme settings in `app.css`. The `phx.gen.*` tasks also work with plain Tailwind.

### Theme and flash controls

Attribution: `phoenix-1.8`.

The generated root layout preserves an explicitly set theme. The theme selector and flash dismissal also work on pages without LiveView.

## Authentication, scopes, and resource generators

### Authentication defaults and sudo mode

Attribution: `phoenix-1.8.0`.

The generated magic-link flow handles both registration and sign-in, and users can enable passwords in their settings. Use the generated `require_sudo_mode` plug on sensitive routes to require recent authentication.

### Default scopes for resource generators

Attribution: `phoenix-1.8.0`.

`phx.gen.auth` creates an application-owned `Accounts.Scope` and makes it the default if none is configured. Mark a scope with `default: true` in the application's `:scopes` configuration to have `phx.gen.live`, `phx.gen.html`, and `phx.gen.json` generate scope-filtered queries and a scope foreign key.

### Authenticated routes for scoped LiveViews

Attribution: `phoenix-1.8.0`.

Generated LiveViews pass `socket.assigns.current_scope` as the first argument to context functions such as `Blog.get_post!(scope, id)`. Place their routes in the authenticated `live_session` so the auth hook populates the assign.

```elixir
scope "/", MyAppWeb do
  pipe_through [:browser, :require_authenticated_user]

  live_session :require_authenticated_user,
    on_mount: [{MyAppWeb.UserAuth, :ensure_authenticated}] do
    live "/posts", PostLive.Index, :index
  end
end
```

### Scoped PubSub updates

Attribution: `phoenix-1.8.0`.

Generated resource LiveViews subscribe through a context function such as `Blog.subscribe_posts(scope)` and receive `{:created, post}`, `{:updated, post}`, and `{:deleted, post}` for the current scope. Reload the scoped query with `reset: true` to replace the streamed list.

```elixir
def mount(_params, _session, socket) do
  scope = socket.assigns.current_scope
  if connected?(socket), do: Blog.subscribe_posts(scope)
  {:ok, stream(socket, :posts, Blog.list_posts(scope))}
end

def handle_info({event, %MyApp.Blog.Post{}}, socket)
    when event in [:created, :updated, :deleted] do
  posts = Blog.list_posts(socket.assigns.current_scope)
  {:noreply, stream(socket, :posts, posts, reset: true)}
end
```

### Optional generator context

Attribution: `phoenix-1.8`.

Omit the context argument to `phx.gen.live`, `phx.gen.html`, or `phx.gen.json` to derive it from the plural name. This command uses the `Posts` context.

```sh
mix phx.gen.html Post posts title:string
```

### Generated authentication scopes

Attribution: `phoenix-1.8`.

`phx.gen.auth` supports configuring the scope's assign key. In umbrella projects it generates the scope for the context application (`context_app`).

### Generated authentication assets

Attribution: `phoenix-1.8`.

`phx.gen.auth` warns when esbuild is absent. Bundle `phoenix_html.js` when using a different asset pipeline because generated auth features depend on it.

### Generated repository transactions

Attribution: `phoenix-1.8`.

Generators now use Ecto 3.13's `Repo.transact/2` for repository transactions.

## HEEx interpolation, diagnostics, and formatting

### HEEx body interpolation limits

Attribution: `liveview-1.0.0`.

Use `{expr}` for ordinary tag-body interpolation. Keep `<%= %>` for blocks that generate distinct markup and for interpolation inside `<script>` and `<style>`.

```heex
<p>Hello, {@name}</p>
<style>.notice { color: <%= @color %>; }</style>
```

### HEEx source annotations

Attribution: `liveview-1.0.0`.

Enable `debug_heex_annotations` in `config/dev.exs` to include the file and line for both function component calls and definitions in rendered HTML. `Phoenix.LiveReloader` can use configurable key-and-click shortcuts to open the nearest caller or definition in your editor.

```elixir
config :phoenix_live_view, debug_heex_annotations: true
```

### Slot and tag diagnostics

Attribution: `liveview-1.1.0`.

`debug_heex_annotations: true` now marks slot boundaries, and custom `Phoenix.LiveView.TagEngine` implementations must provide `annotate_slot/4`. Enable `config :phoenix_live_view, debug_attributes: true` to get `data-phx-loc` on tags and `data-phx-pid` on each LiveView root element.

### Custom inline tags in HEEx formatting

Attribution: `liveview-1.1.0`.

Set `inline_matcher` in `.formatter.exs` to a list of tag names and regular expressions that the HEEx formatter should treat as inline, such as `inline_matcher: ["app-icon", ~r/^ui-/]`.

## Colocated scripts and JavaScript hooks

### Upgrade and colocated script build setup

Attribution: `liveview-1.1.0`.

Run `mix igniter.upgrade phoenix_live_view` to upgrade from 1.0 automatically, or add `compilers: [:phoenix_live_view] ++ Mix.compilers()` in `project/0` when upgrading manually. Colocated scripts require Phoenix 1.8 or later. For an existing esbuild profile, run `mix deps.update esbuild`, add `--alias:@=.` to `args`, and set `env` in `config/config.exs` as follows.

```elixir
env: %{"NODE_PATH" => [Path.expand("../deps", __DIR__), Mix.Project.build_path()]}
```

### Colocated hooks

Attribution: `liveview-1.1.0`.

A leading dot in `phx-hook` now qualifies the hook name with the template's module at compile time, so rename any legacy hooks whose literal names start with a dot. Use a dot-prefixed name for a colocated hook and merge the generated hooks for your OTP app into the `LiveSocket` options.

```heex
<input id="search" phx-hook=".Focus" />
<script :type={Phoenix.LiveView.ColocatedHook} name=".Focus">
  export default { mounted() { this.el.focus() } }
</script>
```

```javascript
import {hooks as colocatedHooks} from "phoenix-colocated/my_app"

const liveSocket = new LiveSocket("/live", Socket, {
  params: {_csrf_token: csrfToken},
  hooks: {...colocatedHooks}
})
```

### Colocated JavaScript

Attribution: `liveview-1.1.0`.

Use `Phoenix.LiveView.ColocatedJS` for scripts that should run when the generated module is imported, before any hook needs to mount. A script that only registers a listener can omit `name`.

```heex
<script :type={Phoenix.LiveView.ColocatedJS}>
  window.addEventListener("app:scroll-top", () => window.scrollTo(0, 0))
</script>
```

### Public JavaScript types and hook classes

Attribution: `liveview-1.1.0`.

Use the bundled `HooksOptions` type for a hook registry or `Hook` for a single hook object, for example `/** @type {import("phoenix_live_view").Hook} */` in JavaScript. Hooks can also extend `ViewHook` and register the class itself, as in `hooks: {Focus}`. For editor resolution in esbuild projects, set `baseUrl` to `"."` and map `"*"` to `["node_modules/*", "../deps/*"]` in `compilerOptions.paths` in `assets/tsconfig.json`.

```javascript
import {ViewHook} from "phoenix_live_view"

class Focus extends ViewHook {
  mounted() { this.el.focus() }
}
```

## Rendering, DOM ownership, forms, and transport

### Change tracking in comprehensions

Attribution: `liveview-1.1.0`.

LiveView tracks both `:for` and `<%= for %>` entries by their index by default. Use a stable `:key` with `:for` on HTML tags or components to track entries across reordering. Slot entries such as `<:item :for={item <- @items}>` still use the previous change-tracking behavior and cannot take `:key`.

```heex
<li :for={item <- @items} :key={item.id}>{item.name}</li>
```

### Portals

Attribution: `liveview-1.1.0`.

Use `Phoenix.Component.portal/1` with an `id` and a CSS selector in `target` to move rendered content once the LiveView connects. Events still reach the owning LiveView, including when the portal contains LiveComponents or nested LiveViews.

```heex
<.portal id="notice-portal" target="body">
  <p role="status">Changes saved.</p>
</.portal>
```

### Client-owned attributes

Attribution: `liveview-1.1.0`.

Run `JS.ignore_attributes/1` on `phx-mounted` to preserve attributes that the browser controls across LiveView patches.

```heex
<details phx-mounted={JS.ignore_attributes(["open"])}>
  <summary>Details</summary>
  <p>Additional information</p>
</details>
```

### Form-associated custom elements

Attribution: `liveview-1.1.0`.

LiveView treats form-associated custom elements as form inputs, so their values can participate in LiveView form events.

### LongPoll transport fallback

Attribution: `phoenix-1.8`.

The JavaScript LongPoll transport uses `fetch()` when `XMLHttpRequest` is unavailable.

## Testing LiveViews

### LiveViewTest HTML migration

Attribution: `liveview-1.1.0`.

Add `{:lazy_html, ">= 0.0.0", only: :test}` for the new parser, which supports selectors such as `:is()` and `:has()`. Replace Floki-specific `:fl-contains()` and `:fl-icontains()` selectors with `element/3` text filters, as in `element(view, "main a", "Sign up")` or `element(view, "main a", ~r/sign up/i)`.

### LiveViewTest validation and input defaults

Attribution: `liveview-1.1.0`.

LiveViewTest now raises on duplicate DOM and LiveComponent IDs by default. The `on_error` option on `live/3` and `live_isolated/3` controls how those errors are handled. Text filters normalize whitespace, and checkboxes without a value use `"on"`.
