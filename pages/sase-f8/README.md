# Bead: sase-f8 — Refresh the stale bob-cli generated memory shims and sidecar guide

[Bead Pages](../README.md) / sase-f8

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-ez.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ez.land/README.md) · **Size:** xsmall
**Created:** 2026-08-03 17:39:12 EDT · **Closed:** 2026-08-05 15:01:58 EDT

## Description

Proposed by sase-ez.4 and corroborated by sase-ez.5 during epic sase-ez (plans:202608/revert_bead_reprefix_epic.md).

Run from a bob-cli workspace, 'sase validate' fails two generated-artifact gates:

- 'sase init memory --check' reports the generated memory files and provider instruction shims need regeneration.
- 'sase init repo --check' reports the sidecar guide needs regeneration.

Both are stale generated output in the gh_bobs-org__bob-cli project, unrelated to the bead-ID reprefix that sase-ez.4 performed there (the reprefix token audit over that project is clean).

sase-ez.4 deliberately did not fix these: regenerating memory requires the project owner's explicit permission for memory-file changes, which an epic phase agent does not have.

Scope: with owner approval, run the memory and repo initialization for bob-cli, commit the regenerated files, and confirm 'sase validate' no longer reports either gate. The third 'sase validate' failure in that project, 57 prompt-in-plans-store plan-link errors, is tracked separately on sase-e0 and is not part of this task.

## Lineage

```mermaid
flowchart TD
    n0["sase-f8: Refresh the stale bob-cli generated memory shims and sidecar guide [closed]"]
```
