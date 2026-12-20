# Migrations and Drizzle Kit

## Runtime and project loading

### ESM and CommonJS module loading
On Node.js, Drizzle Kit 0.31.10 replaces `esbuild-register` with the `tsx` loader and can load both ESM and CommonJS project modules.

### Native Bun and Deno execution
Drizzle Kit 0.31.10 can run natively under Bun and Deno, using each runtime's import system for project modules.

### Non-TTY errors
Drizzle Kit 0.31.10 reports errors when terminal interaction is required in a non-TTY environment, such as a CI job without a terminal.

### Schema file extensions and path aliases
Starting in `1.0.0-beta.19`, Kit processes only `.js`, `.mjs`, `.cjs`, `.jsx`, `.ts`, `.mts`, `.cts`, and `.tsx` when discovering schema files. In `1.0.0-beta.18`, schema loading gains support for wildcard and non-wildcard `tsconfig` path aliases.

### Automatic node:sqlite support
In `1.0.0-beta.18`, Kit and Studio detect `node:sqlite` when available at runtime, enabling it for migrations and data browsing.

## CLI automation and integrations

### Kit JSON output and SDK
In `1.0.0-rc.4`, `generate`, `push`, `pull`, `up`, `export`, and `check` accept `--output text` or `--output json`. For example, `npx drizzle-kit generate --output json` emits a typed envelope with status, errors, and payloads, and `drizzle-kit/cli` exposes matching typed `generate()`, `push()`, `pull()`, `up()`, `exportSql()`, and `check()` functions.

### Non-interactive migration hints
In `1.0.0-rc.4`, JSON output and text output with non-TTY stdin both suppress interactive prompts. Supply a structured hints array through `--hints` or `--hints-file` to resolve rename and `confirm_data_loss` decisions, which otherwise appear as `missing_hints` in JSON or as a missing-decisions report in text.

### Kit MCP server
`npx drizzle-kit mcp` starts a stdio server in `1.0.0-rc.4` with tools for `generate`, `push`, `check`, `export`, `up`, and `pull`.

### Kit skills installer
`npx drizzle-kit skills` installs the bundled skills into the project starting in `1.0.0-rc.4`, including guidance for hints, output modes, and migration responses and errors.

## Migration branches and introspection

### SQLite migration branches
In `1.0.0-rc.2`, `drizzle-kit generate` checks open SQLite migration branches for conflicts and records all open leaf IDs in the next snapshot's `prevIds`. Use `npx drizzle-kit generate --ignore-conflicts` or `npx drizzle-kit check --ignore-conflicts` to bypass the check for that invocation.

### PostgreSQL and MySQL migration branches
In `1.0.0-beta.22`, PostgreSQL and MySQL migration checks accept unrelated index changes on different tables, and `--ignore-conflicts` preserves all open leaf parents for the next migration.

### PostgreSQL enum migration branches
Starting in `1.0.0-beta.21`, adding a PostgreSQL enum value is treated as non-commutative, and Kit merges enum values added on separate migration leaves.

### PostgreSQL introspection permissions
In `1.0.0-rc.4`, PostgreSQL `drizzle-kit pull` can run under non-admin roles.

## ORM migrator exports

### SQLite dialect and migrator exports
In `1.0.0-rc.4`, `SQLiteSyncDialect` and `SQLiteAsyncDialect` are removed. Import the generic migrators `migrateSync` and `migrateAsync` from `drizzle-orm/sqlite-core/async/session`.
