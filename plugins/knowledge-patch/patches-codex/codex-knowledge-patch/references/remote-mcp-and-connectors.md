# Remote TUI, MCP, and connectors

## App-server migration and remote connections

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

### WebSocket authentication and validation

For a shared capability token, start the server with `--ws-auth capability-token --ws-token-file /abs/path/to/token`. Set the same token in the TUI host's environment and name that variable with `--remote-auth-token-env`.

```sh
codex --remote wss://devbox.example.com:4500 --remote-auth-token-env CODEX_REMOTE_AUTH_TOKEN
```

For signed bearer authentication, start the server with `--ws-auth signed-bearer-token --ws-shared-secret-file /abs/path/to/secret` and supply an HS256 JWT through the same client option. The secret must be at least 32 bytes, the JWT must include `exp`, and the server also validates `nbf`, `iss`, and `aud` when the corresponding claims or server options are present.

The TUI sends the token in the WebSocket handshake over `wss://` or over `ws://` to `localhost`, `127.0.0.1`, or `::1`.

Set `--ws-auth` to enable WebSocket authentication. A non-local listener started without that option warns at startup. In signed-bearer mode, set `--ws-issuer` and `--ws-audience` to require specific `iss` and `aud` claims, and use `--ws-max-clock-skew-seconds` to change the default 30-second allowance for `exp` and `nbf`.

### Remote interactive and non-interactive sessions

`--remote` is supported by the interactive launcher, `codex resume`, and `codex fork`. To reopen a session on the remote host, run `codex resume --remote wss://devbox.example.com:4500 SESSION_ID`.

Use `codex exec --remote ws://127.0.0.1:4500 "Summarize this workspace"` to start a non-interactive turn on an existing app server. Remote non-interactive sessions also support resuming.

### Remote paths and executor environment

Remote sandbox enforcement uses the executor's home directory, operating system, and path conventions.

Remote sessions preserve the working directory, workspace roots, and writable paths when the client and app server run on different operating systems.

When launching a remote stdio MCP server with explicitly configured environment variables, a Windows executor retains `SYSTEMROOT`, `TEMP`, and `TMP` even when the host runs Unix.

### External app-server reconnects (0.153.0)

The TUI reconnects automatically after an external app-server disconnect and preserves drafts and transcripts. Queued submissions and submissions whose delivery is uncertain stay paused for review.

### Direct exec-server authentication

Direct exec-server WebSocket connections support bearer-token authentication, including connections configured through app-server.

## App-server client integration

### App-server V2 test client

`codex debug app-server send-message-v2 "Summarize this workspace"` runs one local V2 turn with `experimentalApi: true` and streams its server notifications.

### Thread metadata, history, and attached forks (0.153.0)

App-server thread metadata now exposes `model` and `reasoningEffort`. Clients should accept null for either field.

App-server clients can paginate a thread's history starting from a specific item.

The app-server API supports experimental attached thread forks.

### Shell command deadlines and completion events

App-server clients can configure the timeout for `thread/shellCommand`, including deadlines longer than an hour.

Command completion events include early command output and report process-launch failures to clients.

### Provider selection during setup and sign-in

App-server clients can list models or authorize a gateway for a configured provider without changing the default provider. Clients can also select Bedrock Runtime during setup or sign-in.

## MCP credentials and sign-in

### Streamable HTTP credentials and OAuth client secrets

Register a bearer-token server with `codex mcp add docs --url https://mcp.example.com/mcp --bearer-token-env-var DOCS_MCP_TOKEN` to read the token from the environment at connection time. For a registered server that supports OAuth, `codex mcp login docs --scopes read,write` requests comma-separated scopes.

For an MCP server that requires a pre-registered OAuth client secret, pass `--oauth-client-secret` when registering it.

```sh
codex mcp add example --url https://mcp.example.com/mcp --oauth-client-secret "$MCP_OAUTH_CLIENT_SECRET"
```

### OAuth refresh failures

MCP connections coordinate OAuth token refreshes and surface a login challenge when refresh fails. After reconnecting, manually retry the rejected tool call if the action is still needed.

### Enterprise MCP sign-in and identity providers

Enterprise MCP connections can authenticate through eligible account grants or a dedicated sign-in, including for OAuth clients that require a secret. In an active terminal session, start MCP sign-in with `/mcp login <name>`.

Enterprise MCP sign-in supports identity providers that issue ID tokens without refresh tokens.

### Server names and experimental environment support

MCP server names can include `:`, `@`, `/`, and `.` in commands and authentication. For example, `codex mcp login @team/tools` uses a scoped server name.

Experimental support lets different environments use the same MCP server name.

### Touch ID for MCP requests

Local CLI sessions on supported Macs can use Touch ID to verify MCP requests.

## MCP discovery, execution, and results

### Optional server discovery and startup

Configure a grace period to give optional MCP servers time to expose their tools.

Optional stdio MCP servers with cached tool lists now wait until their first tool call to start by default.

### Tool results, structured errors, and output limits

Extensions can inspect or replace MCP tool results before the agent receives them.

App-server clients receive structured errors for MCP tool and resource operations.

Set `output_token_limit = 2000` on an individual MCP tool to cap its output at 2,000 tokens. The same limit applies after a session resumes.

### Event subscriptions (0.153.0)

MCP event subscriptions stay active after the originating task is unloaded.

## Plugin marketplaces and connected apps

### Marketplace sources and remote plugin operations (0.153.0)

The plugin CLI can list, install, and remove plugins from remote marketplaces.

`codex plugin marketplace add` accepts a marketplace root directory, a Git URL, or shorthand such as `owner/repo@ref`. For Git sources, use `--ref REF` to choose a revision and repeat `--sparse PATH` to select checkout paths. `codex plugin marketplace upgrade` refreshes all configured Git marketplaces when called without a name.

### Marketplace policy, upgrades, and project catalogs (0.153.0)

Marketplace source policy also applies to curated plugins. Git marketplace upgrades use the merged configuration.

Plugin catalogs merge per-repository configuration. An invalid project marketplace is reported and valid plugins remain available.

### Plugin refresh in running sessions

Existing sessions can pick up newly installed plugin tools and refresh skills and hooks after a plugin is upgraded or rolled back externally.

### App mentions and plugin enablement

Pick an app with `/apps` to insert its `$app-slug` mention into the composer. In `/plugins`, press Space on an installed plugin to toggle whether it is enabled.

### Plugin account sign-in and account-scoped approvals (2026-07-10-2026-08-18; 0.153.0)

In the beta, choose **Sign in with ChatGPT** when connecting a supported plugin to create or link the service account. Sign-in shares your name, email address, and profile picture when available, and you approve the plugin's requested access separately.

Remembered MCP tool approvals are scoped to the selected app account. App tool calls honor explicit account selectors.
