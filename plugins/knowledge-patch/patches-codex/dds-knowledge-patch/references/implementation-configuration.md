# Implementation Configuration and Interoperability

Source batch: `dds-open-implementations`.

## Cyclone DDS configuration resources and domain scope

`CYCLONEDDS_URI` can select multiple configuration resources, including files and
inline XML. `Domain/@Id` selects which participant domain receives the settings,
and `any` applies them across domains.

```sh
export CYCLONEDDS_URI='<CycloneDDS xmlns="https://cdds.io/config"><Domain Id="any"/></CycloneDDS>'
```

## Discovery configuration

### Cyclone DDS unicast peers

Configure `Discovery/Peers/Peer` addresses to seed SPDP when multicast is
unavailable. If unicast discovery fails, check reachability in both directions
and the participant-index search limit used with the DDSI port mapping.

```xml
<CycloneDDS xmlns="https://cdds.io/config">
  <Domain Id="any">
    <Discovery>
      <Peers>
        <Peer Address="192.0.2.10"/>
      </Peers>
    </Discovery>
  </Domain>
</CycloneDDS>
```

### Cyclone DDS discovery service

Cyclone DDS offers a discovery service in supported releases. Verify support
across implementations before using the service for centralized discovery in a
mixed deployment.

### Fast DDS static endpoint discovery

Static EDP gets endpoint definitions from XML. Configure consistent static IDs
and endpoint definitions on all participating sides.

### Fast DDS manual discovery

Manual discovery APIs let the application assert selected remote entities directly.

### Connext DDS discovery peer acceptance

Initial peers specify where to send discovery probes. Set Discovery QoS
`accept_unknown_peers` to control whether participant announcements from
addresses outside the configured peer set are accepted.

## Cyclone DDS liveliness

The Cyclone DDS discovery guide documents `AUTOMATIC` liveliness. Verify support
in the deployed release before configuring either manual liveliness kind.

## Cyclone DDS reliable writer deletion

Writer linger can defer final deletion of a reliable writer to give readers time
to acknowledge pending data. Delete writers in an orderly shutdown to give that
mechanism a chance to run before process exit.

## Fast DDS default XML profiles

Set `FASTDDS_DEFAULT_PROFILES_FILE` to select a file for automatic loading, where
profiles marked `is_default_profile="true"` can affect ordinary entity creation.
The default filename lookup varies by release, and supported releases provide
`SKIP_DEFAULT_XML` to disable default-profile loading.

```sh
export FASTDDS_DEFAULT_PROFILES_FILE=/etc/fastdds/profiles.xml
```
