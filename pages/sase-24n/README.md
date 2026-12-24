# Bead: sase-24n — A monitor settlement that dies can keep its workspace taken for good

[Bead Pages](../README.md) / sase-24n

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-249.1.3.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.land/README.md) · **Size:** medium
**Created:** 2026-12-24 13:18:33 EST

## Description

Found by phase sase-249.1.3.1.2 (note 3) and confirmed on athena while landing epic sase-249.1.3.1.

When a monitor settles, SASE writes `diagnostics/pending_workspace_retention.json` before it looks at the workspace, and removes it afterwards. If the settlement dies while it looks again at a workspace it had already kept, the file stays. `pending_retention_retains_claim` honors it without a time limit, so `workspace.held_claim_ttl_days` (default 14) never frees the workspace.

**Suggested fix:** let the stale sweep finish or drop a pending record whose owner process is gone, and save unfinished work before it releases the workspace. Clean up the existing files the same way, not by hand: the workspaces may hold unsaved work.

---

\## Bug

- **Location:** `src/sase/turns/workspace_retention_pending.py:pending_retention_retains_claim
`

find ~/.sase/projects/gh_sase-org__sase/artifacts/ace-run -name pending_workspace_retention.json: on 2026-12-24 athena has seven, all of ace-monitor claims whose process is gone (workspaces 12, 14, 16, 22, 26, 31 and 34). Six date from 2026-11-14 to 2026-11-21.


Seven of the sase workspaces on athena stay taken for good, and the number grows.

## Lineage

```mermaid
flowchart TD
    n0["sase-24n: A monitor settlement that dies can keep its workspace taken for good [open]"]
```
