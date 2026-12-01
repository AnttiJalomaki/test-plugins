# Socket behavior and application control

## TCP zero-window probes

Since 0.13.0, TCP probes peers that advertise a zero receive window
to detect when transmission can resume.

## Withhold TCP SYN-ACK responses

Enable `pause_synack` to let application code withhold TCP SYN-ACK
responses (since 0.13.0).

## TCP reset suppression for raw sockets

smoltcp suppresses its TCP reset response when a raw socket handles
the incoming TCP packet (since 0.13.0).

## ICMP sockets bound to TCP ports

An ICMP socket can bind to a TCP port (since 0.13.0).

## Disable automatic ICMP echo replies

Enable `no-auto-icmp-echo-reply` to disable automatic ICMP echo replies
(since 0.13.0).

## Unfiltered raw sockets

Raw sockets can receive packets across all IP protocols and versions
in unfiltered mode (since 0.13.0).

## Generic socket APIs

The `Socket` enum implements `AnySocket`, so it can be used where
a generic API requires that trait (since 0.13.0).
