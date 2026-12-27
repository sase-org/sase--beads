# Bead: sase-263 — sase bead work refuses a task when both its agent and that agent's assigned retry have finished

[Bead Pages](../README.md) / sase-263

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-25o.1.land--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-25o.1.land.md) · **Size:** small
**Created:** 2026-12-27 16:06:44 EST

## Description

Found while landing `sase-25o.1`. It is older than that epic's repair: SASE 314a642d83 behaves the same.

**Root cause.** For a task whose assignee is a retry, `task_work_slots` and `research_task_work_slots` add a second slot with the same slot ID: one for the original agent and one for the retry. When both have finished, `select_bead_work_launch` counts two owners for that slot and raises `multiple existing owners match one bead-work logical slot`. For a task launch both owners are already proven to be this task's, so the two can be listed and removed together.

**Fix direction.** Raise only when an owner in the slot is not proven, or when a running and a finished owner conflict. Leave epic launches (`task is None`) as they are. A finished retry that links to its original by `retry_of_timestamp` is already listed with it by `with_linked_turns`, so make sure it is not listed twice.

Tests can use the `shape_cli` fixture, next to `tests/test_bead/test_cli_work_task_ownership.py`.

---

\## Bug

- **Location:** `src/sase/bead/cli_work_cleanup_selection.py:select_bead_work_launch`

With the shape_cli fixture and WORKER_BLOCK: write a finished agent X and a finished agent X.r0, both with bead_id X, assign the task to X.r0 and launch. It fails with "multiple existing owners match one bead-work logical slot: X". A finished swarm member X.final with an assigned finished retry X.final.r0 fails the same way.

sase bead work and the triage Launch button cannot rerun such a task. Nothing is lost, because it refuses before any cleanup.

## Lineage

```mermaid
flowchart TD
    n0["sase-263: sase bead work refuses a task when both its agent and that agent's assigned retry have finished [open]"]
```
