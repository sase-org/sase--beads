# Bead: sase-1hi.10.7.6 — Plan Decisions finish gaps: visible chosen-branch tint, a stale reopen that can submit, generic rails back to 42, the owed gate tests, and a real Telegram launch-failure signal

[Bead Pages](../README.md) / [sase-1hi.10.7](sase-1hi.10.7.md) / sase-1hi.10.7.6

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1hi.10.7.land` · **Assignee:** `sase-1hi.10.7.6.land`
**Created:** 2026-10-08 19:15:59 EDT
**Plan:** [202610/plan\_decisions\_finish\_gaps.md](https://github.com/sase-org/sase--plans/blob/main/202610/plan_decisions_finish_gaps.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/plan_decisions_finish_gaps.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/plan_decisions_finish_gaps.md

<!-- sase:links:end -->

## Description

Close the gaps the sase-1hi.10.7 land audit found in its own phases. ACE shows the chosen branch green and bold on screen. A stale review reopened after the modal closed can still submit. Generic gates keep their old rail width. The gate route tests the repair plans required exist and assert behaviour. Telegram says "coder could not start" only when sase recorded a real coder launch failure, and keeps each decision's choices next to its question.

## Notes

[2026-10-09T07:21:20Z · sase-1id.land] DISCOVERED ISSUE: just check lint (test waits) is red: tools/check_test_wait_helpers reports tests/ace/tui/test_plan_decision_ace_stale.py:183 and :310 inline-pause-wait (bounded 'for _ in range(100): ... await asyncio.sleep(0.05); await pilot.pause()' loops). Both loops were added by 1820636212 (SASE_BEAD sase-1hi.10.7.6.1, stale reopen via real open path). Reproduced on master bfe1d9c361 with 'just _lint-test-waits'. Fix: replace with sase.ace.testing.wait.wait_for (or add the '# sase-test-wait: <reason>' pragma). Reported as a PROPOSED FOLLOW-UP by sase-1id.6 (docs_truth) and routed here by the sase-1id land agent.

[2026-10-09T12:42:05Z · sase-1hi.10.7.6.land] LAND TRIAGE before the remaining-work tale (master 9c5000f2db, sase-telegram 04f93ad).

DECLINED — sase-1hi.10.7.6.2 #1 (sase tool run check timed out at 60m in a rust wheel rebuild, no test failure observed). Not remaining product work. File-change verification is just check; this was an environmental timeout. Ace and goldens were re-checked in source: tint split, stale reopen through handle_plan_approval, generic rail width 42, PlanApprovalModal rail 44, and the 14 gate goldens from b8480a9997 are unchanged.

DECLINED — sase-1hi.10.7.6.3 #1 (symvision unused-public backlog, including BeadBoardSnapshot). Not caused by this epic. The epic plan already names it as pre-existing and tracked by sase-1hp. sase-1hp is still ready with +3. sase-1h8, which the phase named as the open owner of BeadBoardSnapshot, closed 2026-10-09T10:27:02Z (done). Parent land notes on sase-1hi.10.7 and sase-1hi.10 already corroborated sase-1hp. I did not re-run the unused-public sweep, so I did not add another +1. No new task.

ALREADY FIXED — epic note #1 and sase-1hi note #4 (inline-pause-wait at tests/ace/tui/test_plan_decision_ace_stale.py:183 and :310, introduced by 1820636212). 6bc2a18bbc replaced those two pilot loops with sase.ace.testing.wait.wait_for. tools/check_test_wait_helpers on that file exits 0. The leftover for-range at line 99 awaits _asyncio.sleep and has no pilot.pause(); the checker does not report it. Not carried forward.

REMAINING EPIC WORK — phase sase-1hi.10.7.6.4 reported the Telegram contract done, but it is not on origin/master. Head is 04f93ad, before the phase close. No commit mentions the bead. NEW_NOTE_MEMORY_PLAN is absent. _is_launch_failure still treats stage side_effects as a coder launch failure and still reads meta.json / response meta instead of find_gate_turn_by_gate_id followup_error. test_launch_failure_claim_only_for_recorded_coder_failure still hand-writes code coder_launch_failed. _split_expandable_parts still gathers every choice line into one blockquote. Keyboard, external-settle, PDF new-chip, stale-refresh revision, and keyboard-removal retry tests do not meet the phase contract. Planned as a medium tale. Ace, gate_tests, and goldens need no further integration: 6bc2a18bbc preserved the stale reopen, 974d44aa9b did not touch gate rails, and the gate files are untouched since 96dd8ed270.

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1hi.10.7.6.3--1][1] | need parent decisions for phase work | 1 |
| read-by | [agent:sase-1jm.9.1--2][2] | Check whether its recorded inline-pause-wait scope owns the clean-base test-wait findings | 1 |
| read-by | [agent:sase-1ou.5.1.land][3] | Determine whether generic gate branch visibility is caused by the active Plan Decisions landing work | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1hi.10.7.6.3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1jm.9.1.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.5.1.land/README.md

<!-- sase:referenced-by:end -->
