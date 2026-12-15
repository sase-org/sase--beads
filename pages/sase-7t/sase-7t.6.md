# Bead: sase-7t.6 — Chezmoi chop config repair

[Bead Pages](../README.md) / [sase-7t](README.md) / sase-7t.6

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-7t.6`
**Created:** 2026-07-19 19:47:14 EDT
**Plan:** [202607/chop\_lifecycle\_fixes\_v2.md](https://github.com/sase-org/sase--plans/blob/main/202607/chop_lifecycle_fixes_v2.md)

## Description

'Chezmoi chop config repair' section: remove the once_per key that permanently dead-locks fix_just and add agent-hood guards to the audit chops in the chezmoi axe config, verifying with doctor and dry runs.

## Notes

[2026-07-19T23:51:09Z · bryanbugyi34@gmail.com] COMMIT: 7c994c47

[2026-07-30T22:10:39Z · bryanbugyi34@gmail.com] [2026-07-19T23:50:04Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Updated chezmoi axe config: removed fix_just once_per dedupe; added audit_bugs and audit_improvements agent_hood guards; preserved toobig_split. Deployed only the scoped changes to the live config. Verification: sase axe chop doctor passed all checks; sase axe chop run fix_just -n -V returned one valid proposal with no dedupe key.
