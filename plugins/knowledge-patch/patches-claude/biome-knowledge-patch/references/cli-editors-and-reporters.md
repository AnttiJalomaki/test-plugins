# CLI, Editors, and Reporters

## Initialize, upgrade, and apply fixes

### Project-aware initialization

(2.3.0)

`biome init` enables Git VCS integration with `vcs.useIgnoreFile: true` when it finds a supported ignore file. It adds a force-ignore pattern when it detects a `dist/` directory.

### Standalone upgrades

(2.5-guide)

`biome upgrade` invokes `brew upgrade biome` for Homebrew installs and updates manually installed binaries from the latest release. For npm installs it directs users to their package manager.

### Write flags for fixes

(1.8.0)

For `lint` and `check`, use `--write` or `--fix` in place of deprecated `--apply`. Add `--unsafe` to include unsafe fixes, replacing `--apply-unsafe`. The `format` and `migrate` commands also accept `--fix` as an alias for `--write`.

### Formatting after code fixes

(2.4-guide)

`biome check --write` now formats code after applying safe fixes. The formatting also applies when `--unsafe` is included.

## Select paths, rules, domains, and plugins

### Staged-file checks

(1.7-guide)

`--staged` selects paths from Git's index and checks their working-tree contents, including any unstaged edits to those paths.

```sh
biome check --staged .
```

### CLI filtering

(1.7.0)

`--diagnostic-level` also filters formatter and import organizer diagnostics. `--changed` filters Git's changed paths to files present under the current directory.

### Focused lint runs

(1.8.0)

`biome lint --only` and `--skip` accept rule IDs and group names, and `--skip` takes precedence. Selecting a disabled rule by ID enables it at `error` if recommended or `warn` otherwise. Selecting a group enables its recommended setting while preserving explicit rule disables. Select nursery rules by ID.

```sh
biome lint --only=style --skip=style/useNamingConvention
```

### Nursery group filters and fixes

(1.9.0)

Starting in 1.9, `biome lint --only=nursery` and `biome lint --skip=nursery` accept the whole nursery group. `biome lint --write` also honors both rule filters when applying fixes.

### Domain filters for lint

(2.3.0)

`biome lint --only` and `--skip` now accept domain names. These commands select the project domain and exclude the test domain from a configured run, respectively.

```sh
biome lint --only=project
biome lint --skip=test
```

### Check and CI selectors

(2.4-guide)

`biome check` and `biome ci` now accept `--only` and `--skip` for lint rules, Assist actions, their groups, and lint domains.

```sh
biome check --only=source/useSortedKeys ./src
biome ci --skip=project ./src
```

### CLI filters for lint plugins

(2.5.1)

`--only` and `--skip` now filter configured lint plugins as well as built-in rules.

### CLI diagnostic filtering in 2.4.10

(2.4.0)

`--diagnostic-level=error` retains enforced Assist violations such as `useSortedKeys` as errors and excludes warnings and infos from the summary counts. `--skip` also silences unused-suppression diagnostics for skipped rules and domains.

### Framework files on standard input in 1.7.3

(1.7.0)

Pass the original path to `--stdin-file-path` when piping Astro, Svelte, or Vue source to Biome.

```sh
biome lint --stdin-file-path=src/Widget.vue < src/Widget.vue
```

### Parser and error-formatting CLI flags

(2.3.0)

Use `--css-parse-css-modules` or `--css-parse-tailwind-directives` to enable CSS Modules or Tailwind v4 directives and functions for a run. Use `--json-parse-allow-comments` and `--json-parse-allow-trailing-commas` to control JSON parsing. `--format-with-errors` allows formatting files with parse errors.

```sh
biome format --format-with-errors=true src/app.js
```

## Watch files and profile rules

### Read-only watch mode and watcher environment variables

(2.5-guide)

Pass `--watch` to `lint`, `format`, or `check` to refresh diagnostics as project files change. Watch mode is read-only and incompatible with `--fix` and `--write`.

```sh
biome check --watch ./src
```

(2.5)

Set `BIOME_WATCHER_KIND` to select the watcher used by `--watch`. The 2.5 release post lists `BIOME_WATCHER_POLLING` as a polling control for this mode.

```sh
BIOME_WATCHER_KIND=polling biome check --watch ./src
```

