# Linux Fundamentals Assignment
**Date:** 2026-09-14
**Course:** SYS-255-02

## Objective
Answer a set of applied questions covering Linux filesystem structure,
text editors, user account management, piping/searching, static IP
configuration, and session/user-info commands on dhcp01.

## Key Concepts Exercised
- **Filesystem hierarchy:** `/home` (user files), `/etc` (system-wide config),
  `/var` (files that change frequently, like logs), `/bin` (essential system
  binaries), `/root` (root's own home directory, separate from `/home`).
- **User account management:** `/etc/passwd` holds the full account list —
  every user, service account, and login shell on the system. Created a new
  account with `useradd`, then set its password separately with `passwd`
  (account creation and password-setting are two distinct steps in Linux,
  unlike some GUIs that combine them).
- **Piping and filtering:** `grep` searches text passed to it, commonly
  chained after `cat` with `|` to pull a single matching line out of a large
  file — e.g. isolating one user's entry in `/etc/passwd` instead of reading
  the whole thing.
- **Static IP configuration (nmtui):** interactive text UI for editing a
  connection's IPv4 settings (switch from Automatic to Manual, set IP/subnet,
  gateway, DNS, search domain), then set the hostname separately, and
  restart NetworkManager (or reboot) to apply.

## Useful Tech Terms

**Shell** — the command-line interpreter that takes what you type and
translates it into instructions the OS executes. Bash is the most common
default shell on Linux, but it's swappable (zsh, fish, etc.) — worth
remembering since scripts often assume a specific one via the `#!` shebang
line.

**su vs. sudo -i** — both give you a root shell, but `su` requires knowing
the *root account's own password*, while `sudo -i` uses the *calling user's*
password (provided they're in `wheel`/sudoers) and logs which user actually
elevated. `sudo -i` is generally preferred in modern practice since it keeps
an audit trail and doesn't require distributing the root password itself.

**man pages** — Linux's built-in documentation system (`man <command>`),
showing a command's syntax, flags, and behavior. The go-to first stop when
you know roughly what you want to do but not the exact options — e.g.
`man tree` to see tree's flags before using it.

## Reflection
This assignment was less about learning new commands and more about being
able to explain *why* Linux separates things the way it does — passwd vs.
useradd vs. passwd-the-command, su vs. sudo -i, and why `/etc` and `/var`
are split the way they are. Documenting it in prose (not just running the
commands) made the "why" stick better than the lab walkthroughs did.