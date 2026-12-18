# Bead: sase-200 — Non-interactive git rebase --continue fails under GIT\_EDITOR=false because -c core.editor=true loses to GIT\_EDITOR

[Bead Pages](../README.md) / sase-200

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1zy.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zy.land/README.md) · **Size:** small
**Created:** 2026-12-17 19:04:02 EST

## Description

\## Bug

- **Location:** `src/sase/sdd/_repository_integration_repair.py:173, src/sase/agents_sync/publication_diverged_replay.py:151, src/sase/vcs_provider/plugins/_git_commit_sync.py:186, src/sase/vcs_provider/plugins/_git_sync_ops.py:51`

Run any of the 18 rebase-continue tests (for example test_concurrent_independent_append_still_merges) with GIT_EDITOR=false in the environment (as exported by Antigravity). All 18 fail identically on master because git evaluates GIT_EDITOR ahead of -c core.editor=true; all 18 pass under env -u GIT_EDITOR. Proposed by phase sase-1zy.2 (note #2) during ToolRun 95d7de2cd785c5795e8610de3cd2d665.

Causes non-interactive git rebase --continue in SDD repair, agents_sync diverged replay, and VCS commit/sync plugins to abort whenever GIT_EDITOR is set (including inside Antigravity agents), breaking 18 test cases and live conflict-repair/replay flows. Pass GIT_EDITOR=true in subprocess env alongside -c core.editor=true at all four sites.

## Lineage

```mermaid
flowchart TD
    n0["sase-200: Non-interactive git rebase --continue fails under GIT_EDITOR=false because -c core.editor=true loses to GIT_EDITOR [open]"]
```
