# Bead: sase-26s.1.5 — Start the cleanup job only when a process has died

[Bead Pages](../README.md) / [sase-26s.1](sase-26s.1.md) / sase-26s.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26s.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26s.plan.md) · **Assignee:** `sase-26s.1.5` · **Size:** medium
**Created:** 2026-12-28 15:53:19 EST · **Closed:** 2026-12-28 22:48:01 EST
**Plan:** [202612/mac\_cpu\_diet.md](https://github.com/sase-org/sase--plans/blob/main/202612/mac_cpu_diet.md)

## Description

cleanup-trigger: add a process_exit job trigger so stale_running_cleanup stops starting every five seconds for nothing.

## Notes

[2026-12-29T03:44:33Z · sase-26s.1.5] PROPOSED FOLLOW-UP: two known flakes hit the full scoped lane again (ToolRun 003a9c2a0d85f14d7742829259ad1116) — test_timeout_kills_term_ignoring_descendant_after_leader_exits (int of an empty string, tracked by sase-25v) and test_files_dispatch_skips_active_and_workspace_fallback (DeckAvailability leak, tracked by sase-1ry). Both pass when rerun alone; neither touches this phase.

[2026-12-29T03:44:40Z · sase-26s.1.5] For mac-rollout: the default config now needs a sase_core_rs with the process_exit trigger, so update both repos together; an older core rejects the config with a rebuild hint. On the first start after the update, owners that are already dead count as newly dead, so the hooks copy of stale_running_cleanup runs on every tick for two minutes and then settles at one start a minute. Measure after that.

[2026-12-29T03:45:02Z · sase-26s.1.5] Verified: sase-core check passed (ToolRun c3d26c7b8cbd95ee810bde976e847d23). sase check passed every lint, docs and validation stage and 72,997 tests; its only 2 failures are the known flakes sase-25v and sase-1ry, both green alone. A real hooks routine in a scratch SASE_HOME started no job on an idle tick and released the claim of a silently killed process on the next tick. One check takes 3.4 ms at the median on athena (12 dead owners), under the 5 ms target.

[2026-12-29T03:48:01Z · sase-26s.1.5] Closed by explicit `sase stitch create -B close` after create_commit landed 721310ed64 ("perf(axe): start stale_running_cleanup only when a process has died"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-26s.1.5` if more work remains.

## Dependencies

- **Depends on:** [sase-26s.1.1](sase-26s.1.1.md) ✓ · ⧖ 2026-12-28
- **Depends on:** [sase-26s.1.2](sase-26s.1.2.md) ✓ · ⧖ 2026-12-28
- **Blocks:** [sase-26s.1.7](sase-26s.1.7.md) ◐ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-26s.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.5/README.md) | [sase-26s.1.5](sase-26s.1.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@5fecd13`](https://github.com/sase-org/sase-core/commit/5fecd1333b5a8ff35641c3f57bbef2e31292d911) | feat(axe-chop): add a process\_exit job trigger | [sase-26s.1.5](sase-26s.1.5.md) | 2026-12-28 22:45:59 EST |
| sase | [`721310e`](https://github.com/sase-org/sase/commit/721310ed64c6c21b773fd73217f0bd68c0e89606) | perf(axe): start stale\_running\_cleanup only when a process has died | [sase-26s.1.5](sase-26s.1.5.md) | 2026-12-28 22:47:15 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-26s.1.5][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.5/README.md

<!-- sase:referenced-by:end -->
