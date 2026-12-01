# Networking, APIs, and Edge

## API Gateway REST APIs

### API Gateway access log destination drift

*Source batches: 2026-10-aws-aws-cdk-release-notes.*

In 2.274.0, CDK synthesizes the CloudWatch Logs access log destination ARN in the form API Gateway reports for a REST `Stage`, preventing persistent drift on that property. [#38816](https://github.com/aws/aws-cdk/issues/38816)

### API Gateway proxy path parameters

*Source batches: 2026-11-aws-aws-cdk-release-notes.*

Starting in 2.278.0, call `resource.addProxy({ autoConfigurePathParameter: false })` to disable automatic configuration of the greedy `proxy` path parameter on a REST API proxy resource. [#37124](https://github.com/aws/aws-cdk/issues/37124)

### Binary media types for OpenAPI REST APIs

*Source batches: 2025-11.*

In 2.222.0, set `binaryMediaTypes: ['image/png']` on `SpecRestApi` to configure which content types the REST API handles as binary.

### Dual-stack REST APIs

*Source batches: 2025-05.*

In 2.195.0, API Gateway REST APIs can use dual-stack endpoint addressing to accept both IPv4 and IPv6 traffic.

### OpenAPI import mode on SpecRestApi

*Source batches: 2025-04.*

In 2.192.0, use `mode: apigateway.RestApiMode.MERGE` on `SpecRestApi` to merge the imported API definition. Use `RestApiMode.OVERWRITE` to replace the definition.

### REST API endpoint configuration

*Source batches: 2025-03.*

In 2.182.0, `endpointConfiguration` moves to `RestApiBaseProps`. A `SpecRestApi` can now set `endpointConfiguration: { types: [apigateway.EndpointType.REGIONAL] }`.

### REST API response streaming

*Source batches: 2025-11.*

In 2.230.0, set `responseTransferMode: apigateway.ResponseTransferMode.STREAM` on a REST API integration to stream the response to the client. [#36155](https://github.com/aws/aws-cdk/issues/36155)

### Step Functions error responses through API Gateway

*Source batches: 2025-08.*

Version 2.212.0 fixes the JSON emitted for Step Functions integration errors. These responses can now reach clients without a secondary HTTP 500 caused by malformed JSON.

### TLS 1.3 policies for REST API domains

*Source batches: 2026-03.*

Version 2.242.0 adds TLS 1.3 security policy options for API Gateway REST API custom domains. Select the policy on the domain. [#36303](https://github.com/aws/aws-cdk/issues/36303)

## CloudFront distributions and origins

### CloudFront address family for Lambda Function URL origins

*Source batches: 2025-10.*

In 2.220.0, set `ipAddressType` on a Lambda Function URL origin to select the address family CloudFront uses when connecting to the function.

### CloudFront distributions for HTTPS redirects

*Source batches: 2025-12.*

In 2.233.0, enabling the feature flag for `route53-patterns.HttpsRedirect` makes the construct use CloudFront `Distribution` for its redirect endpoint. [#34312](https://github.com/aws/aws-cdk/issues/34312)

### CloudFront gRPC

*Source batches: 2025-02.*

In 2.180.0, enable `enableGrpc: true` on the cache behavior that serves gRPC. Allow all HTTP methods on that behavior and enable HTTP/2 on the distribution.

### CloudFront HostHeaderOnly origin request policy

*Source batches: 2026-07.*

Starting in 2.262.0, CDK exposes the `Managed-HostHeaderOnly` origin request policy. Use it when the origin needs the viewer's `Host` header. [#38236](https://github.com/aws/aws-cdk/issues/38236)

### CloudFront HTTP origin port validation

*Source batches: 2026-07-2.*

Starting in 2.262.0, `HttpOrigin` checks the ranges of `httpPort` and `httpsPort`, so out-of-range values are caught before deployment. [#37872](https://github.com/aws/aws-cdk/issues/37872)

### CloudFront minimum TLS version warning

*Source batches: 2026-08.*

Starting in 2.264.0, CDK warns when a CloudFront distribution sets `minimumProtocolVersion` without a viewer certificate. Supply `certificate` to configure a custom minimum TLS version. [#37250](https://github.com/aws/aws-cdk/issues/37250)

### CloudFront missing-object responses

*Source batches: 2025-01.*

In 2.177.0, add `cloudfront.AccessLevel.LIST` alongside `READ` in an S3 origin's `originAccessLevels` so requests for missing objects can receive HTTP 404.

### CloudFront origin access control signing

*Source batches: 2026-10-aws-aws-cdk-release-notes.*

Version 2.274.0 adds the `sigv4a` signing protocol and the `always-amz-auth` signing behavior for origin access control. In 2.275.0, an origin access control can combine `SigningProtocol: sigv4a` with `SigningBehavior: always-amz-auth`. [#38629](https://github.com/aws/aws-cdk/issues/38629) [#39196](https://github.com/aws/aws-cdk/issues/39196) [#39216](https://github.com/aws/aws-cdk/issues/39216)

### CloudFront origin timeout validation

*Source batches: github-releases.*

CDK 2.267.0 accepts valid `readTimeout` and `keepaliveTimeout` values in `aws-cloudfront-origins` that older releases rejected at synthesis. [#38432](https://github.com/aws/aws-cdk/issues/38432)

### CloudFront origin-group selection

*Source batches: 2025-02.*

In 2.178.0, use origin-group selection criteria for media-quality-based origin selection on a CloudFront distribution serving MediaPackage content.

### CloudFront reads of versioned S3 objects

*Source batches: 2025-02.*

In 2.180.0, add `cloudfront.AccessLevel.READ_VERSIONED` to an S3 origin's `originAccessLevels` when the origin needs to retrieve a specific version of an object.

### CloudFront response completion timeout

*Source batches: 2025-09.*

In 2.216.0, set an origin response completion timeout to cap how long CloudFront waits for the complete origin response.

### CloudFront VPC origins

*Source batches: 2025-02.*

In 2.180.0, a distribution can use a private load balancer or EC2 instance as a VPC origin. For an existing private ALB, set the behavior's origin to `origins.VpcOrigin.withApplicationLoadBalancer(alb)`.

### Feature-flagged CloudFront Functions runtime

*Source batches: 2026-03.*

Starting in 2.245.0, the CloudFront Functions runtime feature flag changes the default JavaScript runtime to 2.0 when the function leaves its runtime unspecified. Set the runtime explicitly when a function must stay on 1.0. [#35941](https://github.com/aws/aws-cdk/issues/35941)

### HTTPS redirects for CloudFront behaviors

*Source batches: 2026-10-aws-aws-cdk-release-notes.*

Version 2.273.0 introduces `REDIRECT_TO_HTTPS` as the default viewer protocol policy for `Distribution` behaviors. Set `viewerProtocolPolicy: cloudfront.ViewerProtocolPolicy.ALLOW_ALL` explicitly on a behavior that must continue serving HTTP. [#38721](https://github.com/aws/aws-cdk/issues/38721)

### IP address family for CloudFront HTTP origins

*Source batches: 2025-09.*

In 2.218.0, configure the IP address type on an HTTP origin to select the address family CloudFront uses to connect to it.

### Lambda Function URL origin permissions

*Source batches: 2026-10-aws-aws-cdk-release-notes.*

In 2.273.0, CloudFront's Lambda Function URL origin adds the required Lambda permissions when using origin access control. [#35919](https://github.com/aws/aws-cdk/issues/35919)

### Tokenized CloudFront cache policy names

*Source batches: 2026-05.*

Starting in 2.253.0, `cachePolicyName` can accept unresolved tokens without failing synth-time length validation. [#37751](https://github.com/aws/aws-cdk/issues/37751)

## HTTP and WebSocket APIs

### API Gateway HTTP routes backed by SQS

*Source batches: 2025-02.*

In 2.179.0, use `HttpSqsIntegration` from the API Gateway v2 integrations module to enqueue requests directly from an HTTP API route.

### Consolidated Lambda integration permissions

*Source batches: 2025-11.*

In 2.224.0, REST and HTTP API Lambda integrations can opt in to sharing an invoke permission across methods or routes for the same function. This reduces the number of statements in the function's resource policy. [#36021](https://github.com/aws/aws-cdk/issues/36021)

### Dual-stack API Gateway v2 domains

*Source batches: 2025-05.*

In 2.196.0, API Gateway v2 custom domain names can be configured for dual-stack addressing to accept both IPv4 and IPv6 traffic.

### Dual-stack HTTP and WebSocket APIs

*Source batches: 2025-04.*

In 2.189.0, API Gateway v2 `HttpApi` and `WebSocketApi` can set `ipAddressType: apigatewayv2.IpAddressType.DUAL_STACK` to accept both IPv4 and IPv6 traffic.

### HTTP API EventBridge integrations

*Source batches: 2026-01, 2026-05.*

In 2.235.0, the API Gateway v2 integrations module supports `PutEvents` for EventBridge. Use the integration on an HTTP API route to publish events directly to an event bus. [#35766](https://github.com/aws/aws-cdk/issues/35766)

Starting in 2.253.0, the default parameter mapping for `HttpEventBridgeIntegration` includes `EventBusName`. [#36780](https://github.com/aws/aws-cdk/issues/36780)

### HTTP API stage access logging

*Source batches: 2025-04.*

In 2.190.0, configure access logging directly on an API Gateway v2 `HttpStage` to record requests to that stage.

### Imported API Gateway v2 custom domains

*Source batches: 2026-01.*

Starting in 2.235.1, `fromDomainNameAttributes()` uses the custom hostname as the imported domain's name. This matters when an API mapping references the imported domain. [#36710](https://github.com/aws/aws-cdk/issues/36710)

### Imported HTTP API endpoints

*Source batches: 2026-01.*

Upgrade from 2.234.0 to 2.234.1 or later if an imported `HttpApi` fails with `apiEndpoint is not configured on the imported HttpApi` following the interface change. Version 2.234.1 reverts that change. [#36623](https://github.com/aws/aws-cdk/issues/36623)

### Invocation roles for API Gateway v2 Lambda authorizers

*Source batches: 2026-04.*

Starting in 2.247.0, configure an IAM role for API Gateway v2 to assume when it invokes a Lambda authorizer. [#35706](https://github.com/aws/aws-cdk/issues/35706)

### Shared WebSocket Lambda integrations

*Source batches: 2026-09-aws-aws-cdk-release-notes.*

In 2.270.0, API Gateway WebSocket routes sharing the same Lambda integration receive the Lambda invocation permissions for each route. [#38154](https://github.com/aws/aws-cdk/issues/38154)

### WebSocket API schema validation

*Source batches: 2025-09.*

In 2.216.0, set `disableSchemaValidation: true` on `WebSocketApi` to turn off schema validation.

### WebSocket API usage plans and keys

*Source batches: 2025-08.*

Version 2.212.0 adds usage plans and API keys to the API Gateway v2 `WebSocketApi` L2. Associate the WebSocket stage and client keys with a usage plan, then set `apiKeyRequired: true` on the routes that require a key.

### WebSocket stage access logs

*Source batches: 2025-11.*

In 2.222.0, set `accessLogSettings` on `WebSocketStage` to configure the destination and format for access logs. [#34766](https://github.com/aws/aws-cdk/issues/34766)

## Load balancers and listeners

### Application Load Balancer JWT verification

*Source batches: 2026-04.*

Starting in 2.247.0, configure an Application Load Balancer listener to verify JWTs before forwarding requests to targets. [#36099](https://github.com/aws/aws-cdk/issues/36099)

### Default security groups for Network Load Balancers

*Source batches: 2025-11.*

In 2.222.0, opt in to the feature flag to have CDK configure a security group by default for a new Network Load Balancer. [#34675](https://github.com/aws/aws-cdk/issues/34675)

### Disabling invalid-header dropping on an Application Load Balancer

*Source batches: 2026-07.*

Starting in 2.262.0, you can turn off invalid-header dropping on an existing Application Load Balancer by changing `dropInvalidHeaderFields` from `true` to `false`. [#36483](https://github.com/aws/aws-cdk/issues/36483)

### IPv6 ingress for ALBs without public IPv4

*Source batches: 2025-01.*

In 2.176.0, enable `@aws-cdk/aws-elasticloadbalancingv2:albDualstackWithoutPublicIpv4SecurityGroupRulesDefault` in CDK context so open ALB listeners with `DUAL_STACK_WITHOUT_PUBLIC_IPV4` add IPv6 ingress rules. The unflagged change was reverted in 2.174.0.

### Load balancer target group health thresholds

*Source batches: 2025-09.*

In 2.216.0, CDK supports target group health attributes for configuring how many healthy targets a group needs before failover behavior takes effect.

### Minimum load balancer capacity

*Source batches: 2025-02.*

In 2.179.0, a load balancer can reserve a minimum number of capacity units to prepare for an expected traffic increase.

### Multi-value headers for Lambda target groups

*Source batches: 2025-05.*

In 2.196.0, an Application Load Balancer target group with a Lambda target can enable multi-value headers so the integration can carry multiple values for the same header name.

### Network Load Balancer subnet mappings

*Source batches: 2025-04.*

In 2.190.0, use `subnetMappings` on a `NetworkLoadBalancer` to configure the address for each subnet, such as assigning an Elastic IP to a public subnet mapping.

### Regex for load balancer listener conditions

*Source batches: 2026-11-aws-aws-cdk-release-notes.*

Starting in 2.278.0, Application Load Balancer listener rules can use regular expressions in their conditions. [#36384](https://github.com/aws/aws-cdk/issues/36384)

### RFC 9151 load balancer security policies

*Source batches: 2026-11-aws-aws-cdk-release-notes.*

Starting in 2.278.0, choose an RFC 9151 (CNSA 1.0) SSL security policy on an Application Load Balancer HTTPS listener or a Network Load Balancer TLS listener. [#38700](https://github.com/aws/aws-cdk/issues/38700)

## Route 53 records and hosted zones

### Accelerated recovery for public hosted zones

*Source batches: 2026-04.*

Starting in 2.251.0, you can opt a Route 53 public hosted zone into accelerated recovery from CDK. [#36358](https://github.com/aws/aws-cdk/issues/36358)

### Elastic Beanstalk aliases with token endpoints

*Source batches: 2025-05.*

In 2.195.0, an Elastic Beanstalk Route 53 alias target can take an explicit `hostedZoneId` when its endpoint is a token. If omitted, CDK derives the ID from the stack region or endpoint URL.

### Route 53 alias record TTL warnings

*Source batches: 2025-06.*

In 2.202.0, CDK warns when a `RecordSet` specifies `ttl` with an alias target. Omit `ttl` so the alias uses the target's TTL.

### Route 53 ARecord deletion option deprecated

*Source batches: 2025-08.*

In 2.209.0, `route53.ARecord` deprecates `deleteExisting`, which deletes a matching DNS record before creating the managed record. Avoid relying on this option when moving an existing record under stack management.

### Route 53 CIDR routing

*Source batches: 2025-05.*

In 2.196.0, use `cidrRoutingConfig` on a Route 53 record to associate it with a CIDR collection location for IP-based DNS routing.

### Route 53 failover records

*Source batches: 2025-12.*

In 2.233.0, Route 53 record-set constructs support failover routing. Configure primary and secondary records with the same DNS name and record type to let Route 53 switch targets based on health. [#35909](https://github.com/aws/aws-cdk/issues/35909)

### Route 53 Resolver firewall association updates

*Source batches: 2026-09-aws-aws-cdk-release-notes.*

Starting in 2.269.0-alpha.0, `FirewallRuleGroupAssociation` applies `mutationProtection` and `name` on redeployment. A value of `mutationProtection: true` blocks subsequent updates or deletion until protection is disabled, and applying a supplied `name` can replace the association. [#38795](https://github.com/aws/aws-cdk/issues/38795)

### Route 53 service binding records

*Source batches: 2025-09.*

In 2.216.0, Route 53 has dedicated constructs for SVCB and HTTPS records. Use them to publish service endpoints and connection parameters in a hosted zone.

### Zone-scoped Route 53 delegation grants

*Source batches: 2025-11.*

In 2.225.0, specify the allowed delegated zone names when calling `grantDelegation()` to restrict the grantee to those zones. [#35129](https://github.com/aws/aws-cdk/issues/35129)

## VPC addressing, endpoints, and routes

### ACM and Private CA interface endpoints

*Source batches: 2025-12.*

In 2.233.0, the EC2 interface endpoint service definitions include ACM and ACM Private CA. Choose the corresponding service when adding an interface endpoint for private access from a VPC. [#35890](https://github.com/aws/aws-cdk/issues/35890)

### AgentCore interface endpoints

*Source batches: 2025-10.*

Version 2.220.0 adds `BEDROCK_AGENTCORE` and `BEDROCK_AGENTCORE_GATEWAY` to `InterfaceVpcEndpointAwsService` for private access to those services from a VPC.

```ts
vpc.addInterfaceEndpoint('AgentCoreGateway', {
  service: ec2.InterfaceVpcEndpointAwsService.BEDROCK_AGENTCORE_GATEWAY,
});
```

### BYOIP IPv6 on VpcV2

*Source batches: 2025-01.*

In 2.177.0, the `VpcV2` construct supports using a bring-your-own IPv6 address range for a VPC.

### Client VPN session reconnection

*Source batches: 2025-10.*

In 2.220.0, a Client VPN endpoint can control whether clients automatically reconnect when their VPN session times out.

### Cloud WAN routes

*Source batches: 2025-11.*

In 2.223.0, an EC2 route can target a Cloud WAN core network. Use the core network as the next hop in the VPC route table. [#35008](https://github.com/aws/aws-cdk/issues/35008)

### Cross-Region VPC endpoints

*Source batches: 2025-08.*

In 2.211.0, `ec2.CfnVPCEndpoint` accepts `serviceRegion` for cross-Region PrivateLink connections. For example, use `serviceRegion: 'us-west-2'` on an interface endpoint when its endpoint service is in `us-west-2`.

### Gateway endpoint address and DNS types

*Source batches: 2026-08-2.*

Starting in 2.265.0, set `ipAddressType` and `dnsRecordIpType` on a `GatewayVpcEndpoint` to configure the endpoint's IP address family and DNS record type, respectively. [#37900](https://github.com/aws/aws-cdk/issues/37900)

### Interface endpoint service definitions

*Source batches: 2025-03.*

In 2.183.0, `ec2.InterfaceVpcEndpointAwsService` adds service definitions for Location Service, WAFv2, EMR Serverless, and Security Lake for use with `vpc.addInterfaceEndpoint`.

### Prefix lists as security-group peers

*Source batches: 2025-06.*

In 2.200.0, `ec2.PrefixList` implements `IPeer`. Pass a prefix list directly to an ingress or egress rule, for example `securityGroup.addEgressRule(prefixList, ec2.Port.tcp(443))`.

### Regional NAT gateways

*Source batches: 2026-09-aws-aws-cdk-release-notes.*

Starting in 2.272.0, CDK supports regional EC2 NAT gateways for VPC egress across Availability Zones. [#36538](https://github.com/aws/aws-cdk/issues/36538)

### Secondary VPC CIDRs outside RFC 1918

*Source batches: 2026-10-aws-aws-cdk-release-notes.*

Starting in 2.274.0-alpha.0, the EC2 alpha VPC construct accepts valid secondary CIDR blocks outside RFC 1918. [#36873](https://github.com/aws/aws-cdk/issues/36873)

### Subnet CIDRs from VPC IPAM

*Source batches: 2026-11-aws-aws-cdk-release-notes.*

Starting in 2.278.0, the EC2 `Subnet` construct can allocate its CIDR from a VPC IP Address Manager pool. [#38810](https://github.com/aws/aws-cdk/issues/38810)

### VPC endpoint names in the European Sovereign Cloud

*Source batches: 2026-01.*

In 2.234.0, the ECR and API Gateway interface VPC endpoint service definitions use the `eu.amazonaws` prefix in `eusc-de-east-1`. [#36471](https://github.com/aws/aws-cdk/issues/36471)
