# Bead: sase-20d.6 — End-to-end and safety verification suite for sase bob claim

[Bead Pages](../README.md) / [sase-20d](README.md) / sase-20d.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9p.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.9p.plan.md) · **Assignee:** `sase-20d.6` · **Size:** medium
**Created:** 2026-12-18 13:51:17 EST · **Closed:** 2026-12-19 14:12:12 EST
**Plan:** [202612/bob\_task\_bead\_claim.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_task_bead_claim.md)

## Description

bob-claim-e2e-verification: add integration and real-sase/bob e2e tests proving zero-mutation refusals, zero double-launch, and truthful Review.

## Notes

[2026-12-19T17:31:54Z · sase-20d.6--1] PROPOSED FOLLOW-UP: Restore research-mode test admission — clean sase-bob main at 2b6739a (worktree clean; claim commit 5b14f75 changed only claim-test files) failed 7 unchanged research tests: test_draft (2), test_harvest, test_preview_area_check, test_reactions (2), and test_scan. Failures cite missing #research_swarm or no research claims; 1109 passed and 73 skipped.

[2026-12-19T19:11:38Z · sase-20d.6--1] PROPOSED FOLLOW-UP: Resolve known scoped SASE check failures — on the clean primary master checkout, run 7c4e48a4ec9228427f3407c4a5041623 exited 1 with no_new_failures: tests/footprint/test_tui.py::test_bump_microbench_uses_thread_cpu_time_under_a_busy_sibling, tests/test_run_agent_lean_wait_contract.py::test_ready_marker_leaf_is_stdlib_only, and tests/test_run_agent_lean_wait_contract.py::test_lean_waiter_import_firewall (all classified KNOWN with recorded evidence).

[2026-12-19T19:12:12Z · sase-20d.6--1] Verified the source-built sase-bob venv and claim coverage: full check completed with 1109 passed, 7 research-mode failures on clean checkout (unmodified research tests; proposed follow-up recorded), and 73 skipped. Real-SASE/Bob E2E skipped because BOB_E2E_BIN is unset. Primary SASE check exited 1 with no_new_failures: 3 KNOWN failures recorded as a proposed follow-up. Epic symbols: none.

## Dependencies

- **Depends on:** [sase-20d.5](sase-20d.5.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-20d.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-20d.6.md) | [sase-20d.6](sase-20d.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@5b14f75`](https://github.com/bobs-org/sase-bob/commit/5b14f758c972f3be7370ce3ce88c8b523f72b85f) | test(claim): add end-to-end claim safety coverage | [sase-20d.6](sase-20d.6.md) | 2026-12-19 10:27:50 EST |
