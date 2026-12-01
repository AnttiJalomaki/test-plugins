# Repository analysis and structure

## Inspect package and task graphs

### Stable queries and GraphQL schema

`turbo query` is now stable. Run `turbo query` by itself to open GraphiQL, or use `turbo query --file=my-query.gql` to run a saved query against the package and task graphs. (2.9.0)

Run `turbo query --schema` to print the GraphQL schema for repository queries. (2.5.0)

### Package listings and details

`turbo query ls` lists packages and accepts `--affected` or a `--filter` selector. Pass a package name, as in `turbo query ls web`, to inspect its dependencies and tasks. Use `--output=json` for scripts. (2.9.0)

```bash
turbo query ls --filter='./apps/*' --output=json
```

`turbo ls` now includes package paths in its output. (2.5.0)

`turbo ls --output=json` includes package dependents. (2.6.0)

The experimental label in `ls` help now applies only to the `--output` flag. (2.10.10)

### Native tasks and single-package queries

Task listings now include native tasks, such as Cargo and uv tasks. [#13889](https://github.com/vercel/turborepo/pull/13889) (2026-09-turbo-release-notes-1)

`turbo query` detects single-package mode automatically and reports task metadata for non-script entrypoints. Affected and filtered listings also populate their task graphs. [#14351](https://github.com/vercel/turborepo/pull/14351) · [#14350](https://github.com/vercel/turborepo/pull/14350) · [#14366](https://github.com/vercel/turborepo/pull/14366) (2026-10-turbo-release-notes)

### External dependencies, task plans, and metadata

The repository query API can return external package dependencies. (2.8.0)

`turbo query` exposes a compact task plan. [#14068](https://github.com/vercel/turborepo/pull/14068) (2026-09-turbo-release-notes-2)

`turbo query` exposes each task's resolved `experimentalCI` configuration. [#13264](https://github.com/vercel/turborepo/pull/13264) (2026-09-turbo-release-notes-2)

Starting in 2.11.4, scripts that parsed the version banner can read the version directly from the `turbo query` JSON payload. [#14229](https://github.com/vercel/turborepo/pull/14229) (2026-09-turbo-release-notes-2)

In 2.11.11, task results from `turbo query` expose each task's hash and log file. [#14995](https://github.com/vercel/turborepo/pull/14995) · [#14996](https://github.com/vercel/turborepo/pull/14996) (2026-11-turbo-release-notes)

### Experimental package boundaries

Use `turbo boundaries` to find imports of files outside a package's directory and imports of packages missing from its declared dependencies. (2.4.0)

Package names can serve as tags in experimental boundary rules. Boundary checks also resolve `tsconfig` path aliases. (2.5.0)

`turbo boundaries` can parse imports that use import attributes. (2.7.0)

`turbo boundaries` detects circular package dependencies and resolves `.js` import specifiers to `.ts` files in TypeScript. As of 2.10.6, it also checks dynamic imports. (2.10.0)

`turbo boundaries` skips `node_modules` and ignores relative imports that resolve there. Starting in 2.11.3, it also skips files ignored by Git. [#13191](https://github.com/vercel/turborepo/pull/13191) · [#13284](https://github.com/vercel/turborepo/pull/13284) · [#14137](https://github.com/vercel/turborepo/pull/14137) (2026-09-turbo-release-notes-2)

### Cycles and peer dependencies

A package dependency cycle is allowed as long as the resulting task graph is acyclic. Independent tasks in two mutually dependent packages can run. If both packages configure `build` with `"dependsOn": ["^build"]`, the resulting build-task cycle still fails validation. (2.9.0)

A package-graph cycle error now suggests sets of dependency edges to remove. Removing every edge in any one suggested set breaks the reported cycle. (2.4.0)

Turborepo excludes `peerDependencies` from package graph edges. A peer declaration alone no longer provides an edge for `^` task dependencies. (2.10.0)

## Select affected tasks and filter scope

### Affected queries and virtual tasks

`turbo query affected` emits JSON for CI and replaces the deprecated `turbo-ignore`. By default it returns affected tasks. Use `--tasks` to select task names or `--packages` to return affected packages. The GraphQL API also exposes `affectedTasks` for task-level change detection. (2.9.0)

```bash
turbo query affected --tasks build
turbo query affected --packages
```

The task results from `turbo query affected` now include affected virtual tasks. (2.10.12)

### Task inputs and cross-toolchain detection

Set `futureFlags.affectedUsingTaskInputs` to `true` to make `--affected` select tasks using their `inputs` globs. A change to the root `package.json` also stops acting as an automatic repository-wide trigger for `--affected`. (2.9.0)

Repository affected detection now works across toolchain boundaries in mixed-toolchain repositories. (2.10.10)

Task-level affected detection matches package configuration files and directory inputs. For `Cargo.lock` changes, Turborepo attributes the changes to the crates whose dependencies changed. [#14804](https://github.com/vercel/turborepo/pull/14804) · [#14656](https://github.com/vercel/turborepo/pull/14656) (2026-10-turbo-release-notes)

### Global changes and dependency scope

Starting in 2.11.3, changes in an internal dependency of the root package count as global changes. In 2.11.4, affected detection honors `!` exclusions in `globalDependencies`, so files under `config/local/` are excluded from the global match in this example. [#14156](https://github.com/vercel/turborepo/pull/14156) · [#14164](https://github.com/vercel/turborepo/pull/14164) (2026-09-turbo-release-notes-2)

```json
{
  "globalDependencies": ["config/**", "!config/local/**"]
}
```

In 2.11.12, affected detection gives `globalDependencies` matches precedence over package and lockfile mapping. Changes to the root `.gitattributes` select all tasks in affected runs. [#15007](https://github.com/vercel/turborepo/pull/15007) · [#15010](https://github.com/vercel/turborepo/pull/15010) (2026-11-turbo-release-notes)

Turborepo 2.11.12 narrows task selection for lockfile changes in task-level affected detection. In 2.11.13, root JavaScript dependencies are scoped to JavaScript tasks and root tasks. [#14963](https://github.com/vercel/turborepo/pull/14963) · [#15053](https://github.com/vercel/turborepo/pull/15053) (2026-11-turbo-release-notes)

### Renames and uv lockfile changes

Affected detection treats both the old path and the new path of a renamed file as changed. (2.4.0)

Turborepo `2.10.13-canary.1` scopes the effect of `uv.lock` changes to the workspace packages affected by the lockfile diff. [#13850](https://github.com/vercel/turborepo/pull/13850) (github-releases)

### Combining filters with affected detection

`--affected` and `--filter` can be used together. Turborepo selects the intersection for both `turbo run` and `turbo query ls`. (2.10.0)

```bash
turbo run build --affected --filter=web
turbo query ls --affected --filter=web
```

Set `futureFlags.filterUsingTasks` to `true` to resolve `--filter` at task level. Git-range selectors use task `inputs`, and `...` selectors traverse the task graph. An explicit `package#task` argument includes its package in the filtered scope. (2.9.0)

Git selectors accept two-dot ranges, as in `turbo run build --filter='[main..HEAD]'`. (2.10.0)

### Directory filters, exclusions, and diagnostics

An explicit directory filter takes precedence over the package inferred from the current directory. (2.8.0)

If a filter excludes a requested task, Turborepo skips it without raising an error for its omission. (2.5.0)

In 2.11.11, task exclusions apply when resolving task dependencies. In 2.11.12, unbraced location filters preserve exclude-self behavior. [#14860](https://github.com/vercel/turborepo/pull/14860) · [#14976](https://github.com/vercel/turborepo/pull/14976) (2026-11-turbo-release-notes)

Scope selectors such as `--filter` validate the base path of directory globs and reject invalid bases. [#14300](https://github.com/vercel/turborepo/pull/14300) (2026-09-turbo-release-notes-3)

When affected-task detection encounters an invalid glob, the error now shows the offending pattern. (2.10.12)

### Remote base refs in GitHub Actions

An opt-in future flag lets Turborepo resolve remote base refs for Git comparisons in GitHub Actions. (2.10.8)

## Discover repository structure programmatically

### Workspace discovery and lockfile metadata

Set `skipPackageGraph: true` in the options to `Workspace.find` from `@turbo/repository` when you only need workspace discovery. [#13929](https://github.com/vercel/turborepo/pull/13929) (2026-09-turbo-release-notes-1)

`@turbo/repository` exposes a flat list of lockfile packages with package metadata. When a package manager declaration is absent, the library falls back to lockfile detection. [#13859](https://github.com/vercel/turborepo/pull/13859) · [#13862](https://github.com/vercel/turborepo/pull/13862) · [#13275](https://github.com/vercel/turborepo/pull/13275) (2026-09-turbo-release-notes-2)

Static repository discovery can return candidate affected packages. For Cargo and uv, Turborepo can infer candidates from static package inputs. [#14085](https://github.com/vercel/turborepo/pull/14085) · [#14090](https://github.com/vercel/turborepo/pull/14090) (2026-09-turbo-release-notes-2)

### Packages sharing a directory

Turborepo infers all packages that share the current directory and considers all co-located owners of a changed file during affected detection. Each package gets separate task logs. [#14074](https://github.com/vercel/turborepo/pull/14074) · [#14075](https://github.com/vercel/turborepo/pull/14075) · [#14077](https://github.com/vercel/turborepo/pull/14077) (2026-09-turbo-release-notes-2)

## Prune workspaces for deployment

### Production, Git ignore, and global files

Pass `--production` to `turbo prune` to omit development dependencies when preparing a deployment workspace. This also prunes Bun workspace development dependencies declared with `workspace:*`. [#13190](https://github.com/vercel/turborepo/pull/13190) · [#13369](https://github.com/vercel/turborepo/pull/13369) · [#13694](https://github.com/vercel/turborepo/pull/13694) (2026-09-turbo-release-notes-2)

```bash
turbo prune web --production
```

Use `--use-gitignore` to respect `.gitignore` when copying files into the pruned workspace. (2.4.0)

```bash
turbo prune web --use-gitignore
```

Set `futureFlags.pruneIncludesGlobalFiles` to `true` to copy files matching `globalDependencies` into the `turbo prune` output. (2.9.0)

### JSONC, task dependencies, and environment modes

The root `turbo.jsonc` is a default global dependency for `--affected`, and `turbo prune` copies it into the pruned workspace. (2.5.0)

Package queries and `turbo prune` can account for task dependencies when selecting packages. [#14081](https://github.com/vercel/turborepo/pull/14081) (2026-09-turbo-release-notes-2)

`turbo prune` preserves each task's environment mode in the pruned configuration. [#14087](https://github.com/vercel/turborepo/pull/14087) (2026-09-turbo-release-notes-2)

### Bun workspace configuration and patches

Run `turbo prune web` to create a partial Bun workspace for `web`. Pruning requires Bun 1.2 or later and its text-based lockfile. (2.5.0)

`turbo prune` copies `bunfig.toml` into the pruned workspace and handles Bun's `patchedDependencies`. (2.7.0)

### pnpm workspace injection and dependencies

`turbo prune` handles pnpm's `injectWorkspacePackages` setting when generating a partial workspace. (2.6.0)

`turbo prune` now supports pnpm repositories with per-workspace lockfiles. (2.9.0)

From 2.10.7, `turbo prune` preserves pnpm workspace-root dependencies and aliased dependencies. (2.10.0)

### Yarn build metadata and patch resolutions

`turbo prune` supports Yarn Berry dependencies with build metadata. (2.4.0)

`turbo prune` preserves Yarn patch resolutions with `npm:` selectors and supports npm patches. For pnpm it preserves unrecognized lockfile settings and drops unused catalog snapshots from the pruned lockfile. [#14337](https://github.com/vercel/turborepo/pull/14337) · [#14434](https://github.com/vercel/turborepo/pull/14434) · [#14423](https://github.com/vercel/turborepo/pull/14423) · [#14376](https://github.com/vercel/turborepo/pull/14376) (2026-10-turbo-release-notes)

## Develop microfrontends locally

### Proxy configuration and routing

Put `microfrontends.json` in the parent app and run `turbo dev`. In this example, the proxy at `http://localhost:3024` sends `/docs` and its subpaths to port 3001 and all other requests to port 3000. (2.6.0)

```json
{
  "$schema": "https://turborepo.dev/microfrontends/schema.json",
  "applications": {
    "web": {
      "development": { "local": 3000 }
    },
    "docs": {
      "development": { "local": 3001 },
      "routing": [{ "paths": ["/docs", "/docs/:path*"] }]
    }
  }
}
```

If `@vercel/microfrontends` is installed in the repository, Turborepo automatically uses the proxy provided by that package for local development. (2.6.0)

The installed microfrontend proxy package supports placing `microfrontends.json` at the workspace root. (2.7.0)

Negative lookaheads in microfrontend routes now match the same paths in the local proxy as in production. [#13496](https://github.com/vercel/turborepo/pull/13496) (2026-10-turbo-release-notes)
