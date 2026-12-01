# Data, marketplace, and customer-facing services

## MSK

### MSK authorizer log delivery (2026-08)

MSK clusters can deliver authorizer logs alongside broker logs to the configured logging destinations.

### MSK Connect connector restarts (2026-08-3)

Use `RestartConnector` on a newly created connector to restart all tasks or only failed tasks while preserving configuration and committed offsets. Pass the returned connector operation ARN to `DescribeConnectorOperation` to track the asynchronous restart.

### MSK Connect pause and configuration updates (2026-10-aws-aws-sdk-js-v3-release-notes)

Use `PauseConnector` and `ResumeConnector` to suspend and resume processing while keeping configuration and committed offsets. `UpdateConnector` can change the custom plugin and worker configuration, with rollback if the connector or tasks fail their health checks.

Each call returns an operation ARN for `DescribeConnectorOperation`.

### MSK Express Iceberg and S3 delivery (2026-07-2)

MSK Express can continuously materialize Kafka topics as Iceberg tables in S3 Tables. Express brokers also support delivery to general-purpose S3 buckets.

### MSK Replicator external Kafka OAuth (2026-08-2)

Configure OAuth authentication when replicating from an external Kafka cluster. This is supported in Regions where MSK Express brokers are available.

### MSK Replicator mutual TLS (2026-06)

MSK Replicator supports mutual TLS when connecting to an external Apache Kafka source cluster for replication to MSK Express brokers.

## Glue, Lake Formation, and DataZone

### DataZone cascading domain deletion (2026-08-2)

Pass `cascadeDelete: true` to `DeleteDomain` to recursively delete projects, environments, subscriptions, and their underlying resources before removing the domain. Poll `GetDomain` for `deleteProgress` and `failureReasons`.

### DataZone multi-file notebook import (2026-10-aws-aws-sdk-js-v3-release-notes)

Pass an ordered list of S3 objects in the `s3Files` source for `StartNotebookImport`. The import creates one cell per file and accepts a notebook `type` of `"DATA"` or `"SQL"`.

### DataZone Snowflake connections (2026-06)

`CreateConnection` accepts `SNOWFLAKE` connections for metadata and lineage retrieval. Supply connection details, a Secrets Manager secret, an Athena spill bucket, and a Snowflake identity mapping through `snowflakeProperties`.

### DataZone subscription grant asset scope (2026-08)

`GetSubscriptionGrant` returns the materialized asset scope name for mapping Lake Formation data cell filters or Redshift views to a subscription grant.

### Glue catalog metadata export (2026-08)

Use `PutDataCatalogExportConfiguration` to export Glue Data Catalog metadata to system tables stored in S3 Tables.

### Glue Data Catalog asset metadata (2026-06)

Use `UpdateAsset` to set the business name and description of an existing Data Catalog asset.

### Glue Data Quality and REST connector controls (2026-07-2)

Use `ObservationScope` and `ObservationMode` for anomaly detection and `BatchGetDataQualityRulesetEvaluationRun` to fetch multiple evaluation runs. Evaluation results can go to Data Catalog tables, recommendation runs can use custom log group paths, and the REST connector supports filtering, partitioning, and VPC connectivity.

### Glue glossary terms on iterable items (2026-08)

Glue supports assigning glossary terms to individual items in iterable metadata forms, including table columns.

### Glue lineage, system tables, and catalog discovery (2026-11-aws-aws-sdk-js-v3-release-notes-2)

Glue supports data lineage and management of operational system tables for Glue ETL. The Data Catalog adds auto-discovery APIs and can synchronize federated catalog metadata through the configured connection.

### Glue Spark job version upgrades (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Set `GlueVersion: "Auto"` to enable Spark ETL job auto-upgrades. Read `AutoVersionStatus` in `GetJob`, and use `StartJobUpgradeAnalysis` to approve or decline an upgrade. Inspect or stop the analysis with `GetJobUpgradeAnalysis` or `StopJobUpgradeAnalysis`.

### Lake Formation permissions for Glue functions (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Use the `UserDefinedFunction` and `AnyResource` resource types and the `EXECUTE` permission to govern Glue user-defined functions. Retrieve runtime credentials and session context with `GetTemporaryGlueFunctionCredentials` and `GetGlueFunctionSessionContext`.

## Connect, customer profiles, and AppIntegrations

