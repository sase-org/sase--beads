# Bead: sase-70.4 — Projects view in the Statistics tab

[Bead Pages](../README.md) / [sase-70](README.md) / sase-70.4

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-70.4`
**Created:** 2026-07-18 22:19:39 EDT
**Plan:** [202607/statistics\_project\_changespec\_views.md](https://github.com/sase-org/sase--plans/blob/main/202607/statistics_project_changespec_views.md)

## Description

'Projects view in the Statistics tab' section: add the Projects sub-view with three g-cycled grouping strategies, project color chips and ChangeSpec status glyphs, the Top Projects overview table, runtime group-by extension, the p project-filter key, keymap config, styles, behavior tests, and PNG visual snapshots.

## Notes

[2026-07-19T03:52:45Z · bryanbugyi34@gmail.com] COMMIT: 543145640

[2026-07-30T22:06:20Z · bryanbugyi34@gmail.com] [2026-07-19T03:49:34Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented the Statistics Projects view with By Project, By ChangeSpec, and project-to-ChangeSpec drill-down groupings; deterministic project chips and shared ChangeSpec status glyphs; Top Projects overview; project/ChangeSpec runtime groups; global project filter with stale-result protection and unscoped-table labels; scoped keymap/schema updates; behavior coverage; and six verified PNG Statistics goldens (two new Projects views plus four updated views). Verification: focused Statistics/keymap/schema/ChangeSpec tests 204 passed; real stats binding tests 11 passed; Statistics visual suite 6 passed with exact PNG equality; formatting, Ruff, mypy, Symvision, size, and SASE validation passed. Full parallel suite reached 18,909 passed / 7 skipped; its eight deterministic unrelated failures are the pre-existing chop result-file incompatibility from the required but unpublished sase-core-rs 0.8 binding (origin/master is still version 0.7), and one Statistics soak contention failure passed in isolation.

## Dependencies

- **Depends on:** [sase-70.3](sase-70.3.md) ✓ · ⧖ 2026-07-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-70.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-70.4/README.md) | [sase-70.4](sase-70.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`74b3fc7`](https://github.com/sase-org/sase/commit/74b3fc7328c25ade56ce503fb5a0c1c36b7a38ab) | feat(stats): add project and ChangeSpec views (sase-70.4) | [sase-70.4](sase-70.4.md) | 2026-07-18 23:52:55 EDT |
