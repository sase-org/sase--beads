# Bead: sase-d4 — Deflake config detail scroll navigation under xdist

[Bead Pages](../README.md) / sase-d4

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-cc](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-cc/README.md)
**Created:** 2026-08-01 08:13:27 EDT · **Closed:** 2026-08-01 08:25:51 EDT

## Description

While verifying sase-cc, the 17-worker just test run timed out in tests/ace/tui/test_config_pane_widget_navigation.py::test_config_detail_ctrl_d_u_scrolls_without_stealing_focus waiting for #config-detail-scroll.max_scroll_y > 0. The same test passed immediately when rerun serially (1.30s), indicating an xdist/load-sensitive TUI timing flake. Make the detail-layout readiness wait deterministic without weakening the Ctrl-D/Ctrl-U focus and scroll assertions.

## Lineage

```mermaid
flowchart TD
    n0["sase-d4: Deflake config detail scroll navigation under xdist [closed]"]
```