### AppIntegrations application associations (2026-09)

Use the force option on `DeleteApplication` to delete an application with existing associations. Handle `ConflictException` from `UpdateApplication` when an update conflicts with the application's current state.

### AppIntegrations Connect JWT authentication (2026-10-aws-aws-sdk-js-v3-release-notes)

Set the Connect JWT authentication type in `AuthConfig` to authenticate agent-to-agent server applications with tokens issued by Connect. Set `AudienceOverride` when the application requires a different audience.

### Connect agent-to-agent registration and access (2026-09-aws-aws-sdk-js-v3-release-notes)

Register an A2A server with API-key authentication through the AppIntegrations `ApplicationType` and `AuthConfig` fields. On the Connect side, set `AllowedAIAgents` when creating or updating a security profile and inspect the associated agents with `ListSecurityProfileAIAgents`.

### Connect assistant chats and WebRTC (2026-08)

Use `StartAssistantContact` to begin a chat handled by an AI agent. `StartWebRTCContact` accepts `SegmentAttributes` and now returns `AccessDeniedException` when access is denied.

### Connect chat startup (2026-09-aws-aws-sdk-js-v3-release-notes)

Pass `ConnectionTypes` and `ChatStreamingConfiguration` to `StartChatContact` to request connection details and streaming in the same call. The response adds `ConnectionCredentials`, `Websocket`, and `StreamingId`.

### Connect contact-data deletion (2026-07)

Use `DeleteContactData` to remove a customer endpoint, additional email recipients, or an email subject from a contact record.

### Connect cross-region contact routing (2026-08-3)

Call `GetCrossRegionRouting` and `UpdateCrossRegionRouting` to inspect and configure contact routing between linked Global Resiliency instances. Both Regions can remain active.

### Connect custom metrics (2026-08)

Connect adds seven APIs for managing custom metrics. A custom metric can apply thresholds, filters, and calculations to built-in measurements for analytics dashboards.

### Connect email attachment limit (2026-07-2)

Connect accepts up to 50 attachments per email, with a 20 MB limit per attachment and a 25 MB limit for the full email.

### Connect evaluation forms in Malay (2026-08)

Select Malay when configuring AI to automatically fill out Connect evaluation forms.

### Connect extraction definitions (2026-08)

Connect adds create, describe, update, delete, and list APIs for extraction definitions. Rules support new after-contact-work event sources and an Extract Information action.

### Connect Health input validation (2026-06)

Connect Health accepts Unicode characters and Markdown table syntax in inputs covered by the expanded validation.

### Connect imported call analytics (2026-06)

The Connect client adds `CreateAttachedFile` and `StartContactConversationalAnalyticsJob` for importing call recordings and running conversational analytics on them.

### Connect inline attachment URLs (2026-10-aws-aws-sdk-js-v3-release-notes)

Pass `UrlContentDisposition: "INLINE"` to Connect `GetAttachedFile` or Connect Participant `GetAttachment` to request a presigned URL that renders the attachment in the browser. The default is `"ATTACHMENT"`.

### Connect outbound web notification caller restriction (2026-07)

`SendOutboundWebNotification` delivers web notifications to chat widget sessions. Only the Connect Outbound Campaigns service principal can call it.

### Connect real-time extraction results (2026-08-2)

Read the `ExtractedInformation` segment from Contact Lens `ListRealtimeContactAnalysisSegments` or Connect `ListRealtimeContactAnalysisSegmentsV2`.

### Connect replica aliases (2026-09-aws-aws-sdk-js-v3-release-notes)

`ReplicateInstance` allows `replicaAlias` to be omitted when onboarding a Global Resiliency instance with Global routing. Supply a custom alias when onboarding without Global routing.

### Connect rule tags and pre-evaluation filters (2026-09)

Set tags when calling `CreateRule`. The Rule model adds `PreEvaluationFilters` to the create, update, describe, and search operations.

### Connect task template reassignment (2026-08)

Call `UpdateContactTaskTemplate` to reassign the template for an in-progress task contact.

### Connect web notification campaign requests (2026-06)

`PutProfileOutboundRequest` supports creating outbound requests for web notification campaigns.

### Customer Profiles predictive intent (2026-11-aws-aws-sdk-js-v3-release-notes-2)

The Customer Profiles client supports `PredictiveIntent` for web session summaries, price sensitivity, upgrade or upsell propensity, and last search intent.

