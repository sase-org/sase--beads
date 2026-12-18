# Bead: sase-205.1 — Snapshot size guards, repository error scoping, and atomic deletions

[Bead Pages](../README.md) / [sase-205](README.md) / sase-205.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1o9](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1o9.md) · **Assignee:** `sase-205.1` · **Size:** medium
**Created:** 2026-12-18 08:55:41 EST · **Closed:** 2026-12-18 10:20:37 EST
**Plan:** [202612/fix\_research\_agent\_pages.md](https://github.com/sase-org/sase--plans/blob/main/202612/fix_research_agent_pages.md)

## Description

guards: add a 16 MiB legacy snapshot read cap, enforce a 4 MiB pre-write guard across snapshot writers, report shared validation failures without charging queued hoods, and support rollback-safe file deletions in atomic payload application.

## Notes

[2026-12-18T15:20:12Z · sase-205.1] PROPOSED FOLLOW-UP: Already tracked by sase-200 — during ToolRun 3df551025b7a87e3d144217d5ff40ee8 (test (scoped)), 18 unrelated bead/sdd/vcs rebase-continue tests failed under exported GIT_EDITOR=false; confirmed test_concurrent_independent_append_still_merges, test_three_clone_epic_launch_collision_chain (2 cases), test_create_commit_resolves_artifact_link_add_add_rebase_conflict, and test_generic_sdd_push_reconciles_same_stream_and_derived_files pass under env -u GIT_EDITOR.

[2026-12-18T15:20:19Z · sase-205.1] PROPOSED FOLLOW-UP: Already tracked by sase-1vw — during ToolRun 3df551025b7a87e3d144217d5ff40ee8 (test (scoped), load1 up to 77.89), tests/tool/test_admission_processes.py::test_limit_two_with_four_runs_never_overlaps_more_than_two timed out waiting for two holders; passed serially in 5.02s on the unchanged tree.

[2026-12-18T15:20:25Z · sase-205.1] PROPOSED FOLLOW-UP: Audit sase-codex-usage-* temp dir creation in managed tmp root — ToolRun 3df551025b7a87e3d144217d5ff40ee8 reported /var/tmp/sase-b8695f78/sase-codex-usage-wwec7jrk outside pytest tmp_path (src/sase/llm_provider/usage/codex_collector.py calls tempfile.TemporaryDirectory without dir=), unrelated to agents_sync.

[2026-12-18T15:20:37Z · sase-205.1] Completed Phase 1 (guards) of sase-205: bounded legacy snapshot reads at 16 MiB and pre-write snapshot checks at 4 MiB, scoped repository-level format errors without charging innocent hoods, and added rollback-safe atomic deletions to v2 payload apply. Verified post-fmt: 63/63 targeted tests across test_v2_io_apply.py, test_snapshot_size_guards.py, test_publication_repository_failures.py, test_publication_targeted.py, and test_publication_reconciliation.py passed (79.85s); toobig 1000 850 700 reported 0 warnings; sase tool run check (ToolRun 3df551025b7a87e3d144217d5ff40ee8) passed all 20 format/lint/validation stages and 67,247 tests (0 failures in tests/agents_sync/; all 19 unrelated test failures match pre-existing base-tree beads sase-200 and sase-1vw and are recorded in PROPOSED FOLLOW-UP notes above).

## Dependencies

- **Blocks:** [sase-205.2](sase-205.2.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-205.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-205.1/README.md) | [sase-205.1](sase-205.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`a3d2274`](https://github.com/sase-org/sase/commit/a3d227422b0d58e09d20f7398ceba7f1797f4593) | fix(agents\_sync): add snapshot size guards, repo error scoping, and atomic deletions | [sase-205.1](sase-205.1.md) | 2026-12-18 10:22:21 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-205.1][1] | Verify phase acceptance criteria and notes before closing | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-205.1/README.md

<!-- sase:referenced-by:end -->
