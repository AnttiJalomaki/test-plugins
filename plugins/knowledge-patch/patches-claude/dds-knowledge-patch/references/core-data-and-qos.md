# Core data access and QoS

DDS core guidance (`dds-1.4-core`).

## Status flags and count changes

Reading a status can consume its count change, and listener dispatch or taking
data can clear the relevant status flag. Track occurrences across `WaitSet`
wakeups using the cumulative count when the status provides one.

## Latency budget affects endpoint matching

`LATENCY_BUDGET` is a scheduling hint that also participates in
requested-versus-offered compatibility. If discovered endpoints stay unmatched,
check the last incompatible policy in the requested or offered incompatible
QoS status.

## Destination order affects endpoint matching

`DESTINATION_ORDER` participates in requested-versus-offered compatibility.
When relying on `BY_SOURCE_TIMESTAMP` across writers, use comparable writer
clocks because DDS orders by timestamps supplied by or assigned at the writers.

## Liveliness kind and lease both affect compatibility

DDS checks both the assertion kind and the lease duration when matching
`LIVELINESS`. The kinds are ordered from automatic to manual by participant to
manual by topic.

## Partition wildcard matching and updates

For wildcard matching, use a literal on one side, such as publisher partition
`plant/east` with subscriber partition `plant/*`. Changing `PARTITION` on an
enabled publisher or subscriber can add or remove matches for its endpoints.

## Discovery metadata for publisher and subscriber groups

Set `GROUP_DATA` on a publisher or subscriber to attach opaque application
bytes that DDS can propagate through discovery.