### Customer Profiles recommendation diversity and rollback (2026-07)

Set `recommenderConfig.diversityConfig` to diversify recommendations. Recommender model versioning supports rolling back to an earlier trained model.

### Customer Profiles segment membership events (2026-08-3)

Use the segment membership event APIs to export segment membership events to a Kinesis data stream for downstream processing.

## Marketplace, billing, licensing, and support

### AppMonetization client (2026-11-aws-aws-sdk-js-v3-release-notes-2)

Use `@aws-sdk/client-appmonetization` to configure pricing plans and usage metrics, record usage, check entitlements, and manage subscriptions and checkout.

### Billing credits and preferences (2026-07)

The Billing client supports retrieving account credit details and monthly allocations, redeeming promotional codes, and configuring credit sharing and billing preferences.

### Enterprise Support billing APIs (2026-07-2)

Get Enterprise Support billing data through `GetEnterpriseSupportChargeSummary`, `GetEnterpriseSupportContractDetails`, and `ListEnterpriseSupportLinkedAccountCharges`.

### Invoicing procurement portal activation (2026-07-2)

Use `SendProcurementPortalValidation` to send a one-time passcode to the portal and `VerifyProcurementPortalValidation` to activate its procurement preferences.

### License entitlement usage reset (2026-07-2)

`CreateLicenseVersion` resets the license's entitlement usage counts to zero only when you pass `ResetUsage: true`.

### License Manager user subscription expiration (2026-08-2)

`ListProductSubscriptions` now returns license expiry information.

### Marketplace Catalog offer filters (2026-07-2)

`ListEntities` accepts `TargetAgreementId`, `TargetAgreementIntent`, and `CreatedBySource` filters for the `Offer` entity type.

### Marketplace Catalog reseller-role filtering (2026-07)

`ListEntities` accepts a `ResellerRole` filter for `ResaleAuthorization` entities.

### Marketplace Catalog validation assessments (2026-08)

Use `ListAssessments` to discover assessment resources and `DescribeAssessment` to read the validation issues found on a Marketplace resource.

### Marketplace Discovery signing and responses (2026-09-aws-aws-sdk-js-v3-release-notes)

Marketplace Discovery supports SigV4a request signing and localized responses. Fulfillment details now include AMI architecture, EBS volume and security group information, SaaS quick-launch status, and SageMaker input and output MIME types.

### Marketplace metering window (2026-07)

`BatchMeterUsage` accepts records up to 24 hours after the metered event, up from 6 hours. The separate 6-hour grace period at the end of a billing cycle still applies.

### Marketplace net payment terms (2026-08)

Read the `netPaymentTerm` variant in `GetAgreementTerms` accepted terms or `GetOfferTerms` offer terms. Its `paymentDuePeriod` is an ISO 8601 duration such as `P30D` for payment 30 days after invoicing.

### Marketplace private-offer renewals (2026-09)

For offers with pre-authorized renewals, `GetOfferTerms` returns `renewalTerm`, including `maxRenewals`, `lockoutPeriod`, `adjustmentDeadline`, a fixed or ranged `priceIncrease`, and payment schedules in `termTemplates`. Private-offer agreements report their renewal status and any reason a renewal is unavailable, and `SearchAgreements` gains filters.

### Marketplace SaaS metering identifiers (2026-07-2)

For new SaaS integrations, `ResolveCustomer` omits `CustomerIdentifier`. Use `CustomerAWSAccountId` and `LicenseArn` in `BatchMeterUsage` for these integrations.

### Partner Central Marketplace associations (2026-06)

Use `AwsMarketplaceSolutions` and `AwsMarketplaceProducts` with `Associate` and `Disassociate` to link listings to opportunities. `GetOpportunity` returns these associations, and `ListSolutions` adds `AwsMarketplaceSolutionArn`.

### Partner Central revenue measurement client (2026-07)

Use `@aws-sdk/client-partnercentral-revenue-measurement` to manage and track revenue attributions and Marketplace revenue-share allocations.

### Partner Central software revenue details (2026-08-3)

The Partner Central Selling client supports adding software revenue details to an opportunity summary for the PARC program.

### Pricing Plan Manager subscription approval defaults (2026-08-2)

For `CreateSubscription`, the approval mode defaults to `MANUAL` for paid subscriptions and `IMMEDIATE` for `FREE` tier subscriptions.

