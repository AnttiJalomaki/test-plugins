# App and collaboration

## Desktop setup and projects

### Desktop platforms and launcher

The desktop app launched on macOS on February 2, 2026. Windows availability followed on March 4, 2026.

*Source: codex-app.*

Install the desktop preview on supported Ubuntu or Debian systems using the `.deb` package, or on Fedora using the `.rpm` package. Packages are available for x64 and ARM64, and signing in gives access to projects and local files.

*Source: 2026-07-10-2026-08-18.*

`codex app PATH` launches the installed desktop app or starts its installer if needed. On macOS it opens the workspace directly, while on Windows it prints the path to open. Use `--download-url URL` to override the installer location.

Point Windows shortcuts to `%LOCALAPPDATA%\Microsoft\WindowsApps\chatgpt-desktop.exe` to keep them working across app updates.

### Existing sessions and configuration (codex-app)

The desktop app picks up session history and configuration from the CLI and IDE extension, so you can continue with your existing projects.

### Importing setup and recent work

The desktop app imports instructions, settings, skills, plugins, projects, and recent work from Claude Code, Claude Cowork, and Cursor, with automatic updates available in **Settings → Import**. Use `/import` in the CLI to import supported setup and recent chats from Claude Code or Cursor.

*Source: 2026-07-10-2026-08-18.*

`/import` is available in remote sessions and local sessions using the background server.

### Multi-folder projects and repository review (2026-07-10-2026-08-18)

Use **Edit project** to add local folders and choose the primary folder, which controls where new chats start, Git operations run, and the app discovers `AGENTS.md`, skills, and `config.toml`. Use secondary folders for search, reading, and editing, and select **Review** to inspect diffs across the project's repositories.

### Worktrees, forks, and diff review

The desktop app organizes agent threads by project and can run agents in separate Git worktrees on the same repository. Review or comment on an agent's diff in its thread, open the changes in an editor, or check them out locally when ready.

*Source: codex-app.*

Use the title menu to fork a local chat. In a Git project, the menu also offers to fork the chat into a new worktree.

Turn off **Ask before deleting worktrees** under **Settings → Worktrees** to skip confirmation when manually deleting a worktree.

### Sidebar Activity view (2026-07-10-2026-08-18)

Select the sidebar bell or press `Cmd/Ctrl+Opt+U` to see recently active chats and chats that need attention.

### Resuming interrupted desktop chats

Current behavior (changelog-2026-11): The desktop app resumes eligible local chats automatically when reopened. A chat must still be interrupted, have been active in the preceding 24 hours, and belong to the signed-in account.

Earlier behavior (changelog-2026-10): After reopening the desktop app, choose **Resume** or **Keep paused** for interrupted local chats that were active in the preceding 24 hours. The prompt requires the same signed-in account.

Eligible local chats interrupted by a desktop app update resume automatically after the app restarts.

## Skills and automation

### Creating, sharing, and recording skills

Create and manage skills in the app, then invoke them explicitly or let the agent select them based on the task. Skills created in the app also work in the CLI and IDE extension, and you can check skills into a repository to share them with your team.

*Source: codex-app.*

On macOS, demonstrate a workflow with Record & Replay to turn it into a reusable skill when Computer Use is available and enabled. Availability now includes the EU, the UK, and Switzerland.

*Source: 2026-07-10-2026-08-18.*

### Scheduled Automations and timing

Set up an Automation with instructions, a schedule, and optional skills. At launch, scheduled runs depended on your computer being open, and completed runs appeared in a review queue where you could continue the work.

*Source: codex-app.*

Desktop Automations scheduled multiple times within an hour can start up to two minutes early or late.

### Event-triggered scheduled tasks

On eligible web and mobile accounts, connect and approve the relevant integration to trigger a task from Gmail sender or subject matches, Slack channel activity, or GitHub pull request events. Slack requires the integration to join each watched channel and GitHub requires repository access, while the event trigger replaces the time-based schedule and **Scheduled** shows pending events and offers **Run now**.

## Browser, history, and local sharing

### Computer History and availability

Opt in on macOS to let the assistant use a timeline and memories from selected apps and websites. You can pause collection or review and delete history, and initial availability covers Pro, Business, and Enterprise outside the EEA, Switzerland, and the UK, with workspace administrators enabling access for Business and Enterprise.

*Source: 2026-07-10-2026-08-18.*

On macOS, Computer History now covers the EEA, Switzerland, and the UK. It requires Memories and defaults to off.

### Built-in browser history (2026-07-10-2026-08-18)

Type in the address bar to revisit pages from your history or search the web when there is no match. Manage browsing history in **Settings** and let the assistant search it to find a page you previously visited.

### Browser extensions and page context

Use the Chrome extension to mention an open tab, send highlighted text to side chat, or ask about a YouTube video. The page context menu also offers **Ask ChatGPT**.

*Source: 2026-07-10-2026-08-18.*

Set up the extension under **Settings → Computer Use** to use tab mentions and browser control in Edge, Brave, Opera, and Vivaldi. Side chat is available in Edge, Brave, and Vivaldi.

### Website tools in the built-in browser

