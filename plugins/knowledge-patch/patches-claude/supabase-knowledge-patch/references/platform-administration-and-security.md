# Platform Administration and Security

## Contents

- [Organization access and Dashboard sign-in](#organization-access-and-dashboard-sign-in)
- [Backups, restores, and upgrade preflight](#backups-restores-and-upgrade-preflight)
- [Compute storage, domains, and network access](#compute-storage-domains-and-network-access)
- [Read replica provisioning and routing](#read-replica-provisioning-and-routing)
- [Security controls, compliance, and testing](#security-controls-compliance-and-testing)
- [Logs, audit trails, and metrics integrations](#logs-audit-trails-and-metrics-integrations)

## Organization access and Dashboard sign-in

### Project-scoped roles and invitations

Team and Enterprise organizations can restrict a member's access and Dashboard visibility to specific projects, while organization-scoped roles apply to future projects too. A project-scoped invitation can assign only one project and expires after 24 hours, so assign access to additional projects after the member accepts.

### Organization MFA enforcement

An owner with MFA enrolled can enable **Require MFA to access organization** under Organization Security on Pro and higher plans. Members immediately need an MFA-backed session to use organization and project resources, while existing personal access tokens continue to work.

### Dashboard SAML account migration

Dashboard SSO on Team and Enterprise creates a separate account even when the email matches an existing account, so replace existing memberships with invitations to the SSO accounts and have those users accept through the same identity provider. Auto-join is off by default and can grant a configured role to users from eligible domains on first sign-in. Keep a password-based owner account available before disabling SSO, which immediately blocks SSO sign-ins.

### Project transfers

The source organization owner must be a member of the target organization and must disconnect the repository integration, remove project-scoped assignments, and remove log drains before transferring. Transfers stay within the project region, require a target outside Vercel Marketplace billing, and can briefly interrupt service when moving from paid to Free.

### ChatGPT sign-in beta

Release-note attribution: `1.26.08`.

Sign in to the Dashboard with a ChatGPT account. To connect a project from ChatGPT on desktop, web, or mobile, use the ChatGPT plugins directory.

## Backups, restores, and upgrade preflight

### Physical backups and PITR

Projects on Postgres build `15.8.1.079` or later automatically use physical backups, including after an upgrade to an eligible build. PITR requires Small compute or larger and replaces scheduled daily backups while enabled. Disabling PITR resumes physical backups, so use a manual logical dump if you need a downloadable copy.

### Restoring a scheduled backup

List backups with `GET /v1/projects/{ref}/database/backups`. Drop logical subscriptions and replication slots before restoring and recreate them afterward, leaving the managed Realtime slot to the platform. Reset passwords for custom login roles after restoring a daily backup.

### Restore to a new project

On paid plans with physical backups, **Database → Backups → Restore to a New Project** copies the database and Auth user records into an independent project in the source region, inheriting compute, disk, SSL enforcement and network restrictions. Set up Storage buckets and copy their objects separately, redeploy functions, and reconfigure Auth settings, API keys, Realtime and replicas. A project created this way is ineligible as a clone source, and enabled database extensions are copied, so review jobs and extensions that can contact external systems.

### Logical restore to a hosted project

Enable required extensions and Database Webhooks before importing, then load the roles, schema and data in one session with triggers disabled for the data load. The migration guide excludes `storage.buckets_vectors` and `storage.vector_indexes` from the row dump. Export `supabase_migrations` explicitly to preserve migration history, and diff and reapply custom changes to the managed `auth` and `storage` schemas separately.

```bash
supabase db dump --db-url "$OLD_DB_URL" --use-copy --data-only   -x storage.buckets_vectors -x storage.vector_indexes -f data.sql
psql "$NEW_DB_URL" --single-transaction --variable ON_ERROR_STOP=1   --file roles.sql --file schema.sql   --command 'SET session_replication_role = replica' --file data.sql
```

### Ownership of managed schemas

Keep objects in `auth` owned by `supabase_auth_admin` and objects in `storage` owned by `supabase_storage_admin`. The services rely on these owners when applying future migrations.

### Importing existing password hashes

The server-side Auth Admin API accepts existing bcrypt and Argon2 hashes through `password_hash`. Pass `id` to preserve an existing UUID v4 and `email_confirm` or `phone_confirm` when the original provider verified that contact.

```ts
await supabase.auth.admin.createUser({
  id: existingUuid,
  email,
  password_hash: exportedHash,
  email_confirm: true,
})
```

### In-place Postgres upgrade preflight

Prune large `cron.job_run_details` tables because the upgrade duplicates them before recreating `pg_cron`, and plan for logical slots to be recreated after the upgrade. The upgrade also resizes disks based on database usage, so check the resulting headroom. Managed role passwords are migrated to SCRAM automatically, but custom logins with MD5 hashes need a password reset with `ALTER ROLE` to reconnect.

## Compute storage, domains, and network access

### Disk growth and read-only recovery

Paid projects auto-expand at 90% usage by 50%, capped at 200 GB of additional capacity per expansion, and enter read-only mode if usage reaches 95% during the six-hour cooldown. Any disk attribute change starts the cooldown, and a Pro project needs its Spend Cap disabled to auto-grow past 8 GB. To recover space in read-only mode, run `SET SESSION CHARACTERISTICS AS TRANSACTION READ WRITE` in the SQL Editor before deleting data, then vacuum if needed.

### Disk provisioning

The default gp3 disk starts at 3,000 IOPS and 125 MB/s. Provisioning more IOPS or throughput requires Large compute or above, and changing compute size keeps the selected disk attributes while changing the compute-side I/O limits.

### Custom API domains and Auth cutover

A paid project can use one CNAME-backed custom subdomain or one vanity subdomain. Activation switches the OAuth callback and SAML entity ID immediately, so register the new `/auth/v1/callback` alongside the original one and update SAML metadata before activating. Configure clients that use domain-bound OAuth cookies to use the new hostname.

```bash
supabase domains create --project-ref "$PROJECT_REF" --custom-hostname api.example.com
# Point the CNAME at the project hostname and publish the returned _acme-challenge TXT record.
supabase domains reverify --project-ref "$PROJECT_REF"
supabase domains activate --project-ref "$PROJECT_REF"
```

### Database network restrictions

The CIDR allowlist applies to direct and pooled Postgres connections, while HTTPS APIs remain accessible. Supply allowed IPv4 and IPv6 ranges when the direct endpoint uses IPv6. Each update replaces the full list, and enabling it blocks direct database connections from Edge Functions, which can use the HTTPS API instead.

```bash
supabase network-restrictions --project-ref "$PROJECT_REF" update --experimental   --db-allow-cidr 192.0.2.0/24 --db-allow-cidr 2001:db8::/32
```

### Postgres TLS enforcement

Enforcing SSL covers Postgres and Supavisor and triggers a database reboot. An owner or administrator can send `PUT /v1/projects/{ref}/ssl-enforcement` with `{"requestedConfig":{"database":true}}`. Download the project CA from Database Settings to use `sslmode=verify-full` in clients.

### Dedicated IPv4 for database ingress

The IPv4 add-on assigns a separate inbound address to the primary and each replica. Pausing and resuming a project or toggling the add-on can change the address, and outgoing connections have no guaranteed static address.

### PrivateLink for Postgres

The Team and Enterprise beta connects direct Postgres and dedicated PgBouncer through a VPC in the project region. Add the account under Project Settings → Integrations, accept the RAM share, then attach the shared VPC Lattice resource configuration to a resource endpoint or an existing service network. Use its private hostname in database connection strings and contact support to disable public database connectivity or connect a read replica.

## Read replica provisioning and routing

### Provisioning read replicas

Read replicas require a paid project hosted on AWS, Postgres 15 or later, Small compute or larger, and physical backups. Replicas inherit the primary's compute size, with a limit of two below XL or five at XL and above. To add one, send `POST /v1/projects/{ref}/read-replicas/setup` with `{"region":"us-east-1"}`. To remove one, send `POST /v1/projects/{ref}/read-replicas/remove` with `{"database_identifier":"<replica-id>"}`.

### Replica endpoints and nearest-replica routing

Release-note attribution: `launch-week-14`.

Send PostgREST reads to a load balancer endpoint to reach the nearest read replica. This routing is enabled by default on all load balancer endpoints.

Use a replica's own Postgres or Supavisor connection string for SQL, or its dedicated REST URL for `GET` requests. Call read-only functions with `supabase.rpc('read_stats', {}, { get: true })` to send a `GET`. The API load balancer sends non-`GET` Data API requests and Auth to the primary, custom domains bypass it, and its hostname disappears when the final replica is removed.

### Read replicas during maintenance

Remove replicas before a project upgrade or data restore and redeploy them after it completes. On ordinary project restarts or compute resizes, the primary restarts first, then the replicas restart concurrently after the primary returns. Monitor lag with `physical_replication_lag_physical_replica_lag_seconds`.

## Security controls, compliance, and testing

### Automatic revocation of leaked secret keys

Secret scanning immediately revokes new-format secret API keys detected in public `github.com` repositories. Project owners receive a rotation notice so they can replace the revoked key in affected services. [Secret scanning](https://supabase.com/blog/supabase-security-2025-retro#revoking-leaked-keys-via-github-secret-scanning)

### Security Advisor findings

The Dashboard lists Security Advisor findings and fixes for issues such as missing RLS, overly permissive policies, and exposed sensitive columns. Findings are also available through hosted MCP, and organization owners receive a weekly email digest. [Security Advisor](https://supabase.com/blog/supabase-security-2025-retro#security-advisors) · [MCP access](https://supabase.com/blog/supabase-security-2025-retro#fixing-security-issues-with-ai)

### Database login blocks

Hosted Postgres automatically blocks source IPs after failed login attempts. Check for clients retrying with stale credentials if connections from one IP start failing. [Database access protection](https://supabase.com/blog/supabase-security-2025-retro#restricting-direct-access-to-your-postgres-database)

### High Compliance project settings

Projects handling protected health information require a signed BAA and the organization HIPAA add-on. Enable **High Compliance** in General Project Settings and configure PITR, SSL enforcement and network restrictions. The Security Advisor continuously checks the configuration.

### HIPAA controls on self-hosted deployments

Operators who self-host projects handling protected health information must implement their own HIPAA controls, including appropriate agreements with providers, technical safeguards, and operating policies. [Healthcare data responsibilities](https://supabase.com/docs/guides/deployment/shared-responsibility-model#managing-healthcare-data)

### SOC 2 Type 2 report

On Team and Enterprise, download the hosted platform’s SOC 2 Type 2 report from the organization’s **Legal Documents** page. The annual audit period starts March 1, and customers are responsible for auditing their own controls. [Organization legal documents](https://supabase.com/dashboard/org/_/documents)

### Customer security testing

Customers may test Auth, Database, Edge Functions, Storage, and Realtime within their own hosted project without prior approval, subject to the acceptable use policy and restrictions on denial-of-service, request flooding, and cross-tenant testing. Report any product vulnerability immediately to `security@supabase.io` and within 24 hours after testing ends. [Acceptable Use Policy](https://supabase.com/aup)

### Vulnerability disclosure scanning notice

Under the platform’s vulnerability disclosure program, automated scanning of your own projects requires prior notice to `security@supabase.io`. [Disclosure program scope](https://supabase.com/blog/supabase-security-2025-retro#scope)

## Logs, audit trails, and metrics integrations

### Platform audit logs

On Team and Enterprise, use the organization’s **Audit Logs** page to review automatically logged Dashboard and Platform API actions by members, including actor IP, token type, action metadata, and target. Retention depends on the plan, and these events currently support neither Dashboard export nor log drains. [Organization audit logs](https://supabase.com/dashboard/org/_/audit)

### Unified Logs open beta

Search logs across all project services in a single view with live tail, filters, and a timeline.

### Grafana Cloud integration

Connect a project to Grafana Cloud in one click for metrics, alerting, and a prebuilt dashboard. The integration is available on all plans, including Free.

### Management API logs endpoint migration

Update clients that fetch project logs through `analytics/endpoints/logs.all` to use the replacement logs endpoint.

### Log Drains on Pro

Pro projects can stream Postgres, Auth, Storage, Edge Functions, and Realtime logs to a supported destination such as Grafana Loki or S3, or to a custom endpoint.