### Support case attachment limits (2026-08-3)

In US East, US West, and Europe (Ireland), Support accepts up to 10 attachments per case correspondence, at up to 150 MB each.

## Media and communications

### Chime SDK Voice proxy deprecations (2026-07-2)

`CreateProxySession`, `DeleteProxySession`, `GetProxySession`, `ListProxySessions`, and `UpdateProxySession` are deprecated, as are `PutVoiceConnectorProxy`, `DeleteVoiceConnectorProxy`, and `GetVoiceConnectorProxy`.

### Elemental Inference fixture data (2026-08)

Use `SearchFixtures` and `DataSourceConfiguration` to map fixture event data to clipping outputs.

### Elemental Inference fixture lookup and feed roles (2026-08-2)

Call `GetFixture` with a fixture ID to retrieve its details. `CreateFeed`, `GetFeed`, and `UpdateFeed` now return the access role ARN.

### IVS post-roll ad configuration (2026-07)

IVS ad configuration resources accept a `postRollConfiguration` object for ads that run after playback.

### MediaConnect router recovery latency (2026-08)

Configure the internal recovery latency between MediaConnect Router Inputs and Outputs to tune the trade-off between stream recovery and end-to-end delay.

### MediaConvert output controls (2026-07)

MediaConvert supports normalizing output durations to integer seconds and disabling explicit weighted prediction.

### MediaConvert output settings (2026-09)

MediaConvert supports AAC passthrough, HLS cue marker passthrough through `ManifestCues`, and a playback-device compatibility mode for DASH H.265. Outputs also support TTML caption styling and interlace mode for the XAVC HD Intra CBG profile.

### MediaLive Anywhere multicast source address (2026-08)

Set `VirtualSourceAddress` on a multicast output destination to specify the source IP of outbound packets when downstream networks enforce source-IP filtering.

### MediaLive cropping and positioning (2026-08-2)

Use `cropRectangle` to crop the video and `outputPositionRectangle` to position it within the output frame. MediaLive fills the surrounding area with black.

### MediaLive forensic watermarking

The MediaLive client supports A/B forensic video watermarking starting in 3.1125.0.

### MediaLive SCTE-35 passthrough (2026-08)

MediaLive supports passing through SCTE-35 markers without inserting IDR frames in CMAF Ingest, MediaPackage V2, and transport stream outputs.

### MediaPackage Dynamic Multiview (2026-09-aws-aws-sdk-js-v3-release-notes)

Create a MediaPackage v2 channel with input type `MULTIVIEW` and configure its available layouts and sources. The channel combines live streams into a single output with six preset tiled layouts to choose from.

### MediaPackage V2 output stream names (2026-08)

Set `StreamNameOutputMode` on an origin endpoint to use encoder-assigned input stream names in egress manifests. The default uses numeric stream indices.

### MediaTailor concurrent lifecycle functions (2026-08)

Configure a Concurrent Executor function to run independent child functions in parallel within one lifecycle hook.

### MediaTailor dual-stack endpoint fields (2026-07)

SSAI and Channel Assembly responses include dual-stack endpoint fields for clients that need IPv4 and IPv6 access.

### MediaTailor monetization functions (2026-09)

MediaTailor adds Post Ads Response and Pre Manifest Insertion lifecycle hooks, plus a VAST Request function type that calls a VAST or VMAP ad server.

### MediaTailor sequential VAST ads (2026-08)

Set `AdSequencingMode` in the playback configuration to insert VAST Ad Buffet ads in sequence. MediaTailor falls back to standalone ads when a sequenced ad is unavailable.

### MediaTailor Yield Optimization

Version 3.1127.0 adds Yield Optimization with ad demand from Amazon Publisher Services.

### RTB Fabric responder link counts (2026-07-2)

`GetResponderGateway` removed `inboundLinksCount`. Read `linksRequestedCount` in its place.

### SES per-message tracking (2026-08-2)

Pass `ConfigurationOverrides` to `SendEmail` or `SendBulkEmail` to control open and click tracking per message.

### SES v2 S/MIME signing (2026-09)

Associate, list, and disassociate S/MIME signing certificates for email identities. Use `UpdateConfigurationSet` to configure the signing scheme and other message security options.

### SMS registration field dependencies (2026-08-3)

