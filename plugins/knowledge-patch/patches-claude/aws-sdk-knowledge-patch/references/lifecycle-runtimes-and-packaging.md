# Lifecycle, runtimes, and packaging

## JavaScript packaging and runtime support

### JavaScript v3 bundler entry points (2026-06)

Starting in 3.1076.0, configure bundlers to resolve the SDK's `dist-es` build. The `dist-cjs` build dropped bundler support, and 3.1077.0 removes the remaining React Native instructions for bundling it.

### JavaScript v3 Node.js and ECMAScript support cadence

JavaScript SDK v3 supports current Node.js LTS lines and extends support for the most recently retired LTS line by about eight months. Dropping a Node.js line also raises the browser ECMAScript minimum.

The January 2026 change calls for Node.js 20+ and ES2023+. The schedule projects Node.js 22+ and ES2024+ for January 2027, Node.js 24+ and ES2025+ for January 2028, and Node.js 26+ and ES2026+ for January 2029. Client construction warns on the retiring runtime, and npm with `engine-strict=true` rejects new releases once the package raises its Node.js minimum.

### Removed FinSpace and TNB clients (2026-10-aws-aws-sdk-js-v3-release-notes)

Version 3.1155.0 drops `@aws-sdk/client-finspace`, `@aws-sdk/client-finspace-data`, and `@aws-sdk/client-tnb` from the SDK release following their service shutdowns.

### Removed JavaScript v3 clients (2026-06)

The 3.1077.0 release removes `@aws-sdk/client-iot-events`, `@aws-sdk/client-iot-events-data`, `@aws-sdk/client-panorama`, and `@aws-sdk/client-simspaceweaver` from the SDK release.

### TypeScript submodule resolution (2026-07-2)

The 3.1087.0–3.1088.0 changes add `typesVersions` entries for resolving SDK submodule declarations in TypeScript.

### Untyped clients from Smithy models (2026-09-aws-aws-sdk-js-v3-release-notes)

The 3.1129.0 dynamic client can construct an untyped service client from a Smithy JSON AST at runtime. [Release change](https://github.com/aws/aws-sdk-js-v3/pull/8270)

## Service retirements and admission changes

### Amazon A2I maintenance admission (2026-08)

Since A2I entered maintenance mode in July 2026, `StartHumanLoop` rejects requests from accounts that the service does not recognize as existing customers.

### Cloud9 Amazon Linux 2 AMI removal (2026-07)

Cloud9 removes Amazon Linux 2 from the AMI options for `CreateEnvironmentEC2`. Select a supported AMI when provisioning new environments.

### Lookout for Equipment deprecation (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Lookout for Equipment reached end of support on October 7, 2026. Version 3.1162.0 marks all client operations as deprecated.

## SDK lifecycle and migration

### .NET v3 retirement

.NET SDK v3 entered maintenance on March 1, 2026, and reached end of support on June 1, 2026.

### .NET V4 null collections (2026-08-2)

Request and response collection properties default to `null`, so check for null before iterating them. To retain V3's empty-collection initialization during migration, set the static switch below.

```csharp
Amazon.AWSConfigs.InitializeCollections = true;
```

### .NET V4 package migration (2026-08-2)

Upgrade every `AWSSDK.*` package reference to 4.0.0 or later together. Mixing V3 and V4 service packages in one application causes conflicts with the shared `AWSSDK.Core` dependency.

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

## Python runtime support

### Python runtime support cadence

Boto3, Botocore, and CLI v1 support Python versions for about six months after the Python Software Foundation ends support. The published schedule drops Python 3.9 in April 2026, 3.10 in April 2027, and 3.11 in April 2028.
