# Bead: sase-1tt — Exact-artifact-delta prep still shallow-copies the full Agents roster instead of the affected closure

[Bead Pages](../README.md) / sase-1tt

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1t3.13.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1t3.13.1.land.md) · **Size:** large
**Created:** 2026-11-18 18:39:20 EST · **Closed:** 2026-11-27 10:08:47 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1t3.13.1][1] | Epic whose land agent found the share-back defects and is fixing them in a remediation tale; that tale changes the same _loading_graph share-back code |
| related | [bead:sase-1t3.13.1.4][2] | Phase that added the exact-delta shallow-copy fast path this task must bound |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1t3/sase-1t3.13.1.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1t3/sase-1t3.13.1.4.md

<!-- sase:links:end -->

## Description

Epic sase-1t3.13.1 (phase sase-1t3.13.1.4, commit 10922458c1) added an exact-artifact-delta
fast path. It replaced the deep `copy_agent_graph` detach with
`copy_agent_rows_delta_isolated`, then shares untouched rows back after the pipeline. The
retained objects are now delta-sized, but the transient copy still covers the full roster.
`own_exact_delta_snapshot_fast` (src/sase/ace/tui/actions/agents/_loading_graph.py)
shallow-copies every cached, capacity, and fleet row. It also detaches every mutable
container on every copy before the merge, slot, tree, and finalize pipeline runs.

The epic plan required the opposite for representative small deltas: "copying must scale
with the affected closure, not the full roster". Integration phase sase-1t3.13.1.5 measured
2- and 8-row deltas on 150- and 600-row graphs. Shallow Agent copies were 150/150/600/600,
while only 2/8/2/8 changed rows stayed new after share-back. The land agent's probe (Agent
has 317 dataclass fields) measured worker prep of about 37 ms at 165 rows and about 175 ms
at 660 rows for a 2- or 8-row delta. Pure-Python copy work on a worker thread still competes
with the event loop for the GIL. The copies also carry container/member reference cycles,
so each delta leaves cyclic garbage for the GC.

Root cause: the whole-roster passes write to rows the delta did not touch. These include
relationship normalization in _loading_compute_merge, runner-slot annotation
(refresh_runner_slot_context), named-proc carryover, clan/fold/fleet projection, and
finalize. That forces whole-roster isolation. Baseline phase sase-1t3.13.1.1 also showed
that a naive closure copy does not bound the cost, because clan `runtime_children` fans out
to every member through the shared memo.

Remediation needs a scoped normalizer. Classify the delta (EXACT_DELTA_RELATIONSHIP_KEYS
in _loading_compute_merge.py already documents the scalar-vs-structural boundary). Copy
only the rows a scalar delta's passes actually write, normalize only the owned affected
component, and splice it into a new roster sequence. Broad or structural deltas fall back
with an explicit trace reason. Audit every pass for in-place writes to unowned rows first.

Not caused by the epic: before the epic, every exact delta deep-copied the full roster,
which was about 16x more expensive. The epic reduced the cost but did not reach the plan's
target. The land agent recorded this miss rather than block the epic's closure.

---

\## Bug

- **Location:** `src/sase/ace/tui/actions/agents/_loading_graph.py::own_exact_delta_snapshot_fast`

Build 150- and 600-row normalized rosters (tests/_agents_tab_graph_isolation_helpers.normalize_agent_graph plus make_agent). Wrap them with incomplete_tier1_snapshot(load_state=delta_load_state()) and feed 2 or 8 status-changed incoming rows to prepare_loaded_agents_worker_boundary. Count copy_agent_rows_delta_isolated outputs: it is one copy per roster row (150/600), not per affected row.

Every exact artifact delta (the common running-agent refresh path) allocates and cycle-collects O(roster) Agent copies off-thread: about 175 ms of worker CPU at 660 rows. That contends for the GIL with the TUI event loop and adds heap churn the sase-1t3 heap-recovery work is trying to remove.

## Notes

[2026-11-27T15:08:47Z · 1h5] Backlog triage (2026-11-27), verified on master 6b58ad0fe2: Fixed by eed6ddb7af (scale artifact-delta prep with delta size) and 6d57fc60ce (bounded affected-graph prep via own_affected_apply_snapshot, wired first in _loading_compute.py prepare_loaded_agents_worker_boundary through try_scoped_worker_boundary); 5675607a8b dropped the complete-history requirement. tests/test_agents_tab_delta_integration.py::test_copy_counts_stay_bounded_as_roster_grows asserts equal, <=80 copies at 400 vs 880 rows.

## Lineage

```mermaid
flowchart TD
    n0["sase-1tt: Exact-artifact-delta prep still shallow-copies the full Agents roster instead of the affected closure [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1fj--code][1] | Check whether the exact artifact-delta task already covers this failing test node | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1fj.md

<!-- sase:referenced-by:end -->
