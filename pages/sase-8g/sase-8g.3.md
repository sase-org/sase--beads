# Bead: sase-8g.3 — Fix runner-slot wait regressions

[Bead Pages](../README.md) / [sase-8g](README.md) / sase-8g.3

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-8g.3` · **Size:** medium
**Created:** 2026-07-20 16:31:22 EDT
**Plan:** [202607/audit\_24h\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202607/audit_24h_fixes.md)

## Description

'Fix runner-slot wait regressions' section: make Run Now actually release parked slot waiters, preserve wait priority across question-yield requeue, and stop the slot poll from clobbering foreign waiting-marker keys.

## Notes

[2026-07-20T21:01:19Z · bryanbugyi34@gmail.com] COMMIT: c67001657

[2026-07-30T22:12:24Z · bryanbugyi34@gmail.com] [2026-07-20T21:00:50Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: cc33040

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-8g.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-8g.3.md) | [sase-8g.3](sase-8g.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@cc33040`](https://github.com/sase-org/sase-core/commit/cc330400e956101fbe8703f0f56dcb69968e0093) | fix(agent-scan): retain runner wait priority (sase-8g.3) | [sase-8g.3](sase-8g.3.md) | 2026-07-20 17:00:50 EDT |
| sase | [`9aed7d7`](https://github.com/sase-org/sase/commit/9aed7d72366ab5bbf243320fb3c621be21d6eea3) | fix(runner-slots): preserve waiter state across admission (sase-8g.3) | [sase-8g.3](sase-8g.3.md) | 2026-07-20 17:01:23 EDT |
