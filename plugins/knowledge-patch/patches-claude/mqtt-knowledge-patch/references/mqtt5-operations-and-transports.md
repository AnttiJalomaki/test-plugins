# MQTT 5 Operations and Transports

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

## Will lifecycle and disconnect

### Will Delay on connection takeover

Resuming the same Session before its Will Delay expires suppresses the old connection's Will. A stored Will is published when the old connection closes with a delay of zero, or when the old Session ends, including takeover with Clean Start `1` or an old Session Expiry Interval of zero [MQTT-3.1.2-8, MQTT-3.1.3-9, §3.1.4].

### Retained Wills require retained-message support

A Server without retained-message support MUST reject a `CONNECT` with Will Retain set, SHOULD send CONNACK `0x9A`, and MUST close the Network Connection [MQTT-3.2.2-13].

### Invalid Session Expiry changes in DISCONNECT

If CONNECT used a Session Expiry Interval of zero, a Client DISCONNECT that sets a nonzero interval is invalid. The Server handles it as a Protocol Error (`0x82`), and any stored Will remains subject to publication even if that packet carried Reason Code `0x00` (§§3.14, 3.14.2.2.2, 3.14.4).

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

### Server DISCONNECT requires successful CONNACK

A Server can send DISCONNECT only after sending CONNACK with a Reason Code below `0x80`. This restriction also applies during initial enhanced authentication [MQTT-3.14.0-1].

## Server redirection

### Redirection and optional Server Reference lists

A Client receiving `CONNACK` or `DISCONNECT` with `0x9C` (Use another server) SHOULD switch temporarily, while `0x9D` (Server moved) calls for a permanent switch. The destination can be one the Client already knows, and the Server MAY supply a `Server Reference` that the Client can choose to ignore (§4.11).

A Server Reference in CONNACK or DISCONNECT can carry a space-separated list of alternatives. The format of individual references is implementation-defined, with an optional port and square brackets around IPv6 literals recommended (§4.11, with the example syntax informative).

```text
broker.example:8883 [2001:db8::1]:8883
```

## Error handling

### Malformed Packet and Protocol Error responses

When the specification gives a Reason Code for the error, the Client SHOULD close the Network Connection and SHOULD first send `DISCONNECT` with that code, with `DISCONNECT` optional for an error in `AUTH` (§4.13.1). The Server MUST close the connection and MAY first send `CONNACK` for an error in `CONNECT` or SHOULD first send `DISCONNECT` for an error in another packet [MQTT-4.13.1-1, §4.13.1].

### Error scope of acknowledgement and connection packets

For other errors, an acknowledgement with a Reason Code of `0x80` or greater reports failure for its Packet Identifier and leaves other exchanges unaffected. Selecting a `CONNACK` or `DISCONNECT` Reason Code in that range requires closing the Network Connection, even if the notification is omitted [MQTT-4.13.2-1, §4.13.2].

## Proxies, WebSocket, and conformance

### SOCKSv5 proxy authentication

Clients that support SOCKSv5 should support both anonymous and username/password proxy authentication. Use separate credentials for the proxy and the MQTT Server because SOCKS credentials can travel in cleartext (§5.4.11, informative).

### WebSocket subprotocol and frame handling

The Client MUST offer `mqtt` as a WebSocket subprotocol and the Server MUST select and return `mqtt` [MQTT-6.0.0-3, MQTT-6.0.0-4]. The WebSocket URI is deployment-specific (§6).

Send MQTT Control Packets in binary data frames and close the Network Connection on receipt of any other type of data frame [MQTT-6.0.0-1]. Parse the binary data as a byte stream because a frame can contain part of a Control Packet or several Control Packets [MQTT-6.0.0-2].

### Client and Server conformance

Check each claimed role against its wire-format rules and applicable MUSTs in Chapters 1–4, plus Chapter 6 when using WebSocket. Servers also follow the Topic matching and Subscription rules in §§4.7–4.8, and both roles must interoperate without requiring extensions outside the specification (§§7.1.1–7.1.2).
