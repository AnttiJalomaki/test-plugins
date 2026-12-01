# Events, Messaging, and Streaming

## AppSync Events

### AppSync Events

*Source batches: 2025-02.*

Version 2.178.0 adds L2 constructs for deploying a publish/subscribe event API and its channel namespaces.

```ts
const api = new appsync.EventApi(stack, 'Events', { apiName: 'orders' });
api.addChannelNamespace('updates');
```

### AppSync Events data sources

*Source batches: 2025-04.*

In 2.193.0, AppSync Events supports data source integrations so channel namespace handlers can call backend services.

## EventBridge Scheduler

### Schedule names from imported ARNs

*Source batches: 2026-01.*

Starting in 2.236.0, a Scheduler schedule imported by ARN exposes `scheduleName`. [#36400](https://github.com/aws/aws-cdk/issues/36400)

### Scheduled ECS tasks

*Source batches: 2025-03.*

In 2.186.0, set a Scheduler schedule's target to `new schedulerTargets.EcsRunTask(cluster, { taskDefinition })` to launch ECS tasks on the schedule.

### Stable EventBridge Scheduler constructs

*Source batches: 2025-03.*

In 2.186.0, the stable Scheduler modules are `aws-cdk-lib/aws-scheduler` and `aws-cdk-lib/aws-scheduler-targets`. Update imports from the corresponding alpha packages.

## EventBridge rules, targets, and buses

### Customer-managed keys for EventBridge archives

*Source batches: 2025-09.*

In 2.214.0, supply a customer-managed KMS key on an EventBridge `Archive` to encrypt archived events.

### EventBridge API destination IAM resources

*Source batches: 2025-07.*

In 2.205.0, use an API destination's `arnForPolicy` as the resource in custom IAM statements granting `events:InvokeApiDestination`.

### EventBridge ECS task overrides

*Source batches: 2025-02.*

In 2.179.0, EventBridge ECS task targets can set the full range of ECS task overrides, including task-level CPU and memory overrides.

### EventBridge event bus logging

*Source batches: 2025-09.*

In 2.216.0, configure logging on the EventBridge event bus to record how it processes events.

### EventBridge patterns on L1 rules

*Source batches: 2025-11.*

In 2.230.0, pass a typed L2 `EventPattern` as the `eventPattern` of an EventBridge `CfnRule`.

```ts
const pattern: events.EventPattern = { source: ['orders'], detailType: ['Order Created'] };
new events.CfnRule(stack, 'OrderRule', { eventPattern: pattern });
```

### EventBridge rule execution role

*Source batches: 2025-04.*

In 2.192.0, set `role` on an EventBridge `Rule` to supply the IAM role EventBridge uses for rule execution.

### EventBridge targets for HTTP APIs

*Source batches: 2025-04.*

In 2.188.0, an EventBridge rule can deliver events to an API Gateway v2 `HttpApi` through the `aws-events-targets` module.

### IAM roles for EventBridge SNS targets

*Source batches: 2025-05.*

In 2.199.0, opt in on an `SnsTopic` target to have EventBridge use an IAM role to publish to the topic.

### Literal strings in EventBridge matching

*Source batches: 2026-02.*

Version 2.238.0 restores support for passing raw strings to `events.Match.anyOf` in an event pattern. [#36908](https://github.com/aws/aws-cdk/issues/36908)

### PutEvents grants for service principals

*Source batches: 2025-03.*

In 2.186.0, `EventBus.grantPutEventsTo` adds feature-gated support for granting `events:PutEvents` to service principals.

## Firehose delivery streams

### CloudWatch Logs subscriptions to Firehose

*Source batches: 2025-04.*

In 2.188.0, a log group subscription filter can send log events directly to a Firehose delivery stream through the `aws-logs-destinations` module.

### Firehose delivery streams as EventBridge targets

*Source batches: 2025-11.*

In 2.222.0, the EventBridge Firehose target accepts a Firehose `IDeliveryStream`. Pass the delivery stream construct to target it from a rule. [#33798](https://github.com/aws/aws-cdk/issues/33798)

### Firehose destinations for VPC flow logs

*Source batches: 2026-02.*

In 2.238.0, an EC2 flow log can use a Firehose `IDeliveryStreamRef` as its destination. Pass the stream reference when configuring VPC flow log delivery. [#36278](https://github.com/aws/aws-cdk/issues/36278)

### Firehose dynamic partitioning

*Source batches: 2026-02.*

In 2.239.0, Firehose supports dynamic partitioning for S3 delivery. Use partition keys derived from records to route them to different S3 prefixes. [#35903](https://github.com/aws/aws-cdk/issues/35903)

### Firehose file extensions in S3

*Source batches: 2025-04.*

In 2.188.0, set the S3 delivery destination's `fileExtension`, for example `fileExtension: '.jsonl'`, to override the suffix on objects written by Firehose.

### Firehose HTTP and Datadog destinations

*Source batches: 2026-08-2.*

Starting in 2.265.0, a Firehose delivery stream can deliver records to a generic HTTP endpoint or directly to Datadog. [#33657](https://github.com/aws/aws-cdk/issues/33657)

### Firehose processors for CloudWatch Logs

*Source batches: 2025-11.*

In 2.222.0, Firehose includes processors to decompress CloudWatch Logs subscription data and extract the log messages from the decompressed records. [#33749](https://github.com/aws/aws-cdk/issues/33749)

### Firehose record format conversion for S3

*Source batches: 2025-10.*

In 2.221.0, a Firehose `DeliveryStream` can configure record format conversion on its S3 bucket destination, allowing the stream to convert records before writing them to S3.

### Firehose S3 destination time zones

*Source batches: 2025-07, 2026-08-2.*

In 2.205.0, a Firehose S3 destination can use a custom time zone for `!{timestamp:...}` expressions in its output prefixes. Set the destination time zone when partitions should follow local dates or hours.

In 2.267.0, an unsupported time zone fails synthesis with a `ValidationError`. Use `UTC` or a supported IANA identifier such as `America/New_York`. Rejected values include abbreviations such as `EST`, `Etc/UTC`, `Etc/GMT`, `Factory`, and values containing characters outside `[a-zA-Z/_]+`. [#38514](https://github.com/aws/aws-cdk/issues/38514)

### SNS subscriptions to Firehose

*Source batches: 2025-06.*

In 2.200.0, use `FirehoseSubscription` from `aws-sns-subscriptions` to deliver SNS topic messages to a Firehose delivery stream.

### Stable Firehose constructs

*Source batches: 2025-02.*

In 2.178.0, Firehose delivery stream constructs graduate to the stable `aws-cdk-lib/aws-kinesisfirehose` module.

## Kinesis, Flink, and MSK

### Flink 2.2 applications

*Source batches: 2026-09-aws-aws-cdk-release-notes.*

The Kinesis Analytics Flink construct module supports Flink 2.2 starting in 2.271.0. [#37914](https://github.com/aws/aws-cdk/issues/37914)

### Kafka 4.2 for MSK clusters

*Source batches: github-releases.*

The MSK alpha module supports Kafka 4.2 as a cluster version starting in 2.267.0-alpha.0. [#38323](https://github.com/aws/aws-cdk/issues/38323)

### Kinesis Analytics module migration

*Source batches: 2025-09.*

In 2.216.0, `KinesisAnalyticsV2` in `aws-kinesisanalytics` is deprecated. Update imports to use `aws-kinesisanalyticsv2`.

### Kinesis enhanced fan-out consumers

*Source batches: 2025-02.*

In 2.180.0, use the Kinesis `StreamConsumer` L2 to register a consumer on a data stream for enhanced fan-out.

### Kinesis shard-level metrics

*Source batches: 2025-10.*

In 2.220.0, the Kinesis stream construct supports shard-level metrics. Use them to monitor an individual shard's throughput or throttling separately from the stream totals.

### MSK Express brokers

*Source batches: 2025-11.*

In 2.222.0, CDK supports selecting Express brokers for an MSK cluster. [#34741](https://github.com/aws/aws-cdk/issues/34741)

## SNS and SQS messaging

### High-throughput FIFO topics

*Source batches: 2025-02.*

In 2.178.0, set `fifoThroughputScope: sns.FifoThroughputScope.MESSAGE_GROUP` on an SNS FIFO topic for high throughput with deduplication scoped to each message group.

### KMS key policies for S3 notifications to SNS

*Source batches: 2025-05.*

In 2.195.0, a feature flag makes CDK add a KMS key policy statement trusting the S3 service principal when an S3 event notification targets a KMS-encrypted SNS topic.

### Message groups for standard SQS targets

*Source batches: 2025-12.*

In 2.233.0, an EventBridge rule can set `messageGroupId` when targeting a standard SQS queue. This lets producers identify message groups for SQS fair queueing. [#36068](https://github.com/aws/aws-cdk/issues/36068)

```ts
rule.addTarget(new targets.SqsQueue(queue, { messageGroupId: 'tenant-a' }));
```

### Publish grants for encrypted SNS topics

*Source batches: 2025-03.*

In 2.182.0, `Topic.grantPublish(grantee)` also grants the KMS permissions required to publish when the topic is configured with a KMS key.

### SNS subscriptions to SQS in opt-in Regions

*Source batches: 2026-08-2.*

In 2.266.0, CDK uses a regionalized SNS service principal in the generated queue policy for subscriptions involving opt-in Regions. [#38339](https://github.com/aws/aws-cdk/issues/38339)
