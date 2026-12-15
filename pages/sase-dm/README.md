# Bead: sase-dm — Fix private Symvision import in bead plan links

[Bead Pages](../README.md) / sase-dm

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-1c.split\_file.src.sase.ace.tui.modals.logs\_pane.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-1c.split_file.src.sase.ace.tui.modals.logs_pane.0/README.md)
**Created:** 2026-08-01 12:17:15 EDT · **Closed:** 2026-08-02 10:36:20 EDT

## Description

The required just check for the Logs pane module split exposed an unrelated existing Symvision failure: _hierarchical_id_key is defined privately in src/sase/ace/tui/widgets/artifacts/bead_plan_links.py but imported by another production module. Make the cross-module API public or stop importing it, then verify with just _lint-symvision and just check.

## Lineage

```mermaid
flowchart TD
    n0["sase-dm: Fix private Symvision import in bead plan links [closed]"]
```
