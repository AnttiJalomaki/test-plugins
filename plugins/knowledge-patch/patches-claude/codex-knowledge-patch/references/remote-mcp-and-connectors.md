# Remote TUI, MCP, and connectors

## Remote sessions and authentication

### MCP server command removal

Switch integrations from `codex mcp-server` to `codex app-server`. The command was deprecated on August 24, 2026, and removed along with the standalone `codex-mcp-server` binary on September 5.

### Remote terminal UI

Run the app server on the host that owns the workspace, credentials, and command execution. The TUI connects to an explicit `ws://host:port` or `wss://host:port` address.

```sh
# Workspace host
codex app-server --listen ws://127.0.0.1:4500

# TUI host, through an SSH forward to the workspace listener
codex --remote ws://127.0.0.1:4500
```

### Remote resume, fork, and non-interactive sessions

`--remote` is supported by the interactive launcher, `codex resume`, and `codex fork`. To reopen a session on the remote host, run `codex resume --remote wss://devbox.example.com:4500 SESSION_ID`.

Use `codex exec --remote ws://127.0.0.1:4500 "Summarize this workspace"` to start a non-interactive turn on an existing app server. Remote non-interactive sessions also support resuming.

### WebSocket authentication and validation

For a shared capability token, start the server with `--ws-auth capability-token --ws-token-file /abs/path/to/token`. Set the same token in the TUI host's environment and name that variable with `--remote-auth-token-env`.

```sh
codex --remote wss://devbox.example.com:4500 --remote-auth-token-env CODEX_REMOTE_AUTH_TOKEN
```

For signed bearer authentication, start the server with `--ws-auth signed-bearer-token --ws-shared-secret-file /abs/path/to/secret` and supply an HS256 JWT through the same client option. The secret must be at least 32 bytes, the JWT must include `exp`, and the server also validates `nbf`, `iss`, and `aud` when the corresponding claims or server options are present.

The TUI sends the token in the WebSocket handshake over `wss://` or over `ws://` to `localhost`, `127.0.0.1`, or `::1`.

Set `--ws-auth` to enable WebSocket authentication. A non-local listener started without that option warns at startup. In signed-bearer mode, set `--ws-issuer` and `--ws-audience` to require specific `iss` and `aud` claims, and use `--ws-max-clock-skew-seconds` to change the default 30-second allowance for `exp` and `nbf`.

### Direct exec-server authentication

Direct exec-server WebSocket connections support bearer-token authentication, including connections configured through app-server.

### External app-server reconnects (0.153.0)

The TUI reconnects automatically after an external app-server disconnect and preserves drafts and transcripts. Queued submissions and submissions whose delivery is uncertain stay paused for review.

### Workspace paths across operating systems

Remote sessions preserve the working directory, workspace roots, and writable paths when the client and app server run on different operating systems.

### Terminal remote control pairing

Use `/rc` or `/remote` to manage local remote control and display a device pairing code from the terminal.

## App-server client APIs

### App-server V2 test client

`codex debug app-server send-message-v2 "Summarize this workspace"` runs one local V2 turn with `experimentalApi: true` and streams its server notifications.

### App-server thread metadata (0.153.0)

App-server thread metadata now exposes `model` and `reasoningEffort`. Clients should accept null for either field.

### App-server thread history pagination

App-server clients can paginate a thread's history starting from a specific item.

### App-server shell command deadlines

App-server clients can configure the timeout for `thread/shellCommand`, including deadlines longer than an hour.

### Command completion events

Command completion events include early command output and report process-launch failures to clients.

### Attached app-server forks

The app-server API supports experimental attached thread forks.

## MCP authentication and account access

### Streamable HTTP MCP credentials

Register a bearer-token server with `codex mcp add docs --url https://mcp.example.com/mcp --bearer-token-env-var DOCS_MCP_TOKEN` to read the token from the environment at connection time. For a registered server that supports OAuth, `codex mcp login docs --scopes read,write` requests comma-separated scopes.

### OAuth client secrets for MCP

For an MCP server that requires a pre-registered OAuth client secret, pass `--oauth-client-secret` when registering it.

```sh
codex mcp add example --url https://mcp.example.com/mcp --oauth-client-secret "$MCP_OAUTH_CLIENT_SECRET"
```

### MCP OAuth refresh failures

MCP connections coordinate OAuth token refreshes and surface a login challenge when refresh fails. After reconnecting, manually retry the rejected tool call if the action is still needed.

### Enterprise MCP sign-in

Enterprise MCP connections can authenticate through eligible account grants or a dedicated sign-in, including for OAuth clients that require a secret. In an active terminal session, start MCP sign-in with `/mcp login <name>`.

Enterprise MCP sign-in supports identity providers that issue ID tokens without refresh tokens.

### Touch ID for MCP requests

Local CLI sessions on supported Macs can use Touch ID to verify MCP requests.

### Plugin account sign-in (2026-07-10-2026-08-18)

In the beta, choose **Sign in with ChatGPT** when connecting a supported plugin to create or link the service account. Sign-in shares your name, email address, and profile picture when available, and you approve the plugin's requested access separately.

### App account approvals (0.153.0)

Remembered MCP tool approvals are scoped to the selected app account. App tool calls honor explicit account selectors.

## MCP lifecycle, naming, and results

### MCP names and environment scope

MCP server names can include `:`, `@`, `/`, and `.` in commands and authentication. For example, `codex mcp login @team/tools` uses a scoped server name.

Experimental support lets different environments use the same MCP server name.

### Optional MCP discovery and startup

Configure a grace period to give optional MCP servers time to expose their tools.

Optional stdio MCP servers with cached tool lists now wait until their first tool call to start by default.

### MCP event subscriptions (0.153.0)

MCP event subscriptions stay active after the originating task is unloaded.

### Extension handling of MCP results

Extensions can inspect or replace MCP tool results before the agent receives them.

### Structured MCP errors

App-server clients receive structured errors for MCP tool and resource operations.

### MCP tool output limits

Set `output_token_limit = 2000` on an individual MCP tool to cap its output at 2,000 tokens. The same limit applies after a session resumes.

### Windows environment for remote MCP servers

When launching a remote stdio MCP server with explicitly configured environment variables, a Windows executor retains `SYSTEMROOT`, `TEMP`, and `TMP` even when the host runs Unix.

## Plugin marketplaces and updates

### Bundled plugin creation skill removal

CLI 0.159.0 removed the bundled `plugin-creator` skill.

### Marketplace sources and policy

The plugin CLI can list, install, and remove plugins from remote marketplaces.

*Source: 0.153.0.*

`codex plugin marketplace add` accepts a marketplace root directory, a Git URL, or shorthand such as `owner/repo@ref`. For Git sources, use `--ref REF` to choose a revision and repeat `--sparse PATH` to select checkout paths. `codex plugin marketplace upgrade` refreshes all configured Git marketplaces when called without a name.

Marketplace source policy also applies to curated plugins. Git marketplace upgrades use the merged configuration.

*Source: 0.153.0.*

Plugin catalogs merge per-repository configuration. An invalid project marketplace is reported and valid plugins remain available.

### Plugin updates in running sessions

Existing sessions can pick up newly installed plugin tools and refresh skills and hooks after a plugin is upgraded or rolled back externally.

### App mentions and plugin enablement

Pick an app with `/apps` to insert its `$app-slug` mention into the composer. In `/plugins`, press Space on an installed plugin to toggle whether it is enabled.
