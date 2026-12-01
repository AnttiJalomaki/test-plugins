# Upgrades and Lifecycle

## Upgrade planning and support

### Supported upgrade jumps

For standard upgrades, plan jumps of at most two major releases, such as `1.19.x` to `1.21.x`. Eligible Enterprise LTS upgrade paths can skip up to three release increments.

### Maintained-version upgrade cadence

Plan Community Edition upgrades about every four months and Enterprise LTS upgrades about every twelve months to stay on maintained releases. Standard Enterprise releases are maintained for approximately one year and LTS releases for approximately two years.

### Enterprise long-term support (`1.21.0`)

Consul Enterprise 1.21 is a long-term support release and receives patches and fixes for two years from its release.

### Enterprise support contracts (`2.0.0`)

Consul Enterprise 2.0 offers longer support contract options. Earlier Enterprise releases continue under their existing LTS contracts.

## Licensing and FIPS migration

### Self-managed Enterprise license tiers

The licensing program introduced in Consul 1.21 offers Standard and Premium licenses for self-managed clusters.

### Enterprise license update order (`1.21-upgrade`)

When upgrading to Consul `1.21.7+ent` or later with the updated license, upgrade the server agents first, then the client agents, and set the license on both to `enterprise-standard`. Restart the server agents one at a time while the clients continue running on their existing license, then restart the clients to load the new license.

### Passport Advantage Online licenses (`2.0.0`)

Consul Enterprise can parse Passport Advantage Online (PAO) licenses and use them for license reporting.

### Enterprise FIPS artifact names (`2026-09-hashicorp-consul-release-notes`)

Enterprise FIPS version metadata changes from `+ent.fips1402` to `+ent.fips1403`, and package and container artifact names use `F3` in place of `F2`. Update pipelines that pin those names or version strings.

### Enterprise FIPS builds and rolling upgrades (`2026-09-hashicorp-consul-release-notes`)

Enterprise FIPS builds use the Go Cryptographic Module (`GOFIPS140=v1.0.0`, CMVP certificate #5247), drop the cgo and vendored Go toolchain requirements, and report `FIPS 140-3 Enabled, crypto module v1.0.0` at runtime. FIPS 140-2 and 140-3 agents can coexist in one cluster during a rolling upgrade.

## Envoy compatibility and client restarts

### Envoy compatibility

| Attribution | Guidance |
| --- | --- |
| `1.22.0` | Consul bundles Envoy `1.35.3` and drops support for Envoy `1.31.10`. |
| `2.0.0` | Consul 2.0 updates Envoy support to 1.37.2 and newer supported versions. |
| `2.0.1` | Consul adds support for Envoy `1.38.2`, updates the supported 1.37, 1.36, and 1.35 patch releases to `1.37.4`, `1.36.8`, and `1.35.12`, respectively, and drops support for `1.34.14`. |
| `2026-10-hashicorp-consul-release-notes` | Consul 2.1.0 supports Envoy through `1.39.1`. |

### Checking Envoy compatibility on a running agent

From Consul 1.8.4 onward, `GET /v1/agent/self` reports the Envoy versions the running agent supports. If the current Envoy release is compatible with both Consul versions, it can stay in place during the Consul rollout.

### Client and Envoy restart order

Install an Envoy version compatible with the target Consul release on each client that runs sidecars or gateways. Stop the client agent before stopping its proxies, then start the upgraded client agent before starting the proxies.

## Server replacement and Autopilot

### Enterprise Autopilot voter handoff

Automated upgrades are enabled by default in Consul Enterprise (`DisableUpgradeMigration = false`). For a compatible version upgrade, replacement servers join as non-voters until they can form a quorum, then Autopilot promotes them, demotes the old followers, transfers leadership to a replacement, and demotes the former leader.

```sh
# Check the setting and run set-config if automated upgrades are disabled.
consul operator autopilot get-config
consul operator autopilot set-config -disable-upgrade-migration=false

# After replacements join, verify that a replacement is leader and every old server shows Voter=false.
consul operator raft list-peers

# After verifying the handoff, run on each old server.
consul leave
```

### Replacing servers at the same Consul version

Set `UpgradeVersionTag` to a `node_meta` key to let Autopilot compare server builds in place of Consul binary versions. Autopilot compares the metadata values as semantic versions in `X`, `X.Y`, or `X.Y.Z` form.

```hcl
# On each existing server
node_meta {
  build = "0.0.1"
}
```

```sh
# Reload every existing server before setting the cluster-wide tag.
consul reload
consul operator autopilot set-config -upgrade-version-tag=build
```

```hcl
# On each replacement server before it joins
node_meta {
  build = "0.0.2"
}

autopilot {
  upgrade_version_tag = "build"
}
```

## Protocol and WAN-federated rollouts

### Two-phase protocol upgrades

For a release that requires an incompatible protocol upgrade, roll out the new binary with the old protocol pinned, using `consul leave` on each server and waiting for it to rejoin before continuing. Once every agent runs the new binary, roll through them again with the flag removed and verify the protocol column in `consul members`.

```sh
# Start the upgraded agent in phase one when the previous protocol is 2.
consul agent -config-dir=/etc/consul.d -protocol=2
```

### Advertised and supported protocol versions

`consul -v` shows the default protocol and the range the binary understands. An agent can advertise a lower protocol and use a higher one with compatible peers, and `-protocol` sets the version it advertises without reducing the range it understands.

### Central mesh configuration in WAN federation

Enable central service configuration on the client agents to centrally configure sidecars and mesh gateways in a WAN-federated mesh.

```hcl
enable_central_service_config = true
```

### WAN-federated rollout order

Finish upgrading the primary datacenter's servers and then its clients before repeating that sequence in each secondary datacenter. Within each datacenter, use `consul operator raft list-peers` to identify the leader and upgrade it after the followers, waiting for each server to rejoin with the new build before moving on.

### Restoring agent ACL tokens after restart

If `acl.enable_token_persistence` is disabled and the server's ACL tokens are absent from its configuration files, reapply both the `agent` and `default` tokens after restarting the agent so it can rejoin.

### Verifying WAN ACL replication

After upgrading, query an agent in each secondary datacenter and check for `Enabled: true`, `Running: true`, and the expected `SourceDatacenter`. The primary reports replication as disabled even while replication to secondaries is active.

```sh
curl -fsS -H "X-Consul-Token: $CONSUL_HTTP_TOKEN"   https://consul-server-0.secondary/v1/acl/replication
```

## Source build toolchains

### Go build toolchain

| Attribution | Guidance |
| --- | --- |
| `2.0.0-update-2` | Consul 2.0 uses Go 1.26 for source builds. |
| `2.0.1` | Consul 2.0.1 builds use Go `1.26.4`, which includes fixes for `GO-2026-5039`, `GO-2026-5038`, and `GO-2026-5037`. |
| `2.0.3` | Consul 2.0.3 uses Go `1.26.5` for builds. |
| `2026-09-hashicorp-consul-release-notes` | Consul 2.0.4 builds use Go `1.26.7`. |
| `2026-10-hashicorp-consul-release-notes` | Consul 2.1.0 release builds use Go `1.26.10`. |
