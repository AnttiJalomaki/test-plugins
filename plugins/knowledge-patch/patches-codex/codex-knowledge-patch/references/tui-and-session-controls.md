# TUI and session controls

## Migrating preferences and configuring the terminal

### Removed follow-up suggestions and bundled plugin skill

CLI 0.159.0 removed automatic follow-up prompt suggestions and the `tui.prompt_suggestions` setting.

CLI 0.159.0 removed the bundled `plugin-creator` skill.

### Personality command and legacy settings (codex-app)

Use `/personality` in the app, CLI, or IDE extension to choose a terse, pragmatic style or a more conversational style. The setting changes tone while preserving agent capabilities.

The deprecated `friendly` and `pragmatic` settings have lost their effect on response style.

### Paste-burst setting migration (0.153.0)

Move `disable_paste_burst` under `[tui]` in `config.toml`. The top-level key is still read as a fallback.

```toml
[tui]
disable_paste_burst = true
```

### Searchable settings, presets, and inline session controls

Open `/config` to find preferences across categories, apply supported changes immediately, and see which ones require a restart.

Use `/presets` to save prompts or slash commands in ten numbered slots and recall them from the keyboard menu.

Pass arguments to `/model` to set the model, reasoning effort, or speed, and to `/permissions` to select a permission profile. Changing reasoning effort during a conversation is enabled by default for supported models.

### Fast mode controls

Use `/fast on`, `/fast off`, or `/fast status` for the current thread. Confirm the save prompt when offered to persist a change.

### Themes, footer, and terminal title

Use `/theme` to preview themes and save a selection to `tui.theme` in `~/.codex/config.toml`. Place custom `.tmTheme` files in `$CODEX_HOME/themes` to make them available in the picker.

Use `/statusline` and `/title` to toggle and reorder items in the footer and terminal title. The pickers update the display immediately and persist the selections to `tui.status_line` and `tui.terminal_title`, respectively.

### Custom MCP status lines and notifications

Run `codex features enable tui_extensions_statusline` to enable authoring and selecting custom MCP status lines through `/statusline`.

Set `tui.notification_method = "osc777"` in `config.toml` for terminal notifications.

### Leader key and permission shortcuts

In `/keymap`, configure the leader key, which defaults to Ctrl+X and keeps shortcut hints visible until you choose or cancel. Voice mute moved to F9.

The TUI supports configurable keyboard shortcuts for cycling permission modes.

### Automatic recaps (0.153.0)

Disable automatic recaps in `config.toml` while keeping manual `/recap` available.

```toml
[tui]
auto_recap = false
```

## Finding tasks and switching conversations

### Task dashboard, navigation, and pinning

Run `codex agents` to search, start, open, rename, and stop tasks from an interactive dashboard with configurable shortcuts.

Filter the session picker by repository and use directory groups in the agent Command Center to navigate linked worktrees. Press `p` to pin a task, with a shared Pinned group on supported servers, and use **Show more** to load older tasks.

Search older tasks in the agent command center by name, prompt preview, or working directory, and use `Shift+Up` or `Shift+Down` to jump between groups. Follow thread links in search results or transcripts to open saved conversations and nested agents in the terminal. Launch the command center without the background server using `codex agents --no-daemon`.

### Suggested task titles

Untitled terminal tasks get descriptive titles automatically. `/rename` offers an editable suggestion based on the conversation.

### Directories and sandbox restrictions

Use `/cd PATH` to change the working directory and `/pwd` or `/cwd` to check it. Changing directories preserves the active sandbox restrictions.

### Backend switching, drafts, and account history

Switch connected backends from the terminal session picker. Drafts, queued follow-ups, and interrupted input stay with their original threads when switching or resuming sessions.

Local terminal history and resume pickers filter newly created threads by the signed-in account.

### Terminal workspace and side conversations

The terminal workspace is enabled by default and shows searchable document previews, image previews, and subagent transcripts alongside the main conversation. Drag the divider to resize panes or press the leader key followed by `z` to zoom the focused pane. Switch between side-chat tabs with the keyboard or mouse and reopen saved local side chats after restarting.

Use `/side` to return to an existing side conversation after switching threads. Replies to pending prompts go to the thread that asked.

### Remote control pairing

Use `/rc` or `/remote` to manage local remote control and display a device pairing code from the terminal.

## Composing, steering, and planning

