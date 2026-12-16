# Bead: sase-1yx.2.1.4.1.1 — Gate-owned processes are immune to non-gate kills

[Bead Pages](../README.md) / [sase-1yx.2.1.4.1](sase-1yx.2.1.4.1.md) / sase-1yx.2.1.4.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.2.1.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.1.4.md) · **Assignee:** `sase-1yx.2.1.4.1.1` · **Size:** medium
**Created:** 2026-12-15 20:09:27 EST · **Closed:** 2026-12-15 23:30:19 EST
**Plan:** [202612/gate\_kill\_guard.md](https://github.com/sase-org/sase--plans/blob/main/202612/gate_kill_guard.md)

## Description

process-guard: gate members stop inheriting the creator's scratch key, decision runs and option commands carry a gate marker instead, and request_user_kill plus terminate_agent_processes never signal a gate-owned process (or anything below it) unless the kill targets that gate; sase agent kill of a gate member never signals the creator.

## Notes

[2026-12-16T01:45:30Z · sase-1yx.2.1.4.1.1] REPRO: tests/test_agent_gate_kill_guard.py (real fixture processes). Against the base tree (src/ stashed, base-API copy of the tests): 11 failed / 2 passed — creator termination killed the marked and the recorded (marker-less) decision run, option command, and parented follow-up; a gate-holder row pid was signalled (wait=False and wait=True); an option-command root and another gate's kill reached the tree; a legacy gate meta's inherited launch_scratch_key swept the creator; create_gate_turn_member recorded the creator key; the explicit gate kill swept the creator. The 2 base passes are the must-keep-working cases (immediate creator SIGTERM never reached the separate-session tree; the follow-up agent's own kill). With the fix: 15/15 pass.

[2026-12-16T03:42:03Z · sase-1yx.2.1.4.1.1] PROPOSED FOLLOW-UP: monitor members inherit the creator launch_scratch_key — confirmed: create_agent_session_turn_member (turns/member.py) copies it through create_followup_artifacts/copy_runner_boot_meta for every member role; this phase drops it only for agent_session_role == "gate". Today monitor kills go through the monitor stop path, not terminate_agent_processes, but any tree termination rooted at a monitor member dir would sweep the creator. Drop it for monitor members too (and ignore it on legacy monitor metas).

[2026-12-16T03:42:09Z · sase-1yx.2.1.4.1.1] PROPOSED FOLLOW-UP: sudo gate turns are outside the gate kill guard — sudo approvals run through sudo.finalize procs (sudo/detach_finalize.py, detach_approve.py), which carry no SASE_GATE_RUN_ID marker and never bind gate_turn/log.py callbacks, so no gate_decision_pid is recorded. Mark sudo.finalize procs for turn-backed sudo gates the way procs/submission.py marks gate.answer procs.

[2026-12-16T03:42:16Z · sase-1yx.2.1.4.1.1] PROPOSED FOLLOW-UP: ACE immediate kill reports gate_protected as a skip (warning toast) but _kill_processes._kill_process_group still returns True, so _kill_flow optimistically removes the row — give _kill_flow a distinct skipped outcome that keeps the row (coordinate with row-guard sase-1yx.2.1.4.1.2, which stops such rows from being selected at all).

[2026-12-16T04:30:19Z · sase-1yx.2.1.4.1.1] process-guard done. New sase.agent.gate_kill_guard: a process is gate-owned when its start env carries SASE_GATE_RUN_ID, it is a live ace-gate claim holder that is not the recorded creator pid, or it is a live gate recorded gate_decision_pid/identity; ownership inherits down ppid but stops at a separately launched agent (different launch scratch key). terminate_agent_processes shields gate-owned pids from strong+weak discovery (group signal suppressed), never binds/signals a supervisor fronting one, ignores a gate member recorded launch_scratch_key, and returns gate_protected (signals nothing) for a gate-owned root; request_user_kill(wait=False) does the same with a cheap lazy-row + /proc children check (~6 ms) and signals the group member-by-member around gate-owned members. Exemption: target artifacts dir is that gate member (follow-up launches below the decision run stay shielded). Markers: gate.answer procs (detached CLI, ACE --no-detach, handoff-reconcile resume) get the marker in proc submission and on both supervisor and child env with the scratch key dropped; turn-backed option commands get it in command_runner; agent launches scrub it. Gate members no longer inherit launch_scratch_key; log.py records gate_decision_pid/identity. CLI: sase agent kill <session>--gate cancels a pending gate (no signal) or stops only the marked decision run (or a marked option command while settling); gate_protected prints a skip and exits 0. Tests: tests/test_agent_gate_kill_guard.py (18, real processes; 11/13 base-API repros failed on the base tree), tests/test_kill_named_agent_gate.py (4; pending+live-decision repros failed on base), tests/test_procs_gate_run_env.py, plus additions in test_gate_command_proc_env.py, test_agent_env_hygiene.py, gate_turn/test_log.py, test_agent_kill.py, test_agent_names_indexed_lookup.py (session name never resolves to a live gate member). Docs: sase agent kill parser description (regenerated docs/reference/cli/agent.md) and a decision-run paragraph in notification-gates.md (page at 5995/6000 words). sase tool run check passed: run 32c9381057bc08d2d5308d634aad9f4d (scoped lane escalated to the full suite). Earlier check run 0b79439fe5e20d176ffc8419f8c94e9a caught two real gate-approval regressions (fake gate records without gate_id), fixed; its other failures passed in isolation (load flakes; host load ~44).

## Dependencies

- **Blocks:** [sase-1yx.2.1.4.1.3](sase-1yx.2.1.4.1.3.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.2.1.4.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.4.1.1/README.md) | [sase-1yx.2.1.4.1.1](sase-1yx.2.1.4.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`0263557`](https://github.com/sase-org/sase/commit/0263557d84395178f03df0084b007047236b9919) | feat(agent): guard gate-owned processes from non-gate kills | [sase-1yx.2.1.4.1.1](sase-1yx.2.1.4.1.1.md) | 2026-12-15 23:32:10 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.2.1.4.1.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1yx.2.1.4.1.2][2] | Check sibling phase 1 status/notes | 1 |
| read-by | [agent:sase-1yx.2.1.4.1.3][3] | Need process-guard notes and landed evidence | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.4.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.4.1.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.4.1.3/README.md

<!-- sase:referenced-by:end -->
