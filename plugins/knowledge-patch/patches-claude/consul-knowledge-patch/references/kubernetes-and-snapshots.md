# Kubernetes, OpenShift, and Snapshots

## OpenShift and Kubernetes policies

### OpenShift gateway resource migration (2.0.0)

For OpenShift 4.19 and later, migrate existing Consul API Gateway resources that use the Kubernetes Gateway API `v1alpha` types to the new types in the `consul.hashicorp.com` API group.

### OpenShift compatibility (1.21.0)

Consul 1.21 supports OpenShift Container Platform 4.16, 4.17, and 4.18.

### Kubernetes Pod Security Admission (1.21.0)

Consul on Kubernetes supports Pod Security Admission policies configured per namespace.

## Kubernetes API Gateway scaling

### Kubernetes API Gateway scaling (2.0.0)

Enterprise API Gateways on Kubernetes can scale past the previous limit of eight replicas. Set annotations on the Gateway resource to enable horizontal pod autoscaling.

## Enterprise snapshot storage and authentication

### Google Cloud Storage snapshots (1.21.0)

On Kubernetes, the Consul Enterprise snapshot agent sidecar can store backups in Google Cloud Storage.

### Azure Managed Identity for snapshots (1.22.0)

The Consul Enterprise snapshot agent can authenticate to Azure Blob Storage using Azure Managed Identity, allowing backups without static storage credentials in its configuration.
