# Temporal Cloud Authentication, Connectivity, and Migration

## Authentication and API key lifecycle

### Temporal Cloud login and routing

Run `temporal cloud login` to authenticate, then target the Cloud gRPC address and fully qualified Namespace on Workflow commands. For Cloud Namespace administration, use the Cloud extension's `temporal cloud namespace` commands.

```bash
temporal cloud login
temporal workflow list --address orders.example.tmprl.cloud:7233 --namespace orders.example
```

### API key management permissions

API keys use the RBAC permissions of the user or Service Account they belong to. Users manage their own keys, Namespace Admins can manage keys for the Namespace-scoped Service Accounts they administer, and Global Administrators and Account Owners can manage keys account-wide and block new key creation while existing keys continue to work.

### API key limits and Namespace-generated keys

A user can have up to 10 non-expired keys and a Service Account up to 20, with a maximum lifetime of two years per key. **Generate API Key** on the Namespace page issues a key with `Admin` access to that Namespace and the full two-year lifetime.

### API key lifecycle commands

`tcld apikey create` accepts an expiration duration such as `30d` or `4d12h` and takes `--service-account-id` when issuing a key for a Service Account. Use `tcld apikey enable`, `disable`, or `delete` with `--id` and the key ID for either identity type.

```bash
tcld apikey create --name orders-worker --description 'Orders Worker' \
  --duration 30d --service-account-id "$SERVICE_ACCOUNT_ID"
```

### Service Account self-rotation

A Service Account can use its current key to issue its own replacement through the Cloud Ops API or `tcld`, regardless of its configured permissions. For `tcld`, supply the current key via `TEMPORAL_API_KEY` or `--api-key`. Deleting the retired key requires the appropriate permissions.

### Namespace API key authentication

Select **Allow API key authentication** when creating the Namespace. For a High Availability Namespace, the Namespace gRPC endpoint follows the active region automatically during failover.

## Connectivity Rules and private endpoints

### Private connectivity and rule enforcement

A Namespace with zero Connectivity Rules accepts both public traffic and configured private connections. Attaching any rules immediately restricts Namespace traffic to matching public or private paths, while the Web UI remains publicly reachable.

AWS PrivateLink works once the VPC endpoint is `Available`, so rules are optional for connectivity. On GCP, the Private Service Connect endpoint stays `Pending` until a matching rule is created.

### Creating private Connectivity Rules

Account Admins and Account Owners can create and manage rules, with defaults of five private rules per Namespace and 50 per account. Use the AWS VPC endpoint ID or the GCP PSC connection ID plus its project ID, with a provider-prefixed region matching the Namespace region.

```bash
tcld connectivity-rule create --connectivity-type private \
  --connection-id vpce-abcde --region aws-us-east-1
tcld connectivity-rule create --connectivity-type private \
  --connection-id 1234567890 --region gcp-us-central1 --gcp-project-id my-project-123
```

### Stable IPs on the public Connectivity Rule

Each account can have one reusable public rule, which can publish fixed IP addresses for the Namespace endpoints attached to it. Rules are immutable, so to enable Stable IPs on an existing public rule, delete it, create the replacement through the Cloud Ops API or Terraform, and reattach it to the affected Namespaces.

### Replacing a Namespace's Connectivity Rules

`tcld namespace set-connectivity-rules` replaces the whole set, so include every rule ID you want to retain and use `--remove-all` to restore public reachability. View the currently attached rules with `tcld connectivity-rule list -n orders.example`.

```bash
tcld namespace set-connectivity-rules --namespace orders.example \
  --connectivity-rule-ids "$PUBLIC_RULE_ID" --connectivity-rule-ids "$PRIVATE_RULE_ID"
```

### Private Namespace endpoint routing

After provisioning PrivateLink or PSC, configure private DNS or point clients directly to the private endpoint on port `7233`. For a direct connection, override the TLS server name with the Namespace hostname for single-region mTLS, the regional API hostname for single-region API key authentication, or the active region's API hostname for multi-region Namespaces with either authentication method.

```bash
# With TEMPORAL_API_KEY exported
temporal workflow count --namespace orders.example \
  --address vpce-0123456789abcdef-abc.us-east-1.vpce.amazonaws.com:7233 \
  --tls-server-name us-east-1.aws.api.temporal.io
```

### Control plane PrivateLink

Terraform, `tcld`, and the Cloud Ops API use `saas-api.tmprl.cloud`, which is available privately via AWS endpoint service `com.amazonaws.vpce.us-west-2.vpce-svc-0c57a5930b6f6be0e` in `us-west-2`. Enable VPC DNS hostnames and DNS support to use the service's private DNS name, and peer each other-region VPC that needs access with the endpoint VPC. The control plane also remains publicly reachable.

## High Availability and migration

### Cloud High Availability configurations

High Availability Namespaces can replicate across isolated cells in one region, across regions within a provider, or across AWS and GCP. You can choose automatic or manual failover.

### Automated Workflow migration

Automated migration replicates running Workflows for live moves in either direction between self-hosted Temporal and Cloud, and between Cloud regions or providers.

Source batches: `temporal-cli`, `temporal-cloud`.
