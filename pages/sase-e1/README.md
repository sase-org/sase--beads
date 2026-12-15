# Bead: sase-e1 — Stabilize TaskMirror detached-count test under suite load

[Bead Pages](../README.md) / sase-e1

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +1 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-1e.split\_file.src.sase.agents\_sync.prompt\_archive.publish.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-1e.split_file.src.sase.agents_sync.prompt_archive.publish.0/README.md) · **Size:** small
**Created:** 2026-08-02 07:09:10 EDT · **Closed:** 2026-08-05 14:59:54 EDT

## Previously Closed

> ↺ Closed 2026-08-02T15:47:51Z · canceled
>
> Let this slide for now.
>
> Reopened 2026-08-03T16:30:00Z by a +1 from @t0

## Description

In the 13-worker just test run on 2026-08-02, tests/ace/tui/test_task_mirror.py::test_mirror_counts_global_detached_and_this_sessions_command_tasks failed after 17.69s because TaskMirror._refresh_detached_count() had not invoked on_detached_count (counts was [] instead of [2]). The test passed alone immediately afterward in 0.05s. Diagnose and remove the suite-load timing dependency so the callback assertion is deterministic under xdist.

## +1 Evidence

> **+1** by `t0` · 2026-08-03 12:30:00 EDT
>
> Independent recurrence during unrelated epic-launch sync-lock implementation on 2026-08-03: full just check failed tests/ace/tui/test_task_mirror.py::test_mirror_counts_global_detached_and_this_sessions_command_tasks after 25,825 passes / 7 skips, while the exact node passed immediately afterward in isolation with .venv/bin/pytest -vv (1 passed in 0.76s). This matches the existing suite-load timing signature.

## Lineage

```mermaid
flowchart TD
    n0["sase-e1: Stabilize TaskMirror detached-count test under suite load [closed]"]
```
