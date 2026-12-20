# Repository analysis and structure

## Package graphs and workspace discovery

### Package-cycle diagnostics
Version boundary: Changed in 2.4.0

When the package graph contains a cycle, the diagnostic suggests alternative sets of directed dependency edges to remove. Removing every edge in any one suggested set breaks the reported cycle.

Source: <https://turborepo.dev/blog/turbo-2-4>

### Workspace globs with a leading `./`
Version boundary: Changed in 2.8.0

Turborepo normalizes workspace globs with a leading `./`, such as `./packages/*`.

Source: <https://turborepo.dev/blog/2-8>

### Task graph cycle validation
Version boundary: Changed in 2.9.0

Package dependency cycles are allowed as long as the task graph is acyclic. In two mutually dependent packages, a task with no task dependencies can run, while a `build` task with `"dependsOn": ["^build"]` in both packages creates a task cycle and fails.

Source: <https://turborepo.dev/blog/2-9>

### Peer dependencies in the package graph
Version boundary: Changed in 2.10.0

Turborepo excludes peer dependency declarations when building the package graph.

Source: <https://turborepo.dev/blog/2-10>

### Workspace discovery without a package graph
Version boundary: Added in 2.10.13

Pass the `skipPackageGraph: true` option to `Workspace.find` in `@turbo/repository` to discover the workspace without building its package graph.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Packages sharing a directory
Version boundary: Changed in 2.11.0

When multiple packages share the current directory, Turborepo infers all of them. Affected detection can attribute changes to every package that owns the changed path, and task logs stay separate for each package.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Repository lockfile metadata
Version boundary: Added in @turbo/repository 0.0.1-canary.25

The repository library exposes a flat list of lockfile packages for uses such as dependency metrics. Version 0.0.1-canary.26 expands the metadata available for those packages.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### uv workspace exclusions
Version boundary: Changed in 2.11.11

A uv workspace keeps members nested under excluded directories.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>

### Shared package names across toolchains
Version boundary: Added in 2.11.15-canary.7

Packages from different toolchains can use the same name in one repository.

Source: <https://github.com/vercel/turborepo/releases>

## Package boundaries and import resolution

### Experimental package boundaries
Version boundary: Added in 2.4.0

Run `turbo boundaries` to detect imports of files outside the importing package's directory and imports of packages absent from its dependencies.

Source: <https://turborepo.dev/blog/turbo-2-4>

### Experimental package boundary rules and imports
Version boundary: Added in 2.5.0

Experimental boundary checks support package rules, package names as tags, TypeScript path aliases, and import attributes.

Source: <https://turborepo.dev/blog/turbo-2-5>

### Package boundary checks
Version boundary: Changed in 2.10.0

`turbo boundaries` detects circular package dependencies and can resolve TypeScript imports with a `.js` extension to the corresponding `.ts` files.

Source: <https://turborepo.dev/blog/2-10>

### Dynamic imports in boundary checks
Version boundary: Changed in 2.10.6

`turbo boundaries` checks dynamic imports.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.6>

### Git-ignored files in boundary checks
Version boundary: Changed in 2.11.3

`turbo boundaries` skips files ignored by Git.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.3>

### Git-ignored declaration files in path alias checks
Version boundary: Changed in 2.11.15

`tsconfig` path alias checks skip TypeScript declaration files ignored by Git.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.15>

### Literal asterisks in package entry targets
Version boundary: Changed in 2.11.17

Turborepo preserves literal `*` characters in targets of exact `exports` and `imports` entries.

Source: <https://github.com/vercel/turborepo/releases>

### Package-local ambient module declarations
Version boundary: Added in 2.11.15

Package boundary checks recognize ambient module declarations in the package being checked.

Source: <https://github.com/vercel/turborepo/releases>

## Queries and package listings

