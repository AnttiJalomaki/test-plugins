# Provisioning, Storage, and HTTP APIs

## Storage and migrations

### PostgreSQL TLS for Unified Storage

(11.5.0)

Unified Storage supports PostgreSQL `verify-full` mode. It prefers TLS when the main database configuration uses SSL.

### Experimental Storage UI removal

(11.5.0-update-2)

The experimental Storage UI has been removed.

### Storage configuration

(12.1.0)

Storage migrations honor `migration_locking`. Unified Storage honors the `GF_DATABASE_URL` override.

### Unified Storage migrations

(12.4.0-update-2)

Unified Storage runs resource data migrations at server startup.

### Dashboard and folder storage migration

(13.0-upgrade)

The first 13.0 startup migrates dashboards and folders from legacy SQL tables to Unified Storage and records completion in `unifiedstorage_migration_log`. For rollback, restore the pre-upgrade database backup because older servers read stale legacy tables, and a later re-upgrade skips dashboard and folder changes made during the downgrade.

If SQLite reports `database is locked` or `database table is locked`, Grafana retries with a temporary Parquet buffer. If lock errors persist, increase `[unified_storage] migration_cache_size_kb` above its default `1000000` or set `migration_parquet_buffer = true` in the same section.

### SQLite journal mode

(13.2.0)

Disabling `wal` reverts the journal mode on an existing SQLite database.

### Unified Storage garbage collection

(13.2.0)

Garbage collection defaults to dry run off. Enable dry run explicitly to preview what collection would delete.

### Unified Storage namespace mismatch

(2026-09-grafana-grafana-release-notes)

In 12.4.12, Unified Storage returns HTTP `403 Forbidden` for a namespace mismatch. Clients that previously handled the `500` response can treat the mismatch as an authorization failure.

### Unified Storage cleanup default

(2026-10-grafana-grafana-release-notes)

13.3.0 enables automatic cleanup of deleted resources by default.

## HTTP APIs and resource identifiers

### Data source UID validation

(12.0-upgrade)

Version 12.0 enables `failWrongDSUID` by default, so REST and provisioning reject data source creates and updates with invalid UIDs. Use 1–40 ASCII letters, digits, or hyphens for new UIDs, and check existing UIDs through `/api/datasources` or look for `Invalid datasource uid` in the server logs.

The guide’s audit below also accepts underscores. Set `GRAFANA_TOKEN` to a token with access to the data sources.

```sh
curl -fsS -H "Authorization: Bearer ${GRAFANA_TOKEN}" http://localhost:3000/api/datasources |
  jq '.[] | select(.uid | test("^[A-Za-z0-9_-]{1,40}$") | not) | {id, uid, name, type}'
```

For each affected data source, create a replacement with a valid UID and update references in the dashboard panel picker or dashboard JSON and in alert rule queries and conditions.

### Kubernetes dashboard and folder APIs

(12.0.0)

`kubernetesClientDashboardsFolders` is enabled by default, and dashboard requests under `/apis` use fine-grained access checks.

### Dashboard references by UID

(12.1.0)

Home-dashboard preferences and dashboard-linked annotations use dashboard UIDs in place of numeric dashboard IDs.

### Correlation organization scope

(12.1.0)

Starting in 12.1.7, correlations require an organization ID other than `0`.

### Dashboard and folder feature toggles

(12.2.0)

`kubernetesDashboards` is enabled by default. The feature toggle for nested folders has been removed.

### Dashboard star API

(12.2.0)

The deprecated dashboard star endpoints that take internal numeric IDs have been removed. Use the UID-based endpoints.

### Data source configuration API

(12.2.0)

Support for creating, reading, updating, and deleting data source configuration through the API servers was reverted. Use the existing `/api/datasources` REST API.

### Dashboard version pagination

(12.2.0)

Starting in 12.2.7, the Kubernetes dashboard backend honors `start` when listing dashboard versions.

### Data source update UID validation

(12.2.0)

Starting in 12.2.10, `PUT /api/datasources/uid/:uid` returns HTTP 400 when the payload UID differs from the URL UID.

### Experimental API server toggle

(12.3.0)

The feature toggle for the deprecated experimental API server has been removed.

### Dashboard preload through the API

(12.3.0)

The dashboard `/v1beta1` API now persists the `preload` field.

### Folder permissions for missing folders

(12.3.0)

A folder permissions request for a missing folder returns HTTP 404.

