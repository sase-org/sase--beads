# Bead: sase-21s.3 — Free-space floor and safe reuse in SASE

[Bead Pages](../README.md) / [sase-21s](README.md) / sase-21s.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7e.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7e.plan.md) · **Assignee:** `sase-21s.3` · **Size:** medium
**Created:** 2026-12-20 16:16:49 EST · **Closed:** 2026-12-20 18:29:44 EST
**Plan:** [202612/git\_mirror\_cache.md](https://github.com/sase-org/sase--plans/blob/main/202612/git_mirror_cache.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-21w][1] | Live instance: notes #9 and #11 document the stuck session |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-21w/README.md

<!-- sase:links:end -->

## Description

floor: land the floor config, statvfs preflight, refusal contract, bounded reuse checks and on-demand clone auto-GC fix, adapting anything tailnet-3a.5.2 landed.

## Notes

[2026-12-20T21:25:59Z · sase-21s.3] Prerequisite per section 3 of the design: wait for the active tailnet-3a.5.2 worker to settle before touching the same code. Cross-project dep add was rejected because the two IDs resolve to different stores. No implementation attempt yet. The base 76a9dce932 lacks the floor, and the opened core verifies 50ef7144 → 8263c2a2 → de84c0a6 ancestry.

[2026-12-20T22:36:54Z · sase-21s.3--1] Apollo rollout evidence for sase-21s.7: SASE master 196c672fa2 already pins de84c0a697e7e809b4252fab6e835574179dc1b4. Verified 8263c2a2 ancestry and green exact-SHA sase-core CI 50672541058. The development wheel from b002857b has identical admission.rs and passed the binding smoke test. The advisory core-floor probe in aa57f83cf9fba28c61cb431852dc5923 reports that the published sase-core-rs==0.44.2 lacks decide_clone_admission, and git tag --contains 8263c2a2 is empty. Verify the actual install channel has the binding before enabling the machine floor as planned.

[2026-12-20T22:48:19Z · tailnet-3a.5.3--1] Admission verification from tailnet-3a.5.3 for the floor and Apollo owners. Master Gate 50686573317 failed on 196c672fa2. No admission tests failed. Direct parent run 50686151231 was already red for toobig, macro literals, pending-gate I/O and TUI budget, but admission added 7,329 normalized first-paint bytes (11,907,472 → 11,914,801, cap 11,896,376). Measured +2918 core.clone_admission, +1550 _linked_repo_workspaces, +1300 _utils_checkout_clone, +1173 across four sdd modules and +388 workspace_provider.store. Recheck on amended SHA before rollout. Links panel stale query also reproduced in earlier run 50649319462. Details in tailnet-3a.5.3 notes 3–4.

[2026-12-20T22:49:37Z · sase-21s.3--1] PROPOSED FOLLOW-UP: Fix the pre-existing macro-terminology failure on master — exact-base Master Gate 50686573317 (196c672fa2, shard 1) and a clean detached worktree at that SHA both fail test_macro_string_literals_avoid_xprompt_terms on the %xprompts_enabled:false fixture with summary=[[off]] in tests/test_directive_edit.py. No matching active task found.

[2026-12-20T22:49:44Z · sase-21s.3--1] PROPOSED FOLLOW-UP: Base Master Gate 50686573317 (196c672fa2) also failed toobig on tests/test_bead/test_work_sase_block.py at 1016 lines and two intermittent TUI tests. test_matrix_closed_epic_via_links_panel is tracked by sase-1zf. That test and test_pending_gate_callout_renders_ahead_of_sase_context_without_io both passed in an isolated clean-base run. No new task filed by this phase.

[2026-12-20T22:59:05Z · sase-21s.3--1] Update on base CI follow-ups: sase-21t.1 landed ad4fc94acb while local verification ran. It repairs the macro fixture, pending-gate test and toobig violation from 196c672fa2. Fast-forwarded without overlap. This phase separately deferred the SDD clone import, reducing the measured TUI startup footprint by 37,517 bytes on 196c672fa2. The links-panel flake remains tracked by sase-1zf.

[2026-12-20T23:29:26Z · sase-21s.3--1] PROPOSED FOLLOW-UP: Existing flake sase-1ry recurred in final check 486be228a38e05960ae5e1ead398716e (68,411 passed, 21 skipped, only failure). test_files_dispatch_skips_active_and_workspace_fallback at tests/ace/tui/test_agent_archive_reader.py:201 returned DeckAvailability(has_content=True, count=2), exactly the existing report. The unchanged edited tree passed the isolated test and all 12 module tests. The identical reruns on clean detached ad4fc94acb also passed 1/1 and 12/12. No TUI files changed. Master Gate for ad4fc94acb is green.

[2026-12-20T23:29:44Z · sase-21s.3--1] Amended 196c672fa2 on updated master ad4fc94acb. Removed host-wide locking, kept host-only floor and retry probes, covered configured and legacy ensure, checked contained worktree roots and expected origins through staging and concurrent publication, and disabled auto-GC before fetch only for new on-demand local clones. Verified existing de84c0a6 pin and green CI 50672541058. Updated both config references. A temporary local bare-remote fixture passed git fsck --full, blob reads and pack inode sharing. 372 targeted passes and 44 post-fast-forward passes. Guarded check 486be228a38e05960ae5e1ead398716e passed lint, validation, docs and 68,411 tests, with 21 skipped and only the known sase-1ry flake (passed isolated and complete module on edited and clean trees, see follow-up). git diff --check clean and no epic symbols. Host publication and per-SHA Master Gate watcher follow.

[2026-12-21T00:00:31Z · tailnet-3a.5.3--2] Handoff blocker found by tailnet-3a.5.3. The amendment published successfully. All 24 paths and content hashes in check 486be228a38e05960ae5e1ead398716e match 5f802599ca30496b20628dd9b22aada0cab572d5 and all 11 jobs passed in https://github.com/sase-org/sase/actions/runs/50695300993. At 23:33:52 UTC on Dec 20 the host recorded handoff_not_adopted for sase-21s.3--1. Monitor adoption could not import discard_staged_handoff_locked from sase.agent.staged_handoff. CI monitor qvdaxehx0rj2 remains staged without a PID. The closed bead is done but sase agent wait reports the session FAILED. Both .4 and .7 still wait on that session. Automatic reconciliation leaves held handoffs alone. The owner can review explicit re-adoption of this saved monitor with sase agent readopt sase-21s.3--1 -j and then check waiters. Re-adoption can transfer a pinned claim and was not attempted.

[2026-12-21T01:23:05Z · bryanbugyi34@gmail.com] Master Gate 50695300993 for SASE 5f802599ca30496b20628dd9b22aada0cab572d5 finished with success. https://github.com/sase-org/sase/actions/runs/50695300993

[2026-12-21T01:31:50Z · tailnet-3a.5.3--1] Owner evidence from tailnet-3a.5.3 (2026-12-21 01:30 UTC): the user-approved `sase agent readopt sase-21s.3--1 -j` adopted held monitor qvdaxehx0rj2 into sase-21s.3--mon-0 (repair_action=null), and that watcher recorded Master Gate 50695300993 success for 5f802599ca30496b20628dd9b22aada0cab572d5. The session still settles FAILED in `sase agent wait sase-21s.3 -j` (exit 1) because member sase-21s.3--1 keeps outcome=failed. Dependents sase-21s.4 and sase-21s.7, whose prompts carry `%w(sase-21s.3, for_epic=false)` session waits, therefore remain WAITING although this bead is closed done; sase-21s.5/.6/.8/.land stay queued behind them. Releasing them needs a SASE-side repair of the origin outcome or an operator decision; no claims were changed and nothing was relaunched.

## Dependencies

- **Depends on:** [sase-21s.1](sase-21s.1.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [sase-21s.4](sase-21s.4.md) ◐ · ⧖ 2026-12-20
- **Blocks:** [sase-21s.7](sase-21s.7.md) ◐ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21s.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21s.3.md) | [sase-21s.3](sase-21s.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`5f80259`](https://github.com/sase-org/sase/commit/5f802599ca30496b20628dd9b22aada0cab572d5) | fix(repo): preflight on-demand clones without a host lock | [sase-21s.3](sase-21s.3.md) | 2026-12-20 18:32:59 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1pg][1] | Find close notes of dependency for stalled sase-21s swarm | 3 |
| read-by | [agent:sase-21s.3--1][2] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1pg/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21s.3.md

<!-- sase:referenced-by:end -->
