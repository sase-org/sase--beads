# Bead: sase-1xe.6 — Dead monitors always settle exactly once (sase-1ub, sase-1so)

[Bead Pages](../README.md) / [sase-1xe](README.md) / sase-1xe.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6j.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6j.plan.md) · **Assignee:** `sase-1xe.6` · **Size:** large
**Created:** 2026-12-12 10:09:02 EST · **Closed:** 2026-12-12 18:29:57 EST
**Plan:** [202612/ready\_bug\_beads\_sequential\_fix.md](https://github.com/sase-org/sase--plans/blob/main/202612/ready_bug_beads_sequential_fix.md)

## Description

monitor_recovery: reconcile terminal-but-unsettled monitors and PID-less running monitors whose supervisor is gone, with at most one follow-up and no stale relaunches (sase-1ub, sase-1so).

## Notes

[2026-12-12T23:29:27Z · sase-1xe.6] TASK RESOLVED: sase-1ub — should_reconcile_dead_supervisor now accepts terminal-but-unsettled monitors, and settled ones whose workflow state is still open, once the supervisor is gone and no active proc row owns them. src/sase/monitor/settlement_recovery.py finishes them under the lane lock and keeps the recorded state, exit code and timeout. tests/monitor/test_monitor_settlement_recovery.py kills finish_monitor after every write for a successful, failed and timed-out command, plus one real SIGKILL during wait_for_followup_started: each case settles once with at most one spawn. A list_monitors regression test failed before the fix.

[2026-12-12T23:29:33Z · sase-1xe.6] TASK RESOLVED: sase-1so — a running monitor with no pid settles as lost once it is 60s old or predates the current boot and no active proc row owns it: no follow-up, no signal, claim untouched. sase monitor list now reconciles every record it loads, so it reaches gvw2ee77qc5a, which the bounded sweep cannot. A pre-boot pending proc row reports reboot instead of launch-failure. Tests: tests/monitor/test_monitor_pidless_reconcile.py. Lander: after install, confirm gvw2ee77qc5a with 'sase monitor list'; the sweep alone will not reach it. A read-only census of athena's 4,122 monitors shows this and 18tx7ty20h8w (an unfinished tail whose missing follow-up outcome is left as is) are the only two that will settle.

[2026-12-12T23:29:39Z · sase-1xe.6] PROPOSED FOLLOW-UP: the dead-supervisor sweep limits before it filters to monitors — _reconciliation_project_records reads the 1,000 highest-priority active rows across all agents and then keeps the monitors. athena has about 23,000 active rows, so older or dismissed monitors are reconciled only by sase monitor list, a lane start, or a stop.

[2026-12-12T23:29:44Z · sase-1xe.6] PROPOSED FOLLOW-UP: a lost monitor does not block a replacement start, although the monitor_blocking_start_for_lane docstring says pre-reboot monitors do. The core evaluate_staged_monitor_membership returns blocks_lane_start=false for lost, confirmed on the code before this phase. PID-less monitors now match that behavior. Decide whether lost should block, then fix the core rule or the docstring.

[2026-12-12T23:29:49Z · sase-1xe.6] Verification: sase tool run check 6f6c71f0d9fe220072fe0633946c4b56 — verdict no_new_failures; 10,091 passed, and the one failure is the known flake tests/fakey/test_pipe_e2e.py (sase-r2), which fails only in the parallel lane and passed alone on this tree. No sase-core change and no pin move.

[2026-12-12T23:29:57Z · sase-1xe.6] Interrupted and PID-less monitor settlements now finish exactly once; fault-injection, PID-less and proc-backed tests pass and the recorded check has no new failures.

## Dependencies

- **Depends on:** [sase-1xe.5](sase-1xe.5.md) ✓ · ⧖ 2026-12-12
- **Blocks:** [sase-1xe.7](sase-1xe.7.md) ✓ · ⧖ 2026-12-12

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1xe.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xe.6.md) | [sase-1xe.6](sase-1xe.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`f712a4c`](https://github.com/sase-org/sase/commit/f712a4c77533de8482ce9d25de68fe3632971df4) | fix(monitor): settle dead monitors exactly once | [sase-1xe.6](sase-1xe.6.md) | 2026-12-12 18:31:26 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1xe.7][1] | Check whether the stale done-writer list is already noted | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.7/README.md

<!-- sase:referenced-by:end -->
