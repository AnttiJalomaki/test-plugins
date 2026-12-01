# Alerting

## Rule evaluation, state, and recovery

### Alert rule evaluation and state persistence

(11.5.0)

`state_periodic_save_batch_size` controls the batch size for periodic alert-state saves. The default `max_attempts` for rule evaluation is `3`.

### Missing-series resolution

(12.0.0)

Set how many consecutive evaluations a series can be missing before its alert instance resolves. The rule editor exposes `missing_series_evals_to_resolve`, and the alerting APIs expose `MissingSeriesEvalsToResolve`.

### Alert recovery period

(12.0.0)

Set `keep_firing_for` to delay resolution after the firing condition clears. The instance enters **Recovering** and stays active during that period.

### Rule group evaluation

(12.0.0)

Rules in an evaluation group run sequentially.

### Alert state history metrics

(12.1.0)

An alert state history backend can write the Prometheus `ALERTS` metric.

### Alert instance state and notifications

(12.1.0)

Alert instances persist their `FiredAt` timestamp, and alerts are resent for instances missing from an evaluation result. A transition from Error or No Data to Normal sends an immediate notification.

### Alert evaluation retries

(12.2.0)

Alert rule evaluation supports retries with backoff.

### Compressed alert state

(12.2.0)

`alertingSaveStateCompressed` is enabled by default.

### Pending period for No Data and Error

(12.4.0)

The alert rule’s pending period also applies to No Data and Error alerts. Account for that delay when changing the pending period on a rule that sends these alerts.

### Alert notification timestamps

(13.1.0)

Remove `alertRuleUseFiredAtForStartsAt` from feature-toggle settings. The toggle has been removed.

### Removed alerting toggles

(13.2.0)

The `alertingSaveStateCompressed` and Alerting Central History feature toggles have been removed.

## Rule identity, groups, history, and deletion

### Alert rule UIDs in group updates

(11.5.0)

Starting in 11.5.2, you can supply a `uid` for a new alert rule when adding it to a rule group.

### Alert rule version restore

(11.6.0)

Alert rule history lets you restore an earlier version of a rule. Deleting a rule retains its latest version in storage.

### Alert rule groups

(11.6.0)

`GET /api/ruler/grafana/api/v1/rules/{Namespace}/{Groupname}` returns HTTP 404 when the group does not exist. Edit group settings outside the single-rule editor.

### Deleted alert rules

(12.0.0)

Deleted alert rules can be recovered or permanently deleted.

### Alert rule titles

(12.0.0)

Multiple alert rules can share a title. Use rule UIDs to distinguish them in automation.

### Alert rule group consistency checks

(12.2.0-update-2)

The rule-group consistency check is disabled for Grafana-managed alert rules.

### Matching identical alert rules

(12.3.0-update-2)

Alerting uses rule position to distinguish otherwise identical rules when matching them.

### Duplicated alert rule origin

(12.3.0-update-2)

Duplicating an alert rule drops the original rule’s `__grafana_origin` metadata from the copy.

### Ungrouped alert rules

(13.1.0)

Grafana-managed alert rules can be created without assigning them to a rule group.

## Rule APIs, provisioning, and authorization

### Alerting Kubernetes API default

(11.5.0)

`alertingApiServer` is enabled by default, and the notification policy tree and alert-rule policy preview use the Kubernetes API. The Kubernetes template-group API and the UI include the built-in notification templates.

### Alerting feature toggles

(12.0.0)

The `alertingNoDataErrorExecution` toggle and the feature toggles for Loki alert state history have been removed.

### Alert rule file provisioning

(12.2.0)

Set `keepFiringFor` and `missing_series_evals_to_resolve` on an individual rule under `groups[].rules` in a provisioning file.

```yaml
keepFiringFor: 5m
missing_series_evals_to_resolve: 3
```

### Alert rules in Git-synced folders

(12.4.0)

Saving an alert rule to a Git-synced folder is blocked. Choose a regular folder when saving a rule in the UI.

