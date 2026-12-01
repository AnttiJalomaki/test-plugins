# Runtime, Security, Routing, and Realtime Behavior

## Security fixes and upgrade selection

### Channel and Presence security upgrade

Source batch: `2026-11-phoenixframework-phoenix-release-notes`.

Upgrade to Phoenix 1.8.17 for fixes to topic-wide denial of service caused by channel serialization failures and a Presence tracker crash involving presence keys. [CVE-2026-129344](https://github.com/phoenixframework/phoenix/security/advisories/GHSA-5vmc-qgf8-rw36) · [CVE-2026-128361](https://github.com/phoenixframework/phoenix/security/advisories/GHSA-pvfx-rx4x-phrr)

### Phoenix version selection from Hex vulnerability flags

Hex flags Phoenix 1.8.0–1.8.6, 1.7.0–1.7.21, 1.6.0–1.6.16, 1.5.0–1.5.14, and 1.4.4–1.4.18, along with every release candidate in the status table. The status column is blank for 1.6.17 and 1.8.10–1.8.13. [Phoenix versions on Hex](https://hex.pm/packages/phoenix/versions)

### Choosing an upgrade from Phoenix 1.8.7 or 1.8.8

Source batch: `1.8.0-2`.

Hex flags Phoenix 1.8.7 and 1.8.8 for known vulnerabilities. Among 1.8.7 through 1.8.9, prefer 1.8.9 and check the affected version ranges before deploying. [Phoenix security advisories](https://hex.pm/packages/phoenix/advisories)

### Choosing a 1.7-series upgrade

Source batch: `1.7.22`.

Hex flags Phoenix 1.7.22 and 1.7.23 for known vulnerabilities. If you need to stay on the 1.7 series, prefer 1.7.24 and check the affected version ranges in the [Phoenix security advisories](https://hex.pm/packages/phoenix/advisories).

### Choosing a 1.5-series upgrade

Source batch: `1.5.15`.

Hex lists Phoenix 1.5.15 as the latest 1.5 release and flags it for known vulnerabilities. Check the affected version ranges before choosing an upgrade from 1.5. [Phoenix security advisories](https://hex.pm/packages/phoenix/advisories)

### Choosing a 1.6-series upgrade

Source batch: `1.6.17`.

For an application staying on Phoenix 1.6, the latest patch release listed on Hex is 1.6.17. [Phoenix 1.6.17 on Hex](https://hex.pm/packages/phoenix/1.6.17)

## Runtime and endpoint configuration

### Minimum Erlang runtime

Source batch: `1.8.0`.

Phoenix 1.8 requires Erlang/OTP 25 or later.

### Boot with Mix available in 1.8.11

Phoenix 1.8.11 can boot when Mix is available but the Mix application has yet to start.

### Endpoint compile-time configuration

Replace references to the injected endpoint `config` variable with `Application.compile_env/3` at module scope. Keep settings read this way consistent between compilation and boot.

```elixir
@endpoint_config Application.compile_env(:my_app, __MODULE__, [])
```

## Browser headers and log filtering

### Secure browser headers

`put_secure_browser_headers` defaults to the CSP `base-uri 'self'; frame-ancestors 'self';` when no policy is set. To embed the app on another origin, set your own `frame-ancestors` policy and account for the removal of the default `x-frame-options` and `x-download-options` headers.

### Token filtering in 1.8.7

Phoenix filters parameters matching `token` in logs by default, alongside `password`, starting in 1.8.7.

## Controllers and assigns

### Controller declarations and layouts

Declare formats with `use Phoenix.Controller, formats: [:html]`, or use `formats: []` when they are determined later. Replace deprecated `:namespace` and `:put_default_views` options with explicit view configuration, and pass a module with the layout name, as in `put_layout(conn, html: {MyAppWeb.Layouts, :print})`.

### Functional and bulk assigns in 1.8.2

`Phoenix.Socket.assign/2` and `Phoenix.Controller.assign/2` accept a function that receives the existing assigns and returns updates to merge. The controller API also accepts a map or keyword list directly.

```elixir
Phoenix.Socket.assign(socket, fn assigns -> %{count: Map.get(assigns, :count, 0) + 1} end)
```

## Routing and URL generation

### Router trailing slashes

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

From 1.8.6, using `Phoenix.VerifiedRoutes` more than once in a module or interpolating a list into a verified route raises.

### Verified routes for static assets

Starting in 1.8.2, verified routes omit configured path prefixes for static paths. A verified path such as `~p"/images/logo.svg"` keeps the asset path even when generated route URLs have a configured prefix.

### Sorted verified-route query parameters in 1.8.3

Enable deterministic query parameter order for verified routes in tests with `config :phoenix, :sort_verified_routes_query_params, true` in `config/test.exs`.

### Router pipeline plug options in 1.8.10

`pipe_through` accepts a plug and its options as a tuple, as in `pipe_through [:browser, {MyAppWeb.RequireRole, :admin}]`.

### Relative paths in verified-route warnings

Phoenix 1.8.17 stores source paths in verified-route warnings relative to the current working directory. [PR #6889](https://github.com/phoenixframework/phoenix/pull/6889)

## Server transports, channels, and Presence

### LongPoll activation and browser support

LongPoll is active by default in 1.8.0 and 1.8.1 and returns to opt-in in 1.8.2, for example with `socket "/socket", MyAppWeb.UserSocket, longpoll: true`. The JavaScript transport can use `fetch()` when `XMLHttpRequest` is unavailable.

### Channel limits

The `max_channels_per_transport` option caps concurrent channels per transport, with a default of 100 in 1.8.9.

Source batch: `2026-10-phoenixframework-phoenix-release-notes`.

Starting in Phoenix 1.8.16, set `:max_channels_per_transport` in `Phoenix.Endpoint.socket/3` to configure the concurrent channel limit for that socket declaration. [Phoenix 1.8.16 release notes](https://github.com/phoenixframework/phoenix/releases/tag/v1.8.16)

```elixir
socket "/socket", MyAppWeb.UserSocket, max_channels_per_transport: 50
```

### LongPoll batch enforcement in 1.8.9

Phoenix 1.8.9 enforces a limit of 100 events per LongPoll request. If your application may send larger batches, upgrade to 1.8.7 before deploying 1.8.9.

### Presence dispatch in 1.8.2

Presence supports a custom dispatcher for `presence_diff` broadcasts.

### Endpoint broadcasts before startup

In Phoenix 1.8.17, `MyAppWeb.Endpoint.broadcast/3` works before the endpoint starts if its configured PubSub server is running. [Issue #6846](https://github.com/phoenixframework/phoenix/issues/6846)
