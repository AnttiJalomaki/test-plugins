# CLI, Builds, and Utilities

## Building SQLite and the CLI

### Canonical-source build dependencies
Version boundary: Changed in 3.48.0

Most targets built from canonical sources now require only a C compiler and `make` or `nmake`. Tcl is still required for tests and for tools that use Tcl, such as `sqlite3_analyzer`.

Source: <https://www.sqlite.org/changes.html>

### Configure scope for amalgamation builds
Version boundary: Changed in 3.48.0

The switch to Autosetup applies only to canonical-source builds. The `sqlite3-autoconf-NNNNNNN.tar.gz` amalgamation tarball uses its own `./configure` script.

Source: <https://www.sqlite.org/releaselog/3_48_0.html>

### Autosetup in the amalgamation tarball
Version boundary: Changed in 3.49.0

The main `configure` script in the precompiled amalgamation tarball switches from Autotools to Autosetup. The deprecated TEA subdirectory's configuration script still uses Autotools.

Source: <https://www.sqlite.org/changes.html>

### Staged installation with `DESTDIR`
Version boundary: Changed in 3.47.1

The makefiles' `install` target again honors `DESTDIR`.

Source: <https://www.sqlite.org/changes.html>

### Windows console I/O for command-line tools
Version boundary: Changed in 3.49.0

Use `SQLITE_USE_W32_FOR_CONSOLE_IO` to select Win32 APIs in place of stdio for console I/O. This compile-time option replaces `SQLITE_USE_STDIO_FOR_CONSOLE` and applies only to Windows builds of SQLite command-line tools such as the CLI.

Source: <https://www.sqlite.org/changes.html>

### Building the CLI file I/O extension with MinGW
Version boundary: Changed in 3.50.2

The file I/O extension used by the CLI can be built with the MinGW compiler chain.

Source: <https://www.sqlite.org/changes.html>

### Build support on Cygwin, MinGW, and Termux
Version boundary: Changed in 3.50.0

SQLite improves build support on Cygwin, MinGW, and similar environments, as well as on Termux.

Source: <https://www.sqlite.org/releaselog/3_50_0.html>

### Structured Exception Handling in Microsoft C builds
Version boundary: Changed in 3.44.0

Builds using the Microsoft C compiler enable `SQLITE_USE_SEH` by default. Compile with `-DSQLITE_OMIT_SEH` to disable it.

Source: <https://www.sqlite.org/changes.html>

### Windows RT support
Version boundary: Removed in 3.53.0

SQLite discontinues support for Windows RT.

Source: <https://www.sqlite.org/changes.html>

### Windows build requirements
Version boundary: Changed in 3.54.0

Windows builds now require Windows Vista or later, dropping support for Windows XP, earlier Windows versions, and Windows CE. Compile UWP and WebUI applications with `-DSQLITE_UWP=1`.

Source: <https://www.sqlite.org/releaselog/current.html>

### 64-bit JavaScript/WASM builds
Version boundary: Added in 3.51.0

SQLite supports custom 64-bit JavaScript/WASM builds with `make`. The canonical builds remain 32-bit.

Source: <https://www.sqlite.org/changes.html>

### UTF-8 builds of SQLite 1
Version boundary: Changed in 1.0.29

Pass `--enable-utf8` to `configure` to make SQLite treat stored data as UTF-8. The default remains ISO-8859, and the encoding choice affects only `LIKE`, `GLOB`, `length()`, and `substr()`.

Source: <https://www.sqlite.org/changes.html>

## Prompts, output, and display modes

### CLI prompt customization
Version boundary: Changed in 3.54.0

CLI prompt strings may contain escape sequences that show session state. At startup, the CLI uses `SQLITE_PS1` and `SQLITE_PS2` if set, as in `SQLITE_PS1='db> ' SQLITE_PS2='...> ' sqlite3`. The default prompt uses escape sequences and honors `NO_COLOR`.

Source: <https://www.sqlite.org/releaselog/current.html>

