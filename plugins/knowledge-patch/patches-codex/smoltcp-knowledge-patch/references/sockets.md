# Sockets

## TCP sockets and local address removal (0.13.0)

A TCP socket now closes when its local IP address is no longer assigned to
the interface. Removing an interface address can therefore close existing
connections.

## TCP zero-window probes (0.13.0)

TCP now probes peers that advertise a zero receive window to detect when
transmission can resume.

## Application-controlled TCP SYN-ACK (0.13.0)

Enable `pause_synack` to let application code withhold TCP SYN-ACK responses.

## TCP resets for packets handled by raw sockets (0.13.0)

smoltcp suppresses its TCP reset response when a raw socket handles the
incoming TCP packet.

## Unfiltered raw sockets (0.13.0)

Raw sockets can now receive packets across all IP protocols and versions in
unfiltered mode.

## ICMP binding to TCP ports (0.13.0)

An ICMP socket can now bind to a TCP port.

## Disable automatic ICMP echo replies (0.13.0)

Enable `no-auto-icmp-echo-reply` to disable automatic ICMP echo replies.

## AnySocket for the Socket enum (0.13.0)

The `Socket` enum now implements `AnySocket`, so it can be used where a
generic API requires that trait.
