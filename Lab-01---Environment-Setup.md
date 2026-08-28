# Virtual Firewall and Windows Client Configuration
**Date:** 2026-08-28
**Course:** SYS-255-02

## Objective
Build the first piece of a small enterprise network in Proxmox: a pfSense
virtual firewall separating my student LAN from the shared class WAN, and a
Windows workstation (wks01) configured to reach the internet through it.

## Network / Server Configuration
- **fw01 (pfSense):** two NICs — WAN (assigned IP on SYS-255-01-WAN segment,
  /24, gateway 10.0.17.2) and LAN (10.0.5.2/24, acting as gateway for my
  segment). Matched MAC addresses on both Proxmox NICs to the vtnet0/vtnet1
  interfaces pfSense reported, to confirm correct "cabling" before assigning
  IPs.
- Disabled DHCP on both interfaces (assigned everything statically), skipped
  IPv6, and used HTTPS-only for the pfSense web GUI instead of HTTP.
- During the GUI setup wizard, unchecked "Block private networks from
  entering via WAN" — needed since the whole lab environment is built on
  RFC1918 space nested inside itself.
- **wks01 (Windows client):** renamed host to `wks01-drew`, created a new
  local admin account (moved off the default `champuser`), and set static
  IP 10.0.5.100/24 with gateway/DNS pointed at fw01 (10.0.5.2).

## Useful Tech Terms 

**Default gateway** — the router a device sends traffic to when the
destination isn't on its local subnet. For wks01, that's fw01's LAN IP
(10.0.5.2); it's the "exit door" of the LAN. Without it set correctly, a host
can talk to other machines on its own subnet but nothing beyond it.

**tracert (traceroute)** — sends packets with increasing TTL values so each
router along the path replies once its TTL hits zero, revealing the hop-by-hop
route. Useful for confirming routing is going where you expect and for
spotting where in the path a connection is failing. Windows uses ICMP;
Linux's `traceroute` defaults to UDP, which is why results can differ between
OSes on the same route ([Cloudflare: What is Traceroute?](https://www.cloudflare.com/learning/network-layer/what-is-traceroute/)).

**RFC1918** — the standard defining the private IP address ranges
(10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16) that aren't routable on the
public internet. This lab environment nests private ranges inside private
ranges (my LAN behind a WAN that's itself private), which is why pfSense's
default "block private networks on WAN" rule had to be disabled — otherwise
it would treat the legitimate upstream WAN traffic as spoofed.

## Troubleshooting / Notes
- Easy to mix up WAN/LAN IP direction when both are RFC1918 — double-checking
  MAC addresses against Proxmox before assigning IPs saved confusion later.
- Had to actively look up `tracert` — knew roughly what it did but not the
  TTL mechanism behind it.

## Reflection
This lab made the WAN/LAN split feel concrete rather than diagram-only —
watching pfSense's console immediately break connectivity when a MAC/interface
was mismatched showed how literal "cabling" is even in a virtual environment.

## Resources
- [Cloudflare: What is Traceroute?](https://www.cloudflare.com/learning/network-layer/what-is-traceroute/)
- [pfSense documentation](https://docs.netgate.com/pfsense/en/latest/)