### Alert rule provisioning permissions

(13.0.0)

The legacy alert rule provisioning endpoints are deprecated. Provisioning APIs accept resource-specific permissions and check authorization for protected fields.

### Alerting Rules API v2

(13.1.0)

The `alerting.rulesAPIV2` feature toggle has been added. The alert rule drawer opened from a dashboard panel uses Rules API v2.

### Rule label selectors

(13.1.0)

Label selectors are supported for `AlertRule` and `RecordingRule` resources backed by legacy storage.

### Provisioned alert rule groups

(13.1.0)

The alerting interface blocks edits to plugin-provided and provisioned rule groups. Apply changes through the source that manages the group.

### Alerting rule API version

(2026-10-grafana-grafana-release-notes)

13.3.0 promotes `AlertRule`, `RecordingRule`, and `RuleSequence` resources to `v1beta1`.

## Prometheus rule conversion and imports

### Prometheus alert rule migration

(12.0.0)

An API converts submitted Prometheus rules into Grafana-managed alert rules. The migration UI warns when the target folder already contains rules, and imports of data source-managed rules skip rules managed by plugins.

### Prometheus YAML imports

(12.1.0)

Import Prometheus YAML directly into Grafana-managed alerting. The import API handles group-level labels and `query_offset`, data source imports skip synthetic rules, and 12.1.1 adds rule group name validation to the Prometheus conversion API.

### Prometheus rules API filters and provenance

(12.1.0)

Filter the Prometheus Rules API by rule health or contact point. The API returns rule provenance, as does the Enterprise remote-ruler extension response.

### Prometheus rule conversion

(12.2.0)

The Prometheus-to-Grafana conversion API is stable. Clients can supply extra labels during conversion and request a JSON response.

### Alert rule imports

(12.4.0)

The Alerting import wizard is limited to admins. Prometheus rule imports can use a configured default data source.

## Recording rule destinations and writes

### Recording rule write destinations

(11.6.0)

Choose the write destination separately for each recording rule.

### Recording rule defaults and writes

(12.1.0)

Recording rules are enabled by default, and the rule editor uses `default_datasource_uid` as its initial write target. You can disable recording rule writes for a data source in its settings and use Private Data Source Connect with Grafana-managed recording rules.

### Recording rule labels

(12.2.0)

Recording rule writes strip private labels from results before sending them to the destination data source.

### Provisioning recording rules

(12.3.0)

Provisioning accepts recording rules without an alert condition.

### Recording rule remote write

(12.4.0)

Recording rule remote writes include headers configured on the destination data source.

## Rule editing, exports, lists, and triage

### HCL export from the alert rule editor

(11.5.0)

The new alert-rule editor can export the rule as HCL for Terraform before it is saved.

### Inactive alerts in alert list panels

(11.5.0)

The Alert list panel has an option to include inactive alerts.

### Alert rule dependency errors

(11.6.0-update-2)

The alert rule editor and rule view show errors in the dependency graph for rule queries and expressions.

### Alert list folder filtering

(12.0.0-update-2)

The Alert list panel's folder filter supports nested folders.

### Enterprise rule pagination

(12.1.0)

The Enterprise paginated alert rules endpoint provides strongly consistent results.

### Alert rule folder export

(12.1.0-update-2)

Use the folder export action in the new alert rules list to export a folder's rules together.

### Alert list filters and export

(12.2.0)

The new alert rules list can filter by rule source and export Grafana-managed rules. **Active Notifications** can filter by contact point.

### Alert history errors and triage

(12.2.0-update-2)

Alert History displays the evaluation error message. In Enterprise, you can triage alert history with Assistant when it is available.

### Metrics Drilldown links from alert rules

(12.2.0-update-2)

Alert rules can offer a link to Metrics Drilldown through a plugin extension point.

### Alert triage rule details

(12.3.0)

Open the rule details drawer on the Triage page to inspect an alert rule during triage.

