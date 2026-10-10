# Windows Server Core (FS01) & Remote Administration via RSAT
**Date:** 2026-10-10
**Course:** SYS-255-02

## Objective
Build a new file server (FS01) on Windows Server Core, join it to the
domain, manage it remotely from AD02 using RSAT, install File Services
and FSRM, create a Sales share with group-based permissions, and map
that share automatically with Group Policy.

## Configuration

**FS01 (Server Core):**
- hostname `FS01-drew`, static IP 10.0.5.8/24, gateway/DNS pointed at
  fw01/ad01, joined to drew.local.
- Entire setup (local admin creation, network config, computer rename,
  domain join) done through `sconfig` — no GUI, no desktop shell.

**RSAT (on AD02):**
- Installed the File Services Tools and File Server Resource Manager
  Tools features (RSAT itself is a *Feature*, not a Role) so FS01 can be
  administered remotely without logging into it directly.
- Added FS01 under Server Manager's All Servers group — both AD02 and
  FS01 now show Online/manageable from one console.
- On FS01, ran `netsh advfirewall firewall set rule group="Remote File
  Server Resource Manager Management" new enable=yes` to open the
  firewall for remote FSRM management, then connected to FS01 with FSRM
  from AD02 to confirm it worked.

**Sales share and permissions:**
- Created OU structure, a `Sales-Users` global security group, and two
  standard users (Alice, Bob) — Alice added to Sales-Users, Bob left out.
- Created the `Sales` share on FS01 via Server Manager's SMB Quick Share,
  removed the default "Everyone" share permission, and granted
  `Sales-Users` Full Control instead.
- Verified from WKS02: Alice (in the group) can read/write to
  `\\fs01-drew\sales`; Bob (not in the group) gets Access Denied on both.

**Group Policy drive mapping:**
- Created a GPO (`Map-Sales-Drive`) scoped to the Sales-Users group that
  maps `\\FS01\Sales` as the S:\ drive automatically at login.
- Verified with `gpresult /r` as Alice — the GPO appears under Applied
  Group Policy Objects, and S:\ shows up under Network locations without
  any manual mapping.

## Useful Tech Terms

**Server Core** — a Windows Server installation option with no desktop
GUI, managed entirely through the command line (`sconfig`, PowerShell) or
remotely via RSAT/Server Manager. Smaller attack surface and resource
footprint than a full GUI install, which is why it's common for
single-purpose roles like file servers — but it means every local task
(renaming the computer, setting the IP, joining the domain) has to be
done without ever seeing a desktop.

**RSAT (Remote Server Administration Tools)** — a Windows *Feature*
(not a Role) that lets one machine manage roles and services running on
another, over the network. Microsoft's own guidance is to run RSAT from
a workstation or member server rather than the domain controller itself
— we installed it on AD02 only to avoid standing up a separate admin
machine for the lab.

**Share permissions vs. NTFS (local) permissions** — NTFS permissions
live on the filesystem itself and apply to both local and remote
(network) access; share permissions apply only over the network, on top
of NTFS. When both are set, the *most restrictive* combination wins —
so a user with Full Control at the share level can still be blocked
entirely if NTFS permissions deny them, and vice versa. This is a classic
source of "why can't this user access the folder" confusion in Windows
environments.

## Troubleshooting / Notes
- FS01 came up with a DHCP-assigned IP by default — servers generally
  need a static IP since clients, not servers, are what DHCP is meant
  for; this had to be corrected via `sconfig` before the domain join
  would be reliable.
- Logging into FS01 after the domain join required explicitly choosing
  "Other user" and entering the domain `-adm` account — the local admin
  account created during setup no longer appears as the default option.

## Reflection
Managing FS01 entirely without a GUI — from initial setup through domain
join — made clear how much of Windows Server administration in a real
environment happens remotely and at the command line rather than through
a desktop session on the box itself.