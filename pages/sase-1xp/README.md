# Bead: sase-1xp — A lost monitor does not block a replacement start, although the docstring says it does

[Bead Pages](../README.md) / sase-1xp

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xe.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xe.land.md) · **Size:** small
**Created:** 2026-12-12 20:57:17 EST

## Description

\## Bug

- **Location:** `src/sase/monitor/store_lane.py::monitor_blocking_start_for_lane; sase-core staged_handoff/monitor_lifecycle.rs`

The docstring says pre-reboot monitors reconcile to lost and block replacement because the effect of the command is unknown. The core rule treats lost as terminal and returns blocks_lane_start=false, so the start proceeds.

A command with an unknown outcome can be started again without a warning. Decide whether lost should block, then fix either the core rule or the docstring.

## Lineage

```mermaid
flowchart TD
    n0["sase-1xp: A lost monitor does not block a replacement start, although the docstring says it does [ready]"]
```
