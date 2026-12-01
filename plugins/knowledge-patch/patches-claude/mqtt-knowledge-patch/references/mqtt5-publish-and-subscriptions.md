# MQTT 5 Publish and Subscriptions

## Publication forwarding and storage

### Oversized outgoing publications

If an outgoing publication would exceed the Client's Maximum Packet Size, the Server MUST discard the packet and treat sending that Application Message as complete [MQTT-3.1.2-24, MQTT-3.1.2-25].

### Payload Format Indicator validation

With Payload Format Indicator `1`, the payload MUST be well-formed UTF-8 and the Server MUST forward the indicator unchanged. Validation is optional. A receiver can report invalid format with Reason Code `0x99` in PUBACK, PUBREC, or DISCONNECT as applicable, and a Server validating a Will payload can use CONNACK `0x99` (§§3.1.3.2.3, 3.3.2.3.2, [MQTT-3.3.2-4]).

### Rejecting publications with Disallowed Unicode

A subscribing Client that rejects an otherwise well-formed publication for Disallowed Unicode in its Topic Name or Properties can end delivery with an applicable Reason Code of `0x80` or greater in `PUBACK` for QoS 1 or `PUBREC` for QoS 2. When subscribers enforce the Payload Format Indicator, the same guidance recommends validating the payload at the Server before forwarding (§§5.4.9–5.4.9.3, informative).

### Message expiry before onward delivery

The Server MUST drop a subscriber's copy if the interval elapses before onward delivery starts. When forwarding with a Message Expiry Interval, the Server MUST subtract the time the message waited in the Server from the received interval. For a Will, the configured interval becomes the publication's Message Expiry Interval when the Server publishes it [MQTT-3.3.2-5, MQTT-3.3.2-6, §3.1.3.2.4].

### Message expiry during QoS 2

Once the sender has sent the QoS 2 PUBLISH, it MUST NOT apply Message Expiry to the in-flight exchange. A receiver that applies expiry MUST still complete the QoS 2 acknowledgement sequence [MQTT-4.3.3-7, MQTT-4.3.3-13].

### User Property order on publication

A Server forwarding a PUBLISH MUST preserve every User Property unchanged and in order, including repeated names. When publishing a Will, it MUST also preserve the User Property order [MQTT-3.3.2-17, MQTT-3.3.2-18, MQTT-3.1.3-10].

### Topic remapping and reply metadata

The Server can remap a publication's Topic Name, and the outgoing Topic Name MUST match the receiving subscription's Topic Filter. The Server MUST forward `Response Topic` and `Correlation Data` unchanged [MQTT-3.3.2-3, MQTT-3.3.2-15, MQTT-3.3.2-16].

### QoS 0 retained storage

The Server SHOULD store a new nonempty retained QoS 0 publication and MAY discard it at any time. If it discards the replacement, the topic has no retained message (§3.3.1.3).

### PUBREC with no matching subscribers

A Server that knows there are no matching subscribers MAY return PUBREC `0x10`. This accepts the QoS 2 publication, so the exchange continues with PUBREL and PUBCOMP (§3.5.2.1, Table 3-5).

## QoS progress, duplicates, and ordering

### Receiver deduplication by Packet Identifier

After sending QoS 1 `PUBACK`, the receiver MUST treat a later `PUBLISH` with the same Packet Identifier as new even with `DUP=1`, and a QoS 2 receiver MUST also treat that identifier as new after sending `PUBREC` with a Reason Code of `0x80` or greater or after sending `PUBCOMP` [MQTT-4.3.2-5, MQTT-4.3.3-9, MQTT-4.3.3-12]. While an accepted QoS 2 publication awaits `PUBREL`, the receiver MUST answer repeated `PUBLISH` packets for that identifier with `PUBREC` and suppress duplicate onward deliveries [MQTT-4.3.3-10].

### Retransmission only on Session resumption

Both peers MUST resend unacknowledged QoS 1 and 2 `PUBLISH` packets and outstanding `PUBREL` packets with their original Packet Identifiers only on reconnect with Clean Start `0` and a present Session [MQTT-4.4.0-1]. A `PUBACK` or `PUBREC` with a Reason Code of `0x80` or greater completes the `PUBLISH` for retry purposes, and sending `PUBREL` also ends `PUBLISH` retransmission for that QoS 2 exchange [MQTT-4.4.0-2, MQTT-4.3.3-6].

