# IEEE 802.15.4 radio

## Receive API and buffer destination

From 0.12.2, `ieee802154::Radio::start_recv` is unsafe.
`Radio::recv_timeout` writes incoming data into the caller's `packet` buffer.

## Transmit state

From 0.14.0, a completed transmission leaves the radio disabled.
Start the next operation from that state.

## Optional formatting

The 0.19.0 HAL adds formatting support for types in `ieee802154`.
All chip HAL crates expose an optional `defmt` feature as of that release.
