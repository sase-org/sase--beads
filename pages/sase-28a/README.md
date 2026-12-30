# Bead: sase-28a — Agents tab leaves the detail panels about 8 columns on an 80-column terminal

[Bead Pages](../README.md) / sase-28a

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.9.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.9.1.land/README.md) · **Size:** small
**Created:** 2026-12-29 19:17:41 EST

## Description

On an 80-column terminal the Agents tab gives nearly all of its width to the agent list. The Agent Turn and Main panels keep about 8 columns, so their titles are cut to "AG…" and "MA…" and their text wraps one character per line.

Root cause: `agent_list_column_width` in `src/sase/ace/tui/_app_layout.py` clamps the list only between MIN_AGENT_LIST_WIDTH (60) and MAX_AGENT_LIST_WIDTH (130). It never looks at the width of the terminal. Its neighbor `services_sidebar_width` does, and reserves BGCMD_LIST_RESERVED_FOR_DASHBOARD columns.

Proposed by sase-252.1.9.1.2 (note 1) and confirmed by the land agent of sase-252.1.9.1 in the golden `reboot_paused_80x24.png`. The epic did not cause it: that function is older, and the restart line itself fits.

Suggested fix: reserve a readable width for the detail panels on narrow terminals, as the Services sidebar does. MIN_AGENT_LIST_WIDTH alone leaves only 20 of 80 columns, so it has to give way too. Check the separate list and rail layouts, and update the 80-column goldens.

---

\## Bug

- **Location:** `src/sase/ace/tui/_app_layout.py (agent_list_column_width)`

Open sase tui -t agents in an 80x24 terminal with a few agents, or look at tests/ace/tui/visual/snapshots/png/reboot_paused_80x24.png.

Nobody can read an agent's prompt or reply next to the list on a narrow terminal.

## Lineage

```mermaid
flowchart TD
    n0["sase-28a: Agents tab leaves the detail panels about 8 columns on an 80-column terminal [open]"]
```
