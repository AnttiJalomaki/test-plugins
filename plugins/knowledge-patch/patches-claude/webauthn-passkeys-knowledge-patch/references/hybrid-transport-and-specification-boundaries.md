# Hybrid Transport and Specification Boundaries

Source batch: `ctap-2.2`.

## Proximity and data transfer

QR-initiated hybrid transactions in CTAP 2.2 use BLE for proximity and
an encrypted WebSocket tunnel for data transfer.

BLE as an alternative data channel starts in CTAP 2.3.

## Digital Credentials messages

Check for `dc` in the hybrid handshake before exchanging Digital
Credentials API messages in JSON.

Direct CTAP communication uses CBOR.
