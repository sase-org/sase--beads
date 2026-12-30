# Bead: sase-28l — A shutdown can mark a joined ToolRun as stopped on request

[Bead Pages](../README.md) / sase-28l

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.land/README.md) · **Size:** small
**Created:** 2026-12-29 22:52:31 EST

## Description

\## Bug

- **Location:** `src/sase/tool/join_worker.py:execute_join_run (_request_owner_stop on any SIGTERM or SIGINT)`

Read from the code, not reproduced: start a monitor that joins a running ToolRun, then send its worker SIGTERM without a recorded stop request, as systemd does at shutdown. The worker asks the owner of the run to stop, so the run can settle with terminal_cause stop_requested although nobody asked. A fix can check stop_requested_at on the worker's own proc row first, as src/sase/procs/supervisor.py does.

After a restart the run reads as stopped by someone, not as lost. The monitor itself is not affected.

## Lineage

```mermaid
flowchart TD
    n0["sase-28l: A shutdown can mark a joined ToolRun as stopped on request [open]"]
```
