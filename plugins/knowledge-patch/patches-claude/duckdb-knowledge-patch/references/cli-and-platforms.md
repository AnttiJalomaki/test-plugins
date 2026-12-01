# CLI and platforms

## Installation and client platforms

### CLI installation with pip (1.5.0)

Run `pip install duckdb-cli` and start it with `duckdb` in the same environment. The CLI package supports 1.4 and 1.5.

### Windows CLI installer (1.5.0)

The beta Windows installer can be run from PowerShell.

```powershell
powershell -NoExit iex (iwr "https://install.duckdb.org/install.ps1").Content
```

### Windows CLI packaging (2026-11-duckdb-release-notes)

The Windows CLI now ships as ZIP archives for WinGet.

### Linux binaries and extensions (1.2-1.4)

1.2 distributes `linux_amd64_musl` extensions for use with a source-built musl binary. Starting in 1.3, the official glibc binaries require glibc 2.28 and `linux_amd64_gcc4` extensions are no longer distributed.

### Prebuilt musl CLI (1.5.0)

Use the prebuilt musl CLI on musl-based Linux distributions such as Alpine. On Alpine, install its C++ runtime dependency with `apk add libstdc++`.

### Intel macOS support (2026-10-duckdb-release-notes)

DuckDB and core extensions support `osx_amd64` in 2.0, with community builds available on a best-effort basis. DuckDB 2.1 will drop support for this platform.

### DuckDB-Wasm platforms and extensions (2026-11-duckdb-release-notes)

The `wasm_mvp` target was discontinued. Use `wasm_eh` for slim deployments or `wasm_threads` for threads and SIMD. The `aws` and `glue` extensions are now available in DuckDB-Wasm.

### Python `TIMESTAMPTZ` dependency (2026-11-duckdb-release-notes)

The Python client can now fetch `TIMESTAMPTZ` values without installing `pytz`.

## Interactive results and presentation

### CLI highlight colors (1.5.0)

Use `.highlight_colors` to set the color and optional style for a token category. For example, `.highlight_colors column_name darkgreen bold_underline` changes the rendering of column names.

### CLI prompt context (1.5.0)

The default interactive prompt shows the active database and, when using a non-default schema, the active schema. It updates as you switch context with `USE`.

### Catalog browsing with `.tables` (1.5.0)

The interactive `.tables` command now groups tables by attached catalog and schema and shows each table's column names and types.

### Reusing the last CLI result (1.5.0)

In the interactive CLI, query `_` to work with the previous query's result without rerunning that query.

```sql
SELECT 42 AS n;
SELECT n + 1 FROM _;
```

### CLI pager (1.5.0)

The interactive pager opens automatically for results with more than 50 rows. Navigate with Page Up and Page Down (Fn + Up and Fn + Down on macOS) and press Q to exit.

## Opening files and selecting CLI modes

### Opening data files directly in the CLI (1.2-1.4)

Pass a Parquet, CSV, or JSON file as the CLI's database argument to query it through a temporary in-memory database. The CLI exposes views named `file` and after the file's basename, so `duckdb region.parquet -c 'FROM region;'` queries the same data as `FROM file` in that session.

### CLI safe mode (1.2-1.4)

Start the CLI with `duckdb -safe data.db` or enter `.safe_mode` in a running session. Safe mode blocks host filesystem access apart from the database file the CLI opened at startup.

### Quack CLI flags (2026-10-duckdb-release-notes)

Run `duckdb -serve` in one terminal to start a local Quack server and `duckdb -connect` in another to query its database.

### CLI agent mode (2026-10-duckdb-release-notes)

The CLI switches to agent mode when it detects an agent. Use `duckdb -agent` to force it or `duckdb -no-agent` to disable it. Agent mode prints compact Markdown tables, marks truncated results, emits JSON errors, estimates the cost of long queries before execution, and can stop runaway queries early.

## Parser selection and suggestions

(1.5.0) Opt in to the experimental PEG parser with `CALL enable_peg_parser();`. The CLI already uses the PEG parser for suggestions, which you can cycle through with Tab.

(2026-10-duckdb-release-notes) DuckDB 2.0 uses the PEG parser by default and lets extensions add SQL syntax. Use `SET enable_legacy_parser = true;` to switch back through the `legacy_parser` extension.

## Extension APIs and build toolchains

### Stable C API for extensions (1.2-1.4)

Extensions targeting the stable C API in `duckdb_extension.h` can register scalar, aggregate, and table functions and remain compatible with later DuckDB releases.

### Experimental C API v2 (2026-10-duckdb-release-notes)

Extensions can use the experimental C API v2 to access file systems.

### C++ build requirements (2026-10-duckdb-release-notes)

Building DuckDB 2.0 requires a C++17 compiler. Official Linux and macOS builds use Clang for DuckDB and core extensions. The Windows CLI also uses Clang, while most Windows core extensions use MSVC.

### Amalgamation builds (2026-10-duckdb-release-notes)

The single-header, single-source amalgamation build is deprecated in 2.0.

## GPU execution

### Sirius GPU execution (2026-11-duckdb-release-notes)

The `sirius` core extension runs queries on Linux x86-64 or arm64 with a GPU and a CUDA 12 or 13 driver. The first load downloads the matching backend, about 1 GB, and queries that Sirius cannot run fall back to CPU execution. [Sirius extension](https://duckdb.org/docs/2.0/core_extensions/sirius.html)

```sql
INSTALL AND LOAD httpfs;
SET http_timeout = 900;
INSTALL AND LOAD sirius;
FROM sirius_status();
```
