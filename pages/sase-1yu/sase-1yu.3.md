# Bead: sase-1yu.3 — Settle commit expectation in both completion paths

[Bead Pages](../README.md) / [sase-1yu](README.md) / sase-1yu.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6w.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6w.plan.md) · **Assignee:** `sase-1yu.3` · **Size:** medium
**Created:** 2026-12-15 13:01:31 EST · **Closed:** 2026-12-15 15:46:12 EST
**Plan:** [202612/expected\_commit\_policy.md](https://github.com/sase-org/sase--plans/blob/main/202612/expected_commit_policy.md)

## Description

settlement: gather session-span facts, call the core projection once per settled assignment in the finalize and prepared-monitor paths (including dead monitor chains), and persist an idempotent, fail-open status record.

## Notes

[2026-12-15T20:42:51Z · sase-1yu.3] HANDOFF (settlement, for sase-1yu.4/.5/.6/.9): read the record with sase.finalizers.commit_expectation_settlement.read_commit_expectation_record(artifacts_dir) -> CommitExpectationRecord{status: CommitExpectationStatus (core wire), assignment_id, project, terminal, terminal_cause, settled_at, turn_artifacts_dirs, assigned_bead_id, diagnostics} or None. File: <turn artifacts>/commit_expectation_status.json = core status wire at top level plus a "settlement" block (commit_expectation_status_from_dict works on it minus that key). Written for EVERY stamped turn that finalizes: pending for monitored/gated/failed_retried or an adopted handoff whose detached successor carries the same assignment_id; settled for completed/noop/epic_approved/plan_committed; dead_chain ("agent <outcome>") otherwise. Monitor members settle from persisted monitor_followup_outcome: launched/launched-degraded -> pending, host-completed -> settled, else dead_chain cause "--<suffix> <state>" (+ " (follow-up not launched)" / " (no --next)"), hijack -> "--mon hijacked". Per-assignment ledger ~/.sase/projects/<project>/commit_expectation/<assignment_id>.json {turns, settlements[{artifacts_dir,status,loud,summary,settled_at}]} — use it to dedupe notifications/bead notes to one per assignment. Idempotent per turn dir (non-pending record never re-settles); a later terminal turn of the same assignment (e.g. monitor resume) may settle again and appends to ledger.settlements. Errors -> commit_expectation_error.json, never raise. Justfile epic rows re-keyed: sase-1yu.4(CommitExpectationRecord), sase-1yu.4(read_commit_expectation_record); the .3 rows and sase-1yu.4(commit_expectation_status_from_dict) were dropped (now consumed). coerce_commit_expectation in axe/commit_expectation_stamp.py is now public.

[2026-12-15T20:42:57Z · sase-1yu.3] PROPOSED FOLLOW-UP: settle commit expectation for dead gate-turn chains — a rejected or follow-up-less gate (gate_turn/settlement.py, handoff_launch.py done-marker writers) never calls settlement, so a stamped chain ending at a gate stays at its starter's pending record (no chip, same as today); add a settle_monitor_commit_expectation-style hook reading gate_followup_outcome.

[2026-12-15T20:43:36Z · sase-1yu.3] VERIFIED (settlement): new src/sase/finalizers/commit_expectation_facts.py + commit_expectation_settlement.py; hooks in axe/run_agent_exec_finalize.py (after outcome/handoff classification) and monitor finish_monitor (normal + hijack), close_out_settlement (recovery/reconcile), proc-adapter settle_monitor_followup. 41 tests in tests/test_commit_expectation_settlement.py cover both flag states, met via an earlier turn (parent links and ledger), sdd_commit-only not met, beads-sidecar create_commit not met, mixed commit+deferral, linked-only commit, %final:none/disabled finalizers, prepared host-completed monitor, sase-1ra.11.1.1 stopped-monitor chain -> unexplained "ended at --mon stopped" (loud), idempotent replay, unavailable on corrupt evidence, fail-open fallback with diagnostic, contradicted blocked reason, retry never satisfied by the failed attempt reason. 102 commit-expectation tests pass; sase tool run check 4bdda182 succeeded (symvision, mypy, scoped tests). Close is routed through the host commit (bead_action close) because the close guard reads origin/master, which still carries the removed sase-1yu.3 epic-symbol rows until this commit lands.

[2026-12-15T20:46:12Z · sase-1yu.3] Closed by explicit `sase stitch create -B close` after create_commit landed ff2a87393d ("feat(finalizers): settle commit expectation in both completion paths"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-1yu.3` if more work remains.

## Dependencies

- **Depends on:** [sase-1yu.1](sase-1yu.1.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [sase-1yu.2](sase-1yu.2.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [sase-1yu.4](sase-1yu.4.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [sase-1yu.5](sase-1yu.5.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [sase-1yu.6](sase-1yu.6.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yu.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.3/README.md) | [sase-1yu.3](sase-1yu.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`ff2a873`](https://github.com/sase-org/sase/commit/ff2a87393df6881e5a4ab694621387e0aba429dc) | feat(finalizers): settle commit expectation in both completion paths | [sase-1yu.3](sase-1yu.3.md) | 2026-12-15 15:45:19 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yu.3][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1yu.5][2] | Check settlement record shape and sibling phase progress for coordination | 1 |
| read-by | [agent:sase-1yu.9][3] | Check sibling phase notes for acceptance-phase handoffs | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.9/README.md

<!-- sase:referenced-by:end -->