### Dashboard and data source HTTP APIs

(12.4.0)

Deprecated numeric-ID dashboard endpoints have been removed, and `/api/dashboards/home` is deprecated. Data source routes that address resources by name or internal ID are deprecated in favor of UID-based routes.

### Short URL expiration

(12.4.0)

Short URLs now have no expiration by default.

### Dashboard diff API removal

(12.4.0-update-2)

The experimental `/dashboards/calculate-diff` endpoint has been removed.

### Experimental data source API groups

(12.4.0-update-2)

Experimental data source API group names now use the full plugin ID.

### Library Elements folder filter

(12.4.0-update-2)

Use `folderFilterUIDs` to filter Library Elements API results by folder UID. The `folderFilter` query parameter is deprecated.

### Playlists API

(12.4.0-update-2)

The Playlists API has graduated to stable `v1`.

### Legacy HTTP API deprecation

(13.0-upgrade)

13.0 deprecates the legacy `/api` layer in favor of versioned Kubernetes-style `/apis` endpoints, with general removal planned for a future major release.

### Numeric data source IDs in HTTP APIs

(13.0-upgrade)

Data source endpoints that take a numeric `id` are disabled by default. Switch integrations to the UID-based endpoints, or temporarily enable the `datasourceLegacyIdApi` feature toggle.

### Dashboard and folder API versions

(13.0.0)

The Kubernetes-style dashboard and folder APIs graduate to `v1`. The dashboard API also adds `v2` with updated transformation and dashboard preference schemas.

### Dashboard request and response formats

(13.0.0)

`POST /api/dashboards/db` accepts a Kubernetes-style dashboard resource. Dashboard responses omit organization annotation permissions.

### Dashboard star status

(13.1.0)

The dashboard DTO no longer includes `isStarred`. Code that reads the DTO should obtain star status separately.

### Dashboard annotation mutations

(13.1.0)

The dashboard mutation API supports creating, reading, updating, and deleting annotations.

### Panel screenshot API

(13.1.0)

The panel screenshot API lets integrations capture an individual dashboard panel.

## Git Sync repository configuration and providers

### Git repository provisioning

(12.1.0)

Git-backed provisioning supports a plain Git repository type. Git Sync also offers an experimental `nanogit` mode.

### Git Sync secrets

(12.2.0)

Git Sync repository configuration now uses inline secrets. Supply repository credentials inline when updating a repository definition.

### Git Sync defaults

(13.0.0)

Provisioning and Git Sync are enabled by default, including folder metadata for provisioned folders.

### Git Sync repository validation

(13.0.0)

Git Sync checks branch protection and rulesets on GitHub repositories and checks write permissions on repositories configured for writes. Plain Git repository URLs can omit the `.git` suffix, and Git submodules are ignored.

### Git Sync repository settings

(13.0.0)

The repository spec accepts a custom webhook base URL. Repository-managed folders reject changes that set `ownerReferences`, and provisioning protects unmanaged resources from being overwritten.

### Git Sync repository uniqueness

(13.1.0)

Registered repositories are unique by the combination of URL, branch, and path. The same URL and branch can be registered for distinct paths.

### Git Sync credentials on URL changes

(13.1.0)

Supply a new token when changing a provisioning repository URL.

### Provisioning public URL

(13.1.0)

Set the instance’s `public_root_url` to control the external URLs generated by provisioning.

### Git Sync commit signing

(13.1.0)

Configure GPG, SSH, or S/MIME commit signing through the provisioning UI.

### Git Sync providers

(13.2.0)

The GitHub Enterprise provider is enabled by default and supports dashboard previews. Enterprise adds webhook support for GitHub Enterprise, GitLab, and Bitbucket, and OAuth app connections for GitLab and Bitbucket.

### Git Sync commit authors

(13.2.0)

You can override the Git Sync commit author or use the configured signer as the author.

### Git Sync OAuth connections

(2026-10-grafana-grafana-release-notes)

13.3.0 supports generic Git OAuth app connections, including setup through the provisioning UI.

### Connection-backed repository URLs

(2026-11-grafana-grafana-release-notes)

13.0.13, 13.1.10, 13.2.6, and 13.3.1 allow a provisioning repository backed by a connection to change its URL while keeping the same host.

## Git Sync previews and provisioned folders

### File-system provisioning

(12.3.0)

File-system provisioning can watch source files and pick up changes automatically.

