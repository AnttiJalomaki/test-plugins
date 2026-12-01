# Scopes and Authentication

## Selecting and configuring scopes

### Default scope selection

Source batch: `1.8-guides`.

`mix phx.gen.auth` makes its generated user scope the default if the app has no default scope. The schema, context, LiveView, HTML, and JSON generators automatically use the single scope marked `default: true`.

### Named scopes with nested routes

Source batch: `1.8-guides`.

Select a named scope with `--scope`. Configure `access_path` for the database ownership key and `route_access_path` for the value interpolated into the generated route.

```elixir
config :my_app, :scopes,
  organization: [
    module: MyApp.Accounts.Scope,
    assign_key: :current_scope,
    access_path: [:organization, :id],
    schema_key: :org_id,
    schema_type: :id,
    schema_table: :organizations,
    route_prefix: "/organizations/:org",
    route_access_path: [:organization, :slug],
    test_data_fixture: MyApp.AccountsFixtures,
    test_setup_helper: :register_and_log_in_user_with_org
  ]
```

```console
mix phx.gen.live Blog Post posts title:string --scope organization
```

### Default route interpolation

Source batch: `1.8-guides`.

When `route_prefix` is set and `route_access_path` is omitted, the generator drops the final key from `access_path` and uses the original path if that would leave it empty. For `access_path: [:organization, :id]`, Phoenix uses the organization struct, which can derive `Phoenix.Param` with `@derive {Phoenix.Param, key: :slug}`.

### Scopes without an ownership table

Source batch: `1.8-guides`.

Set `schema_table: nil` to generate a plain ownership column for a scope with no backing table. For a session scope, `schema_key: :session_id`, `schema_type: :id`, and `schema_migration_type: :bigint` generate a `bigint` column named `session_id`.

### Foreign key type in scoped migrations

Source batch: `scopes-guide`.

For a table-backed scope, `schema_type` sets the Ecto schema field type and the optional `schema_migration_type` sets the generated migration’s foreign key type. If you omit `schema_migration_type`, the generator uses the default migration foreign key type.

### Scoped MySQL migrations

Source batch: `changelog`.

Use Phoenix 1.8.6 or later to generate migrations for scoped resources with MyXQL. [PR #6635](https://github.com/phoenixframework/phoenix/pull/6635)

### Umbrella authentication scopes

Source batch: `changelog`.

In an umbrella project, Phoenix 1.8's `mix phx.gen.auth` uses the context application (`context_app`) for scope configuration.

## Scoped context calls and LiveView integration

### Scoped context calls

Source batch: `scopes-guide`.

Generated context functions take the scope struct as their first argument. A call such as `Blog.get_post!(scope, id)` raises `Ecto.NoResultsError` when the ID is outside that scope, which Phoenix renders as a 404 with `debug_errors: false`.

```elixir
scope = socket.assigns.current_scope
posts = Blog.list_posts(scope)
post = Blog.get_post!(scope, id)
```

### Assigning scope for nested routes

Source batch: `1.8-guides`.

Resolve the organization from the route parameter through the signed-in user's scope so the lookup enforces membership. Populate the organization in `:current_scope` after `fetch_current_scope_for_user` in the browser pipeline and in an `on_mount` hook after the authentication scope hook in the `live_session`.

### Scope hooks for generated LiveViews

Source batch: `scopes-guide`.

Put generated LiveView routes for user-owned resources in the authentication generator’s `:require_authenticated_user` live session. On routes that allow anonymous visitors, use `{MyAppWeb.UserAuth, :mount_current_scope}` to load `:current_scope`, which is `nil` for signed-out visitors.

```elixir
scope "/", MyAppWeb do
  pipe_through [:browser, :require_authenticated_user]

  live_session :require_authenticated_user,
    on_mount: [{MyAppWeb.UserAuth, :ensure_authenticated}] do
    live "/posts", PostLive.Index, :index
  end
end
```

### Scoped PubSub in generated LiveViews

Source batch: `release-blog`.

A scoped `mix phx.gen.live` resource subscribes through its context, for example with `Blog.subscribe_posts(socket.assigns.current_scope)`. The generated LiveView handles `{:created, %Post{}}`, `{:updated, %Post{}}`, and `{:deleted, %Post{}}` messages for that scope in `handle_info/2`.

## Generated scope tests

### Generated scope test helpers

Source batch: `1.8-guides`.

The module named by `test_data_fixture` is imported into context tests and must provide a zero-argument fixture named after the scope, such as `organization_scope_fixture/0`, that returns a unique scope struct. The function named by `test_setup_helper` must be available to the generated controller and LiveView tests as an ExUnit setup callback that supplies `conn` and `scope`.

## Authentication access and migration

### Generated authentication access checks

Source batch: `1.8-guides`.

Generated authentication blocks unconfirmed accounts, and `UserAuth.require_sudo_mode` enforces recent authentication for sensitive routes. The generator provides `redirect_if_user_is_authenticated` only for controller-based authentication.

### Migrating generated authentication to magic links

Source batch: `1.8-guides`.

Apps with authentication generated in Phoenix 1.7 or earlier can adopt scopes independently of the move to magic links. To migrate to passwordless registration, add a new migration making `hashed_password` nullable with `null: true`, then clear `hashed_password` to `nil` for every unconfirmed account when retiring the old password-recovery flow.

### Return path after sign-in

Source batch: `changelog`.

Authentication generated with Phoenix 1.8.12 clears the stored return path after sign-in. If the path persists across sign-ins in an existing app, update its generated authentication code. [Issue #6798](https://github.com/phoenixframework/phoenix/issues/6798)

## Authentication assets, delivery, and email storage

### Authentication generator asset requirement

Source batch: `1.8.0`.

`mix phx.gen.auth` warns when run in a project without esbuild because its features expect `phoenix_html.js` in the JavaScript bundle. Include that asset when using a different build setup.

### Authentication notifier delivery

Source batch: `auth-generator-guide`.

If the generated notifier logs account messages to the terminal, connect it to your delivery backend to send confirmation and sign-in links. In an app with the default `mix phx.new` Swoosh setup, open `/dev/mailbox` to view delivered mail in development.

### Case-insensitive email lookup

Source batch: `auth-generator-guide`.

The generated SQLite3 migration uses `COLLATE NOCASE` on the email column. On PostgreSQL the migration creates the `citext` extension, so install `postgres-contrib` if your distribution packages the extension separately and the migration cannot find it.

## Registration and account privacy

### Registration and account privacy

Source batch: `auth-generator-guide`.

Generated registration reports when an email address is already registered. If your app needs to keep account membership private, account for both what the response reveals and how long it takes in registration, sign-in, and other flows that send notifications.
