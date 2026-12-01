# Events, messaging, and workflows

[Skill index](../SKILL.md)

## EventBridge and Scheduler

### Customer-managed keys for EventBridge archives

In 2.214.0, supply a customer-managed KMS key on an EventBridge `Archive` to encrypt archived events.

### EventBridge API destination IAM resources

In 2.205.0, use an API destination's `arnForPolicy` as the resource in custom IAM statements granting `events:InvokeApiDestination`.

### EventBridge ECS task overrides

In 2.179.0, EventBridge ECS task targets can set the full range of ECS task overrides, including task-level CPU and memory overrides.

### EventBridge event bus logging

In 2.216.0, configure logging on the EventBridge event bus to record how it processes events.

### EventBridge patterns on L1 rules

In 2.230.0, pass a typed L2 `EventPattern` as the `eventPattern` of an EventBridge `CfnRule`.

```ts
const pattern: events.EventPattern = { source: ['orders'], detailType: ['Order Created'] };
new events.CfnRule(stack, 'OrderRule', { eventPattern: pattern });
```

### EventBridge PutEvents from HTTP APIs

In 2.235.0, the API Gateway v2 integrations module supports `PutEvents` for EventBridge. Use the integration on an HTTP API route to publish events directly to an event bus. [#35766](https://github.com/aws/aws-cdk/issues/35766)

### EventBridge rule execution role

In 2.192.0, set `role` on an EventBridge `Rule` to supply the IAM role EventBridge uses for rule execution.

### EventBridge targets for HTTP APIs

In 2.188.0, an EventBridge rule can deliver events to an API Gateway v2 `HttpApi` through the `aws-events-targets` module.

### Firehose delivery streams as EventBridge targets

In 2.222.0, the EventBridge Firehose target accepts a Firehose `IDeliveryStream`. Pass the delivery stream construct to target it from a rule. [#33798](https://github.com/aws/aws-cdk/issues/33798)

### IAM roles for EventBridge SNS targets

In 2.199.0, opt in on an `SnsTopic` target to have EventBridge use an IAM role to publish to the topic.

### Literal strings in EventBridge matching

Version 2.238.0 restores support for passing raw strings to `events.Match.anyOf` in an event pattern. [#36908](https://github.com/aws/aws-cdk/issues/36908)

### Message groups for standard SQS targets

In 2.233.0, an EventBridge rule can set `messageGroupId` when targeting a standard SQS queue. This lets producers identify message groups for SQS fair queueing. [#36068](https://github.com/aws/aws-cdk/issues/36068)

```ts
rule.addTarget(new targets.SqsQueue(queue, { messageGroupId: 'tenant-a' }));
```

### PutEvents grants for service principals

In 2.186.0, `EventBus.grantPutEventsTo` adds feature-gated support for granting `events:PutEvents` to service principals.

### Schedule names from imported ARNs

Starting in 2.236.0, a Scheduler schedule imported by ARN exposes `scheduleName`. [#36400](https://github.com/aws/aws-cdk/issues/36400)

### Scheduled ECS tasks

In 2.186.0, set a Scheduler schedule's target to `new schedulerTargets.EcsRunTask(cluster, { taskDefinition })` to launch ECS tasks on the schedule.

### Stable EventBridge Scheduler constructs

In 2.186.0, the stable Scheduler modules are `aws-cdk-lib/aws-scheduler` and `aws-cdk-lib/aws-scheduler-targets`. Update imports from the corresponding alpha packages.

## Firehose and streaming analytics

### Firehose destinations for VPC flow logs

In 2.238.0, an EC2 flow log can use a Firehose `IDeliveryStreamRef` as its destination. Pass the stream reference when configuring VPC flow log delivery. [#36278](https://github.com/aws/aws-cdk/issues/36278)

### Firehose dynamic partitioning

In 2.239.0, Firehose supports dynamic partitioning for S3 delivery. Use partition keys derived from records to route them to different S3 prefixes. [#35903](https://github.com/aws/aws-cdk/issues/35903)

### Firehose file extensions in S3

In 2.188.0, set the S3 delivery destination's `fileExtension`, for example `fileExtension: '.jsonl'`, to override the suffix on objects written by Firehose.

### Firehose HTTP and Datadog destinations

Starting in 2.265.0, a Firehose delivery stream can deliver records to a generic HTTP endpoint or directly to Datadog. [#33657](https://github.com/aws/aws-cdk/issues/33657)

### Firehose processors for CloudWatch Logs

In 2.222.0, Firehose includes processors to decompress CloudWatch Logs subscription data and extract the log messages from the decompressed records. [#33749](https://github.com/aws/aws-cdk/issues/33749)

### Firehose record format conversion for S3

In 2.221.0, a Firehose `DeliveryStream` can configure record format conversion on its S3 bucket destination, allowing the stream to convert records before writing them to S3.

### Firehose S3 destination time zones

In 2.205.0, a Firehose S3 destination can use a custom time zone for `!{timestamp:...}` expressions in its output prefixes. Set the destination time zone when partitions should follow local dates or hours.

In 2.267.0, an unsupported time zone fails synthesis with a `ValidationError`. Use `UTC` or a supported IANA identifier such as `America/New_York`. Rejected values include abbreviations such as `EST`, `Etc/UTC`, `Etc/GMT`, `Factory`, and values containing characters outside `[a-zA-Z/_]+`. [#38514](https://github.com/aws/aws-cdk/issues/38514)

### Flink 2.2 applications

The Kinesis Analytics Flink construct module supports Flink 2.2 starting in 2.271.0. [#37914](https://github.com/aws/aws-cdk/issues/37914)

### Kinesis Analytics module migration

In 2.216.0, `KinesisAnalyticsV2` in `aws-kinesisanalytics` is deprecated. Update imports to use `aws-kinesisanalyticsv2`.

### Kinesis enhanced fan-out consumers

In 2.180.0, use the Kinesis `StreamConsumer` L2 to register a consumer on a data stream for enhanced fan-out.

### Kinesis shard-level metrics

In 2.220.0, the Kinesis stream construct supports shard-level metrics. Use them to monitor an individual shard's throughput or throttling separately from the stream totals.

### Stable Firehose constructs

In 2.178.0, Firehose delivery stream constructs graduate to the stable `aws-cdk-lib/aws-kinesisfirehose` module.

## IoT actions

### Batching IoT HTTP actions

In 2.235.0, set `enableBatchConfig: true` on an IoT `HttpAction` to enable batching. Omitting the option now synthesizes batching as explicitly disabled. [#36642](https://github.com/aws/aws-cdk/issues/36642)

## SNS and SES

### Automatic email validation in SES

Starting in 2.254.0, SES configuration sets can enable automatic email validation. [#36679](https://github.com/aws/aws-cdk/issues/36679)

### High-throughput FIFO topics

In 2.178.0, set `fifoThroughputScope: sns.FifoThroughputScope.MESSAGE_GROUP` on an SNS FIFO topic for high throughput with deduplication scoped to each message group.

### Publish grants for encrypted SNS topics

In 2.182.0, `Topic.grantPublish(grantee)` also grants the KMS permissions required to publish when the topic is configured with a KMS key.

### SES configuration-set event destinations

In 2.180.0, an SES configuration set can publish sending events to the default EventBridge event bus or to a Firehose delivery stream.

### SES custom tracking HTTPS policy

In 2.196.0, an SES configuration set can set an HTTPS policy for the custom domain used for open and click tracking.

### SNS subscriptions to Firehose

In 2.200.0, use `FirehoseSubscription` from `aws-sns-subscriptions` to deliver SNS topic messages to a Firehose delivery stream.

### SNS subscriptions to SQS in opt-in Regions

In 2.266.0, CDK uses a regionalized SNS service principal in the generated queue policy for subscriptions involving opt-in Regions. [#38339](https://github.com/aws/aws-cdk/issues/38339)

## Step Functions expressions and task integrations

### Bedrock model customization jobs in Step Functions

Version 2.199.0 adds a Step Functions task integration for `createModelCustomizationJob`, so a workflow can start a Bedrock model customization job.

### Capacity provider strategies for Step Functions ECS tasks

In 2.234.0, `EcsRunTask` supports a capacity provider strategy for Fargate and EC2 launches. On Fargate, for example, use the strategy to weight `FARGATE` and `FARGATE_SPOT` capacity. [#35465](https://github.com/aws/aws-cdk/issues/35465)

### Cross-Region Step Functions endpoints from state input

Starting in 2.251.0, CDK warns at synthesis if `CallAwsServiceCrossRegion` obtains its endpoint from state input. [#37646](https://github.com/aws/aws-cdk/issues/37646)

### Custom CSV delimiters for Distributed Map

In 2.181.0, pass a delimiter such as `csvDelimiter: sfn.CsvDelimiter.TAB` to `S3CsvItemReader` to read a delimited file from S3.

### Dedicated Lambda functions for EvaluateExpression tasks

In 2.275.0, CDK synthesizes a dedicated Lambda function for each Step Functions `EvaluateExpression` task. Review the synthesized Lambda resource changes when upgrading a stack with multiple expression tasks. [#39436](https://github.com/aws/aws-cdk/issues/39436)

### Default Step Functions role trust

In 2.274.0, CDK adds confused-deputy protection to the trust policy for automatically created `StateMachine` execution roles. [#37688](https://github.com/aws/aws-cdk/issues/37688)

### Distributed Map execution and redrive permissions

In 2.215.0, CDK corrects the generated state machine permissions for running and redriving a `DistributedMap`, including when the map is defined only inside a nested state graph.

### Distributed Map result export

In 2.190.0, a Distributed Map's `ResultWriter` accepts a `WriterConfig` to control how execution results are written.

### Dynamic Batch job queue ARNs

In 2.185.0, `BatchSubmitJob.jobQueueArn` accepts runtime expressions. Use `sfn.JsonPath.stringAt('$.queueArn')` with `BatchSubmitJob.jsonPath()` or `'{% $states.input.queueArn %}'` with `BatchSubmitJob.jsonata()`.

### Dynamic Distributed Map result buckets

In 2.196.0, a Distributed Map result writer can resolve its destination bucket at execution time from a JSONPath or JSONata expression.

### EMR instance fleet allocation priorities

Starting in 2.253.0, the Step Functions EMR cluster creation task supports instance fleet allocation that takes instance type priorities into account. [#35731](https://github.com/aws/aws-cdk/issues/35731)

### EMR root volumes and managed scaling in Step Functions

In 2.216.0, `EmrCreateClusterOptions` accepts `ebsRootVolumeIops` and `ebsRootVolumeThroughput` for the root EBS volume, along with `managedScalingPolicy` to configure scaling when the task creates the cluster.

### EvaluateExpression runtime architecture

In 2.224.0, `EvaluateExpression` can select the architecture of its backing Lambda function, for example `architecture: lambda.Architecture.ARM_64`. [#35468](https://github.com/aws/aws-cdk/issues/35468)

### Intrinsic Step Functions API endpoints

In 2.221.0, opt in to the feature flag for intrinsic functions in a Step Functions task's `apiEndpoint` to supply a computed endpoint. [CDK #32139](https://github.com/aws/aws-cdk/issues/32139)

### JSONata for API Gateway REST task paths

Starting in 2.264.0, `CallApiGatewayRestApiEndpoint` accepts a JSONata expression in `apiPath`, allowing an execution to compute the REST path from state input. [#37738](https://github.com/aws/aws-cdk/issues/37738)

### JSONata Map concurrency

In 2.235.0, `Map.jsonata()` can compute `maxConcurrency` at execution time. For a state that receives an array, the expression can use its length. [#36462](https://github.com/aws/aws-cdk/issues/36462)

```ts
sfn.Map.jsonata(stack, 'MapItems', {
  maxConcurrency: '{% $count($states.input) > 10 ? 5 : 1 %}',
}).itemProcessor(sfn.Pass.jsonata(stack, 'ProcessItem'));
```

### JSONata Map item selectors

In 2.201.0, a JSONata Map can compute the input to each iteration with `jsonataItemSelector`. For an input array, this selector wraps each element in an object.

```ts
sfn.Map.jsonata(stack, 'MapItems', {
  jsonataItemSelector: '{% {"value": $states.context.Map.Item.Value} %}',
}).itemProcessor(sfn.Pass.jsonata(stack, 'ProcessItem'));
```

### JSONPath parameters for Parallel states

In 2.196.0, a JSONPath `Parallel` state accepts `parameters` to shape the input passed to its branches. For example, `parameters: { 'orderId.$': '$.orderId' }` passes each branch an object containing `orderId` from the state input.

### Multiline JSONata expressions

In 2.229.0, Step Functions constructs accept multiline JSONata expressions inside the `{% %}` delimiters. [#35985](https://github.com/aws/aws-cdk/issues/35985)

### Node.js 22 for expression evaluation

In 2.215.0, Step Functions `EvaluateExpression` can use the Node.js 22 Lambda runtime.

### Step Functions error responses through API Gateway

Version 2.212.0 fixes the JSON emitted for Step Functions integration errors. These responses can now reach clients without a secondary HTTP 500 caused by malformed JSON.

### Step Functions JSONata and variables

In 2.178.0, use a state's `.jsonata()` factory to set `assign` and `outputs` with JSONata expressions inside `{% %}`. Later states can read assigned variables by name, such as `$orderId`.

```ts
const rememberOrder = sfn.Pass.jsonata(stack, 'RememberOrder', {
  assign: { orderId: '{% $states.input.orderId %}' },
  outputs: '{% $states.input %}',
});
```

## Batch attribution

Source batches: `2025-02`, `2025-03`, `2025-04`, `2025-05`, `2025-06`, `2025-07`, `2025-08`, `2025-09`, `2025-10`, `2025-11`, `2025-12`, `2026-01`, `2026-02`, `2026-04`, `2026-05`, `2026-08-2`, `2026-09-aws-aws-cdk-release-notes`, `2026-10-aws-aws-cdk-release-notes`.
