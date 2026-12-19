# Bead: sase-203.5 — Integrate Usage into Admin Center StatisticsPane, visual snapshots, and docs

[Bead Pages](../README.md) / [sase-203](README.md) / sase-203.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.76.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.76.plan.md) · **Assignee:** `sase-203.5` · **Size:** medium
**Created:** 2026-12-18 08:42:25 EST · **Closed:** 2026-12-19 04:56:07 EST
**Plan:** [202612/usage\_stats\_view.md](https://github.com/sase-org/sase--plans/blob/main/202612/usage_stats_view.md)

## Description

tui-statistics-usage-and-docs: Append usage as the 10th view in STATISTICS_VIEW_SPECS (keeping digit shortcuts strictly 1-9), wire StatisticsPane painting, Project not-applied styling, in-memory j/k/g/Enter/Backspace/click/resize interactions, and StatisticsHelpModal Usage help; update 9-view tests and Statistics PNG goldens plus new Usage visual snapshots; update reference docs; and run just fix and sase tool run check.

## Notes

[2026-12-19T09:55:59Z · sase-203.5] PROPOSED FOLLOW-UP: Rebase --continue fails under exported GIT_EDITOR=false (already tracked by sase-200) — during sase tool run check (806e304e0e2d628d785dda33583c7ccf) at HEAD f772da448e, all 18 failures in test (scoped) (67738 passed, 18 failed, 17 skipped) were the known git rebase --continue editor 'false' failures in tests/test_bead/, tests/sdd_store/, tests/test_vcs_provider_commit_first_rebase.py, and tests/test_rebase_gate_publication.py; rerunning those 18 tests with env -u GIT_EDITOR passed 18/18 in 24.59s.

[2026-12-19T09:56:07Z · sase-203.5] Completed tui-statistics-usage-and-docs: registered Usage as 10th Statistics view (glyph=▣, digits kept 1-9), wired StatisticsPane Usage integration + width-settled resize repaint + StatisticsHelpModal Usage help, updated docs and tests, regenerated/verified PNG goldens locally and with TZ=UTC (35 passed, unchanged=35, unstable_count=0). Verified just fix (exit 0), tests/stats (259 passed), tests/ace/tui/test_statistics_usage.py (4 passed), sase tool run check (806e304e0e2d628d785dda33583c7ccf: all fmt/lint/mypy/symvision/docs/validation stages passed; test scoped had 67738 passed, 17 skipped, 18 GIT_EDITOR=false failures tracked by sase-200 verified 18/18 passing under env -u GIT_EDITOR), and no remaining epic-symbols.

## Dependencies

- **Depends on:** [sase-203.4](sase-203.4.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-203.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-203.5/README.md) | [sase-203.5](sase-203.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`ecc5a0d`](https://github.com/sase-org/sase/commit/ecc5a0d152efc3dbe7e34bd63e8f8fbe0b35263a) | feat(stats,tui): add Usage Statistics view, visual snapshots, and docs | [sase-203.5](sase-203.5.md) | 2026-12-19 04:57:52 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-203.5][1] | Verify exact phase scope and notes before close note | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-203.5/README.md

<!-- sase:referenced-by:end -->
