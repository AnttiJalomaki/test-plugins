# Observability and Service Integrations

## AppConfig configuration delivery

### AppConfig configuration profile deletion protection

*Source batches: 2025-05.*

In 2.199.0, AppConfig configuration profiles can opt into the deletion protection check for the profile itself.

### AppConfig deployment-tick extensions

*Source batches: 2025-01.*

Version 2.174.0 exposes the `atDeploymentTick` action point on AppConfig L2 constructs for extension actions that run during configuration rollout.

### AppConfig environment deletion protection

*Source batches: 2025-01.*

In 2.176.0, set `deletionProtectionCheck: appconfig.DeletionProtectionCheck.APPLY` on an AppConfig `Environment` to apply the deletion protection check. Use `BYPASS` to explicitly skip the check.

### Customer-managed keys for hosted AppConfig data

*Source batches: 2025-06.*

In 2.201.0, AppConfig hosted configurations can use a customer-managed KMS key to encrypt stored configuration data.

## AppSync GraphQL metrics

### Enhanced metrics for AppSync GraphQL APIs

*Source batches: 2026-03.*

Version 2.242.0 adds `EnhancedMetricsConfigProperty` support for configuring enhanced metrics on an AppSync GraphQL API. [#35328](https://github.com/aws/aws-cdk/issues/35328)

## CloudWatch Logs

### CloudWatch log group deletion protection

*Source batches: 2026-01.*

In 2.236.0, a `LogGroup` can enable deletion protection. Disable protection before an operation that deletes the group. [#36583](https://github.com/aws/aws-cdk/issues/36583)

### CloudWatch Logs delivery class

*Source batches: 2026-09-aws-aws-cdk-release-notes.*

Starting in 2.269.0, set `logGroupClass: logs.LogGroupClass.DELIVERY` on a `logs.LogGroup` to create a delivery-class log group. [#38703](https://github.com/aws/aws-cdk/issues/38703)

### CloudWatch Logs field indexes

*Source batches: 2025-03.*

In 2.183.0, set `fieldIndexPolicies: [new logs.FieldIndexPolicy({ fields: ['requestId'] })]` on a `LogGroup` to index the `requestId` field for queries.

### CloudWatch Logs grants

*Source batches: 2026-11-aws-aws-cdk-release-notes.*

Starting in 2.276.0, `LogGroup.grant` and `LogGroup.grantRead` include the log group ARN itself in the policy resources. [#39559](https://github.com/aws/aws-cdk/issues/39559)

### CloudWatch Logs transformers

*Source batches: 2025-07.*

Version 2.207.0 adds support for attaching a transformer to a log group. Define the processors on the transformer to parse or reshape log events as they are ingested.

### Infrequent Access log groups in ADC regions

*Source batches: 2025-07.*

In 2.207.0, `LogGroup` supports `logGroupClass: logs.LogGroupClass.INFREQUENT_ACCESS` in ADC regions.

### Metric filters on transformed logs

*Source batches: 2025-10.*

In 2.220.0, a CloudWatch Logs metric filter can match the output of a log transformer. Enable filtering on transformed logs when your pattern uses fields produced by the transformer.

### Multiple aggregation stages in log queries

*Source batches: 2025-07.*

In 2.208.0, CloudWatch Logs query strings can contain more than one `stats` command. Use `stats count(*) as requests by bin(5m) | stats max(requests) as peak` to find the largest request count across five-minute bins.

### Regex on JSON log fields

*Source batches: 2025-02.*

In 2.179.0, use `logs.FilterPattern.regexValue('$.status', '=', '^4[0-9][0-9]$')` as a metric filter pattern to match three-digit HTTP 4xx codes in the JSON `status` field.

## CloudWatch metrics, alarms, and dashboards

### CloudWatch alarm mute rules

*Source batches: 2026-08-2.*

Starting in 2.264.0, CDK supports CloudWatch alarm mute rules for suppressing alarm actions during configured periods. [#37504](https://github.com/aws/aws-cdk/issues/37504)

### CloudWatch anomaly detection alarms

*Source batches: 2025-05, 2025-10.*

In 2.197.0, CloudWatch L2 constructs support anomaly detection alarms that evaluate a metric against its expected range.

Starting in 2.220.0, `AnomalyDetectionAlarm` honors the period configured on its metric. An existing alarm can begin evaluating over the configured interval after an upgrade.

### CloudWatch expression visibility

*Source batches: 2026-11-aws-aws-cdk-release-notes.*

Starting in 2.276.0, pass `visible: false` on a `MathExpression` or `SearchExpression` to hide its result in a dashboard widget. [#38774](https://github.com/aws/aws-cdk/issues/38774)

### CloudWatch graph search expressions

*Source batches: 2025-07.*

In 2.207.0, CloudWatch graph widgets can plot metric series discovered by a `SEARCH` expression. For example, `SEARCH('{AWS/Lambda,FunctionName} MetricName="Errors"', 'Sum', 300)` graphs five-minute error counts for matching Lambda functions.

### Composite alarm thresholds

*Source batches: 2026-08-2.*

Starting in 2.265.0, CloudWatch composite alarm rules support `AT_LEAST` expressions. Use a threshold to trigger the composite alarm when a minimum number of its member alarms match. [#37693](https://github.com/aws/aws-cdk/issues/37693)

### Cross-account CloudWatch dashboard widgets

*Source batches: 2025-07.*

In 2.203.0, set `accountId` on a log query or metric widget to read data from that source account. The dashboard account needs cross-account observability access to the source.

### Live data on single-value widgets

*Source batches: 2026-11-aws-aws-cdk-release-notes.*

In 2.276.0, set `liveData: true` on a CloudWatch `SingleValueWidget` to display live metric data. [#36919](https://github.com/aws/aws-cdk/issues/36919)

### Metric filter dimensions

*Source batches: 2025-06, 2025-07.*

In 2.201.0, `logs.MetricFilter.metric()` includes the filter's dimension map in the returned metric.

Starting in 2.208.0, `MetricFilter.metric()` no longer carries over the filter's dimension map. For a dimensioned metric, specify the dimensions and their concrete values on the CloudWatch metric you graph or alarm on.

### PromQL alarms

*Source batches: 2026-05.*

Starting in 2.254.0, CloudWatch provides an L2 construct for alarms that evaluate PromQL queries. [#37793](https://github.com/aws/aws-cdk/issues/37793)

### Query languages for dashboard log widgets

*Source batches: 2025-07.*

In 2.205.0, set `queryLanguage` on a `LogQueryWidget` to choose between Logs Insights QL, OpenSearch SQL, and PPL. Write the query in the selected language.

### Quoted strings in CloudWatch metric math

*Source batches: 2026-06.*

Starting in 2.258.0, CDK skips quoted strings when checking CloudWatch metric math expressions for unknown identifiers. [#37977](https://github.com/aws/aws-cdk/issues/37977)

### Transparent CloudWatch text widgets

*Source batches: 2026-11-aws-aws-cdk-release-notes.*

In 2.276.0, CloudWatch `TextWidget` backgrounds default to transparent. [#39566](https://github.com/aws/aws-cdk/issues/39566)

## MediaConnect, MediaLive, and MediaPackage

### MediaConnect deletion defaults

*Source batches: 2026-07-2.*

In 2.263.0-alpha.0, remove `removalPolicy` from `FlowProps`, `GatewayProps`, and `BridgeProps`. These resources now use CloudFormation's `Delete` default. Apply an explicit retention policy to any resource that must survive stack deletion. [#38437](https://github.com/aws/aws-cdk/issues/38437)

### MediaConnect L2 construct

*Source batches: 2026-07.*

Version 2.262.0 introduces an L2 construct for defining MediaConnect resources in CDK. [#37945](https://github.com/aws/aws-cdk/issues/37945)

### MediaLive captions for MediaPackage v2

*Source batches: 2026-11-aws-aws-cdk-release-notes.*

Starting in 2.276.0-alpha.0, the MediaLive construct supports out-of-band captions on MediaPackage v2 outputs. [#39619](https://github.com/aws/aws-cdk/issues/39619)

### MediaLive L2 construct

*Source batches: 2026-09.*

Version 2.268.0 adds a MediaLive L2 construct with integration for the MediaConnect alpha L2. [#38563](https://github.com/aws/aws-cdk/issues/38563)

### MediaPackage v2 endpoint policy ordering

*Source batches: 2026-11-aws-aws-cdk-release-notes.*

In 2.276.0-alpha.0, the MediaPackage v2 origin endpoint is created before its origin endpoint policy. [#38946](https://github.com/aws/aws-cdk/issues/38946)

### MediaPackage v2 region and name validation

*Source batches: 2026-04.*

Version 2.250.0 adds a region attribute to MediaPackage v2 resources and expands validation of their names. [#37526](https://github.com/aws/aws-cdk/issues/37526)

### Underscores in MediaConnect names

*Source batches: github-releases.*

MediaConnect alpha 2.265.0-alpha.0 accepts underscores in name validation. [#38539](https://github.com/aws/aws-cdk/issues/38539)

## SES and IoT integrations

### Automatic email validation in SES

*Source batches: 2026-05.*

Starting in 2.254.0, SES configuration sets can enable automatic email validation. [#36679](https://github.com/aws/aws-cdk/issues/36679)

### Batching IoT HTTP actions

*Source batches: 2026-01.*

In 2.235.0, set `enableBatchConfig: true` on an IoT `HttpAction` to enable batching. Omitting the option now synthesizes batching as explicitly disabled. [#36642](https://github.com/aws/aws-cdk/issues/36642)

### SES configuration-set event destinations

*Source batches: 2025-02.*

In 2.180.0, an SES configuration set can publish sending events to the default EventBridge event bus or to a Firehose delivery stream.

### SES custom tracking HTTPS policy

*Source batches: 2025-05.*

In 2.196.0, an SES configuration set can set an HTTPS policy for the custom domain used for open and click tracking.

## Synthetics canaries

### Canary updates gated by a dry run

*Source batches: 2025-06.*

In 2.201.0, set `dryRunAndUpdate: true` on a Synthetics canary to test the proposed configuration with a dry run before applying the update.

### Root-level Synthetics canary scripts

*Source batches: 2025-10.*

In 2.220.0, canaries using the Puppeteer runtime version 11 or later can place the handler script at the root of the code asset.

### Synthetics browser runtimes

*Source batches: 2025-01.*

Version 2.177.0 adds `synthetics.Runtime.SYNTHETICS_NODEJS_PLAYWRIGHT_1_0` and `synthetics.Runtime.SYNTHETICS_PYTHON_SELENIUM_4_1` for canary scripts.

### Synthetics canary browser selection

*Source batches: 2025-09.*

In 2.215.0, specify the browser type in the canary configuration when deploying browser-based checks.

### Synthetics canary environment encryption

*Source batches: 2026-09-aws-aws-cdk-release-notes.*

Starting in 2.272.0, pass a KMS key as `environmentEncryption` on a `Canary` to encrypt its environment variables. [#38750](https://github.com/aws/aws-cdk/issues/38750)

### Synthetics canary groups

*Source batches: 2026-04.*

Starting in 2.251.0, use Synthetics canary groups to organize related canaries together. [#35689](https://github.com/aws/aws-cdk/issues/35689)

### Synthetics canary tag replication

*Source batches: 2025-07.*

In 2.205.0, set `replicateTags: true` on a Synthetics `Canary` to copy its tags to the Lambda function that runs it.

### Synthetics cleanup on deletion

*Source batches: 2025-01.*

In 2.177.0, set `cleanup: synthetics.Cleanup.LAMBDA` on a canary to clean up its provisioned Lambda function and layers when deleting the canary.

### Synthetics Playwright 2.0

*Source batches: 2025-06.*

Version 2.201.0 adds `synthetics.Runtime.SYNTHETICS_NODEJS_PLAYWRIGHT_2_0` for canary scripts.

### Synthetics Playwright runtimes

*Source batches: 2026-05.*

Starting in 2.253.0, set a canary's runtime to `synthetics.Runtime.SYNTHETICS_NODEJS_PLAYWRIGHT_5_1` or `synthetics.Runtime.SYNTHETICS_NODEJS_PLAYWRIGHT_6_0`. [#37665](https://github.com/aws/aws-cdk/issues/37665)

### Synthetics Python runtimes

*Source batches: 2025-05.*

Version 2.196.0 adds Python canary runtimes 5.0 and 5.1.

### Synthetics runtime options

*Source batches: 2026-01.*

Version 2.234.0 adds the Puppeteer 12.0 and 13.0 canary runtimes. Version 2.235.0 adds `syn-nodejs-3.0` and the Playwright 4.0 and 5.0 canary runtimes. [#36562](https://github.com/aws/aws-cdk/issues/36562) [#36652](https://github.com/aws/aws-cdk/issues/36652) [#36590](https://github.com/aws/aws-cdk/issues/36590)
