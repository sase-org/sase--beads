# Bead: sase-23t — Usage Drilldown Windows table wraps long window names over many lines at narrow widths

[Bead Pages](../README.md) / sase-23t

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-23k.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 05:50:08 EST

## Description

At narrow widths the Drilldown's Windows table gives the `Window` column about four cells, so a long window name wraps over five to eight lines. For agy at 56 columns, four windows take 28 lines. The table sits between the chart and the Periods panel, so it pushes Periods off the page.

Root cause: `_windows_table` in `src/sase/stats/render/usage_drilldown.py` adds the `Window` column without `no_wrap` or a minimum width, while the numeric columns are `no_wrap` and keep their full width.

Suggested fix: keep each name on one line that ends in `…`, and give the name more room when the page is narrow, for example by dropping `Samples` and `Resets` first. The Overview already shortens names this way (`_fitted` in `usage_overview.py`).

Proposed by phase sase-23k.1.3 (note 2) and filed by the sase-23k.1 land agent. It predates that epic, which only moved the table and corrected its Samples value.

---

\## Bug

- **Location:** `src/sase/stats/render/usage_drilldown.py (_windows_table)`

COLUMNS=56 sase stats usage -p agy

In narrow terminals and panes the table hides the Periods panel and is hard to read.

## Lineage

```mermaid
flowchart TD
    n0["sase-23t: Usage Drilldown Windows table wraps long window names over many lines at narrow widths [open]"]
```
