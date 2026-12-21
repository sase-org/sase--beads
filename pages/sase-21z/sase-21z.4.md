# Bead: sase-21z.4 — Make watcher death visible and the token probe see WAL commits

[Bead Pages](../README.md) / [sase-21z](README.md) / sase-21z.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7g.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7g.plan.md) · **Assignee:** `sase-21z.4` · **Size:** medium
**Created:** 2026-12-21 08:52:08 EST · **Closed:** 2026-12-21 12:10:08 EST
**Plan:** [202612/agents\_tab\_auto\_refresh.md](https://github.com/sase-org/sase--plans/blob/main/202612/agents_tab_auto_refresh.md)

## Description

watcher-integrity: base _watcher_active() on thread liveness, keep callback errors from killing the watcher silently, add IN_CLOEXEC, stat the index -wal file, stop poisoning deltas on day-shard creation, and add marker allowlist parity.

## Notes

[2026-12-21T17:09:47Z · sase-21z.4] PROPOSED FOLLOW-UP: Export Rust MARKER_FILES through sase_core_rs — Python `_AGENTS_RELEVANT_ARTIFACT_MARKERS` and the watcher-integrity pin still duplicate crates/sase_core/src/agent_scan/index/record_summary.rs plus host_completion.rs; getattr(sase_core_rs, "agent_scan_marker_files") is absent so this phase pins the set in tests.

[2026-12-21T17:09:54Z · sase-21z.4] PROPOSED FOLLOW-UP: just check lint (symvision) unused-public leftovers projected_detail_row_version and provider_badge_markup — already tracked by sase-21y. ToolRun 1cc3694eeb9b608277525218b767ea70 triaged both KNOWN (witness 249ce39ef6a134ae181c9624a105f84f), verdict no_new_failures. After sase repo open sase-bob, sase-20b URI pragmas did not fire.

[2026-12-21T17:10:01Z · sase-21z.4] PROPOSED FOLLOW-UP: Clean-tree pytest after sase-21s.4 mirror cache: test_every_literal_managed_tmpdir_bucket_has_a_horizon extra bucket git-mirror-fetch-pool; test_artifact_directory_operation_sites_are_reviewed extra sites create_bare_mirror and serve_clone in workspace_provider/_git_mirror_git.py. Reproduced identically with this phase stashed at 0a1e0236c3. No open task bead found.

[2026-12-21T17:10:08Z · sase-21z.4] Watcher-integrity landed: _watcher_active() uses ArtifactWatcher.is_alive(); callback exceptions no longer kill the thread; inotify_init1 uses O_NONBLOCK|O_CLOEXEC; agents token probe stats index-wal; month/day shard containers no longer poison exact deltas; marker allowlist matches Rust scanner+finalizer files via legacy filename constants. Verified: focused watcher/paths/tokens/dirty-flag/terminology tests 125 passed; sase tool run check 1cc3694eeb9b608277525218b767ea70 test (scoped) green; lint (symvision) only sase-21y KNOWN leftovers, verdict no_new_failures. No --epic-symbol leftovers. Parent sase-21z left open.

## Dependencies

- **Depends on:** [sase-21z.1](sase-21z.1.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [sase-21z.9](sase-21z.9.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21z.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.4/README.md) | [sase-21z.4](sase-21z.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`8c849f8`](https://github.com/sase-org/sase/commit/8c849f8f5d5f24a2861b64558e96bc263a67744c) | fix(ace): keep the Agents watcher alive and WAL-aware | [sase-21z.4](sase-21z.4.md) | 2026-12-21 12:11:56 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-21z.4][1] | Need the phase scope and design file | 4 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.4/README.md

<!-- sase:referenced-by:end -->
