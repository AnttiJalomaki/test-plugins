# CLI, Builds, and Utilities

## Release availability and platform requirements

### Withdrawn release

*Source batch: 3.52.0.*

SQLite withdrew 3.52.0 because some new features caused backward-compatibility issues. All features planned for 3.52.0 moved to 3.53.0. [SQLite 3.53.0 release notes](https://www.sqlite.org/changes.html#version_3_53_0)

### Windows build requirements

*Source batch: 2026-10-sqlite-release-notes.*

Windows builds now require Windows Vista or later, dropping Windows XP and Windows CE support. Compile with `-DSQLITE_UWP=1` for UWP and WebUI applications. [Release notes](https://www.sqlite.org/releaselog/current.html)

### Windows RT support

*Source batch: 3.53.0.*

SQLite 3.53.0 drops support for Windows RT. [SQLite 3.53.0 release notes](https://sqlite.org/releaselog/3_53_0.html)

### Windows console I/O build option

*Source batch: 3.49.0.*

For Windows command-line tools such as the SQLite CLI, define `SQLITE_USE_W32_FOR_CONSOLE_IO` to use Win32 APIs for console I/O. This replaces the removed `SQLITE_USE_STDIO_FOR_CONSOLE` option.

### Structured Exception Handling on Windows

SQLite 3.43.0 introduced `SQLITE_USE_SEH` for access to SQLite's memory-mapped WAL shared-memory file on Windows and enabled it in `Makefile.msc`. From 3.44.0 it defaults to enabled with the Microsoft C compiler. Define `SQLITE_OMIT_SEH` to disable it. [Enable option](https://www.sqlite.org/compile.html#use_seh) · [Omit option](https://www.sqlite.org/compile.html#omit_seh)

### UTF-8 builds of SQLite 1

From SQLite 1.0.29, configure with `--enable-utf8` for UTF-8 behavior in `LIKE`, `GLOB`, `length()`, and `substr()`. The default remains ISO-8859, with conversion at the Tcl interface boundary when Tcl uses UTF-8 internally.

## Building, installing, and verifying source

### Canonical-source builds without Tcl

*Source batch: 3.48.0.*

The canonical-source `configure` script uses Autosetup. Most targets build with a C compiler and `make` or `nmake`. Tests and Tcl-dependent tools such as `sqlite3_analyzer` still require Tcl.

### Autosetup for amalgamation tarballs

*Source batch: 3.49.0.*

The main `./configure` script in the precompiled amalgamation tarball now uses Autosetup. The deprecated `tea/` subdirectory uses Autotools for its configure script.

### Staged installs with `DESTDIR`

*Source batch: 3.47.0.*

In 3.47.1, the `make install` target again honors `DESTDIR` when staging an installation.

### Source builds on Cygwin, MinGW, and Termux

*Source batch: 3.50.0-update-2.*

SQLite 3.50.0 improves support for building from source on Cygwin, MinGW, and Termux.

### CLI file I/O builds on MinGW

*Source batch: 3.50.0.*

SQLite 3.50.2 fixes MinGW builds of the file I/O extension used by the CLI.

### Verifying a canonical source tree

From 3.43.0, run `make verify-source` in a canonical SQLite source checkout to check for unintentional source changes. The target requires the canonical source tree. [Canonical source](https://www.sqlite.org/amalg-v-canon.html#canon)

### 64-bit JavaScript/WASM builds

*Source batch: 3.51.0.*

The make-based JavaScript/WASM build supports custom 64-bit WASM builds.

## Opening databases and executing scripts

### Opening only existing databases in the CLI

*Source batch: 3.51.0.*

Pass `--ifexists` at startup or to `.open` to fail when the database path is missing. [CLI reference](https://www.sqlite.org/cli.html#dotopen)

```sh
sqlite3 --ifexists app.db
```

```text
.open --ifexists app.db
```

### Script files as CLI arguments

*Source batch: 3.53.0.*

A command-line argument naming a nonempty `.sql` or `.txt` file is executed as a script. It can contain SQL and dot-commands. [CLI reference](https://www.sqlite.org/cli.html)

```sh
sqlite3 app.db setup.sql
```

### CLI statement terminators

*Source batch: 2026-10-sqlite-release-notes.*

End SQL statements with `;` in CLI scripts that previously used a line containing only `go` or `/`. Build the CLI with `-DSQLITE_SHELL_LEGACY_COMMAND_TERMINATOR` to retain those terminators. [Release notes](https://www.sqlite.org/releaselog/current.html)

### Trailing semicolons on dot-commands

*Source batch: 3.53.0.*

The CLI ignores an unquoted trailing semicolon on a dot-command such as `.tables;`. [Dot-command reference](https://www.sqlite.org/cli.html#dotcmd)

### Double-quoted strings in the CLI

The CLI disables double-quoted string literals by default from 3.41.0. Use single quotes for string literals, or use these settings to run legacy SQL. From 3.45.0 the CLI recognizes replay of `.dump` output and adjusts compatibility settings automatically. [Double-quoted literals](https://www.sqlite.org/quirks.html#dblquote)

```text
.dbconfig dqs_dml on
.dbconfig dqs_ddl on
```

### Test-only shell commands

From 3.42.0, start the CLI with `--unsafe-testing` to use test-only dot-commands such as `.testctrl`. [CLI reference](https://www.sqlite.org/cli.html)

### CLI script checks

*Source batch: 3.53.0-update-2.*

SQLite 3.53.0 fixes `.testcase` and `.check` so they can be used in CLI regression scripts. The source tree's test suite exercises both commands. [CLI reference](https://sqlite.org/cli.html)

## Formatting results and prompts

### CLI output defaults

*Source batch: 3.53.0.*

Interactive sessions default to Unicode boxes. Batch sessions retain the legacy default, and tabular modes right-align numeric values by default. [CLI output modes](https://www.sqlite.org/climode.html)

### CLI column headers and row counts

*Source batch: 2026-10-sqlite-release-notes.*

Columnar modes now default to `--titles always`, which prints headers even for empty results. Use `-titles on` to restore headers only for nonempty results, or `--rowcount on` to display the number of rows. [Column titles](https://www.sqlite.org/climode.html#opt-title) and [row counts](https://www.sqlite.org/climode.html#opt-rowcount)

```text
.mode column -titles on --rowcount on
```

### CLI mode changes reset separators

From 3.17.0, switching to `.mode line`, `.mode list`, `.mode column`, or `.mode tcl` restores that mode’s default column and row separators. Set a custom `.separator` after switching modes. [CLI reference](https://www.sqlite.org/cli.html)

### CLI output formatting controls

*Source batch: 3.53.0-update-2.*

The CLI expands the formatting controls available through `.mode`. [Output mode reference](https://sqlite.org/climode.html)

### CLI numeric formats

*Source batch: 2026-10-sqlite-release-notes.*

Use `.mode --ifmt` and `.mode --fpfmt` with SQLite printf format strings to control how integers and floating-point values appear. [Integer format](https://www.sqlite.org/climode.html#opt-ifmt) and [floating-point format](https://www.sqlite.org/climode.html#opt-fpfmt)

```text
.mode column --ifmt '%06lld' --fpfmt '%.2f'
SELECT 42 AS quantity, 3.5 AS price;
```

### CLI prompt customization

*Source batch: 2026-10-sqlite-release-notes.*

Set `SQLITE_PS1` and `SQLITE_PS2` to initialize the primary and continuation prompts. Prompt strings can expand escape sequences to show CLI state, and the default prompt honors `NO_COLOR`. [CLI prompt reference](https://www.sqlite.org/cliprompt.html#esccd)

```sh
SQLITE_PS1='db> ' SQLITE_PS2='...> ' sqlite3
```

### CLI CSV display limits

*Source batch: 2026-10-sqlite-release-notes.*

The `-csv` command-line option disables display limits. [Release notes](https://www.sqlite.org/releaselog/current.html)

### Zero bytes in CLI BLOB output

*Source batch: 2026-10-sqlite-release-notes.*

On Unix, the CLI preserves zero bytes when writing unformatted BLOB values. [CLI reference](https://www.sqlite.org/cli.html)

### Double-width characters in CLI output

*Source batch: 3.51.0-update-2.*

The CLI's `box` and `column` modes account for double-width characters when aligning columns. [CLI reference](https://www.sqlite.org/cli.html)

### CLI column width limit

*Source batch: 3.51.0.*

The CLI's `.width` command limits column widths to 30,000. [CLI reference](https://www.sqlite.org/cli.html)

### Control characters in CLI output and dumps

*Source batch: 3.50.0.*

The CLI escapes most control characters by default. `.dump` uses `unistr()` to encode special characters, so restoring a dump containing those expressions requires SQLite 3.50.0 or later. Set `--escape off` when producing a dump for an older SQLite version. [CLI reference](https://www.sqlite.org/cli.html#ctrlchr)

## Inspecting schemas and database contents

### Disk usage reporting

*Source batch: 2026-10-sqlite-release-notes.*

The optional `diskused()` SQL extension provides database space-use reporting. The CLI exposes it as `.diskused`, replacing the deprecated `sqlite3_analyzer` utility. [Disk usage function](https://www.sqlite.org/diskusedfunc.html)

### WITHOUT ROWID statistics in `sqlite3_analyzer`

*Source batch: 3.47.0.*

Reports from `sqlite3_analyzer` break out statistics for `WITHOUT ROWID` tables.

### Index names in `.indexes` patterns

*Source batch: 3.53.0.*

`.indexes PATTERN` now matches PATTERN against index names. Scripts that passed a table-name pattern may need to change it. [CLI reference](https://www.sqlite.org/cli.html)

### Additional `.indexes` options

*Source batch: 3.53.0-update-2.*

The CLI's `.indexes` command accepts additional options for listing indexes. [CLI reference](https://sqlite.org/cli.html)

### Indented schema output for partial indexes

*Source batch: 3.50.0-update-2.*

The CLI formats complex partial indexes differently in `.schema --indent` output. This can affect tools that compare the output as text. [CLI reference](https://www.sqlite.org/cli.html#dschema)

### The `.dbtotxt` shell command

*Source batch: 3.48.0.*

Run `.dbtotxt` in the SQLite CLI to dump the database as text.

### The `.www` shell command

*Source batch: 3.47.0.*

The SQLite CLI adds the `.www` dot-command. [Command reference](https://www.sqlite.org/cli.html#dotwww)

### Read-only imposter tables

*Source batch: 3.51.0.*

The CLI's `.imposter` command creates read-only imposter tables that work with `VACUUM`. The command is available with the CLI's default options. [Imposter tables](https://www.sqlite.org/imposter.html)

## Timing and interrupting CLI statements

### Timing one CLI statement

*Source batch: 3.53.0.*

Use `.timer once` to print timing for the next SQL statement only. [CLI reference](https://www.sqlite.org/cli.html)

### Microsecond precision in CLI timings

*Source batch: 3.51.0-update-2.*

The CLI's `.timer` output reports timings to microsecond precision. [CLI reference](https://www.sqlite.org/cli.html)

### CLI statement timeouts

*Source batch: 3.53.0.*

Set `--timeout S` on `.progress` to interrupt SQL statements after `S` seconds. [CLI reference](https://www.sqlite.org/cli.html)

## Comparing and replicating databases

### Missing second database in `sqldiff`

*Source batch: 3.47.0.*

If the second database path is missing, `sqldiff` skips creating an empty database at that path.

### `sqlite3_rsync` journal modes and remote paths

*Source batch: 3.50.0.*

`sqlite3_rsync` now supports databases in rollback-journal mode. On macOS, the tool can find the remote executable in `$HOME/bin`, `/usr/local/bin`, or `/opt/homebrew/bin`. SQLite 3.50.1 fixes a case where replication could omit the last database page. [Replication utility reference](https://www.sqlite.org/rsync.html)

### SSH port for `sqlite3_rsync`

*Source batch: 3.53.0.*

Use `-p PORT` or `--port PORT` to set the SSH port for remote replication. [Replication utility reference](https://www.sqlite.org/rsync.html)

### Windows line endings in `sqlite3_rsync.exe`

*Source batch: 3.47.1.*

SQLite 3.47.1 corrects a line-ending problem in the Windows `sqlite3_rsync.exe` utility introduced in 3.47.0.

## Tcl integration and result formatting

### Tcl 9 support

*Source batch: 3.47.0.*

The SQLite Tcl interface supports Tcl 9.

### Tcl query rows as dictionaries

*Source batch: 3.51.0.*

Use `db eval -asdict` to pass each result row to the Tcl script as a dictionary keyed by column name. [Tcl interface](https://www.sqlite.org/tclsqlite.html)

```tcl
db eval -asdict {SELECT 42 AS answer} row {
    puts [dict get $row answer]
}
```

### Returning SQL NULL from Tcl functions

*Source batch: 3.51.0.*

A Tcl callback registered as a SQL function can use `break` to return SQL `NULL`. [Tcl interface](https://www.sqlite.org/tclsqlite.html)

```tcl
db function sql_null {break}
db onecolumn {SELECT sql_null() IS NULL}
```

### Query Result Formatter

*Source batch: 3.53.0.*

The Query Result Formatter (QRF) formats query results for fixed-width displays. Tcl exposes it as the connection's `format` method. [QRF library](https://sqlite.org/src/file/ext/qrf) · [Tcl interface](https://www.sqlite.org/tclsqlite.html#format)

### BLOB arguments to Tcl SQL functions

From SQLite 3.2.3, the Tcl interface can pass SQL BLOB arguments to Tcl callbacks registered as SQL functions. Those callbacks can receive binary data directly.

## SQLite 2 import and dump compatibility

### Legacy `COPY` file syntax

From SQLite 2.3.0, `COPY` reads a field containing `\N` as SQL `NULL` and interprets a backslash before a newline as an escape. SQLite 2.6.2 accepts LF, CRLF, and CR line endings in `COPY` input files.

### `INSERT` statements in legacy shell dumps

From SQLite 2.0.1, `.dump` generates `INSERT` statements in place of `COPY`. This lets dumps preserve values with embedded newlines.
