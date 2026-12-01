# MQTT-SN Sessions, Topics, and Delivery

## Session and Virtual Connection lifecycle

### MQTT 5 features adopted by MQTT-SN

> **Prerelease (`2.0-csd01`):** This guidance may change before stable release.

MQTT-SN 2.0 adopts Session Expiry, Maximum Packet Size, Assigned Client Identifier, and the `SUBSCRIBE` options No Local, Retain Handling, and Retain as Published. Enhanced Authentication uses `CONNECT`, `CONNACK`, and the new `AUTH` packet (§1.1.1).

### Network Identity and Virtual Connections

> **Prerelease (`2.0-csd01`):** This guidance may change before stable release.

A Virtual Connection binds a Network Identity to a Session through the Client Identifier. The Network Identity may be a network address, a DTLS connection ID, or a Protection Packet Sender Identifier. A Session can span consecutive Virtual Connections, including over a connectionless transport such as UDP (§§1.3, 1.6.1).

### Client Identifier encoding and Session state

> **Prerelease (`mqtt-sn-2.0-csd01`):** This guidance may change before stable release.

Read the optional UTF-8 Client Identifier or Assigned Client Identifier from the remaining bytes of CONNECT or CONNACK. If CONNECT has an empty identifier, the Server MUST assign one unused by any current Session. Servers MUST support identifiers of 1–23 bytes using ASCII letters and digits, and the draft suggests a 36-character UUID for newly assigned identifiers (§§3.1.18, 3.2.11).

CONNECT carries an optional four-byte Session Expiry Interval in seconds. Zero or omission ends the Session when the Virtual Connection is deleted, and `0xFFFFFFFF` keeps the Session indefinitely. If CONNACK reports Session Present and the Client lacks Session State, the Client MUST delete the Virtual Connection. If CONNACK reports no Session and the Client continues, the Client MUST discard any local Session State (§§3.1.9, 3.2.2.1).

### Virtual Connection packet routing

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

The receiver MUST associate incoming packets with an existing Virtual Connection except for `CONNECT`, `PUBWOS`, `ADVERTISE`, `SEARCHGW`, and `GWINFO` [MQTT-SN-4.2.1-1]. For a Disconnected Client with Session State, the Server MUST withhold Session traffic and resume processing it only after `CONNECT` [MQTT-SN-4.14-1, MQTT-SN-4.14-2].

### Keep Alive supervision

> **Prerelease (`mqtt-sn-2.0-csd01`):** This guidance may change before stable release.

Use a positive two-byte Keep Alive in seconds. Zero is a Protocol Error. Send PINGREQ when there is no other traffic to meet the interval. The Server deletes the Virtual Connection after 1.5 times the interval without a Client control packet, and the Client sends DISCONNECT and deletes the Virtual Connection if it exhausts PINGREQ attempts without a PINGRESP (§3.1.6).

### Redirection to a known Server

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

A `CONNACK` or `DISCONNECT` with `0x9C` (Use another server) directs a temporary switch, while `0x9D` (Server moved) directs a permanent switch. In either case the Client SHOULD switch to an alternative it already knows (§4.10).

## Topic representation and alias lifetime

### Full Topic Names, Topic Types, and alias pools

> **Prerelease (`2.0-csd01`):** This guidance may change before stable release.
> **Prerelease (`mqtt-sn-2.0-csd01-foundations`):** This guidance may change before stable release.

Use a full Topic Name or a two-byte Topic Alias for native 2.0 publish packets. The native format removes the 1.2 Short Topic Name and supports both Session and Predefined Topic Aliases (§§1.1.1, 1.3, 1.6.1).

The two-bit Topic Type is `0b00` for a Session Topic Alias, `0b01` for a Predefined Topic Alias, and `0b11` for a Topic Name or Topic Filter. Value `0b10` is reserved, and Session and Predefined aliases use separate pools, with the Predefined mappings configured on both peers (§2.4, Fig. 2-8).

```text
06 03 00 00 07 78    # QoS 0 PUBLISH, Session Topic Alias 7, payload "x"
06 03 01 00 07 78    # QoS 0 PUBLISH, Predefined Topic Alias 7, payload "x"
```

### Use an existing alias for PUBLISH

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

Either sender MUST use the mapped alias in `PUBLISH` when one exists. On receipt, resolve an alias to its Topic Name before further processing and keep subscription filters as text [MQTT-SN-4.7.2-1, §4.7.2].

### Predefined aliases are shared and stable

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

