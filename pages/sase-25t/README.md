# Bead: sase-25t — sase workspace cleanup, repair and migrate can drop registry entries of checkouts created meanwhile

[Bead Pages](../README.md) / sase-25t

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.5.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.land/README.md) · **Size:** small
**Created:** 2026-12-27 12:22:05 EST

## Description

Proposed by phase bead `sase-252.1.5.1.8` (note #2); filed by the `sase-252.1.5.1` land agent, who reproduced the lost entry with the registry functions on master 78c111a1bf. It predates that epic.

`c626591224` put `record_workspace` and `remove_workspace` under `_registry_lock`, because agents that got their first checkout at the same moment lost their entries. Three commands still load `registry.json`, work for a while, and then save the whole file without that lock:

- `sase workspace cleanup`: `src/sase/main/workspace_handler_maintenance_cleanup.py`
- `sase workspace repair`: `src/sase/main/workspace_handler_maintenance_repair.py`
- `sase workspace migrate`: `src/sase/main/workspace_handler_migration.py`

An entry that an agent adds in between is dropped.

Fix direction: apply only the removals and additions of the command, under the lock and to a fresh read of the file, instead of saving the copy from the start. Do not hold the lock during the slow work, because every launch waits for it.

---

\## Bug

- **Location:** `src/sase/main/workspace_handler_maintenance_repair.py, workspace_handler_maintenance_cleanup.py, workspace_handler_migration.py`

With a WorkspaceStore in a temporary root: keep the result of load_or_init_registry(store), call record_workspace(store, <workspace 12>), then save_registry(store, <the kept registry>). The registry had 0 and 12 before the save and has only 0 after it. The three commands do the same with their work in between.

An agent that gets its first checkout while one of these commands runs fails with 'managed checkout identity could not be verified'.

## Lineage

```mermaid
flowchart TD
    n0["sase-25t: sase workspace cleanup, repair and migrate can drop registry entries of checkouts created meanwhile [open]"]
```