Read `ConditionalBehavior` in the `DescribeRegistrationFieldDefinitions` response to determine whether a field is required, optional, or disallowed based on the values of other fields in the same form.

### Synchronous Transcribe requests (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Use `TranscribeAudio` to transcribe inline or S3 media and receive the transcript in the same response. It supports speaker and channel identification, custom vocabularies, and PII redaction.

### Transcribe batch PII redaction (2026-09)

`StartTranscriptionJob` accepts up to 29 PII entity types in `ContentRedaction`, enough to redact every supported type in one batch job.

### Transcribe custom resource encryption (2026-09-aws-aws-sdk-js-v3-release-notes)

Customer-managed KMS keys can encrypt custom vocabularies, vocabulary filters, and language models. Use `UpdateLanguageModel` to move a custom language model to a different KMS key.

### Transcribe streaming transcript format (2026-07-2)

Set the optional `TranscriptFormat` parameter to select spoken or written form for numbers and formatted output.

### WhatsApp Flows with endpoints

The Social Messaging client supports WhatsApp Flows that use an endpoint starting in 3.1126.0.

## IoT

### IoT Rules Engine InfluxDB action (2026-08-2)

Configure the InfluxDB rule action to send matching IoT messages to InfluxDB.

### IoT SiteWise pipeline storage (2026-09)

Scenario Discovery pipeline tasks can mount S3 data through S3 Access Points and allocate extra ephemeral storage per task. Override the mount configuration at execution time.

### IoT Wireless multicast defaults (2026-07)

Multicast Group APIs support default session downlink transmission parameters. You can omit explicit transmission parameters when starting a multicast session for a firmware update.

## Location and maps

### Dynamic map point-of-interest controls (2026-08)

`GetStyleDescriptor` accepts `PoiDensity` from `Off` through `VeryDense` and `PoiCategories` with up to nine categories. These controls are available on HERE and Grab map styles.

### Places V2 address and mobility fields (2026-07)

Places V2 adds `AddressNamesMode` and `AddressNameTranslations` for address formatting and translations, `MobilityMode` for travel-aware searches, and `PostalCodeMode` for postal codes spanning multiple cities. It also adds `SecondaryAddresses` for unit-level resolution and `DriveThrough` information.

## OpenSearch and Elasticsearch

### Cloned blue-green OpenSearch upgrades (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Pass `DeploymentStrategyOptions` to `UpgradeDomain` or `UpgradeElasticsearchDomain` to upgrade on a clone. Use `UpdateClone` to shift search traffic, cut over, or set clone retention, and `DescribeDomainChangeProgress` to track the upgrade.

### Elasticsearch Service domain modes (2026-07-2)

The `@aws-sdk/client-elasticsearch-service` client now accepts `EngineMode` (`GENERAL` or `OPTIMIZED`) and `UseCase` (`SEARCH`, `VECTOR`, `OBSERVABILITY`, or `MIXED`) when creating and updating domains.

### OpenSearch advisory pre-validation (2026-09-aws-aws-sdk-js-v3-release-notes)

Non-critical domain configuration pre-validation checks can now return warnings. Inspect their severity in dry-run and change-progress results and acknowledge them through `AcceptedWarnings` to proceed.

### OpenSearch engine-native encryption (2026-10-aws-aws-sdk-js-v3-release-notes)

Set `EncryptionAtRestOptions.EncryptionMode` in `CreateDomain` or `UpdateDomainConfig`. On supported domains, `"NATIVE"` selects engine-native index-level encryption and `"DISK"` selects disk encryption.

### OpenSearch optimized domain creation (2026-07)

Set `EngineMode` to `OPTIMIZED` and `UseCase` to `OBSERVABILITY` or `MIXED` when creating an optimized domain. Omitting `EngineMode` creates a `GENERAL` domain.

```sh
aws opensearch create-domain --domain-name example-logs --engine-mode OPTIMIZED --use-case OBSERVABILITY
```

### OpenSearch saved-object migration (2026-07)

Use the saved-object migration APIs to bring dashboards, visualizations, and index patterns from a data source into an application workspace. Set export filters to select objects and a conflict resolution strategy for collisions.

## GameLift

### GameLift container fleet CPU bursting (2026-10-aws-aws-sdk-js-v3-release-notes)

