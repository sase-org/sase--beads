# Bead: sase-25r.1.2 — Show the link in SASE and settle every close correctly

[Bead Pages](../README.md) / [sase-25r.1](sase-25r.1.md) / sase-25r.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-25r.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-25r.plan.md) · **Assignee:** `sase-25r.1.2` · **Size:** medium
**Created:** 2026-12-27 12:28:40 EST · **Closed:** 2026-12-27 16:10:30 EST
**Plan:** [202612/attach\_existing\_bead.md](https://github.com/sase-org/sase--plans/blob/main/202612/attach_existing_bead.md)

## Description

surfaces: pass works_on through sase, show runs on the bead and the bead on the run in the CLI, TUI and bead pages, fix the four places that ignore a second closed bead, move the core pin, and update the docs.

## Notes

[2026-12-27T19:10:50Z · sase-25r.1.2] PROPOSED FOLLOW-UP: Answering an old stale-cleanup gate can cancel a bead that a run now works on — bead_stale_cleanup no longer offers blocked beads, but it reconciles hourly, and close_bead_stale_cleanup (src/sase/bead/_stale_cleanup_gate_actions.py) closes the selected beads without looking at them again. If a run attaches after the gate was offered and the gate is answered before the next pass, the bead is canceled as a person's cancel, which will also stop the run. A fix would leave out selected beads that have an open blocker, and say so.

[2026-12-27T21:10:30Z · sase-25r.1.2] Core pin moved to 37a8d4d9. BeadProject.create takes works_on=BeadWorksOn(bead_id, close) and raises IncompatibleBeadCreateBindingError before any write when the core cannot store it; bead_mutation_facade.bead_create_supports_works_on() is the probe for sase-bob, and bead_read_facade.delivered_by(close_reason) names the run that closed a bead. bead/runs.py finds a bead's runs, and the CLI, JSON, TUI detail pane, preview card and bead pages all use it: RUNS on the bead, a For line on the run. JSON adds issue.works_on, plus top-level works_on (with delivered) and runs, each omitted when empty; depends_on still lists runs. Pages show a run's ID and state only, not its title or return. All four places are fixed: a TUI close settles the gate of every task it closed, commit messages say 'close <run>, delivering <bead>', publishing or refreshing a run's pages also refreshes the named bead's page, and the stale sweep offers only unblocked beads. sase bead close prints a Delivered row, which the host's 'Closed assigned bead' line reads. sase doctor warns about a run whose bead is gone. Docs and decisions:run-links-to-its-bead added. Verified: sase tool run check 939f378b5736e14c281aa8a3894addfd exit 0, including the full test suite; 13 existing bead screenshots unchanged, one added for runs.

## Dependencies

- **Depends on:** [sase-25r.1.1](sase-25r.1.1.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-25r.1.5](sase-25r.1.5.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-25r.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.2/README.md) | [sase-25r.1.2](sase-25r.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`39396f2`](https://github.com/sase-org/sase/commit/39396f25012bcf69c744453f03f0a0585413836c) | feat(bead): show runs on the bead they work on, and settle every delivered bead | [sase-25r.1.2](sase-25r.1.2.md) | 2026-12-27 16:12:39 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-25r.1.2][1] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-25r.1.3][2] | Check sibling phase status and notes | 1 |
| read-by | [agent:sase-25r.1.7][3] | See sibling phase scope/notes for the cards phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.7/README.md

<!-- sase:referenced-by:end -->
