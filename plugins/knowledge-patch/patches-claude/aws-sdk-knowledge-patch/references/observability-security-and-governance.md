# Observability, security, and governance

## CloudWatch, logging, and tracing

### Centralized log group tags (2026-08)

Set `TagPropagationConfiguration` on a CloudWatch Logs centralization rule to sync tags from source to destination log groups and configure how conflicting tags are resolved.

### CloudTrail recursive logging (2026-09-aws-aws-sdk-js-v3-release-notes)

Use the `RecursiveLogging` trail setting to suppress recursive events generated when CloudTrail delivers logs to the trail's destinations.

### CloudWatch alarm tags in notifications (2026-10-aws-aws-sdk-js-v3-release-notes)

Use `ActionConfiguration` with `PutMetricAlarm`, `PutCompositeAlarm`, or `PutLogAlarm` to include the alarm's tags in notifications and state-change events.

### CloudWatch alarm warm-up (2026-08-2)

Set an initial warm-up period when creating a metric or log alarm to allow time for metrics to arrive.

### CloudWatch anomaly detector identifiers (2026-07-2)

`PutAnomalyDetector` and `DescribeAnomalyDetectors` return `AnomalyDetectorId`. Use this ID to describe or delete an individual detector directly.

### CloudWatch log alarm group identifiers (2026-07-2)

You can omit `LogGroupIdentifiers` when configuring a log alarm.

### CloudWatch log-based alarms (2026-06)

Use `PutLogAlarm` to configure an alarm that evaluates CloudWatch Logs query results directly.

### CloudWatch Logs account retention (2026-10-aws-aws-sdk-js-v3-release-notes)

Use the retention policy type with `PutAccountPolicy` to set default log retention across an account. Run the policy in dry-run mode to preview its impact before applying it.

### CloudWatch Logs index categories (2026-08)

`DescribeFieldIndexes` can filter and identify field indexes in the `DEFAULT`, `CUSTOM`, `AUTO`, and `INACTIVE` categories.

### CloudWatch Logs lookup tables from queries (2026-07-2)

Pass `queryId` to create or update a lookup table from a Logs query result. Set a lookup table as a scheduled query destination to refresh it on each run.

### CloudWatch Logs query result count (2026-08-2)

Read `resultCount` in the query statistics from `GetQueryResults` for the final output row count after aggregation and filtering.

### CloudWatch Logs storage tier policies (2026-07)

Use `PutStorageTierPolicy` and `GetStorageTierPolicy` to configure and read account-level Intelligent Tiering for infrequently accessed logs.

### CloudWatch metric collection and enrichment (2026-09-aws-aws-sdk-js-v3-release-notes)

Use `CreateResourceMetricsConfiguration`, `GetResourceMetricsConfiguration`, `UpdateResourceMetricsConfiguration`, and `DeleteResourceMetricsConfiguration` to manage detailed metric collection for a resource. Use include and exclude filters on `StartOTelEnrichment` to select metric namespaces, and `UpdateOTelEnrichment` to change the enrichment configuration.

### CloudWatch Omni context graphs (2026-09-aws-aws-sdk-js-v3-release-notes)

The `@aws-sdk/client-cloudwatchomni` client reaches general availability in 3.1138.0. Observability Admin can centralize context graphs across accounts for resource discovery and use dataset integrations to make logs available in CloudWatch datasets.

### CloudWatch Omni monitoring and account setup (2026-11-aws-aws-sdk-js-v3-release-notes-2)

CloudWatch Omni supports SLOs, agent and application evaluation experiments, lookup tables, and in-service feedback. Observations for anomaly monitoring is in preview, and a new operation creates the IAM roles required before setting up a space in an organization member account.

### CloudWatch OTel tag enrichment default (2026-11-aws-aws-sdk-js-v3-release-notes-1)

`EnableTagEnrichment` defaults to `true`, adding resource ARN and tag labels to vended metrics for PromQL. Set it to `false` for basic enrichment without resource tags.

### CloudWatch wall-clock alarm windows (2026-06)

CloudWatch alarms can use evaluation windows aligned to the wall clock. Daily and weekly periods support an optional time zone.

### Managed Prometheus collector destinations (2026-07-2)

Managed collectors support CloudWatch dataset destinations and an OpenSearch Service exporter.

### Observability Admin telemetry rules (2026-07-2)

Account and organization telemetry rules can enable ALB and Bedrock Knowledge Base logs and support customer-managed KMS keys.

