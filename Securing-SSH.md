# Securing SSH (Disabling Root Login)
**Date:** 2026-09-18
**Course:** SYS-255-02

## Objective
Disable remote root SSH login on dhcp01 and confirm the change is enforced
and properly logged.

## Configuration
- Set `PermitRootLogin no` in `/etc/ssh/sshd_config` on dhcp01, then
  restarted sshd for the change to take effect.
- Verified from ad01: attempting `ssh root@dhcp01` was refused on every
  password attempt, ending in "Permission denied" — remote root login is
  blocked regardless of password correctness.
- Confirmed the attempts were logged in two places: `last -f /var/log/btmp`
  (failed login records) and `journalctl -u sshd | grep -i "failed"` —
  both showed matching timestamps and source IP for the three failed
  attempts.

## Useful Tech Terms

**UID 0** — root's user ID is always 0, regardless of hostname or
distribution. `PermitRootLogin no` doesn't check the *username* "root" so
much as refuse SSH auth for the UID 0 account specifically — worth knowing
since renaming the root account (if that were even done) wouldn't bypass
this protection.

**btmp vs. sshd journal logs** — `/var/log/btmp` is a binary log of failed
login attempts system-wide, read with `last -f`; `journalctl -u sshd` pulls
logs specific to the SSH daemon service. Having both matched up (same
timestamp, same source IP) was useful confirmation that the failure was
consistently recorded rather than a fluke in one logging path.

**Why disable root SSH at all** — root is a known, universal username on
every Linux system, which makes it the single most-targeted account for
brute-force SSH attacks. Disabling root login forces an attacker to guess
*both* a valid username and its password instead of just a password against
a known account — and forces legitimate admins to log in as a named user
and `sudo` up, which also gives an audit trail of who actually did what.

## Reflection
This was a small config change with a disproportionately large security
payoff — one line in `sshd_config` eliminates an entire class of brute-force
attempts, and the logs made it easy to prove the setting was actually
working rather than just trusting the config file.