`TotalVcpuLimit` is optional on game server container group definitions. Omit it to remove the group CPU cap and let containers use spare CPU on the instance.

### GameLift managed fleet instance families (2026-08)

Managed EC2 fleets and container fleets support the C8a, C8i, C9g, M8a, M8i, and M9g families.

### GameLift Streams admin shell (2026-07)

Call `CreateStreamSessionAdminShell` to open a secure terminal to a live stream session runtime for troubleshooting.

### GameLift Streams browser access URLs (2026-07-2)

`CreateStreamUrl` grants temporary, unauthenticated browser access to a stream session. Use `GetStreamUrl`, `ListStreamUrls`, and `RevokeStreamUrl` to inspect and revoke access.

### GameLift Streams session settings (2026-07-2)

Assign an IAM role to a stream session so the streamed application can access account resources. Sessions also support landscape, portrait, and square aspect ratios.

### Managed GameLift fleet expiration (2026-07-2)

Managed fleets expire one year after creation, switch to `EXPIRED`, emit `FLEET EXPIRED`, and scale to zero instances. Expiration prevents new game sessions and capacity increases.

## QuickSight

### Quick Kiro identity propagation (2026-11-aws-aws-sdk-js-v3-release-notes-2)

The QuickSight client supports Kiro identity propagation for Quick customers using IAM Identity Center.

### QuickSight app management (2026-08-3)

Use `ListApps`, `SearchApps`, and `DescribeApp` to discover and inspect apps. Use `DescribeAppPermissions` and `UpdateAppPermissions` to manage access, or `DeleteApp` to remove an app.

### QuickSight custom permissions (2026-07-2)

Custom permissions govern schedule, inbound email, and Quick Event triggers along with access through the browser extension and Word, Outlook, Excel, and PowerPoint add-ins. Use the `Governance` fields to configure deny-by-default permissions.

### QuickSight file-backed physical tables (2026-07)

Use the `FileSource` physical table type to create datasets backed by file sources.

### QuickSight governance APIs (2026-08)

QuickSight adds APIs for Microsoft Purview label enforcement in Spaces, Chat, and Knowledge Bases, for approval policies governing sharing of Agents, Knowledge Bases, and Spaces, and for limit profiles covering index storage and per-user agent hours.

### QuickSight TopicV2 (2026-07-2)

Use the TopicV2 management APIs to manage topics that can be used in QuickSight analyses.

## Redshift

### Redshift administrator password updates (2026-08)

With account lockout security enabled, changing the admin password through `ModifyCluster` for provisioned Redshift or `UpdateNamespace` for Redshift Serverless unlocks a locked administrator account and resets its failed-login counter.

### Redshift Data long polling and sessions (2026-07-2)

The Redshift Data API adds a `--wait-time-seconds` long-polling option to five operations and `--execution-mode` to `batch-execute-statement`. Use `ListSessions` to enumerate sessions.

### Redshift Query Editor V2 Identity Center applications (2026-07-2)

Use `CreateQev2IdcApplication`, `DescribeQev2IdcApplications`, `ModifyQev2IdcApplication`, and `DeleteQev2IdcApplication` to manage Query Editor V2 Identity Center applications through the Redshift client.

### Redshift Serverless snapshot restore integrations (2026-07-2)

A snapshot restore to a Redshift Serverless namespace can preserve datasharing, zero-ETL integrations, and S3 event integrations.

### Redshift system table retention (2026-08-2)

Provisioned Redshift and Redshift Serverless can retain system table data directly in S3 Tables in your account.

### Redshift trusted identity propagation (2026-11-aws-aws-sdk-js-v3-release-notes-2)

Provisioned Redshift and Redshift Serverless support trusted identity propagation through both IAM federation and IAM Identity Center federation.

## Databases and caching

### Aurora cluster deletion with instances (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Aurora PostgreSQL and Aurora MySQL support deleting a cluster and its instances in a single API call.

### Aurora DSQL endpoint service name validation (2026-08-2)

Version 3.1117.0 corrects the modeled validation pattern for `ServiceName` in `GetVpcEndpointServiceName` responses.

### Aurora IAM roles at create and restore time (2026-07-2)

Pass `AssociatedRoles` to `CreateDBCluster`, `RestoreDBClusterFromSnapshot`, `RestoreDBClusterToPointInTime`, or `RestoreDBClusterFromS3` to associate IAM roles with the cluster as part of the operation.

