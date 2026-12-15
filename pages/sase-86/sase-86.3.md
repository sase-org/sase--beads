# Bead: sase-86.3 — Top-offender test optimizations

[Bead Pages](../README.md) / [sase-86](README.md) / sase-86.3

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-86.3` · **Size:** medium
**Created:** 2026-07-20 10:59:59 EDT
**Plan:** [202607/fast\_test\_suite.md](https://github.com/sase-org/sase--plans/blob/main/202607/fast_test_suite.md)

## Description

'Top-offender test optimizations' section: fix the slowest individual tests surfaced by the durations baseline - repo-scanning audit tests, zoom-panel and keymaps e2e files, and visual PNG snapshot hot spots - keeping every test and assertion intact.

## Notes

[2026-07-20T17:20:51Z · bryanbugyi34@gmail.com] COMMIT: 2e5b56260

[2026-07-30T22:11:26Z · bryanbugyi34@gmail.com] [2026-07-20T17:18:16Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented approved top-offender test optimizations.

Serial wall-time results:
- artifact audits: 55.90s -> 13.10s (-76.6%); 15 focused audit/regression tests passed
- zoom tests: 121.76s -> 54.86s (-55.0%)
- keymap E2E: 24.84s -> 22.16s (-10.8%)
- full visual suite: 557.21s -> 492.92s (-11.5%); all 282 exact PNG snapshots passed

Validation:
- original combined collection count preserved at 341
- repeated zoom/keymap process: 38 passed
- PNG diff/renderer/visual-idle support: 38 passed
- zero tracked PNG golden changes and zero visual failure artifacts
- git diff --check clean
- just check: all formatting/lint/mypy/symvision/toobig/SASE/plan checks passed; pytest had 19,822 passed, 7 skipped, and one unrelated existing failure in tests/test_plan_validate.py because this workspace is 17 commits behind origin/master while the linked core exposes new bead/parent schema fields. Upstream commit 87e7a3a38 already updates that assertion.

## Dependencies

- **Depends on:** [sase-86.2](sase-86.2.md) ✓ · ⧖ 2026-07-20
- **Blocks:** [sase-86.6](sase-86.6.md) ✓ · ⧖ 2026-07-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-86.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-86.3.md) | [sase-86.3](sase-86.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`a0a09b2`](https://github.com/sase-org/sase/commit/a0a09b22a176d4449acbead9b7b6051efc9c8f81) | perf(test): reduce top-offender suite runtime (sase-86.3) | [sase-86.3](sase-86.3.md) | 2026-07-20 13:20:55 EDT |
