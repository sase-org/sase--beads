# Bead: sase-80.4 — Waiting-runner fallback dependency resolution

[Bead Pages](../README.md) / [sase-80](README.md) / sase-80.4

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-80.4`
**Created:** 2026-07-19 21:57:06 EDT
**Plan:** [202607/axe\_test\_isolation\_leak.md](https://github.com/sase-org/sase--plans/blob/main/202607/axe_test_isolation_leak.md)

## Description

'Waiting-runner fallback dependency resolution' section: make blocked agent runners periodically re-resolve their wait dependencies directly so completed dependencies unblock agents even when the wait_checks chop is not running.

## Notes

[2026-07-20T12:06:40Z · bryanbugyi34@gmail.com] COMMIT: b465c55f3

[2026-07-30T22:11:13Z · bryanbugyi34@gmail.com] [2026-07-20T12:04:59Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented a 60-second waiting-runner fallback that re-reads waiting.json and reuses shared dependency resolution, including wait_for_artifacts, resolved_deps memoization, self-artifact exclusion, time floors, cleanup, and diagnostic output. Added focused fallback regression coverage. Verification: wait suites 20 passed; lint/type/static gates passed; committed-plan validation passed; full suite 19645 passed with one unrelated transient Config Center PNG mismatch that passed on isolated rerun. just check remains blocked only by pre-existing user-level generated skill shims reported by sase validate.

## Dependencies

- **Blocks:** [sase-80.5](sase-80.5.md) ✓ · ⧖ 2026-07-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-80.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-80.4/README.md) | [sase-80.4](sase-80.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`70ed5fa`](https://github.com/sase-org/sase/commit/70ed5fa962ea3e3e69f94adeecbc643e8bd2098c) | fix(axe): re-resolve stranded wait dependencies (sase-80.4) | [sase-80.4](sase-80.4.md) | 2026-07-20 08:06:44 EDT |
