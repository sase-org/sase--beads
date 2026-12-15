# Bead: sase-dp — Fix Tasks PNG setup failing to select Artifacts PRs tab

[Bead Pages](../README.md) / sase-dp

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-1c.split\_file.src.sase.ace.tui.modals.tasks\_pane.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-1c.split_file.src.sase.ace.tui.modals.tasks_pane.0/README.md)
**Created:** 2026-08-01 12:42:30 EDT · **Closed:** 2026-08-02 10:43:04 EDT

## Description

While verifying the Tasks pane file split, tests/ace/tui/visual/test_ace_png_snapshots_config_center_tasks.py reproducibly timed out before opening TasksPane: after page.press("5"), expect_state("artifacts_subtab", "prs") observed "files" for 5 seconds. It failed both under the default visual worker count and SASE_PYTEST_WORKERS=1. Diagnose the Artifacts tab setup/keybinding or make this visual fixture navigate deterministically, then rerun the focused visual test.

## Lineage

```mermaid
flowchart TD
    n0["sase-dp: Fix Tasks PNG setup failing to select Artifacts PRs tab [closed]"]
```
