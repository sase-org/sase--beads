# Bead: sase-80.3 — Wedged lifecycle-lock recovery in axe healing

[Bead Pages](../README.md) / [sase-80](README.md) / sase-80.3

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-80.3`
**Created:** 2026-07-19 21:57:02 EDT
**Plan:** [202607/axe\_test\_isolation\_leak.md](https://github.com/sase-org/sase--plans/blob/main/202607/axe_test_isolation_leak.md)

## Description

'Wedged lifecycle-lock recovery in axe healing' section: detect a lifecycle-lock holder that never publishes an orchestrator PID, terminate it after a grace period, and surface ensure failures as notifications instead of silent no-ops.

## Notes

[2026-07-20T14:10:35Z · bryanbugyi34@gmail.com] COMMIT: 8cd2e5ce8

[2026-07-30T22:11:10Z · bryanbugyi34@gmail.com] [2026-07-20T14:09:17Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented persisted wedged-lock observation with a 90s default grace, safe PID re-probing, TERM-to-KILL recovery and one-shot restart; added recovery and rate-limited ensure-failure notifications. Verification: focused axe tests 45 passed; full suite 19711 passed, 7 skipped; formatting, ruff, mypy, symvision, size, and committed-plan validation passed. Full just check reaches unrelated pre-existing init-skills drift in external provider files.

## Dependencies

- **Depends on:** [sase-80.2](sase-80.2.md) ✓ · ⧖ 2026-07-19
- **Blocks:** [sase-80.5](sase-80.5.md) ✓ · ⧖ 2026-07-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-80.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-80.3/README.md) | [sase-80.3](sase-80.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`c58324d`](https://github.com/sase-org/sase/commit/c58324d551049351648e0cfe2ba83c26e0e9418a) | fix(axe): recover wedged lifecycle locks (sase-80.3) | [sase-80.3](sase-80.3.md) | 2026-07-20 10:10:38 EDT |
