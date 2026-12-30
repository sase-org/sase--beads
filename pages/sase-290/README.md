# Bead: sase-290 — A finished tool run is recorded as lost when the ToolRun store is busy for 250 ms at the end

[Bead Pages](../README.md) / sase-290

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-260.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.land/README.md) · **Size:** small
**Created:** 2026-12-30 08:06:00 EST

## Description

\## Bug

- **Location:** `src/sase/tool/executor_recording.py:finish_tool_run`

1. Start a foreground `sase tool run check`.
2. Hold a write lock on the ToolRun store for longer than 250 ms at the moment the child exits.
3. The child's exit code is passed on correctly, but `sase tool show RUN` later says `STATE lost`, `CAUSE wrapper_lost`, "runner exited without settling".

Seen once for real: sase-core ToolRun 1ac9a4977bdf7ee435004d10f4d00d57 exited 0 after 534 s, and its retained logs show every test passing. The worker saw SQLite extended code 5 (busy) at the end. The ledger still shows the run as lost, with no exit code and no duration.

**Root cause, read from the code at 99d54c224b.** `finish_tool_run` calls `tool_run_finish(payload)` once, without a `busy_timeout_ms`, so it gets the core default of 250 ms (`TOOL_RUN_DEFAULT_BUSY_TIMEOUT`). Any exception falls through to `_already_settled`, which reads the still-running row and returns False. Nothing tries again, and the next reconcile finds a dead wrapper.

**Suggested fix.** Retry only the busy error for a few seconds, or pass a larger `busy_timeout_ms` for this one call. The child has already exited, so a short wait is safe. Triage in `src/sase/tool/executor_triage.py` already passes its own deadline.


A passed check has no recorded verdict. The agent has to prove the result from raw logs or run a check again, which took 9 minutes plus a 34 minute wait for a slot in this case. Triage also loses the run as evidence.

## Lineage

```mermaid
flowchart TD
    n0["sase-290: A finished tool run is recorded as lost when the ToolRun store is busy for 250 ms at the end [open]"]
```
