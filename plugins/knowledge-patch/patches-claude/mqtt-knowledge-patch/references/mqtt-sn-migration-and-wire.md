# MQTT-SN Migration and Wire Format

## Protocol migration and optional capabilities

### Will and sleep packet changes

> **Prerelease (`2.0-csd01`):** This guidance may change before stable release.

Carry the Will in `CONNECT` and drop the MQTT-SN 1.2 Will-message exchange. Request sleep with `SLEEPREQ` and handle the `SLEEPRESP` reply. `DISCONNECT` now acts as a one-way notification (§1.1.1).

### MQTT 5 features adopted by MQTT-SN

> **Prerelease (`2.0-csd01`):** This guidance may change before stable release.

MQTT-SN 2.0 adopts Session Expiry, Maximum Packet Size, Assigned Client Identifier, and the `SUBSCRIBE` options No Local, Retain Handling, and Retain as Published. Enhanced Authentication uses `CONNECT`, `CONNACK`, and the new `AUTH` packet (§1.1.1).

### Optional packet support

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

Support for `ADVERTISE`, `SEARCHGW`, `GWINFO`, and `PUBWOS` is optional. Forwarder and Protection Encapsulation are also optional capabilities. Direct Client-to-Server reachability can remove the need for Forwarder Encapsulation, and an authenticated channel such as DTLS can supply authenticity without Protection Encapsulation (§4.15).

### Legacy QoS −1 PUBLISH compatibility

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

A deployment can optionally accept or send the Appendix C MQTT-SN 1.2 compatibility form and process received messages at QoS 0. Set flags bits 5–6 to `0b11`, clear DUP and reserved bits 2–3, and set bit 4 for Retain as needed. Topic Type `0b00` carries a length and UTF-8 Topic Name, `0b01` carries a Predefined Topic Alias, and `0b10` carries a two-byte Short Topic Name (§C.6, informative).

```text
60  Flags for Topic Name, QoS −1, Retain clear
61  Flags for Predefined Topic Alias, QoS −1, Retain clear
62  Flags for Short Topic Name, QoS −1, Retain clear
```

## Packet framing and fields

### Packet Type values

> **Prerelease (`2.0-csd01`):** This guidance may change before stable release.

Read one Packet Type byte after the Length field. CSD01 changes the 1.2 assignments and reserves `0x00` and `0x19`–`0xFC` (Fig. 2-4).

```text
01 CONNECT       02 CONNACK       03 PUBLISH        04 PUBACK
05 PUBREC        06 PUBREL        07 PUBCOMP        08 SUBSCRIBE
09 SUBACK        0A UNSUBSCRIBE   0B UNSUBACK       0C PINGREQ
0D PINGRESP      0E DISCONNECT    0F AUTH           10 REGISTER
11 REGACK        12 PUBWOS        13 SLEEPREQ       14 SLEEPRESP
15 WAKEUP        16 ADVERTISE     17 SEARCHGW       18 GWINFO
FD Forwarder Encapsulation
FE Session Encapsulation
FF Protection Encapsulation
```

### Both Packet Length encodings are mandatory to receive

> **Prerelease (`2.0-csd01`):** This guidance may change before stable release.

Length counts the whole packet, including the Length field itself. An initial `0x01` means the next two bytes are the big-endian total length (up to 65,535 bytes). Any other first byte is the total length. Clients and Servers MUST accept both forms [MQTT-SN-2.1.2-1]. Use the underlying network's packet limit when sending because MQTT-SN has no fragmentation or reassembly (§2.1.2, informative).

```text
04 0C 00 01          # PINGREQ, Packet Identifier 1, one-byte Length
01 00 06 0C 00 01    # Same PINGREQ with a three-byte Length
```

### Packet Identifier presence

> **Prerelease (`2.0-csd01`):** This guidance may change before stable release.

A Packet Identifier is a two-byte big-endian value. `CONNECT`, `CONNACK`, `AUTH`, `REG{ISTER,ACK}`, `PING{REQ,RESP}`, and `SLEEP{REQ,RESP}` carry one, as do the subscribe and unsubscribe exchanges and the publish acknowledgements. `DISCONNECT` has an optional identifier. `PUBLISH` carries one at QoS 1 or 2 and MUST omit it at QoS 0 (Fig. 2-5, [MQTT-SN-2.2-2]).

