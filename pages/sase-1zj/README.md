# Bead: sase-1zj — TUI wait rows show unknown status for %wait(bead=\<full ID\>) beads owned by another enabled project

[Bead Pages](../README.md) / sase-1zj

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.2.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.land/README.md) · **Size:** medium
**Created:** 2026-12-16 10:21:37 EST

## Description

\## Bug

- **Location:** `src/sase/ace/tui/models/agent_wait_beads.py warm_wait_bead_statuses / _wait_bead_project_key`

Proposed by phase sase-1yx.2.1.7 (epic sase-1yx.2.1, PROPOSED FOLLOW-UP note #2). The land agent confirmed it by reading the code at c7df77c420.

In `src/sase/ace/tui/models/agent_wait_beads.py`, `warm_wait_bead_statuses` resolves each waiter's waited bead IDs with `bead_statuses_for_project(project_key, read_ids)`. Here `project_key` comes from `_wait_bead_project_key`, which is the waiter's own project file. A `%wait(bead=<full ID owned by another enabled project>)` is therefore looked up only in the waiter's store, and the row shows an unknown status.

The scheduler path does route it. `wait_checks` and the runner use `src/sase/bead/wait_status.py` `closed_bead_ids_for_waits`: shorthand IDs stay local, and full IDs not closed locally route through enabled-project snapshots to the owning store. docs/reference/macros/directive-launch.md describes that routing (d579004b2c).

Fix direction: route full IDs through the same owner-aware snapshot policy for display, keying the status cache and fingerprint by the owner project.


The Agents tab misreports a cross-project bead wait: the row shows unknown or pending even after the foreign bead closes, until the runner releases. A user can't tell a healthy cross-project wait from a broken one.

## Lineage

```mermaid
flowchart TD
    n0["sase-1zj: TUI wait rows show unknown status for %wait(bead=&lt;full ID&gt;) beads owned by another enabled project [open]"]
```
