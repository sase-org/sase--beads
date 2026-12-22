# Bead: sase-22x — Agents BEAD lane can assemble the task-type registry on the UI thread for its Task Type chip

[Bead Pages](../README.md) / sase-22x

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.sase-229.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.land/README.md) · **Size:** small
**Created:** 2026-12-22 00:55:37 EST

## Description

Proposed by sase-229.3 (note #2); confirmed by reading the code. It predates the epic.

The Agents BEAD lane builds its Task Type chip and flag header while rendering. `_agent_bead_section.py` calls `task_type_presentation()`, which calls `get_task_type_registry()`. That is normally a memory lookup. After a config change the memo token no longer matches, so the next render can assemble the registry, including plugin discovery, on the UI thread.

Sections already avoid this: `_plan_free_bead_summary()` resolves them off-thread and stores them on `BeadSummary`.

Fix: resolve the chip's glyph, label and accent colour in the same place, store them on `BeadSummary`, and render from there.

---

\## Bug

- **Location:** `src/sase/ace/tui/widgets/prompt_panel/_agent_bead_section.py`

By code reading: edit the config while a task agent is selected; the next BEAD lane render misses the registry memo and calls assemble_task_type_registry().

## Lineage

```mermaid
flowchart TD
    n0["sase-22x: Agents BEAD lane can assemble the task-type registry on the UI thread for its Task Type chip [open]"]
```
