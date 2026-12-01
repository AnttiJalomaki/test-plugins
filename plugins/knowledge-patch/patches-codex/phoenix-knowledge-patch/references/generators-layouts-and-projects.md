# Generators, Layouts, and Generated Projects

## Creating and configuring projects

### Hosted project bootstrap

Source batch: `release-blog`.

The Phoenix bootstrap script sets up Elixir and creates a project. On macOS and Linux, put the project name in the URL.

```sh
curl https://new.phoenixframework.org/myapp | sh
```

On Windows, run these commands in PowerShell.

```powershell
curl.exe -fsSO https://new.phoenixframework.org/app.bat
.\app.bat
```

### Generated project setup

Source batch: `1.8.0`.

`mix phx.new` initializes a repository when Git is installed and adds a `mix precommit` alias. It generates an `AGENTS.md` compatible with `usage_rules` and ships Phoenix rules in the installer for syncing into projects.

### Interactive project generation

Source batch: `1.8.x`.

Phoenix 1.8.6 adds an interactive mode to the project installer.

```console
mix phx.new --interactive
```

### Generated development settings

Source batch: `1.8.0`.

New apps honor `PORT` in development, for example `PORT=4001 mix phx.server`. They also opt in to HEEx `:debug_tags_location` in development.

### Generated production defaults in 1.8.2

Source batch: `1.8.0`.

Starting in 1.8.2, new projects set `force_ssl` in `prod.exs`, and the generated Docker setup uses Debian Trixie.

### Docker image lookup for generated releases

Source batch: `1.8.10`.

`mix phx.gen.release --docker` uses the Bob API to look up Docker images when generating the Dockerfile.

## Generated frontend dependencies

### Generated LiveView version

Source batch: `1.8.x`.

Projects generated with `mix phx.new` use LiveView 1.1 in Phoenix 1.8.0. The installer switches to LiveView 1.2.0 in Phoenix 1.8.8.

### Tailwind version in generated projects

Source batch: `2026-09-phoenixframework-phoenix-release-notes`.

Phoenix 1.8.15's `mix phx.new` configures Tailwind CSS 4.3.3 in new projects that include Tailwind. [Phoenix 1.8.15 release notes](https://github.com/phoenixframework/phoenix/releases/tag/v1.8.15)

## Context, transaction, and template generation

### Context name inference

Source batch: `1.8.0`.

The context, HTML, JSON, and LiveView generators can infer the context from the schema's plural name. For example, `mix phx.gen.html Post posts title:string` generates the `Posts` context.

### Generated Ecto transactions

Source batch: `1.8.0`.

The generators use Ecto 3.13's `Repo.transact/2` for generated transactions.

### Generator template filenames in 1.8.6

Source batch: `1.8.0`.

The `phx.gen.*` templates use an `.eex` filename suffix starting in 1.8.6. Use that suffix when maintaining generator templates.

## Controllers, layouts, and core components

### Controller declarations and layouts

Source batch: `1.8.0`.

Declare formats with `use Phoenix.Controller, formats: [:html]`, or use `formats: []` when they are determined later. Replace deprecated `:namespace` and `:put_default_views` options with explicit view configuration, and pass a module with the layout name, as in `put_layout(conn, html: {MyAppWeb.Layouts, :print})`.

### Hidden inputs in generated core components

Source batch: `1.8.x`.

Phoenix 1.8.2 restores support for hidden fields in the generated `<.input>` component, for example `<.input field={@form[:return_to]} type="hidden" />`. Existing apps with an older copy of `CoreComponents` need the hidden-input clause to use this syntax.

### HEEx formatting of generated page titles

Source batch: `1.8.x`.

Phoenix 1.8.6 marks the generated `<.live_title>` with `phx-no-format` so the HEEx formatter preserves its contents.

### Theme and flash in generated apps

Source batch: `changelog`.

Phoenix 1.8's generated theme selector and flash dismissal work without LiveView. The generated root layout preserves an explicitly set theme.

## Routing and verified routes

### Router trailing slashes

Source batch: `1.8.0`.

The router's `:trailing_slash` option is deprecated. Use verified routes for URL generation, such as `~p"/posts/"` for a path that needs a trailing slash.

### Compile-time router for verified routes

Source batch: `2026-09-phoenixframework-phoenix-release-notes`.

Phoenix 1.8.14 raises at compile time if the `:router` option to `use Phoenix.VerifiedRoutes` is anything other than a compile-time literal. Pass the router module directly. [PR #6806](https://github.com/phoenixframework/phoenix/pull/6806)

```elixir
use Phoenix.VerifiedRoutes,
  endpoint: MyAppWeb.Endpoint,
  router: MyAppWeb.Router
```

### Verified-route checks in 1.8.6

Source batch: `1.8.0`.

From 1.8.6, using `Phoenix.VerifiedRoutes` more than once in a module or interpolating a list into a verified route raises.

### Sorted verified-route query parameters in 1.8.3

Source batch: `1.8.0`.

Enable deterministic query parameter order for verified routes in tests with `config :phoenix, :sort_verified_routes_query_params, true` in `config/test.exs`.

### Verified routes for static assets

Source batch: `1.8.x`.

Starting in 1.8.2, verified routes omit configured path prefixes for static paths. A verified path such as `~p"/images/logo.svg"` keeps the asset path even when generated route URLs have a configured prefix.

### Router pipeline plug options in 1.8.10

Source batch: `1.8.0`.

`pipe_through` accepts a plug and its options as a tuple, as in `pipe_through [:browser, {MyAppWeb.RequireRole, :admin}]`.

### Relative paths in verified-route warnings

Source batch: `2026-11-phoenixframework-phoenix-release-notes`.

Phoenix 1.8.17 stores source paths in verified-route warnings relative to the current working directory. [PR #6889](https://github.com/phoenixframework/phoenix/pull/6889)

## Development certificates

### Generated certificates in Chromium

Source batch: `2026-09-phoenixframework-phoenix-release-notes`.

Phoenix 1.8.15 fixes Chromium compatibility for certificates created by `mix phx.gen.cert`. If Chromium rejected a certificate generated by an earlier release, regenerate it with the updated task. [Issue #6847](https://github.com/phoenixframework/phoenix/issues/6847)
