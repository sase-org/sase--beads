# Bead: sase-ui — Agents metadata-search PNG test imports removed \_zoom\_agent helper

[Bead Pages](../README.md) / sase-ui

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-ud.2--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-ud.2.md) · **Size:** small
**Created:** 2026-08-26 15:27:28 EDT · **Closed:** 2026-08-27 09:39:31 EDT

## Description

While verifying sase-ud.2, just check-full failed collection for tests/ace/tui/visual/test_ace_png_snapshots_agents_metadata_search.py. Focused collect-only still fails because the test imports _zoom_agent from test_ace_png_snapshots_agents_zoom.py, but that module now imports the public zoom_agent fixture helper from _ace_agents_png_snapshot_zoom_fixtures and no longer defines _zoom_agent.

---

\## Bug

- **Location:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_metadata_search.py`

uv run pytest tests/ace/tui/visual/test_ace_png_snapshots_agents_metadata_search.py --collect-only -q

The stale import aborts visual test collection and also causes tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection to fail when pytest -m contract --collect-only reaches the visual module.

## Notes

[2026-08-27T13:39:31Z · 0eq] Stale-bead sweep 2026-08-27 (project owner asked for a review of every open task bead in sase and bob-cli). Verified at master eaf4ea891 in workspace sase_15 after just install. Duplicate of sase-ue, closed in the same sweep. tests/ace/tui/visual/test_ace_png_snapshots_agents_metadata_search.py:19 imports zoom_agent from tests.ace.tui.visual._ace_agents_png_snapshot_zoom_fixtures; no _zoom_agent reference survives anywhere under tests/.

## Lineage

```mermaid
flowchart TD
    n0["sase-ui: Agents metadata-search PNG test imports removed _zoom_agent helper [closed]"]
```