### CLI output defaults
Version boundary: Changed in 3.53.0

Interactive CLI sessions default to Unicode box-drawing output via QRF, while batch sessions use the legacy output format. Tabular output modes right-align numeric values by default.

Source: <https://www.sqlite.org/changes.html>

### Column headers and row counts in the CLI
Version boundary: Changed in 3.54.0

Columnar modes show column headers even for empty results by default (`--titles always`). Use `.mode column --rowcount on` to show the row count or `.mode column -titles on` to restore the previous header behavior.

Source: <https://www.sqlite.org/releaselog/current.html>

### Integer and floating-point formats in the CLI
Version boundary: Added in 3.54.0

The `.mode` options `--ifmt` and `--fpfmt` take printf-style formats for integers and floating-point values, respectively. For example, `.mode column --ifmt %06lld --fpfmt %.2f` sets both formats.

Source: <https://www.sqlite.org/releaselog/current.html>

### Disk usage reporting
Version boundary: Added in 3.54.0

The optional `diskused()` SQL extension powers the CLI's `.diskused` command. The command replaces the standalone `sqlite3_analyzer` utility, which is now deprecated.

Source: <https://www.sqlite.org/releaselog/current.html>

### Zero bytes in CLI BLOB output
Version boundary: Changed in 3.54.0

On Unix, the CLI preserves zero bytes when it outputs unformatted BLOB values.

Source: <https://www.sqlite.org/releaselog/current.html>

### CLI column width limit
Version boundary: Changed in 3.51.0

Column widths set with the CLI's `.width` command are limited to 30,000.

Source: <https://www.sqlite.org/changes.html>

### Double-width characters in CLI output
Version boundary: Changed in 3.51.0

The CLI's `box` and `column` modes account for double-width characters when aligning output.

Source: <https://sqlite.org/releaselog/3_51_0.html>

### Separator resets when changing CLI modes
Version boundary: Changed in 3.17.0

Switching to `line`, `list`, `column`, or `tcl` with `.mode` restores that mode’s default column and row separators.

Source: <https://www.sqlite.org/changes.html>

## Scripts, timing, and tests

### Legacy CLI statement terminators
Version boundary: Changed in 3.54.0

A line consisting only of `go` or `/` terminates SQL input only in CLI builds compiled with `-DSQLITE_SHELL_LEGACY_COMMAND_TERMINATOR`.

Source: <https://www.sqlite.org/releaselog/current.html>

### Trailing semicolons in CLI dot commands
Version boundary: Changed in 3.53.0

The CLI silently ignores bare, unquoted semicolons at the end of dot commands. For example, `.tables;` runs `.tables`.

Source: <https://www.sqlite.org/changes.html>

### Script files as CLI arguments
Version boundary: Changed in 3.53.0

The CLI interprets an argument naming a non-empty `*.sql` or `*.txt` file as a script containing SQL statements or dot commands. For example, `sqlite3 app.db setup.sql` runs the non-empty `setup.sql` script.

Source: <https://www.sqlite.org/changes.html>

### Microsecond precision in CLI timing
Version boundary: Changed in 3.51.0

The CLI's `.timer` output now reports timings to microsecond precision.

Source: <https://sqlite.org/releaselog/3_51_0.html>

### Timing the next SQL statement
Version boundary: Added in 3.53.0

Use `.timer once` in the CLI to time only the next SQL statement.

Source: <https://www.sqlite.org/changes.html>

### CLI statement timeout
Version boundary: Added in 3.53.0

Add `--timeout S` to `.progress` to interrupt SQL statements after `S` seconds.

Source: <https://www.sqlite.org/changes.html>

### CLI testing commands require opt-in
Version boundary: Changed in 3.42.0

Testing dot commands such as `.testctrl` require the `--unsafe-testing` CLI startup option.

Source: <https://www.sqlite.org/changes.html>

### CLI script test commands
Version boundary: Changed in 3.53.0

The `.testcase` and `.check` dot commands now work in CLI scripts. SQLite uses both commands in the standard test suite included with the source tree.

