# MQTT-SN Sessions and Delivery

## Connection and Session lifecycle

### Network Identity and Virtual Connections

> **Prerelease (`2.0-csd01`):** This guidance may change before stable release.

A Virtual Connection binds a Network Identity to a Session through the Client Identifier. The Network Identity may be a network address, a DTLS connection ID, or a Protection Packet Sender Identifier. A Session can span consecutive Virtual Connections, including over a connectionless transport such as UDP (§§1.3, 1.6.1).

### Virtual Connection packet routing

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

The receiver MUST associate incoming packets with an existing Virtual Connection except for `CONNECT`, `PUBWOS`, `ADVERTISE`, `SEARCHGW`, and `GWINFO` [MQTT-SN-4.2.1-1]. For a Disconnected Client with Session State, the Server MUST withhold Session traffic and resume processing it only after `CONNECT` [MQTT-SN-4.14-1, MQTT-SN-4.14-2].

### Client Identifier encoding and Session state

> **Prerelease (`mqtt-sn-2.0-csd01`):** This guidance may change before stable release.

Read the optional UTF-8 Client Identifier or Assigned Client Identifier from the remaining bytes of CONNECT or CONNACK. If CONNECT has an empty identifier, the Server MUST assign one unused by any current Session. Servers MUST support identifiers of 1–23 bytes using ASCII letters and digits, and the draft suggests a 36-character UUID for newly assigned identifiers (§§3.1.18, 3.2.11).

CONNECT carries an optional four-byte Session Expiry Interval in seconds. Zero or omission ends the Session when the Virtual Connection is deleted, and `0xFFFFFFFF` keeps the Session indefinitely. If CONNACK reports Session Present and the Client lacks Session State, the Client MUST delete the Virtual Connection. If CONNACK reports no Session and the Client continues, the Client MUST discard any local Session State (§§3.1.9, 3.2.2.1).

### Will encoding and connection takeover

> **Prerelease (`mqtt-sn-2.0-csd01`):** This guidance may change before stable release.

When CONNECT bit 1 is set, the Will Flags byte uses bits 0–1 for Topic Type, bits 2–3 for QoS, and bit 4 for Retain. QoS 3 is malformed. The Will topic field is a two-byte alias or name length. For Topic Type `0b11`, follow the length with the UTF-8 name, then the Will Payload Length and binary payload. With an alias, the payload length immediately follows the alias (§§3.1.2.2, 3.1.3, 3.1.10–3.1.13).

The Server publishes the stored Will when the Virtual Connection is deleted or the Session ends unless the Client has cleared it with a normal DISCONNECT. On a valid CONNECT that takes over an existing Client Identifier, send the old connection DISCONNECT `0x8E`, delete it, and publish its stored Will under the ordinary Will rules (§§3.1.2.2, 3.1.19).

### Keep Alive supervision

> **Prerelease (`mqtt-sn-2.0-csd01`):** This guidance may change before stable release.

Use a positive two-byte Keep Alive in seconds. Zero is a Protocol Error. Send PINGREQ when there is no other traffic to meet the interval. The Server deletes the Virtual Connection after 1.5 times the interval without a Client control packet, and the Client sends DISCONNECT and deletes the Virtual Connection if it exhausts PINGREQ attempts without a PINGRESP (§3.1.6).

### Redirection to a known Server

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

A `CONNACK` or `DISCONNECT` with `0x9C` (Use another server) directs a temporary switch, while `0x9D` (Server moved) directs a permanent switch. In either case the Client SHOULD switch to an alternative it already knows (§4.10).

## Topic alias lifecycle and registration

### Use an existing alias for PUBLISH

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

Either sender MUST use the mapped alias in `PUBLISH` when one exists. On receipt, resolve an alias to its Topic Name before further processing and keep subscription filters as text [MQTT-SN-4.7.2-1, §4.7.2].

### Predefined aliases are shared and stable

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

Configure the same Predefined Topic Alias catalog for all Clients of a Server outside protocol exchanges and keep its mappings fixed for the duration of a Session. `PUBLISH` to a Predefined Topic Alias unknown to the receiver is a Protocol Error [MQTT-SN-4.7.2.1-1, MQTT-SN-4.7.2.1-2].

### Directional registration and Session alias lifetime

> **Prerelease (`mqtt-sn-2.0-csd01`):** This guidance may change before stable release.

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

