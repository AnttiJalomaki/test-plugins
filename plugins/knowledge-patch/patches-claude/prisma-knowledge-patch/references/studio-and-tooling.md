# Studio and developer tooling

## Open, connect, and embed Studio

### Hosted Studio in the Console (6.3.0)

Open Prisma Studio from the Prisma Console to browse and edit PostgreSQL or MySQL databases.

### Studio accepts a driver adapter from Prisma Config (6.5.0)

Set `studio.adapter` in `prisma.config.ts` to an async factory that returns the adapter Studio should use.

```ts
import { createClient } from '@libsql/client'
import { PrismaLibSQL } from '@prisma/adapter-libsql'
import { defineConfig } from 'prisma/config'

export default defineConfig({
  earlyAccess: true,
  schema: { kind: 'single', filePath: './prisma/schema.prisma' },
  studio: {
    adapter: async () => new PrismaLibSQL(createClient({ url: 'file:./dev.db' })),
  },
})
```

### Embed Prisma Studio in React apps (6.11.0)

Use the `@prisma/studio-core` package to embed Studio in a React app backed by Prisma Postgres. The demo shows the integration with Vite and Hono. [Studio demo](https://github.com/prisma/studio-core-demo)

### Studio connections from the CLI (7.0.0)

The redesigned `prisma studio` supports PostgreSQL, MySQL, and SQLite at launch. Supply a connection URL directly to open a remote database.

```sh
npx prisma studio --url "$DATABASE_URL"
```

### Studio binds to loopback (7.10.0)

The Studio HTTP server binds to `127.0.0.1` and accepts browser requests only from the active Studio origin on `localhost` or `127.0.0.1`. This applies on Node.js, Bun, and Deno.

## Studio data grid and navigation

### Studio cell selection and table search (7.5.0)

Select multiple cells in the data grid, search for a table by name, or search an entire table for cell values.

### Copy rows from Studio (7.6.0)

Copy one or more rows from the Studio grid as CSV or Markdown.

### Edit multiple cells in Studio (7.6.0)

Edit multiple cells in the Studio grid before saving. Studio prompts you to save or discard the pending changes.

### Follow relations in Studio (7.6.0)

Use links in the Studio grid to open related records in other tables.

### Studio command palette (7.5.0)

Press `Cmd+K` to open the command palette and run Studio actions from the keyboard.

### Studio dark mode (7.6.0)

Dark mode is available again in Studio.

## Studio SQL, filters, and query insights

### Studio SQL filters (7.5.0)

Studio filters accept raw SQL predicates. In Studio opened from Prisma Console, you can also generate filters with AI.

### Studio SQL editor (7.5.0)

Open **SQL** in the Studio sidebar to run raw SQL queries against the connected database.

### Generate SQL in Studio (7.6.0)

Describe a query in natural language to generate its SQL in Studio.

### Schema selection in Studio SQL (7.9.0)

Studio resolves unqualified SQL identifiers against the selected schema for execution, linting, and navigation.

### Query Insights snapshots in Studio (7.9.0)

Studio has an optional **Queries** view backed by Query Insights snapshots.

## Studio migrations and streams

### Studio migration history for Prisma Next (7.9.0)

Studio shows a **Migrations** sidebar entry when the connected database contains a Prisma Next migration ledger. Select an applied migration to see the model and field changes, executed SQL, and schema diff.

### Prisma Streams in Studio (7.9.0)

Studio can browse streams and routing keys, show live aggregations and diagnostics, and open write-ahead log history from a table.

## VS Code database workflows

### Database workflows in VS Code agent mode (6.8.0)

With the updated Prisma VS Code extension, agent mode can check migration status, create and apply migrations, authenticate with Prisma Console, and provision Prisma Postgres instances.

### Manage Prisma Postgres in VS Code (6.9.0)

Open the Prisma icon in the VS Code Activity Bar to sign in to Prisma Console and create or delete hosted Prisma Postgres instances. The extension also lists local instances, visualizes the database schema, and opens an embedded Prisma Studio to view or edit data.

### Manage multiple local databases in VS Code (6.10.0)

The Prisma sidebar in VS Code now lets you manage multiple local Prisma Postgres instances.

### Deploy a local database with Push to Cloud (6.10.0)

In the VS Code database-management UI, select **Push to Cloud** to deploy a local Prisma Postgres instance so deployed applications can connect to it.

### Local database management in VS Code without signing in (6.15.0)

You can manage local Prisma Postgres instances from the VS Code extension's database UI without signing in to Prisma Console. [Database management UI](https://www.prisma.io/docs/postgres/integrations/vscode-extension#database-management-ui)

## MCP database tools

### Prisma Postgres MCP server (Preview) (6.6.0)

Configure your MCP client to launch `npx -y prisma mcp`. The server lets an AI client provision Prisma Postgres databases and work through schema design and migrations.

### Remote Prisma Postgres MCP server (6.10.0)

Configure your MCP client to launch the remote server through `mcp-remote`. It can manage databases and connection strings, create and restore backups, run SQL queries, and introspect schemas.

```sh
npx -y mcp-remote https://mcp.prisma.io/mcp
```

## Project setup, generation, and agent skills

### `prisma bootstrap` (7.7.0)

Run `prisma bootstrap` to set up a Prisma Postgres project in one interactive flow. It prompts before making changes and skips completed steps when rerun.

1. In an empty directory, it offers starter templates from `prisma-examples`. In an existing project without a schema, it runs `prisma init`.
2. If the project still needs a database link, it authenticates through the browser and links the database.
3. It detects the package manager and offers to install missing dependencies among `@prisma/client`, `prisma`, and `dotenv`.
4. It runs `prisma migrate dev` if the schema contains models, runs `prisma generate`, and then runs `prisma db seed` if a seed script is configured.

```sh
npx prisma@latest bootstrap
npx prisma@latest bootstrap --template nextjs
# Non-interactive CI
npx prisma@latest bootstrap --api-key "$PRISMA_API_KEY" --database "db_abc123"
```

### Prompt-based schema and database setup (6.6.0)

`prisma init --prompt` generates a Prisma schema from a description and deploys it to a new Prisma Postgres instance. `--vibe` is an alias.

```sh
npx prisma init --prompt "Simple habit tracker application"
```

### Bun-aware project initialization (7.2.0)

`prisma init` generates a Bun-specific setup when the CLI runs under Bun.

```sh
bunx --bun prisma init
```

### Client generation on Bun without Node.js (6.6.0)

Bun-only environments can run `prisma generate` without installing Node.js.

### Agent skills installed by `prisma init` (7.9.0)

`prisma init` attempts to install the Prisma skills catalog in newly scaffolded projects and continues if the install fails. Run `prisma init --no-skills` to opt out.

### Agent skills prompt during generation (7.10.0)

`prisma generate` can offer to install agent skills once per machine. Use `--no-hints` to suppress it. The prompt also skips CI, containers, Git hooks, npm lifecycle scripts, watch mode, and projects with the skills already installed. It times out after 30 seconds, and installation failure does not fail generation.

## CLI completions and diagnostics

### Shell completions for the Prisma CLI (7.9.0)

Prisma completes commands, flags, and option values in Bash, Zsh, Fish, and PowerShell. Use `tab <package-manager> <shell>` for a project-local CLI or `prisma complete <shell>` for a global installation, and invoke Prisma through `npm exec` or `bun x` when using npm or Bun completions.

```sh
npm install -g @bomb.sh/tab
source <(tab pnpm zsh)

# For a globally installed Prisma CLI
source <(prisma complete zsh)
```

### JSON-only version output (7.2.0)

`prisma version --json` writes only JSON to stdout, so scripts can pass stdout directly to a JSON parser.

### CLI version diagnostics (7.10.0)

A global CLI warns during `prisma generate` if its version differs from the project's `prisma` or `@prisma/client`. Both `prisma version` and `prisma version --json` report the resolved CLI package path.

### Very large schemas in the CLI (7.6.0)

The CLI can now read very large schemas that would otherwise hit V8 string limits, using streaming parsing with automatic fallback.

## Binary distribution, caches, and credentials

### Load Prisma binaries from the local network (6.5.0)

Prisma can load its binaries from a location on the local network, allowing teams to host binaries internally. [Binary loading change](https://github.com/prisma/prisma/pull/23001)

### Windows engine binary cache (7.9.0)

On Windows, the CLI now caches engine binaries under `%APPDATA%\Prisma` at the user level.

### Prisma Platform credential file permissions (7.9.0)

The CLI uses `0600` for `~/.config/prisma-platform/auth.json` and `0700` for its containing directory, restricting OAuth token access to the owner.

## Agent confirmation for destructive commands

### AI-invoked resets require confirmation (6.15.0)

When Prisma detects an AI coding assistant invoking a destructive command such as `prisma migrate reset --force`, the CLI requires explicit confirmation before resetting the database, even with `--force`.

### Destructive-command confirmation in `codex` (6.17.0)

Prisma's existing confirmation requirement for destructive commands now applies to invocations from `codex`.

### Agent safeguards for `db push` and MCP (7.9.0)

`prisma db push --accept-data-loss` now requires explicit user consent when an agent is detected, including through the `AI_AGENT` or `AGENT` environment variables. The `migrate-reset` tool was removed from `prisma mcp`, so run resets through the CLI.

### Agent consent for interactive schema pushes (7.10.0)

The agent safety checkpoint also requires consent when an interactive `prisma db push` presents a data-loss confirmation.