### Rule profiling

(2.4-guide)

Pass `--profile-rules` to `biome lint` or `biome check` to see timing and invocation counts for lint rules, Assist actions, and GritQL plugins. The reported execution time excludes syntax-tree queries.

### Per-plugin profiling output

(2.5.3)

`--profile-rules` now gives each plugin a separate `plugin/<pluginName>` entry, using the same name as plugin suppressions.

## Choose diagnostic output and exit behavior

### JSON diagnostic reports

(1.7-guide)

Use `--reporter=json` for compact JSON diagnostics or `--reporter=json-pretty` for indented output. The report schema is experimental in 1.7.

```sh
biome lint --reporter=json-pretty .
```

### Diagnostic reporters

(1.8.0)

`--reporter=summary` groups lint counts by rule and severity and lists files needing formatting or import sorting. `--reporter=junit` produces JUnit XML and `--reporter=github` emits workflow annotations. Starting in 1.8.3, the workflow reporter disables color so annotations are recognized.

### Diagnostic limits and CI reports

(1.9.0)

Use `--max-diagnostics=none` to show all diagnostics with the default reporter. Nondefault reporters lift the cap regardless of `--max-diagnostics`. The GitHub reporter now includes formatting and import organization diagnostics, and the summary reporter includes parsing diagnostics starting in 1.9.4.

```sh
biome ci --reporter=gitlab . > gl-code-quality-report.json
```

The `gitlab` reporter emits GitLab Code Quality JSON.

### Checkstyle and RDJSON reporters

(2.3.0)

Select `--reporter=checkstyle` for Checkstyle XML or `--reporter=rdjson` for Reviewdog JSON.

```sh
biome ci --reporter=checkstyle . > checkstyle.xml
biome ci --reporter=rdjson . > biome.rdjson
```

### Multiple reporters and report files

(2.4-guide)

Repeat `--reporter` to combine outputs. To direct a reporter to a file, place `--reporter-file` immediately after its `--reporter` flag. The new `sarif` reporter emits SARIF diagnostics.

```sh
biome ci --reporter=default --reporter=sarif --reporter-file=biome-results.sarif
```

### Concise CLI diagnostics

(2.5-guide)

Pass `--reporter=concise` for one line per diagnostic with severity, file position, diagnostic category, and message.

### GitHub Actions reporter in 2.4.3

(2.4.0)

`biome ci` automatically enables the GitHub reporter on GitHub Actions.

### JSON diagnostics on Windows

(2.5.1)

The `json` and `json-pretty` reporters now escape backslashes in `location.path`, so diagnostics with Windows-style paths can be read by a standard JSON parser.

### Default reporter output

(2026-10-biomejs-biome-release-notes)

In 2.6.3 the default CLI reporter writes the command summary, the `--max-diagnostics` warning, and skipped-fix notices to stderr along with diagnostics.

### Verbose file lists

(1.9.0)

`--verbose` lists processed files and files changed by fixes. The processed list covers supported files that pass Biome's ignore filters. The fixed list contains only files whose contents changed.

### Exit status for standard input

(1.9.0)

A command reading standard input can now exit with an error when diagnostics remain unfixed. For example, `echo 'let x = 1' | biome lint --stdin-file-path=stdin.js` exits with status 1. Version 1.9.3 also fixes a spurious error exit from `biome lint --write` or `biome lint --fix`.

## Configure and inspect the daemon

### Daemon log cleanup

(1.8.0)

Run `biome clean` to delete the daemon's log files.

### Daemon log location and prefix

(1.9.0)

`biome start` and `biome lsp-proxy` accept `--log-path` for the log directory and `--log-prefix-name` for the filename prefix, which defaults to `server.log`. Use `BIOME_LOG_PATH` and `BIOME_LOG_PREFIX_NAME` to set the corresponding values through the environment. From 1.9.2 the language server keeps at most seven log files.

```sh
biome start --log-path=./biome-logs --log-prefix-name=workspace.log
```

### Daemon file watcher controls

(2.4-guide)

`biome start` and `biome lsp-proxy` accept `--watcher-kind` (`BIOME_WATCHER_KIND`) with `recommended` as the default, `polling` for polling, or `none` to disable watching. Set `--watcher-polling-interval` (`BIOME_WATCHER_POLLING_INTERVAL`) in milliseconds for polling mode. It defaults to 2000.

