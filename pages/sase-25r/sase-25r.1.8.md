# Bead: sase-25r.1.8 — Create the Bob task from the bead

[Bead Pages](../README.md) / [sase-25r.1](sase-25r.1.md) / sase-25r.1.8

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-25r.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-25r.plan.md) · **Assignee:** `sase-25r.1.8` · **Size:** medium
**Created:** 2026-12-27 12:28:42 EST
**Plan:** [202612/attach\_existing\_bead.md](https://github.com/sase-org/sase--plans/blob/main/202612/attach_existing_bead.md)

## Description

add: build sase bob add, which writes one Bob task for a bead through bob capture, returns the open task when there is one, and never guesses at a note or a title.

## Notes

[2026-12-27T23:25:44Z · sase-25r.1.8] PROPOSED FOLLOW-UP: Include sase-research-artifacts in the sase-bob check environment (tracked by sase-20u) — on clean 8726cc9, without the plugin the analyzer reports unknown_macro for #research_swarm. Reproduced 2 failures and 3 setup errors in test_research_mode_intake_draft_and_claim_default_and_linker, the research-closed question case and test_planning_swarm_follows_its_research_while_the_planner_waits. The same five cases passed with only the plugin added.

[2026-12-27T23:32:24Z · sase-25r.1.8] PROPOSED FOLLOW-UP: Isolate the macro workflow subprocesses from host configuration (tracked by sase-22u) — also reproduced all six failures on athena at clean sase-bob 8726cc9. The bind returned already_bound under the host settings, and all 14 tests in tests/test_macro_workflow.py passed with an empty test HOME.

[2026-12-27T23:36:01Z · sase-25r.1.8] PROPOSED FOLLOW-UP: Reconcile seven existing redo reason assertions in tests/test_reactions.py — same nodes and errors on clean 8726cc9 and this tree, with research installed and an isolated HOME. Six still expect changed instead of task changed (sase-22t). The route test tracked by sase-22k now reaches its assertion and gets store visibility unknown instead of destination not dispatchable.

## Dependencies

- **Depends on:** [sase-25r.1.4](sase-25r.1.4.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [sase-25r.1.5](sase-25r.1.5.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-25r.1.9](sase-25r.1.9.md) ◐ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-25r.1.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.8/README.md) | [sase-25r.1.8](sase-25r.1.8.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-25r.1.7][1] | See sibling phase scope/notes for the cards phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.7/README.md

<!-- sase:referenced-by:end -->