### Alert labels as annotation tags

(12.4.0-update-2)

Alert annotations carry alert labels as tags, so annotation queries can filter by those tags.

### Saved alert rule searches

(12.4.0-update-2)

Save a search on the Alert rules page and click its name to reapply it.

### Alert rules from dashboard panels

(13.0.0)

Enable `createAlertRuleFromPanel` to create an alert rule from a dashboard panel.

### Alert Activity and notification history

(13.0.0)

Alert Activity groups by folder by default and supports saved searches. Find notification history in the rule viewer or inspect notifications for a single instance in its detail drawer.

## Enterprise alert enrichment

### Enterprise alert enrichment

(12.2.0)

Use the enrichment configuration form and list to manage alert enrichments. A per-rule extension component is available for rule-specific enrichment.

### Enterprise enrichment in rule details

(12.3.0)

For managed alert rules, open the **Enrichment** tab between **Details** and **Versions** on the rule view.

### Enterprise enrichment selectors

(12.3.0-update-2)

Enterprise alert enrichment resources carry a rule UID label. Use `labelSelector` on that label to list enrichments for one rule.

### Enterprise alert enrichment permissions

(12.4.0-update-2)

Alert enrichments have dedicated RBAC permissions for reading and writing. Grant the appropriate permissions to roles that manage enrichments.

## Contact points and notification payloads

### Jira alert notifications

(11.6.0)

Jira is available as an Alertmanager integration, including in Cloud Alertmanagers.

### Slack alert notifications

(11.6.0)

Slack receivers support a color setting. Token-based image uploads accept channel names.

### Webhook contact points

(12.0.0)

Webhook contact points support HMAC signing and payload templates. Configure signing when the receiver verifies signatures, and use a payload template to match the receiver’s expected body.

### OAuth2 for webhook contact points

(12.1.0)

Webhook contact points can authenticate to the receiving endpoint using OAuth2.

### Contact point creation permissions

(12.1.0-update-2)

The **Contact points** tab is visible to users who only have permission to create contact points.

### Webhook contact point HCL exports

(12.2.0-update-2)

Webhook contact point exports use corrected HCL field names for HMAC and TLS settings. Regenerate affected exports before applying them with Terraform.

### Alert receiver names

(12.3.0-update-2)

Alerting requires a non-empty `name` for every receiver.

### Default notification receiver

(12.4.0)

The default notification configuration starts with an empty receiver. Add an integration to a contact point and route alerts to it to enable delivery.

### Webhook expression types

(12.4.0)

The default webhook payload’s `valueString` includes expression type information. Check consumers that parse that field against the new format.

### OpsGenie contact points

(12.4.0-update-2)

The OpsGenie alerting integration is deprecated.

### Contact point integration types

(13.1.0)

Administrators can restrict the integration types available for alerting contact points.

### Email contact point recipients

(13.1.0)

Alerting supports restricting email contact point recipients to members of the organization.

### Contact point provenance errors

(13.2.0)

A contact point write with a provenance mismatch now returns HTTP `403`.

### Alerting OAuth2 redirects

(2026-10-grafana-grafana-release-notes)

12.4.13, 13.0.11, 13.1.8, and 13.2.4 strip sensitive headers from Alerting OAuth2 requests redirected to another host.

## Templates and notification timing

### Alert links with time ranges

(11.6.0)

Dashboard and panel URLs in notification templates include a time range, so links open with the alert's time window.

### Alert template query values

(12.0.0)

`$value` returns the query value when the rule uses a single data source.

### Notification template expansion limit

(12.1.0)

Version 12.1.7 limits the size of expanded notification templates.

### Active notification timings

(12.2.0)

A time interval cannot be deleted while it is used as an active timing.

### Shared alert timing intervals

(12.2.0-update-2)

Generated notification routes handle alert rules that use identical mute or active timing intervals.

### Alerting time intervals

(13.2.0)

