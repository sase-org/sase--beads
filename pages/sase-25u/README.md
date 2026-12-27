# Bead: sase-25u — Clearing the capacity of a queued agent is undone by the next queue poll

[Bead Pages](../README.md) / sase-25u

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.5.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.land/README.md) · **Size:** small
**Created:** 2026-12-27 12:22:16 EST

## Description

Proposed by phase bead `sase-252.1.5.1.2` (note #1); filed by the `sase-252.1.5.1` land agent, who reproduced the fallback by calling the function on master 78c111a1bf. It predates that epic and needs no reboot.

Clearing the capacity of an agent that waits in the runner queue writes `queue_capacity_explicit=false` and removes `queue_capacity` from `waiting.json`. On the next poll, `marker_runner_condition_state` (`src/sase/axe/run_agent_wait_slot_state.py`) finds no explicit value in the marker and falls back to the `%queue` capacity of the launch. The runner then writes the old limit back.

`5c58809732` fixed the same fault for an edit from a number to a multiplier. Clearing is the case that is left.

Fix direction: a marker that says `queue_capacity_explicit: false` is an edit, so it should win over the launch directive. An absent key still means that nobody edited anything.

---

\## Bug

- **Location:** `src/sase/axe/run_agent_wait_slot_state.py:marker_runner_condition_state`

marker_runner_condition_state({'slot_requested_at': 'x', 'queue_capacity_explicit': False}, 3) returns (3, True). It should return (None, False), because the edit removed the limit of 3 that the prompt asked for.

A person who lifts the limit of a queued agent sees the agent stay queued under the old limit.

## Lineage

```mermaid
flowchart TD
    n0["sase-25u: Clearing the capacity of a queued agent is undone by the next queue poll [open]"]
```
