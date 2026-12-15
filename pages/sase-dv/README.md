# Bead: sase-dv — Resolve baseline Symvision unused-public failures

[Bead Pages](../README.md) / sase-dv

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-1d.split\_file.src.sase.ace.tui.actions.artifacts\_beads.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-1d.split_file.src.sase.ace.tui.actions.artifacts_beads.0/README.md)
**Created:** 2026-08-01 14:11:05 EDT · **Closed:** 2026-08-02 10:34:14 EDT

## Description

Running just check while splitting the Artifacts Beads action module exposed seven unrelated Symvision unused-public failures: BulkUnreadToggleResult in ace/tui/actions/agents/_unread_state.py; PreparedPromptArchive, clean_prompt_archive_worktree, and commit_prompt_archive_if_dirty in agents_sync/prompt_archive/publish.py; find_pending_task_triage in bead/task_gate.py; prune_prompt_artifact_pool in core/prompt_artifact_staging.py; and resolve_task_launch_cwd in bead/task_launch.py. Determine whether each symbol should be made private, deleted, or given a real production consumer, then restore a clean just _lint-symvision run.

## Lineage

```mermaid
flowchart TD
    n0["sase-dv: Resolve baseline Symvision unused-public failures [closed]"]
```
