# Bead: sase-72.2 — Correct filtered plan and question counters

[Bead Pages](../README.md) / [sase-72](README.md) / sase-72.2

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-72.2`
**Created:** 2026-07-19 00:08:23 EDT
**Plan:** [202607/finish\_statistics\_project\_changespec\_epic.md](https://github.com/sase-org/sase--plans/blob/main/202607/finish_statistics_project_changespec_epic.md)

## Description

'Correct filtered plan and question counters' section: separate project-filtered run counters from intentionally global document aggregates in the Statistics presentation layer.

## Notes

[2026-07-19T04:24:37Z · bryanbugyi34@gmail.com] COMMIT: d89944a42

[2026-07-30T22:06:24Z · bryanbugyi34@gmail.com] [2026-07-19T04:22:45Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented the filtered-counter presentation contract: Plans proposed/approved/rejected/pending and Question sessions/asking agents now come from the project-filtered run payload; document-only plan tiers/phases and question counts/session sizes remain activity-backed and receive precise '(all projects)' labels only when filtered. Added distinct all-project/filtered builder and pane tests and preserved existing worker/query behavior. Validation: focused statistics/view suite 21 passed; full just check passed formatting, Ruff, MyPy, Symvision, SASE validation, and all relevant/visual tests, with only the eight pre-existing unrelated chop failures documented in the epic (18,933 passed, 7 skipped).

## Dependencies

- **Blocks:** [sase-72.3](sase-72.3.md) ✓ · ⧖ 2026-07-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-72.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-72.2/README.md) | [sase-72.2](sase-72.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`81dcef9`](https://github.com/sase-org/sase/commit/81dcef937c8481425d7ba119d56831a1a31aeb15) | fix(stats): scope plan and question counters by project (sase-72.2) | [sase-72.2](sase-72.2.md) | 2026-07-19 00:24:49 EDT |
