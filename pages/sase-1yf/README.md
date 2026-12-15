# Bead: sase-1yf — test\_agent\_session\_conversation\_monitor\_phase\_png\_snapshot fails: 'MONITOR TURN' is not on the page

[Bead Pages](../README.md) / sase-1yf

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xx.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xx.land.md) · **Size:** large
**Created:** 2026-12-14 09:59:47 EST

## Description

Proposed by sase-1xx.8 note #1 (epic sase-1xx). The land agent reproduced it on 370040eb26 and on the pre-epic commit c341e1a305, so the epic did not cause it.

The page shows 'MONITOR' but not the block heading 'MONITOR TURN' from `_agent_monitor_section.py`. Either the reply card no longer lands on the monitor block, or the heading no longer renders there.

---

\## CI failure

- **Node:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_agent_session_panel_monitor.py::test_agent_session_conversation_monitor_phase_png_snapshot`

It failed on all three attempts of each run, on two different commits.

## Lineage

```mermaid
flowchart TD
    n0["sase-1yf: test_agent_session_conversation_monitor_phase_png_snapshot fails: 'MONITOR TURN' is not on the page [ready]"]
```
