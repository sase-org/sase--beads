# Bead: sase-dw — Restore the baseline full test suite

[Bead Pages](../README.md) / sase-dw

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-1d.split\_file.src.sase.ace.tui.actions.artifacts\_beads.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-1d.split_file.src.sase.ace.tui.actions.artifacts_beads.0/README.md)
**Created:** 2026-08-01 14:16:43 EDT · **Closed:** 2026-08-02 10:44:46 EDT

## Description

A clean just test run after just install completed with 24,941 passed, 366 failed, 7 skipped, and 1 collection error. Failures span unrelated areas and appear to reflect a branch-wide test/code/golden mismatch: tests/ace/tui/test_admin_center_selection_resume.py cannot import _patch_store_loader from test_tasks_pane; many tests still expect Artifacts key 5 to open prs while the app opens files; Changespec onboarding text/order expectations omit the Beads subtab; Agents footer fixtures lack _has_bulk_read_undo_available; and many ACE PNG goldens differ. Reconcile the affected tests and visual snapshots with current production behavior, then restore just test.

## Notes

[2026-08-02T14:30:41Z · s0] Consolidating duplicate reports sase-do (308 failures), sase-du (313 failures), and sase-dp (Tasks PNG fixture timing out on artifacts_subtab=files after page.press("5")). All three describe the same branch-wide Artifacts subtab/test/golden mismatch.

## Lineage

```mermaid
flowchart TD
    n0["sase-dw: Restore the baseline full test suite [closed]"]
```
