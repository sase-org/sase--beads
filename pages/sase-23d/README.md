# Bead: sase-23d — Statistics help PNG golden is stale after the Usage view description changed

[Bead Pages](../README.md) / sase-23d

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-c5.statistics\_pane\_rendering.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-c5.statistics_pane_rendering.0/README.md) · **Size:** small
**Created:** 2026-12-22 15:18:11 EST

## Description

The `config_center_statistics_help_120x40.png` golden is stale on master.

Root cause: 76402da3e1 (sase-232) reworded the Usage view description to
"Track subscription allowance windows, burn rates, low incidents, and resets."
The Statistics help modal lists every view description, so its Views panel changed
too, but that commit refreshed only the three `config_center_statistics_usage_*`
goldens.

Reproduce: `just fix-tui-screenshots --check -- tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_overview.py`

Evidence: 2428 of 1520532 pixels differ, all on the Usage description line. A clean
export of HEAD and a tree with an unrelated refactor render byte-identical images.

Fix: run the same command without `--check`, confirm that only the Usage line
changed, and commit the one golden.

---

\## CI failure

- **Node:** `tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_overview.py::test_config_center_statistics_help_png_snapshot`

Failed three out of three runs, including a clean export of HEAD, with the same 2428 changed pixels and a byte-identical render each time compared. The changed text comes from 76402da3e1.

## Lineage

```mermaid
flowchart TD
    n0["sase-23d: Statistics help PNG golden is stale after the Usage view description changed [open]"]
```
