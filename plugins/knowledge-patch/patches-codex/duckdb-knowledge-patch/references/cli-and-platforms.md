# CLI and platforms

## Installing and packaging the CLI

### CLI installation with pip

_1.5.0_

Run `pip install duckdb-cli` and start it with `duckdb` in the same environment. The CLI package supports 1.4 and 1.5.

### Windows CLI installer

_1.5.0_

The beta Windows installer can be run from PowerShell.

```powershell
powershell -NoExit iex (iwr "https://install.duckdb.org/install.ps1").Content
```

### Windows CLI packaging

_2026-11-duckdb-release-notes_

The Windows CLI now ships as ZIP archives for WinGet.

### Prebuilt musl CLI

_1.5.0_

Use the prebuilt musl CLI on musl-based Linux distributions such as Alpine. On Alpine, install its C++ runtime dependency with `apk add libstdc++`.

## Interactive queries and display

### Opening data files directly in the CLI

_1.2-1.4_

Pass a Parquet, CSV, or JSON file as the CLI's database argument to query it through a temporary in-memory database. The CLI exposes views named `file` and after the file's basename, so `duckdb region.parquet -c 'FROM region;'` queries the same data as `FROM file` in that session.

### Reusing the last CLI result

_1.5.0_

In the interactive CLI, query `_` to work with the previous query's result without rerunning that query.

```sql
SELECT 42 AS n;
SELECT n + 1 FROM _;
```

### CLI prompt context

_1.5.0_

The default interactive prompt shows the active database and, when using a non-default schema, the active schema. It updates as you switch context with `USE`.

### Catalog browsing with `.tables`

_1.5.0_

The interactive `.tables` command now groups tables by attached catalog and schema and shows each table's column names and types.

### CLI highlight colors

_1.5.0_

Use `.highlight_colors` to set the color and optional style for a token category. For example, `.highlight_colors column_name darkgreen bold_underline` changes the rendering of column names.

### CLI pager

_1.5.0_

The interactive pager opens automatically for results with more than 50 rows. Navigate with Page Up and Page Down (Fn + Up and Fn + Down on macOS) and press Q to exit.

### CLI agent mode

_2026-10-duckdb-release-notes_

The CLI switches to agent mode when it detects an agent. Use `duckdb -agent` to force it or `duckdb -no-agent` to disable it. Agent mode prints compact Markdown tables, marks truncated results, emits JSON errors, estimates the cost of long queries before execution, and can stop runaway queries early.

## Host access and remote sessions

### CLI safe mode

_1.2-1.4_

Start the CLI with `duckdb -safe data.db` or enter `.safe_mode` in a running session. Safe mode blocks host filesystem access apart from the database file the CLI opened at startup.

### Quack CLI flags

_2026-10-duckdb-release-notes_

Run `duckdb -serve` in one terminal to start a local Quack server and `duckdb -connect` in another to query its database.

## Native builds and extension APIs

### Linux binaries and extensions

_1.2-1.4_

1.2 distributes `linux_amd64_musl` extensions for use with a source-built musl binary. Starting in 1.3, the official glibc binaries require glibc 2.28 and `linux_amd64_gcc4` extensions are no longer distributed.

### C++ build requirements

_2026-10-duckdb-release-notes_

Building DuckDB 2.0 requires a C++17 compiler. Official Linux and macOS builds use Clang for DuckDB and core extensions. The Windows CLI also uses Clang, while most Windows core extensions use MSVC.

### Stable C API for extensions

_1.2-1.4_

Extensions targeting the stable C API in `duckdb_extension.h` can register scalar, aggregate, and table functions and remain compatible with later DuckDB releases.

### Experimental C API v2

_2026-10-duckdb-release-notes_

Extensions can use the experimental C API v2 to access file systems.

### Amalgamation builds

_2026-10-duckdb-release-notes_

The single-header, single-source amalgamation build is deprecated in 2.0.

### Intel macOS support

_2026-10-duckdb-release-notes_

DuckDB and core extensions support `osx_amd64` in 2.0, with community builds available on a best-effort basis. DuckDB 2.1 will drop support for this platform.

## Client and platform availability

### Python `TIMESTAMPTZ` dependency

_2026-11-duckdb-release-notes_

The Python client can now fetch `TIMESTAMPTZ` values without installing `pytz`.

### DuckDB-Wasm platforms and extensions

_2026-11-duckdb-release-notes_

The `wasm_mvp` target was discontinued. Use `wasm_eh` for slim deployments or `wasm_threads` for threads and SIMD. The `aws` and `glue` extensions are now available in DuckDB-Wasm.

### Vortex on Windows

_2026-11-duckdb-release-notes_

The `vortex` extension is now available on Windows.