Source: <https://sqlite.org/releaselog/3_53_0.html>

### Conditional CLI scripts
Version boundary: Added in 3.55.0

CLI scripts can branch with `.if`, `.elseif`, `.else`, and `.endif`. The CLI SQL function `capable(X)` can query compile-time options and available features for feature- or OS-dependent tests.

```text
.if 1
SELECT 'then';
.else
SELECT 'else';
.endif
```

Source: <https://www.sqlite.org/changes.html>

### CLI output checks
Version boundary: Changed in 3.55.0

The `.check` command accepts `--any`, `--not`, and `--regexp`. It treats all whitespace as equal unless `--exact` is used. Start the CLI with `-v` to show each successful `.check`.

Source: <https://www.sqlite.org/changes.html>

### Running CLI test scripts
Version boundary: Added in 3.55.0

`sqlite3 --runtests a.sql b.sql` runs the named scripts and reports the number of tests and failures in each.

Source: <https://www.sqlite.org/changes.html>

### CLI test functions
Version boundary: Added in 3.55.0

The CLI provides `tryeval()` and `dualrep()` SQL functions for testing. Both are subject to change or removal in future releases.

Source: <https://www.sqlite.org/changes.html>

## Opening, inspecting, and exporting databases

### Existing database files in the CLI
Version boundary: Added in 3.51.0

Use `--ifexists` to require an existing database file when starting the CLI or opening a database from it. For example, run `sqlite3 --ifexists app.db` or enter `.open --ifexists app.db`.

Source: <https://www.sqlite.org/changes.html>

### Database text output in the CLI
Version boundary: Added in 3.48.0

Run `.dbtotxt` in the SQLite CLI to output a text representation of the database.

Source: <https://www.sqlite.org/changes.html>

### Partial indexes in CLI schema output
Version boundary: Changed in 3.50.0

The SQLite CLI formats complex partial indexes differently in the output of `.schema --indent`.

Source: <https://www.sqlite.org/releaselog/3_50_0.html>

### Index-name matching in `.indexes`
Version boundary: Changed in 3.53.0

The `.indexes` command applies `PATTERN` to index names, replacing the previous table-name matching. For example, `.indexes idx_orders_customer` looks for an index named `idx_orders_customer`.

Source: <https://www.sqlite.org/changes.html>

### Read-only CLI imposter tables
Version boundary: Changed in 3.51.0

The `.imposter` command provides read-only imposter tables that work with `VACUUM` without requiring `--unsafe-testing`.

Source: <https://www.sqlite.org/changes.html>

### CLI control characters and `.dump` output
Version boundary: Changed in 3.50.0

The CLI avoids writing most control characters directly. The `.dump` command encodes special characters with `unistr()` unless the `--escape` mode is set to `off`.

Source: <https://www.sqlite.org/changes.html>

### Safe mode in recovery scripts
Version boundary: Added in 3.55.0

The `.safe` dot command puts the CLI in safe mode. Scripts generated by `.recover` now start with `.safe`.

Source: <https://www.sqlite.org/changes.html>

### CLI `.www` command
Version boundary: Added in 3.47.0

The SQLite CLI includes the `.www` dot-command.

Source: <https://www.sqlite.org/releaselog/3_47_0.html>

## Comparing databases and working with archives

### Missing second database in `sqldiff`
Version boundary: Changed in 3.47.0

`sqldiff` avoids creating an empty database when the file named by its second argument is missing.

Source: <https://www.sqlite.org/changes.html>

### Opening ZIP archives directly in the CLI
Version boundary: Added in 3.22.0

Pass a ZIP archive as the filename argument, for example `sqlite3 archive.zip`. The CLI detects the archive and opens it through the Zipfile virtual table.

Source: <https://www.sqlite.org/changes.html>

### Updating files in a CLI archive
Version boundary: Changed in 3.28.0

The `.archive --update` option skips unchanged files already in the archive. Use the new `--insert` option for the previous `--update` behavior.

Source: <https://www.sqlite.org/changes.html>