Configure the same Predefined Topic Alias catalog for all Clients of a Server outside protocol exchanges and keep its mappings fixed for the duration of a Session. `PUBLISH` to a Predefined Topic Alias unknown to the receiver is a Protocol Error [MQTT-SN-4.7.2.1-1, MQTT-SN-4.7.2.1-2].

### Session alias lifetime and registration

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

Allocate each Session Topic Alias per Session. Its mapping survives Virtual Connection replacement while the same Session continues, subject to the `SLEEPREQ` alias retention flag [MQTT-SN-4.7.2.2-1, §4.7.2.2]. A successful subscription by exact Topic Filter MUST return a Session or Predefined alias in `SUBACK`. For delivery under a wildcard subscription with no existing alias for the concrete topic, §4.7.2.2 describes the Server creating a Session alias and announcing it with `REGISTER` [MQTT-SN-4.7.2.2-2].

A Session alias MUST map to a different Topic Name from any Predefined alias, even when their numeric values coincide. If a Client requests an alias for a Topic Name already mapped by a Predefined alias, the Server MUST return that Predefined alias and its Topic Type in `REGACK` with `0x1A` (Topic Alias Exists) [MQTT-SN-4.7.2.2-4, MQTT-SN-4.7.2.2-5, MQTT-SN-4.7.2.2-6].

## Requests, retries, and delivery

### One outstanding request per direction

> **Prerelease (`mqtt-sn-2.0-csd01`):** This guidance may change before stable release.
> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

The PUBLISH description refers to §4.9 for the full scope of the outstanding-request limit (§3.6.3.7).

The Virtual Connection limit includes QoS 1 and 2 `PUBLISH`, `PUBREC`, `PUBREL`, `REGISTER`, `SUBSCRIBE`, `UNSUBSCRIBE`, `PINGREQ`, `SLEEPREQ`, and `AUTH`. Each endpoint MUST wait for the acknowledgement before starting another listed request. If a listed request arrives with a different Packet Identifier while one from that peer is outstanding, send `DISCONNECT` `0x93` (Receive Maximum Exceeded) and delete the Virtual Connection [MQTT-SN-4.9-1, MQTT-SN-4.9-2].

### Retries on the same Virtual Connection

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

After an unanswered Retry Interval, either endpoint may retry `REGISTER`, QoS 1 or 2 `PUBLISH`, or `PUBREL`. The Client may also retry `SUBSCRIBE`, `UNSUBSCRIBE`, `SLEEPREQ`, and `PINGREQ`. `CONNECT` and `AUTH` MUST NOT be retried, and the `CONNECT`–`AUTH`–`CONNACK` sequence MUST finish without retries [MQTT-SN-4.4.2-1, MQTT-SN-4.4.2-2]. After the last retry, wait one more Retry Interval for the reply, then delete the Virtual Connection if it never arrives [MQTT-SN-4.4.2-3].

A retry MUST preserve Protection Encapsulation when the original used it, and the outer protection bytes may change [MQTT-SN-4.4.2-4]. The draft requires an identical inner packet [MQTT-SN-4.4.2-5] and separately requires setting `DUP=1` on a retransmitted QoS 2 `PUBLISH` [MQTT-SN-4.3.4-4, MQTT-SN-4.4.1-3].

### Replay when resuming a Session

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

On reconnect with Clean Start `0` and Session Present, both endpoints MUST resend unacknowledged QoS 1 and 2 `PUBLISH` and `PUBREL` packets with their original Packet Identifiers. A `PUBACK` or `PUBREC` with Reason Code `0x80` or greater completes the corresponding `PUBLISH` and forbids its retransmission [MQTT-SN-4.4.1-1, MQTT-SN-4.4.1-2].

### Congestion delay and retry settings

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

After Congestion (`0xF1`), wait a configured Congestion Delay before making a new request. The informative examples use a Congestion Delay above five minutes, three to five retries, an initial wait of five seconds plus a one-second starting backoff, and a 60-second Retry Interval cap (§§C.2–C.4). Double the backoff each retry, sample fresh jitter bounded by the initial Retry Interval, and cap their sum. Set the Retry Interval above the network round-trip time and aim to finish the retry cycle before Keep Alive expires (§4.4.2, informative).

### Ordered delivery with one request in flight

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

For Ordered Topics, the Server MUST forward messages from each publishing Client in reception order for the same topic and QoS. All topics MUST be ordered by default, with an optional administrative override [MQTT-SN-4.6-1, MQTT-SN-4.6-2]. The one-in-flight limit means QoS 1 duplicates can appear consecutively, such as `1,2,3,3,4`, even across reconnects (§4.6, informative).

