# Bead: sase-1yx.2.1.4.1.2 — TUI kill selection never targets a live gate decision

[Bead Pages](../README.md) / [sase-1yx.2.1.4.1](sase-1yx.2.1.4.1.md) / sase-1yx.2.1.4.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.2.1.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.1.4.md) · **Assignee:** `sase-1yx.2.1.4.1.2` · **Size:** medium
**Created:** 2026-12-15 20:09:28 EST · **Closed:** 2026-12-15 21:57:12 EST
**Plan:** [202612/gate\_kill\_guard.md](https://github.com/sase-org/sase--plans/blob/main/202612/gate_kill_guard.md)

## Description

row-guard: a live ace-gate claim no longer becomes a hidden killable STARTING row, and focused, panel, group, clan, marked, tribe, custom, and kill-all selections skip gates with a running decision the way they skip active named procs, without aborting the rest of the batch; pending gates still cancel.

## Notes

[2026-12-16T02:56:48Z · sase-1yx.2.1.4.1.2] REPRO: tests/ace/tui/test_agent_gate_row_guard.py (21 tests). With only the new predicate in place and no behavior change, 17 failed: settling/executing gates were routed to "Cancel N gate" on the marked, clan, group, panel, tribe, and custom paths; kill-all pid-killed the holder twice (the gate row plus the claim-derived STARTING row); a live ace-gate claim loaded a row; the durable bulk_kill raised MemberStopError ("Could not stop ...gate") before terminate_agents ran for the ordinary row. All 21 pass after the fix. FIX: gate_decision_is_live, partition_live_decision_gates, and live_decision_gate_skip_line in _marking_kill.py. gate_is_waiting and _gate_is_dismissable now exclude live decisions. The bulk modal, kill-all/kill-panel, both kill-and-edit flows (marked and last launch), cleanup-panel running counts, and _do_bulk_kill_agents drop live gates. The focused guard calls the predicate with the same message; test_focused_x_on_settling_gate_keeps_warning, test_focused_x_on_pending_gate_removes_row_in_one_step, and the clan test stay green. _running_loaders skips live ace-gate claims. A folded session root focused kill signals only the root pid, and its plan kill/dismiss items are the root alone. Docs: agents-tab.md kill section (page kept at its 6000-word cap). VERIFIED: sase tool run check 769236f9d15480658887af991ebd9725 succeeded. Adjacent kill/gate/loader/cleanup families: 3653 passed. The 3 failures reproduced identically on the clean base: two came from a stale sase_core_rs extension and pass after check rebuilt it; the suite-gate AF_UNIX path one is tracked by sase-1w6.

[2026-12-16T02:56:55Z · sase-1yx.2.1.4.1.2] PROPOSED FOLLOW-UP: kill-and-edit still relaunches a skipped live-decision gate prompt. The marked ,x and last-launch kill-and-edit flows collect one prompt per selected row before confirming. A gate with a running decision is now excluded from the kill buckets, but its prompt pane still mounts in the relaunch stack. Drop such rows from the prompt list too, or refuse with the skip warning.

[2026-12-16T02:57:02Z · sase-1yx.2.1.4.1.2] PROPOSED FOLLOW-UP: [docs] docs/reference/tui/agents-tab.md sits exactly at its 6000-word reference cap (check_docs). Any further growth, including the exit-proof docs sweep, must trim within the page or get a human-approved split.

[2026-12-16T02:57:12Z · sase-1yx.2.1.4.1.2] row-guard done: live ace-gate claims load no row. Focused, panel, group, clan, marked, tribe, custom, kill-panel, kill-all, and kill-and-edit selections skip gates with a running decision (one confirmation line, or a warning when nothing else is selected) without aborting the batch. Pending gates still cancel and terminal gates still dismiss. The focused settling guard is unchanged. Repro tests in tests/ace/tui/test_agent_gate_row_guard.py: 17 failed before the fix, all 21 pass after. sase tool run check 769236f9d15480658887af991ebd9725 succeeded.

## Dependencies

- **Blocks:** [sase-1yx.2.1.4.1.3](sase-1yx.2.1.4.1.3.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.2.1.4.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.4.1.2/README.md) | [sase-1yx.2.1.4.1.2](sase-1yx.2.1.4.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`157dfd2`](https://github.com/sase-org/sase/commit/157dfd2a5283975360f0323f1675ac621e794c96) | fix(tui-kill): never target a gate with a running decision from any kill selection | [sase-1yx.2.1.4.1.2](sase-1yx.2.1.4.1.2.md) | 2026-12-15 21:59:10 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.2.1.4.1.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1yx.2.1.4.1.3][2] | Need row-guard notes and landed evidence | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.4.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.4.1.3/README.md

<!-- sase:referenced-by:end -->
