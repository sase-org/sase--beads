# Bead: sase-1yx.2.1.3 — An accepted\_failed gate takes its declared failed branch

[Bead Pages](../README.md) / [sase-1yx.2.1](sase-1yx.2.1.md) / sase-1yx.2.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.md) · **Assignee:** `sase-1yx.2.1.3` · **Size:** medium
**Created:** 2026-12-15 16:01:36 EST · **Closed:** 2026-12-15 19:22:51 EST
**Plan:** [202612/rails\_reboot\_and\_gate\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202612/rails_reboot_and_gate_fixes.md)

## Description

gate-failed-branch: dev-f half b; when an accepted option's command fails and the gate declares branches.failed, settle the gate turn as failed and launch that follow-up exactly once; undeclared gates keep today's recoverable state.

## Notes

[2026-12-16T00:22:21Z · sase-1yx.2.1.3] REPRO: before the fix, a turn-backed gate declaring branches.failed whose accepted option command exits 7 parked as accepted_failed; reclaim_pending_gate_turns returned {accepted_failed: 1} and launched no follow-up, and `sase gate answer --no-detach` also launched none (scratch run of test_reclaim_takes_the_declared_failed_branch_exactly_once and test_cli_answer_takes_the_declared_failed_branch_and_still_reports_failure: both AssertionError [] == ["failed"]). After the fix, both pass.

[2026-12-16T00:22:27Z · sase-1yx.2.1.3] HAND-OFF dev-f half b FIXED. New src/sase/gate_turn/failed_branch.py: settle_accepted_failed_branch() settles an accepted_failed gate turn "failed" through settle_gate_turn when the envelope declares branches.failed. It revalidates under the follow-up lock (a new settle_gate_turn revalidate= hook), with the lifecycle classified under the acceptance lock, so the follow-up launches exactly once and never after a superseding answer or resume. It is called from `sase gate answer` (cli_answer_handle, which ACE answer procs use), the mobile gate action, and reclaim (accepted_failed plus a just-recorded owner-lost); GateTurnReclaimSummary gains a "failed" counter. Undeclared gates keep the accepted_failed resume/restart/cancel state unchanged. The bundle is untouched: one attempt_failed and one GateExecutionFailed notification. No sase-core change was needed: decide_gate_lifecycle already reports accepted_failed, and the branch choice is turn follow-up policy. branches.timeout already launched on timeout and is now covered by a reclaim-level test. TESTS: tests/gate_turn/test_failed_branch.py (7 tests: reclaim exactly-once with crash convergence, undeclared stays recoverable, CLI declared/undeclared, second settle never relaunches, re-accepted decision never settled from a stale failure, timeout branch via reclaim); test_reclaim_dispositions.py::test_reclaim_routes_an_accepted_failed_gate_to_its_failed_branch and ::test_reclaim_parks_an_accepted_failed_gate_without_a_failed_branch; test_settlement_followup.py::test_failed_settlement_launches_the_declared_failed_branch and ::test_stale_revalidation_settles_and_launches_nothing; test_gate_execution_failure_outcomes.py::test_taking_a_declared_failed_branch_leaves_the_one_failure_outcome_intact; gate_conformance/test_gate_turn_conformance.py::test_failed_shell_gate_takes_its_failed_branch_on_every_surface (cli, ace, mobile; fails with the mobile hook removed). Docs: reference/automation/notification-gates.md and the sase_gate skill source (not deployed). `sase tool run check` passed: run 6e4a8ad75f322b8b2986ab8244c759a2.

[2026-12-16T00:22:37Z · sase-1yx.2.1.3] PROPOSED FOLLOW-UP: [skill] redeploy the generated sase_gate skill after this epic lands — src/sase/macros/skills/sase_gate.md now documents branches.failed semantics; per generated_skills.md run `sase skill init --force` from the landed tree (this phase did not deploy).

[2026-12-16T00:22:51Z · sase-1yx.2.1.3] dev-f half b fixed: an accepted_failed gate that declares branches.failed now settles "failed" and launches that follow-up exactly once, from the answering surface (sase gate answer / ACE procs, mobile) or else reclaim, revalidated under the follow-up and acceptance locks; undeclared gates keep the recoverable accepted_failed state. Repro failed before and passes after (tests/gate_turn/test_failed_branch.py plus tests added to test_reclaim_dispositions, test_settlement_followup, test_gate_execution_failure_outcomes, and gate conformance across cli/ace/mobile). branches.timeout already launched on timeout and is now covered by a test. Docs and sase_gate skill source updated (not deployed). sase tool run check passed (6e4a8ad75f322b8b2986ab8244c759a2). No sase-core change or pin move needed.

## Dependencies

- **Blocks:** [sase-1yx.2.1.4](sase-1yx.2.1.4.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [sase-1yx.2.1.8](sase-1yx.2.1.8.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.2.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.3/README.md) | [sase-1yx.2.1.3](sase-1yx.2.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`5d35c39`](https://github.com/sase-org/sase/commit/5d35c390322f2984fa7b00c50c17362d01457c0a) | fix(gate-turn): take a declared failed branch when an accepted gate command fails | [sase-1yx.2.1.3](sase-1yx.2.1.3.md) | 2026-12-15 19:24:46 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6y.cdx][1] | Recheck recurring master-gate failures, recently completed launch and data-protection scopes, and active recovery phase coverage | 1 |
| read-by | [agent:sase-1yx.2.1.3][2] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1yx.2.1.4.1.3][3] | Need dev-f half b evidence for DEV-CLOSE | 1 |
| read-by | [agent:sase-1yx.2.1.5][4] | See sibling phase statuses | 1 |
| read-by | [agent:sase-1yx.2.1.land][5] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6y.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.4.1.3/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.5/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.land/README.md

<!-- sase:referenced-by:end -->
