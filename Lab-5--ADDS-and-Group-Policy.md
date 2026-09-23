# Active Directory OU Structure & Group Policy
**Date:** 2026-09-23
**Course:** SYS-255-02

## Objective
Build an OU structure in Active Directory, create both user- and
computer-scoped Group Policy Objects, restrict which accounts a policy
applies to via security filtering, and verify enforcement on wks01.

## Configuration

**OU structure created under the domain root:**

    SYS255
    ├── Accounts   (users: alice, bob, charlie)
    ├── Computers  (wks01 moved here from default Computers container)
    └── Groups     (custom-desktop security group: alice, bob — not charlie)

**User-scoped GPO — sys255-desktop:**
- Linked to the SYS255 OU, but scoped narrowly via Security Filtering:
  removed the default Authenticated Users entry and added the
  custom-desktop group instead, so only Alice and Bob receive it — Charlie
  does not.
- Setting enabled: Remove Recycle Bin icon from desktop (under User
  Configuration).
- Verified with gpresult /r logged in as Alice — the Recycle Bin was gone
  and the report showed sys255-desktop under Applied Group Policy Objects.

**Computer-scoped GPO — DisableLastLogin:**
- Linked to the SYS255\Computers OU, filtered to Domain Computers (not
  Authenticated Users, since this is a computer policy).
- Setting enabled: Interactive logon: Don't display last signed-in —
  removes the previously-logged-in username from the login screen, showing
  only "Other user" instead.
- Verified with gpupdate /force then gpresult /scope computer /r — showed
  DisableLastLogin applied, and confirmed visually at the login screen
  after signing out.

## Useful Tech Terms

**Security filtering** — by default, a GPO applies to all Authenticated
Users in the OU it's linked to. Security filtering narrows that down to a
specific group, user, or computer — removing Authenticated Users and
adding a named group instead. Important gotcha: computer accounts still
need at least read access to the GPO even for a user-only policy, since
computers are what actually retrieve and process Group Policy from the
domain controller — deleting Authenticated Users without adding
Domain Computers back can silently break processing entirely.

**User vs. Computer Configuration scope** — settings under "User
Configuration" apply after a specific person logs in and follow that user
account; settings under "Computer Configuration" apply at boot, before any
login, and affect the machine (and therefore anyone who later logs into
it) regardless of which account signs in. This is why the Recycle Bin
policy (per-user experience) and the last-login-display policy (affects the
login screen itself, before any user is chosen) live in different halves of
the GPO editor.

**gpresult /r vs. gpresult /scope computer /r** — the first shows both user
and computer policy results for whoever is currently logged in; scoping to
/scope computer isolates just the computer-side policies, which is
useful when troubleshooting a policy that shouldn't depend on which user is
logged in.

## Troubleshooting / Notes
- Removing Authenticated Users from the Security Filter without first
  adding a replacement (Domain Computers for the computer-scoped policy)
  triggers a warning from Group Policy Management itself — a helpful
  built-in check against accidentally breaking policy processing entirely.
- A computer policy change doesn't take effect until either gpupdate
  /force or a reboot — checking gpresult immediately after editing a GPO
  without refreshing first can make a correctly-configured policy look like
  it failed.

## Current Network Diagram

**Devices, hostnames, IPs, and services:**

| Device | Hostname | IP Address | Role |
|---|---|---|---|
| Firewall | fw01-drew | WAN: 10.0.17.x (assigned), LAN: 10.0.5.2 | pfSense — routes between class WAN and my LAN |
| Domain Controller | ad01-drew | 10.0.5.5 | Active Directory + DNS |
| DHCP Server | dhcp01-drew | 10.0.5.3 | Hands out leases on 10.0.5.0/24 |
| Workstation | wks01-drew | 10.0.5.100 (static) / 10.0.5.101 (DHCP) | Domain-joined Windows client |

**Cabling / topology:**
- Class WAN (SYS-255-01-WAN, 10.0.17.0/24) connects to fw01's WAN interface.
- fw01's LAN interface (10.0.5.2) is the gateway for my internal network
  (10.0.5.0/24).
- ad01, dhcp01, and wks01 all sit on that same internal LAN, each cabled to
  the LAN segment behind fw01.

## Assessment Prep Plan
Since the current VM infrastructure gets wiped before next class:
- Document the current network before it's gone (see table above) —
  hostnames, IPs, gateway, DNS, and the WAN/LAN relationship between fw01,
  ad01, dhcp01, and wks01.
- Review the full command sequence for standing this environment back
  up from scratch: pfSense WAN/LAN config, AD DS promotion + DNS records,
  DHCP scope config, user/group creation, and GPO setup — since the
  assessment will likely require rebuilding some or all of it under time
  pressure.
- Re-read this lab's tech journal entries (Labs 1–5) as a checklist of
  steps already proven to work, rather than re-deriving them from memory.
- Practice the trickiest parts cold: security filtering order-of-
  operations (add replacement before removing Authenticated Users), and the
  MAC-address-to-interface matching from Lab 01, since both are easy to get
  backwards under time pressure.

## Reflection
This lab made OU design and GPO scoping feel less abstract — the contrast
between Charlie (same OU, wrong security group) and Bob (right group)
getting different desktop behavior showed how much of AD administration is
really about carefully scoping who a rule applies to, not just what the
rule does.