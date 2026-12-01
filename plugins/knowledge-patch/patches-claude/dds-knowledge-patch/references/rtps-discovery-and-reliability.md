# RTPS discovery and reliable delivery

RTPS guidance (`ddsi-rtps-2.5`).

## Submessage context and byte order

Decode each submessage header and its fields using that submessage's endianness
flag, and apply `INFO_SRC`, `INFO_DST`, and `INFO_TS` to update the source,
destination, and timestamp context for subsequent submessages. The serialized
payload has its own encapsulation that identifies its representation and byte
order.

## Discovery and user-data locators

SPDP advertises metatraffic locators for discovery, default locators, and
built-in endpoint availability. If participants are visible but endpoints are
missing, check for reliable SEDP publication and subscription announcements
over the discovery path, then verify reachability of the advertised user-data
locators separately.

## Participant lease and disposal

When the participant lease advertised in SPDP expires or the participant
explicitly disposes of its discovery data, remove the remote participant proxy
and its dependent endpoint matches.

## Sequence gaps and duplicate repair messages

Use `GAP` to mark writer sequence numbers a reader should stop requesting,
including changes filtered out for that reader or already removed from writer
history. `ACKNACK` uses a sequence-number bitmap to report missing changes,
and control-message count fields distinguish newer messages from duplicates.

## Fragment-level repair

When a sample spans `DATA_FRAG` submessages, `HEARTBEAT_FRAG` and `NACK_FRAG`
support repair of missing fragments within that writer change.
