# AD DS and DNS Configuration
**Date:** 2026-09-05
**Course:** SYS-255-02

## Objective
Stand up a Windows Server 2022 domain controller (ad01) providing Active
Directory and DNS for the 10.0.5.0/24 network, join wks01 to the new domain,
and configure name resolution between fw01, ad01, and wks01.

## Network / Server Configuration
- **ad01:** static IP 10.0.5.5/24, gateway/DNS initially 10.0.5.2 (fw01)
  during setup, hostname `ad01-drew`.
- Installed AD DS role, promoted ad01 to a new forest: **drew.local**. Got a
  DNS delegation warning during promotion since `.local` isn't a real
  top-level domain — expected and safe to ignore for an internal-only lab
  domain.
- After promotion, ad01's own DNS flipped to point at itself (127.0.0.1),
  forwarding anything it can't resolve to fw01.
- Added manual DNS records since fw01 wasn't discoverable by name yet:
  A record for **fw01-drew** → 10.0.5.2, plus a reverse lookup zone
  (10.0.5.0/24) so PTR records work in both directions.
- Created two named domain accounts instead of using the shared
  `Administrator` login: `drew.theberge-adm` (Domain Admin) and
  `drew.theberge` (standard user, not added to Domain Admins).
- Repointed **wks01's** DNS to 10.0.5.5 (ad01) — required before it could
  join the domain — then joined it to drew.local and confirmed by logging in
  with the domain account (not the local one).

## Tech Terms Worth Digging Into

**Forward vs. reverse DNS lookup** — forward resolves a hostname to an IP
(what most people think of as "DNS"); reverse does the opposite, resolving an
IP back to a hostname via a PTR record in a reverse lookup zone. They're
maintained separately — creating an A record doesn't automatically create its
PTR record, which is why ad01 threw a warning about the missing reverse
zone until one was created.

**Domain Admin vs. Local Admin** — a Local Administrator account only has
authority over the single machine it's created on; a Domain Admin account
(managed in Active Directory) has authority across every machine joined to
the domain. Both can be named "Administrator," which is exactly why the
lab has us create distinctly-named accounts (`-adm` suffix) instead of relying
on the generic one.

**DNS forwarding** — when a DNS server can't resolve a query itself, it
passes ("forwards") the request to another DNS server. ad01 forwards
unresolved queries to fw01, which in turn forwards to its own upstream DNS —
a chain that lets an internal domain (drew.local) coexist with normal
internet name resolution.

## Troubleshooting / Notes
- Before ad01 had a DNS record for fw01, pinging it by name failed and only
  pinging by IP worked — a good reminder that hostname resolution isn't
  automatic just because two machines can route to each other.
- wks01 couldn't join the domain until its DNS was manually pointed at ad01
  first — the domain-join process depends on DNS to even locate the domain
  controller.

## Reflection
This lab made clear how much of "the network working" is really "DNS
working" — routing was already fine from Lab 01, but nothing resolved by
name until the DNS records and forwarding chain were explicitly built out.