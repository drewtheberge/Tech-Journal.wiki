# DHCP Configuration
**Date:** 2026-09-18
**Course:** SYS-255-02

## Objective
Configure dhcp01 as a DHCP server for the 10.0.5.0/24 network, verify lease
assignment from WKS01, capture the DHCP exchange in Wireshark, and adjust
lease timing.

## Network / Server Configuration
- dhcp01 (10.0.5.3) hands out leases from a pool of 10.0.5.101–10.0.5.125,
  with gateway 10.0.5.2, DNS 10.0.5.5, and domain drew.local set via
  `dhcpd.conf`.
- WKS01 set to obtain an IP automatically, received 10.0.5.101 with correct
  gateway/DNS/domain — confirmed dhcp01 is serving leases correctly.
- Changed `default-lease-time` to 3600 (1 hour) and `max-lease-time` to
  14400 (4 hours) in the subnet block of `dhcpd.conf`.

## Useful Tech Terms

**DORA process** — the four-message DHCP exchange: Discover (client
broadcasts for a server), Offer (server proposes an IP), Request (client
formally asks for that IP), Ack (server confirms). Watching this in
Wireshark made it clear DHCP isn't a single request/response — it's a
negotiation, and all four messages share a transaction ID so you can tie
them together.

**Lease time vs. max lease time** — `default-lease-time` is what a client
gets if it doesn't ask for a specific duration; `max-lease-time` is the
hard ceiling even if a client requests longer. Useful for balancing address
churn (short leases free up the pool faster) against network chatter (short
leases mean more frequent renewal traffic).

**DHCP logs (`/var/log/messages`)** — dhcpd logs every OFFER/REQUEST/ACK
with the client's MAC and hostname, which is genuinely useful for tracing
"who has this IP" after the fact instead of only trusting the client's own
`ipconfig` output.

## Troubleshooting / Notes
- Had to restart the dhcpd service and force a renew on WKS01 before the
  new lease time took effect — config changes to dhcpd.conf aren't live
  until the service reloads.

## Reflection
Seeing the DORA handshake in Wireshark tied together something that felt
abstract in the reading — DHCP isn't just "the server assigns an IP," it's
a four-step negotiation with retries and confirmation built in.