### Steering, queued input, and instant interruption

During a running turn, press Enter to steer it or Tab to queue input for the next turn. The queue accepts prompts, slash commands, and `!` shell commands. Queued slash commands are parsed when they run.

Enable `instant_interrupt` with `codex features enable instant_interrupt` to let new input steer an active turn during a model response or a long-running Code Mode call.

### Prompt history and forking

Ctrl+R searches prompt history, and Up or Down restores drafts with their image placeholders. With an empty composer, press Esc twice to edit the previous user message, press Esc again to go further back, and press Enter to fork from the selected point.

### External editor and slash-command completion

Press Ctrl+G in the composer to open the editor set by `VISUAL`, with `EDITOR` as the fallback.

Press `Tab` to complete arguments for supported slash commands. For example, `/mcp lo` completes to `/mcp login`.

### Vim editing, search, undo, and redo (0.153.0)

In Vim normal mode, press `u` to undo or `Ctrl+R` to redo a composer edit. Both restore the complete draft, including pasted content and attachments.

In Vim mode, use `.` to repeat the last edit. The composer also supports character replacement and change motions such as `cw`, `c$`, and `cc`.

In Vim mode, use `/` or `?` to search within the draft and `n` or `N` to move between highlighted matches. `R` enters Replace mode, with support for undo and dot-repeat.

### Non-Vim composer undo and redo

Configure undo and redo shortcuts for the regular terminal composer. Undo and redo restore attachments and large pastes along with text.

### Inline planning requests

`/plan Outline the migration` enters plan mode and submits the first request with pasted content or image attachments if supplied. Run it between turns.

### Live questions

Answer a live question with a suggested choice or free text while the turn continues and your main draft stays in place. If the turn ends before you send the answer, the TUI restores it to the composer.

## Transcripts, previews, and clipboard controls

### Fullscreen transcript display and selection

Fullscreen transcripts became the default in CLI 0.157.0. Use `/tui` to choose the UI for the next launch, search the fullscreen transcript, extend a selection with Shift-click, and configure copy-on-select and right-click paste.

Use configurable keyboard motions and search to select text by word, line, or page, Ctrl+Insert to copy selections, and `tui.mouse_scroll_speed` to adjust wheel scrolling. Supported local X11 terminals offer selection and middle-click paste, and terminals with Kitty or Sixel graphics can preview viewed and generated images.

### Terminal and patch history (0.153.0)

The TUI transcript shows complete patches, input sent to background terminals, and individual successful commands.

### Collapsing completed turn details

Enable **Collapse turn details** to fold completed activity beneath each prompt while keeping answers visible and tool output searchable.

### Clearing the view and starting conversations

`/clear` resets the visible transcript and starts a fresh conversation. `/new` starts a fresh conversation and keeps the existing terminal view. Ctrl+L clears the terminal view and keeps the current conversation. Both `/clear` and Ctrl+L are disabled during an active turn.

After `Ctrl+L` clears the terminal display, press `Ctrl+T` to see earlier messages.

### Copying responses, selections, and session details

Use `/copy` or Ctrl+O to copy the latest completed response, including while a new turn is still running.

In the `/copy` picker, select an individual code block or blockquote to copy it on its own.

Fullscreen transcript selections preserve Markdown tables and significant whitespace. `/copy` can also copy status output or individual session fields.

### Local image previews

Preview local image attachments while composing on supported terminals, and reopen viewed images from clickable transcript paths. Fullscreen image previews and pets also work in tmux on Ghostty and Kitty with `allow-passthrough all`.

### Background terminal controls

With `unified_exec` active, `/ps` shows each background command and up to three recent nonempty output lines. `/stop`, also available as `/clean`, stops all background terminals for the current session.

## Voice, usage, and warnings

### Terminal voice and devices

Voice conversations are enabled by default on supported CLI builds. Press F8 to toggle voice, use `/voice settings` to configure it, and switch threads while keeping an active voice conversation connected.

Choose a microphone, speaker, and microphone input channels for voice conversations. The terminal saves these preferences locally.

### Usage analytics and allowance warnings (0.153.0)

Run `/usage` for account usage, token totals, and plugin and skill activity.

Plus and Team users receive a warning when less than half of their allowance remains in the roughly five-hour usage window.

### Terminal warnings

Closing the warnings viewer dismisses reviewed warnings. Press `k` to keep a warning for later.
