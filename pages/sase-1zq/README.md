# Bead: sase-1zq — Warmup GC test sees a pending sase-agents-fleet-refresh task under xdist load (distinct from sase-1v2)

[Bead Pages](../README.md) / sase-1zq

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1zk.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zk.land/README.md) · **Size:** large
**Created:** 2026-12-16 21:46:53 EST

## Description

\## Flake report

- **Test:** `tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads`
- **Repro:** `sase tool run check (loaded lane); isolated: .venv/bin/python -m pytest tests/ace/tui/test_refresh_warmup_gc.py`

Phase sase-1zk.3 ran `sase tool run check` (ToolRun 2414db8670425c554c3bff587407d68c, scoped lane
escalated under xdist load). It failed
`tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads`
with a different signature from sase-1v2:

    AssertionError: pump-free tasks still running: {<Task pending name='sase-agents-fleet-refresh'
    coro=<AgentFleetRefreshMixin._run_agents_fleet_refresh() running at
    src/sase/ace/tui/actions/agents/_fleet_refresh.py:139> ... pump_tasks.py:98]>}

sase-1v2 is a leaked `FinalizerInventoryWorkerResult`, caused by Textual's `active_worker` pin and
fixed in e5950cc8bd. This failure is instead an `asyncio` fleet-refresh task still pending when the
test asserts that pump-free tasks are drained. The isolated rerun passed. Phase sase-1zk.5's later
loaded proof (monitor khe8sb12b22h: 20 invocations at `-n 8 --dist=each`, 160 warmup executions)
did not reproduce it. Seen 1 time in 1 loaded lane, 0 times in about 160 loaded repeats, and it
passes serially.

## Lineage

```mermaid
flowchart TD
    n0["sase-1zq: Warmup GC test sees a pending sase-agents-fleet-refresh task under xdist load (distinct from sase-1v2) [open]"]
```
