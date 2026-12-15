# Bead: sase-86.6 — Verification under concurrent load

[Bead Pages](../README.md) / [sase-86](README.md) / sase-86.6

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-86.6` · **Size:** small
**Created:** 2026-07-20 11:00:07 EDT
**Plan:** [202607/fast\_test\_suite.md](https://github.com/sase-org/sase--plans/blob/main/202607/fast_test_suite.md)

## Description

'Verification under concurrent load' section: record final before/after solo timings, prove bounded-and-fair behavior with concurrent scaled suite runs against a tiny token pool, confirm the coverage gate is unchanged, and update the docs with real numbers.

## Notes

[2026-07-20T18:30:16Z · bryanbugyi34@gmail.com] COMMIT: 23ca6de2d

[2026-07-30T22:11:29Z · bryanbugyi34@gmail.com] [2026-07-20T18:28:36Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Completed concurrent-load verification. Added a real-process tiny-pool integration regression proving three 1-token grants fill a 3-token budget, a fourth suite blocks, SIGKILL cleanup releases capacity, the waiter starts, and aggregate grants remain bounded. Stabilized two load-exposed TUI timing races. Three solo samples with the full 29-token reservation used 25 workers and passed 19,915 tests / 7 skipped: pytest 90.71/90.84/89.63s, wall 93.14/93.08/92.05s (mean wall 92.76s, 2.63x faster than the 4:04 baseline). Coverage selected the same 19,921 items, passed 19,915 / skipped 7, reported 80.07%, and retained the 50% gate. Updated development/configuration docs with measured behavior and pool semantics. just check reached two unrelated repository-wide failures: stale sase-89 Symvision whitelist entries already removed by pending sase-89 commits, and an untouched 1,009-line tests/test_bead/test_cli_work_epic_launch.py; formatting, ruff, mypy, pyscripts, validation, committed-plan validation, full tests, and coverage passed.

## Dependencies

- **Depends on:** [sase-86.1](sase-86.1.md) ✓ · ⧖ 2026-07-20
- **Depends on:** [sase-86.2](sase-86.2.md) ✓ · ⧖ 2026-07-20
- **Depends on:** [sase-86.3](sase-86.3.md) ✓ · ⧖ 2026-07-20
- **Depends on:** [sase-86.4](sase-86.4.md) ✓ · ⧖ 2026-07-20
- **Depends on:** [sase-86.5](sase-86.5.md) ✓ · ⧖ 2026-07-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-86.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-86.6/README.md) | [sase-86.6](sase-86.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`9f4b529`](https://github.com/sase-org/sase/commit/9f4b529fbb9c2ea63d461c3823ceff9d1db16034) | fix: harden suite verification under load (sase-86.6) | [sase-86.6](sase-86.6.md) | 2026-07-20 14:30:19 EDT |
