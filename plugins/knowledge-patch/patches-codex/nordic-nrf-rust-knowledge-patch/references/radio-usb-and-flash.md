# Radio, USB, and flash

## IEEE 802.15.4 receive API

From 0.12.2, `ieee802154::Radio::start_recv` is unsafe.
`Radio::recv_timeout` writes incoming data into the caller's `packet` buffer.

## IEEE 802.15.4 transmit state

From 0.14.0, a completed transmission leaves the radio disabled.
Start the next operation from that state.

## USB compatibility

USB support arrived in 0.13.0. The 0.18.0 HAL updates `nrf-usbd` to 0.3.0,
so align direct `nrf-usbd` dependencies with that version when integrating
with the HAL.

## NVMC and multiwrite flash

The NVMC driver is available from 0.13.0. It implements
`embedded_storage::nor_flash::MultiwriteNorFlash` on supported nRF52 targets
from 0.15.0 and on nRF9160 from 0.15.1.
