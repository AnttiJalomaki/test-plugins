# Observability, operations, and configuration

[Skill index](../SKILL.md)

## AppConfig

### AppConfig configuration profile deletion protection

In 2.199.0, AppConfig configuration profiles can opt into the deletion protection check for the profile itself.

### AppConfig deployment-tick extensions

Version 2.174.0 exposes the `atDeploymentTick` action point on AppConfig L2 constructs for extension actions that run during configuration rollout.

### AppConfig environment deletion protection

In 2.176.0, set `deletionProtectionCheck: appconfig.DeletionProtectionCheck.APPLY` on an AppConfig `Environment` to apply the deletion protection check. Use `BYPASS` to explicitly skip the check.

### Customer-managed keys for hosted AppConfig data

In 2.201.0, AppConfig hosted configurations can use a customer-managed KMS key to encrypt stored configuration data.

## Backup and CloudTrail

### Backup recovery point indexing

Starting in 2.267.0, use `BackupPlanRule.indexActions` to configure indexing for recovery points created by the rule. [#34051](https://github.com/aws/aws-cdk/issues/34051)

### Backup schedule time zones

In 2.203.0, a Backup plan rule supports `ScheduleExpressionTimezone` to evaluate its schedule in a named time zone such as `America/New_York`.

### S3 permissions for CloudTrail organization trails

In 2.233.0, CDK omits the generated S3 bucket permission for an organization trail when `orgId` is unset. Supply the organization ID if you rely on the construct to add that log-delivery permission. [#30778](https://github.com/aws/aws-cdk/issues/30778)

### Tokenized Backup durations

Starting in 2.262.0, Backup lifecycle and vault lock settings accept durations backed by unresolved tokens. [#38264](https://github.com/aws/aws-cdk/issues/38264)

## CloudWatch Logs ingestion and queries

### CloudWatch log group deletion protection

In 2.236.0, a `LogGroup` can enable deletion protection. Disable protection before an operation that deletes the group. [#36583](https://github.com/aws/aws-cdk/issues/36583)

### CloudWatch Logs delivery class

Starting in 2.269.0, set `logGroupClass: logs.LogGroupClass.DELIVERY` on a `logs.LogGroup` to create a delivery-class log group. [#38703](https://github.com/aws/aws-cdk/issues/38703)

### CloudWatch Logs field indexes

In 2.183.0, set `fieldIndexPolicies: [new logs.FieldIndexPolicy({ fields: ['requestId'] })]` on a `LogGroup` to index the `requestId` field for queries.

### CloudWatch Logs grants

Starting in 2.276.0, `LogGroup.grant` and `LogGroup.grantRead` include the log group ARN itself in the policy resources. [#39559](https://github.com/aws/aws-cdk/issues/39559)

### CloudWatch Logs subscriptions to Firehose

In 2.188.0, a log group subscription filter can send log events directly to a Firehose delivery stream through the `aws-logs-destinations` module.

### CloudWatch Logs target input type

Starting in 2.251.0, `LogGroupTargetInput` extends `RuleTargetInput`. It can be passed where `RuleTargetInput` is expected in jsii languages. [#37451](https://github.com/aws/aws-cdk/issues/37451)

### CloudWatch Logs transformers

Version 2.207.0 adds support for attaching a transformer to a log group. Define the processors on the transformer to parse or reshape log events as they are ingested.

### Infrequent Access log groups in ADC regions

In 2.207.0, `LogGroup` supports `logGroupClass: logs.LogGroupClass.INFREQUENT_ACCESS` in ADC regions.

### Metric filters on transformed logs

In 2.220.0, a CloudWatch Logs metric filter can match the output of a log transformer. Enable filtering on transformed logs when your pattern uses fields produced by the transformer.

### Multiple aggregation stages in log queries

In 2.208.0, CloudWatch Logs query strings can contain more than one `stats` command. Use `stats count(*) as requests by bin(5m) | stats max(requests) as peak` to find the largest request count across five-minute bins.

## CloudWatch metrics, alarms, and dashboards

### CloudWatch alarm mute rules

Starting in 2.264.0, CDK supports CloudWatch alarm mute rules for suppressing alarm actions during configured periods. [#37504](https://github.com/aws/aws-cdk/issues/37504)

### CloudWatch anomaly detection alarms and periods

In 2.197.0, CloudWatch L2 constructs support anomaly detection alarms that evaluate a metric against its expected range.

Starting in 2.220.0, `AnomalyDetectionAlarm` honors the period configured on its metric. An existing alarm can begin evaluating over the configured interval after an upgrade.

### CloudWatch expression visibility

Starting in 2.276.0, pass `visible: false` on a `MathExpression` or `SearchExpression` to hide its result in a dashboard widget. [#38774](https://github.com/aws/aws-cdk/issues/38774)

### CloudWatch graph search expressions

In 2.207.0, CloudWatch graph widgets can plot metric series discovered by a `SEARCH` expression. For example, `SEARCH('{AWS/Lambda,FunctionName} MetricName="Errors"', 'Sum', 300)` graphs five-minute error counts for matching Lambda functions.

### CloudWatch metric-filter dimensions and their reversion

In 2.201.0, `logs.MetricFilter.metric()` includes the filter's dimension map in the returned metric.

Starting in 2.208.0, `MetricFilter.metric()` no longer carries over the filter's dimension map. For a dimensioned metric, specify the dimensions and their concrete values on the CloudWatch metric you graph or alarm on.

### CloudWatch widget interface assignability

Starting in 2.265.0, concrete CloudWatch widgets can be assigned directly to `IWidget` variables and collections. [#37695](https://github.com/aws/aws-cdk/issues/37695)

### Composite alarm thresholds

Starting in 2.265.0, CloudWatch composite alarm rules support `AT_LEAST` expressions. Use a threshold to trigger the composite alarm when a minimum number of its member alarms match. [#37693](https://github.com/aws/aws-cdk/issues/37693)

### Cross-account CloudWatch dashboard widgets

In 2.203.0, set `accountId` on a log query or metric widget to read data from that source account. The dashboard account needs cross-account observability access to the source.

### Live data on single-value widgets

In 2.276.0, set `liveData: true` on a CloudWatch `SingleValueWidget` to display live metric data. [#36919](https://github.com/aws/aws-cdk/issues/36919)

### PromQL alarms

Starting in 2.254.0, CloudWatch provides an L2 construct for alarms that evaluate PromQL queries. [#37793](https://github.com/aws/aws-cdk/issues/37793)

### Query languages for dashboard log widgets

In 2.205.0, set `queryLanguage` on a `LogQueryWidget` to choose between Logs Insights QL, OpenSearch SQL, and PPL. Write the query in the selected language.

### Quoted strings in CloudWatch metric math

Starting in 2.258.0, CDK skips quoted strings when checking CloudWatch metric math expressions for unknown identifiers. [#37977](https://github.com/aws/aws-cdk/issues/37977)

### Regex on JSON log fields

In 2.179.0, use `logs.FilterPattern.regexValue('$.status', '=', '^4[0-9][0-9]$')` as a metric filter pattern to match three-digit HTTP 4xx codes in the JSON `status` field.

### Target tracking with cross-environment metrics

Starting in 2.273.0, Application Auto Scaling target tracking preserves the custom CloudWatch metric's account and Region. [#36503](https://github.com/aws/aws-cdk/issues/36503)

### Transparent CloudWatch text widgets

In 2.276.0, CloudWatch `TextWidget` backgrounds default to transparent. [#39566](https://github.com/aws/aws-cdk/issues/39566)

## Custom resources

### Async custom-resource provider logging

Starting in 2.206.0, framework logging for asynchronous custom-resource providers is disabled by default. Set `disableWaiterStateMachineLogging: false` on the provider to enable logging for its waiter state machine.

### CloudFormation custom-resource timeout

In 2.174.0, set `serviceTimeout: Duration.seconds(90)` on a `CustomResource` to configure how long CloudFormation waits for its response. The Lambda handler timeout is configured separately.

### Custom resource handler log redaction

Starting in 2.276.0, custom resource handlers redact sensitive properties from their logs. [#39541](https://github.com/aws/aws-cdk/issues/39541)

### External IDs in SDK custom resources

In 2.225.0, configure an external ID on an `AwsCustomResource` SDK call when the assumed role's trust policy requires `sts:ExternalId`. [#35252](https://github.com/aws/aws-cdk/issues/35252)

### Generated custom-resource Node.js defaults

In 2.178.0, generated custom-resource handlers in the China and GovCloud regions default to Node.js 20.

In 2.197.0, generated custom-resource handlers default to Node.js 22 in commercial, China, and GovCloud regions.

### Python 3.13 custom-resource handlers

In 2.215.0, CDK-provided custom-resource handlers that use Python move to Python 3.13.

## Synthetics canaries

### Canary updates gated by a dry run

In 2.201.0, set `dryRunAndUpdate: true` on a Synthetics canary to test the proposed configuration with a dry run before applying the update.

### Root-level Synthetics canary scripts

In 2.220.0, canaries using the Puppeteer runtime version 11 or later can place the handler script at the root of the code asset.

### Synthetics browser runtime choices

Version 2.177.0 adds `synthetics.Runtime.SYNTHETICS_NODEJS_PLAYWRIGHT_1_0` and `synthetics.Runtime.SYNTHETICS_PYTHON_SELENIUM_4_1` for canary scripts.

Version 2.196.0 adds Python canary runtimes 5.0 and 5.1.

Version 2.201.0 adds `synthetics.Runtime.SYNTHETICS_NODEJS_PLAYWRIGHT_2_0` for canary scripts.

Version 2.234.0 adds the Puppeteer 12.0 and 13.0 canary runtimes. Version 2.235.0 adds `syn-nodejs-3.0` and the Playwright 4.0 and 5.0 canary runtimes. [#36562](https://github.com/aws/aws-cdk/issues/36562) [#36652](https://github.com/aws/aws-cdk/issues/36652) [#36590](https://github.com/aws/aws-cdk/issues/36590)

Starting in 2.253.0, set a canary's runtime to `synthetics.Runtime.SYNTHETICS_NODEJS_PLAYWRIGHT_5_1` or `synthetics.Runtime.SYNTHETICS_NODEJS_PLAYWRIGHT_6_0`. [#37665](https://github.com/aws/aws-cdk/issues/37665)

### Synthetics canary browser selection

In 2.215.0, specify the browser type in the canary configuration when deploying browser-based checks.

### Synthetics canary environment encryption

Starting in 2.272.0, pass a KMS key as `environmentEncryption` on a `Canary` to encrypt its environment variables. [#38750](https://github.com/aws/aws-cdk/issues/38750)

### Synthetics canary groups

Starting in 2.251.0, use Synthetics canary groups to organize related canaries together. [#35689](https://github.com/aws/aws-cdk/issues/35689)

### Synthetics canary tag replication

In 2.205.0, set `replicateTags: true` on a Synthetics `Canary` to copy its tags to the Lambda function that runs it.

### Synthetics cleanup on deletion

In 2.177.0, set `cleanup: synthetics.Cleanup.LAMBDA` on a canary to clean up its provisioned Lambda function and layers when deleting the canary.

## Batch attribution

Source batches: `2025-01`, `2025-02`, `2025-03`, `2025-04`, `2025-05`, `2025-06`, `2025-07`, `2025-09`, `2025-10`, `2025-11`, `2025-12`, `2026-01`, `2026-04`, `2026-05`, `2026-06`, `2026-07`, `2026-08`, `2026-08-2`, `2026-09-aws-aws-cdk-release-notes`, `2026-10-aws-aws-cdk-release-notes`, `2026-11-aws-aws-cdk-release-notes`.