### CONNECT flags and mandatory fields

> **Prerelease (`mqtt-sn-2.0-csd01`):** This guidance may change before stable release.

Set Protocol Version to `0x02`. Encode Clean Start, Will, Authentication, Session Expiry, Default Awake Messages, Allow Network Address Changes, and Allow Server Suggested Values in bits 0 through 6 respectively. Clear bit 7. The Will, Authentication, Session Expiry, and Default Awake Messages bits control field presence (§§3.1.2–3.1.9).

```text
01 00 2A 02 00 1E 01 00 6E 6F 64 65
# CONNECT body: Clean Start, identifier 42, version 2, Keep Alive 30 s,
# Maximum Packet Size 256, Client Identifier "node"
```

### CONNACK flags and negotiated values

> **Prerelease (`mqtt-sn-2.0-csd01`):** This guidance may change before stable release.

Bits 0–3 are Session Present, Session Expiry present, Server Keep Alive present, and Authentication present. The individual definitions assign bits 2 and 3 even though §3.2.2 includes them in its reserved range (§§3.2.2.1–3.2.2.4).

Set CONNECT bit 6 to let the Server replace Keep Alive and Session Expiry in CONNACK and Sleep Duration in SLEEPRESP. With bit 6 clear, the Server MUST omit those fields. Both peers use any replacement supplied, with omitted replacements falling back to the Client's values (§§3.1.2.7, 3.2.5–3.2.6, 3.16.3).

### Maximum Packet Size receive limit

> **Prerelease (`mqtt-sn-2.0-csd01`):** This guidance may change before stable release.

CONNECT advertises a two-byte limit on the whole control packet sent to the Client. The draft assigns `0` the meaning “no additional limit” and separately requires a value of at least `10`. Use a value of at least `10` to advertise a finite limit. The Server MUST discard an oversized outgoing packet and treat delivery of its Application Message as complete. A Client receiving an oversized packet sends DISCONNECT `0x95` (§3.1.7).

### PUBLISH and PUBWOS body encoding

> **Prerelease (`mqtt-sn-2.0-csd01`):** This guidance may change before stable release.

In PUBLISH, bits 0–1 select Topic Type, bit 4 is Retain, bits 5–6 encode QoS, and bit 7 is DUP at QoS 1 or 2 and reserved at QoS 0. Bits 2–3 are reserved, as is QoS value 3 for native PUBLISH. After the flags and any Packet Identifier, encode a two-byte alias or a two-byte name length followed by the UTF-8 Topic Name. The payload consumes the remainder and can be empty (§§3.6.2–3.6.3).

```text
03 00 01 74 78          # QoS 0 PUBLISH body for topic "t", payload "x"
23 00 2A 00 01 74 78    # QoS 1 body for the same message, identifier 42
```

PUBWOS uses only Topic Type and Retain in the flags. It allows a Topic Name or Predefined Topic Alias. Either endpoint can send it, and a Gateway forwarding it to MQTT MUST use QoS 0. Use the packet type registry for PUBLISH and PUBWOS. Figure 3-7 lists conflicting values (§3.6).

## Topics and subscription fields

### Full Topic Names, Topic Types, and alias pools

> **Prerelease (`2.0-csd01`):** This guidance may change before stable release.

> **Prerelease (`mqtt-sn-2.0-csd01-foundations`):** This guidance may change before stable release.

Use a full Topic Name or a two-byte Topic Alias for native 2.0 publish packets. The native format removes the 1.2 Short Topic Name and supports both Session and Predefined Topic Aliases (§§1.1.1, 1.3, 1.6.1).

The two-bit Topic Type is `0b00` for a Session Topic Alias, `0b01` for a Predefined Topic Alias, and `0b11` for a Topic Name or Topic Filter. Value `0b10` is reserved, and Session and Predefined aliases use separate pools, with the Predefined mappings configured on both peers (§2.4, Fig. 2-8).

```text
06 03 00 00 07 78    # QoS 0 PUBLISH, Session Topic Alias 7, payload "x"
06 03 01 00 07 78    # QoS 0 PUBLISH, Predefined Topic Alias 7, payload "x"
```

### SUBSCRIBE flags and topic field

> **Prerelease (`mqtt-sn-2.0-csd01`):** This guidance may change before stable release.

