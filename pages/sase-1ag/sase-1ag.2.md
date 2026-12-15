# Bead: sase-1ag.2 — Adopt the core fix in the prompt widget

[Bead Pages](../README.md) / [sase-1ag](README.md) / sase-1ag.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.1w` · **Assignee:** `sase-1ag.2` · **Size:** small
**Created:** 2026-09-26 07:27:41 EDT · **Closed:** 2026-09-26 09:22:42 EDT
**Plan:** [202609/restore\_project\_completion\_placement.md](https://github.com/sase-org/sase--plans/blob/main/202609/restore_project_completion_placement.md)

## Description

sase: ratchet the committed core revision and verify prompt-widget acceptance and Python parity.

## Notes

[2026-09-26T13:21:59Z · sase-1ag.2--1] PROPOSED FOLLOW-UP: just check lint-symvision fails on stale --epic-symbol entries for closed sase-19x.4 plus unnecessary sase-19f entries in Justfile; Justfile untouched by this phase

[2026-09-26T13:22:17Z · sase-1ag.2--1] PROPOSED FOLLOW-UP: just check test-scoped shows axe lumberjack config failures (e.g. empty_data unknown_layer_kind) reproducing identically on clean base tree plus full-suite-only flakes in agent_terminate/panel_shell/launch_context_bar; unrelated to project-tag phase

[2026-09-26T13:22:42Z · sase-1ag.2--1] Phase sase complete: ratcheted sase-core-revision.txt to 24e8f58, adopted target-position accept in prompt widget docs/tests; focused suites pass (102 tests in test_project_tags + vcs_project_completion widget); full just check failures triaged as pre-existing on base tree with follow-up notes

## Dependencies

- **Depends on:** [sase-1ag.1](sase-1ag.1.md) ✓ · ⧖ 2026-09-26

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`e565105`](https://github.com/sase-org/sase/commit/e565105721bd0c7bc45701f94acb5dae8475dd67) | fix: Adopt the core fix in the prompt widget (sase-1ag.2) | [sase-1ag.2](sase-1ag.2.md) | 2026-09-26 09:36:40 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ag.land][1] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ag.land/README.md

<!-- sase:referenced-by:end -->