## Measuring disk usage

### `WITHOUT ROWID` statistics in `sqlite3_analyzer`
Version boundary: Changed in 3.47.0

`sqlite3_analyzer` reports a separate breakdown of statistics for `WITHOUT ROWID` tables.

Source: <https://www.sqlite.org/changes.html>

### Display limits with `-csv`
Version boundary: Changed in 3.54.0

The CLI's `-csv` startup option automatically disables display limits for legacy compatibility.

Source: <https://www.sqlite.org/releaselog/current.html>

### Final release including `sqlite3_analyzer`
Version boundary: Changed in 3.54.0

SQLite 3.54.0 is the last release to include the standalone `sqlite3_analyzer` utility.

Source: <https://sqlite.org/news.html>

### Inspecting an attached schema with `dbstat`
Version boundary: Changed in 3.9.0

Pass the schema name as the table-valued function argument. For an attached schema named `aux`, use `SELECT * FROM dbstat('aux');`. Build with `SQLITE_ENABLE_DBSTAT_VTAB` to include `dbstat` in a standard build.

Source: <https://www.sqlite.org/changes.html>

## Replicating databases

### Experimental `sqlite3_rsync`
Version boundary: Added in 3.47.0

`sqlite3_rsync` is an experimental command-line utility for copying SQLite databases.

Source: <https://www.sqlite.org/changes.html>

### Windows line endings in `sqlite3_rsync.exe`
Version boundary: Changed in 3.47.1

This release corrects line-ending handling in the experimental `sqlite3_rsync.exe` utility on Windows.

Source: <https://sqlite.org/releaselog/3_47_1.html>

### `sqlite3_rsync` journal modes and macOS paths
Version boundary: Changed in 3.50.0

`sqlite3_rsync` can copy databases outside WAL mode. On macOS, you can omit the full path to the remote `sqlite3_rsync` executable if it is installed there in `$HOME/bin`, `/usr/local/bin`, or `/opt/homebrew/bin`.

Source: <https://www.sqlite.org/changes.html>

### Last-page transfer in `sqlite3_rsync`
Version boundary: Changed in 3.50.1

`sqlite3_rsync` fixes an off-by-one error that could leave the last page out of the replica.

Source: <https://www.sqlite.org/changes.html>

### Port selection for `sqlite3_rsync`
Version boundary: Added in 3.53.0

Use `-p` or `--port` to select the port for a remote `sqlite3_rsync` transfer.

Source: <https://www.sqlite.org/changes.html>

### Remote database paths in `sqlite3_rsync`
Version boundary: Changed in 3.55.0

`sqlite3_rsync` escapes remote command lines more thoroughly. The remote shell no longer interprets `~` or `=` in the remote database pathname.

Source: <https://www.sqlite.org/changes.html>

## Working with Tcl

### Tcl 9 support
Version boundary: Added in 3.47.0

The SQLite Tcl interface supports Tcl 9, and SQLite encourages users to upgrade to it. Earlier Tcl releases from 8.5 onward probably still work, with no guarantee.

Source: <https://www.sqlite.org/changes.html>

### Tcl query rows as dictionaries
Version boundary: Added in 3.51.0

Pass `-asdict` to Tcl's database `eval` command to bind each row as a dict instead of an array. For example, `db eval -asdict {SELECT 1 AS n} row {puts [dict get $row n]}` prints `1`.

Source: <https://www.sqlite.org/changes.html>

### SQL NULL from Tcl functions
Version boundary: Changed in 3.51.0

A user-defined SQL function implemented in Tcl may return SQL NULL by calling `break`. For example, `db function null_value {break}` registers a function that returns NULL when SQL calls `null_value()`.

Source: <https://www.sqlite.org/changes.html>

### Query Result Formatter in Tcl
Version boundary: Added in 3.53.0

The Query Result Formatter (QRF) formats SQL query results for fixed-width displays. The Tcl database interface exposes it through its `format` method.

Source: <https://www.sqlite.org/changes.html>
