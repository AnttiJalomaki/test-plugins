# Containers and image mode

## Container runtime, network, and database migration

### Podman OCI runtime migration

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

RHEL 10 removes `runc` and defaults to `crun`. Run `podman system migrate --new-runtime=crun` to switch existing containers to the new runtime.

### Podman network migration

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

Remove and recreate CNI-backed containers, and unset `network_backend` or set `network_backend = "netavark"` in `containers.conf`. Rootless networking defaults to `pasta`, and `slirp4netns` is deprecated.

### Podman BoltDB migration and reboot behavior

*RHEL 10.2.*

Podman 5.8.2 attempts the BoltDB-to-SQLite migration at reboot, including when Quadlets are present, and you can run `podman system migrate --migrate-db` explicitly before Podman 6 removes BoltDB support. Enable `podman-restart.service` to restart containers with the `unless-stopped` policy after a reboot.

## Container configuration and lifecycle controls

### Podman connection and farm ownership

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

Podman writes CLI-managed connections and farms to `podman.connections.json` and treats `[engine.service_destinations]` and `[farms]` in `containers.conf` as read-only. To remove a connection defined in `containers.conf`, edit that file directly.

### Container storage defaults and time zone data

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

The distribution ships its default `storage.conf` under `/usr/share/containers/`. In a UBI 10 minimal Containerfile, use `RUN microdnf install -y tzdata` when a time zone other than UTC is required.

### Podman container and Quadlet controls

*RHEL 9.8.*

Use `podman update --ulimit` to change container limits and `podman exec --no-session` to skip tracking an exec session. In a Quadlet `.container` file, set `Entrypoint=""` to clear the image entrypoint.

### Quadlet bundles

*RHEL 10.2.*

`podman quadlet install` can install several definitions from one file. Start each definition with `# FileName=<name>` and put `---` on its own line between definitions.

```ini
# FileName=web.container
[Container]
Image=registry.example.com/app/web:10.2
---
# FileName=worker.container
[Container]
Image=registry.example.com/app/worker:10.2
```

### Sequoia container image signatures

*RHEL 10.2.*

Podman and Skopeo now use Sequoia-PGP for OpenPGP verification. Use `--sign-by-sq-fingerprint` with a Sequoia-managed signing key, and install `podman-sequoia` for composite signatures such as ML-DSA-87+Ed448.

## Building and provisioning images

### Edge image-mode migration

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

Use bootable container images for RHEL 10 Edge artifacts and revise provisioning flows that depended on Ignition, which has been removed. For RHEL 9 Edge hosts installed from a simplified installer or raw disk image with a null-cipher LUKS root, include the required Clevis packages in the boot container and regenerate the initramfs during the image build.

### Image Builder migration

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

Install `cockpit-image-builder` in place of `cockpit-composer`, and select `qcow2` for OpenStack instead of the removed on-premises `openstack` image type. Public images now use predictable interface names, so audit provisioning that assumes `eth0`.

### Image Builder outputs

*RHEL 10.2.*

Use Image Builder in the web console or `image-builder-cli` to create bootable containers and disk images, replacing the deprecated `bootc-image-builder`. Image Builder also creates Anaconda network installer ISOs with activation keys, and `image-builder-cli` builds stateless PXE images for nodes that run entirely in RAM.

### Image Builder disk layouts and outputs

*RHEL 9.8.*

Image Builder supports advanced partitioning, Kickstart injection into installer ISOs through the blueprint, and WSL2 images. Newly built AWS and KVM system images no longer have a separate `/boot` partition.

### Bootc installation from Kickstart

*RHEL 10.2.*

The `bootc` Kickstart command is a Technology Preview that provisions the image and sets up the boot loader. Use a standard single-device partition layout.

```kickstart
bootc --source-imgref=docker://registry.example.com/os/host:10.2 --target-imgref=registry.example.com/os/host:10.2
```

### Bootc update staging

*RHEL 10.2.*

`bootc upgrade --download-only` stages the update and locks finalization across reboots. Run `bootc upgrade --from-downloaded` to apply the staged version without checking for a newer image, or run `bootc upgrade` to check the registry as well.

### Secure Boot image sealing

*RHEL 10.2.*

The Integrity Image Sealing Technology Preview uses a unified kernel image that embeds the root filesystem digest and a signed boot loader. Sign the boot chain with your organization's Secure Boot keys to extend integrity checking to the boot container's root filesystem.

### System roles on OSTree

*RHEL 9.8.*

System roles can build and manage immutable OSTree systems. The `nbde_client` role is currently incompatible with that workflow.

## Application container images

### Deprecated RHEL 9 container images

*RHEL 9.8.*

Replace the deprecated MySQL 8.0 image with MySQL 8.4, Python 3.11 with Python 3.12, and the Node.js 20 standard and minimal images with maintained Node.js 22 images.

### New RHEL 9 container images

*RHEL 9.8.*

The registry adds `rhel9/ruby-40`, `rhel9/postgresql-18`, `rhel9/mariadb-118`, `rhel9/python-314`, and `rhel9/python-314-minimal`.
