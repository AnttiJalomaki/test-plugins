# Security and configuration

## Migrations and retired behavior

### Account sign-in model retirements (2026-07-10-2026-08-18)

Starting August 31, 2026, the standard and mini models in the 5.4 series are unavailable in sessions signed in with ChatGPT, while API-key sessions retain access. For account sign-in, update any workspace defaults, saved model settings, managed configurations, custom agents, and scheduled tasks that pin either model.

The 5.5 series retired for account-authenticated sessions on October 14 at 19:00 UTC, with continued access through API-key sessions. Migrate pinned workspace defaults, managed settings, custom agents, scheduled tasks, and scripts to the supported 6.1 replacement where available.

### Shell executor migration

The standard shell executor replaces the bundled patched `zsh`. Configurations that use retired shell flags receive a migration notice.

## Project trust and filesystem permissions

### Desktop sandbox defaults (codex-app)

The desktop sandbox defaults to edits in the working folder or checkout and cached web search. Commands that need elevated permissions, such as network access, ask for approval unless a configured rule permits them to run automatically.

### Project trust and scripted runs

The CLI loads project-level `AGENTS.md` only from trusted projects. Managed deny-read rules continue to apply after permission changes.

In an untrusted directory, `codex exec` leaves project configuration and MCP servers disabled even with `--sandbox workspace-write`. Use `codex exec --trust "Summarize this repository"` to save project trust explicitly. The `--trust` flag is also available on `codex review`.

### Permission restoration and workspace defaults

Resuming or forking a thread restores its active permission profile. The TUI carries that restored profile across subsequent turns.

When policy permits, start a session outside a project using workspace defaults. A resumed thread restores its saved network approvals subject to explicit overrides and current managed policy.

### Writable-root protections

Approved commands retain explicit filesystem denials, and `.aws` directories under writable roots are protected by default. Git metadata protections apply across writable roots on Linux and macOS.

### Windows sandbox read access

In the native Windows CLI, use `/sandbox-add-read-dir C:\data\reference` with an existing absolute directory. The refreshed sandbox grants read access to that directory for subsequent sandboxed commands.

### Remote shell credentials

Supported remote Bash commands and Zsh snapshot sessions mask credentials, including those from custom providers.

## Approval rules and Guardian

### Execution policy checks

Preview whether a command would be allowed, prompted for, or blocked. Repeat `--rules` to test files together. The JSON reports the strictest decision and the matching rules.

```sh
codex execpolicy check --rules ./default.rules --rules ./project.rules --pretty -- git status
```

### Managed network constraints and fresh approvals

Configure managed network constraints under `[permissions.network]`. A `prompt-user` command rule requires fresh human approval.

### Guardian modes, context, and history (0.153.0)

Full Access skips Guardian review for confirmation-only actions. User approval mode skips background Guardian scoring and prewarming, while sensitive-action checks and user-input requests continue to apply.

Opt-in Guardian review can retrieve earlier user instructions and include context from agent handoffs.

Guardian review history survives compaction, restarts, and user-created forks. Review history follows rollback boundaries and stays separate for each subagent.

### Approval reviewer updates and individual app tools (0.153.0)

The approval reviewer can be updated while a turn is active.

Set the approval reviewer for an individual connected app tool in `config.toml`.

### Terminal input approval

Approval for sending terminal input is enabled by default for commands running with elevated permissions. A runtime-only grant by itself is exempt.

### Approval reviews after new input

A review can retry when new input such as a status question arrives. Updated user instructions or answers can invalidate an earlier approval.

## Network controls and proxies

### Network policy and approval request lifetime

Network proxy allow and deny patterns use `?` to match a single character. Restrictions apply across redirects and to ongoing HTTP and WebSocket traffic, which is canceled when a policy change revokes access.

A network approval prompt closes when its request ends. Concurrent requests to the same endpoint prompt one at a time.

### Windows proxy authentication and system proxy settings

Windows HTTPS and WebSocket connections can answer proxy challenges with the signed-in user's Negotiate or NTLM credentials.

On macOS and Windows, opt into using system proxy settings from `/experimental`.

### Web search in full-access sessions

Local CLI sessions normally use cached search, while full-access settings such as `--yolo` default to live search. Set `web_search = "disabled"` to turn the tool off. Searches appear as `web_search` items in the transcript or `codex exec --json` output.

## Configuration and defaults

### Persistent feature flags

Use `codex features list` to inspect flags. The `enable` and `disable` subcommands write to `~/.codex/config.toml`, targeting the selected profile when you pass `--profile`, as in `codex --profile work features enable unified_exec`.

### Configuration precedence diagnostics

Use `/debug-config` to see config layers in ascending precedence order and identify which policy sources supply requirements. The output shows configured constraints such as `allowed_approval_policies`, `allowed_sandbox_modes`, and `experimental_network`.

### Server defaults and local reasoning summaries

New TUI threads honor the server's model and approval reviewer defaults, along with its provider, reasoning-summary, and verbosity settings. Explicit launch overrides take precedence where supplied.

New local terminal sessions leave reasoning summaries off by default. Explicit reasoning-summary settings still apply.

### Planning tool opt-in

The planning tool defaults to disabled. To enable it, set this in `config.toml`.

```toml
[tools.update_plan]
enabled = true
```

## Providers, sign-in, and model availability

### Saved provider selection and custom provider setup

Set the default for new terminal chats under **Sessions → Model providers**. Open and resumed chats keep their saved provider, and if a chat cannot resume, you can read its transcript and prepare an editable prompt to continue in a new chat.

Add or edit custom model providers from the terminal. With custom gateway onboarding enabled, create a provider during sign-in and use a device code for supported gateways over SSH or without a local browser.

### Custom provider capabilities

Custom Responses-compatible providers can configure live web access and remote compaction capabilities. Explicit provider catalogs exclude unsupported bundled models and stop serving stale entries after a failed refresh.

### Vertex AI configuration, sign-in, and tool updates

Select the built-in Vertex AI provider in `config.toml`.

```toml
model_provider = "gcp"
```

Find API key and cloud provider options under **Sign in another way**. Enable `gcp_setup_wizard` to set up Vertex AI using Application Default Credentials or a credential file.

Vertex AI sends tool updates incrementally by default. To opt out, set the following in `config.toml`.

```toml
[features]
incremental_tools_legacy_gcp = false
```

### Bedrock credentials, setup, and capabilities

Bedrock can obtain credentials from a configured command and refresh the cached credentials based on expiration.

The Bedrock setup wizard is enabled by default and offers API key entry alongside other sign-in methods when it detects credentials. Compatible models support multi-agent V2 and Ultra reasoning, and Bedrock Mantle accepts GovCloud regions.

### Ultrafast availability

Ultrafast is available on the Pro $500 plan and eligible Enterprise and Edu plans, with inference residency in the United States and Europe (EEA and Switzerland). Enterprise workspace owners must enable it.
