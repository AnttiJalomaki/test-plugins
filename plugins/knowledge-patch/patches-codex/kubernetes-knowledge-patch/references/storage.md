# Storage and Data

## Removed plugins, volume population, and reclamation

### gitRepo removal and earlier opt-in

*Attribution: 1.33-guide.*

The API server still admits Pods with `gitRepo` volumes, but kubelets reject those Pods with the default `GitRepoVolumeDriver=false`. Migrate to an init container or git-sync, or set `GitRepoVolumeDriver=true` temporarily on the kubelets that must run the affected Pods.

*Attribution: 1.36.*

V1.36 permanently disables the `gitRepo` volume plugin and removes the feature-gate override. Migrate workloads that still use these volumes before upgrading their nodes.

### In-tree portworxVolume plugin removal

*Attribution: 1.36.0.*

Operations on `portworxVolume` volumes now go through CSI. Remove `CSIMigrationPortworx` and `InTreePluginPortworxUnregister` from component feature-gate settings because both gates were removed.

### Custom PVC data sources

*Attribution: 1.33-guide.*

Use PVC `spec.dataSourceRef` with a custom resource to pre-populate a volume. The cluster needs the populator controller and the `VolumePopulator` CRD so the controller can register its supported source types for validation by `volume-data-source-validator`.

### PV deletion honors reclaim policy in either deletion order

*Attribution: 1.33-guide.*

For PVs with the `Delete` reclaim policy, finalizers ensure the underlying storage is deleted even when the PV is deleted before its bound PVC.

## Image volumes

### Image volume runtime support and defaults

*Attribution: 1.33-image-volumes.*

Image volumes graduate to beta in Kubernetes v1.33 and still require explicit opt-in. CRI-O v1.33 adds beta support, and containerd v2.1.0 was slated to ship alpha support while its beta support was still in development.

*Attribution: 1.35-guide.*

The beta `image` volume type is enabled by default in v1.35 and requires a compatible runtime such as containerd v2.1 or later.

### Mount an image volume subdirectory

*Attribution: 1.33-image-volumes.*

Set `subPath` or `subPathExpr` on a container's `volumeMounts` entry to mount an existing subdirectory of the read-only image volume. Use a relative path without `..` components and check the Pod's events if a missing directory prevents container creation.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: image-volume
spec:
  containers:
    - name: shell
      image: debian
      command: ["sleep", "infinity"]
      volumeMounts:
        - name: volume
          mountPath: /volume
          subPath: dir
  volumes:
    - name: volume
      image:
        reference: quay.io/crio/artifact:v2
        pullPolicy: IfNotPresent
```

### Kubelet image volume metrics

*Attribution: 1.33-image-volumes.*

Use these kubelet counters to track image volume requests and mount outcomes.

- `kubelet_image_volume_requested_total` counts requested image volumes.
- `kubelet_image_volume_mounted_succeed_total` counts successful mounts.
- `kubelet_image_volume_mounted_errors_total` counts failed mounts.

### Image volume digests in container status

*Attribution: changelog-1.36-part-001.*

`ImageVolumeWithDigest` exposes the resolved digest of a mounted image volume in container status so workloads using tags can be traced to the image that actually mounted.

### Scheduler image locality includes image volumes

*Attribution: changelog-1.36-part-001.*

The `ImageLocality` plugin now accounts for images used as volumes, so a node that already has the volume image can score higher.

### Image volumes under Restricted Pod Security

> **Prerelease (`kubernetes-1.33.0-changelog-1.33-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.33.0-changelog-1.33-part-002.*

The Restricted Pod Security profile allows `spec.volumes[].image`. Pods in namespaces enforcing Restricted can use image volumes when the feature is enabled.

### Image references in Pod templates

*Attribution: 2026-08-kubernetes-release-notes-1.*

Set a nonempty `image.reference` for each image volume in a workload's Pod template. Validation now rejects empty references when creating or updating templates for controllers such as Deployments, StatefulSets, DaemonSets, and Jobs.

## CSI drivers, attachments, and snapshots

### Mount checks in CSI drivers

*Attribution: kubernetes-1.33.0-changelog-1.33-part-001.*

Treat a `false` result from `IsLikelyNotMountPoint` as inconclusive for irregular files. Verify whether the path is mounted before relying on that result.

### CSI attachment limits and terminal failures

*Attribution: 1.35-guide.*

