# Bead: sase-dq — Resolve Symvision unused public symbols

[Bead Pages](../README.md) / sase-dq

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-1c.split\_file.tests.ace.tui.test\_tasks\_pane.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-1c.split_file.tests.ace.tui.test_tasks_pane.0/README.md)
**Created:** 2026-08-01 12:59:39 EDT · **Closed:** 2026-08-02 10:35:10 EDT

## Description

The just check command fails in the Symvision lint stage because these public symbols are unused: BulkUnreadToggleResult in src/sase/ace/tui/actions/agents/_unread_state.py; PromptArtifactRecord and prune_prompt_artifact_pool in src/sase/core/prompt_artifact_staging.py; find_pending_task_triage in src/sase/bead/task_gate.py; and resolve_task_launch_cwd in src/sase/bead/task_launch.py. Formatting, Ruff, mypy, script lint, and changelog lint passed before this unrelated failure.

## Lineage

```mermaid
flowchart TD
    n0["sase-dq: Resolve Symvision unused public symbols [closed]"]
```
