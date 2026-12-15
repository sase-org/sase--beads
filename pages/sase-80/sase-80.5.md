# Bead: sase-80.5 — Cross-layer regression exercises

[Bead Pages](../README.md) / [sase-80](README.md) / sase-80.5

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-80.5`
**Created:** 2026-07-19 21:57:10 EDT
**Plan:** [202607/axe\_test\_isolation\_leak.md](https://github.com/sase-org/sase--plans/blob/main/202607/axe_test_isolation_leak.md)

## Description

'Cross-layer regression exercises' section: end-to-end tests that simulate the leaked-orchestrator incident and prove isolation, guard, recovery, and fallback resolution each hold.

## Notes

[2026-07-20T14:25:09Z · bryanbugyi34@gmail.com] COMMIT: c5c1f948a

[2026-07-30T22:11:16Z · bryanbugyi34@gmail.com] [2026-07-20T14:24:01Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Added cross-layer leaked-orchestrator regressions covering live post-import test-home isolation, pytest lifecycle guards with zero process spawn, waits-chop outage fallback resolution, and ensure-driven wedged-lock recovery/restart. Verification: focused smoke module 19 passed; full just test 19,719 passed, 7 skipped (includes PNG visual snapshots); formatting, ruff, mypy, symvision, toobig, keep-sorted, pyscripts, and committed-plan validation passed. just check was invoked but its SASE validation stage was blocked by five pre-existing stale generated sase_plan skill files in the external chezmoi-managed home.

## Dependencies

- **Depends on:** [sase-80.3](sase-80.3.md) ✓ · ⧖ 2026-07-19
- **Depends on:** [sase-80.4](sase-80.4.md) ✓ · ⧖ 2026-07-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-80.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-80.5/README.md) | [sase-80.5](sase-80.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`dae1b3e`](https://github.com/sase-org/sase/commit/dae1b3ebe6e427684b416bf10a99fc8deb3df2e0) | test: cover axe outage recovery across layers (sase-80.5) | [sase-80.5](sase-80.5.md) | 2026-07-20 10:25:14 EDT |
