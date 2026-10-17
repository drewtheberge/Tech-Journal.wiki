# Joining Linux (RHEL) to an Active Directory Domain
**Date:** 2026-10-17
**Course:** SYS-255-02

## Objective
Join web01 (a RHEL-based server) to the drew.local AD domain using
realmd, so domain accounts can log in alongside local Linux accounts.

## Configuration
- Installed realmd, samba, samba-common, oddjob, oddjob-mkhomedir, and
  sssd — the package set realmd depends on to actually talk to AD and
  provision home directories on login.
- Joined the domain with:
  sudo realm join --user=drew.theberge-adm@DREW.LOCAL DREW.LOCAL
- Confirmed with realm list that web01 is now joined and using sssd as
  its identity provider.
- Logged out and back in via SSH as the AD domain account
  (drew.theberge@drew.local) instead of a local user, and confirmed
  with id, whoami, and pwd — showed the domain user/group and an
  auto-created home directory.
- Verified on the domain controller side: web01 now appears as a
  computer object in Active Directory Users and Computers, next to the
  other domain-joined machines.

## Useful Tech Terms

**realmd** — a service that simplifies joining a Linux system to a
Kerberos domain (AD or an IdM/FreeIPA realm) without hand-editing
Kerberos and SSSD config files directly. It detects the domain type and
configures the underlying pieces (sssd, krb5) automatically.

**SSSD (System Security Services Daemon)** — the actual component that
caches and resolves domain identities on Linux after the join, similar
in role to Winbind on older setups. It's what lets id or whoami resolve
a domain user even if the domain controller is briefly unreachable,
since it caches recent lookups.

**oddjob-mkhomedir** — handles automatically creating a home directory
the first time a domain user logs into the Linux box, since AD accounts
don't come with a pre-existing /home entry the way local Linux accounts
do.

## Troubleshooting / Notes
- Time sync between Windows and Linux hosts matters a lot here —
  Kerberos (which AD auth relies on) rejects authentication if the
  clocks are too far apart, so this was worth double-checking before
  attempting the join.

## Reflection
This was a good look at how Linux and Windows environments are
increasingly expected to share one identity source rather than running
fully separate credential stores — the realm join effectively treats
AD as the single source of truth for both OS families.