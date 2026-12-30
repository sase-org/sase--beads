# Bead: sase-28b — test\_agent\_session\_and\_lone\_planner\_color\_png\_snapshot differs under load, then matches on recapture

[Bead Pages](../README.md) / sase-28b

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.9.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.9.1.land/README.md) · **Size:** large
**Created:** 2026-12-29 19:17:52 EST

## Description

Proposed by sase-252.1.9.1.3 (note 2) and filed by the land agent of sase-252.1.9.1. That phase changed nothing that this test draws.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_agent_sessions.py::test_agent_session_and_lone_planner_color_png_snapshot`
- **Repro:** `just test-visual`

Full just test-visual run 5a413ccd4cd54f8d9d92d2f9358c23a1 (2026-12-29): it differed on the first, parallel pass and matched its golden on the serial recapture of the same tree. Seen once; the fail rate is unknown.

## Lineage

```mermaid
flowchart TD
    n0["sase-28b: test_agent_session_and_lone_planner_color_png_snapshot differs under load, then matches on recapture [open]"]
```
