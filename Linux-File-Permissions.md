# Linux File Permissions
**Date:** 2026-09-18
**Course:** SYS-255-02

## Objective
Secure two directories (/marketing and /management) on dhcp01 using Linux
users, groups, and rwx permissions, then verify access rules are correctly
enforced for both allowed and denied cases.

## Configuration

**Users and groups created:**
- Groups: `marketing`, `management`
- Bob and Charlie → `marketing`; Alice → `management`

**Directories and files:**
- `/marketing/newproducts.txt` — owned by Bob, group `marketing`, permissions
  `rw-r-----` (owner read/write, group read-only, no access for others).
- `/management/bobreview.txt` — owned by Alice, group `management`, same
  `rw-r-----` pattern.

**Commands used to set this up:**
- `groupadd` to create the groups
- `usermod -aG <group> <user>` to add users to groups
- `chown <user>:<group> <file>` to set ownership and group
- `chmod 640 <file>` to set rw-r----- (owner rw, group r, others none)

## Rules Verified

| Rule | Allowed case | Denied case |
|---|---|---|
| 1. Only marketing can view newproducts.txt | Charlie (marketing) reads it ✓ | Alice (management) denied ✓ |
| 2. Bob and Charlie can read; only Bob can write | Bob appends a line ✓ | Charlie's append denied ✓ |
| 3. Only Alice can modify bobreview.txt; only management can read | Alice appends a line ✓ | Bob's read denied ✓ |

Each denial confirmed the permission bits were doing exactly what they were
set to do — not just "access denied" generically, but denied for the
specific reason (wrong group, or right group but read-only).

## Useful Tech Terms

**rwx permission triad** — every file/directory has three permission sets:
owner, group, others — each with read (r), write (w), execute (x). Reading
`rw-r-----` left to right: owner gets read+write, group gets read-only,
others get nothing. On a directory, execute means "can enter/traverse it,"
not "can run it."

**chmod numeric mode** — permissions can be set as a 3-digit octal number
(e.g. `640`) instead of symbolic letters, where each digit sums r=4, w=2,
x=1 for owner/group/other respectively. `640` = owner rw (6), group r (4),
other none (0) — faster to type once the math clicks.

**Primary vs. supplementary groups** — every user has one primary group
(usually one matching their username) but can belong to additional
supplementary groups via `usermod -aG`. File group-ownership checks against
any group a user belongs to, not just their primary one — which is why
adding Bob and Charlie to `marketing` was enough to grant them group-level
access without changing their primary group.

## Troubleshooting / Notes
- It's easy to set permissions that deny everyone and mistake that for
  "working correctly" since a Permission