# Migrations and Drizzle Kit

## CLI, SDK, and automation

### Kit JSON output and SDK
Version boundary: Added in v1.0.0-rc.4

Pass `--output json` to `generate`, `push`, `pull`, `up`, `export`, or `check` for a typed envelope with status, errors, and payloads. The `drizzle-kit/cli` SDK exposes `generate()`, `push()`, `pull()`, `up()`, `exportSql()`, and `check()` with typed options and results matching the CLI contract.

```sh
npx drizzle-kit generate --output json
```

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Non-interactive migration hints
Version boundary: Changed in v1.0.0-rc.4

JSON output and text output with non-TTY stdin run without prompts. Resolve pending renames and destructive changes (`confirm_data_loss`) by supplying a structured hints array through `--hints` or `--hints-file` when Kit reports `missing_hints` in JSON or missing decisions in text.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Kit commands for coding assistants
Version boundary: Added in v1.0.0-rc.4

`drizzle-kit mcp` serves the six migration commands as MCP tools over stdio. `drizzle-kit skills` installs the bundled skills into the project.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Non-TTY CLI errors
Version boundary: Changed in drizzle-kit@0.31.10

Drizzle Kit can now raise CLI errors in non-TTY environments.

Source: <https://github.com/drizzle-team/drizzle-orm/releases/tag/drizzle-kit%400.31.10>

## Migration checks and branches

### Skipped migration warnings
Version boundary: Changed in drizzle-kit@0.31.11

`drizzle-kit check` now warns about migration skips that previously went unreported.

Source: <https://github.com/drizzle-team/drizzle-orm/releases/tag/drizzle-kit%400.31.11>

### SQLite migration branches
Version boundary: Changed in v1.0.0-rc.2

When generating a migration, Kit checks whether open SQLite branches change the same object incompatibly and records all open leaf snapshots as parents when it merges the branches. For an expected conflict, use `--ignore-conflicts` with `generate` or `check` to bypass that command’s check.

```sh
npx drizzle-kit generate --ignore-conflicts
```

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### PostgreSQL and MySQL migration branches
Version boundary: Changed in v1.0.0-beta.22

Kit accepts unrelated PostgreSQL and MySQL index changes on different branches. With `--ignore-conflicts`, it preserves all open leaves as parents of the next migration.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### PostgreSQL enum migration branches
Version boundary: Changed in v1.0.0-beta.21

Kit treats adding a PostgreSQL enum value as non-commutative and merges enum values added in different migration leaves.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

## Schema loading and runtime support

### ESM and CommonJS module loading
Version boundary: Changed in drizzle-kit@0.31.10

Drizzle Kit replaced `esbuild-register` with `tsx`, so it can load both ESM and CommonJS modules.

Source: <https://github.com/drizzle-team/drizzle-orm/releases/tag/drizzle-kit%400.31.10>

### Native Bun and Deno launches
Version boundary: Added in drizzle-kit@0.31.10

Drizzle Kit can launch natively under Bun and Deno. In either runtime it skips the `tsx` loader and uses the runtime’s native imports.

Source: <https://github.com/drizzle-team/drizzle-orm/releases/tag/drizzle-kit%400.31.10>

### Schema file extensions and path aliases
Version boundary: Changed in v1.0.0-beta.18 (aliases) and v1.0.0-beta.19 (extensions)

Kit resolves TypeScript path aliases in schema imports, including wildcard aliases. It processes only schema files with extensions `.js`, `.mjs`, `.cjs`, `.jsx`, `.ts`, `.mts`, `.cts`, and `.tsx`.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Automatic node:sqlite support
Version boundary: Added in v1.0.0-beta.18

Kit automatically detects and uses `node:sqlite` for migrations and Studio when it is available at runtime.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

## SQLite and Turso migrators

- [Turso driver and migrator support](queries-and-runtime.md#turso-driver-and-migrator-support)

### SQLite dialect and migrator exports
Version boundary: Changed in v1.0.0-rc.4

`SQLiteSyncDialect` and `SQLiteAsyncDialect` were removed. The generic SQLite migrators are now `migrateSync` and `migrateAsync` in `drizzle-orm/sqlite-core/async/session`.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>
