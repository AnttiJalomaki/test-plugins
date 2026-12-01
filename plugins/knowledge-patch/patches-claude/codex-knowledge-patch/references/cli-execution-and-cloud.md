# CLI execution and cloud workflows

## Install, launch, and update

### Release packages and standalone installer

On macOS and Linux, run the same standalone installer for a fresh install or an update.

```sh
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

Windows releases include a signed PowerShell installer. The canonical CLI and app-server release packages include the standalone executor.

### Background server lifecycle

Eligible interactive sessions start a local background server automatically from 0.157.0, and Windows sessions can share it. Update it with `/daemon` or `codex app-server daemon update`, configure scheduled updates, or launch with `codex --no-daemon` to bypass it.

Restart the managed background server from `/daemon`. The terminal warns about work the restart might interrupt and reconnects automatically.

### Invocation and SDK overrides

Place invocation overrides after the subcommand, as in `codex exec --sandbox read-only "Summarize this repository"`.

The CLI keeps `-c` and `--config` overrides supplied at multiple subcommand levels in the same invocation.

SDK callers can pass exact CLI configuration overrides and select `max` or `ultra` reasoning effort.

## Resume and fork sessions

### Directory-scoped interactive and scripted resume

The `codex resume` picker and `codex resume --last` default to sessions from the current working directory. Use `codex resume --all` for the full local picker or `codex resume --last --all` for the most recent local session across directories.

`codex exec resume --last --all "Continue the previous task"` resumes the latest session across local directories and sends a follow-up immediately. You can also pass a saved session ID and read the follow-up from stdin with `codex exec resume SESSION_ID -`.

### Compressed histories and symlinked roots

When selecting a session by working directory, `codex exec resume` can find compressed session histories. Compression also covers shared histories.

*Source: 0.153.0.*

Thread forks work when the session root is accessed through a symlink.

*Source: 0.153.0.*

### Restoring saved session settings

Resuming a thread restores its saved working directory when the caller supplies none, and the TUI restores Plan mode when it was active.

`codex exec resume` restores the saved working directory, workspace roots, and sandbox permissions unless you explicitly override them.

### Conversations open in another app

When resuming a conversation that another app has open, the CLI shows a read-only transcript with a retry option. Press `f` to fork it while preserving your draft and queued prompts.

### Local history and account switching

Local terminal history and resume pickers filter newly created threads by the signed-in account.

## Worktrees, task messages, and agents

### CLI and agent worktree tools

Use `codex --worktree` or `/worktree` to create an isolated checkout for a new or forked session and resume it later. Worktree support is enabled by default from 0.156.0, and the task dashboard can create worktree sessions and delete clean managed worktrees after confirmation.

Agents can create and list managed Git worktrees from trusted local projects when the worktrees feature is enabled.

### Messaging and resuming existing tasks

Use `codex queue` to send a message to an existing local or remote session, including an idle one. In the terminal composer, reference another task with an `@` mention and ask the agent to read, create, or message tasks.

Add `--resume` to `codex queue` to load and resume the target thread after queueing the message.

### Explicit delegation and subagent configuration

Ask for delegation in the prompt to spawn subagents. Configure their roles under `[agents]` in `config.toml`.

Use `agents.enabled` to disable subagent tools. Explicitly configuring `features.multi_agent` now produces a warning.

```toml
[agents]
enabled = false
```

### Nested agents and goal budgets

Token use by nested subagents counts against the root goal's token budget.

### Child agent replies after interruption

Interrupting a parent turn preserves queued replies from child agents for delivery in the next turn.

### Unarchiving agent threads

Unarchiving a parent thread also restores its spawned descendants.

### Interrupt hooks

Register an `Interrupt` hook to run a command or MCP handler when an active top-level turn is interrupted.

## Review, planning, and Code Mode

### Local review configuration

The dedicated `/review` reviewer uses the session model by default. Set `review_model` in `config.toml` to choose another model. The uncommitted-changes preset includes untracked files along with staged and unstaged changes.

### Planning tool opt-in

The planning tool defaults to disabled. To enable it, set this in `config.toml`.

```toml
[tools.update_plan]
enabled = true
```

### Plan handoff after clearing context

**Yes, clear context and implement** passes the full approved plan to a fresh session. The current session stays open if the handoff fails.

### Code Mode transport, cancellation, and results

Code Mode uses gRPC for all host connections. The `code_mode_host_grpc` setting is deprecated.

Interrupting a turn stops active Code Mode cells and their nested tool calls.

Code Mode exposes JavaScript helpers that stream promise results as they settle, and supports opt-in ranked tool search.

## Cloud tasks and integrations

### Cloud task environments and attempts

Press Ctrl+O in the `codex cloud` picker to choose an environment. Submit directly with its environment ID and use `--attempts` with a value from 1 to 4 to request multiple solutions.

```sh
codex cloud exec --env ENV_ID --attempts 3 "Summarize open bugs"
```

### Cloud task listing and patch application

`codex cloud list --env ENV_ID --limit 10 --json` returns a `tasks` array and, when available, a `cursor` to pass to the next call with `--cursor`. The limit accepts 1–20 and defaults to 20. Run `codex apply TASK_ID` with a task's `id` to apply its latest diff locally. The command exits nonzero if Git cannot apply it.

### GitLab cloud integration

In the cloud beta, connect a GitLab project and create an environment to start tasks from issues and merge requests with `@codex` or request one-off or automatic merge request reviews, which need the full diff. GitLab-triggered activity requires permission to configure the webhook, and Self-Managed and Dedicated installations also require a workspace admin to set up the connection and GitLab 19.0 or later for webhooks.

### Cloud conversations in the terminal

With the opt-in Cloud connection on macOS and Linux, attach images, choose a model and reasoning effort, and archive or restore Cloud conversations from the terminal.

## Image and audio inputs and generation

### Multiple image inputs

Paste an image into the interactive composer or pass comma-separated paths in one flag, as in `codex --image diagram.png,reference.jpg "Compare these diagrams"`.

### Image generation, editing, and animation

Invoke the image generation skill with `$imagegen` in the prompt and attach a reference image for edits. Built-in generation draws from general usage limits. For larger batches, set `OPENAI_API_KEY` and ask for generation through the API to use API pricing.

Request a transparent background when generating or editing an image. Image edits can use file-backed images already in the conversation.

Run `codex features enable image_generation_animation` to generate or edit animated GIFs with optional frame-count and timing controls.

### Audio attachments

Attach recordings when using an audio-capable model. Recordings confirmed as rejected are skipped on subsequent turns.

## Diagnostics and telemetry

### Environment and network diagnostics

Run `codex doctor` to check endpoint protection, network and proxy failures, desktop app state, and update connectivity.

Run `codex doctor --network-only` to check network configuration, connectivity, and WebSockets.

### Local diagnostic reports

Press `Ctrl+S` in the terminal report editor to save a diagnostic ZIP locally, even when uploads are disabled.

### OpenTelemetry HTTP exporter authentication

OpenTelemetry HTTP exporters now refresh their authentication headers automatically.
