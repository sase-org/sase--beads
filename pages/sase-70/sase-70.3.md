# Bead: sase-70.3 — Python stats facade work views and filters

[Bead Pages](../README.md) / [sase-70](README.md) / sase-70.3

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-70.3`
**Created:** 2026-07-18 22:19:36 EDT
**Plan:** [202607/statistics\_project\_changespec\_views.md](https://github.com/sase-org/sase--plans/blob/main/202607/statistics_project_changespec_views.md)

## Description

'Python stats facade work views and filters' section: extend src/sase/stats/ with the work-stats view models, project/changespec group-by literals, project-filter plumbing, Top Projects overview data, and the sase-core-rs dependency floor bump, with pytest coverage.

## Notes

[2026-07-19T03:08:36Z · bryanbugyi34@gmail.com] COMMIT: 275be5087

[2026-07-30T22:06:17Z · bryanbugyi34@gmail.com] [2026-07-19T03:06:52Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented the Python statistics facade for project and ChangeSpec work data: project/changespec runtime groups, project filters and work_top_n requests, immutable nested work view models, Overview top projects, schema-v2 binding smoke coverage, sase-core-rs 0.8.x floor, and a setup validation probe that rebuilds stale pre-schema-v2 extensions. Verification: 44 in-scope stats/core-validation tests pass; Ruff, mypy, formatting, Symvision, and all non-pytest just-check gates pass. Full just check reached 18,899 passing tests and fails only 8 pre-existing Chop result-file tests reproduced serially outside this bead.

## Dependencies

- **Depends on:** [sase-70.2](sase-70.2.md) ✓ · ⧖ 2026-07-18
- **Blocks:** [sase-70.4](sase-70.4.md) ✓ · ⧖ 2026-07-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-70.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-70.3/README.md) | [sase-70.3](sase-70.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`fcdf263`](https://github.com/sase-org/sase/commit/fcdf2638ed58420ce37d7ac2b1c4c9778050070f) | feat(stats): expose project and changespec work data (sase-70.3) | [sase-70.3](sase-70.3.md) | 2026-07-18 23:08:41 EDT |