### Schema V2 dashboard provisioning

(12.4.0)

Dashboard provisioning accepts Schema V2 definitions. Provisioned dashboards can also be edited through the JSON model where provisioning allows edits.

### Git Sync folder metadata

(13.1.0)

Creating or moving a dashboard into a new folder writes a `_folder.json` metadata file for that folder.

(2026-10-grafana-grafana-release-notes)

13.3.0 always interprets folder metadata when listing resources and syncing, and protects it from direct file writes. Removing `_folder.json` preserves the folder when its resulting UID is the same.

### Git Sync preview diffs

(13.2.0)

Git Sync previews compare changes against the merge base, including GitLab merge request previews in Enterprise.

### Folderless Git Sync

(13.2.0)

In folderless mode, Git Sync is available when saving an item at the root or creating a folder there.

### Provisioned folder renames during full sync

(2026-09-grafana-grafana-release-notes)

In 13.1.6 and 13.2.2, a full provisioning sync can reconcile renamed folders without hitting a folder UID collision.

### Classic dashboard save format

(2026-10-grafana-grafana-release-notes)

In 13.3.0, saving a provisioned Classic dashboard returns Classic dashboard JSON.

### Provisioned folder permissions

(2026-10-grafana-grafana-release-notes)

13.3.0 allows permission updates on provisioned folders.

### Git Sync folder documentation

(2026-10-grafana-grafana-release-notes)

In 13.3.0, a provisioned folder's README can appear as a documentation tab with Mermaid diagrams and links to Grafana pages.

### Git Sync preview branches

(2026-10-grafana-grafana-release-notes)

Saving from a branch preview defaults to the previewed branch in 13.0.12, 13.1.9, 13.2.5, and 13.3.0. In 13.3.0, a preview with a deleted pull-request branch can be saved to a new branch.

### Git Sync preview eligibility

(2026-10-grafana-grafana-release-notes)

13.2.4 and 13.3.0 allow resource previews in unsynced folders, skip previews for pull requests from forks, and stop pull-request previews if their refs disappear. Pull-request dashboard previews support deployments served from a subpath in 13.2.5 and 13.3.0.

### Git Sync root folder preservation

(2026-10-grafana-grafana-release-notes)

Incremental sync preserves the repository root folder in 13.2.5 and 13.3.0.

### Provisioned folder identity

(2026-11-grafana-grafana-release-notes)

In 13.3.2, creating children under an existing provisioned folder preserves the folder's identity.

## Git Sync reconciliation, jobs, and webhooks

### Provisioning webhook method

(13.1.0)

The provisioning webhook connector no longer accepts `GET`.

### Provisioning webhook secret rotation

(13.1.0)

Provisioning periodically rotates webhook secrets.

### Git Sync validation warnings

(13.1.0)

Invalid resources cause sync jobs to report warnings. Folder validation failures such as overlong UIDs are included in those warnings.

### Provisioning write timeout

(13.1.1)

Provisioning sync now lets you configure how long it waits for each individual resource write before timing out.

### Git Sync webhook creation

(13.1.1)

Git Sync can retry GitHub webhook creation when the webhook already exists without leaving the repository stuck unhealthy with HTTP 422.

### Git Sync job attribution

(13.2.0)

User attribution is enabled by default, and recent jobs show who triggered them and where they originated. In Enterprise, webhook-triggered jobs are attributed to the webhook sender.

### Git Sync conventions

(13.2.0)

Git Sync conventions are enabled by default in public preview.

### Migrate to GitOps

(13.2.0)

The migration wizard lets you choose the target branch and migrate playlists. It exports v0 dashboards as v1 and skips SLO-managed dashboards.

### Git Sync reconciliation

(13.2.0)

The Resources tab can filter to out-of-sync resources. You can force a full pull when you need to reconcile the entire repository.

### Git Sync webhook controls

(13.2.0)

Webhooks can be disabled at the repository or connection level.

### Git Sync hidden paths

(2026-10-grafana-grafana-release-notes)

13.2.5 and 13.3.0 ignore hidden paths in repository scans and diffs.

### Git Sync polling status

(2026-10-grafana-grafana-release-notes)

13.2.4 and 13.3.0 honor the polling interval after checking unchanged refs. Pull status shows the last check time.

### Repository timeouts and branch outages

(2026-11-grafana-grafana-release-notes)

13.2.6 adds provisioning handling for repository build timeouts and branch outages.
