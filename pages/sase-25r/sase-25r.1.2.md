# Bead: sase-25r.1.2 — Show the link in SASE and settle every close correctly

[Bead Pages](../README.md) / [sase-25r.1](sase-25r.1.md) / sase-25r.1.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-25r.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-25r.plan.md) · **Assignee:** `sase-25r.1.2` · **Size:** medium
**Created:** 2026-12-27 12:28:40 EST
**Plan:** [202612/attach\_existing\_bead.md](https://github.com/sase-org/sase--plans/blob/main/202612/attach_existing_bead.md)

## Description

surfaces: pass works_on through sase, show runs on the bead and the bead on the run in the CLI, TUI and bead pages, fix the four places that ignore a second closed bead, move the core pin, and update the docs.

## Notes

[2026-12-27T19:10:50Z · sase-25r.1.2] PROPOSED FOLLOW-UP: Answering an old stale-cleanup gate can cancel a bead that a run now works on — bead_stale_cleanup no longer offers blocked beads, but it reconciles hourly, and close_bead_stale_cleanup (src/sase/bead/_stale_cleanup_gate_actions.py) closes the selected beads without looking at them again. If a run attaches after the gate was offered and the gate is answered before the next pass, the bead is canceled as a person's cancel, which will also stop the run. A fix would leave out selected beads that have an open blocker, and say so.

## Dependencies

- **Depends on:** [sase-25r.1.1](sase-25r.1.1.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-25r.1.5](sase-25r.1.5.md) ◐ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-25r.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.2/README.md) | [sase-25r.1.2](sase-25r.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-25r.1.3][1] | Check sibling phase status and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.3/README.md

<!-- sase:referenced-by:end -->
