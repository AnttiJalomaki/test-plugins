# Storage and Databases

## Backup plans and recovery points

### Backup recovery point indexing

*Source batches: 2026-08-2.*

Starting in 2.267.0, use `BackupPlanRule.indexActions` to configure indexing for recovery points created by the rule. [#34051](https://github.com/aws/aws-cdk/issues/34051)

### Backup schedule time zones

*Source batches: 2025-07.*

In 2.203.0, a Backup plan rule supports `ScheduleExpressionTimezone` to evaluate its schedule in a named time zone such as `America/New_York`.

### Tokenized Backup durations

*Source batches: 2026-07.*

Starting in 2.262.0, Backup lifecycle and vault lock settings accept durations backed by unresolved tokens. [#38264](https://github.com/aws/aws-cdk/issues/38264)

## DocumentDB and Redshift

### DocumentDB instance maintenance windows

*Source batches: 2026-07-2.*

In 2.263.0, `DatabaseCluster` supports maintenance windows for its database instances. Configure instance maintenance separately from the cluster maintenance window. [#38315](https://github.com/aws/aws-cdk/issues/38315)

### DocumentDB Serverless clusters

*Source batches: 2025-09.*

In 2.218.0, CDK can provision DocumentDB Serverless clusters for workloads that need database capacity to scale with demand.

### DocumentDB-managed passwords

*Source batches: 2026-08-2.*

Starting in 2.265.0, a DocumentDB cluster can have the service manage its master password in Secrets Manager. [#35711](https://github.com/aws/aws-cdk/issues/35711)

### Redshift audit log destinations

*Source batches: 2026-10-aws-aws-cdk-release-notes.*

In 2.273.0-alpha.0, migrate from `ClusterProps.loggingProperties` and `LoggingProperties` to `logging`. For S3, use `logging: redshift.ClusterLogging.s3({ bucket, keyPrefix: 'audit' })`. For CloudWatch, use `logging: redshift.ClusterLogging.cloudWatch({ logExports })` with the audit log types to export. [#36410](https://github.com/aws/aws-cdk/issues/36410)

### Redshift identifier and literal handling

*Source batches: 2026-07-2, 2026-10-aws-aws-cdk-release-notes, 2026-11-aws-aws-cdk-release-notes.*

In 2.262.0-alpha.0, the Redshift constructs quote identifiers and escape special characters in string literals when generating SQL. [#38269](https://github.com/aws/aws-cdk/issues/38269)

Version 2.274.0-alpha.0 preserves literal backslashes in Redshift user passwords and comments. [#39306](https://github.com/aws/aws-cdk/issues/39306)

In 2.276.0-alpha.0, `Table` interprets dotted `tableName` values such as `'analytics.orders'` and `'warehouse.analytics.orders'` as qualified names for every table operation. If a release from 2.262.0 onward created a table as the single identifier `"analytics.orders"` in the default schema, subsequent updates and `RemovalPolicy.DESTROY` target the qualified name after the upgrade. Empty name components fail synthesis, and a rename must preserve the qualifier. [2.276.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.276.0)

### Redshift PUBLIC user and grants

*Source batches: 2026-10-aws-aws-cdk-release-notes.*

Starting in 2.273.0-alpha.0, Redshift rejects any ASCII case variant of `PUBLIC` when you create a user or grant table privileges to an imported user. Existing `PUBLIC` grants persist, and attempts to narrow them are rejected. Migrate to an ordinary user name to manage narrower grants. [#38935](https://github.com/aws/aws-cdk/issues/38935)

## DynamoDB tables, replicas, and grants

### Compound DynamoDB secondary-index keys

*Source batches: 2025-11.*

In 2.226.0, a DynamoDB global secondary index can use multiple attributes for its partition key or sort key. Define the attributes as separate components of the index key. [Change](https://github.com/aws/aws-cdk/commit/046b06d049641f7dd6b0f3fb20b7f8efcde750bf)

### Cross-account DynamoDB global tables

*Source batches: 2026-02.*

Starting with 2.239.0, CDK supports DynamoDB global-table replication across accounts. Replicas of a global table can be owned by different accounts. [#36895](https://github.com/aws/aws-cdk/issues/36895)

### DynamoDB Contributor Insights modes

*Source batches: 2025-08.*

In 2.213.0, choose a `ContributorInsightsMode` for DynamoDB Contributor Insights. Use `THROTTLED_KEYS` to track throttled keys or `ACCESSED_AND_THROTTLED_KEYS` to track both accessed and throttled keys.

### DynamoDB grants and indexes added later

*Source batches: 2026-03.*

Starting in 2.243.0, applicable DynamoDB resource-policy grants include index ARNs even when the indexes are added after the grant call. [#37213](https://github.com/aws/aws-cdk/issues/37213)

### DynamoDB point-in-time recovery settings

*Source batches: 2025-02.*

In 2.178.0, `pointInTimeRecoverySpecification` replaces the deprecated `pointInTimeRecovery` Boolean. Set `pointInTimeRecoverySpecification: { pointInTimeRecoveryEnabled: true, recoveryPeriodInDays: 7 }` to enable recovery with a seven-day window.

### DynamoDB replica encryption key references

*Source batches: 2025-09.*

In 2.217.0, the `TableV2` replica encryption configuration returns to using the KMS key ARN in the synthesized template.

### DynamoDB stream resource policies

*Source batches: 2026-05.*

Starting in 2.254.0, CDK can attach a resource policy to a DynamoDB stream to control access to that stream. [#37254](https://github.com/aws/aws-cdk/issues/37254)

### DynamoDB TableV2 data grants

*Source batches: 2026-08-2.*

In 2.267.0, applicable `TableV2.grants.*Data` grants include index resources, so the permissions also cover operations against indexes. [#37892](https://github.com/aws/aws-cdk/issues/37892)

### Retaining DynamoDB Table replicas

*Source batches: 2025-03.*

In 2.187.0, `RemovalPolicy.RETAIN` on a legacy `dynamodb.Table` also retains its replica tables.

### Strong consistency for DynamoDB global tables

*Source batches: 2025-08.*

In 2.211.0, `TableV2` supports multi-Region strong consistency. Set `multiRegionConsistency: dynamodb.MultiRegionConsistency.STRONG` when creating a global table that needs strongly consistent reads across its replica Regions.

### Tokenized ARNs for DynamoDB replicas

*Source batches: 2026-08-2.*

Starting in 2.267.0, `TableV2MultiAccountReplica` accepts imported tables whose ARNs are unresolved tokens. [#38365](https://github.com/aws/aws-cdk/issues/38365)

### Unsupported DynamoDB service-principal grants

*Source batches: 2026-03.*

Starting in 2.246.0, a DynamoDB grant throws when its grantee is an unsupported `ServicePrincipal`. [#37335](https://github.com/aws/aws-cdk/issues/37335)

## Glue catalogs, tables, and connections

### Glue catalog interfaces

*Source batches: 2026-08-2.*

In 2.264.0-alpha.0, Glue adds a `Catalog` L2 and removes `catalogArn` and `catalogId` from `IDatabase`. Read those identifiers from the `ICatalog` instead. [#38443](https://github.com/aws/aws-cdk/issues/38443)

### Glue connection network placement

*Source batches: 2026-08-2, 2026-09-aws-aws-cdk-release-notes.*

Starting in 2.267.0-alpha.0, configure subnet selection directly on a Glue `Connection` that runs in a VPC. [#38561](https://github.com/aws/aws-cdk/issues/38561)

In 2.269.0-alpha.0, replace `ConnectionOptions.subnet`, `vpc`, and `vpcSubnets` with `network: ConnectionNetwork.subnet(subnet)` or use the `ConnectionNetwork.vpc(...)` factory to select placement within a VPC. [#38729](https://github.com/aws/aws-cdk/issues/38729)

### Glue connection secrets

*Source batches: 2026-08-2.*

Glue alpha starts warning about plaintext secrets in 2.265.0-alpha.0. In 2.267.0-alpha.0, `Connection` accepts a typed secret input for credentials. [#38538](https://github.com/aws/aws-cdk/issues/38538) [#38585](https://github.com/aws/aws-cdk/issues/38585)

### Glue Data Quality rules and target tables

*Source batches: 2026-08-2, 2026-09.*

In 2.266.0-alpha.0, replace `DataQualityRulesetProps.rulesetDqdl` with a typed `dqdl` value, for example `dqdl: Dqdl.fromString('Rules = [RowCount > 0]')`. [#38587](https://github.com/aws/aws-cdk/issues/38587)

In 2.268.0-alpha.0, set `DataQualityRulesetProps.rulesetName` explicitly, for example `rulesetName: 'orders-quality'`. The L2 removes `clientToken`. Use `CfnDataQualityRuleset` for request-level idempotency. [2.268.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.268.0)

In 2.268.0-alpha.0, replace direct construction of `DataQualityTargetTable` with `fromTable` for a table reference or `DataQualityTargetTable.fromTableName(database, tableName)` for a table name. `IDatabase` now extends `IDatabaseRef`. [#38730](https://github.com/aws/aws-cdk/issues/38730)

```ts
const targetTable = DataQualityTargetTable.fromTable(database, table);
```

### Glue database retention default

*Source batches: 2026-08-2.*

In 2.265.0-alpha.0, Glue `Database` defaults to `RETAIN`, including for existing constructs when you upgrade. Set your intended removal policy explicitly if the database should be deleted with the stack. [#38535](https://github.com/aws/aws-cdk/issues/38535)

### Glue DATE partition projection

*Source batches: 2026-02, github-releases, 2026-09-aws-aws-cdk-release-notes.*

In 2.238.0, configure partition projection through typed Glue table settings so Athena can derive partition values from the table's projection rules. [#35660](https://github.com/aws/aws-cdk/issues/35660)

Starting in 2.267.0-alpha.0, Glue checks at synthesis that a `DATE` partition projection specifies an interval when one is required. [#38594](https://github.com/aws/aws-cdk/issues/38594)

In 2.269.0-alpha.0, put the DATE projection interval under `step: { interval, intervalUnit }` in place of top-level fields. The variant fields `integerRange`, `dateRange`, `interval`, `digits`, `format`, `intervalUnit`, and `values` become internal to `PartitionProjectionConfiguration`. [#38726](https://github.com/aws/aws-cdk/issues/38726)

### Stable Glue constructs

*Source batches: 2026-09-aws-aws-cdk-release-notes.*

Starting in 2.270.0, import the Glue L2 constructs from `aws-cdk-lib/aws-glue` when migrating from `@aws-cdk/aws-glue-alpha`. [#38799](https://github.com/aws/aws-cdk/issues/38799)

## Glue jobs and workflows

### Glue 6.0 jobs

*Source batches: 2026-09-aws-aws-cdk-release-notes.*

Starting in 2.272.0, Glue job constructs can select Glue 6.0. [#38632](https://github.com/aws/aws-cdk/issues/38632)

### Glue Flex job version default

*Source batches: 2026-08-2.*

In 2.265.0-alpha.0, `PySparkFlexEtlJob` and `ScalaSparkFlexEtlJob` default to `GlueVersion.V5_0`. Set `glueVersion: GlueVersion.V3_0` to keep the previous version. [#38543](https://github.com/aws/aws-cdk/issues/38543)

### Glue job default arguments

*Source batches: 2026-09-aws-aws-cdk-release-notes.*

Starting in 2.269.0-alpha.0, Glue jobs throw a `ValidationError` at synthesis if `defaultArguments` contains a construct-managed or Glue-reserved key, even when the construct would leave that argument unset. For example, replace `defaultArguments: { '--enable-continuous-cloudwatch-log': 'false' }` with `continuousLogging: { enabled: false }`. [#38480](https://github.com/aws/aws-cdk/issues/38480)

- Construct-managed keys include `--enable-continuous-cloudwatch-log`, `--continuous-log-logGroup`, `--continuous-log-logStreamPrefix`, `--continuous-log-conversionPattern`, `--enable-continuous-log-filter`, `--enable-metrics`, `--enable-observability-metrics`, `--enable-spark-ui`, `--spark-event-logs-path`, `--job-language`, `--class`, `--extra-jars`, `--user-jars-first`, `--extra-py-files`, `--extra-files`, and `library-set`. [2.269.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.269.0)
- Glue-reserved keys are `--debug`, `--mode`, `--JOB_NAME`, and `--endpoint`. Other arguments such as `--enable-glue-datacatalog` can still go in `defaultArguments`. [2.269.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.269.0)

If you subclass `Job`, replace `checkNoReservedArgs` with `setManagedArgument(key, value?)` to register managed keys and `mergeDefaultArguments(defaultArguments?)` to validate and combine them. [#38480](https://github.com/aws/aws-cdk/issues/38480)

### Glue job retries with run queuing

*Source batches: github-releases.*

Glue alpha 2.266.0-alpha.0 warns when a job sets `maxRetries` with job run queuing enabled. [#38575](https://github.com/aws/aws-cdk/issues/38575)

### Glue job worker settings

*Source batches: 2026-08-2.*

In 2.266.0-alpha.0, Spark jobs require `workerConfiguration: { workerType, numberOfWorkers }` in place of the two top-level properties. Size `PythonShellJob` with `maxCapacity`, and omit `workerType` on `RayJob`, which uses `Z.2X`. [#38576](https://github.com/aws/aws-cdk/issues/38576)

### Glue Spark metrics and format types

*Source batches: 2026-08-2.*

In 2.266.0-alpha.0, remove `enableMetrics` from `SparkJobProps` since the property had no effect. `OutputFormat.AVRO` and `OutputFormat.ORC` now have the output format type, so update any assignments that rely on them having the input format type in a jsii language. [#38593](https://github.com/aws/aws-cdk/issues/38593)

### Glue workflow triggers

*Source batches: 2026-09-aws-aws-cdk-release-notes.*

In 2.269.0-alpha.0, build trigger actions and predicates with `Action.job(job)`, `Action.crawler(crawler)`, `Condition.job(...)`, or `Condition.crawler(...)`. Pass an `IJobRef` or `ICrawlerRef` as appropriate. `IJob` now extends `IJobRef`, and `CfnCrawler.fromCrawlerName(...)` supplies a crawler reference by name. [#38579](https://github.com/aws/aws-cdk/issues/38579)

Replace `addDailyScheduledTrigger`, `addWeeklyScheduledTrigger`, and `addCustomScheduledTrigger` with `addScheduledTrigger(id, { schedule, ... })`. Set `schedule` with `TriggerSchedule.daily()`, `TriggerSchedule.weekly()`, or `TriggerSchedule.cron(...)`. Change `addNotifyEventTrigger` to `addEventTrigger` and `NotifyEventTriggerOptions` to `EventTriggerOptions`. All trigger creation methods now return `ITriggerRef`. [#38579](https://github.com/aws/aws-cdk/issues/38579)

## Glue security and table storage

### Glue grants on shared S3 buckets

*Source batches: github-releases.*

Starting in 2.265.0-alpha.0, an `S3Table` warns when its grant covers a shared bucket, where the permissions can extend to data outside the table. [#38542](https://github.com/aws/aws-cdk/issues/38542)

### Glue S3 table storage, encryption, and types

*Source batches: 2026-08-2, 2026-09, github-releases.*

In 2.267.0-alpha.0, migrate `Table` to `S3Table` and replace `bucket`, `encryption`, and `encryptionKey` props with `storage: S3TableStorage.managedBucket(S3TableEncryption.kms())` or `storage: S3TableStorage.fromBucket(bucket)`, plus `clientSideEncryption: TableClientSideEncryption.kms()` if needed. Read the keys through `clientSideEncryptionKey` and `bucket.encryptionKey` for client-side and server-side encryption, respectively. [#38591](https://github.com/aws/aws-cdk/issues/38591)

In 2.268.0-alpha.0, `S3Table.clientSideEncryptionKey` exposes a `kms.IKeyRef` in place of `kms.IKey`. [#38725](https://github.com/aws/aws-cdk/issues/38725)

Glue alpha 2.267.0-alpha.0 removes the `TableProps` type and `TableEncryption` enum. Update explicit type annotations and imports when upgrading. [#38591](https://github.com/aws/aws-cdk/issues/38591)

### Glue schema and storage parameter types

*Source batches: 2026-08-2.*

In 2.267.0-alpha.0, replace structural schema `Type` literals with `Schema` factories or `Schema.custom(...)`. Pass a string value to `StorageParameter.custom(key, value)` and a `kms.IKey` to `StorageParameter.writeKmsKeyId`. [#38592](https://github.com/aws/aws-cdk/issues/38592)

### Glue security configuration encryption

*Source batches: 2026-08-2.*

In 2.266.0-alpha.0, configure `s3Encryption` with `S3Encryption.s3Managed()` or `S3Encryption.kms()`, `cloudWatchEncryption` with `CloudWatchEncryption.kms()`, and `jobBookmarksEncryption` with `JobBookmarksEncryption.clientSideKms()`. The KMS factories accept an optional key, and the `CloudWatchEncryptionMode` and `JobBookmarksEncryptionMode` enums are removed. [#38586](https://github.com/aws/aws-cdk/issues/38586)

### Glue table encrypted-data declaration

*Source batches: 2026-08-2.*

In 2.266.0-alpha.0, use the typed `hasEncryptedData` property to declare that a table's data is encrypted. Supplying a conflicting or tokenized `has_encrypted_data` through `parameters` now throws. [#38511](https://github.com/aws/aws-cdk/issues/38511)

### Key rotation for Glue security configurations

*Source batches: github-releases.*

Starting in 2.264.0-alpha.0, Glue enables rotation on KMS keys it creates for security configuration encryption. [#38512](https://github.com/aws/aws-cdk/issues/38512)

## OpenSearch domains

### Cross-account KMS keys for OpenSearch

*Source batches: 2026-01.*

Starting in 2.235.0, the OpenSearch domain construct uses the KMS key ARN for encryption at rest. This lets the domain identify a key imported from another account. [#36020](https://github.com/aws/aws-cdk/issues/36020)

### Latest OpenSearch service software on blue/green deployments

*Source batches: 2026-10-aws-aws-cdk-release-notes.*

In 2.273.0, set `useLatestServiceSoftwareForBlueGreen: true` on an OpenSearch domain to use the latest service software during blue/green deployments. [#38499](https://github.com/aws/aws-cdk/issues/38499)

### OpenSearch automatic software updates

*Source batches: 2026-03.*

Starting in 2.242.0, `enableAutoSoftwareUpdate: false` on an OpenSearch domain is reflected in the synthesized CloudFormation template. [#37152](https://github.com/aws/aws-cdk/issues/37152)

### OpenSearch domain node options

*Source batches: 2025-03.*

In 2.182.0, `Domain` exposes `capacity.nodeOptions` for configuring specialized nodes such as dedicated coordinator nodes.

### OpenSearch gp3 throughput

*Source batches: 2026-07.*

Starting in 2.262.0, CDK accepts throughput values of up to 2,000 MiB/s for gp3 EBS volumes on OpenSearch domains. [#38001](https://github.com/aws/aws-cdk/issues/38001)

### OpenSearch instance-local storage

*Source batches: 2025-01, 2025-10, 2026-02.*

In 2.174.0, domains with I4I or R7GD nodes can set `ebs: { enabled: false }` to use instance-local storage.

In 2.221.0, OpenSearch domain validation accepts I8G nodes with EBS disabled. Set `ebs: { enabled: false }` to use the nodes' local storage.

In 2.237.0, OpenSearch supports OI2 instances with local NVMe storage. Set `ebs: { enabled: false }` on the domain to use the local disks. [#36700](https://github.com/aws/aws-cdk/issues/36700)

### OpenSearch TLS default

*Source batches: 2025-06.*

Starting in 2.201.0, OpenSearch `Domain` defaults to TLS 1.2 when `tlsSecurityPolicy` is omitted.

### S3 Vectors engine for OpenSearch

*Source batches: 2026-03.*

Starting in 2.242.0, CDK supports selecting S3 Vectors as the vector engine for OpenSearch. [#36382](https://github.com/aws/aws-cdk/issues/36382)

## RDS and Aurora

### Additional RDS log exports

*Source batches: 2025-11.*

In 2.227.0, RDS supports the `instance` and `iam-db-auth-error` CloudWatch Logs export types. Include the supported export names for your engine in `cloudwatchLogsExports`. [#35058](https://github.com/aws/aws-cdk/issues/35058)

### Aurora instance availability zones

*Source batches: 2025-03.*

In 2.184.0, you can select the Availability Zone for individual Aurora instances. For example, pass `rds.ClusterInstance.provisioned('writer', { availabilityZone: 'us-east-1a' })` as the cluster's `writer`.

### Aurora MySQL engine versions

*Source batches: 2025-05.*

Version 2.196.0 adds Aurora MySQL `2.11.6`, `2.12.5`, and `3.04.4` to the engine-version catalog.

### Aurora Serverless v2 auto-pause

*Source batches: 2025-06.*

In 2.201.0, set `serverlessV2MinCapacity: 0` on an Aurora `DatabaseCluster` with a supported engine version and a Serverless v2 instance. Set `serverlessV2AutoPauseDuration: Duration.minutes(10)` to pause after ten minutes of inactivity.

### Default authentication scheme for RDS Proxy

*Source batches: 2026-01.*

In 2.235.0, configure the default authentication scheme on `DatabaseProxy` to use IAM authentication from client to proxy and from proxy to database. [#35635](https://github.com/aws/aws-cdk/issues/35635)

### Explicitly disabling RDS Performance Insights

*Source batches: 2026-03.*

Starting in 2.245.0, `enablePerformanceInsights: false` is honored when other Performance Insights properties are present. [#37287](https://github.com/aws/aws-cdk/issues/37287)

### Named RDS option groups

*Source batches: 2026-01.*

In 2.234.0, you can supply an explicit name when creating an RDS `OptionGroup` with the L2 construct. [#36319](https://github.com/aws/aws-cdk/issues/36319)

### RDS changes during the maintenance window

*Source batches: 2025-02.*

In 2.181.0, set `applyImmediately: false` on the RDS construct to schedule eligible modifications for the next maintenance window.

### RDS cluster automated backup retention

*Source batches: 2025-09.*

In 2.214.0, configure an RDS database cluster to retain its automated backups after the cluster is deleted.

### RDS cluster replication source

*Source batches: 2025-03.*

In 2.182.0, create an RDS `DatabaseCluster` as a read replica by setting `replicationSourceIdentifier` to the source ARN, for example `replicationSourceIdentifier: sourceCluster.clusterArn`.

### RDS cluster scalability property

*Source batches: 2025-01.*

In 2.176.0, use `clusterScalabilityType` on `DatabaseCluster` in place of the misspelled `clusterScailabilityType`.

### RDS Database Insights

*Source batches: 2025-02, 2025-07.*

In 2.179.0, set `databaseInsightsMode: rds.DatabaseInsightsMode.ADVANCED` on an Aurora cluster for Advanced Database Insights. Enable Performance Insights and set its retention to 15 months.

Version 2.207.0 extends `databaseInsightsMode` to RDS `DatabaseInstance` constructs. Set it to `rds.DatabaseInsightsMode.ADVANCED` when configuring the instance for Advanced Database Insights.

### RDS engine lifecycle support

*Source batches: 2025-04, 2025-07.*

In 2.188.0, the `engineLifecycleSupport` setting lets RDS users control enrollment in Extended Support for eligible engines.

Version 2.203.0 extends `engineLifecycleSupport` to standalone `DatabaseInstance` constructs.

### RDS instance lookup and security groups

*Source batches: 2025-04, 2025-08.*

In 2.190.0, use `rds.DatabaseInstance.fromLookup()` to resolve an existing instance in the target environment at synthesis time.

Starting in 2.209.0, `rds.DatabaseInstance.fromLookup()` resolves the instance's VPC security groups for use through the imported instance's `connections`.

### RDS instance restores from cluster snapshots

*Source batches: 2025-06.*

In 2.201.0, pass `clusterSnapshotIdentifier` to `rds.DatabaseInstanceFromSnapshot` to restore an instance from an RDS Multi-AZ DB cluster snapshot. Supply the cluster snapshot ID in place of `snapshotIdentifier`.

### RDS PostgreSQL Extended Support build

*Source batches: 2025-01.*

Version 2.174.0 adds support for the PostgreSQL 11 Extended Support build `11.22-rds.20241121`. Use the full version string to select the build.

### RDS proxy endpoints

*Source batches: 2025-09.*

In 2.215.0, use the `DatabaseProxyEndpoint` L2 construct to provision an additional endpoint for an RDS database proxy.

### RDS-managed master passwords

*Source batches: 2026-07.*

Starting in 2.261.0, RDS cluster and instance constructs support the native Secrets Manager integration. Use it to have RDS manage the master password in Secrets Manager. [#35734](https://github.com/aws/aws-cdk/issues/35734)

### Standalone RDS parameter groups

*Source batches: 2026-03.*

Starting in 2.244.0, an RDS `ParameterGroup` can create a standalone resource without a database construct binding to it in the same app. [#37165](https://github.com/aws/aws-cdk/issues/37165)

### Tokenized Aurora Serverless v2 capacity

*Source batches: 2026-08-2.*

Starting in 2.267.0, Aurora Serverless v2 capacity settings accept unresolved tokens, such as values from CloudFormation parameters. [#38044](https://github.com/aws/aws-cdk/issues/38044)

## S3 Tables

### KMS encryption for S3 table buckets

*Source batches: 2025-05.*

In 2.196.0, the `TableBucket` L2 can configure KMS encryption for an S3 table bucket.

### Optional S3 table bucket names

*Source batches: 2026-09-aws-aws-cdk-release-notes.*

Starting in 2.271.0, omit `tableBucketName` on `TableBucket` when your application can use an automatically assigned bucket name. [#37749](https://github.com/aws/aws-cdk/issues/37749)

### S3 table and namespace constructs

*Source batches: 2025-08.*

Version 2.209.0 adds `Namespace` and `Table` L2 constructs for S3 Tables. Define the namespace in a table bucket and place the table in that namespace.

### S3 Tables L2 constructs

*Source batches: 2025-04.*

Version 2.189.0 adds L2 constructs for S3 Tables, including table buckets for managed Iceberg storage.

### S3 Tables storage classes

*Source batches: 2026-08-2.*

Starting in 2.267.0-alpha.0, the S3 Tables alpha module supports storage class configuration. [#37339](https://github.com/aws/aws-cdk/issues/37339)

## S3 buckets, replication, and encryption

### Attribute-based access control for S3 buckets

*Source batches: 2026-03.*

Version 2.241.0 adds S3 bucket support for attribute-based access control. Enable it when bucket tags need to participate in access decisions. [#36229](https://github.com/aws/aws-cdk/issues/36229)

### Blocked S3 encryption types

*Source batches: 2026-03.*

Starting in 2.245.0, set `blockedEncryptionTypes` on an S3 `Bucket` to prevent use of specified encryption types on that bucket. [#37047](https://github.com/aws/aws-cdk/issues/37047)

### S3 block public access defaults

*Source batches: 2025-05.*

In 2.196.0, the S3 public access feature flag makes a bucket block all public access by default when `blockPublicAccess` is omitted.

### S3 bucket encryption mode

*Source batches: 2026-11-aws-aws-cdk-release-notes.*

Starting in 2.277.0, S3 bucket constructs expose their encryption mode for code that inspects bucket configuration. [#38312](https://github.com/aws/aws-cdk/issues/38312)

### S3 bucket prefix and namespace

*Source batches: 2026-05.*

Starting in 2.256.0, set `bucketNamePrefix` to provide a name prefix and `bucketNamespace` to select the namespace on an S3 `Bucket`. [#37386](https://github.com/aws/aws-cdk/issues/37386)

### S3 object replication

*Source batches: 2025-01, 2025-04, 2026-09-aws-aws-cdk-release-notes.*

In 2.177.0, define object replication on an S3 L2 source bucket through `replicationRules`. Both source and destination need versioning enabled.

```ts
import * as s3 from 'aws-cdk-lib/aws-s3';

const destination = new s3.Bucket(stack, 'Replica', { versioned: true });
new s3.Bucket(stack, 'Source', {
  versioned: true,
  replicationRules: [{ destination }],
});
```

In 2.190.0, set the source bucket's `replicationRole` to use an existing IAM role for object replication.

Starting in 2.270.0, a `Bucket` replication rule can enable replication metrics independently of S3 Replication Time Control. [#35929](https://github.com/aws/aws-cdk/issues/35929)

### S3 permissions for CloudTrail organization trails

*Source batches: 2025-12.*

In 2.233.0, CDK omits the generated S3 bucket permission for an organization trail when `orgId` is unset. Supply the organization ID if you rely on the construct to add that log-delivery permission. [#30778](https://github.com/aws/aws-cdk/issues/30778)

## S3 deployments and source data

### Empty files in S3 deployments

*Source batches: 2025-10.*

In 2.221.0, `s3deploy.Source.data('marker.txt', '')` can be used as a bucket deployment source to write a zero-byte object.

### Multiple security groups for bucket deployments

*Source batches: 2025-11.*

In 2.223.0, supply `securityGroups: [deploymentGroup, endpointAccessGroup]` alongside `vpc` in `BucketDeploymentProps` to attach multiple security groups to the deployment function.

### Opt-in escaping for deployed JSON

*Source batches: 2025-04.*

In 2.190.0, pass `{ escape: true }` as the third argument to `Source.jsonData('settings.json', settings, { escape: true })` to keep the previous automatic escaping of special characters.

### Resolved lists in deployed JSON

*Source batches: 2025-08.*

In 2.212.0, `Source.jsonData()` resolves list tokens when rendering the deployed JSON. For example, `s3deploy.Source.jsonData('settings.json', { subnetIds: subnetIdsParameter.valueAsList })` writes the resolved values of a `CommaDelimitedList` parameter as a JSON array.

### S3 bucket deployment handler sizing and architecture

*Source batches: 2026-08-2, 2026-09.*

In 2.267.0, the `BucketDeployment` handler defaults to 1,024 MB of memory, up from 128 MB. Set `memoryLimit: 128` to keep the previous sizing. [#35501](https://github.com/aws/aws-cdk/issues/35501)

In 2.268.0, the `BucketDeployment` handler switches to ARM64 (Graviton). [#37174](https://github.com/aws/aws-cdk/issues/37174)

### S3 bucket deployment object versions

*Source batches: 2026-09-aws-aws-cdk-release-notes.*

In 2.269.0, `BucketDeployment` exposes the S3 version IDs of deployed objects so downstream resources can refer to a specific deployed revision. [#38766](https://github.com/aws/aws-cdk/issues/38766)

### S3 deployment source keys

*Source batches: 2026-10-aws-aws-cdk-release-notes.*

Starting in 2.273.0, `s3deploy.Source.data(objectKey, data)` confines file writes to the deployment staging directory. Use an object key that resolves within that directory. [#38921](https://github.com/aws/aws-cdk/issues/38921)
