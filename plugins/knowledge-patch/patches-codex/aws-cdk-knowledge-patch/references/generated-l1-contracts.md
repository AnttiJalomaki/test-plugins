# Generated L1 and CloudFormation contracts

[Skill index](../SKILL.md)

## Removed resources and identifiers

### Generated CloudFormation ID attributes

Version 2.241.0 removes the `Id` attribute from `AWS::CodeDeploy::DeploymentGroup`. Version 2.242.0 removes it from `AWS::SSM::MaintenanceWindow`. Update references to the generated `attrId` when upgrading. [2.241.0 release notes](https://github.com/aws/aws-cdk/compare/v2.240.0...v2.241.0) [2.242.0 release notes](https://github.com/aws/aws-cdk/compare/v2.241.0...v2.242.0)

### Removed CloudFormation ID attributes

Version 2.205.0 removes the `Id` attribute from `AWS::EC2::TrafficMirrorFilterRule`, `AWS::Kinesis::StreamConsumer`, and `AWS::Neptune::DBInstance`. Replace generated `attrId` references to these resources before upgrading.

### Removed CloudFormation Id attributes

Update generated `attrId` references for the following resources in 2.268.0. [2.268.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.268.0)

- `AWS::CertificateManager::Certificate`, `AWS::CodeBuild::SourceCredential`, and `AWS::DAX::ParameterGroup`.
- `AWS::DMS::Endpoint`, `AWS::DMS::EventSubscription`, and `AWS::DMS::ReplicationSubnetGroup`.
- `AWS::DocDB::DBClusterParameterGroup` and `AWS::DocDB::DBSubnetGroup`.
- `AWS::Glue::Classifier`, `AWS::Glue::Connection`, `AWS::Glue::CustomEntityType`, `AWS::Glue::DataQualityRuleset`, `AWS::Glue::MLTransform`, `AWS::Glue::SecurityConfiguration`, `AWS::Glue::TableOptimizer`, and `AWS::Glue::Workflow`.
- `AWS::MediaConvert::Preset`, `AWS::Route53::RecordSet`, and `AWS::SES::ReceiptRuleSet`.

### Removed CloudFormation L1 resources

CDK 2.268.0 removes the generated constructs for these resource types. Check imports and instantiations before upgrading. [2.268.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.268.0)

- `AWS::Athena::Session`, `AWS::BCMDataExports::Table`, `AWS::Bedrock::DefaultPromptRouter`, and `AWS::Bedrock::ModelInvocationJob`.
- `AWS::BedrockAgentCore::Browser`, `AWS::BedrockAgentCore::CodeInterpreter`, and `AWS::BedrockAgentCore::TokenVault`.
- `AWS::CloudFormation::ResourceScan`, `AWS::CodeArtifact::Package`, `AWS::CodeBuild::Sandbox`, and `AWS::DynamoDB::Export`.
- `AWS::ElastiCache::ReservedCacheNode`, `AWS::EMR::NotebookExecution`, `AWS::Events::Replay`, and `AWS::FIS::SafetyLever`.
- `AWS::GreengrassV2::Component`, `AWS::GreengrassV2::CoreDevice`, and `AWS::IdentityStore::AllGroupMemberships`.
- `AWS::ImageBuilder::AllImageBuildVersions`, `AWS::ImageBuilder::AllWorkflowBuildVersions`, `AWS::ImageBuilder::WorkflowExecution`, and `AWS::ImageBuilder::WorkflowStepExecution`.
- `AWS::MediaLive::Offering`, `AWS::MediaPackage::HarvestJob`, `AWS::MemoryDB::MultiRegionParameterGroup`, and `AWS::MemoryDB::ReservedNode`.
- `AWS::Omics::Reference`, `AWS::OSIS::PipelineBlueprint`, `AWS::Personalize::DataDeletionJob`, `AWS::Personalize::Recipe`, and `AWS::RedshiftServerless::RecoveryPoint`.
- `AWS::SageMaker::ModelCardExportJob`, `AWS::SageMaker::MonitoringScheduleAlert`, and `AWS::SageMaker::TransformJob`.
- `AWS::Signer::SigningJob`, `AWS::SSM::Session`, `AWS::SSO::ApplicationProvider`, `AWS::StepFunctions::MapRun`, and `AWS::Transcribe::MedicalTranscriptionJob`.

### Removed experimental L1 members

Version 2.186.0 removes `redshiftserverless.CfnWorkgroup.attrWorkgroupMaxCapacity`, the `interactions` field of `SheetTextBoxProperty` on QuickSight `CfnAnalysis`, `CfnDashboard`, and `CfnTemplate`, and the `ssmParameterConfigurations` field of Image Builder `CfnDistributionConfiguration.DistributionProperty`.

## Property requirements and types

### AgentCore payment-manager types and Service Catalog identifiers

- **2.278.0.** For Bedrock AgentCore `PaymentManager`, replace `AuthorizingClaimMatchValue` with `AuthorizingClaimMatchValueType`, `ClaimMatchValue` with `ClaimMatchValueType`, and `CustomJWTAuthorizer` with `CustomJWTAuthorizerConfiguration`. Remove `attrId` references on Service Catalog `AcceptedPortfolioShare`. [2.278.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.278.0)

### AgentCore, Cloud9, Config, and Directory Service attributes

- **2.273.0.** Remove references to the `OutputConfig` attribute on Bedrock AgentCore `OnlineEvaluationConfig` and to `attrId` on Cloud9 `EnvironmentEC2`, Config `ConfigurationRecorder` and `OrganizationConfigRule`, and Directory Service `MicrosoftAD`. [2.273.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.273.0)

### AgentCore, CodeBuild, DAX, EMR, and DMS contracts

- **2.275.0.** On Bedrock AgentCore `Harness`, pass a number for `HarnessAgentCoreMemoryRetrievalConfig.RelevanceScore` and an integer for `TopK`. Remove `attrId` references on CodeBuild `ReportGroup`, DAX `SubnetGroup`, and EMR `InstanceFleetConfig`. On DMS `MigrationProject`, use `InstanceProfileArn`, `InstanceProfileName`, and `MigrationProjectCreationTime` as read-only attributes. [2.275.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.275.0)

### AppStream and AppSync immutable settings

- **2.273.0.** AppStream `StackFleetAssociation.FleetName` and `StackFleetAssociation.StackName`, and AppSync `ApiCache.AtRestEncryptionEnabled` and `ApiCache.TransitEncryptionEnabled`, are immutable. [2.273.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.273.0)

### AppStream, AgentCore, and EKS contracts

- In 2.247.0, changing `Name` on `AWS::AppStream::ImageBuilder` requires replacement. `AWS::BedrockAgentCore::OnlineEvaluationConfig` loses its `ExecutionStatus` attribute, and `AWS::EKS::Capability` drops the `EKS_CAPABILITY_ACK_S3_LOGS` vended log type. [2.247.0](https://github.com/aws/aws-cdk/compare/v2.246.0...v2.247.0)

### AppStream, AppSync, and Kafka Connect contracts

- In 2.249.0, `AWS::AppStream::Stack` loses its `Id` attribute. When setting `LogConfig` on `AWS::AppSync::GraphQLApi`, supply both `CloudWatchLogsRoleArn` and `FieldLogLevel`. When setting `ProvisionedCapacity` on `AWS::KafkaConnect::Connector`, supply `McuCount`. [2.249.0](https://github.com/aws/aws-cdk/compare/v2.248.0...v2.249.0)

  ```yaml
  LogConfig:
    CloudWatchLogsRoleArn: !GetAtt AppSyncLogsRole.Arn
    FieldLogLevel: ERROR
  ```

### Backup vault encryption-key attribute

- In 2.227.0, `AWS::Backup::LogicallyAirGappedBackupVault` loses its `EncryptionKeyArn` attribute.

### ElasticLoadBalancing LoadBalancer primary identifier

- In 2.261.0, `AWS::ElasticLoadBalancing::LoadBalancer` loses its `Id` attribute. Use `LoadBalancerName` as the primary identifier. [2.261.0](https://github.com/aws/aws-cdk/compare/v2.260.0...v2.261.0)

### ElasticLoadBalancing LoadBalancer security-group attributes and types

- In 2.251.0, `AWS::ElasticLoadBalancing::LoadBalancer` loses its `SourceSecurityGroup` attribute and the generated `PolicyItem` and `SourceSecurityGroup` types. [2.251.0](https://github.com/aws/aws-cdk/compare/v2.250.0...v2.251.0)

### Cloud Map instance reference identifiers

- In 2.272.0, Cloud Map's `AWS::ServiceDiscovery::Instance` uses both `ServiceId` and `InstanceId` as its primary identifier. Supply `{ serviceId, instanceId }` when constructing an `InstanceReference`. [#38864](https://github.com/aws/aws-cdk/issues/38864)

### CloudFormation property and attribute changes

CDK 2.268.0 updates these generated contracts. [2.268.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.268.0)

- `AWS::BedrockAgentCore::CapacityProvider` accepts only `LINUX_X86_64` and `LINUX_ARM64` for `LaunchParameters.OperatingSystem`. `PaymentConnector.ConnectorType` and `PaymentCredentialProvider.CredentialProviderVendor` are now immutable on their respective AgentCore resources.
- `CreatedTimestamp` and `LastUpdatedTimestamp` on `AWS::Chime::AppInstance` and `AWS::Chime::AppInstanceBot` now return strings.
- `Description` on `AWS::DAX::ParameterGroup`, `MigrationType` on `AWS::DMS::ReplicationTask`, `InstanceId` on `AWS::SSM::Association`, and `SharingConfig` on `AWS::VpcLattice::ServiceNetwork` are now immutable.
- `AWS::Route53::RecordSet` removes `GeoProximityLocation` and its supporting `GeoProximityLocation` and `Coordinates` types.

### CloudWatch log alarm query configuration

- In 2.261.0, remove `QueryLanguage` from the `ScheduledQueryConfiguration` of `AWS::CloudWatch::LogAlarm`. [2.261.0](https://github.com/aws/aws-cdk/compare/v2.260.0...v2.261.0)

### CloudWatch Logs delivery destination policy type

In 2.196.0, `CfnDeliveryDestination.deliveryDestinationPolicy` changes from arbitrary JSON to the generated `DestinationPolicy` structure. Update L1 policy assignments to use that structure.

### CloudWatch, Glue, IoT, and QuickSight contracts

- **2.274.0.** Remove `attrId` references on CloudWatch `AnomalyDetector`, Glue `Table`, and IoT `PolicyPrincipalAttachment`. On Glue `Table`, pass a string for `IcebergInput.MetadataOperation` and a string-to-string map for `IcebergTableInput.Properties`. On QuickSight `Analysis`, `Dashboard`, and `Template`, use `ELEMENT` or `GROUP` for `SheetLayoutGroupMember.Type`. [2.274.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.274.0)

### CodeBuild, DAX, and EC2 identifiers

- **2.276.0.** Remove `attrId` references on CodeBuild `Project`, DAX `Cluster`, and EC2 `ClientVpnTargetNetworkAssociation`. [2.276.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.276.0)

### CodeCommit, DMS, and Config contracts

- In 2.270.0, remove `attrId` references on CodeCommit repositories and DMS replication tasks. Config delivery channels restrict `DeliveryFrequency` to the schema's enum values. [#38823](https://github.com/aws/aws-cdk/issues/38823)

### DataZone and Lambda required properties

- **2.273.0.** DataZone `PolicyGrant` requires `Detail` and `Principal`. Lambda `NetworkConnector.VpcEgressConfiguration` requires `NetworkProtocol` and `SecurityGroupIds`. [2.273.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.273.0)

### DynamoDB and EventBridge removed members

- In 2.223.0, remove `GlobalTableSettingsReplicationMode` from `AWS::DynamoDB::GlobalTable` and `AWS::DynamoDB::Table`, and `GlobalTableSourceArn` from `AWS::DynamoDB::GlobalTable`. `AWS::Events::EventBusPolicy` loses its `Id` attribute.

### DynamoDB global-table resource policy

- In 2.225.0, the generated `CfnGlobalTable` requires `resourcePolicy`.

### EC2 Fleet replacement constraints

In 2.233.0, `DefaultTargetCapacityType` and `TargetCapacityUnitType` on `AWS::EC2::EC2Fleet` become immutable. Changing either value requires replacing the fleet. [Release notes](https://github.com/aws/aws-cdk/compare/v2.232.2...v2.233.0)

### ElastiCache, SageMaker, and VPC Lattice contracts

- In 2.254.0, `AWS::ElastiCache::CacheCluster` and `AWS::SageMaker::Model` lose their `Id` attributes. Update consumers of the `AWS::VpcLattice::AuthPolicy` `State` attribute to match the new values `Active` and `Inactive`. [2.254.0](https://github.com/aws/aws-cdk/compare/v2.253.1...v2.254.0)

### EMR monitoring configuration

- In 2.250.0, remove `MonitoringConfiguration` from `AWS::EMR::Cluster` configurations. Update references to the removed `CloudWatchLogConfiguration`, `EMRConfiguration`, and `MonitoringConfiguration` types. [2.250.0](https://github.com/aws/aws-cdk/compare/v2.249.0...v2.250.0)

### FSx ONTAP volume immutability

- **2.275.0.** FSx `Volume` makes `OntapConfiguration.AggregateConfiguration`, its `Aggregates` and `ConstituentsPerAggregate` fields, and `OntapConfiguration.VolumeStyle` immutable. [2.275.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.275.0)

### Generated CloudFormation member changes

Version 2.190.0 removes these members from the generated L1 definitions.

- `AWS::Backup::RestoreTestingPlan`: the `ScheduleStatus` property.
- `AWS::EKS::PodIdentityAssociation`: the `DisableSessionTags` and `TargetRoleArn` properties and the `ExternalId` attribute.
- `AWS::Neptune::DBSubnetGroup`: the `Id` attribute.
- `AWS::RDS::DBInstance`: the `CertificateDetails` and `Endpoint` properties.
- `AWS::RedshiftServerless::Workgroup`: the `Workgroup.BaseCapacity` attribute.

Version 2.191.0 also removes the `Id` attribute from Neptune's `DBClusterParameterGroup` and `DBParameterGroup`. It makes `CfnDeployment.specifications` in Launch Wizard and `RuleBooleanToEvaluateProperty.attribute` in SES optional.

### Glue L1 property changes

When upgrading to 2.268.0, update Glue L1 properties and explicit type references. [2.268.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.268.0)

- `AWS::Glue::Connection` renames the nested types `AuthenticationConfigurationInput` to `AuthenticationConfiguration` and `OAuth2PropertiesInput` to `OAuth2Properties`.
- `AWS::Glue::DataQualityRuleset` requires `Name`, `TargetTable.DatabaseName`, and `TargetTable.TableName`. `Name` is immutable and `Tags` now takes a string-to-string map.
- On `AWS::Glue::CustomEntityType`, `Name` is now immutable and `Tags` is no longer treated as resource tags. `AWS::Glue::MLTransform` makes `TransformEncryption` immutable.

### Kendra template configuration type

In 2.203.0, `kendra.CfnDataSource.TemplateConfigurationProperty.template` changes from a string to JSON. Pass the structured template directly instead of serializing it to a string.

### Lambda and Payment Cryptography removed fields

- **2.277.0.** Remove `ElasticIpConfiguration` from Lambda `NetworkConnector.VpcEgressConfiguration` and `KmsKeyArn` and `KmsKeyId` from Payment Cryptography `Key.ReplicationStatusType`. [2.277.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.277.0)

### License Manager and SageMaker cluster contracts

In 2.239.0, `AWS::LicenseManager::License` requires `Beneficiary` and `ProductSKU`. The `Orchestrator.Eks` property on `AWS::SageMaker::Cluster` is now immutable. [2.239.0](https://github.com/aws/aws-cdk/compare/v2.238.0...v2.239.0)

### MediaLive input types and tags

- **2.275.0.** MediaLive `Input.Type` is an enum, `InputNetworkLocation` accepts `AWS` or `ON_PREMISES`, `RouterDestinationSettings` requires `AvailabilityZoneName`, and `RouterSettings.EncryptionType` accepts `AUTOMATIC` or `SECRETS_MANAGER`. Use string-to-string `Tags` maps on `Input` and `InputSecurityGroup`. [2.275.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.275.0)

### MediaPackage v2 manifest filter types

- **2.275.0.** MediaPackage v2 `OriginEndpoint` uses `LowLatencyHlsFilterConfiguration` for `LowLatencyHlsManifestConfiguration.FilterConfiguration` and `MssFilterConfiguration` for `MssManifestConfiguration.FilterConfiguration`. [2.275.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.275.0)

### Neptune Graph snapshot identifier

- In 2.257.0, supply `GraphIdentifier` when defining an `AWS::NeptuneGraph::GraphSnapshot`. [2.257.0](https://github.com/aws/aws-cdk/compare/v2.256.1...v2.257.0)

### Neptune, Service Catalog, and Lex contracts

- In 2.220.0, `AWS::Neptune::EventSubscription` requires `SnsTopicArn` and loses its `Id` attribute. `AWS::ServiceCatalog::PortfolioShare` loses its `Id` attribute, and changing `ResourceArn` on `AWS::Lex::ResourcePolicy` requires replacement.

### OpenSearch Serverless and Service Catalog contracts

- In 2.224.0, `AWS::OpenSearchServerless::Collection.StandbyReplicas` becomes immutable. `AWS::ServiceCatalog::PortfolioPrincipalAssociation` loses its `Id` attribute.

### OpsWorksCM and IoT FleetWise resources

- In 2.211.0, `AWS::OpsWorksCM::Server` is no longer provisionable. Changing `dataDestinationConfigs`, `signalsToCollect`, or `signalsToFetch` on `iotfleetwise.CfnCampaign` now replaces the campaign.

### RDS, SageMaker, and CloudFront properties

- In 2.212.0, remove `statusInfos` from `rds.CfnDBInstance` configurations and `singleSignOnApplicationArn` from `sagemaker.CfnDomain` configurations. Changing `name` on `cloudfront.CfnFunction` now requires resource replacement.

### Required Private CA Connector for Active Directory properties

In 2.258.0, `AWS::PCAConnectorAD::ServicePrincipalName` requires both `ConnectorArn` and `DirectoryRegistrationArn`. `AWS::PCAConnectorAD::TemplateGroupAccessControlEntry` requires both `GroupSecurityIdentifier` and `TemplateArn`. [2.258.0](https://github.com/aws/aws-cdk/compare/v2.257.0...v2.258.0)

### Required VPC Lattice properties

In 2.199.0, `CfnResourceConfigurationProps` requires `name` and `resourceConfigurationType`. `CfnResourceGatewayProps` requires `name`, `subnetIds`, and `vpcIdentifier`.

### S3, DataZone, Logs, and Service Catalog contracts

- In 2.221.0, `AWS::S3::AccessGrantsLocation` requires `IamRoleArn` and `LocationScope`. `AWS::DataZone::ProjectProfile` loses its `Id` property, `AWS::Logs::DeliveryDestination` loses its `DeliveryDestinationType` attribute, and `AWS::ServiceCatalog::TagOptionAssociation` loses its `Id` attribute.

### Security Hub connector provider types

- In 2.234.0, `AWS::SecurityHub::ConnectorV2` loses `Provider.JiraCloud.AuthStatus`, `Provider.JiraCloud.AuthUrl`, `Provider.JiraCloud.CloudId`, `Provider.JiraCloud.Domain`, and `Provider.ServiceNow.AuthStatus`. Use the nested types `JiraCloudProviderConfiguration` and `ServiceNowProviderConfiguration` in place of `JiraCloud` and `ServiceNow`. [2.234.0 release notes](https://github.com/aws/aws-cdk/compare/v2.233.0...v2.234.0)

### Service Catalog association requirements

- In 2.219.0, `AWS::ServiceCatalog::PortfolioPrincipalAssociation` requires `PortfolioId` and `PrincipalARN`. `AWS::ServiceCatalog::PortfolioProductAssociation` loses its `Id` attribute.

### SSM maintenance-window target identifier

- In 2.234.0, `AWS::SSM::MaintenanceWindowTarget` loses its generated `Id` attribute. [2.234.0 release notes](https://github.com/aws/aws-cdk/compare/v2.233.0...v2.234.0)

## Batch attribution

Source batches: `2025-03`, `2025-04`, `2025-05`, `2025-07`, `2025-08`, `2025-10`, `2025-11`, `2025-12`, `2026-01`, `2026-02`, `2026-03`, `2026-04`, `2026-05`, `2026-06`, `2026-07`, `2026-09`, `2026-09-aws-aws-cdk-release-notes`, `2026-10-aws-aws-cdk-release-notes`, `2026-11-aws-aws-cdk-release-notes`.
