# GitLab Upgrade Planning

## Upgrade paths and security fixes

### Required 19.x upgrade stops

Include 19.2, 19.5, 19.8, and 19.11 in the upgrade path when crossing those versions.

### Upgrade affected Self-Managed installations (19.2.1)

Upgrade affected Self-Managed CE and EE installations to at least 19.2.1, 19.1.3, or 19.0.5 on the corresponding release series. These releases fix 13 security issues, including three rated high in Workhorse, the Pipeline Schedule API, and merge request discussions.

SaaS is already patched, and Dedicated requires no customer action. [Patch release notice](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-2-1-released/)

## Database and package prerequisites

### Upgrade PostgreSQL before installing 19.0 (19.0-update-2)

PostgreSQL 17 is the minimum supported version for Self-Managed 19.0. Upgrade a packaged PostgreSQL 16 server before installing the 19.0 application package. [PostgreSQL versions](https://docs.gitlab.com/administration/package_information/postgresql_versions/) · [Packaged PostgreSQL upgrade](https://docs.gitlab.com/omnibus/settings/database.html#upgrade-packaged-postgresql-server)

### Replace external Redis 6 (19.0-update-2)

19.0 removes support for Redis 6. Migrate external Redis 6 deployments to Redis 7.2 or Valkey 7.2 before upgrading. [Installation requirements](https://docs.gitlab.com/install/requirements/)

### External Redis 7 minimum

Linux package installations on 19.0 also support external Redis 7.0 and 7.1. Redis 7.0 has reached upstream end of life, though some providers maintain versions below 7.2.

### Migrate off Ubuntu 20.04 packages (19.0-update-2)

18.11 is the last release with Linux packages for Ubuntu 20.04. Move to Ubuntu 22.04 or another supported platform before upgrading to 19.0. [Supported package platforms](https://docs.gitlab.com/install/package/#supported-platforms)

### Move SUSE installations off Linux packages (19.0-update-2)

18.11 is the last release with packages for openSUSE Leap 15.6 and SUSE Linux Enterprise Server 12.5 and 15.6. Migrate to Docker before upgrading to 19.0 if you need to stay on SUSE. [Docker installation](https://docs.gitlab.com/install/docker/installation/)

## Bundled services and Helm deployments

### Helm chart 9.0 upgrade requirements (18.0-update-2)

Upgrade to PostgreSQL 16 before moving to chart 9.0 and follow the manual migration for the bundled Prometheus subchart (15.3 to 27.11, with Prometheus 3.0), including Helm values changes for any enabled Alertmanager, Node Exporter, or Pushgateway. The NGINX controller now defaults to 1.11.2 and requires updated RBAC rules if you supply your own NGINX RBAC. [Prometheus migration](https://docs.gitlab.com/charts/releases/9_0.html#prometheus-upgrade) · [NGINX upgrade guide](https://docs.gitlab.com/charts/releases/8_0/#upgrade-to-86x-851-843-836)

### Migrate bundled Mattermost to a standalone deployment (19.0-update-2)

19.0 removes Mattermost from the Linux package. If you use the bundled service, migrate it to a standalone deployment before the upgrade. [Mattermost migration](https://docs.mattermost.com/administration-guide/onboard/migrate-gitlab-omnibus.html)

### Remove obsolete Mattermost settings before reconfigure

Before installing the 19.0 Linux package, remove or comment out all `mattermost[...]` settings in `/etc/gitlab/gitlab.rb` to prevent `gitlab-ctl reconfigure` from aborting. Inspect the file directly because `gitlab-ctl check-config --version 19.0.x` misses these keys. [Configuration check issue](https://gitlab.com/gitlab-org/omnibus-gitlab/-/work_items/9916)

### Unblock 19.0 upgrades from 18.11.7 after Mattermost cleanup

On Linux package installations, stale Mattermost secrets in the 18.11.7 node cache can block an upgrade to 19.0 even after you remove all Mattermost settings from `gitlab.rb`. Upgrade to 18.11.9 or later in the 18.11 series first, or apply the manual workaround before upgrading to 19.0. [Manual workaround](https://gitlab.com/gitlab-org/omnibus-gitlab/-/work_items/10001#workaround)

### Deploy Spamcheck separately (19.0-update-2)

19.0 removes bundled Spamcheck from the Linux package and Helm chart. To keep using it, deploy the standalone Docker service. There is no data migration. [Spamcheck administration](https://docs.gitlab.com/administration/reporting/spamcheck/) · [Standalone deployment](https://gitlab.com/gitlab-org/gl-security/security-engineering/security-automation/spam/spamcheck)

### Externalize bundled Helm data services (19.0-update-2)

19.0 removes the bundled PostgreSQL, Redis, and MinIO charts from both the Helm chart and the Operator. Migrate to external services before upgrading if you use any of the bundled charts. [Bundled chart migration](https://docs.gitlab.com/charts/installation/migration/bundled_chart_migration/)

### Prepare for the Helm chart's Envoy Gateway default (19.0-update-2)

The 19.0 Helm deployment defaults to Gateway API with Envoy Gateway. If you need more time to migrate, explicitly re-enable the bundled NGINX Ingress controller, which is scheduled for removal in 20.0. [Helm chart documentation](https://docs.gitlab.com/charts/)

## Registry metadata and S3 storage

### Registry metadata database prefer mode

In 19.0, the registry defaults to preferring the metadata database when database enablement is unset, falling back to filesystem metadata if the data has yet to be imported. On Linux package installations where this fallback causes group storage requests to return HTTP 500 in 19.0.0 or 19.0.1, temporarily disable the database in `/etc/gitlab/gitlab.rb`. [Registry fallback issue](https://gitlab.com/gitlab-org/gitlab/-/work_items/600955)

```ruby
registry['database'] = {
  'enabled' => false
}
```

Run `sudo gitlab-ctl reconfigure` and `sudo gitlab-ctl restart registry`. After upgrading to 19.0.2 or later, remove the override and reconfigure to restore the default.

### Migrate S3-compatible registry storage to s3_v2

In 19.0, `s3` aliases `s3_v2` on Linux package and self-compiled installations, and `regionendpoint` requires a full URI with an `http://` or `https://` scheme. Set `checksum_disabled` if the backend rejects upload checksums, and upgrade the backend to support CRC32 if `DeleteObjects` fails with `MissingContentMD5` or `InvalidRequest`, since the setting applies only to uploads. [DeleteObjects compatibility issue](https://gitlab.com/gitlab-org/container-registry/-/issues/2309)

```ruby
registry['storage'] = {
  's3_v2' => {
    'accesskey' => '<your-access-key>',
    'secretkey' => '<your-secret-key>',
    'bucket' => '<your-bucket>',
    'region' => '<your-region>',
    'regionendpoint' => 'https://storage.example.com',
    'pathstyle' => true,
    'checksum_disabled' => true
  }
}
```

### Allow regional S3 hosts for registry blob redirects

Before upgrading to 19.0, allow the bucket's regional S3 hostname, such as `s3.eu-west-2.amazonaws.com`, in outbound filters for image clients because presigned blob redirects can use that hostname and blocked pulls can return `403 Forbidden`. Check the blob response's `Location` header to identify the redirect host, and set `regionendpoint` if redirects need to use a fixed endpoint such as an S3 VPC endpoint. [Presigned URL hostnames](https://docs.gitlab.com/update/versions/gitlab_19_changes/#presigned-url-hostnames-on-aws-s3)

## Geo replication and verification

### Resync Geo registry repositories with missing OCI index tags

Geo secondaries on 19.0.0 or 19.0.1 can report matching tag counts while pulls of OCI image index tags fail with `manifest unknown`. Upgrade both primary and secondary sites to 19.0.2 or later, then resync affected container repositories on the secondary for immediate repair or wait for the next verification cycle, which can take up to 90 days by default. [Manual registry sync](https://docs.gitlab.com/administration/geo/replication/container_registry/#manually-trigger-a-container-registry-sync-event)

### Resolve Geo design repository replication errors

On Geo secondaries running 16.0.0 through 19.0.1, design repository replication can raise `NoMethodError` when the associated project has been deleted. Upgrade to 19.0.2 or later for the fix. [Geo replication issue](https://gitlab.com/gitlab-org/gitlab/-/issues/597049)

### Retune Geo verification concurrency after upgrading

In 19.3, the Geo **Verification concurrency limit** caps concurrent verification jobs per site across all data types, and the upgrade rescales each site's stored value to `max(1, floor(previous_value / number_of_data_types))`. Review the reduced value after upgrading and update any API-managed or infrastructure-as-code configuration to match. [Geo verification concurrency](https://docs.gitlab.com/update/versions/gitlab_19_changes/#geo-verification-concurrency-limit-applied-as-a-global-total)

## Restores, package cleanup, and service endpoints

### Preserve repositories excluded from a restore

In 19.4 and later, a restore preserves repositories excluded by `SKIP_REPOSITORIES_PATHS`, whether the option is supplied at restore time or the exclusions are read from `backup_information.yml` in the backup, including backups from older releases. A full restore with both `REPOSITORIES_PATHS` and `SKIP_REPOSITORIES_PATHS` unset still deletes repositories absent from the backup, so use a full restore or remove the excluded repositories beforehand if your workflow depends on clearing them. [Restore behavior](https://docs.gitlab.com/update/versions/gitlab_19_changes/#restores-that-use-skip_repositories_paths-keep-existing-repositories)

### Clean up orphaned directories after RPM upgrades

RPM upgrades from 19.0.0–19.0.2 or 19.1.0 can leave `.agents` and `.claude` under `/opt/gitlab/embedded/service/gitlab-rails/`. After upgrading to 19.0.3, 19.1.1, or a later fixed release, check for those directories and remove any that were left behind. [RPM packaging issue](https://gitlab.com/gitlab-org/gitlab/-/issues/603547)

### Restore Duo Self-Hosted endpoints after 19.2.0

Upgrade Linux package installations to 19.2.1 or later to avoid clearing Duo Self-Hosted endpoints. If 19.2.0 already cleared them, go to **Admin area** > **GitLab Duo** > **Configuration** > **Service endpoints**, re-enter **Local AI Gateway URL** and **Local URL for the GitLab Duo Agent Platform service**, and save. [Endpoint reset issue](https://gitlab.com/gitlab-org/gitlab/-/work_items/606458)

## Group and project lifecycle administration

### Filter groups and projects by active status (18.0-update-2)

Use `active=false` in the Groups or Projects REST API to list archived resources or resources marked for deletion, as in `GET /api/v4/projects?active=false`. Use `active=true` to list the remaining resources or omit the parameter to include both.

### Delayed deletion on Free and in personal namespaces (18.0-update-2)

Delayed deletion for groups and projects is available on Free and now covers projects in personal namespaces. A deleted personal project enters pending deletion and can be restored during the instance's retention window, which is seven days on GitLab.com.

### Scope contribution reassignment to claimed users (18.0-update-2)

When a top-level group on GitLab.com uses Enterprise Users, post-import contribution reassignment accepts only users claimed by that group. The restriction applies to both the user picker and CSV reassignment.

### Clean up import placeholders when deleting a group (18.0-update-2)

Deleting a top-level group also deletes its import placeholder users. Placeholders associated with other projects are removed only from the deleted group, preserving their attribution elsewhere.

### Disable built-in project templates (19.2-update-2)

On Premium and Ultimate, disable built-in templates for a group hierarchy or, on Self-Managed and Dedicated, for the entire instance. Settings cascade and are available through REST and GraphQL, and administrators can enforce the value against group overrides. [Built-in project templates](https://docs.gitlab.com/administration/project_templates#built-in-project-templates)

## Identity, invitations, and sessions

### Disable group and project invitations (18.0-update-2)

On GitLab.com, owners of top-level groups with Enterprise Users can disable invitations for everyone throughout the group, its subgroups, and its projects. Self-Managed administrators can disable them instance-wide and retain the ability to invite users directly.

### Authenticate LDAP requests with a GitLab username (18.0-update-2)

On Self-Managed, LDAP users can authenticate requests using their GitLab username even when their LDAP username differs.

### SHA-256 fingerprints for Group SAML (18.0-update-2)

Group SAML automatically detects SHA-1 and SHA-256 certificate fingerprints.

### Set an absolute session lifetime (18.0-update-2)

Dedicated administrators can make sessions expire a fixed time after sign-in, regardless of subsequent activity. This setting is disabled by default. [Session expiration setting](https://docs.gitlab.com/administration/settings/account_and_limit_settings/#set-sessions-to-expire-from-creation-date)

### Account for asynchronous SCIM deprovisioning (19.0-update-2)

On SaaS, group SCIM deprovisioning via `DELETE` or `PATCH` returns success immediately and removes membership asynchronously. Check for completion before starting any automation that depends on the removal. [Group SCIM API](https://docs.gitlab.com/development/internal_api/#group-scim-api)

## Slack integration

### Connect multiple Slack workspaces (18.0-update-2)

Configure the GitLab for Slack app as an unlisted distributed app to connect multiple Slack workspaces on Self-Managed or Dedicated. [Slack app configuration](https://docs.gitlab.com/administration/settings/slack_app/#enable-support-for-multiple-workspaces)

## Work items, search, and Markdown

### Configure work item types and visibility (19.0-update-2)

On Premium and Ultimate, custom work item types support custom fields and status lifecycles. Types configured in a SaaS top-level group or a Self-Managed organization cascade to projects, where you can centrally control type visibility or let projects manage it. Disabling a type preserves existing work items of that type. [Work item types](https://docs.gitlab.com/user/work_items/configurable_work_item_types/)

### Filter exact code search by repository (19.0-update-2)

Use `repo:` with a full path, partial path, or pattern to scope an exact code search. For example, `def authenticate repo:my-group/my-project` searches only that repository. [Exact code search syntax](https://docs.gitlab.com/user/search/exact_code_search/#syntax)

### GLQL date comparisons and column labels (18.0-update-2)

GLQL views accept `>=` and `<=` for all date types and support field aliases and custom table column labels. [GLQL reference](https://docs.gitlab.com/user/glql/)

### Use Mermaid 11 in Markdown (19.0-update-2)

The Markdown renderer now supports Mermaid 11 diagram types and syntax. [Mermaid rendering](https://docs.gitlab.com/user/markdown/#mermaid)

### Reference personal snippets in Markdown (19.2-update-2)

Use `$<id>` to link to a personal snippet anywhere GitLab Flavored Markdown is supported. Personal snippet descriptions and comments also render GitLab references. [GitLab-specific references](https://docs.gitlab.com/user/markdown/#gitlab-specific-references)
