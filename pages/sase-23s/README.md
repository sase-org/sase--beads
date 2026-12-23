# Bead: sase-23s — Usage Overview j/k can select a provider below the fold without scrolling to it

[Bead Pages](../README.md) / sase-23s

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-23k.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 05:49:48 EST

## Description

In Admin Center → Statistics → Usage, `j` / `k` can select a provider that is not on screen. The body does not scroll to it, so the selection marker disappears.

Root cause: `_move_usage_row` in `src/sase/ace/tui/modals/statistics_pane_actions_footprint.py` changes `_usage_selected_provider` and calls `_paint_current_view()`. Nothing scrolls `#statistics-body-scroll`. The Overview is one `Static` body, so there is no child widget to call `scroll_visible` on.

Suggested fix: after the repaint, find the first and last line that carry the selected `usage_provider` metadata and scroll just far enough to show them. Do the same for `usage_window` when `j` / `k` moves through the Drilldown's Windows table. Keep the scroll restore on `Backspace`.

Proposed by the plan of epic sase-23k.1 (plan:202612/usage_trend_forecast.md, "Out of scope"), which asked its land agent to file this if it still bothered. The gap predates that epic: it came with the Usage view in ecc5a0d152.

---

\## Bug

- **Location:** `src/sase/ace/tui/modals/statistics_pane_actions_footprint.py (_move_usage_row)`

Open a 120x40 `sase tui`, press `#`, `6`, then `'`, type `usage`, and press Enter. With five providers listed, press `j` until the last one is selected. Seen live on 2026-12-23 at 45b09b890e: grok was cut off at the bottom edge, muse was selected below it, and no `▸` marker was visible anywhere on the page.


Keyboard users lose sight of the selection and cannot tell which provider Enter will open.

## Lineage

```mermaid
flowchart TD
    n0["sase-23s: Usage Overview j/k can select a provider below the fold without scrolling to it [open]"]
```
