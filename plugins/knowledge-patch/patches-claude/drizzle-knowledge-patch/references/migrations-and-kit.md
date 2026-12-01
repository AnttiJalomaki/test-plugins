# Migrations and Drizzle Kit

## Runtime and project module loading

### Node.js ESM and CommonJS modules

On Node.js, Drizzle Kit 0.31.10 replaces `esbuild-register` with the `tsx`
loader and can load both ESM and CommonJS project modules.

### Native Bun and Deno execution

Drizzle Kit 0.31.10 can run natively under Bun and Deno, using each runtime's
import system for project modules.

### Non-TTY errors

Drizzle Kit 0.31.10 reports errors when terminal interaction is required in a
non-TTY environment, such as a CI job without a terminal.

## CLI output and programmatic automation

### Text and JSON output

In `1.0.0-rc.4`, `generate`, `push`, `pull`, `up`, `export`, and `check` accept
`--output text` or `--output json`. For example:

```bash
npx drizzle-kit generate --output json
```

The command emits a typed envelope with status, errors, and payloads.

### Typed CLI SDK

In `1.0.0-rc.4`, `drizzle-kit/cli` exposes matching typed functions:

| Command | SDK function |
| --- | --- |
| `generate` | `generate()` |
| `push` | `push()` |
| `pull` | `pull()` |
| `up` | `up()` |
| `export` | `exportSql()` |
| `check` | `check()` |

### Non-interactive migration hints

In `1.0.0-rc.4`, JSON output and text output with non-TTY stdin both suppress
interactive prompts. Supply a structured hints array through `--hints` or
`--hints-file` to resolve rename and `confirm_data_loss` decisions.
Otherwise, those decisions appear as `missing_hints` in JSON or as a
missing-decisions report in text.

### MCP server

In `1.0.0-rc.4`, the following starts a stdio server with tools for `generate`,
`push`, `check`, `export`, `up`, and `pull`:

```bash
npx drizzle-kit mcp
```

### Bundled skills installer

Starting in `1.0.0-rc.4`, the following installs the bundled skills into the
project, including guidance for hints, output modes, and migration responses
and errors:

```bash
npx drizzle-kit skills
```

## Migration branches and conflict checks

### SQLite branches

In `1.0.0-rc.2`, `drizzle-kit generate` checks open SQLite migration branches
for conflicts and records all open leaf IDs in the next snapshot's `prevIds`.
Use either of these commands to bypass the check for that invocation:

```bash
npx drizzle-kit generate --ignore-conflicts
npx drizzle-kit check --ignore-conflicts
```

### PostgreSQL and MySQL branches

In `1.0.0-beta.22`, PostgreSQL and MySQL migration checks accept unrelated
index changes on different tables, and `--ignore-conflicts` preserves all
open leaf parents for the next migration.

### PostgreSQL enum branches

Starting in `1.0.0-beta.21`, adding a PostgreSQL enum value is treated as
non-commutative, and Kit merges enum values added on separate migration leaves.

## Introspection and schema discovery

### PostgreSQL introspection permissions

In `1.0.0-rc.4`, PostgreSQL `drizzle-kit pull` can run under non-admin roles.

### Schema file extensions

Starting in `1.0.0-beta.19`, Kit processes only these extensions when
discovering schema files:

- `.js`
- `.mjs`
- `.cjs`
- `.jsx`
- `.ts`
- `.mts`
- `.cts`
- `.tsx`

### Path aliases

In `1.0.0-beta.18`, schema loading gains support for wildcard and non-wildcard
`tsconfig` path aliases.

### Automatic node:sqlite support

In `1.0.0-beta.18`, Kit and Studio detect `node:sqlite` when available at runtime,
enabling it for migrations and data browsing.
