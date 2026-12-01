# Storage and Volumes

## Dynamic host volume creation and lifecycle

### Dynamic host volumes and stateful deployments (1.10.0)

Create a dynamic host volume with `nomad volume create ./data.volume.hcl` or the API while the clients are running. Reference the volume in the task group's `volume` block and set `volume = "data"` in the task's `volume_mount` block. For stateful deployments, `sticky = true` keeps replacement allocations associated with the same volume.

```hcl
volume "data" {
  type   = "host"
  source = "data"
  sticky = true
}
```

### Host volume cleanup after node garbage collection (1.10.0-update-2)

In 1.10.2, `gc_volumes_on_node_gc` enables host volume cleanup when Nomad garbage-collects a node. Use `nomad volume delete -type=host -force <volume-id>` for manual cleanup after the node has already been collected.

### Per-allocation host volume protection (1.10.0-update-2; changelog)

Enterprise 1.10.14, Enterprise 1.11.8, and Community Edition 2.0.4 block deletion of a host volume claimed by an allocation using `per_alloc`.

### Dynamic host volume claim deletion permissions (2.0.4)

Nomad checks the `host-volume-delete` capability in the namespace that owns the claim when authorizing deletion of a dynamic host volume claim.

### Volume deletion by ID prefix or across namespaces (1.10.0)

`nomad volume delete` accepts an ID prefix and `-namespace='*'` for a search across namespaces.

```sh
nomad volume delete -type csi -namespace='*' aeea91a0
```

## Host volume placement and schedulable storage

### Storage available for scheduling and disk reservation (1.11-upgrade; 1.11.0)

Starting in 1.11.1, Nomad computes schedulable storage as `totalBytes - client.reserved.disk` and removes the `unique.storage.bytesfree` node attribute. Set `client.reserved.disk` to cover at least the disk space the host OS uses.

In 1.11.1, `client.disk_free_mb` is deprecated. Move the reservation to `client.reserved.disk`.

### Static host volume feasibility (2.0.0)

In 2.0.4, a request with `sticky = true` for a static host volume is rejected during node feasibility checks, so the unsupported request no longer fails the entire evaluation.

### Feasibility checks for multiple host volumes (2.0.4)

For a task group that requests multiple host volumes, the scheduler checks the remaining volume requests after finding a match for a sticky volume.

### Feasibility checks for per-allocation volumes (2026-09-hashicorp-nomad-release-notes)

In 2.0.6, the scheduler still checks feasibility for later allocations in a task group with `per_alloc` volumes after a placement in that group fails.

## CSI capabilities, events, and shutdown

### CSI capabilities and events (1.10.0)

`nomad volume status` shows CSI volume capabilities. CSI volume and plugin events are available on the event stream.

### CSI plugin capabilities in verbose output (2026-10-hashicorp-nomad-release-notes)

In 2.1.0, the CSI capabilities shown by `nomad plugin status -verbose` are limited to those the plugin supports.

### CSI volume mounts during shutdown (1.11.0-update-2)

In 1.11.0, CSI volumes stay mounted while tasks that use them are shutting down.