```sh
biome lsp-proxy --watcher-kind=polling --watcher-polling-interval=1000
```

### Logging options

(2.4-guide)

`format`, `lint`, `check`, `ci`, `search`, `lsp-proxy`, and `start` accept `--log-file` (`BIOME_LOG_FILE`), `--log-kind` (`BIOME_LOG_KIND`), and `--log-level` (`BIOME_LOG_LEVEL`). Log levels are `debug`, `info`, `warn`, `error`, and `none`.

### Daemon log inspection

(biome-changelog-v1-part-002)

Run `biome rage --daemon-logs` in 1.3.0 and later to print the daemon logs. Starting in 1.5.0, `biome explain daemon-logs` prints the directory containing them.

### CLI log output

(biome-changelog-v1-part-002)

In 1.3.0, command logging is off by default. To enable it with machine-readable output, run `biome format --log-level=info --log-kind=json ./src`. The other output kinds are `compact` and `pretty`, with `pretty` as the default.

### Language server log level

(2026-09-biomejs-biome-release-notes)

The CLI passes the selected log level to the daemon, so editor sessions honor the requested verbosity.

### On-disk checks with a shared daemon

(2026-10-biomejs-biome-release-notes)

CLI commands using `--use-server` read files from disk even when an editor connected to the same daemon has unsaved changes. Each client keeps its own open-file text, and disk changes leave the editor buffer intact until the file closes.

### Fatal error backtraces

(2.4-guide)

Set `RUST_BACKTRACE=1` when invoking Biome to include a stack trace in fatal error output.

### CLI configuration diagnostics

(biome-changelog-v1-part-001)

Biome 1.6.0 adds `biome rage --linter` and `biome rage --formatter` to inspect the respective tool configurations.

## Configure editors and navigate code

### JSX in JavaScript editor documents

(1.7-guide)

The Biome extension now parses JSX in `.js` documents using the JavaScript language identifier.

### Invalid editor configuration

(1.8.0)

The language server shows a configuration error and continues parsing with defaults. Formatting and linting resume once the configuration is fixed.

### Editor code action settings

(1.9.0)

In 1.9.2, the language server respects the editor's `quickfix.biome`, `source.organizeImports.biome`, and `source.fixAll.biome` settings. An editor setting of `"source.organizeImports.biome": false` disables the editor action even with `organizeImports.enabled: true` in `biome.json`.

### Editor configuration overrides

(2.4-guide)

The language server merges inline settings over the project configuration. CLI runs still use the project configuration. In VS Code, put the override under `biome.lsp.inlineConfig`. In Zed, use `lsp.biome.settings.inline_config`.

```json
{
  "biome.lsp": {
    "inlineConfig": { "linter": { "rules": { "suspicious": { "noConsole": "off" } } } }
  }
}
```

### Editor configuration paths and save actions

(2.4.0)

From 2.4.6, the language server resolves relative `configurationPath` settings, and from 2.4.7 it handles config files outside the workspace. From 2.4.8, disabling `source.organizeImports.biome` also keeps import sorting out of `source.fixAll.biome`.

### Opt-in go-to-definition and navigation targets

(2.5-guide)

The language server can navigate to local or imported JavaScript variables, types, and JSX components, and to CSS class definitions referenced in JSX, Vue, Svelte, or Astro. It can also resolve component references across framework templates and navigate from template variables to local or imported definitions.

(2.5.1)

Go-to-definition is disabled by default. Enable it in the extension settings for your editor to let the language server scan the project and build the module graph for navigation.

### Language server configuration reloads

(2026-10-biomejs-biome-release-notes)

The language server warns when it cannot parse the configuration file and reparses open files when parser settings such as `json.parser.allowComments` change.

## Use the JavaScript API

### Lint fixes from JavaScript

(biome-changelog-v1-part-001)

Since 1.6.2, the JavaScript API's `Biome.lintContent` method can apply lint fixes to the supplied content.

### JavaScript diagnostic spans

(2.5-guide)

The JavaScript API exposes `spanInBytesToSpanInCodeUnits` to convert byte-based diagnostic spans into UTF-16 code unit offsets for JavaScript strings.