### Synthetics canary environment encryption (2026-07)

Configure a customer-managed KMS key on a canary to encrypt its Lambda environment variables at rest.

### X-Ray Transaction Search log encryption (2026-10-aws-aws-sdk-js-v3-release-notes)

Supply a customer-managed KMS key ARN in `CloudWatchLogsConfiguration.SpansLogGroupKmsKeyId` when calling `UpdateTraceSegmentDestination`. X-Ray applies the key when it creates the spans log group.

## IAM, identity, and account access

### Account Access credentials for users (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Use `@aws-sdk/client-account-access-runtime` for user-portal operations that list role assignments and retrieve credentials for roles assigned through IAM Account Access Manager.

### Account Access throttling exceptions (2026-08-2)

The Account Access client models throttling exceptions on operations that previously omitted them.

### Account primary contact phone verification (2026-09-aws-aws-sdk-js-v3-release-notes)

Call `SendPhoneNumberVerification` to send a one-time SMS code, then `VerifyPhoneNumber` to validate it. Read the verification status from `GetContactInformation`.

### IAM access troubleshooter preview (2026-08-2)

Supported access-denied messages include an identifier that the IAM access troubleshooter uses to retrieve detailed policy evaluations. The preview is available in US East (N. Virginia).

### IAM account access manager client (2026-08)

Use `@aws-sdk/client-account-access` to map IAM roles to users and groups in IAM Identity Center.

### IAM console session duration (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Use `MaxSignInSessionDuration` on IAM roles and login profiles to limit a principal's console sign-in session. The role APIs expose it through `CreateRole`, `UpdateRole`, and `GetRole`.

### IAM CredentialBroker clients (2026-11-aws-aws-sdk-js-v3-release-notes-2)

Use `@aws-sdk/client-credentialbroker-control` to configure broker resources and `@aws-sdk/client-credentialbroker` to obtain OAuth access tokens or API keys for external systems, including on behalf of users.

### IAM Identity Center instance listing (2026-10-aws-aws-sdk-js-v3-release-notes)

Use `RegionScope` on `ListInstances` to select the current Region or all Regions.

### IAM Identity Center instance replication (2026-06)

`ListInstances` returns `PrimaryRegion` and `Regions` for discovering where an Identity Center instance is replicated.

### IAM Identity Center network controls (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Require access to an Identity Center instance and its managed applications to come through VPC endpoints in your organization. The policy can narrow access by VPC or IP range and define application exceptions.

### IAM Policy Simulator SCP behavior (2026-07-2)

The simulator evaluates service control policy conditions and resource scoping, reports cross-account decisions, and returns `explicitDeny` for explicit SCP denials.

### Identity Center instance metadata (2026-09-aws-aws-sdk-js-v3-release-notes)

`DescribeInstance` now returns `PrimaryRegion` and `Regions` for replicated instances. Both `DescribeInstance` and `ListInstances` return `IdentityStoreArn`.

### Identity Center organization instances (2026-07-2)

Create an organization-level instance with or without multi-account permissions. Enabling multi-account permissions during creation or later provisions the required service-linked roles.

### Identity Store access and concurrency (2026-09-aws-aws-sdk-js-v3-release-notes)

Use network access controls to restrict Identity Store API and SCIM access to trusted networks. User and group resource revisions support optimistic locking, and requests can identify resources by ARN.

### Roles Anywhere certificate revocation checks (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Enable `crlDpRevocationEnabled` to check revocation automatically using the CRL distribution points in X.509 certificates.

### Roles Anywhere resource aliases (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Assign a unique alias to a trust anchor, profile, or certificate revocation list. Use the resulting alias ARN wherever the resource identifier is accepted, including `CreateSession`.

### Sign-In bearer tokens from IAM credentials (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Use `CreateBearerToken` to exchange IAM credentials for a bearer token accepted by supported services.

### Sign-In OAuth operations authenticated with IAM (2026-07)

Use `CreateOAuth2TokenWithIAM` for the OAuth 2.0 client credentials grant, `IntrospectOAuth2TokenWithIAM` to inspect a token, and `RevokeOAuth2TokenWithIAM` to revoke one.

### Sign-In OAuth token exchange (2026-10-aws-aws-sdk-js-v3-release-notes)

The Sign-In client supports the RFC 8693 grant for exchanging an identity provider's JWT for a short-lived access token to supported services.

