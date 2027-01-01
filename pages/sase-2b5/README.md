# Bead: sase-2b5 — Clearing the priority of a queued agent is undone by the next queue poll

[Bead Pages](../README.md) / sase-2b5

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-2a0.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.1.land/README.md) · **Size:** small
**Created:** 2027-01-01 15:50:13 EST

## Description

Proposed by phase bead `sase-2a0.1.2` (note #1); reproduced and filed by the `sase-2a0.1` land agent on master 7590e75557. It predates that epic.

Root cause: `marker_priority_state` in `src/sase/axe/run_agent_wait_slot_state.py` treats a saved `wait_priority_explicit: false` the same as "nobody edited it", so it falls back to the priority of the prompt or of a `%queue(..., role=...)` line. The next poll then writes the old priority back.

Fix direction: `sase-25u` was the same fault for capacity, fixed in d88eac3e81 with a mark of its own (`queue_capacity_cleared`). A poll writes the same false flag as an edit does, so priority needs its own mark too. Cover it with a test that polls more than once after the clear, as `tests/test_queue_role_lines_edits.py` does for capacity.

---

\## Bug

- **Location:** `src/sase/axe/run_agent_wait_slot_state.py:marker_priority_state`

marker_priority_state({"slot_requested_at": "x", "wait_priority_explicit": False}, 20) returns (20, True). It should return the default priority and False, because the edit removed the 20 that the prompt asked for.

A person who clears the priority of a queued agent sees it keep its old place in the queue.

## Lineage

```mermaid
flowchart TD
    n0["sase-2b5: Clearing the priority of a queued agent is undone by the next queue poll [open]"]
```