WebMCP lets the desktop agent use tools provided by the open website, subject to existing site access and action confirmations. It requires an updated desktop app and a compatible model, and availability excludes Enterprise and Edu workspaces.

### Messages on macOS

Use the Messages plugin in the macOS app to find chats and prepare or send messages. By default, sending requires approval of the message and its recipients.

### Sharing local thread snapshots

Share a read-only snapshot of a local thread from the macOS app, then manage or revoke the link under **Data controls → Shared links**. A personal-account link is accessible to anyone with the link, while a workspace-account link is limited to members of the originating workspace.

## Desktop conversations and media

### Voice coordination across threads (2026-07-10-2026-08-18)

Start a chat or task in voice mode, then ask it to start, check, or steer work in other threads. On macOS, enable **Screen context** to share a snapshot of the frontmost window, and use voice on the desktop or through Remote on iOS with Plus, Pro, Business, Edu, or Enterprise.

### Floating desktop Quick Chat

Press Option+Space on macOS or Windows+Alt+P on Windows to focus Quick Chat in the floating Pets controls. Use `@` to add context or `$` to select a skill.

### Sharing the frontmost window on Windows

Press both Alt keys to attach an appshot of the frontmost window. It includes a screenshot and available text from that window.

### Desktop composer predictions

Press Tab after a response to put a suggested follow-up into the composer as an editable draft. The beta covers eligible personal Pro users aged 18 or older in supported regions, in local or SSH threads using a compatible model.

### Refining generated images (2026-07-10-2026-08-18)

Open generated images in the expanded viewer and switch between **Focused view** and **Canvas view**. Add comments across images, select the images to change, and send targeted edits from the conversation.

### Desktop file previews

Open a CSV to preview it as a table and choose **View source** to edit it in the same tab. When you open another Markdown file, the editor remembers whether you last used source or preview.

### ZIP file browsing

Open a ZIP in the desktop file viewer to browse folders and preview files such as PDFs and images without extracting the archive.

## iOS projects, tasks, and navigation

### iOS task creation across hosts

When starting a task on iOS, use the project picker to choose Cloud or a project on a paired computer. The folder picker can switch drives on Windows hosts.

### iOS worktree setup

Choose a starting branch or bring local changes into a new worktree. The app remembers the worktree mode and setup environment per project, and on iOS 26 setup can continue in the background with Live Activity progress.

### iOS task search

Search task titles and conversation content on connected hosts from iOS Remote.

### iOS task and subagent navigation

Open task links directly on iOS, use `@` to mention chats on other connected hosts, and tap a subagent's name in task activity to open its conversation.

### iOS task context

Use `@` in the composer to reference other tasks. Side chats carry over attachments, selected text, and review comments, and the changes view can browse nested Git repositories.

### Saved side chats on iOS

Side chats are saved on compatible paired computers. Reopen them from the original task.

### iOS goal resumption (2026-07-10-2026-08-18)

Resume blocked or usage-limited goals from the iOS app.

### iOS background commands

On supported remote hosts, tap the control above the composer to view or stop background commands.

### iOS task and usage widgets

Use Home Screen widgets to see recent tasks from selected computers, and Home Screen or Lock Screen widgets to check remaining usage and reset times.

## iOS composer, follow-ups, and content

### iOS Remote launch and drafts (2026-07-10-2026-08-18)

A launch setting opens directly in Remote, and linked folders open in the files sheet. The composer restores unsent prompts when you switch tasks, hosts, or workspaces, and autocomplete includes desktop plugin mentions and skills from installed plugins.

### iOS composer controls

Use the composer gauge to view or change reasoning effort, or open the full-screen editor for longer prompts.

### iOS steering messages (2026-07-10-2026-08-18)

Canceling or editing a steering message before delivery prevents the original version from being sent.

### iOS follow-up delivery

Follow-ups steer running tasks by default unless you have saved a different preference. Tasks using a custom provider keep their model and reasoning effort when you send a follow-up from iOS.

### iOS attachments and queued prompts

Attachments work across connected hosts, including Windows and Linux, and can include videos from the Photo Library. Queued prompts sync with the connected host, remain editable, and send while the app is in the background.

### iOS composer recovery

The app restores draft attachments and annotations after you reopen a task or restart the app. Canceling a queued prompt returns its recoverable text and attachments to the composer.

### iOS full-screen attachments

Paste images and files into the full-screen composer, then preview or remove them there. Open files from sent prompts or retry failed prompts with their original attachments.

### iOS task content and approvals (2026-07-10-2026-08-18)

Task transcripts can render inline visualizations and Mermaid diagrams and show interactive forms, including standard MCP forms. You can edit message approvals.

### iOS unanswered questions

Unanswered questions remain available after a turn finishes and when you reopen the chat.

### iOS inline media and cited files

Responses can show inline page previews and play audio and video in place. File citations open directly in the file viewer, which renders Markdown files by default.

### iOS voice in existing tasks (2026-07-10-2026-08-18)

Start voice from an existing task composer and let task actions continue in the background. Voice uses your selected voice and follows the **Background Conversations** setting.
