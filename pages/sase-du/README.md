# Bead: sase-du — Restore stale ACE tests and PNG visual goldens

[Bead Pages](../README.md) / sase-du

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-1d.split\_file.src.sase.ace.tui.actions.artifacts.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-1d.split_file.src.sase.ace.tui.actions.artifacts.0/README.md)
**Created:** 2026-08-01 13:55:38 EDT · **Closed:** 2026-08-02 10:42:18 EDT

## Description

A full just test run during the Artifacts action-module split reported 24,990 passed, 313 failed, 7 skipped, and 1 collection error. Representative independent failures: test_admin_center_selection_resume.py imports removed helper _patch_store_loader; test_copy_as_palette_entrypoints.py assigns plans/chats as top-level Artifacts subtabs and raises KeyError now that they are nested under Files; and many PNG snapshots drift, including the isolated Commits timeline golden with 0.335343% materially changed pixels. Update stale test assumptions/imports, investigate or accept intentional visual changes, and restore a clean just test run.

## Lineage

```mermaid
flowchart TD
    n0["sase-du: Restore stale ACE tests and PNG visual goldens [closed]"]
```
