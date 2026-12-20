# Containers

## Podman runtime and storage migration

### Podman runtime migration
Version boundary: Removed in 10.0

`runc` was removed and `crun` is the default runtime. On an upgrade, run `podman system migrate --new-runtime=crun` to switch existing containers to the new OCI runtime.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Podman BoltDB migration
Version boundary: Changed in 10.2

Podman 5.8.2 attempts to migrate BoltDB databases to SQLite on reboot. If the automatic migration cannot run, use `podman system migrate --migrate-db`. Podman 6.0 removes BoltDB support.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### Container storage configuration and partial pulls
Version boundary: Changed in 10.0

The shipped `storage.conf` is now under `/usr/share/containers/`. To try partial pulls of `zstd:chunked` images, which are a Technology Preview, add `enable_partial_images = "true"` to `/etc/containers/storage.conf`.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### composefs support for container images
Version boundary: Changed in 10.0

The read-only `composefs` filesystem is fully supported. It is currently intended generally only for bootc/ostree and Podman, which can use it for read-only images with shared data and runtime validation.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Podman test package repository
Version boundary: Deprecated in 10.0

`podman-tests` is deprecated in AppStream and is available from CodeReady Linux Builder (CRB).

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

## Podman networking

### Podman network backend
Version boundary: Changed in 10.0

CNI and `containernetworking-plugins` are unsupported. Set `network_backend="netavark"` in `containers.conf` or unset the old `cni` setting, and remove images and containers from the old CNI setup as part of the migration. Rootless containers now default to `pasta`, and `slirp4netns` is deprecated.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### VRF assignment for Podman networks
Version boundary: Added in 10.1

`podman network create --opt vrf=blue mynet` attaches the bridge to the named VRF as a Technology Preview. This option requires the Netavark backend. The default assigns no VRF.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

## Container builds, images, and artifacts

### VOLUME handling in container builds
Version boundary: Changed in 10.0

Builds now retain changes from `RUN` inside directories declared by `VOLUME`. For the previous behavior, use `podman build --compat-volumes .` or the same flag with `podman farm build` or `buildah build`. With that flag, `RUN` changes in those directories are discarded, and `ADD` and `COPY` changes are retained.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### OCI artifacts in Podman
Version boundary: Added in 10.1

The `podman artifact` CLI is a Technology Preview. Podman 5.6 adds `podman artifact extract` and allows artifacts to be mounted with `--mount type=artifact`. The Libpod API can list artifacts at `GET /libpod/artifacts/json` and add or append to an artifact with a tar request body at `POST /libpod/artifacts/add`.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### OpenPGP container image verification
Version boundary: Changed in 10.2

Podman and Skopeo use Sequoia-PGP for OpenPGP signature verification. Existing GnuPG signing workflows remain supported, and `--sign-by-sq-fingerprint` selects a Sequoia key for signing. Podman with `podman-sequoia` can also create and verify signatures using ML-DSA-65+Ed25519 and ML-DSA-87+Ed448.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### MySQL 8.0 and Python 3.11 container images
Version boundary: Deprecated in 10.2

The MySQL 8.0 and Python 3.11 container images stop receiving feature updates. You must migrate to the MySQL 8.4 and Python 3.12 images to maintain support and receive new features.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### Time-zone data in UBI minimal
Version boundary: Changed in 10.0

`registry.access.redhat.com/ubi10-minimal` omits `tzdata` by default. In a migrated container build, use `microdnf install tzdata` in place of `microdnf reinstall tzdata`.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

## Podman management and Quadlet

### Podman connections and farms
Version boundary: Changed in 10.0

Podman writes CLI-managed connections and farms to `podman.connections.json`. It still reads manually defined `[engine.service_destinations]` and `[farms]` entries in `containers.conf`, but `podman system connection rm` cannot delete entries from that file.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Single-pod inspection output
Version boundary: Changed in 10.0

`podman pod inspect` always returns a JSON array, including when inspecting one pod. Update scripts that expect a top-level object for a single pod.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Quadlet keys and dependency names
Version boundary: Added in 10.1

With the shipped Podman 5.6, Quadlet automatically translates Quadlet filenames in systemd dependencies, so `Wants=my.container` is valid. `Retry=` and `RetryDelay=` are available in `.container`, `.image`, and `.build` units for image pulls. Container units also accept `Memory=`, `ReloadCmd=`, and `ReloadSignal=`.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Installing multiple Quadlets from one file
Version boundary: Added in 10.2

`podman quadlet install` accepts a file containing multiple Quadlets. Separate entries with a line containing only `---`, and begin each entry with `# FileName=<name>`.

```ini
# FileName=web.container
[Container]
Image=registry.access.redhat.com/ubi10/ubi
Exec=sleep infinity
---
# FileName=worker.container
[Container]
Image=registry.access.redhat.com/ubi10/ubi
Exec=sleep infinity
```

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### TOML formatter in the podman system role
Version boundary: Added in 10.1

Set `podman_use_new_toml_formatter: true` to opt in to a formatter that can generate TOML tables and inline tables for Podman configuration. The role keeps the old formatter by default.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>
