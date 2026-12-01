# Core DDS Semantics

Source batch: `dds-1.4-core`.

## Endpoint compatibility

### Latency budget

`LATENCY_BUDGET` is a scheduling hint that also participates in
requested-versus-offered compatibility. If discovered endpoints stay unmatched,
check the last incompatible policy in the requested or offered incompatible QoS status.

### Destination order

`DESTINATION_ORDER` participates in requested-versus-offered compatibility.
When relying on `BY_SOURCE_TIMESTAMP` across writers, use comparable writer clocks
because DDS orders by timestamps supplied by or assigned at the writers.

### Liveliness kind and lease

DDS checks both the assertion kind and the lease duration when matching `LIVELINESS`.
The kinds are ordered from automatic to manual by participant to manual by topic.

## Partition wildcard matching and updates

For wildcard matching, use a literal on one side, such as publisher partition
`plant/east` with subscriber partition `plant/*`.
Changing `PARTITION` on an enabled publisher or subscriber can add or remove
matches for its endpoints.

## Status flags and count changes

Reading a status can consume its count change, and listener dispatch or taking
data can clear the relevant status flag. Track occurrences across `WaitSet`
wakeups using the cumulative count when the status provides one.

## Publisher and subscriber discovery metadata

Set `GROUP_DATA` on a publisher or subscriber to attach opaque application bytes
that DDS can propagate through discovery.
