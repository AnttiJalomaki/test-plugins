# Generated Contracts and Types

## Additional generated property contracts

### CloudWatch Logs delivery destination policy type

*Source batches: 2025-05.*

In 2.196.0, `CfnDeliveryDestination.deliveryDestinationPolicy` changes from arbitrary JSON to the generated `DestinationPolicy` structure. Update L1 policy assignments to use that structure.

### EC2 Fleet replacement constraints

*Source batches: 2025-12.*

In 2.233.0, `DefaultTargetCapacityType` and `TargetCapacityUnitType` on `AWS::EC2::EC2Fleet` become immutable. Changing either value requires replacing the fleet. [Release notes](https://github.com/aws/aws-cdk/compare/v2.232.2...v2.233.0)

### Glue L1 property changes

*Source batches: 2026-09.*

When upgrading to 2.268.0, update Glue L1 properties and explicit type references. [2.268.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.268.0)

- `AWS::Glue::Connection` renames the nested types `AuthenticationConfigurationInput` to `AuthenticationConfiguration` and `OAuth2PropertiesInput` to `OAuth2Properties`.
- `AWS::Glue::DataQualityRuleset` requires `Name`, `TargetTable.DatabaseName`, and `TargetTable.TableName`. `Name` is immutable and `Tags` now takes a string-to-string map.
- On `AWS::Glue::CustomEntityType`, `Name` is now immutable and `Tags` is no longer treated as resource tags. `AWS::Glue::MLTransform` makes `TransformEncryption` immutable.

### Kendra template configuration type

*Source batches: 2025-07.*

In 2.203.0, `kendra.CfnDataSource.TemplateConfigurationProperty.template` changes from a string to JSON. Pass the structured template directly instead of serializing it to a string.

### Required Private CA Connector for Active Directory properties

*Source batches: 2026-06.*

In 2.258.0, `AWS::PCAConnectorAD::ServicePrincipalName` requires both `ConnectorArn` and `DirectoryRegistrationArn`. `AWS::PCAConnectorAD::TemplateGroupAccessControlEntry` requires both `GroupSecurityIdentifier` and `TemplateArn`. [2.258.0](https://github.com/aws/aws-cdk/compare/v2.257.0...v2.258.0)

### Required VPC Lattice properties

*Source batches: 2025-05.*

In 2.199.0, `CfnResourceConfigurationProps` requires `name` and `resourceConfigurationType`. `CfnResourceGatewayProps` requires `name`, `subnetIds`, and `vpcIdentifier`.

## Construct property and interface types

### API Gateway additionalItems typing

*Source batches: 2025-06.*

In 2.201.0, `apigateway.JsonSchema.additionalItems` accepts a Boolean or a schema. For tuple-style array schemas, use `additionalItems: false` to reject elements beyond the declared entries.

### CloudWatch Logs target input type

*Source batches: 2026-04.*

Starting in 2.251.0, `LogGroupTargetInput` extends `RuleTargetInput`. It can be passed where `RuleTargetInput` is expected in jsii languages. [#37451](https://github.com/aws/aws-cdk/issues/37451)

### CloudWatch widget interface assignability

*Source batches: 2026-08.*

Starting in 2.265.0, concrete CloudWatch widgets can be assigned directly to `IWidget` variables and collections. [#37695](https://github.com/aws/aws-cdk/issues/37695)

### ElastiCache engine types

*Source batches: 2026-06.*

In 2.258.0, `CacheEngine` and `UserEngine` become enum-like classes. Review code that depends on their TypeScript enum representation when upgrading. [#37816](https://github.com/aws/aws-cdk/issues/37816)

### Stronger security-group peer types

*Source batches: 2026-05.*

Starting in 2.256.0, `ec2.IPeer` methods return specific interfaces in place of `any`. Check the method return types when implementing a custom peer. [#36637](https://github.com/aws/aws-cdk/issues/36637)

## Generated property contracts by resource

### Generated contract: attrId

*Source batches: 2026-09-aws-aws-cdk-release-notes, 2026-10-aws-aws-cdk-release-notes, 2026-11-aws-aws-cdk-release-notes.*

- In 2.270.0, remove `attrId` references on CodeCommit repositories and DMS replication tasks. Config delivery channels restrict `DeliveryFrequency` to the schema's enum values. [#38823](https://github.com/aws/aws-cdk/issues/38823)

- **2.274.0.** Remove `attrId` references on CloudWatch `AnomalyDetector`, Glue `Table`, and IoT `PolicyPrincipalAttachment`. On Glue `Table`, pass a string for `IcebergInput.MetadataOperation` and a string-to-string map for `IcebergTableInput.Properties`. On QuickSight `Analysis`, `Dashboard`, and `Template`, use `ELEMENT` or `GROUP` for `SheetLayoutGroupMember.Type`. [2.274.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.274.0)

- **2.276.0.** Remove `attrId` references on CodeBuild `Project`, DAX `Cluster`, and EC2 `ClientVpnTargetNetworkAssociation`. [2.276.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.276.0)

### Generated contract: AWS::AppStream::Stack

*Source batches: 2026-04.*

- In 2.249.0, `AWS::AppStream::Stack` loses its `Id` attribute. When setting `LogConfig` on `AWS::AppSync::GraphQLApi`, supply both `CloudWatchLogsRoleArn` and `FieldLogLevel`. When setting `ProvisionedCapacity` on `AWS::KafkaConnect::Connector`, supply `McuCount`. [2.249.0](https://github.com/aws/aws-cdk/compare/v2.248.0...v2.249.0)

  ```yaml
  LogConfig:
    CloudWatchLogsRoleArn: !GetAtt AppSyncLogsRole.Arn
    FieldLogLevel: ERROR
  ```

### Generated contract: AWS::Backup::LogicallyAirGappedBackupVault

*Source batches: 2025-11.*

- In 2.227.0, `AWS::Backup::LogicallyAirGappedBackupVault` loses its `EncryptionKeyArn` attribute.

### Generated contract: AWS::Backup::RestoreTestingPlan

*Source batches: 2025-04.*

Version 2.190.0 removes these members from the generated L1 definitions.

- `AWS::Backup::RestoreTestingPlan`: the `ScheduleStatus` property.

### Generated contract: AWS::BedrockAgentCore::CapacityProvider

*Source batches: 2026-09.*

CDK 2.268.0 updates these generated contracts. [2.268.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.268.0)

- `AWS::BedrockAgentCore::CapacityProvider` accepts only `LINUX_X86_64` and `LINUX_ARM64` for `LaunchParameters.OperatingSystem`. `PaymentConnector.ConnectorType` and `PaymentCredentialProvider.CredentialProviderVendor` are now immutable on their respective AgentCore resources.

### Generated contract: AWS::EKS::PodIdentityAssociation

*Source batches: 2025-04.*

Version 2.190.0 removes these members from the generated L1 definitions.

- `AWS::EKS::PodIdentityAssociation`: the `DisableSessionTags` and `TargetRoleArn` properties and the `ExternalId` attribute.

### Generated contract: AWS::ElastiCache::CacheCluster

*Source batches: 2026-05.*

- In 2.254.0, `AWS::ElastiCache::CacheCluster` and `AWS::SageMaker::Model` lose their `Id` attributes. Update consumers of the `AWS::VpcLattice::AuthPolicy` `State` attribute to match the new values `Active` and `Inactive`. [2.254.0](https://github.com/aws/aws-cdk/compare/v2.253.1...v2.254.0)

### Generated contract: AWS::ElasticLoadBalancing::LoadBalancer

*Source batches: 2026-04, 2026-07.*

- In 2.251.0, `AWS::ElasticLoadBalancing::LoadBalancer` loses its `SourceSecurityGroup` attribute and the generated `PolicyItem` and `SourceSecurityGroup` types. [2.251.0](https://github.com/aws/aws-cdk/compare/v2.250.0...v2.251.0)

- In 2.261.0, `AWS::ElasticLoadBalancing::LoadBalancer` loses its `Id` attribute. Use `LoadBalancerName` as the primary identifier. [2.261.0](https://github.com/aws/aws-cdk/compare/v2.260.0...v2.261.0)

### Generated contract: AWS::LicenseManager::License

*Source batches: 2026-02.*

In 2.239.0, `AWS::LicenseManager::License` requires `Beneficiary` and `ProductSKU`. The `Orchestrator.Eks` property on `AWS::SageMaker::Cluster` is now immutable. [2.239.0](https://github.com/aws/aws-cdk/compare/v2.238.0...v2.239.0)

### Generated contract: AWS::Neptune::DBSubnetGroup

*Source batches: 2025-04.*

Version 2.190.0 removes these members from the generated L1 definitions.

- `AWS::Neptune::DBSubnetGroup`: the `Id` attribute.

### Generated contract: AWS::Neptune::EventSubscription

*Source batches: 2025-10.*

- In 2.220.0, `AWS::Neptune::EventSubscription` requires `SnsTopicArn` and loses its `Id` attribute. `AWS::ServiceCatalog::PortfolioShare` loses its `Id` attribute, and changing `ResourceArn` on `AWS::Lex::ResourcePolicy` requires replacement.

### Generated contract: AWS::OpenSearchServerless::Collection.StandbyReplicas

*Source batches: 2025-11.*

- In 2.224.0, `AWS::OpenSearchServerless::Collection.StandbyReplicas` becomes immutable. `AWS::ServiceCatalog::PortfolioPrincipalAssociation` loses its `Id` attribute.

### Generated contract: AWS::OpsWorksCM::Server

*Source batches: 2025-08.*

- In 2.211.0, `AWS::OpsWorksCM::Server` is no longer provisionable. Changing `dataDestinationConfigs`, `signalsToCollect`, or `signalsToFetch` on `iotfleetwise.CfnCampaign` now replaces the campaign.

### Generated contract: AWS::RDS::DBInstance

*Source batches: 2025-04.*

Version 2.190.0 removes these members from the generated L1 definitions.

- `AWS::RDS::DBInstance`: the `CertificateDetails` and `Endpoint` properties.

### Generated contract: AWS::RedshiftServerless::Workgroup

*Source batches: 2025-04.*

Version 2.190.0 removes these members from the generated L1 definitions.

- `AWS::RedshiftServerless::Workgroup`: the `Workgroup.BaseCapacity` attribute.

### Generated contract: AWS::Route53::RecordSet

*Source batches: 2026-09.*

CDK 2.268.0 updates these generated contracts. [2.268.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.268.0)

- `AWS::Route53::RecordSet` removes `GeoProximityLocation` and its supporting `GeoProximityLocation` and `Coordinates` types.

### Generated contract: AWS::S3::AccessGrantsLocation

*Source batches: 2025-10.*

- In 2.221.0, `AWS::S3::AccessGrantsLocation` requires `IamRoleArn` and `LocationScope`. `AWS::DataZone::ProjectProfile` loses its `Id` property, `AWS::Logs::DeliveryDestination` loses its `DeliveryDestinationType` attribute, and `AWS::ServiceCatalog::TagOptionAssociation` loses its `Id` attribute.

### Generated contract: AWS::SecurityHub::ConnectorV2

*Source batches: 2026-01.*

- In 2.234.0, `AWS::SecurityHub::ConnectorV2` loses `Provider.JiraCloud.AuthStatus`, `Provider.JiraCloud.AuthUrl`, `Provider.JiraCloud.CloudId`, `Provider.JiraCloud.Domain`, and `Provider.ServiceNow.AuthStatus`. Use the nested types `JiraCloudProviderConfiguration` and `ServiceNowProviderConfiguration` in place of `JiraCloud` and `ServiceNow`. [2.234.0 release notes](https://github.com/aws/aws-cdk/compare/v2.233.0...v2.234.0)

### Generated contract: AWS::ServiceCatalog::PortfolioPrincipalAssociation

*Source batches: 2025-10.*

- In 2.219.0, `AWS::ServiceCatalog::PortfolioPrincipalAssociation` requires `PortfolioId` and `PrincipalARN`. `AWS::ServiceCatalog::PortfolioProductAssociation` loses its `Id` attribute.

### Generated contract: AWS::ServiceDiscovery::Instance

*Source batches: 2026-09-aws-aws-cdk-release-notes.*

- In 2.272.0, Cloud Map's `AWS::ServiceDiscovery::Instance` uses both `ServiceId` and `InstanceId` as its primary identifier. Supply `{ serviceId, instanceId }` when constructing an `InstanceReference`. [#38864](https://github.com/aws/aws-cdk/issues/38864)

### Generated contract: AWS::SSM::MaintenanceWindowTarget

*Source batches: 2026-01.*

- In 2.234.0, `AWS::SSM::MaintenanceWindowTarget` loses its generated `Id` attribute. [2.234.0 release notes](https://github.com/aws/aws-cdk/compare/v2.233.0...v2.234.0)

### Generated contract: CfnGlobalTable

*Source batches: 2025-11.*

- In 2.225.0, the generated `CfnGlobalTable` requires `resourcePolicy`.

### Generated contract: CreatedTimestamp

*Source batches: 2026-09.*

CDK 2.268.0 updates these generated contracts. [2.268.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.268.0)

- `CreatedTimestamp` and `LastUpdatedTimestamp` on `AWS::Chime::AppInstance` and `AWS::Chime::AppInstanceBot` now return strings.

### Generated contract: Description

*Source batches: 2026-09.*

CDK 2.268.0 updates these generated contracts. [2.268.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.268.0)

- `Description` on `AWS::DAX::ParameterGroup`, `MigrationType` on `AWS::DMS::ReplicationTask`, `InstanceId` on `AWS::SSM::Association`, and `SharingConfig` on `AWS::VpcLattice::ServiceNetwork` are now immutable.

### Generated contract: ElasticIpConfiguration

*Source batches: 2026-11-aws-aws-cdk-release-notes.*

- **2.277.0.** Remove `ElasticIpConfiguration` from Lambda `NetworkConnector.VpcEgressConfiguration` and `KmsKeyArn` and `KmsKeyId` from Payment Cryptography `Key.ReplicationStatusType`. [2.277.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.277.0)

### Generated contract: GlobalTableSettingsReplicationMode

*Source batches: 2025-11.*

- In 2.223.0, remove `GlobalTableSettingsReplicationMode` from `AWS::DynamoDB::GlobalTable` and `AWS::DynamoDB::Table`, and `GlobalTableSourceArn` from `AWS::DynamoDB::GlobalTable`. `AWS::Events::EventBusPolicy` loses its `Id` attribute.

### Generated contract: GraphIdentifier

*Source batches: 2026-05.*

- In 2.257.0, supply `GraphIdentifier` when defining an `AWS::NeptuneGraph::GraphSnapshot`. [2.257.0](https://github.com/aws/aws-cdk/compare/v2.256.1...v2.257.0)

### Generated contract: Harness

*Source batches: 2026-10-aws-aws-cdk-release-notes.*

- **2.275.0.** On Bedrock AgentCore `Harness`, pass a number for `HarnessAgentCoreMemoryRetrievalConfig.RelevanceScore` and an integer for `TopK`. Remove `attrId` references on CodeBuild `ReportGroup`, DAX `SubnetGroup`, and EMR `InstanceFleetConfig`. On DMS `MigrationProject`, use `InstanceProfileArn`, `InstanceProfileName`, and `MigrationProjectCreationTime` as read-only attributes. [2.275.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.275.0)

### Generated contract: Id

*Source batches: 2025-04.*

Version 2.191.0 also removes the `Id` attribute from Neptune's `DBClusterParameterGroup` and `DBParameterGroup`. It makes `CfnDeployment.specifications` in Launch Wizard and `RuleBooleanToEvaluateProperty.attribute` in SES optional.

### Generated contract: Input.Type

*Source batches: 2026-10-aws-aws-cdk-release-notes.*

- **2.275.0.** MediaLive `Input.Type` is an enum, `InputNetworkLocation` accepts `AWS` or `ON_PREMISES`, `RouterDestinationSettings` requires `AvailabilityZoneName`, and `RouterSettings.EncryptionType` accepts `AUTOMATIC` or `SECRETS_MANAGER`. Use string-to-string `Tags` maps on `Input` and `InputSecurityGroup`. [2.275.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.275.0)

### Generated contract: MonitoringConfiguration

*Source batches: 2026-04.*

- In 2.250.0, remove `MonitoringConfiguration` from `AWS::EMR::Cluster` configurations. Update references to the removed `CloudWatchLogConfiguration`, `EMRConfiguration`, and `MonitoringConfiguration` types. [2.250.0](https://github.com/aws/aws-cdk/compare/v2.249.0...v2.250.0)

### Generated contract: Name

*Source batches: 2026-04.*

- In 2.247.0, changing `Name` on `AWS::AppStream::ImageBuilder` requires replacement. `AWS::BedrockAgentCore::OnlineEvaluationConfig` loses its `ExecutionStatus` attribute, and `AWS::EKS::Capability` drops the `EKS_CAPABILITY_ACK_S3_LOGS` vended log type. [2.247.0](https://github.com/aws/aws-cdk/compare/v2.246.0...v2.247.0)

### Generated contract: OriginEndpoint

*Source batches: 2026-10-aws-aws-cdk-release-notes.*

- **2.275.0.** MediaPackage v2 `OriginEndpoint` uses `LowLatencyHlsFilterConfiguration` for `LowLatencyHlsManifestConfiguration.FilterConfiguration` and `MssFilterConfiguration` for `MssManifestConfiguration.FilterConfiguration`. [2.275.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.275.0)

### Generated contract: OutputConfig

*Source batches: 2026-10-aws-aws-cdk-release-notes.*

- **2.273.0.** Remove references to the `OutputConfig` attribute on Bedrock AgentCore `OnlineEvaluationConfig` and to `attrId` on Cloud9 `EnvironmentEC2`, Config `ConfigurationRecorder` and `OrganizationConfigRule`, and Directory Service `MicrosoftAD`. [2.273.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.273.0)

### Generated contract: PaymentManager

*Source batches: 2026-11-aws-aws-cdk-release-notes.*

- **2.278.0.** For Bedrock AgentCore `PaymentManager`, replace `AuthorizingClaimMatchValue` with `AuthorizingClaimMatchValueType`, `ClaimMatchValue` with `ClaimMatchValueType`, and `CustomJWTAuthorizer` with `CustomJWTAuthorizerConfiguration`. Remove `attrId` references on Service Catalog `AcceptedPortfolioShare`. [2.278.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.278.0)

### Generated contract: PolicyGrant

*Source batches: 2026-10-aws-aws-cdk-release-notes.*

- **2.273.0.** DataZone `PolicyGrant` requires `Detail` and `Principal`. Lambda `NetworkConnector.VpcEgressConfiguration` requires `NetworkProtocol` and `SecurityGroupIds`. [2.273.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.273.0)

### Generated contract: QueryLanguage

*Source batches: 2026-07.*

- In 2.261.0, remove `QueryLanguage` from the `ScheduledQueryConfiguration` of `AWS::CloudWatch::LogAlarm`. [2.261.0](https://github.com/aws/aws-cdk/compare/v2.260.0...v2.261.0)

### Generated contract: StackFleetAssociation.FleetName

*Source batches: 2026-10-aws-aws-cdk-release-notes.*

- **2.273.0.** AppStream `StackFleetAssociation.FleetName` and `StackFleetAssociation.StackName`, and AppSync `ApiCache.AtRestEncryptionEnabled` and `ApiCache.TransitEncryptionEnabled`, are immutable. [2.273.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.273.0)

### Generated contract: statusInfos

*Source batches: 2025-08.*

- In 2.212.0, remove `statusInfos` from `rds.CfnDBInstance` configurations and `singleSignOnApplicationArn` from `sagemaker.CfnDomain` configurations. Changing `name` on `cloudfront.CfnFunction` now requires resource replacement.

### Generated contract: Volume

*Source batches: 2026-10-aws-aws-cdk-release-notes.*

- **2.275.0.** FSx `Volume` makes `OntapConfiguration.AggregateConfiguration`, its `Aggregates` and `ConstituentsPerAggregate` fields, and `OntapConfiguration.VolumeStyle` immutable. [2.275.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.275.0)

## Removed resources, attributes, and experimental members

### Generated CloudFormation ID attributes

*Source batches: 2026-03.*

Version 2.241.0 removes the `Id` attribute from `AWS::CodeDeploy::DeploymentGroup`. Version 2.242.0 removes it from `AWS::SSM::MaintenanceWindow`. Update references to the generated `attrId` when upgrading. [2.241.0 release notes](https://github.com/aws/aws-cdk/compare/v2.240.0...v2.241.0) [2.242.0 release notes](https://github.com/aws/aws-cdk/compare/v2.241.0...v2.242.0)

### Removed CloudFormation ID attributes

*Source batches: 2025-07.*

Version 2.205.0 removes the `Id` attribute from `AWS::EC2::TrafficMirrorFilterRule`, `AWS::Kinesis::StreamConsumer`, and `AWS::Neptune::DBInstance`. Replace generated `attrId` references to these resources before upgrading.

### Removed CloudFormation Id attributes

*Source batches: 2026-09.*

Update generated `attrId` references for the following resources in 2.268.0. [2.268.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.268.0)

- `AWS::CertificateManager::Certificate`, `AWS::CodeBuild::SourceCredential`, and `AWS::DAX::ParameterGroup`.
- `AWS::DMS::Endpoint`, `AWS::DMS::EventSubscription`, and `AWS::DMS::ReplicationSubnetGroup`.
- `AWS::DocDB::DBClusterParameterGroup` and `AWS::DocDB::DBSubnetGroup`.
- `AWS::Glue::Classifier`, `AWS::Glue::Connection`, `AWS::Glue::CustomEntityType`, `AWS::Glue::DataQualityRuleset`, `AWS::Glue::MLTransform`, `AWS::Glue::SecurityConfiguration`, `AWS::Glue::TableOptimizer`, and `AWS::Glue::Workflow`.
- `AWS::MediaConvert::Preset`, `AWS::Route53::RecordSet`, and `AWS::SES::ReceiptRuleSet`.

### Removed CloudFormation L1 resources

*Source batches: 2026-09.*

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

*Source batches: 2025-03.*

Version 2.186.0 removes `redshiftserverless.CfnWorkgroup.attrWorkgroupMaxCapacity`, the `interactions` field of `SheetTextBoxProperty` on QuickSight `CfnAnalysis`, `CfnDashboard`, and `CfnTemplate`, and the `ssmParameterConfigurations` field of Image Builder `CfnDistributionConfiguration.DistributionProperty`.

## Shared resource references

### ARNs for resources in other environments

*Source batches: 2026-01.*

Starting in 2.234.0, `arnFor*` helpers that take a resource reference use that resource's environment when formatting the ARN. Synthesized ARNs for cross-account or cross-Region references can change on upgrade. [#36599](https://github.com/aws/aws-cdk/issues/36599)

### Batch and Backup reference types

*Source batches: 2026-01.*

In 2.234.0, `JobQueue.computeEnvironments[].computeEnvironment` exposes an `IComputeEnvironmentRef` and `BackupPlanRule.props.backupVault` exposes an `IBackupVaultRef`. Keep the original L2 construct or narrow the reference before calling methods specific to `IComputeEnvironment` or `IBackupVault`. [Batch #36522](https://github.com/aws/aws-cdk/issues/36522) [Backup #36415](https://github.com/aws/aws-cdk/issues/36415)

### Construct environment interface

*Source batches: 2025-11.*

Version 2.222.0 adds `IEnvironmentAware`. Accept this interface when a helper needs to retrieve a construct's deployment environment. [#35817](https://github.com/aws/aws-cdk/issues/35817)

### Construct references in L1 properties

*Source batches: 2025-11.*

In 2.227.0, pass a construct directly to a generated L1 property that accepts a resource reference for a known relationship. CDK resolves the reference when it synthesizes the template. [#35838](https://github.com/aws/aws-cdk/issues/35838)

### Encrypted-resource interface

*Source batches: 2026-02.*

In 2.237.0, `IEncryptedResource` extends `IEnvironmentAware`. Use `IEncryptedResource & IResource` or narrow with `Resource.isResource()` when you need `IResource` members. Pass an `IEnvironmentAware` to `GrantableResources.isEncryptedResource()`. [#36787](https://github.com/aws/aws-cdk/issues/36787)

### EventBridge reference types

*Source batches: 2026-01.*

In 2.235.0, type the result of `ApiDestination.fromApiDestinationAttributes()` as `IApiDestination`. `EventDestination.bus` now exposes an `IEventBusRef`, so narrow it to `IEventBus` when you need the full event bus interface. [#36535](https://github.com/aws/aws-cdk/issues/36535)

### Generated L1 import factories

*Source batches: 2025-09.*

Starting in 2.218.0, generated L1 constructs expose `from<Resource>Arn()` for ARN-based imports and `from<Resource><Prop>()` for imports by an identifying property.

### Generated L1 type guards

*Source batches: 2025-12.*

In 2.231.0, every generated L1 class has a static `isCfn<ResourceName>()` helper. Use it to narrow a construct to a specific L1 before changing its CloudFormation properties. [#36243](https://github.com/aws/aws-cdk/issues/36243)

```ts
if (s3.CfnBucket.isCfnBucket(child)) {
  child.versioningConfiguration = { status: 'Enabled' };
}
```

### Log group reference types

*Source batches: 2026-01.*

In 2.235.0, the log group members exposed through `FlowLogDestination.bind()` and `ICluster.executeCommandConfiguration` are typed as `ILogGroupRef`. Keep the original `ILogGroup` or narrow the reference when you need its methods. [#36566](https://github.com/aws/aws-cdk/issues/36566)

### Required AgentCore reference getters

*Source batches: 2026-02.*

In 2.238.0, custom implementations of the AgentCore interfaces must expose the corresponding resource reference getter. [#36803](https://github.com/aws/aws-cdk/issues/36803)

- `IGateway` → `gatewayRef`
- `IGatewayTarget` → `gatewayTargetRef`
- `IMemory` → `memoryRef`
- `IBedrockAgentRuntime` → `runtimeRef`
- `IRuntimeEndpoint` → `runtimeEndpointRef`
- `IBrowserCustom` → `browserCustomRef`
- `ICodeInterpreterCustom` → `codeInterpreterCustomRef`

### Resource-policy and encryption wrappers for L1 constructs

*Source batches: 2026-02.*

Version 2.239.0 adds wrappers for using L1 constructs with resource-policy and encrypted-resource APIs. [#36849](https://github.com/aws/aws-cdk/issues/36849)

### Shared L1 and L2 resource references

*Source batches: 2025-09.*

In 2.215.0, L1 and L2 constructs can expose shared resource interfaces. Accept the shared interface when your construct only needs a resource reference and should accept either construct level.
