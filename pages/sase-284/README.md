# Bead: sase-284 — test\_config\_center\_statistics\_footprint\_area\_narrow\_png\_snapshot captures two different scroll positions

[Bead Pages](../README.md) / sase-284

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-27e--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-27e.md) · **Size:** medium
**Created:** 2026-12-29 17:52:34 EST

## Description

The Statistics Footprint narrow view (90x30, light) settles at one of two scroll offsets: at the feature detail panel (the committed golden) or higher, at the feature list. The likely cause is a missing wait for the scroll to settle, but that is not confirmed.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_footprint.py::test_config_center_statistics_footprint_area_narrow_png_snapshot`
- **Repro:** `pytest -m visual -k narrow tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_footprint.py`

2026-12-29 on athena: 1 pass on clean 095228b070; with a golden captured at the other offset, 1 pass and 1 fail in two back-to-back serial runs. The full run (16 workers) captured the other offset. Load average was about 30.

## Lineage

```mermaid
flowchart TD
    n0["sase-284: test_config_center_statistics_footprint_area_narrow_png_snapshot captures two different scroll positions [open]"]
```
