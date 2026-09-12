# Linux Configuration (RockyOS)
**Date:** 2026-09-08
**Course:** SYS-255-02

## Objective
Bring a RockyOS Linux VM (dhcp01) onto the LAN, create a properly-privileged
non-root user, connect via SSH, and get comfortable with basic Linux
navigation, permissions, and history/security concepts.

## Network / Server Configuration
- **dhcp01:** static IP 10.0.5.3/24, gateway 10.0.5.2, DNS 10.0.5.5 (ad01),
  search domain drew.local, hostname `dhcp01-drew`. Configured via `nmtui`
  rather than editing config files directly.
- Created a named non-root user and added them to the **wheel** group
  (Rocky/RHEL's equivalent of Windows' local Administrators group) instead
  of doing everyday work as root.
- Verified connectivity both inside (ad01, fw01) and outside (google.com)
  the LAN — confirms routing and DNS forwarding chain from Lab 02 is intact.
- Added A/PTR records for dhcp01 on ad01's DNS so wks01 can reach it by
  short hostname instead of IP or FQDN.
- Connected via SSH from wks01 using Windows' built-in OpenSSH client
  instead of a third-party tool like PuTTY.

## Tech Terms Worth Digging Into

**wheel group** — a special Unix/Linux group whose members are allowed to
use `sudo` to run commands as root. It's the rough equivalent of the
Windows Administrators group, but privilege escalation is per-command
(`sudo <cmd>`) rather than a permanent elevated session, unless you
explicitly start one with `sudo -i`.

**sudo vs. sudo -i** — `sudo <command>` elevates just for that one command
and drops back to normal privileges immediately after. `sudo -i` starts an
interactive root login shell that persists until you `exit` — useful for
doing a lot of privileged work at once, but easy to forget you're still
root in.

**man hier** — a manual page describing the purpose of each top-level Linux
directory (`/etc`, `/var`, `/bin`, etc.), effectively the "map" of the
filesystem hierarchy. Worth reading once early on since so much
documentation assumes you already know where things are supposed to live.

## Troubleshooting / Notes
- Installing a package (`tree`) as the named non-root user correctly failed
  with a permissions error — good confirmation that the account wasn't
  accidentally over-privileged before `sudo` was tested.
- `.bash_history` didn't show up until logging out and back in over SSH —
  history isn't written to disk until the shell session ends cleanly.

## Reflection (Security Question)
`.bash_history` is a double-edged file: as a **pro**, it's genuinely useful
for troubleshooting or auditing what a user actually did on a system. As a
**con**, it can leak sensitive information — passwords or tokens typed
directly on the command line, internal hostnames, or a record of
reconnaissance commands a compromised account ran, all sitting in plaintext
in the user's home directory. It can be cleared with `history -c` (clears
the in-memory history for the session) — deleting or truncating the
`.bash_history` file itself is a separate step and one worth being suspicious
of if seen on a system you're auditing, since attackers do this to cover
tracks.

## New Commands Explored
- `man hier` — read the description of the Linux filesystem hierarchy
- `groups` — lists the groups the current user belongs to
- `history` — shows previously run commands, `history | head -n 10` limits
  to the first 10