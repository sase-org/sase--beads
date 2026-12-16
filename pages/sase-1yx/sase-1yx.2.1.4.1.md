# Bead: sase-1yx.2.1.4.1 — Gate kill guard · killing an agent row never kills a live gate turn

[Bead Pages](../README.md) / [sase-1yx.2.1.4](sase-1yx.2.1.4.md) / sase-1yx.2.1.4.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.2.1.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.1.4.md) · **Assignee:** `sase-1yx.2.1.4.1.land`
**Created:** 2026-12-15 20:09:27 EST · **Closed:** 2026-12-16 09:53:28 EST
**Plan:** [202612/gate\_kill\_guard.md](https://github.com/sase-org/sase--plans/blob/main/202612/gate_kill_guard.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/gate_kill_guard.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-1zc][2] | The ACE selection guard provides the current live-gate behavior the shared planner needs to preserve. |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/gate_kill_guard.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1zc/README.md

<!-- sase:links:end -->

## Description

No kill of an agent, session, clan, group, panel, or marked set signals a gate turn's decision run, its option command, or the follow-up it launched; a running gate decision stops only through its own gate row

## Notes

[2026-12-16T13:04:22Z · sase-1yx.2.1.4.1.land] LANDING AUDIT at a7bc52cf64 (master = origin/master). Read this epic (no prior notes or reviewer choices), all three closed/done phase beads and all 13 child notes. No NO COMMIT entries. Verified process-guard 0263557d84, row-guard 157dfd2a52 and exit-proof a7bc52cf64 against plan:202612/gate_kill_guard.md, parent phase sase-1yx.2.1.4 and both dev-f halves in the DEV-CLOSE note on sase-1yx.2. All three recorded just check runs exited 0 (32c9381057bc08d2d5308d634aad9f4d, 769236f9d15480658887af991ebd9725, bf68bd64482349a0378cf16913152513). Re-ran 131 focused tests including all 14 exit cases, then 86 cancel, conformance, commit expectation, re-arm and termination tests. All 217 passed. Verified Rust named selection rejects nonexact parented live hits at the pin, and the v6 cleanup wire lacks gate and named-proc fields. No epic symbols. Checked d98be1fec1 (venv), fa5ebf84b5 and 3d92f8a70f (re-arm and crash notices), also 93b59ce877, 38fca4606f and 62abb2c00a since creation. No competing kill path. The re-arm readers treat even a skipped user-kill marker as kill intent, so the repair must prevent that false positive.

DISCOVERED ISSUE: keep open. Isolated fixture probes show immediate wait=False requests a group signal when a marked gate shares PGID but is outside the descendant set. A release gate with a valid decision identity and no RUNNING row is invisible to the guard (the existing test adds a claim despite its comment). A focused kill-and-edit with a resolved prompt reaches the gate PID. Kill-all ignores a PID-less pending gate and targets one with a PID. Preview planning produces a kill for a live gate until the modal filters it. Protected skips report both Skipped and Killed, remove the row, submit cleanup and leave kill intent. These gaps, sudo ownership, relaunch selection and inaccurate cancel docs need a repair tale before closing. No real agent, gate, sudo operation or proc was targeted.

[2026-12-16T13:06:11Z · sase-1yx.2.1.4.1.land] FOLLOW-UP TRIAGE: all eight proposals addressed, seven distinct. Child IDs below are relative to sase-1yx.2.1.4.1. Independent fixture evidence for monitor, sudo and planner in file:explicit:358f1b18b36bcfe36258461a.
• .1 #2 and .3 #3 report the same inherited monitor launch key. Confirmed via create_monitor_member and the termination reader. It comes from bd99aba1c8, outside this epic. Filed one small bug sase-1zb, ready, no duplicate task.
• .1 #3 sudo.finalize is a turn-backed decision missing the guard. It inherits the submitter key and lacks the marker. Reported on active detached-sudo epic sase-12w (origin sase-12w.2) and included in this epic’s repair so the contract covers sudo. No separate task.
• .1 #4 gate_protected is counted as a kill by both ACE stages. Reproduced the contradictory toasts, removed row, payload and lost skip in terminate_agents. Repair in this epic, including the false kill evidence consumed by re-arm.
• .2 #2 both marked and last-launch kill-and-edit actually mounted [gate, alpha.creator] after targeting only the creator. This contradicts the new skip behavior. Repair here together with the focused bypass.
• .2 #3 tools/check_docs count_words confirms 6000/6000. Declined a split or standalone task because the cap passes and no new section is needed. Keep edits within budget.
• .3 #1 cancel intentionally refuses accepted, executing decisions (test_cancel_an_accepted_unfinished_gate_is_refused_without_settlement and test_cancel_is_refused_once_a_decision_is_accepted pass). Declined adding interruption to cancel because it would overturn that contract. Fix the conflicting log.py docstring and agent-sessions.md wording here. Explicit gate-member kill remains the stop path.
• .3 #2 general Rust gate/named-proc eligibility is a pre-existing missing wire capability. Filed feature sase-1zc, large and ready. Keep the immediate ACE candidate and preview corrections in this landing. No other duplicate matched the searches or recent-task sweep.

[2026-12-16T14:53:28Z · sase-1yx.2.1.4.1.land] Implemented approved gate-kill guard repair. Verified with focused 162-test regression set and required sase tool run check (ToolRun eed0c89f938a14afe1bd4e5a6f0b83da, pass). Epic symbols were clear; all three child phases are already closed. Follow-up beads recorded in triage remain open.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.2.1.4.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.1.4.1.land.md) | [sase-1yx.2.1.4.1](sase-1yx.2.1.4.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`b55fc94`](https://github.com/sase-org/sase/commit/b55fc94ea8463207a263183d7eb91c99e04a1ea3) | fix(agent-kill): guard live gate decisions during row kills | [sase-1yx.2.1.4.1](sase-1yx.2.1.4.1.md) | 2026-12-16 09:56:28 EST |
| sase--plans | [`sase--plans@6eef040`](https://github.com/sase-org/sase--plans/commit/6eef040d9cfb2f236de11e215080f46f01ef898e) | docs(plan): mark gate kill guard plan complete | [sase-1yx.2.1.4.1](sase-1yx.2.1.4.1.md) | 2026-12-16 09:58:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6y.cdx][1] | Check other high-impact alternatives and existing epic ownership to avoid duplicate work | 1 |
| read-by | [agent:sase-1yx.2.1.4.1.1][2] | Need the parent epic decisions and phase list | 1 |
| read-by | [agent:sase-1yx.2.1.4.1.2][3] | Need epic decisions and sibling phases | 1 |
| read-by | [agent:sase-1yx.2.1.4.1.3][4] | Need parent epic DECISIONS and phase design | 1 |
| read-by | [agent:sase-1yx.2.1.land][5] | Need the nested child epic scope and landing notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6y.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.4.1.1/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.4.1.2/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.4.1.3/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.land/README.md

<!-- sase:referenced-by:end -->
