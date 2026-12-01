# MQTT 5 Subscriptions and Operations

## Subscription validation and updates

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

### Delivery after UNSUBSCRIBE

After removing a subscription, the Server MUST stop queuing new messages for it and MUST finish any QoS 1 or 2 deliveries already started. It MAY still deliver messages already buffered for the Client [MQTT-3.10.4-2, MQTT-3.10.4-3, §3.10.4].

### Duplicates after downgrade to QoS 0

A Server MAY send duplicate QoS 0 copies of an Application Message originally published at QoS 1. For a message originally published at QoS 2 and delivered at QoS 0, the informative guidance says the Server should send at most one copy (§3.8.4).

## Subscription Identifiers

### Subscription Identifiers on client publications

A Client-to-Server `PUBLISH` MUST omit Subscription Identifiers. In a Server-to-Client `PUBLISH`, an identifier that did not come from a `SUBSCRIBE` that triggered the delivery is a Protocol Error [MQTT-3.3.4-6, §3.3.4].

### Subscription Identifiers for overlapping filters

If the Server sends one PUBLISH for overlapping matches, it MUST include the identifier of every matching subscription that has one, including repeated values. If it sends separate copies, each copy MUST carry the identifier of its corresponding subscription when one exists [MQTT-3.3.4-3, MQTT-3.3.4-4, MQTT-3.3.4-5].

### Subscription Identifiers on retransmission

Replacing a subscription's filter entry with a SUBSCRIBE carrying a new identifier or no identifier updates or removes the Server's stored association. A retransmitted PUBLISH may use the old or the new identifier, but once the Server sends a PUBLISH with the new one it cannot revert to the old one (§3.8.4).

### Client-side Subscription Identifier mappings

The Server retains Subscription Identifiers as protocol Session State. A Client can maintain its own identifier-to-filter or callback mappings outside protocol Session State, removing mappings for unsubscribed filters and clearing them when CONNACK reports Session Present `0` (§3.8.4).

## Shared subscriptions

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

## Request/reply and redirection

### Correlation Data on replies

Publish the reply to the request's `Response Topic` and copy any `Correlation Data` to the reply. The basic pattern omits `Response Topic` on the reply itself (§4.10.1, informative).

### Response Information opt-in

A Client can request a CONNACK `Response Information` string with `Request Response Information` in `CONNECT`. A Server can use that optional, implementation-defined string to advertise a Client-specific topic subtree for replies (§4.10.2, informative).

### Redirection and Server Reference lists

A Client receiving `CONNACK` or `DISCONNECT` with `0x9C` (Use another server) SHOULD switch temporarily, while `0x9D` (Server moved) calls for a permanent switch. The destination can be one the Client already knows, and the Server MAY supply a `Server Reference` that the Client can choose to ignore (§4.11).

A Server Reference in CONNACK or DISCONNECT can carry a space-separated list of alternatives. The format of individual references is implementation-defined, with an optional port and square brackets around IPv6 literals recommended (§4.11, with the example syntax informative).

```text
broker.example:8883 [2001:db8::1]:8883
```

## Enhanced authentication

### Enhanced authentication requires a Client-supplied method

If `CONNECT` omits `Authentication Method`, both peers MUST omit `AUTH` packets and the Server MUST omit `Authentication Method` from `CONNACK` [MQTT-4.12.0-6, MQTT-4.12.0-7]. If the Server does not support the supplied method, it MUST close the connection and MAY first send `CONNACK` `0x8C` (Bad authentication method) or `0x87` (Not Authorized) [MQTT-4.12.0-1].

### Enhanced authentication before CONNACK

A Client that puts Authentication Method in CONNECT MUST restrict subsequent packets to AUTH or DISCONNECT until CONNACK, and both peers MUST repeat the same method in every AUTH and any successful CONNACK [MQTT-3.1.2-30, MQTT-4.12.0-5]. Challenge steps use AUTH `0x18` in either direction, and initial success is CONNACK `0x00` [MQTT-4.12.0-2, MQTT-4.12.0-3, §4.12].

### Traffic during re-authentication

After a successful CONNACK, the Client can start re-authentication with AUTH `0x19` using the original method and continue ordinary traffic under the previous authentication until the Server replies with AUTH `0x00` or re-authentication fails. On failure the endpoint MUST close the Network Connection and SHOULD first send DISCONNECT with an appropriate Reason Code [MQTT-4.12.1-1, MQTT-4.12.1-2, §4.12.1].

### AUTH Success and Authentication Method

AUTH framing defines `F0 00` as implicit Success (§3.15.2.1). The AUTH property rules classify an omitted or duplicated Authentication Method as a Protocol Error, so send explicit Success with exactly one Authentication Method to satisfy the property requirement (§3.15.2.2.2).

```text
F0 06 00 04 15 00 01 6D    # AUTH Success with the negotiated method "m"
```

## Error handling

### Malformed Packet and Protocol Error responses

When the specification gives a Reason Code for the error, the Client SHOULD close the Network Connection and SHOULD first send `DISCONNECT` with that code, with `DISCONNECT` optional for an error in `AUTH` (§4.13.1). The Server MUST close the connection and MAY first send `CONNACK` for an error in `CONNECT` or SHOULD first send `DISCONNECT` for an error in another packet [MQTT-4.13.1-1, §4.13.1].

### Error scope of acknowledgement and connection packets

For other errors, an acknowledgement with a Reason Code of `0x80` or greater reports failure for its Packet Identifier and leaves other exchanges unaffected. Selecting a `CONNACK` or `DISCONNECT` Reason Code in that range requires closing the Network Connection, even if the notification is omitted [MQTT-4.13.2-1, §4.13.2].