### Autonomous Database password secrets (2026-07-2)

Autonomous Database can source admin and wallet passwords from customer-managed Secrets Manager secrets. Use `InitializeService` to enable or disable the OCI IAM service role used by the integration.

### DSQL Kinesis stream ARN validation (2026-08)

DSQL validates that Kinesis stream ARNs contain only valid ARN characters.

### DSQL peer removal authorization (2026-07-2)

For `UpdateCluster` operations that remove a peer, scope the `RemovePeerCluster` permission to the specific cluster being removed.

### ElastiCache Serverless public endpoints (2026-09-aws-aws-sdk-js-v3-release-notes)

Choose a public connection type when creating a Valkey serverless cache to connect over the internet without VPC configuration. Public endpoint caches require IAM authentication.

### InfluxDB plugins and data protection (2026-07-2)

InfluxDB 3 Core and Enterprise parameter groups accept a plugin repository URL and an optional Secrets Manager secret ARN for loading Python plugins. Timestream for InfluxDB also adds customer-managed backup restores and supports customer-managed KMS keys for new DB instances and clusters.

### Oracle Database system flex components

In 3.1125.0, use `ListFlexComponents` in `@aws-sdk/client-odb` to discover which flex components are available for a given DB system shape.

### Oracle Exadata Exascale resources (2026-08)

The ODB client supports Exadata on Exascale Infrastructure (ExaDB-XS) storage vaults and VM clusters.

### RabbitMQ cluster storage sizing (2026-07-2)

Cluster deployment brokers on RabbitMQ 4.2 accept a configurable storage size. The permitted range depends on the broker instance size.

### RDS blue/green target encryption (2026-09-aws-aws-sdk-js-v3-release-notes)

Pass `TargetResourceConfigurations` to `CreateBlueGreenDeployment` to specify a target KMS key for each resource in the green environment.

### RDS engine lifecycle support (2026-07-2)

`ModifyDBInstance` and `ModifyDBCluster` accept `EngineLifecycleSupport`, allowing you to change the setting on existing databases.

### RDS full snapshot size (2026-08-2)

RDS reports the full size of a DB instance snapshot in bytes.

### RDS primary endpoint after switchover (2026-11-aws-aws-sdk-js-v3-release-notes-1)

`DBInstance.PrimaryEndpoint` provides a stable connection name for the current primary instance across a switchover.

### RDS storage operation progress (2026-07-2)

Read `StorageOperationStatus` and `StorageOperationPercentProgress` from `DescribeDBInstances` to track storage initialization and optimization.

### Timestream for InfluxDB parameter group defaults (2026-08-2)

Service-managed parameter groups apply optimized defaults automatically only to DB clusters. Read `effectiveDbParameterGroupIdentifier` to see which group was applied.

## EMR

### EMR on EKS queue and concurrency limits (2026-11-aws-aws-sdk-js-v3-release-notes-1)

The upper limit for both `maxInQueueDepth` and `maxConcurrency` drops from 10,000 to 1,000.

### EMR on EKS security and job limits (2026-07-2)

Use `DeleteSecurityConfiguration` to delete security configurations and `authenticationConfiguration` within the security configuration data to define authentication. Virtual clusters also support separate limits for running and queued jobs.

### EMR on EKS Spark Connect fields (2026-07-2)

The Spark Connect server APIs expose `sessionEnabled`, `sessionIdleTimeoutInMinutes`, `endpointToken`, `authProxyUrl`, and `encryptionKeyArn`.

### EMR on EKS virtual cluster states (2026-11-aws-aws-sdk-js-v3-release-notes-2)

Handle additional virtual-cluster states and read `stateDetails` and `failureReason` to diagnose errors.

### EMR system tables (2026-11-aws-aws-sdk-js-v3-release-notes-2)

EMR system tables automatically capture EMR usage data in S3 Tables for querying and auditing.

## DynamoDB

### DynamoDB attribute-value name escaping (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Starting in 3.1179.0, the DynamoDB codec escapes `AttributeValue` member names. [Release change](https://github.com/aws/aws-sdk-js-v3/pull/8452)

### DynamoDB batch-get pagination (2026-10-aws-aws-sdk-js-v3-release-notes)

Version 3.1155.0 adds batch-get paginators to both the low-level and document clients. Use a paginator to iterate the results across requests when a batch has unprocessed keys.