See [Version in query JSON](../SKILL.md#version-in-query-json).

### Query schema flag
Version boundary: Added in 2.5.0

Inspect the query schema with `turbo query --schema`.

Source: <https://turborepo.dev/blog/turbo-2-5>

### Package listings
Version boundary: Changed in 2.5.0

`turbo ls` includes package paths and graduates from the experimental phase.

Source: <https://turborepo.dev/blog/turbo-2-5>

### Dependents in package listings
Version boundary: Changed in 2.6.0

The JSON output of `turbo ls` includes package dependents.

Source: <https://turborepo.dev/blog/turbo-2-6>

### External dependencies in repository queries
Version boundary: Added in 2.8.0

Repository queries through `turbo query` can inspect external dependencies.

Source: <https://turborepo.dev/blog/2-8>

### Stable repository queries
Version boundary: Changed in 2.9.0

`turbo query` is stable. Run it without arguments to open GraphiQL, pass an inline query such as `turbo query '{ packages { items { name } } }'`, or load a query with `turbo query --file=my-query.gql`.

Source: <https://turborepo.dev/blog/2-9>

### Querying affected tasks and packages
Version boundary: Added in 2.9.0

`turbo query affected` returns JSON with affected tasks. Use `turbo query affected --tasks build` to select affected build tasks or `turbo query affected --packages` to return affected packages. GraphQL exposes task-level change detection through `affectedTasks`.

Source: <https://turborepo.dev/blog/2-9>

### Querying package details
Version boundary: Added in 2.9.0

`turbo query ls` lists packages, and `turbo query ls web` shows the dependencies and tasks for `web`. Use `turbo query ls --affected` or `turbo query ls --filter='./apps/*'` to narrow the list, and add `--output=json` for machine-readable output.

Source: <https://turborepo.dev/blog/2-9>

### Experimental `turbo ls --output` flag
Version boundary: Changed in 2.10.10

The experimental label for `turbo ls` now applies only to its `--output` flag.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.10>

### Virtual tasks in affected queries
Version boundary: Changed in 2.10.12

Affected task queries include virtual tasks in their results.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.12>

### Native task listings
Version boundary: Changed in 2.10.13

Task listings include tasks provided by native toolchains.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Task-aware package selection
Version boundary: Added in 2.11.0

Package queries and pruning can use task selection to determine which packages to include.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Task plans in repository queries
Version boundary: Added in 2.11.0

`turbo query` can return a compact task plan.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Resolved CI settings in repository queries
Version boundary: Added in 2.11.0

`turbo query` exposes the resolved `experimentalCI` configuration for tasks.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Queries for single-package repositories and non-script tasks
Version boundary: Changed in 2.11.6

`turbo query` infers single-package mode and returns task metadata for non-script entrypoints.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.6>

### Task hashes and log files in queries
Version boundary: Added in 2.11.11

`turbo query` can return a task's hash and log file.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>

## Affected packages and task inputs

### Renamed paths in affected detection
Version boundary: Changed in 2.4.0

Affected detection treats both the old and new paths of a renamed file as changed.

Source: <https://turborepo.dev/blog/turbo-2-4>

### Task-level change detection and filtering
Version boundary: Added in 2.9.0

Enable these flags independently under `futureFlags` in `turbo.json`.

- `affectedUsingTaskInputs` makes `--affected` select at task granularity using `inputs` globs.
- `watchUsingTaskInputs` makes `turbo watch` rerun only tasks whose `inputs` match changed files.
- `filterUsingTasks` makes `--filter` use task `inputs` globs for Git-range filters and traverse the task graph for `...` selectors.

Source: <https://turborepo.dev/blog/2-9>

### Root package changes in affected runs
Version boundary: Changed in 2.9.0

A change to the root `package.json` no longer automatically marks the entire repository affected under `--affected`.

Source: <https://turborepo.dev/blog/2-9>

### Just-in-time inputs in affected detection
Version boundary: Changed in 2.10.6

Task-level affected detection checks changed files against the globs in just-in-time input objects.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.6>

### Affected detection across toolchains
Version boundary: Added in 2.10.10

Repository-level affected detection can account for changes across toolchains in the same repository.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.10>

### Invalid globs in affected task detection
Version boundary: Changed in 2.10.12

Affected task detection identifies the invalid glob in its diagnostic.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.12>

### Static affected-package discovery
Version boundary: Added in 2.11.0

Static repository discovery can produce affected-package candidates. Turborepo can infer which Cargo and uv packages are affected from their static package inputs.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Root dependency changes in affected detection
Version boundary: Changed in 2.11.3

Affected detection treats changes to the root package's internal dependencies as global changes.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.3>

### Negated global dependencies in affected detection
Version boundary: Changed in 2.11.4

Affected detection honors negated globs in `globalDependencies` when deciding whether a changed file affects the entire repository.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.4>

### Task-level affected inputs
Version boundary: Changed in 2.11.10

Task-level affected detection matches changes to package configuration files and directory inputs.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.10>

### Global inputs in affected runs
Version boundary: Changed in 2.11.12

Affected detection checks `globalDependencies` before mapping changes to packages or lockfiles. A change to the root `.gitattributes` selects all tasks in affected runs.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.12>

### Affected selection before package inference
Version boundary: Changed in 2.11.17

`--affected` resolves changes across the full graph before inferring the package scope.

Source: <https://github.com/vercel/turborepo/releases>

### Preloaded package manifests in affected selection
Version boundary: Changed in 2.11.17

A package manifest change selects tasks that preload that manifest.

Source: <https://github.com/vercel/turborepo/releases>

### Cargo test targets outside their packages
Version boundary: Changed in 2.11.17

Affected Cargo test selection runs every test when a target is outside its package.

Source: <https://github.com/vercel/turborepo/releases>

### Native shared libraries in affected test selection
Version boundary: Changed in 2.11.16

Affected tests stay selected when a native package adds a shared library.

Source: <https://github.com/vercel/turborepo/releases>

### Root manifest changes in repositories without lockfiles
Version boundary: Changed in 2.11.17-canary.1

A change to the root manifest selects every task when there is no lockfile.

Source: <https://github.com/vercel/turborepo/releases>

### Affected Cargo test execution
Version boundary: Added in 2.11.15-canary.4

Affected test selection supports Cargo workspace tests on Windows. In 2.11.15-canary.5, Turborepo can run affected Cargo integration test binaries.

Source: <https://github.com/vercel/turborepo/releases>

## Affected selection and lockfiles

### Affected detection for uv lockfile changes
Version boundary: Changed in 2.10.13

Affected detection can mark individual workspace members when `uv.lock` changes.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Cargo lockfile changes in affected detection
Version boundary: Changed in 2.11.9

Affected detection attributes `Cargo.lock` changes to the crates whose dependencies changed.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.9>

### Lockfile changes in affected detection
Version boundary: Changed in 2.11.11

Lockfile comparisons honor the selected head ref, and Turborepo scopes `patchedDependencies` changes in pnpm v9 lockfiles to consuming packages and pnpm `overrides` changes to affected packages. In 2.11.12, task-level affected detection narrows task selection for lockfile changes.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>, <https://github.com/vercel/turborepo/releases/tag/v2.11.12>

### Lockfiles in affected package selection
Version boundary: Changed in 2.11.17

Affected package selection accounts for every changed lockfile. In 2.11.17-canary.1, lockfile changes can invalidate a package even when files in that package also changed.

Source: <https://github.com/vercel/turborepo/releases>

### Bun package copies in affected detection
Version boundary: Changed in 2.11.17

Affected detection accounts for every Bun copy of a package.

Source: <https://github.com/vercel/turborepo/releases>

## Git ranges and scope filters

### Directory filters
Version boundary: Changed in 2.8.0

Turborepo applies an explicit directory filter without injecting a package name.

Source: <https://turborepo.dev/blog/2-8>

### Combining affected and filtered scopes
Version boundary: Changed in 2.10.0

`--affected` and `--filter` can be used together to intersect the two scopes. For example, `turbo run build --affected --filter=web` selects `web` only if affected, and `turbo query ls --affected --filter=web` applies the same intersection to package listings.

Source: <https://turborepo.dev/blog/2-10>

### Two-dot Git ranges in filters
Version boundary: Added in 2.10.0

Filter selectors accept a two-dot Git range, as in `turbo run build --filter='[main..HEAD]'`.

Source: <https://turborepo.dev/blog/2-10>

### Remote base refs in GitHub Actions
Version boundary: Added in 2.10.8

In GitHub Actions, Turborepo can resolve remote base refs when the corresponding future flag is enabled.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.8>

### Directory glob validation in filters
Version boundary: Changed in 2.11.5

Turborepo validates the base path of a directory glob in a scope selector passed to `--filter`.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.5>

### Exclude-self location filters
Version boundary: Changed in 2.11.12

Location filters preserve exclude-self behavior when the location is unbraced.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.12>

### Changed dependencies in Git-range filters
Version boundary: Changed in 2.11.17

Git-range filters that select dependents keep the changed dependency packages that seeded the selection.

Source: <https://github.com/vercel/turborepo/releases>

## Pruning

See [Deprecated prune scope flag](../SKILL.md#deprecated-prune-scope-flag).

### Git-aware pruning
Version boundary: Added in 2.4.0

`turbo prune` can respect `.gitignore` through the `--use-gitignore` flag.

Source: <https://turborepo.dev/blog/turbo-2-4>

### Yarn Berry pruning with build metadata
Version boundary: Changed in 2.4.0

`turbo prune` supports Yarn Berry's `built` dependency metadata.

Source: <https://turborepo.dev/blog/turbo-2-4>

### Pruning Bun workspaces
Version boundary: Added in 2.5.0

Run `turbo prune web` to create a partial monorepo for `web` in a Bun v1.2+ repository with a text lockfile.

Source: <https://turborepo.dev/blog/turbo-2-5>

### pnpm workspace injection during pruning
Version boundary: Changed in 2.6.0

`turbo prune` supports pnpm's `injectWorkspacePackages` setting.

Source: <https://turborepo.dev/blog/turbo-2-6>

### Pruning Bun configuration and patches
Version boundary: Changed in 2.7.0

`turbo prune` copies `bunfig.toml` into the pruned workspace and handles Bun's `patchedDependencies`.

Source: <https://turborepo.dev/blog/turbo-2-7>

### Global files in pruned workspaces
Version boundary: Added in 2.9.0

Set `futureFlags.pruneIncludesGlobalFiles` to `true` so `turbo prune` copies files matching `globalDependencies` globs into the output directory.

Source: <https://turborepo.dev/blog/2-9>

### Pruning pnpm workspaces with separate lockfiles
Version boundary: Changed in 2.9.0

`turbo prune` supports pnpm workspaces that use per-workspace lockfiles.

Source: <https://turborepo.dev/blog/2-9>

### Pruning pnpm workspace dependencies
Version boundary: Changed in 2.10.7

`turbo prune` preserves pnpm workspace-root dependencies and aliased dependencies.

Source: <https://github.com/vercel/turborepo/commit/ee509650ddcb3ab8aa8f5c20e64eef28879fc39b>

### Bun lockfiles and pruning
Version boundary: Changed in 2.10.10

Turborepo accepts Bun lockfiles with `lockfileVersion: 3`. For Bun workspaces, `turbo prune` preserves object-valued `overrides`, `trustedDependencies`, workspace binaries, and Git dependency integrity metadata.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.10>

### Production pruning
Version boundary: Added in 2.11.0

Run `turbo prune web --production` to prune for a production install. For Bun workspaces, production pruning drops workspace dev dependencies, including those declared with wildcard ranges.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Task environment modes in pruned workspaces
Version boundary: Changed in 2.11.0

Pruning preserves the environment modes configured for tasks.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Yarn patches in pruned workspaces
Version boundary: Changed in 2.11.6

`turbo prune` preserves Yarn patch resolutions whose selectors use the `npm:` protocol.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.6>

### npm and pnpm pruning
Version boundary: Changed in 2.11.8

Pruned npm workspaces support npm patches and omit optional peers from the pruned lockfile. Pruned pnpm lockfiles preserve unrecognized settings and omit unused catalog snapshots.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.8>
