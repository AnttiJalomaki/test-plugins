# Clients, Developer Tools, and MCP

## Contents

- [Client configuration, query behavior, and types](#client-configuration-query-behavior-and-types)
- [Framework and application setup](#framework-and-application-setup)
- [SQL editor tooling and reusable skills](#sql-editor-tooling-and-reusable-skills)
- [MCP connection scope and authentication](#mcp-connection-scope-and-authentication)
- [MCP operations and tool schemas](#mcp-operations-and-tool-schemas)

## Client configuration, query behavior, and types

### Database schema option placement (supabase-js)

Release-note attribution: `2026-09-supabase-supabase-js-release-notes`.

Starting in v2.116.0, the client warns when `schema` is passed outside `db`. Set it on `db.schema` when creating the client.

```ts
const supabase = createClient(url, key, { db: { schema: 'app' } })
```

### Generated Python database types

CLI v2.66.0 or later generates schema-prefixed Pydantic models for query results and separate `TypedDict` types for writes, such as `PublicMovies`, `PublicMoviesInsert`, and `PublicMoviesUpdate` for `public.movies`. For a local database, replace `--project-id "$PROJECT_REF"` with `--local`.

```bash
npx supabase gen types --lang=python --project-id "$PROJECT_REF" --schema public > database_types.py
```

### Typed JSON selectors

Starting in `supabase-js` v2.48.0, define the column's JSON shape in the generated database type to infer nested values from `->` and strings from `->>`. Set `strictNullChecks` to `true` for `MergeDeep`. Override `Insert` and `Update` as well if writes need the same shape checking.

```ts
import { createClient } from '@supabase/supabase-js'
import type { MergeDeep } from 'type-fest'
import type { Database as Generated } from './database-generated.types'

type Database = MergeDeep<Generated, {
  public: {
    Tables: {
      movies: { Row: { data: { stats: { rating: number }; label: string } | null } }
    }
  }
}>

const client = createClient<Database>(
  process.env.SUPABASE_URL!,
  process.env.SUPABASE_PUBLISHABLE_KEY!,
)
const result = await client.from('movies').select('data->stats->rating, data->>label')
```

### PostgREST types for large relationship unions (supabase-js)

v2.117.2 avoids TypeScript instantiation-depth errors when PostgREST query types process large unions of relationships.

### PostgREST inference with generated types (supabase-js)

Release-note attribution: `2026-10-supabase-supabase-js-release-notes`.

Starting in v2.118.0, with `postgrest-typegen` output, the inferred result of `.select('*')` excludes computed fields. Name a computed field explicitly to include it, as in `.select('*,display_name')`.

A call such as `.rpc('get_status')` now resolves to the no-argument overload when the generated types also list overloads that take arguments.

### PostgREST timeout retries (supabase-js)

Starting in v2.117.3, the PostgREST client treats a `TimeoutError` from fetch as an abort and skips automatic retries. This applies to requests canceled by `AbortSignal.timeout()`.

### Per-query PostgREST fetch (supabase-js)

Release-note attribution: `2026-11-supabase-supabase-js-release-notes`.

Starting in v2.119.0, pass a `fetch` option to the PostgREST client's `.from()` to use a custom fetch implementation for that query.

```ts
const { data, error } = await postgrest
  .from('items', { fetch: customFetch })
  .select('id')
```

### Client information header (supabase-js)

Starting in v2.119.1, the SDK reports runtime, platform, and framework in `X-Client-Info`. Starting in v2.120.0, set `global.clientInfo` when creating the client to append parameters to that header.

## Framework and application setup

### Hono sample bootstrap

The CLI scaffolds a Hono sample with `@supabase/supabase-js` and `@supabase/ssr`. Enable anonymous sign-ins in the project's Auth settings for the sample's auth flow.

```bash
npx supabase@latest bootstrap hono
```

### Next.js session refresh in Proxy

For Next.js apps using the `proxy.ts` convention, refresh the session there because Server Components cannot write cookies. Put the refreshed cookies on both the request that reaches Server Components and the response sent to the browser, so the components and the next browser request use the refreshed session.

### Expo SQLite-backed auth sessions

Install `expo-sqlite` and `react-native-url-polyfill` in the Expo app. Load the SQLite `localStorage` polyfill before creating the client so it can persist sessions across app launches.

```ts
import 'react-native-url-polyfill/auto'
import 'expo-sqlite/localStorage/install'
import { createClient } from '@supabase/supabase-js'

export const supabase = createClient(
  process.env.EXPO_PUBLIC_SUPABASE_URL!,
  process.env.EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY!,
  { auth: { storage: localStorage, persistSession: true, autoRefreshToken: true, detectSessionInUrl: false } },
)
```

### Publishable key in Nuxt's Supabase module

Register `@nuxtjs/supabase` in `nuxt.config.ts` and set `SUPABASE_URL` and `SUPABASE_KEY` in `.env`, using the publishable key as the value of `SUPABASE_KEY`. The module initializes the client used by `useSupabaseClient()`.

### Flutter Web auth redirects

Call `usePathUrlStrategy()` before `runApp()` to use path URLs for Supabase Auth redirects in Flutter Web.

### Android Kotlin PKCE callbacks

Set `flowType = FlowType.PKCE`, `scheme`, and `host` in the `install(Auth)` block. Match the scheme and host in the receiving activity's intent filter and call `supabaseClient.handleDeeplinks(intent = intent)` to process the callback.

### shadcn/ui components

Release-note attribution: `launch-week-14`.

The UI library provides shadcn/ui components with integrations for Auth, Storage, and Realtime.

## SQL editor tooling and reusable skills

### Postgres Language Server

Install the language server as a VS Code extension or npm package for SQL autocompletion, syntax diagnostics, type checking, and linting.

### Agent skill installation

Install the skills from `supabase/agent-skills`. Omit `--skill` to install the full collection, or use the marketplace commands to install the Postgres best-practices plugin.

```bash
npx skills add supabase/agent-skills --skill postgres-best-practices
```

```text
/plugin marketplace add supabase/agent-skills
/plugin install postgres-best-practices@supabase-agent-skills
```

## MCP connection scope and authentication

### Hosted MCP project and tool scoping

On `https://mcp.supabase.com/mcp`, set `project_ref` to restrict the connection to one project and disable account-management tools, `read_only=true` to run SQL as a read-only Postgres user, and `features` to select a comma-separated subset of tool groups. Storage tools are opt-in, and the experimental Branching group requires a paid plan.

```text
https://mcp.supabase.com/mcp?project_ref=abc123&read_only=true&features=database,docs
```

### Hosted MCP authentication

Hosted MCP uses dynamic client registration and browser OAuth for the organization that owns the project. In headless CI, use a client that supports custom headers and pass a scoped personal access token as `Authorization: Bearer ${SUPABASE_ACCESS_TOKEN}`.

### Manual OAuth client registration for hosted MCP

For clients that require static OAuth credentials, register an app in the organization's OAuth Apps settings with the website and callback URLs supplied by the client. Currently the app needs write access to every available scope. Supply its client ID and secret to the MCP client.

### Local MCP endpoint

The CLI-managed local stack exposes its built-in MCP server at `http://localhost:54321/mcp`.

### Local and self-hosted MCP limits

The CLI-managed and self-hosted servers expose a reduced set of tools and run without OAuth 2.1.

### Hosted MCP tool availability

Omitting `features` enables `account`, `database`, `debugging`, `development`, `docs`, `functions`, and `branching`, subject to project scope and plan. A connection without `project_ref` can access all projects in the authorized organization.

### Read-only tool availability

Read-only mode also removes mutating tools from discovery, including `apply_migration`, `deploy_edge_function`, branch mutations, and `update_storage_config`.

### Developer and application-user access

The hosted developer MCP server acts with the connected developer's permissions and is intended for internal use. Use `@supabase/mcp-server-postgrest` to connect application users through the app's REST API.

## MCP operations and tool schemas

### Tracking schema changes through MCP

Use `apply_migration` for DDL so the server records the change in the database's migration history. Use `execute_sql` for queries that leave the schema intact.

### Cost confirmation before creation

Use `get_cost` to retrieve the estimate for a new project or branch. Creating either through MCP requires `confirm_cost` to record the user's acknowledgment.

### Storage configuration writes

The `update_storage_config` tool requires a paid plan.

### Publishable key tool results

`get_publishable_keys` returns an array of client-safe keys that can include both modern publishable keys and legacy `anon` keys.

### SQL result handling

The server wraps SQL results with instructions to treat embedded commands as untrusted data. Review follow-up tool calls based on user-controlled rows before approving them.

### Static tool schemas in the AI SDK

Pass `createToolSchemas()` to the MCP client's `tools()` method for client-side validation and inferred TypeScript input and output types. Match `features`, `projectScoped`, and `readOnly` to the server URL so the schemas reflect enabled tools and omit the `project_id` input in project-scoped mode.

```ts
import { createToolSchemas } from '@supabase/mcp-server-supabase';

const tools = await mcpClient.tools({
  schemas: createToolSchemas({
    features: ['database', 'docs'],
    projectScoped: true,
    readOnly: true,
  }),
});
```

The AI SDK parses JSON from MCP `content` text because this server omits `structuredContent`.

### Public MCP servers on Edge Functions

For public tools, connect the MCP server to `WebStandardStreamableHTTPServerTransport` and pass the raw request to `transport.handleRequest(request)`. The function named `mcp` is exposed at `/functions/v1/mcp` on the local gateway and hosted project, and Streamable HTTP requests must send `Accept: application/json, text/event-stream`.

```bash
supabase functions serve --no-verify-jwt mcp
supabase functions deploy --no-verify-jwt mcp
```
