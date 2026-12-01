# MQTT 5 Framing and Properties

## Packet framing

### Variable Byte Integer encodings must be minimal

Variable Byte Integers MUST use the fewest bytes that encode the value. Apply the check to Remaining Length, Property Length, Property Identifiers, and Subscription Identifier values [MQTT-1.5.5-1, §§2.1.4, 2.2.2, Table 2-4].

```text
00       # Canonical encoding of zero
80 00    # Overlong encoding of zero
```

### Invalid fixed-header flags

Reserved fixed-header flags MUST have the values assigned to their packet type. A mismatch is a Malformed Packet (`0x81`) [MQTT-2.1.3-1, §2.1.3, Table 2-6].

### Compact acknowledgements with an explicit Reason Code

For PUBACK, PUBREC, PUBREL, and PUBCOMP, Remaining Length `2` means implicit success, and `3` means an explicit Reason Code with an omitted zero Property Length. DISCONNECT uses Remaining Length `0` for implicit normal disconnection and `1` for an explicit Reason Code with an omitted zero Property Length (§§3.4.2–3.7.2, 3.14.2).

```text
40 02 00 2A       # PUBACK, Packet Identifier 42, implicit success
40 03 00 2A 10    # Server PUBACK, Packet Identifier 42, no matching subscribers
E0 01 04          # Client DISCONNECT with Will Message
```

## Property encoding and diagnostics

### Property placement and wire types

A property identifier disallowed in its packet or property block, or a value with the wrong wire type, makes the packet malformed. Report `0x81` in CONNACK or DISCONNECT as applicable under the error-handling rules (§2.2.2.2, Table 2-4).

### Response Topic and Correlation Data in Will Properties

A Will can carry Response Topic (`0x08`, UTF-8 Encoded String) and Correlation Data (`0x09`, Binary Data). Encode them in the Will Properties block in the CONNECT payload (§2.2.2, Table 2-4).

```text
08 08 00 01 72 09 00 01 00    # Will Properties length 8, topic "r", correlation byte 0x00
```

### Reason String packet scope

Reason String (`0x1F`) is a UTF-8 Encoded String valid on CONNACK, PUBACK, PUBREC, PUBREL, PUBCOMP, SUBACK, UNSUBACK, DISCONNECT, and AUTH (Table 2-4).

### Request Problem Information exceptions

With CONNECT Request Problem Information set to `0`, the Server MUST omit Reason String and User Properties from packets other than PUBLISH, CONNACK, and DISCONNECT, where the normal property rules still apply. If the Client receives either property on another packet, it uses DISCONNECT `0x82` under §4.13 [MQTT-3.1.2-29, §3.1.2.11.7].

## Reason Code scopes

### Packet Identifier Reason Codes

Packet Identifier in use (`0x91`) is valid on PUBACK, PUBREC, SUBACK, and UNSUBACK. Packet Identifier not found (`0x92`) is valid on PUBREL and PUBCOMP (Table 2-6).

### Topic and payload Reason Codes

Topic Filter invalid (`0x8F`) is valid on SUBACK, UNSUBACK, and DISCONNECT. Topic Name invalid (`0x90`) and Payload format invalid (`0x99`) are valid on CONNACK, PUBACK, PUBREC, and DISCONNECT (Table 2-6).

### Quota and rate Reason Codes

Quota exceeded (`0x97`) is valid on CONNACK, PUBACK, PUBREC, SUBACK, and DISCONNECT. Message rate too high (`0x96`) is valid only on DISCONNECT, and Connection rate exceeded (`0x9F`) is valid on CONNACK and DISCONNECT (Table 2-6).

### Server availability Reason Codes

Server unavailable (`0x88`) is valid only on CONNACK, Server busy (`0x89`) is valid on CONNACK and DISCONNECT, and Server shutting down (`0x8B`) is valid only on DISCONNECT (Table 2-6).

### Topic Alias error codes

A PUBLISH with alias zero or above the advertised Topic Alias Maximum uses DISCONNECT `0x94` (Topic Alias invalid). An in-range alias with no mapping and an empty Topic Name uses DISCONNECT `0x82` (Protocol Error) (§3.3.4).

### Authorization failures in DISCONNECT

The `0x87` (Not authorized) DISCONNECT Reason Code is reserved for the Server (Table 3-10).