Encode Topic Type in bits 0–1, Retain Handling in bits 2–3, Retain as Published in bit 4, Maximum QoS in bits 5–6, and No Local in bit 7. Retain Handling and Maximum QoS each reject the value 3 as a Protocol Error. Follow the Packet Identifier with the two-byte alias or a nonempty UTF-8 Topic Filter that consumes the packet remainder (§3.7).

```text
B7 00 2A 73 2F 2B   # SUBSCRIBE body for filter "s/+", identifier 42
                    # Retain Handling 1, Retain as Published, QoS 1, No Local
```

### SUBACK alias selection

> **Prerelease (`mqtt-sn-2.0-csd01`):** This guidance may change before stable release.

SUBACK bit 2 signals an alias, and bits 0–1 give its type. With no alias, clear bit 2 and set Topic Type to Predefined Topic Alias. Omit the alias for a wildcard Topic Filter or a subscription to a Predefined Topic Alias. If SUBACK returns an alias, the Server MUST use it in subsequent PUBLISH packets for that topic to the Client (§3.8).

### UNSUBSCRIBE with an alias

> **Prerelease (`mqtt-sn-2.0-csd01`):** This guidance may change before stable release.

Encode Topic Type in bits 0–1, then send the Packet Identifier and either the two-byte alias or the UTF-8 filter as the packet remainder. A Server MUST resolve an alias to its Topic Name before doing an exact character-by-character match against the Session's filters. It sends UNSUBACK even when no subscription was removed (§3.9).

## UTF-8 validation

### UTF-8 validation and U+FEFF

> **Prerelease (`mqtt-sn-2.0-csd01-foundations`):** This guidance may change before stable release.

UTF-8 fields MUST be well formed and MUST exclude surrogate encodings (`U+D800`–`U+DFFF`) and `U+0000`. Violations are Malformed Packets, and receivers MUST preserve `EF BB BF` as `U+FEFF` even at the start of a string [MQTT-SN-1.7.4-1, MQTT-SN-1.7.4-2, MQTT-SN-1.7.4-3].

### Disallowed Unicode policy

> **Prerelease (`mqtt-sn-2.0-csd01-foundations`):** This guidance may change before stable release.

Senders SHOULD NOT include `U+0001`–`U+001F`, `U+007F`–`U+009F`, or Unicode noncharacters, and receivers MAY treat a packet containing them in a UTF-8 field as malformed (§1.7.4). When subscribers reject these code points, the informative guidance recommends validating at the Server before forwarding or using subscribers that tolerate these code points, since QoS 1 or 2 redelivery can repeatedly trigger Virtual Connection deletion (§5.4.9).

## Diagnostics and Reason Code scopes

### DISCONNECT presence flags and diagnostics

> **Prerelease (`mqtt-sn-2.0-csd01`):** This guidance may change before stable release.

Bits 0–2 signal Packet Identifier, Session Expiry Interval, and Reason Code respectively. The optional UTF-8 Reason String occupies the packet remainder. An omitted Reason Code defaults to `0x00` and clears the Server's stored Will on receipt from the Client. Either endpoint can report a missing Virtual Connection with DISCONNECT `0xF4`. The Server can echo the offending Packet Identifier for diagnosis (§§3.13–3.13.4, 3.13.6–3.13.7).

```text
05 00 2A F4    # DISCONNECT body: identifier 42, No Virtual Connection Exists
```

Clients alone can send the four-byte Session Expiry Interval in DISCONNECT. If CONNECT used expiry zero, a nonzero expiry in DISCONNECT triggers `0x82`. The sender MUST stop sending on the Virtual Connection and delete it. The receiver MUST stop sending on it and SHOULD delete it (§§3.13.5, 3.13.7).

### MQTT-SN Reason Code scopes

> **Prerelease (`2.0-csd01`):** This guidance may change before stable release.

Responses can carry a one-byte Reason Code, with `0x00`–`0x7F` indicating success and `0x80` or greater indicating failure. `DISCONNECT` also allows a diagnostic Reason String (§§1.1.1, 2.3).

