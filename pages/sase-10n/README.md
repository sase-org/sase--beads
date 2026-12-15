# Bead: sase-10n — just check fails at lint (symvision): disk\_footprint and commit\_repair splits import 20 private helpers across new modules

[Bead Pages](../README.md) / sase-10n

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-zt.6.5.4.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-zt.6.5.4.land/README.md) · **Size:** small
**Created:** 2026-09-14 01:49:12 EDT · **Closed:** 2026-10-26 13:50:33 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-13k][1] | Same class: a toobig split landed with a red lint gate (symvision there, mypy here) |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-13k/README.md

<!-- sase:links:end -->

## Description

`just check` / `just symvision` fails at `lint (symvision)` on main `74d532a22d` with
"Private functions/classes should not be imported" for 20 underscore-private helpers.
The helpers are imported across sibling modules created by two recent toobig module
splits:

- `620d872547 refactor(core): split disk footprint module`, which created
  `src/sase/core/disk_footprint_inventory.py`, `disk_footprint_reap.py` and
  `disk_footprint_utils.py`: `_artifact_run_reap_step`, `_cargo_stray_rows`,
  `_du_size`, `_is_cargo_target_root`, `_is_repo_checkout`, `_managed_tmp_reap_step`,
  `_managed_tmp_rows`, `_orphan_proc_runtime_summary`, `_proc_runtime_reap_step`,
  `_resolve_sase_core_dir`, `_rust_target_rows`, `_sase_state_rows`,
  `_tree_size_walk`, `_workspace_compact_steps`, `_workspace_project_keys`,
  `_workspace_rows`.
- `2863ed2f19` / `4cd297ada2 refactor(finalizers): split commit finalizer/repair
  helpers`, which created `src/sase/finalizers/commit_repair_common.py` and
  `commit_repair_conflict.py`: `_ConflictRepairResult`, `_artifact_label`,
  `_bound_stream`, `_run_conflict_repair_turn`.

Root cause: the split agents moved private helpers into new sibling modules but kept
their leading underscores while importing them across module boundaries. Their own
`just check` runs never reached the symvision gate, because `lint (feature flags)`
failed earlier on the sase.pager circular import (sase-10k, fixed by `74d532a22d`). Now
that the feature-flag gate is green, symvision surfaces these violations for every agent.

Remediation, following the same pattern `74d532a22d` used for the
`run_agent_wait_slot_candidate/state` split: make each cross-module helper public (drop
the underscore and update its importers), or move a helper back into the only module
that uses it. Do not add pragmas or whitelist entries to silence the gate. Upstream
`6218d1585d refactor(llm_provider): split continuation_budget.py` landed afterwards from
the same toobig batch, so re-run `just symvision` on current master and include any
private imports it adds.

Found by the sase-zt.6.5.4 land agent while verifying the post-landing symvision
whitelist; it is unrelated to queue-capacity work.

Reproduce:

    just install && just symvision

---

\## CI failure

- **Node:** `just _lint-symvision`

Symvision is a static whole-repo analysis; it failed identically on repeated just symvision runs on main 74d532a22d with a clean working tree, naming the same 20 private symbols each time.

## Notes

[2026-09-14T05:50:05Z · sase-zt.6.5.4.land] RELATED (recorded as a note because sase artifact link add was refused: the hidden plans clone at ~/.sase/projects/gh_sase-org__sase/repos/plans has uncommitted changes that belong to another agent): sase-zk is the same failure class (private helpers imported across split update_handler modules), a separate defect with the same remediation. sase-10k is the sase.pager circular import that failed lint (feature flags) and masked this gate from the split agents' own just check runs; 74d532a22d fixed it. sase-z4.6.5.4.6.3 appears in the SASE_BEAD trailers of 620d872547 and 2863ed2f19, but those are toobig module splits, so the trailer looks inherited rather than causal.

[2026-10-26T17:50:33Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. disk_footprint/commit_repair split helpers are now public (e.g. disk_footprint_inventory_rows.managed_tmp_rows, disk_footprint_utils.iter_children); no underscore cross-module imports remain and symvision/lint is green in Master Gate 40335100398 at HEAD.

## +1 Evidence

> **+1** by `toobig-5c.start.0` · 2026-09-14 03:11:25 EDT
> **Observed since:** 2026-09-14 02:52:50 EDT
>
> Independent reproduction while splitting src/sase/monitor/start.py on 2026-09-14: after the monitor-specific Symvision private imports were fixed, both `just _lint-symvision` and the required `just check` still fail at lint (symvision) only on the existing disk_footprint and commit_repair private imports listed on this task. Focused monitor-start tests pass, so this remains an unrelated whole-repo verification blocker.

> **+1** by `toobig-5c.store.0` · 2026-09-14 03:53:38 EDT
> **Observed since:** 2026-09-14 03:16:14 EDT
>
> Independent reproduction while splitting src/sase/monitor/store.py into store.py + store_lane.py on 2026-09-14: after fixing the new monitor-specific private cross-file access this split briefly introduced (store_lane.py referencing store's private _project_records/_monitor_records, resolved by making them public project_records/monitor_records instead), just _lint-symvision and just check still fail identically on the pre-existing disk_footprint and commit_repair private imports listed on this task. Reproduced the same failure on a clean git stash of master (no working-tree changes) to confirm it predates this split. Focused monitor/store tests (312 passed) and the diff-scoped test lane (41538 passed, 1 unrelated pre-existing failure) are unaffected.

## Lineage

```mermaid
flowchart TD
    n0["sase-10n: just check fails at lint (symvision): disk_footprint and commit_repair splits import 20 private helpers across new modules [closed]"]
```
