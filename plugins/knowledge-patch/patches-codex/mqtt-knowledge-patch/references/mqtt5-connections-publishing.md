# MQTT 5 Connections and Publishing

## Connection establishment and Session State

### CONNECT with a Password alone

MQTT 5 allows a `CONNECT` with the Password Flag set and the User Name Flag clear. Omit the User Name field and encode the Password as Binary Data (§§3.1.2.8–3.1.2.9, 3.1.3.6, [MQTT-3.1.2-16, MQTT-3.1.2-19]).

```text
10 11 00 04 4D 51 54 54 05 42 00 3C 00 00 01 63 00 01 70
```

This opens a clean Session for ClientID `c` with Keep Alive 60 seconds and a one-byte Password `0x70`.

### Pipelining before CONNACK

Without enhanced authentication, a Client can send control packets immediately after `CONNECT`, before it receives `CONNACK`. If the Server rejects `CONNECT`, it MUST leave subsequent Client data unprocessed, with an exception for `AUTH` [MQTT-3.1.4-6].

### Session Present mismatches

A Client with no local Session State that receives Session Present `1` MUST close the Network Connection and can reconnect with Clean Start `1`. A Client that receives Session Present `0` MUST discard any old local Session State if it continues on that connection, and a Server sending a nonzero CONNACK Reason Code MUST set Session Present to `0` [MQTT-3.2.2-4, MQTT-3.2.2-5, MQTT-3.2.2-6].

### Server Session State at disconnect

The Server records the existence of even an empty Session and can optionally queue pending QoS 0 publications as part of Session State (§4.1). Both peers MUST preserve Session State while the Network Connection is open, and the Server MUST discard it once the connection is closed and the Session Expiry Interval has elapsed [MQTT-4.1.0-1, MQTT-4.1.0-2].

### Request Problem Information exceptions

With CONNECT Request Problem Information set to `0`, the Server MUST omit Reason String and User Properties from packets other than PUBLISH, CONNACK, and DISCONNECT, where the normal property rules still apply. If the Client receives either property on another packet, it uses DISCONNECT `0x82` under §4.13 [MQTT-3.1.2-29, §3.1.2.11.7].

## Wills and disconnects

### Will Delay on connection takeover

Resuming the same Session before its Will Delay expires suppresses the old connection's Will. A stored Will is published when the old connection closes with a delay of zero, or when the old Session ends, including takeover with Clean Start `1` or an old Session Expiry Interval of zero [MQTT-3.1.2-8, MQTT-3.1.3-9, §3.1.4].

### Retained Wills require retained-message support

A Server without retained-message support MUST reject a `CONNECT` with Will Retain set, SHOULD send CONNACK `0x9A`, and MUST close the Network Connection [MQTT-3.2.2-13].

### Server DISCONNECT requires successful CONNACK

A Server can send DISCONNECT only after sending CONNACK with a Reason Code below `0x80`. This restriction also applies during initial enhanced authentication [MQTT-3.14.0-1].

### Invalid Session Expiry changes in DISCONNECT

If CONNECT used a Session Expiry Interval of zero, a Client DISCONNECT that sets a nonzero interval is invalid. The Server handles it as a Protocol Error (`0x82`), and any stored Will remains subject to publication even if that packet carried Reason Code `0x00` (§§3.14, 3.14.2.2.2, 3.14.4).

### Authorization failures in DISCONNECT

The `0x87` (Not authorized) DISCONNECT Reason Code is reserved for the Server (Table 3-10).

## Publication metadata, size, and expiry

### Topic Alias error codes

A PUBLISH with alias zero or above the advertised Topic Alias Maximum uses DISCONNECT `0x94` (Topic Alias invalid). An in-range alias with no mapping and an empty Topic Name uses DISCONNECT `0x82` (Protocol Error) (§3.3.4).

### Oversized outgoing publications

If an outgoing publication would exceed the Client's Maximum Packet Size, the Server MUST discard the packet and treat sending that Application Message as complete [MQTT-3.1.2-24, MQTT-3.1.2-25].

### Payload Format Indicator validation

With Payload Format Indicator `1`, the payload MUST be well-formed UTF-8 and the Server MUST forward the indicator unchanged. Validation is optional. A receiver can report invalid format with Reason Code `0x99` in PUBACK, PUBREC, or DISCONNECT as applicable, and a Server validating a Will payload can use CONNACK `0x99` (§§3.1.3.2.3, 3.3.2.3.2, [MQTT-3.3.2-4]).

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

### Rejecting publications with Disallowed Unicode

A subscribing Client that rejects an otherwise well-formed publication for Disallowed Unicode in its Topic Name or Properties can end delivery with an applicable Reason Code of `0x80` or greater in `PUBACK` for QoS 1 or `PUBREC` for QoS 2. When subscribers enforce the Payload Format Indicator, the same guidance recommends validating the payload at the Server before forwarding (§§5.4.9–5.4.9.3, informative).

## QoS exchanges and retransmission

### PUBREC with no matching subscribers

A Server that knows there are no matching subscribers MAY return PUBREC `0x10`. This accepts the QoS 2 publication, so the exchange continues with PUBREL and PUBCOMP (§3.5.2.1, Table 3-5).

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

### Send quota and reconnects

Initialize the send quota on each Network Connection to a nonzero value at or below the peer's Receive Maximum, and keep processing and responding to other control packets when the quota is zero [MQTT-4.9.0-1, MQTT-4.9.0-3]. Every PUBACK or PUBCOMP and every PUBREC with Reason Code `0x80` or greater restores one slot up to the initial quota, so a PUBCOMP for a replayed PUBREL can arrive while the quota is already full (§4.9).

A zero send quota blocks outgoing QoS 1 and 2 `PUBLISH` packets, and either peer MAY continue or pause its outgoing QoS 0 publications [MQTT-4.9.0-2, §4.9].