### Acknowledgements for ignored publications

The Client MUST follow the incoming `PUBLISH` packet's QoS acknowledgement rules even if it discards the Application Message, including when a publication arrives during an unsubscribe or without a matching explicit subscription [MQTT-4.5.0-2, §4.5].

### Client packet ordering

The Client MUST replay QoS 1 and 2 `PUBLISH` packets in their original send order and send `PUBACK` and `PUBREC` in the receive order of the corresponding `PUBLISH` packets [MQTT-4.6.0-1, MQTT-4.6.0-2, MQTT-4.6.0-3]. It MUST send `PUBREL` in the receive order of the corresponding `PUBREC` packets [MQTT-4.6.0-4].

### Ordered Topics for non-shared delivery

For non-shared delivery, the Server MUST treat topics as ordered by default and MAY allow exceptions [MQTT-4.6.0-6]. On an Ordered Topic it MUST forward in receive order per publishing Client, Topic, and QoS [MQTT-4.6.0-5].

For QoS 1, advertising Receive Maximum `1` at both ends of each connection keeps a duplicate from arriving after a later message. A replay can then produce `1,2,3,3,4`, while a larger window can allow `1,2,3,2,3,4` (§4.6, informative).

### Send quota across reconnects and at zero

Initialize the send quota on each Network Connection to a nonzero value at or below the peer's Receive Maximum, and keep processing and responding to other control packets when the quota is zero [MQTT-4.9.0-1, MQTT-4.9.0-3]. Every PUBACK or PUBCOMP and every PUBREC with Reason Code `0x80` or greater restores one slot up to the initial quota, so a PUBCOMP for a replayed PUBREL can arrive while the quota is already full (§4.9).

A zero send quota blocks outgoing QoS 1 and 2 `PUBLISH` packets, and either peer MAY continue or pause its outgoing QoS 0 publications [MQTT-4.9.0-2, §4.9].

## Subscription requests, replay, and removal

### Advertised subscription capabilities

Using a feature that CONNACK declares unavailable is a Protocol Error. For SUBSCRIBE, the DISCONNECT codes are `0x9E` for shared subscriptions, `0xA1` for Subscription Identifiers, and `0xA2` for wildcards, while a Server that supports wildcards MAY use SUBACK `0xA2` to reject a particular wildcard request (§§3.2.2.3.11–3.2.2.3.13).

### Maximum QoS and subscription requests

A Server that advertises Maximum QoS `0` or `1` MUST still accept Requested QoS values `0`, `1`, and `2` in SUBSCRIBE. For CONNECT with a Will QoS above its capabilities, the Server MUST reject and close the connection and SHOULD send CONNACK `0x9B` [MQTT-3.2.2-10, MQTT-3.2.2-12].

### SUBSCRIBE option validation

Setting No Local on a Shared Subscription is a Protocol Error. A Server MUST classify a nonzero reserved bit (bit 6 or 7 of the Subscription Options byte) as a Malformed Packet [MQTT-3.8.3-4, MQTT-3.8.3-5].

### RETAIN on subscription replay

Retained messages replayed when a subscription is established always carry `RETAIN=1`, including when Retain As Published is `0`. Retain Handling controls only the replay at subscription time (§3.8.3.1).

### Delivery before SUBACK and during replacement

A Server can start sending matching PUBLISH packets before it sends SUBACK. When a SUBSCRIBE replaces an identical non-shared filter with Retain Handling `0`, the Server MUST replay matching retained messages and preserve Application Messages through the replacement (§3.8.4, [MQTT-3.8.4-3, MQTT-3.8.4-4]).

### Multiple filters are processed in sequence

Process each filter in SUBSCRIBE or UNSUBSCRIBE as a separate request in packet order, then send one acknowledgement with a result in the same position for each filter. For example, unsubscribing twice from the same existing filter `t` in one packet gives Success (`0x00`) followed by No subscription existed (`0x11`) [MQTT-3.8.4-5, MQTT-3.9.3-1, MQTT-3.10.4-6, MQTT-3.11.3-1, Table 3-9].

