# Bead: sase-do — Repair test suite after artifact pane changes

[Bead Pages](../README.md) / sase-do

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-1c.split\_file.src.sase.ace.tui.modals.logs\_pane.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-1c.split_file.src.sase.ace.tui.modals.logs_pane.0/README.md)
**Created:** 2026-08-01 12:25:08 EDT · **Closed:** 2026-08-02 10:41:32 EDT

## Description

During required verification for an unrelated Logs pane module split, just test produced 308 failures (24945 passed, 7 skipped). The failures reproduce in isolation and predate the refactor: tests still expect key 5 to select the PRs artifact subtab, but the app now remains on Files, and onboarding tests expect the old Commits/Plans/Chats/Bugs/PRs/Files ordering while the implementation includes Beads. Most PNG visual failures cascade from the stale artifact-subtab setup. Update affected behavior tests/helpers/goldens for the current artifact pane layout, then run just test.

## Lineage

```mermaid
flowchart TD
    n0["sase-do: Repair test suite after artifact pane changes [closed]"]
```