### Sessionless publication and retention

> **Prerelease (`2.0-csd01`):** This guidance may change before stable release.
> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

Use `PUBWOS` (`0x12`) to publish without a Session at the receiver. Omit the Packet Identifier (§1.6.1, Figs. 2-4 and 2-5).

A receiver MAY accept ownership of a `PUBWOS` message and MUST treat an accepted message as QoS 0. The receiver sends no response and the sender performs no retry. Multiple receivers can process the same packet (§4.3.1).

An accepted `PUBWOS` with `RETAIN=1` replaces the retained message for its topic. An empty payload still goes through normal processing and MUST clear the retained message for that topic [MQTT-SN-4.13-1, MQTT-SN-4.13-2, MQTT-SN-4.13-3].

### Duplicate delivery on the underlying network

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

If the network can duplicate packets, use the Protection Encapsulation Monotonic Counter to eliminate duplicates in connection-oriented traffic, including `CONNECT` and `DISCONNECT`. This is a MUST in §4.2. The draft also lists DTLS, QUIC, TCP, TLS, WebSocket, and non-IP transports as suitable. Over UDP, the guidance recommends sizing the MTU to avoid fragmentation (§4.2, informative).

## Text validation and error handling

### UTF-8 validation and U+FEFF

> **Prerelease (`mqtt-sn-2.0-csd01-foundations`):** This guidance may change before stable release.

UTF-8 fields MUST be well formed and MUST exclude surrogate encodings (`U+D800`–`U+DFFF`) and `U+0000`. Violations are Malformed Packets, and receivers MUST preserve `EF BB BF` as `U+FEFF` even at the start of a string [MQTT-SN-1.7.4-1, MQTT-SN-1.7.4-2, MQTT-SN-1.7.4-3].

### Disallowed Unicode policy

> **Prerelease (`mqtt-sn-2.0-csd01-foundations`):** This guidance may change before stable release.

Senders SHOULD NOT include `U+0001`–`U+001F`, `U+007F`–`U+009F`, or Unicode noncharacters, and receivers MAY treat a packet containing them in a UTF-8 field as malformed (§1.7.4). When subscribers reject these code points, the informative guidance recommends validating at the Server before forwarding or using subscribers that tolerate these code points, since QoS 1 or 2 redelivery can repeatedly trigger Virtual Connection deletion (§5.4.9).

### Malformed packets and protocol errors

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

A Client detecting either error on a Virtual Connection SHOULD send `DISCONNECT` and MUST delete that connection. A Server MAY send `DISCONNECT` and MUST delete the associated Virtual Connection if one exists, with `CONNECT`, `PUBWOS`, `ADVERTISE`, `SEARCHGW`, and `GWINFO` outside this rule. For a `CONNECT` error the Server MAY send `CONNACK`. Use `0x81` for a Malformed Packet or `0x82` for a Protocol Error unless a more specific code applies [MQTT-4.12.1-1, MQTT-4.12.1-2].

### Failure acknowledgements and connection deletion

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

A Reason Code of `0x80` or greater in a publish, registration, subscription, or unsubscription acknowledgement reports a failure for the packet identified by its Packet Identifier. For that range of Reason Codes in `CONNACK` or `DISCONNECT`, the Virtual Connection MUST be deleted even if the notification is omitted [MQTT-4.12.2-1, §4.12.2].

## Discovery and optional capabilities

### Optional packet support

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

Support for `ADVERTISE`, `SEARCHGW`, `GWINFO`, and `PUBWOS` is optional. Forwarder and Protection Encapsulation are also optional capabilities. Direct Client-to-Server reachability can remove the need for Forwarder Encapsulation, and an authenticated channel such as DTLS can supply authenticity without Protection Encapsulation (§4.15).

### Gateway discovery and duplicate suppression

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

A Gateway should advertise or answer discovery only when it can accept subscriptions and forward messages. Clients can populate a Gateway list from `ADVERTISE` and `GWINFO`, and use the advertised Duration to age out entries after consecutive missed advertisements. Example values are an interval above 15 minutes for network-wide advertisements and two to three missed advertisements (§§C.3, C.7, informative).

Before broadcasting `SEARCHGW`, wait a random SEARCHGW Delay and suppress the send if an identical search arrives. A Client replying with cached Gateway information waits a random GWINFO Delay and suppresses its reply if any `GWINFO` arrives during the wait, giving Gateways priority. The example delay settings are five seconds each. Back off exponentially before retrying an unanswered search (§§C.3, C.7, informative).