```text
A2 09 00 2A 00 00 01 74 00 01 74    # UNSUBSCRIBE: t, t
B0 05 00 2A 00 00 11                # UNSUBACK: Success, No subscription existed
```

### Duplicates after downgrade to QoS 0

A Server MAY send duplicate QoS 0 copies of an Application Message originally published at QoS 1. For a message originally published at QoS 2 and delivered at QoS 0, the informative guidance says the Server should send at most one copy (§3.8.4).

### Delivery after UNSUBSCRIBE

After removing a subscription, the Server MUST stop queuing new messages for it and MUST finish any QoS 1 or 2 deliveries already started. It MAY still deliver messages already buffered for the Client [MQTT-3.10.4-2, MQTT-3.10.4-3, §3.10.4].

## Subscription Identifier associations

### Subscription Identifiers on client publications

A Client-to-Server `PUBLISH` MUST omit Subscription Identifiers. In a Server-to-Client `PUBLISH`, an identifier that did not come from a `SUBSCRIBE` that triggered the delivery is a Protocol Error [MQTT-3.3.4-6, §3.3.4].

### Subscription Identifiers for overlapping filters

If the Server sends one PUBLISH for overlapping matches, it MUST include the identifier of every matching subscription that has one, including repeated values. If it sends separate copies, each copy MUST carry the identifier of its corresponding subscription when one exists [MQTT-3.3.4-3, MQTT-3.3.4-4, MQTT-3.3.4-5].

### Subscription Identifiers on retransmission

Replacing a subscription's filter entry with a SUBSCRIBE carrying a new identifier or no identifier updates or removes the Server's stored association. A retransmitted PUBLISH may use the old or the new identifier, but once the Server sends a PUBLISH with the new one it cannot revert to the old one (§3.8.4).

### Client-side Subscription Identifier mappings

The Server retains Subscription Identifiers as protocol Session State. A Client can maintain its own identifier-to-filter or callback mappings outside protocol Session State, removing mappings for unsubscribed filters and clearing them when CONNACK reports Session Present `0` (§3.8.4).

## Shared subscription selection and recovery

### Shared subscriptions use the full filter as their key

The Server treats each `$share/{ShareName}/{filter}` as a distinct shared subscription, including when two filters overlap under the same ShareName (§4.8.2). For example, `$share/workers/jobs/+` and `$share/workers/jobs/#` each independently select a recipient for `jobs/new`, and a matching non-shared subscription can deliver another copy (§4.8.2).

### Shared-subscription membership follows the Session

Membership survives a dropped Network Connection while the Session persists, and another `SUBSCRIBE` to the same full filter updates the existing membership. A single `UNSUBSCRIBE` using the full filter or the end of the Session removes that Session, and the shared subscription and its undelivered messages are deleted when its last member leaves (§4.8.2).

### Retained replay and granted QoS on shared subscriptions

Joining a shared subscription skips replay of retained messages even for the first member. The Server can grant different Maximum QoS values to members and MUST use the chosen member's grant as the delivery cap [MQTT-4.8.2-3, §4.8.2].

### Shared subscription recovery by QoS

After a connection breaks during QoS 1 delivery, the Server MAY immediately choose another subscriber or wait to retry with the chosen Client, and it SHOULD reassign the message if that Session expires. For QoS 2 it MUST complete delivery when the chosen Client reconnects and MUST NOT reassign it if that Session ends, while a PUBACK or PUBREC of `0x80` or greater requires discarding the message without reassignment at either QoS [MQTT-4.8.2-4, MQTT-4.8.2-5, MQTT-4.8.2-6, §4.8.2].

### Oversized shared publications

If a shared publication exceeds some subscribers' advertised Maximum Packet Size and fits others, the Server can deliver it to an eligible subscriber or discard it for that shared subscription (§3.1.2.11.4).

## Request and response metadata

### Correlation Data on replies

Publish the reply to the request's `Response Topic` and copy any `Correlation Data` to the reply. The basic pattern omits `Response Topic` on the reply itself (§4.10.1, informative).

### Response Information opt-in

A Client can request a CONNACK `Response Information` string with `Request Response Information` in `CONNECT`. A Server can use that optional, implementation-defined string to advertise a Client-specific topic subtree for replies (§4.10.2, informative).
