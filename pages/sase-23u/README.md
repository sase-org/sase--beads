# Bead: sase-23u — Cover the lower half of the Usage Drilldown with a PNG golden

[Bead Pages](../README.md) / sase-23u

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-23k.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 05:50:21 EST

## Description

`config_center_statistics_usage_drilldown_120x40` captures only the first 40 rows of the Usage Drilldown. The burn strip, the time axis, the Windows table, and the Periods bars are below the fold, so no pixel test covers them.

Suggested fix: in `tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py`, capture the same page at about 120x64, or add a second capture that is scrolled down. `AcePage` already takes `size=`, as the 90x30 cold-start test shows. Check it under `TZ=UTC` as well as local time.

Proposed by phase sase-23k.1.6 (note 1) and filed by the sase-23k.1 land agent. Unit tests in `tests/stats/test_render_usage_drilldown.py` cover these parts today. The land agent also compared a live 120x60 capture with the approved mock-up, and it matched.

---

\## Feature proposal

A taller or scrolled Drilldown golden that shows the burn strip, axis, Windows table, and Periods bars.

The 40-row golden predates epic sase-23k.1, whose plan asked only to refresh it. Unit tests and live captures already verified the new parts.

## Lineage

```mermaid
flowchart TD
    n0["sase-23u: Cover the lower half of the Usage Drilldown with a PNG golden [open]"]
```