The beta `MutableCSINodeAllocatableCount` gate is enabled by default in v1.35. Drivers can configure a refresh interval through their `CSIDriver`, and an attachment failure caused by insufficient capacity triggers a refresh of `CSINode.spec.drivers[].allocatable.count`.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-001.*

If a CSI volume mount hits a terminal failure because the node's attachment limit is exceeded, kubelet marks the Stateful Pod `Failed` so its controller can recreate it.

### CSI driver availability during scheduling

*Attribution: kubernetes-1.35.0-changelog-1.35-part-001.*

The scheduler can exclude nodes where the CSI driver required by a Pod's volume is missing. Check driver registration on candidate nodes when a Pod using CSI stays pending.

### CSI ServiceAccount tokens in the secrets field

*Attribution: 1.35-guide.*

Set `CSIDriver.spec.serviceAccountTokenInSecrets: true` when the driver reads ServiceAccount tokens from the `NodePublishVolume` request's `secrets` field. This keeps tokens out of the `volume_context` field, which drivers may log.

### CSI volumes after recreating a Node

*Attribution: 2026-11-kubernetes-release-notes.*

When a Node is quickly recreated under the same name, kubelet can now register its `CSINode` so CSI volumes can attach to the replacement.

### CSI volume group snapshots

*Attribution: 1.36.*

With a CSI driver that supports group snapshots, use the stable `VolumeGroupSnapshot` extension API to take crash-consistent snapshots of multiple PVCs together and restore them to new volumes.

### SnapshotMetadataService version migration

*Attribution: changelog-1.36-part-001.*

Move `SnapshotMetadataService` objects to `v1beta1`. Kubernetes 1.36 drops support for `v1alpha1`.

## Volume configuration, quotas, and claim usage

### Quotas by VolumeAttributesClass

*Attribution: kubernetes-1.33.0-changelog-1.33-part-001.*

Use a ResourceQuota scope selector to cap the number of PVCs that use a particular VolumeAttributesClass.

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: fast-pvc-quota
spec:
  hard:
    persistentvolumeclaims: "5"
  scopeSelector:
    matchExpressions:
    - scopeName: VolumeAttributesClass
      operator: In
      values: [fast]
```

### VolumeAttributesClass API and storage migration

*Attribution: kubernetes-1.35.0-changelog-1.35-part-001.*

Update `VolumeAttributesClass` manifests and clients that still reference `storage.k8s.io/v1alpha1`. That API version no longer serves the resource in v1.35.

*Attribution: changelog-1.36-part-001.*

The `VolumeAttributesClass` feature gate is locked on, and `storage.k8s.io/v1` is the preferred storage version.

### Changing PersistentVolume node affinity

*Attribution: kubernetes-1.35.0-changelog-1.35-part-001.*

V1.35 adds support for updating `spec.nodeAffinity` on an existing PersistentVolume so administrators can revise its node constraints in place.

### Multiple Pod volumes using the same PVC

*Attribution: kubernetes-1.35.0-changelog-1.35-part-001.*

A Pod can refer to the same `claimName` in multiple distinct `spec.volumes[]` entries.

### Unused PVC reporting

*Attribution: 1.36.0.*

With `PersistentVolumeClaimUnusedSinceTime` enabled, the PVC protection controller sets the `Unused` condition to `True` when no non-terminal Pod references the claim. Read that condition's `lastTransitionTime` to determine when the claim became unused.

*Attribution: 2026-08-kubernetes-release-notes-1.*

The beta `PersistentVolumeClaimUnusedSinceTime` gate is enabled by default in v1.37, so PVCs can report their `Unused` condition without opt-in.

### EmptyDir directory permissions

*Attribution: 2026-08-kubernetes-release-notes-1.*

Set `emptyDir.mode` to initialize the directory's permissions. For example, `emptyDir: {mode: 01777}` sets the sticky bit and grants read, write, and search permissions to all users.

## Stored object migrations

### StorageVersionMigration APIs and behavior

*Attribution: 1.35-guide.*

V1.35 enables beta in-tree storage version migration by default. Use the built-in controller to rewrite stored objects after a storage schema or encryption change.

*Attribution: kubernetes-1.35.0-changelog-1.35-part-001.*

Delete any `v1alpha1` `StorageVersionMigration` resources before upgrading. Use `v1beta1` for new migrations.

*Attribution: 2026-08-kubernetes-release-notes-1.*

`storagemigration.k8s.io/v1` is available by default. StorageVersionMigration conditions now report how many objects have been processed.
