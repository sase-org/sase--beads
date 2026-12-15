# Bead: sase-1dz — Crowded 80x24 top bar hides the active Artifacts tab label

[Bead Pages](../README.md) / sase-1dz

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0uw](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0uw.md) · **Size:** small
**Created:** 2026-10-01 13:30:08 EDT

## Description

\## Bug

- **Location:** `ACE top-bar usage rendering at narrow widths (top_bar_usage_attention_80x24)`

Capture tests/ace/tui/visual/test_ace_png_snapshots_provider_usage_indicator.py::test_top_bar_usage_attention_narrow_png_snapshot and inspect the 80x24 frame: the active Artifacts tab label is gone.

Narrow-bar users lose the active-tab affordance; golden currently locks in the degraded frame.

## Lineage

```mermaid
flowchart TD
    n0["sase-1dz: Crowded 80x24 top bar hides the active Artifacts tab label [ready]"]
```
