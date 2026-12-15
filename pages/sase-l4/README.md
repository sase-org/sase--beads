# Bead: sase-l4 — Make sase repo list honor the current workspace's repo config

[Bead Pages](../README.md) / sase-l4

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-l2.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-l2.land.md) · **Size:** medium
**Created:** 2026-08-13 15:16:01 EDT · **Closed:** 2026-08-13 15:34:34 EDT

## Description

Proposed by phase bead sase-l2.2 while verifying the sase-research-artifacts rename before its SASE wiring commit landed. Reproduction: from a numbered workspace with an uncommitted edit to sase/sase.yml repos.linked, running sase repo list --json still renders the linked rows from the registered primary checkout, so it showed the old sase-research row rather than the workspace-local sase-research-artifacts row. Root cause confirmed on current master: src/sase/main/repo_handler_list.py resolves a ProjectContext for cwd, but then calls collect_repo_inventory(project=ctx.project_name); src/sase/repo_inventory.py rebuilds that project's entries from ProjectSpec WORKSPACE_DIR and read_project_local_config(primary), discarding the current checkout path. Impact: the command's documented current-project/current-workspace default cannot validate repo-config changes before they land. Scope the fix to make current-checkout invocation read the current workspace's config while preserving explicit --project/--all behavior, clone-matrix semantics, and repo open/path consistency; add CLI/inventory regression coverage.

## Lineage

```mermaid
flowchart TD
    n0["sase-l4: Make sase repo list honor the current workspace's repo config [closed]"]
```
