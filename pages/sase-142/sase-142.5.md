# Bead: sase-142.5 — Make the Agents-tab row insert reachable for real arrivals and close sase-13i.4

[Bead Pages](../README.md) / [sase-142](README.md) / sase-142.5

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-142.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-142.land.md) · **Assignee:** `sase-142.5.land`
**Created:** 2026-09-20 17:09:26 EDT
**Plan:** [202609/reachable\_row\_insert.md](https://github.com/sase-org/sase--plans/blob/main/202609/reachable_row_insert.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/reachable_row_insert.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/reachable_row_insert.md

<!-- sase:links:end -->

## Description

A real agent node arriving in the @epic tribe panel on athena records display_row_insert, not display_panel_rebuild, and an apply that changes no rendered row in a panel repaints nothing in that panel. Both claims are proved by the existing frame-level harness extended to the row shapes real arrivals actually have, and re-proved by a landed-SHA soak on athena with deliberately created nodes, which closes sase-13i.4.

## Notes

[2026-09-22T16:39:23Z · sase-165.land] DISCOVERED ISSUE: tests/ace/tui/test_epic_panel_arrival_frames.py::test_a_removal_that_collapses_a_panel_settles_the_column_in_frame (added by 8464f4bcb, sase-142.5.3) fails deterministically at master 8d1779a3e (2026-09-22) with StopIteration in _panel(after, DEFAULT_WIDGET_ID) at line ~313/405: the @default panel no longer exists after the removal window. Bisected: passes (56/56) at 2bf6f3d87^ and fails at 2bf6f3d87 'fix(ace): retire emptied Agents-tab tribe panels whatever way their nodes leave' (no SASE_BEAD), which now retires the emptied panel instead of collapsing it. Integration decision for this epic: update the test/harness to the retire semantics or reconcile the two behaviors. Found by the sase-165 land agent from sase-165.4/.6 PROPOSED FOLLOW-UP notes.

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1fj--code][1] | Check whether an active Agents-tab epic owns the reproduced focus-test fixture failure | 1 |
| read-by | [agent:research.5e.cld][2] | Check if new-agent arrival insert epic owns the stale-roster bug I observed | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1fj.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5e.cld/README.md

<!-- sase:referenced-by:end -->
