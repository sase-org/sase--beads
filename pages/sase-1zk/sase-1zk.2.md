# Bead: sase-1zk.2 — Stop the sase\_subdir monkeypatch leaking into typed launches

[Bead Pages](../README.md) / [sase-1zk](README.md) / sase-1zk.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6y.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6y.plan.md) · **Assignee:** `sase-1zk.2` · **Size:** medium
**Created:** 2026-12-16 10:37:03 EST · **Closed:** 2026-12-16 12:02:44 EST
**Plan:** [202612/master\_gate\_green\_codex\_cliff\_round.md](https://github.com/sase-org/sase--plans/blob/main/202612/master_gate_green_codex_cliff_round.md)

## Description

order-leak: fix sase-1vj, where the hijack-recover Flow patch of paths.sase_subdir is captured by module-level importers, with a regression test in the failing order.

## Notes

[2026-12-16T17:02:17Z · sase-1zk.2] Evidence order-leak fix (sase-1vj): BEFORE fix, `-n0 -p no:randomly test_real_preview_and_continuation_are_prepared_before_cas axe/test_axe_chop_batch_process_recovery.py::test_typed_clan_kill_after_pause_stays_cancelled` -> typed test FAILED with ChopBatchError (launch request is missing); reverse order passed 3/3. AFTER fix, failing order passes 3/3; both files under -n 4 pass 22/22. New regression test tests/test_hijack_typed_launch_order.py runs the pair in the failing order in one nested pytest process (passed). Neighbor suites green: hijack recover/admission/reconcile/referral/transaction/direct_typed_launch targeted files (27+20+13+39+19 passed).

[2026-12-16T17:02:27Z · sase-1zk.2] PROPOSED FOLLOW-UP: tests/tool/test_admission_processes.py::test_limit_two_with_four_runs_never_overlaps_more_than_two flaked once under load (timed out waiting for two waiters) during sase tool run check scoped stage (run ee7e64cba9f4977d94ad236ee106c266: 1 failed, 9665 passed), then passed 3/4 isolated reruns on the fixed tree including the full file (8 passed); the test path never imports direct_typed_launch or the hijack ledger, so it is unrelated to the sase-1vj fix — timing-sensitive subprocess/polling flake worth a task bead.

[2026-12-16T17:02:44Z · sase-1zk.2] Fixed sase-1vj order-leak: Flow fixture now routes admission state via fixture-local SASE_HOME instead of monkeypatching paths.sase_subdir; direct_typed_launch and hijack ledger resolve sase_subdir through the paths module at call time so import order no longer captures a dead tmp dir. Verified: failing order now passes 3/3 (-n0), both files pass under -n 4 (22 passed), new tests/test_hijack_typed_launch_order.py regression passes, neighbor hijack/admission/direct-typed suites green, check lint stages green. One unrelated timing flake in test_admission_processes recorded as PROPOSED FOLLOW-UP; launch-request-missing error preserved.

## Dependencies

- **Depends on:** [sase-1zk.1](sase-1zk.1.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [sase-1zk.3](sase-1zk.3.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zk.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zk.2/README.md) | [sase-1zk.2](sase-1zk.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`ee07496`](https://github.com/sase-org/sase/commit/ee0749687403c09894b9908b5a3d5943e12130bc) | fix(agent-hijack): isolate hijack recovery admission state per fixture | [sase-1zk.2](sase-1zk.2.md) | 2026-12-16 12:04:58 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1zk.2][1] | Need phase notes and remaining work | 2 |
| read-by | [agent:sase-1zk.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zk.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zk.land.md

<!-- sase:referenced-by:end -->
