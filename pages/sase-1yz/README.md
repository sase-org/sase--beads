# Bead: sase-1yz — Carry the commit\_expectation stamp through TUI kill-and-edit and hijack-release relaunches

[Bead Pages](../README.md) / sase-1yz

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yu.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.land/README.md) · **Size:** small
**Created:** 2026-12-15 20:14:36 EST

## Description

\## Feature proposal

Carry the host-stamped `commit_expectation` launch fact through the two relaunch paths
that still drop it: the TUI kill-and-edit relaunch (force-reuse in
`src/sase/main/query_handler/_launch.py`) and the hijack-release relaunch
(`src/sase/agent/hijack/_release_effects.py`). Today a relaunched epic phase worker or
task-bead worker comes back unstamped unless its session role is `code`, so a clean
finish after the relaunch settles nothing and shows no chip, receipt line, notification,
or bead note. `sase agent restart` and spawn-on-retry already re-stamp through
`relaunch_commit_expectation_env(old_meta)` in `src/sase/axe/commit_expectation_stamp.py`
(called from `src/sase/agent/_restart_execute.py`); the two paths above could pass the
same env. Decide whether a relaunch is the same assignment (keep `assignment_id`) or a
new one (fresh id, like restart), and test both paths with a phase and a task worker.

Proposed by phase bead sase-1yu.2 (note #3), epic sase-1yu (expected-commit policy).


Epic sase-1yu's requirement A3 decides the commit-expected set from host launch identity
only, and these two relaunch paths already carry no host launch identity at all (they
drop `phase_bead_id` too). Extending relaunch identity is a separate decision from the
epic's stamping work; until then a relaunched worker behaves exactly as before the epic,
so nothing regressed.

## Lineage

```mermaid
flowchart TD
    n0["sase-1yz: Carry the commit_expectation stamp through TUI kill-and-edit and hijack-release relaunches [open]"]
```
