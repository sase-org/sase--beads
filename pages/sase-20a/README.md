# Bead: sase-20a — sase\_beads.md: document opt-in delegated\_parent\_close / close\_on\_delegated\_child task-parent rollup

[Bead Pages](../README.md) / sase-20a

**Status:** ○ open · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.8.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.land/README.md) · **Size:** small
**Created:** 2026-12-18 11:42:18 EST

## Description

Proposed by phase sase-1yx.8.1.3 (note #1) of epic sase-1yx.8.1 and also forwarded to umbrella phase sase-1yx.8. Update sase/memory/sase_beads.md to document: (1) TaskTypeCloseWire.delegated_parent_close and immutable create-time close_on_delegated_child on opted-in task beads; (2) delegated rollup from a Done-closed child plan epic to an opted-in task parent (while Canceled/Superseded children never close the parent and close_requires_return still withholds rollup when no return is recorded); and (3) recording sase bead return on the sponsoring task parent before closing the child epic so rollup succeeds in one step.

---

\## Memory update

- **Path:** `sase_beads.md`

Document opt-in TaskTypeCloseWire.delegated_parent_close / immutable IssueWire.close_on_delegated_child rollup for task parents with child plan epics (Done child closes parent; Canceled/Superseded never closes parent; close_requires_return still withholds without a return) and recording sase bead return on the task parent before closing the child epic.

## Lineage

```mermaid
flowchart TD
    n0["sase-20a: sase_beads.md: document opt-in delegated_parent_close / close_on_delegated_child task-parent rollup [open]"]
```
