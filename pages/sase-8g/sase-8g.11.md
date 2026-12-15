# Bead: sase-8g.11 — Keep tests out of production state

[Bead Pages](../README.md) / [sase-8g](README.md) / sase-8g.11

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-8g.11` · **Size:** medium
**Created:** 2026-07-20 16:31:46 EDT
**Plan:** [202607/audit\_24h\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202607/audit_24h_fixes.md)

## Description

'Keep tests out of production state' section: guard telemetry and notification writers against unisolated pytest runs so test fixtures stop polluting the real metrics DB and axe logs.

## Notes

[2026-07-20T21:41:10Z · bryanbugyi34@gmail.com] COMMIT: 231b77e

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-8g.11](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-8g.11.md) | [sase-8g.11](sase-8g.11.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@f659642`](https://github.com/sase-org/sase-core/commit/f6596424d68371a16fe9554e11547cbefce338f4) | feat(telemetry): add exact-label cleanup API (sase-8g.11) | [sase-8g.11](sase-8g.11.md) | 2026-07-20 17:41:14 EDT |
| sase | [`866aea6`](https://github.com/sase-org/sase/commit/866aea65a3fc91224db3382125e71fd3494bcd70) | feat(telemetry): isolate test state and add cleanup command (sase-8g.11) | [sase-8g.11](sase-8g.11.md) | 2026-07-20 17:41:49 EDT |