- `0x1A` (Topic Alias Exists) is a `REGACK` success code when a Session Topic Alias was requested and a Session or Predefined Topic Alias already exists.
- `0x83` (Implementation specific error) and `0x87` (Not authorized) are also valid on `REGACK`.
- `0x91` (Packet identifier in use) applies to `REGACK`, `PINGRESP`, and `SLEEPRESP` as well as `PUBACK`, `PUBREC`, `SUBACK`, and `UNSUBACK`.
- `0x94` (Topic alias invalid) is limited to a Transparent Gateway's Server-to-Client `DISCONNECT`.

### Unknown alias and congestion Reason Codes

> **Prerelease (`mqtt-sn-2.0-csd01-foundations`):** This guidance may change before stable release.

`0xF0` (Unknown Topic Alias) applies to `PUBACK`, `PUBREC`, `SUBACK`, `UNSUBACK`, and `REGACK`. `0xF1` (Congestion) signals that a request can be tried again later and applies to `CONNACK`, `PUBACK`, `PUBREC`, `SUBACK`, and `REGACK` (Fig. 2-7).

### Packet size and quota Reason Code scopes

> **Prerelease (`mqtt-sn-2.0-csd01-foundations`):** This guidance may change before stable release.

`0x95` (Packet too large) is valid on `CONNACK` and `DISCONNECT`. `0x97` (Quota exceeded) is valid on `REGACK`, `SUBACK`, and `DISCONNECT` (Fig. 2-7).

### Transparent Gateway Reason Codes

> **Prerelease (`mqtt-sn-2.0-csd01-foundations`):** This guidance may change before stable release.

Figure 2-7 limits the following codes to Transparent Gateways. Each is valid on Server-to-Client `DISCONNECT` and in the additional packet scopes shown below.

- `0x99` (Payload format invalid) on `PUBACK` or `PUBREC`.
- `0x9A` (Retain not supported) and `0x9B` (QoS not supported) on `CONNACK`.
- `0x9E` (Shared subscription not supported), `0xA1` (Subscription identifiers not supported), and `0xA2` (Wildcard subscription not supported) on `SUBACK`.

## Encapsulation and gateway discovery

### Connection Encapsulation and address changes

> **Prerelease (`mqtt-sn-2.0-csd01`):** This guidance may change before stable release.

Only a Client that set CONNECT bit 5 can use this envelope to associate a new network address with its existing Virtual Connection. With bit 5 clear, the Server sends DISCONNECT and deletes the Virtual Connection on receiving the envelope. The allowed inner packets are PUBLISH, SUBSCRIBE, UNSUBSCRIBE, REGISTER, DISCONNECT, SLEEPREQ, and PINGREQ. Process the inner packet normally after identifying the Virtual Connection (§§3.1.2.6, 3.18).

### Connection and Forwarder Encapsulation lengths

> **Prerelease (`mqtt-sn-2.0-csd01`):** This guidance may change before stable release.

Set the outer Length to the number of bytes through the end of the Client Identifier for Connection Encapsulation or the Client Addressing Information for Forwarder Encapsulation. The independently framed inner packet starts at that byte offset. For example, with the short Length form and Client Identifier `node`, encode an outer Length of `6`. A Gateway can return the Forwarder's addressing bytes unchanged so the Forwarder can route a reply (§§3.18.1–3.18.3, 3.19.1–3.19.3).

### SEARCHGW network information

> **Prerelease (`mqtt-sn-2.0-csd01`):** This guidance may change before stable release.

SEARCHGW can contain only the header, or it can append transport-specific search information whose presence and size come from packet Length. For a network such as ZigBee that uses a broadcast radius, a one-byte radius can go in that field (§3.20.2).

### Gateway discovery and duplicate suppression

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

A Gateway should advertise or answer discovery only when it can accept subscriptions and forward messages. Clients can populate a Gateway list from `ADVERTISE` and `GWINFO`, and use the advertised Duration to age out entries after consecutive missed advertisements. Example values are an interval above 15 minutes for network-wide advertisements and two to three missed advertisements (§§C.3, C.7, informative).

Before broadcasting `SEARCHGW`, wait a random SEARCHGW Delay and suppress the send if an identical search arrives. A Client replying with cached Gateway information waits a random GWINFO Delay and suppresses its reply if any `GWINFO` arrives during the wait, giving Gateways priority. The example delay settings are five seconds each. Back off exponentially before retrying an unanswered search (§§C.3, C.7, informative).