The mute timings selector disables intervals that cannot be used. Deletion checks whether managed routes reference the interval.

## Notification APIs and routing

### Internal Alertmanager configuration

(12.0.0)

The internal Alertmanager configuration POST endpoint has been removed. Manual editing and restoration of the internal configuration through Settings have also been removed.

### Alertmanager request authorization

(12.0.0)

Alertmanager supports action-specific RBAC checks through the `reqAction` field.

### Receiver and template testing

(12.4.0)

The Kubernetes-style app-platform API supports receiver testing. Grant the dedicated template-testing permission to roles that need to use the template testing API.

### Legacy Alertmanager configuration routes

(13.0-upgrade)

`DELETE /api/alertmanager/grafana/config/api/v1/alerts` and `POST /api/alertmanager/grafana/config/api/v1/receivers/test` are removed. `GET /api/alertmanager/grafana/config/api/v1/alerts`, `GET /api/alertmanager/grafana/config/history`, and `POST /api/alertmanager/grafana/config/history/{id}/_activate` now require Admin access.

Migrate configuration clients to `/apis/notifications.alerting.grafana.app/v1beta1/namespaces/{namespace}/` using the relevant suffix.

- Receivers: `receivers`
- Notification policies: `routingtrees`
- Templates: `templategroups`
- Mute timings: `timeintervals`
- Inhibition rules: `inhibitionrules`
- Receiver tests: `receivers/{uid}/test`

### Alertmanager status permission

(13.0-upgrade)

Grant custom roles `alert.notifications.system-status:read` for `GET /api/alertmanager/grafana/api/v2/status`, which previously used `alert.notifications:read`. Admins receive the action through `fixed:alerting.notifications:writer` by default.

### Managed routes on alert rules

(13.0.0)

Assign managed routes through an alert rule's notification settings. The import wizard uses `notification_settings.policy` for the policy selection.

### Notification provisioning endpoints

(13.1.0)

The legacy notification provisioning endpoints are deprecated.

### Notification API migration

(13.1.0)

The migration of `notifications.alerting.grafana.app` from `v0alpha1` to `v1beta1` was reverted. A feature toggle controls the migration.

### Notification API version

(13.2.0)

The Alerting notifications API has migrated to `v1beta1`.

### Notification routing preview

(13.1.0)

Use the alert instances table to preview where notifications for an instance will be routed.

### Default notification routing tree

(13.2.0)

`default` and `user-defined` both resolve to the default routing tree. Resetting that tree preserves the provenance of other managed routes.

### Managed notification route names

(2026-10-grafana-grafana-release-notes)

13.3.0 rejects managed route names with leading or trailing whitespace.

## Alertmanager connections, import, and auto-sync

### Redis Sentinel for alerting HA

(12.1.0)

Alerting high availability supports Redis Sentinel.

### Remote Alertmanager SMTP configuration

(12.1.0)

Remote Alertmanager receives SMTP configuration for email delivery.

### External Alertmanager TLS

(12.4.0)

An external Alertmanager connection can use a client certificate for authentication and supports configurable TLS options.

### Mimir Alertmanager auto-sync

(13.1.0)

Configure Mimir Alertmanager auto-sync from the alerting settings page.

### Alertmanager import

(13.2.0)

Use the **Import** tab in Alerting settings to review a staged configuration and promote or revert it. The import wizard supports notification templates and auto-sync, and non-admins can open it while sync is inactive.

### Staged Alertmanager imports

(2026-10-grafana-grafana-release-notes)

The 13.3.0 Grafana-managed Alerting import wizard stages imports automatically and removes the import method selector. It accepts Mimir `alertmanager_config` files and locks the data source picker while an import is staged.

### External Alertmanager auto-sync

(2026-10-grafana-grafana-release-notes)

In 13.3.0, external Alertmanager auto-sync uses the Config API and retires the legacy `admin_config` path. Alerting settings show sync health, and selecting auto-sync in the import wizard leaves the Rules step available.
