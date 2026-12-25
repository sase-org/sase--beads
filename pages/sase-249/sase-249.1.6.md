# Bead: sase-249.1.6 — Show the stop in Obsidian

[Bead Pages](../README.md) / [sase-249.1](sase-249.1.md) / sase-249.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-249.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-249.plan.md) · **Assignee:** `sase-249.1.6` · **Size:** medium
**Created:** 2026-12-23 19:14:03 EST · **Closed:** 2026-12-24 18:11:22 EST
**Plan:** [202612/canceled\_bead\_stops\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/canceled_bead_stops_agents.md)

## Description

show: in bob-plugins, add the "Also stops" line to the cancel step, the stopping chip, and the merge and project previews.

## Notes

[2026-12-24T23:11:09Z · sase-249.1.6] PROPOSED FOLLOW-UP: bob-cli docs/agents.md "Agent chip" still says a closed owner line shows no chip — a canceled line now shows ◌ stopping while its dispatch run is unfinished (bob-plugins docs/agent-stops.md). One sentence and a link in bob-cli would bring that contract up to date.

[2026-12-24T23:11:15Z · sase-249.1.6] PROPOSED FOLLOW-UP: bob-plugins: three other ways to cancel a task do not name the agent they stop — the Task Card roll/decay banner that recommends a cancel (Alt+P, Ctrl+Enter), the Cancelled verdict in the successor picker, and Alt+[ in Task Status Cycler, which has no preview. The ◌ stopping chip still shows after all three. api.agentStops v1 already gives the text; the first two only need to render it.

[2026-12-24T23:11:22Z · sase-249.1.6] bob-plugins (bob-ledger-tools 1.212.0, bob-navigation-hotkeys 2.130.0), built and synced to the vault. The Cancel step says "Also stops 🤖 sase-249 · running 12m"; the project Cancel step has a "🤖 Stops N agents" row counted from the tasks in bob's own preview; the merge strip, and also the cancel-label strip, end with "stops 🤖 …". A canceled line shows ◌ stopping (◌ Stopping on apollo with machines set) while its dispatch note is claimed, queued, held, running or needs_you; finished notes, manual binds, [x] lines and unreadable notes show nothing. The Agent Card shows the same pill, then ⊘ Dropped · task canceled or 1 commit landed. New read-only api.agentStops v1; no new vault fields. Also fixed: in Reading view, chips ignored the status of tasks that the Tasks plugin renders, so [x] lines kept a live chip. Verified: npm unit 14464 passed 0 failed, perf 66 passed, validate and docs:check pass, and a real Obsidian over a scratch vault with the real bob ran the cancel step, project preview, both label strips, the chip in Live Preview and Reading view through cancel, drop and reopen, and the card. Not verified: a real agent being stopped from Obsidian, which needs the updated sase and sase-bob installed.

## Dependencies

- **Depends on:** [sase-249.1.5](sase-249.1.5.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-249.1.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.6/README.md) | [sase-249.1.6](sase-249.1.6.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-249.1.5][1] | See the dependent phase's scope boundary | 1 |
| read-by | [agent:sase-249.1.6][2] | Confirm the close | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.5/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.6/README.md

<!-- sase:referenced-by:end -->
