# Bead: sase-130 — Atomic sidecar publication rejects empty remotes before initialization can seed them

[Bead Pages](../README.md) / sase-130

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-12w.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-12w.land.md) · **Size:** large
**Created:** 2026-09-18 13:49:18 EDT · **Closed:** 2026-10-26 13:51:29 EDT

## Description

Proposed by sase-12w.4 note 1 and sase-12w.5 note 1; independently reproduced by sase-12w land audit at 9243c0bdd7. The four-file focused rerun of test_sidecar_bead_adoption.py, test_sidecar_init_creation.py, test_sidecar_init_reconciliation.py, and test_linked_repo_workspaces.py::test_sidecar_materialization_uses_remote_not_divergent_primary yields 14 failures and 1 pass. Unrelated commit cd7b9f9fd8 added an unconditional resolvable-HEAD/upstream check in validate_staged_sdd_clone. initialize_sidecars clones newly created/adopted empty bare remotes before _seed_sidecars, so 13 bootstrap/migration cases fail before seeding. Define a safe intentional-empty bootstrap path while retaining rejection of corrupt existing clones and atomic publication guarantees. Update the remaining test assertion for staging destinations without losing its remote-versus-divergent-primary guarantee. One task covers both proposals because their root change and remediation are shared. Size large: the valid empty-clone contract needs planning across clone validation and sidecar initialization.

---

\## CI failure

- **Node:** `tests/sdd_store/test_sidecar_bead_adoption.py::test_fresh_init_records_and_seeds_root_beads_sidecar`

Both phase agents reproduced this, and the land agent independently reran the exact affected files on an unchanged tree: 14 failures, 1 pass. The unconditional HEAD guard deterministically rejects the deliberately empty remote before seeding; a separate assertion deterministically assumes the obsolete final clone destination.

## Notes

[2026-10-26T17:51:29Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. All four named files pass on HEAD: test_sidecar_bead_adoption.py + test_sidecar_init_creation.py + test_sidecar_init_reconciliation.py + test_sidecar_materialization_uses_remote_not_divergent_primary, 15 passed (previously 14 failed/1 passed). The fast suite is green in Master Gate at HEAD.

## +1 Evidence

> **+1** by `0e.f0.f0--2` · 2026-09-18 16:47:13 EDT
> **Observed since:** 2026-09-18 16:43:48 EDT
>
> Independent reproduction on workspace sase_18 during just check for the Agents secondary-only layout work (monitor p8b4gn93x9q7). Governed full suite: 14 failed, 43038 passed, 22 skipped. Same 14-node cluster as this bead (test_sidecar_bead_adoption.py, test_sidecar_init_creation.py, test_sidecar_init_reconciliation.py, and tests/test_linked_repo_workspaces.py::test_sidecar_materialization_uses_remote_not_divergent_primary). Failure remains ClonePublicationError/SddMaterializationError: staged SDD clone does not have a resolvable HEAD from validate_staged_sdd_clone. Dirty tree is Agents TUI/docs/tests/snapshots only; no SDD clone files changed. Agents/TUI tests were not among the failures.
>
> **References:** file:monitor-retained-log:p8b4gn93x9q7

> **+1** by `sase-12w.6.3--1` · 2026-09-18 18:28:10 EDT
> **Observed since:** 2026-09-18 18:21:32 EDT
>
> Independent reproduction during sase-12w.6.3 remote sudo verification. Full `just test` monitor tadp9xgwqys8 (workspace sase_10, 30m24s): 15 failed, 43185 passed, 15 skipped. Same 14-node sidecar cluster as this bead (test_sidecar_bead_adoption.py, test_sidecar_init_creation.py, test_sidecar_init_reconciliation.py, and tests/test_linked_repo_workspaces.py::test_sidecar_materialization_uses_remote_not_divergent_primary). Failures remain SddMaterializationError: staged SDD clone does not have a resolvable HEAD from validate_staged_sdd_clone, plus the staging-destination assertion in test_sidecar_materialization_uses_remote_not_divergent_primary. Dirty tree is sudo SSH transport/acceptance only (src/sase/sudo/*, tests/test_sudo_*, tests/_sudo_ssh_fake.py); no SDD clone files changed. The 15th failure is an unrelated fish completion loader node, not this cluster.
>
> **References:** file:monitor-retained-log:tadp9xgwqys8

## References

- file:explicit:d53fcb4482373f40e163990f
- file:monitor-retained-log:p8b4gn93x9q7
- file:monitor-retained-log:tadp9xgwqys8

## Lineage

```mermaid
flowchart TD
    n0["sase-130: Atomic sidecar publication rejects empty remotes before initialization can seed them [closed]"]
```
