# Bead: sase-ds — Resolve Symvision unused public-symbol failures

[Bead Pages](../README.md) / sase-ds

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-1d.split\_file.src.sase.ace.tui.actions.artifacts.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-1d.split_file.src.sase.ace.tui.actions.artifacts.0/README.md)
**Created:** 2026-08-01 13:41:25 EDT · **Closed:** 2026-08-02 10:34:41 EDT

## Description

Running just check while splitting the Artifacts TUI action module failed at lint (symvision) on seven unrelated existing public symbols: BulkUnreadToggleResult; PreparedPromptArchive; clean_prompt_archive_worktree; commit_prompt_archive_if_dirty; find_pending_task_triage; prune_prompt_artifact_pool; and resolve_task_launch_cwd. Determine whether each should be private, deleted, used, or explicitly exempted, then restore a clean Symvision check.

## Notes

[2026-08-02T14:30:16Z · s0] Consolidating duplicate sase-dv, which reported the identical seven-symbol Symvision unused-public finding from the toobig-1d artifacts_beads split.

## Lineage

```mermaid
flowchart TD
    n0["sase-ds: Resolve Symvision unused public-symbol failures [closed]"]
```
