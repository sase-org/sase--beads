# Bead: sase-25r.1.7 — Show the bead on the Task Card and the Agent Card

[Bead Pages](../README.md) / [sase-25r.1](sase-25r.1.md) / sase-25r.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-25r.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-25r.plan.md) · **Assignee:** `sase-25r.1.7` · **Size:** medium
**Created:** 2026-12-27 12:28:42 EST · **Closed:** 2026-12-27 14:18:24 EST
**Plan:** [202612/attach\_existing\_bead.md](https://github.com/sase-org/sase--plans/blob/main/202612/attach_existing_bead.md)

## Description

cards: add the For line to the Task Card's launch check and the outcome row to the Agent Card in bob-plugins, with tests, docs and a plugin sync.

## Notes

[2026-12-27T19:18:08Z · sase-25r.1.7] PROPOSED FOLLOW-UP: The Agent Card cannot tell who closed the bead — for_bead_state is only working, closed or open, so when a person or another run closed the named bead first, the row still reads "Also closed sase-lk". The plan says the run's review should say the bead was already closed. That needs one more fact on the agent note (bob-cli) written by harvest (sase-bob), then one more wording in bob-plugins 142x-agent-for-bead.js.

[2026-12-27T19:18:17Z · sase-25r.1.7] PROPOSED FOLLOW-UP: bob-plugins scripts/test-ledger-tools-task-link-marks-live.cjs:1239 fails when the machine is busy — it caps CPU time of one keystroke rebuild, took 25.1ms while a docs build ran beside test:unit, and passed on a rerun without one. It belongs with the test:perf files, which run one at a time.

[2026-12-27T19:18:24Z · sase-25r.1.7] bob-plugins shows the bead on both cards. Task Card: the launch check shows sase bob preview's for.line as given, under the destination; nothing shows without it. #for:ID and #for(ID, keep=true) survive every workflow, extra, model and machine switch. Agent Card: a Bead row in the host-attested box, from for_bead and for_bead_state: 'Working on X', 'Also closed X', 'X stays open', or 'For X' when the state is missing, unknown, or 'working' on an ended run. Details are on a new page, docs/agent-for-bead.md, because task-card.md and agent-chips.md were at their word limit; both link to it. Verified: build check, validate, test:unit, test:perf and docs:check all exit 0; the agent-task-changes e2e passes in a real Obsidian with two new runs; 16 Task Card screenshots in light, dark, narrow and forced colors have no overflow. Deployed with bob plugins sync, no -F: bob-ledger-tools 1.228.0, bob-navigation-hotkeys 2.146.0. Not tested with a real #for run, because sase-bob refuses #for until the attach phase lands and nothing writes for_bead until the follow phase.

## Dependencies

- **Depends on:** [sase-25r.1.3](sase-25r.1.3.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [sase-25r.1.4](sase-25r.1.4.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-25r.1.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.7/README.md) | [sase-25r.1.7](sase-25r.1.7.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-25r.1.7][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.7/README.md

<!-- sase:referenced-by:end -->
