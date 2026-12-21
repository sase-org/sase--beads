# Bead: sase-22c — Agents refresh Phase 3: demote inotify, retire the pulse bridge, add the writer-audit invariant once the rr witness reads zero

[Bead Pages](../README.md) / sase-22c

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-21z.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.land/README.md) · **Size:** large
**Created:** 2026-12-21 16:25:01 EST

## Description

\## Feature proposal

The "Phase 3 simplification" deferred by the sase-21z plan
(`plan:202612/agents_tab_auto_refresh.md`, "Follow-ups" item 1, plus item 7). **Gate:**
start only once `refresh.manual_fixed` witness data (`jq -c
'select(.event=="refresh.manual_fixed")' ~/.sase/logs/tui_agent_loads.jsonl`, see
`docs/contribute/perf-runbook.md`) shows `rr` fixing about 0 rows a day for at least a week
after the user restarts the TUI on the sase-21z code.

Scope once the gate holds:
- Demote inotify to a latency nudge (a handful of static watches) now that the index
  change cursor (`src/sase/core/agent_artifact_index_cursor.py`, sase-core `changes_since`)
  carries correctness.
- Retire the pulse bridge (`bridge_project_pulse_to_delta` in
  `src/sase/ace/tui/actions/event_refresh/_auto_refresh_self_heal.py`), the watcher marker
  allowlist upkeep, and possibly the 1 s in-flight poll.
- Add a writer-audit invariant test: every marker mutation outside the TUI must call
  `update_agent_artifact_index_for_marker_mutation`.
- Close the 45-69 s gap between run-dir creation and the first marker write by indexing a
  STARTING row when the dir is created.
- Only if the benches and witness show zero remaining misses, consider stretching the
  300 s sanity floor (report question Q6).

Must keep R3 from the plan: quiet ticks do O(1) stats with zero loads and zero SQLite
queries; never schedule a Tier-1 load.


The sase-21z plan explicitly places Phase 3 outside the epic because it is gated on a week or
more of post-restart witness data that cannot exist until after the epic lands and the user
restarts the TUI (R7).

## Lineage

```mermaid
flowchart TD
    n0["sase-22c: Agents refresh Phase 3: demote inotify, retire the pulse bridge, add the writer-audit invariant once the rr witness reads zero [open]"]
```