### STS scoped credentials (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Use `GetScopedCredentials` to reduce the permissions and duration of an existing session.

### STS session token sizing (2026-09-aws-aws-sdk-js-v3-release-notes)

STS raises the maximum session token size to 4,096 bytes and removes the packed policy size limit. Use `MinimumSessionTokenSize` to request a minimum and read `SessionTokenSize` and `SessionTokenUtilization` from the response. `PackedPolicySize` is deprecated.

### SupportAuthZ client (2026-06)

The JavaScript v3 SDK adds `@aws-sdk/client-supportauthz` in 3.1077.0.

### Trusted identity propagation for IAM federation (2026-11-aws-aws-sdk-js-v3-release-notes-1)

STS expands trusted identity propagation to IAM federation and IAM Roles Anywhere. Configure it for IAM SAML or OIDC providers, or set `tipConfiguration` on a Roles Anywhere profile to include X.509 identities in sessions as origin identity condition keys.

## Organization governance and resource discovery

### Config managed conformance packs (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Set `Source` and `Scope` on `PutConformancePack` for managed packs. `DescribeConformancePacks` and `DescribeConformancePackStatus` expose the pack type and support a type filter.

### Config tags on organization resources (2026-07)

Set tags at creation with `PutOrganizationConfigRule` and `PutOrganizationConformancePack`.

### Config third-party cloud connectors (2026-07)

Manage third-party cloud connectors with `PutConnector`, `GetConnector`, `DeleteConnector`, and `ListConnectors`. Use `PutThirdPartyServiceLinkedConfigurationRecorder` to create the corresponding service-linked recorder.

### Organizations free-text validation (2026-07-2)

Free-text inputs that match common cross-site scripting patterns can cause `InvalidInputException`.

### Organizations invitation party types (2026-08)

For `InviteAccountToOrganization`, set the handshake party type to `ACCOUNT` or `EMAIL`. The `ORGANIZATION` type is valid only in responses.

### Resource Explorer CloudFormation resource types (2026-06)

`Search` and `ListSupportedResourceTypes` return CloudFormation resource type fields.

### Service Quotas adjustment scope (2026-09)

Read `QuotaContext.AdjustableAtLevel` to determine whether a quota is adjustable at the account or resource level.

## Threat detection and network security

### GuardDuty AI Analyst detector option (2026-07)

The GuardDuty detector model adds an AI Analyst enum option. Update code that validates detector values against a fixed list.

### GuardDuty custom detection rules (2026-09)

GuardDuty adds APIs for custom detection rules, including management of rule associations and organization-level configuration.

### GuardDuty filter lifecycle metadata (2026-07-2)

`GetFilter` returns `createdAt` and `updatedAt` timestamps and a version number that increments on each update.

### GuardDuty finding sequence activities

Starting in 3.1126.0, GuardDuty findings can include Sequence Activities.

### GuardDuty guardrail finding migration (2026-07-2)

Read the guardrails list in AI Protection findings. The singular `GuardrailArn` and `GuardrailVersion` fields are deprecated.

### GuardDuty organization policies (2026-09-aws-aws-sdk-js-v3-release-notes)

Organizations supports policy operations for the GuardDuty policy type. In GuardDuty, `GetDetector` and `GetMemberDetectors` report whether a feature is managed by a GuardDuty policy.

### Inspector2 Azure coverage and member settings (2026-07)

Inspector2 extends vulnerability management to Azure virtual machines, container registries, and function apps. Scan settings can be configured per member account.

### Inspector2 code security list responses (2026-07-2)

Inspector2 removes `Tags` from the code security integration and scan configuration list results.

### Inspector2 scan options (2026-07-2)

Inspector2 adds 3-day and 7-day ECR rescan durations and accepts Windows paths for deep inspection.

### Network Firewall proxy migration (2026-11-aws-aws-sdk-js-v3-release-notes-1)

The Firewall Proxy API is available starting in 3.1169.0. That release deprecates the Egress Proxy API.

### Network Firewall status handling

Version 3.1119.0 adds a firewall status enum value. If your code validates or switches on firewall status, handle values outside the earlier enum set.

### Network Security Manager client (2026-09-aws-aws-sdk-js-v3-release-notes)

Version 3.1139.0 introduces `@aws-sdk/client-network-security-manager` for centrally configuring and enforcing network security policies across accounts in an organization.

### Security Agent code-review budgets (2026-08)

Security Agent supports setting a maximum task-hour budget for a code review.