A Client requests an alias with REGISTER bit 0 clear and supplies the Topic Name after the Packet Identifier. A Server announces the mapping with bit 0 set and inserts the assigned two-byte Session Topic Alias before the Topic Name. The UTF-8 Topic Name occupies the packet remainder (§3.4).

REGACK uses bits 0–1 for a Session or Predefined alias type and bit 2 for presence of the two-byte alias. A Client acknowledging a Server mapping clears bit 2 and omits the alias (§3.5).

Allocate each Session Topic Alias per Session. Its mapping survives Virtual Connection replacement while the same Session continues, subject to the `SLEEPREQ` alias retention flag [MQTT-SN-4.7.2.2-1, §4.7.2.2]. A successful subscription by exact Topic Filter MUST return a Session or Predefined alias in `SUBACK`. For delivery under a wildcard subscription with no existing alias for the concrete topic, §4.7.2.2 describes the Server creating a Session alias and announcing it with `REGISTER` [MQTT-SN-4.7.2.2-2].

A Session alias MUST map to a different Topic Name from any Predefined alias, even when their numeric values coincide. If a Client requests an alias for a Topic Name already mapped by a Predefined alias, the Server MUST return that Predefined alias and its Topic Type in `REGACK` with `0x1A` (Topic Alias Exists) [MQTT-SN-4.7.2.2-4, MQTT-SN-4.7.2.2-5, MQTT-SN-4.7.2.2-6].

## Delivery, identifiers, and retries

### Packet Identifier allocation and reuse

> **Prerelease (`2.0-csd01`):** This guidance may change before stable release.

Start new Client exchanges that require an identifier and Server QoS 1 or 2 publishes with an unused nonzero identifier [MQTT-SN-2.2-1, MQTT-SN-2.2-3]. `PUBLISH`, `SUBSCRIBE`, and `UNSUBSCRIBE` share an identifier pool per sender within a Session, so simultaneous publishes in opposite directions can use the same value. Reuse an identifier after processing `PUBACK`, `PUBCOMP`, a `PUBREC` with Reason Code `0x80` or greater, or the corresponding `SUBACK` or `UNSUBACK`. The publish acknowledgement chain and the subscribe and unsubscribe acknowledgements MUST echo the originating identifier (§2.2, [MQTT-SN-2.2-4]).

### PUBACK can report errors at any QoS

> **Prerelease (`2.0-csd01`):** This guidance may change before stable release.

Use `PUBACK` for normal QoS 1 acknowledgement. It can also report a publish error at any QoS (Fig. 2-4).

### One outstanding request per direction

> **Prerelease (`mqtt-sn-2.0-csd01`):** This guidance may change before stable release.

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

The Virtual Connection limit includes QoS 1 and 2 `PUBLISH`, `PUBREC`, `PUBREL`, `REGISTER`, `SUBSCRIBE`, `UNSUBSCRIBE`, `PINGREQ`, `SLEEPREQ`, and `AUTH`. Each endpoint MUST wait for the acknowledgement before starting another listed request. If a listed request arrives with a different Packet Identifier while one from that peer is outstanding, send `DISCONNECT` `0x93` (Receive Maximum Exceeded) and delete the Virtual Connection [MQTT-SN-4.9-1, MQTT-SN-4.9-2].

The PUBLISH constraint in §3.6.3.7 also refers to §4.9 for the other request types in this scope.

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

## Sessionless delivery

### PUBWOS ownership, acknowledgements, and retained messages

> **Prerelease (`2.0-csd01`):** This guidance may change before stable release.

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

Use `PUBWOS` (`0x12`) to publish without a Session at the receiver. Omit the Packet Identifier (§1.6.1, Figs. 2-4 and 2-5).

A receiver MAY accept ownership of a `PUBWOS` message and MUST treat an accepted message as QoS 0. The receiver sends no response and the sender performs no retry. Multiple receivers can process the same packet (§4.3.1).

An accepted `PUBWOS` with `RETAIN=1` replaces the retained message for its topic. An empty payload still goes through normal processing and MUST clear the retained message for that topic [MQTT-SN-4.13-1, MQTT-SN-4.13-2, MQTT-SN-4.13-3].

## Sleeping and waking

### Sleep Duration and alias retention

