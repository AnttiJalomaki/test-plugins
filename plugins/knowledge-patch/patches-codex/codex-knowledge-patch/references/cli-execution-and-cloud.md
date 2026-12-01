# CLI execution and cloud workflows

## Installing, launching, and invoking the CLI

### Standalone installation and release packages

On macOS and Linux, run the same standalone installer for a fresh install or an update.

```sh
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

Windows releases include a signed PowerShell installer. The canonical CLI and app-server release packages include the standalone executor.

### Desktop launcher

`codex app PATH` launches the installed desktop app or starts its installer if needed. On macOS it opens the workspace directly, while on Windows it prints the path to open. Use `--download-url URL` to override the installer location.

### Invocation and configuration overrides

Place invocation overrides after the subcommand, as in `codex exec --sandbox read-only "Summarize this repository"`.

The CLI keeps `-c` and `--config` overrides supplied at multiple subcommand levels in the same invocation.

### SDK configuration overrides

SDK callers can pass exact CLI configuration overrides and select `max` or `ultra` reasoning effort.

## Resuming sessions and managing worktrees

### Directory-scoped interactive resume

The `codex resume` picker and `codex resume --last` default to sessions from the current working directory. Use `codex resume --all` for the full local picker or `codex resume --last --all` for the most recent local session across directories.

### Non-interactive resume and workspace restoration (0.153.0)

`codex exec resume --last --all "Continue the previous task"` resumes the latest session across local directories and sends a follow-up immediately. You can also pass a saved session ID and read the follow-up from stdin with `codex exec resume SESSION_ID -`.

`codex exec resume` restores the saved working directory, workspace roots, and sandbox permissions unless you explicitly override them.

When selecting a session by working directory, `codex exec resume` can find compressed session histories. Compression also covers shared histories.

### Saved settings and symlinked session roots (0.153.0)

Resuming a thread restores its saved working directory when the caller supplies none, and the TUI restores Plan mode when it was active.

Thread forks work when the session root is accessed through a symlink.

### Conversations open in another app

When resuming a conversation that another app has open, the CLI shows a read-only transcript with a retry option. Press `f` to fork it while preserving your draft and queued prompts.

### CLI worktrees

Use `codex --worktree` or `/worktree` to create an isolated checkout for a new or forked session and resume it later. Worktree support is enabled by default from 0.156.0, and the task dashboard can create worktree sessions and delete clean managed worktrees after confirmation.

### Messaging and resuming existing tasks

Use `codex queue` to send a message to an existing local or remote session, including an idle one. In the terminal composer, reference another task with an `@` mention and ask the agent to read, create, or message tasks.

Add `--resume` to `codex queue` to load and resume the target thread after queueing the message.

### Background server lifecycle and restart

Eligible interactive sessions start a local background server automatically from 0.157.0, and Windows sessions can share it. Update it with `/daemon` or `codex app-server daemon update`, configure scheduled updates, or launch with `codex --no-daemon` to bypass it.

Restart the managed background server from `/daemon`. The terminal warns about work the restart might interrupt and reconnects automatically.

## Review and cloud execution

### Local review configuration

The dedicated `/review` reviewer uses the session model by default. Set `review_model` in `config.toml` to choose another model. The uncommitted-changes preset includes untracked files along with staged and unstaged changes.

### Cloud environments, attempts, and patch application

Press Ctrl+O in the `codex cloud` picker to choose an environment. Submit directly with its environment ID and use `--attempts` with a value from 1 to 4 to request multiple solutions.

```sh
codex cloud exec --env ENV_ID --attempts 3 "Summarize open bugs"
```

`codex cloud list --env ENV_ID --limit 10 --json` returns a `tasks` array and, when available, a `cursor` to pass to the next call with `--cursor`. The limit accepts 1–20 and defaults to 20. Run `codex apply TASK_ID` with a task's `id` to apply its latest diff locally. The command exits nonzero if Git cannot apply it.

### GitLab cloud integration

In the cloud beta, connect a GitLab project and create an environment to start tasks from issues and merge requests with `@codex` or request one-off or automatic merge request reviews, which need the full diff. GitLab-triggered activity requires permission to configure the webhook, and Self-Managed and Dedicated installations also require a workspace admin to set up the connection and GitLab 19.0 or later for webhooks.

### Cloud conversations in the terminal

With the opt-in Cloud connection on macOS and Linux, attach images, choose a model and reasoning effort, and archive or restore Cloud conversations from the terminal.

## Diagnostics and telemetry

### Environment and network diagnostics

Run `codex doctor` to check endpoint protection, network and proxy failures, desktop app state, and update connectivity.

Run `codex doctor --network-only` to check network configuration, connectivity, and WebSockets.

### Local diagnostic reports

Press `Ctrl+S` in the terminal report editor to save a diagnostic ZIP locally, even when uploads are disabled.

### OpenTelemetry HTTP exporter authentication

OpenTelemetry HTTP exporters now refresh their authentication headers automatically.
