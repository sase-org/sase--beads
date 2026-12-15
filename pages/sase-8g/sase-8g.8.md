# Bead: sase-8g.8 — Harden fork parent resolution

[Bead Pages](../README.md) / [sase-8g](README.md) / sase-8g.8

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-8g.8` · **Size:** medium
**Created:** 2026-07-20 16:31:36 EDT
**Plan:** [202607/audit\_24h\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202607/audit_24h_fixes.md)

## Description

'Harden fork parent resolution' section: accept fork parents that share one transcript, and turn incomplete-clan fork targets into a wait instead of a late workflow crash.

## Notes

[2026-07-20T21:12:32Z · bryanbugyi34@gmail.com] COMMIT: 0b9ef92f4

[2026-07-30T22:12:39Z · bryanbugyi34@gmail.com] [2026-07-20T21:10:36Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented launch-time #fork hardening: static analysis defers fork expansion while preserving other xprompt metadata; the runner expands fork only after dependency admission and before runner-slot/workspace admission; fork parent resolution rejects repeated textual arguments atomically and stably coalesces aliases/family/clan overlaps by canonical transcript. Added focused processor, runner-ordering, workflow, and parent-overlap regressions. Verification: focused suite 176 passed; just check passed.

[2026-07-30T22:12:42Z · bryanbugyi34@gmail.com] [2026-07-20T21:12:02Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: dcbd8ff08

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-8g.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-8g.8.md) | [sase-8g.8](sase-8g.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`0b9ef92`](https://github.com/sase-org/sase/commit/0b9ef92f46c33eb09c1e98fccdba1c4f78d204bf) | fix: harden fork parent resolution (sase-8g.8) | [sase-8g.8](sase-8g.8.md) | 2026-07-20 17:12:27 EDT |