> **Prerelease (`mqtt-sn-2.0-csd01`):** This guidance may change before stable release.

SLEEPREQ bit 0 preserves Session Topic Aliases when set. Clear it to release Session Topic Aliases and renegotiate them when Awake or Active. Send a positive four-byte Sleep Duration in seconds. A granted request suspends Keep Alive and starts the Sleep Duration timer while keeping the Virtual Connection. If the Client is already Asleep, a new SLEEPREQ restarts its sleep cycle. The Client can go to sleep without waiting for SLEEPRESP (§3.15).

SLEEPRESP bit 0 signals a replacement Sleep Duration. The response echoes the SLEEPREQ identifier and can omit Reason Code `0x00` (Success) (§3.16).

```text
01 00 2A 00 00 00 3C    # SLEEPREQ body: retain aliases, identifier 42, 60 s
00 00 2A                # SLEEPRESP body: accept duration, implicit success
```

### Wake cycles and queued messages

> **Prerelease (`mqtt-sn-2.0-csd01`):** This guidance may change before stable release.

A sleeping Client wakes its Virtual Connection with PINGREQ, whose body is just its Packet Identifier. The Server moves that Client to Awake, stops Sleep Duration processing, and starts Retry Timer processing. It MUST respond with PINGRESP if the Virtual Connection exists. If it sends DISCONNECT because the connection is missing, it MUST use `0xF4`. The Server can send WAKEUP as an advisory signal, and the Client can ignore it or begin the Awake procedure (§§3.11, 3.14).

Set CONNECT bit 4 and supply a one-byte Default Awake Messages value to cap delivery per Awake period. Zero or omission leaves the cap to the Server. PINGRESP ends the Awake period and can append a one-byte queue count after the echoed identifier in either Awake or Active state. The count is inferred from packet length: `0` means empty, `1`–`254` is an exact count, and `0xFF` means an unspecified positive count (§§3.1.8, 3.12).

### Packets allowed during sleep and wake cycles

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

The Asleep list in §4.14 permits only `PINGREQ`, `CONNECT`, and `DISCONNECT` from the Client. §4.14.2 also describes renewing sleep with `SLEEPREQ`. An Awake Client MUST restrict sends to `PUBACK`, `PUBREC`, `PUBCOMP`, `REGACK`, `CONNECT`, and `DISCONNECT`. Send `CONNECT` to become Active for ordinary Session traffic [MQTT-SN-4.14-3, MQTT-SN-4.14-4].

### Sleep timeout, buffering, and wake completion

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

The Server MUST delete an Asleep Client's Virtual Connection after 1.5 times its Sleep Duration without a control packet. It MUST buffer QoS 1 and 2 messages while the Client sleeps and honor all QoS acknowledgement and retry steps when the Client wakes. Buffering QoS 0 is optional [MQTT-SN-4.14.2-1, MQTT-SN-4.14.2-2, MQTT-SN-4.14.2-5, §4.14.2].

If the Awake delivery cap leaves a backlog, the closing `PINGRESP` MUST report the remaining count or an unspecified positive count [MQTT-SN-4.14.2-4]. With no buffered packets, send `PINGRESP` immediately [MQTT-SN-4.14.2-7]. Sending `PINGRESP` returns the Client to Asleep at the Server and restarts the Sleep Duration timer (§4.14.2).

## Errors and Virtual Connection deletion

### Malformed packets and protocol errors

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

A Client detecting either error on a Virtual Connection SHOULD send `DISCONNECT` and MUST delete that connection. A Server MAY send `DISCONNECT` and MUST delete the associated Virtual Connection if one exists, with `CONNECT`, `PUBWOS`, `ADVERTISE`, `SEARCHGW`, and `GWINFO` outside this rule. For a `CONNECT` error the Server MAY send `CONNACK`. Use `0x81` for a Malformed Packet or `0x82` for a Protocol Error unless a more specific code applies [MQTT-4.12.1-1, MQTT-4.12.1-2].

### Failure acknowledgements and connection deletion

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

A Reason Code of `0x80` or greater in a publish, registration, subscription, or unsubscription acknowledgement reports a failure for the packet identified by its Packet Identifier. For that range of Reason Codes in `CONNACK` or `DISCONNECT`, the Virtual Connection MUST be deleted even if the notification is omitted [MQTT-4.12.2-1, §4.12.2].