### Security Agent test certificates (2026-08-2)

Security Agent supports configuring private and self-signed certificates for penetration tests.

### Security Hub feature trial statuses (2026-08)

`ListFreeTrialStatusesV2` returns trial statuses for Security Hub and its opt-in features.

### WAF automatic challenge script injection (2026-10-aws-aws-sdk-js-v3-release-notes)

For Targeted Bot Control, ATP, or ACFP managed rule groups, enable automatic Challenge JavaScript SDK injection to have CloudFront insert the script tag into HTML responses.

### WAF cross-Region analytics (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Use `AnalyticsConfig` on `CreateWebACL` or `UpdateWebACL` to control cross-Region security analytics. Enabling it authorizes transfer and storage of full request logs outside the web ACL's Region.

### WAF pre-parse text transformations (2026-07-2)

Use `PreParseTextTransformations` to normalize the raw query string before parsing when the rule's `FieldToMatch` uses `SingleQueryArgument` or `AllQueryArguments`.

## Cognito

### Cognito administrator TOTP removal (2026-08-2)

Use `AdminDeleteSoftwareToken` to remove a user's registered TOTP software token from a user pool.

### Cognito app client registration and secrets (2026-11-aws-aws-sdk-js-v3-release-notes-1)

User pools support dynamic client registration and OAuth Client ID Metadata Documents, which let a client use an HTTPS URL as its client ID without prior registration. App client secrets can be stored in Secrets Manager.

### Cognito app client tokens and terms (2026-08-3)

Call `GetClientToken` for machine-to-machine authentication through the SDK. Use `DescribeTermsByClient` to look up the terms associated with a user-pool app client from the client identifier.

### Cognito authentication context and step-up (2026-10-aws-aws-sdk-js-v3-release-notes)

User Pools can include the OIDC authentication context class reference (`acr`) and authentication methods reference (`amr`) claims in access and ID tokens. Use the existing authentication APIs for step-up authentication.

### Cognito point-in-time restore (2026-11-aws-aws-sdk-js-v3-release-notes-1)

User pools support restoring user data to a point in time.

### Cognito SMS delivery and authentication factors (2026-07-2)

Set `EumsSms` in `SmsConfigurationType` to deliver user pool MFA and verification texts through End User Messaging. Call `AdminGetUserAuthFactors` to inspect a user's configured factors, including password, SMS, email, and TOTP.

### Cognito User Pools provisioned rate limits (2026-07)

Use `GetProvisionedLimit` and `UpdateProvisionedLimit` to read and change provisioned User Pools API rate limits.

### Cognito user-pool session management (2026-11-aws-aws-sdk-js-v3-release-notes-1)

The user-pool APIs let users and administrators list and revoke active sessions. Configure session tracking, per-user session limits, and SSO session validity per app client.

### Cognito user-pool token exchange (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Cognito user pools support RFC 8693 token exchange. A service can exchange a user's token for one with the scope and audience of a downstream service.

## Keys, secrets, and certificates

### ACM certificate validation migration (2026-08)

ACM supports switching an existing email-validated certificate to DNS validation.

### ACM organization certificate management (2026-11-aws-aws-sdk-js-v3-release-notes-2)

ACM supports certificate inventory and certificate actions across an organization. It also introduces the Essentials and Pro plans.

### KMS keys shared through RAM (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Use `ResourceOwners` on `ListKeys` to select keys owned by your account (`SELF`), keys shared through Resource Access Manager, or both.

### KMS post-quantum key encapsulation (2026-10-aws-aws-sdk-js-v3-release-notes)

KMS supports ML-KEM keys for establishing a shared secret between two parties, using the mechanism specified in FIPS 203.

### Private CA PSS signing (2026-08)

Private CA supports the RSASSA-PSS signature scheme.

### Secrets Manager cross-account replication (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Use `AssociateCrossAccountReplica` and `DisassociateCrossAccountReplica` to manage replicas across accounts. `CreateSecret` accepts `CrossAccountPrimaryARN`, `DescribeSecret` reports cross-account replication status. Use `ListResourcePolicies` to enumerate policies, and `PolicyName` to identify a policy in the resource policy APIs.

### UnionPay session key derivation (2026-07-2)

Payment Cryptography Data accepts UnionPay session key derivation in `GenerateAuthRequestCryptogram`, `VerifyAuthRequestCryptogram`, `GenerateMac`, and `VerifyMac`.
