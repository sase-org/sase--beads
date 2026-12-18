# Bead: sase-20c — Staged monitor tests inherit SASE\_TOOL\_BYPASS and lose verify ToolRun reservations

[Bead Pages](../README.md) / sase-20c

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-205.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-205.land/README.md) · **Size:** small
**Created:** 2026-12-18 13:32:19 EST

## Description

tests/monitor/_start_stage.py sandbox_home does not clear SASE_TOOL_BYPASS. With it exported, src/sase/monitor/tool_wrap.py:208 intentionally returns raw argv, so start_prepare has no reservation and staged.record.tool_run_id is None. Clear this ambient variable in the shared staged-monitor test fixture, following test_monitor_tool_handoff.py. Keep the production bypass and explicit bypass tests intact. Exercise adoption, cleanup, prepared, and recovery with the outer variable set and unset. The symptom resembles sase-1bi but that report concerns later reads through the scan wire.

---

\## CI failure

- **Node:** `tests/monitor/test_monitor_start_stage_adopt.py::test_tool_run_id_is_stable_from_stage_to_launch`

Run SASE_TOOL_BYPASS=probe .venv/bin/python -m pytest -q tests/monitor/test_monitor_start_stage_adopt.py::test_tool_run_id_is_stable_from_stage_to_launch. Line 398 fails with assert None by the documented bypass branch. All 39 staged tests passed without that variable on the same checkout.

## Lineage

```mermaid
flowchart TD
    n0["sase-20c: Staged monitor tests inherit SASE_TOOL_BYPASS and lose verify ToolRun reservations [open]"]
```