```js
import { DynamoDBClient, paginateBatchGetItem } from "@aws-sdk/client-dynamodb"

for await (const page of paginateBatchGetItem({ client: new DynamoDBClient({}) }, {
  RequestItems: { Customers: { Keys: [{ id: { S: "customer-1" } }] } },
})) {
  console.log(page.Responses?.Customers ?? [])
}
```

### DynamoDB bulk load into existing tables (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Use `StartBulkPutItems` to asynchronously load a dataset from S3 into an existing DynamoDB table. Inspect jobs with `DescribeBulkOperation` and `ListBulkOperations`, and stop a job with `CancelBulkOperation`.

### DynamoDB document-client compatibility (2026-08)

Version 3.1105.0 adds a diagnostic and fallback in `@aws-sdk/lib-dynamodb` when it is supplied with an incompatible client.

### DynamoDB document-client transaction types (2026-10-aws-aws-sdk-js-v3-release-notes)

Starting in 3.1155.0, `@aws-sdk/lib-dynamodb` exports the document client's transaction-write item types for typing items passed to `TransactWriteCommand`.

### DynamoDB export expressions (2026-09-aws-aws-sdk-js-v3-release-notes)

`ExportTableToPointInTime` accepts `FilterExpression`, `ProjectionExpression`, and `KeyConditionExpression` to select the data written to S3.

```js
import { DynamoDBClient, ExportTableToPointInTimeCommand } from '@aws-sdk/client-dynamodb'

await new DynamoDBClient({}).send(new ExportTableToPointInTimeCommand({
  TableArn: process.env.TABLE_ARN,
  S3Bucket: process.env.EXPORT_BUCKET,
  ProjectionExpression: 'customerId, orderId',
}))
```

### DynamoDB replica disassociation (2026-10-aws-aws-sdk-js-v3-release-notes)

A replica disassociated from a multi-Region eventual-consistency global table becomes a single-Region table and retains its data. Disassociation protection is enabled by default.

### DynamoDB Streams timestamp iterators (2026-10-aws-aws-sdk-js-v3-release-notes)

Use the `AT_TIMESTAMP` iterator type with `GetShardIterator` to read a stream from a specific point in time.

### Incremental DynamoDB backups (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Set `ResourceTypeOptInIncremental` in Backup `UpdateRegionSettings` and read it back with `DescribeRegionSettings`. DynamoDB tables are the supported resource type for this setting.

## Data integration, health, and analytics

### AppFlow Snowflake key-pair authentication (2026-09-aws-aws-sdk-js-v3-release-notes)

Supply an RSA private key as `privateKey` in `SnowflakeConnectorProfileCredentials`. The `password` field can be omitted for key-pair authentication.

### Clean Rooms custom analysis rules (2026-08)

Custom analysis rules support minimum aggregation thresholds and comparison controls.

### Clean Rooms redacted execution logs (2026-08)

Clean Rooms supports exporting redacted query execution logs.

### Entity Resolution delete errors (2026-08)

`DeleteSchemaMapping`, `DeleteMatchingWorkflow`, `DeleteIdMappingWorkflow`, and `DeleteIdNamespace` now return HTTP 404 with `ResourceNotFoundException` for missing resources. Delete workflows that treat an already absent resource as success must handle the exception explicitly.

### HealthLake datastore restoration (2026-08-3)

Use `RestoreFHIRDatastore` to restore an active FHIR datastore to a point in the last 30 days or recover a deleted datastore from its deletion snapshot.

### HealthLake import provenance (2026-08)

`StartFHIRImportJob` accepts `provenanceEnabled` to control provenance on import.

### HealthLake profile updates return a stream (2026-10-aws-aws-sdk-js-v3-release-notes)

Starting in 3.1155.0, `UpdateProfileWithAgent` returns a streaming response. Consume the stream to receive progress updates from the agent.

### HealthOmics run output prefixes (2026-10-aws-aws-sdk-js-v3-release-notes)

Use `StartRun.outputUriPrefixMode` to write directly under `outputUri` without the default prefixes, and read the selected mode in `GetRun`. Direct output overwrites any objects at the same keys.

### S3 inputs for HealthOmics run parameters (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Pass `parametersUri` to `StartRun` to read run parameters from a JSON file in S3. `GetRun` returns the URI for runs started this way.
