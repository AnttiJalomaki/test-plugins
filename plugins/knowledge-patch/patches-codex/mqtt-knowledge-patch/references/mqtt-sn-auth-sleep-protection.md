# MQTT-SN Authentication, Sleep, and Protection

## Authentication and identity

### Connection establishment and AUTH correlation

> **Prerelease (`mqtt-sn-2.0-csd01`):** This guidance may change before stable release.

Wait for CONNACK `0x00` before sending traffic that needs a Virtual Connection. During establishment the Server MUST process only AUTH packets from the Client after CONNECT, and it MUST delete the Virtual Connection after sending a CONNACK with Reason Code `0x80` or higher (§§3.1.19, 3.2.4).

In CONNECT and CONNACK, encode the Authentication block as a one-byte method length, UTF-8 method, two-byte data length, and binary data. AUTH lists a method length followed by the method and binary data as its final field. A Server's AUTH or CONNACK echoes the Packet Identifier of the specific CONNECT or Client AUTH it answers, and the draft suggests choosing random two-byte identifiers for the Client's requests (§§3.1.4, 3.1.14–3.1.17, 3.2.3, 3.2.7–3.2.10, 3.3).

### Re-authentication pauses traffic

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

After a successful `CONNACK`, a Client that supplied an Authentication Method can start re-authentication with `AUTH` `0x19` and MUST reuse that method. Pause other packet flow. Exchange `AUTH` `0x18` while more data is needed, and finish on Server `AUTH` `0x00`. On failure the endpoint MUST send `DISCONNECT` with an appropriate Reason Code and delete the Virtual Connection [MQTT-SN-4.11.1.1-1, MQTT-SN-4.11.1.1-2, §4.11.1.1].

### MQTT-BASIC credentials

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

Set the `CONNECT` Authentication Method to `MQTT-BASIC`. Encode Authentication Data as the UTF-8 username and binary password, each preceded by its own two-byte big-endian byte length. The Server MUST respond with `CONNACK` (§4.11.1.2).

```text
00 01 75 00 01 70    # Authentication Data for username "u" and password byte 0x70
```

### MQTT-ENHANCED credentials and authentication

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

Set the outer `CONNECT` Authentication Method to `MQTT-ENHANCED`. Its Authentication Data carries username (UTF-8), password (binary), inner MQTT Authentication Method (UTF-8), and inner MQTT Authentication Data (binary), in that order, each with a two-byte big-endian byte length. Subsequent `AUTH` and `CONNACK` packets in the exchange MUST omit the username and password and keep `MQTT-ENHANCED` as their outer method (§4.11.1.2).

```text
00 01 75 00 01 70 00 08 47 53 32 2D 4B 52 42 35 00 00
# Authentication Data for "u", password byte 0x70, GS2-KRB5, and empty initial data
```

### SASL PLAIN credentials

> **Prerelease (`mqtt-sn-2.0-csd01-foundations`):** This guidance may change before stable release.

For SASL PLAIN, carry the username and password in the `CONNECT` Authentication Data field. This authenticates the Client to the Server, and the Client can use a DTLS Server certificate to authenticate the Server (§§5.4.1, 5.4.3, informative).

### Client Identifier authorization

> **Prerelease (`mqtt-sn-2.0-csd01-foundations`):** This guidance may change before stable release.

Before accepting a connection, the Server should check that the authenticated Client is authorized to use the supplied Client Identifier, which gives access to the associated Session State (§5.4.2, informative).

### DTLS transport and Client authentication

> **Prerelease (`mqtt-sn-2.0-csd01-foundations`):** This guidance may change before stable release.

MQTT-SN over UDP can use DTLS alone or with Protection Encapsulation, and the draft recommends UDP port `8883` for Servers offering DTLS (§5.4, informative). DTLS Client certificate authentication can supplement or replace MQTT-SN Client authentication through the Authentication Method and Authentication Data fields (§§5.4.1, 5.4.12.3, informative).

## Sleep and wake cycles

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

## Packet protection

### Protection Encapsulation scope and nesting

> **Prerelease (`2.0-csd01`):** This guidance may change before stable release.
> **Prerelease (`mqtt-sn-2.0-csd01`):** This guidance may change before stable release.

Protection Encapsulation (`0xFF`) wraps MQTT-SN packets for packet-level authentication and encryption using symmetric keys (§§1.1.1, 1.6.1, Fig. 2-4).

When an endpoint supports Protection Encapsulation and has the peer's shared key, it MUST protect every MQTT-SN packet exchanged with that peer. The originator applies protection. A Forwarder can wrap a protected packet, and a Forwarder Encapsulation is prohibited as the payload of Protection Encapsulation (§§3.17, 3.17.8).

### Protection prefix and length flags

> **Prerelease (`mqtt-sn-2.0-csd01`):** This guidance may change before stable release.

After the packet header, encode one byte each for Protection Flags and Scheme, then the eight-byte Sender Identifier, four unpredictable Random bytes, optional Cryptographic Material, and optional big-endian Monotonic Counter. Follow these fields with the protected packet and the Authentication Tag, which covers all preceding fields. Increment a counter in use on every send, with counters independent of Session and destination (§§3.17.2–3.17.9).

```text
Flags bits 1..0   Counter bytes: 0 -> 0, 1 -> 2, 2 -> 4, 3 reserved
Flags bits 3..2   Crypto bytes:   0 -> 0, 1 -> 2, 2 -> 4, 3 -> 12
Flags bits 7..4   Tag length:     0 provider-defined, 1 nominal, 2..3 reserved
                                  4..15 encode 16 * value bits for auth-only
Example          0x1E selects a nominal tag, 12 crypto bytes, and a 4-byte counter
```

AEAD requires the nominal tag length code `1`. For authentication-only truncation, take leftmost bits and reject a length above the scheme's nominal tag size (§3.17.2.3).

### Protection Scheme byte and nonces

> **Prerelease (`mqtt-sn-2.0-csd01`):** This guidance may change before stable release.

Choose the scheme code separately from the flags (§3.17.3).

```text
00, 01       HMAC-SHA256, HMAC-SHA3-256 (256-bit tags)
02..04       CMAC with 128-, 192-, 256-bit keys (128-bit tags)
3C..3F       Provider-defined authentication-only
40..42       AES-CCM with 64-bit tags and 128-, 192-, 256-bit keys
43..45       AES-CCM with 128-bit tags and 128-, 192-, 256-bit keys
46..48       AES-GCM with 128-bit tags and 128-, 192-, 256-bit keys
49           ChaCha20/Poly1305 (256-bit key, 128-bit tag)
F0..FF       Provider-defined AEAD
```

Hash the encoded prefix from the outer Length field through the last field before the protected packet. Use the first 13 bytes of SHA-256 for AES-CCM or the first 12 bytes for AES-GCM and ChaCha20/Poly1305. The Cryptographic Material field can carry key derivation material or additional randomness (§§3.17.3, 3.17.5–3.17.6).
