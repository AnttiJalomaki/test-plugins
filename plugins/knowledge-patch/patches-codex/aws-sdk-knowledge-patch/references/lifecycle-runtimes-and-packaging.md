# Lifecycle, runtimes, and packaging

## JavaScript packaging and client availability

### JavaScript v3 bundler entry points (2026-06)

Starting in 3.1076.0, configure bundlers to resolve the SDK's `dist-es` build. The `dist-cjs` build dropped bundler support, and 3.1077.0 removes the remaining React Native instructions for bundling it.

### Lookout for Equipment deprecation (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Lookout for Equipment reached end of support on October 7, 2026. Version 3.1162.0 marks all client operations as deprecated.

### Removed FinSpace and TNB clients (2026-10-aws-aws-sdk-js-v3-release-notes)

Version 3.1155.0 drops `@aws-sdk/client-finspace`, `@aws-sdk/client-finspace-data`, and `@aws-sdk/client-tnb` from the SDK release following their service shutdowns.

### Removed JavaScript v3 clients (2026-06)

The 3.1077.0 release removes `@aws-sdk/client-iot-events`, `@aws-sdk/client-iot-events-data`, `@aws-sdk/client-panorama`, and `@aws-sdk/client-simspaceweaver` from the SDK release.

### TypeScript submodule resolution (2026-07-2)

The 3.1087.0–3.1088.0 changes add `typesVersions` entries for resolving SDK submodule declarations in TypeScript.

### Untyped clients from Smithy models (2026-09-aws-aws-sdk-js-v3-release-notes)

The 3.1129.0 dynamic client can construct an untyped service client from a Smithy JSON AST at runtime. [Release change](https://github.com/aws/aws-sdk-js-v3/pull/8270)

## Wire protocols and client generation

### Mail Manager protocol support (2026-07)

The Mail Manager client adds Smithy RPC v2 CBOR alongside JSON 1.0. Account for CBOR when inspecting or decoding SDK traffic.

### Smithy RPC protocols (2026-10-aws-aws-sdk-js-v3-release-notes)

Version 3.1148.0 adds Smithy RPC v2 CBOR alongside the existing JSON protocols for Performance Insights, Marketplace Agreement, Health, Translate, Firewall Manager, CodeConnections, and Keyspaces. Version 3.1160.0 adds Smithy RPC v2 JSON support to client generation.

### Smithy RPC v2 CBOR client expansion (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Version 3.1167.0 adds CBOR alongside JSON 1.1 for ACM Private CA, Direct Connect, Directory Service, CloudHSM v2, Comprehend, MemoryDB, Shield, DataSync, Service Catalog, Textract, WorkSpaces, CodeBuild, Transcribe, CodeDeploy, Route 53 Domains, Resource Groups Tagging API, Cloud Map, and CodePipeline. Network Firewall gains CBOR alongside JSON 1.0. Account for CBOR when decoding or mocking traffic from these clients.

### Smithy RPC v2 CBOR client support (2026-07-2)

Version 3.1094.0 adds Smithy RPC v2 CBOR alongside the existing JSON protocols for Kendra Ranking, WorkSpaces Instances, AppStream, Backup Gateway, Billing and Cost Management Pricing Calculator, and Billing and Cost Management Recommended Actions. Application Insights gains CBOR in 3.1095.0, and 3.1100.0 removes CBOR from the Pricing Calculator and Recommended Actions clients.

## .NET package migration

### .NET V4 null collections (2026-08-2)

Request and response collection properties default to `null`, so check for null before iterating them. To retain V3's empty-collection initialization during migration, set the static switch below.

```csharp
Amazon.AWSConfigs.InitializeCollections = true;
```

### .NET V4 package migration (2026-08-2)

Upgrade every `AWSSDK.*` package reference to 4.0.0 or later together. Mixing V3 and V4 service packages in one application causes conflicts with the shared `AWSSDK.Core` dependency.

## Maintenance and retirement

### .NET v3 retirement

.NET SDK v3 entered maintenance on March 1, 2026, and reached end of support on June 1, 2026.

### CLI v1 maintenance announcement

The lifecycle matrix lists CLI v1 in Maintenance Announcement and CLI v2 in General Availability. The phase dates are in the [CLI v1 maintenance announcement](https://aws.amazon.com/blogs/developer/cli-v1-maintenance-mode-announcement/).

### Go v1 retirement

Support for new Regions and service API changes froze for Go v1 on July 31, 2024, when maintenance began. Releases ended on July 31, 2025.

### JavaScript v2 retirement

Support for new Regions and service API changes froze for JavaScript v2 on September 8, 2024, when maintenance began. Releases ended on September 8, 2025.

### SDK maintenance and end of support

Maintenance releases are limited to critical bug fixes and security updates, so support for new Regions and service API changes freezes when maintenance begins. End of support stops releases, and published versions remain available through public package managers.

### Tools for PowerShell V4 retirement

The lifecycle matrix lists Tools for PowerShell V4 as end of support and V5 as generally available.

## Language runtime support

### JavaScript v3 Node.js and ECMAScript support cadence

JavaScript SDK v3 supports current Node.js LTS lines and extends support for the most recently retired LTS line by about eight months. Dropping a Node.js line also raises the browser ECMAScript minimum.

The January 2026 change calls for Node.js 20+ and ES2023+. The schedule projects Node.js 22+ and ES2024+ for January 2027, Node.js 24+ and ES2025+ for January 2028, and Node.js 26+ and ES2026+ for January 2029. Client construction warns on the retiring runtime, and npm with `engine-strict=true` rejects new releases once the package raises its Node.js minimum.

### Python runtime support cadence

Boto3, Botocore, and CLI v1 support Python versions for about six months after the Python Software Foundation ends support. The published schedule drops Python 3.9 in April 2026, 3.10 in April 2027, and 3.11 in April 2028.
