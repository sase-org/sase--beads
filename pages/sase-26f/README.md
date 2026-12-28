# Bead: sase-26f — Answering an old stale-cleanup gate can cancel a bead that a run now works on

[Bead Pages](../README.md) / sase-26f

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-25r.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.land/README.md) · **Size:** small
**Created:** 2026-12-27 21:16:57 EST

## Description

Proposed by `sase-25r.1.2` (note 1) and confirmed in the code by the `sase-25r.1` land agent.

The hourly sweep no longer offers beads that have an open blocker. But `close_bead_stale_cleanup` (`src/sase/bead/_stale_cleanup_gate_actions.py`) closes the selected beads without looking at them again. If a run attaches to a bead after the gate was offered, and the gate is answered before the next hourly pass, the bead is canceled. That counts as a person's cancel, so it also stops the agent on the run.

Fix direction: inside the store mutation, leave out the selected beads that have an open blocker now, close the rest, and tell the reviewer which ones were left and why.

Decide first whether this is wanted. In the plan of `sase-25r.1` Bryan chose `guard_close = no`: SASE does not refuse a close by hand while a run works on the bead. This case differs, because the person answers a list that was made before the run began. That is why it is a task and was not fixed while landing the epic.

---

\## Bug

- **Location:** `src/sase/bead/_stale_cleanup_gate_actions.py close_bead_stale_cleanup`

Let the hourly sweep offer a stale ready bead. Before the next pass, attach a run to that bead (a dependency on a bead whose works_on names it). Then confirm the cleanup gate with that bead selected.

The bead is canceled as a person's cancel, and the agent on its run is stopped. The window is at most about an hour.

## Lineage

```mermaid
flowchart TD
    n0["sase-26f: Answering an old stale-cleanup gate can cancel a bead that a run now works on [open]"]
```
