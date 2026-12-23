# Bead: sase-241.1.6 — Say what Accept did on the Agent Card

[Bead Pages](../README.md) / [sase-241.1](sase-241.1.md) / sase-241.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-241.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-241.plan.md) · **Assignee:** `sase-241.1.6` · **Size:** small
**Created:** 2026-12-23 12:56:20 EST · **Closed:** 2026-12-23 14:32:00 EST
**Plan:** [202612/gmail\_tasks\_for\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/gmail_tasks_for_agents.md)

## Description

card: In bob-plugins, label Accept correctly on email tasks and explain the two new Accept results.

## Notes

[2026-12-23T19:31:43Z · sase-241.1.6] PROPOSED FOLLOW-UP: bob-plugins master has 6 failing unit tests since d3570220 (feat(questions): file a question's answer before it closes) — in scripts/test-task-status-cycler-ctrl-enter.cjs, test-task-status-cycler-reference-lifecycle.cjs and test-task-status-cycler-task-links-api.cjs, set-status-symbol-to-x is never dispatched (for example "completeTaskAtCursor closes each open symbol through the Tasks command"). All 99 tests in those files pass at d3570220^ and 6 fail at d3570220, and the same 6 fail on clean 13428ea7. Found by sase-241.1.6, whose change does not touch task-status-cycler. No existing bead found.

[2026-12-23T19:32:00Z · sase-241.1.6] bob-plugins, bob-ledger-tools 1.202.0: accepting a run on an open email task now says "Accepted. The email task is still open." (from task_left_open), and mail_close_confirmation_required says "Close the email task under this one first, then accept again." The button and key hint read Accept, not Accept & close, once the bound task is read and is a Gmail Task (gmailTaskWires, line or link-only child bullet, open or Done); an unreadable or missing task keeps Accept & close. Two small additions: a repeated accept on an email task says "Accepted.", since bob does not report task_left_open then, and a failed accept names the label on the button. docs/agent-chips.md updated. Verified: three new Agent Card tests plus the question-close tests pass; all 75 Gmail Task tests pass with bob-cli shared vectors; npm run validate, build:check, docs:check (against bob-cli b584263c) and the 65 perf tests pass. The unit suite (14206 tests) has 6 failures, all in task-status-cycler, which fail identically on the clean base; see the PROPOSED FOLLOW-UP note. Deployed to the athena vault with bob plugins sync -p bob-ledger-tools; not checked by hand in a running Obsidian.

## Dependencies

- **Depends on:** [sase-241.1.2](sase-241.1.2.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-241.1.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-241.1.6/README.md) | [sase-241.1.6](sase-241.1.6.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-241.1.6][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-241.1.6/README.md

<!-- sase:referenced-by:end -->
