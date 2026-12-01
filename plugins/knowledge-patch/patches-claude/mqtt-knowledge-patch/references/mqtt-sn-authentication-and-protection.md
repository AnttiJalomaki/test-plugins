# MQTT-SN Authentication and Protection

## Authentication exchanges

### Connection establishment and AUTH correlation

> **Prerelease (`mqtt-sn-2.0-csd01`):** This guidance may change before stable release.

Wait for CONNACK `0x00` before sending traffic that needs a Virtual Connection. During establishment the Server MUST process only AUTH packets from the Client after CONNECT, and it MUST delete the Virtual Connection after sending a CONNACK with Reason Code `0x80` or higher (§§3.1.19, 3.2.4).

In CONNECT and CONNACK, encode the Authentication block as a one-byte method length, UTF-8 method, two-byte data length, and binary data. AUTH lists a method length followed by the method and binary data as its final field. A Server's AUTH or CONNACK echoes the Packet Identifier of the specific CONNECT or Client AUTH it answers, and the draft suggests choosing random two-byte identifiers for the Client's requests (§§3.1.4, 3.1.14–3.1.17, 3.2.3, 3.2.7–3.2.10, 3.3).

### Re-authentication pauses traffic

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

After a successful `CONNACK`, a Client that supplied an Authentication Method can start re-authentication with `AUTH` `0x19` and MUST reuse that method. Pause other packet flow. Exchange `AUTH` `0x18` while more data is needed, and finish on Server `AUTH` `0x00`. On failure the endpoint MUST send `DISCONNECT` with an appropriate Reason Code and delete the Virtual Connection [MQTT-SN-4.11.1.1-1, MQTT-SN-4.11.1.1-2, §4.11.1.1].

## Credentials and Client identity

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

## Transport authentication and duplicate suppression

### DTLS transport and Client authentication

> **Prerelease (`mqtt-sn-2.0-csd01-foundations`):** This guidance may change before stable release.

MQTT-SN over UDP can use DTLS alone or with Protection Encapsulation, and the draft recommends UDP port `8883` for Servers offering DTLS (§5.4, informative). DTLS Client certificate authentication can supplement or replace MQTT-SN Client authentication through the Authentication Method and Authentication Data fields (§§5.4.1, 5.4.12.3, informative).

### Duplicate delivery on the underlying network

> **Prerelease (`mqtt-sn-2.0-csd01-guidance`):** This guidance may change before stable release.

If the network can duplicate packets, use the Protection Encapsulation Monotonic Counter to eliminate duplicates in connection-oriented traffic, including `CONNECT` and `DISCONNECT`. This is a MUST in §4.2. The draft also lists DTLS, QUIC, TCP, TLS, WebSocket, and non-IP transports as suitable. Over UDP, the guidance recommends sizing the MTU to avoid fragmentation (§4.2, informative).

## Protection Encapsulation

### Packet protection scope and nesting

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

### Encapsulation Reason Codes

> **Prerelease (`mqtt-sn-2.0-csd01-foundations`):** This guidance may change before stable release.

Figure 2-7 lists `0xE6` (Only PROTECTION packet supported) when the receiver expected Protection Encapsulation, with the packet scope “Any packet except PROTECTION and Forwarder Encapsulation.” A `DISCONNECT` can carry `0xE7` (Protection scheme invalid), `0xE8` (Unknown Sender Id), `0xF2` (Protection packet not supported), or `0xF3` (Forwarder Encapsulation not supported).
