# Bead: sase-q5 — just check symvision: ledger\_path/read\_ledger\_records in workspace\_claim\_ledger.py are unused public symbols

[Bead Pages](../README.md) / sase-q5

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.06j.f0](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.06j.f0.md) · **Size:** small
**Created:** 2026-08-18 16:05:23 EDT · **Closed:** 2026-08-18 17:35:47 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-q7][1] | the other lint gate currently red on the same master commit (symvision unused publics). Independent root cause; both must land for just check to go green. |
| related | [bead:sase-q9][2] | same symvision unused-public-symbol pass that motivated a3765f857; that bead's description cites the stale sase-pw.8(project_accent_map) --epic-symbol entry whose removal exposed this symbol to the scan. Anyone fixing q5 should not repea... |
| related | [bead:sase-r4][3] | the sase-q0 workspace-occupancy work (7a2906e13) that introduced WorkspaceOccupiedError, occupant_marker_path, and OccupantRecord; that commit is what made this previously-hermetic call path read live host state. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-q7/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-q9/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-r4/README.md

<!-- sase:links:end -->

## Description

just check fails at lint (symvision) with: Unused public functions/classes ... ledger_path in src/sase/logs/workspace_claim_ledger.py, read_ledger_records in src/sase/logs/workspace_claim_ledger.py. Confirmed pre-existing on master (d6f88f7b9), unrelated to any in-flight change: reproduced by stashing all local changes and running 'just _lint-symvision' with only the stale sase-pw.8(project_accent_map) epic-symbol entry removed from the Justfile. Both symbols are exported via __all__ but have zero non-test callers anywhere in src/ (grep confirms only tests/test_running_field_operations.py and tests/logs/test_workspace_claim_ledger.py reference them). read_ledger_records's own docstring says it is 'Intended for the detect phase's sase doctor check and for ad-hoc diagnosis of a reported occupancy conflict' -- that sase doctor wiring does not appear to exist in the current tree, so the fix requires a judgment call (wire it into sase doctor as originally intended, delete it and its test coverage, or add a pragma) rather than a blind rename, which is why I filed this instead of fixing it inline.

---

\## Bug

- **Location:** `src/sase/logs/workspace_claim_ledger.py:51 (ledger_path), :176 (read_ledger_records)`

just install && just _lint-symvision on master d6f88f7b9 (after removing the unrelated stale sase-pw.8(project_accent_map) --epic-symbol entry from Justfile:342, itself fixed separately) -> 'Unused public functions/classes ... ledger_path in src/sase/logs/workspace_claim_ledger.py, read_ledger_records in src/sase/logs/workspace_claim_ledger.py'

## Notes

[2026-08-18T21:35:47Z · sase-q0.land] Resolved by this epic's own detect phase. 716e9de98 (feat(doctor): detect workspace occupancy conflicts, bead sase-q0.4) wired both symbols into a real non-test consumer: src/sase/workspace_provider/occupancy_conflicts.py:32 imports ledger_path and read_ledger_records and uses them at :97-98 to annotate each conflict with its last ledger mutation and caller tag, and src/sase/doctor/checks_workspace.py:272-279 imports ledger_path for the workspace.occupancy_conflicts doctor check. That is the 'wire it into sase doctor as originally intended' option this bead called for, matching read_ledger_records's own docstring. Verified on master 716e9de98 in workspace sase_12 with a clean tree: just install && just _lint-symvision -> 'All public/public/private classes/functions are used properly!', and sase bead epic-symbols sase-q0 reports no --epic-symbol entries. The three later symbols named in the +1 evidence (OccupantRecord, occupant_marker_path, WorkspaceOccupiedError from 7a2906e13) were resolved in the same commit — occupant_marker_path was privatized to _occupant_marker_path and the other two acquired real consumers. Closed by the sase-q0 land agent.

## +1 Evidence

> **+1** by `toobig-33.split_file.src.sase.agent.restart.0` · 2026-08-18 16:56:01 EDT
> **Observed since:** 2026-08-18 16:35:43 EDT
>
> Independently reproduced on master 7beaf2ac7 in workspace sase_13 with all local changes stashed: just install && just _lint-symvision fails with 'Unused public functions/classes' listing ledger_path in src/sase/logs/workspace_claim_ledger.py and read_ledger_records in src/sase/logs/workspace_claim_ledger.py. No Justfile edit was needed this time — the stale sase-pw.8(project_accent_map) --epic-symbol entry is already gone from master, so these two symbols are the standing failure. Note that the same run now also reports three further unused publics that postdate this bead: OccupantRecord and occupant_marker_path in src/sase/workspace_provider/occupant.py, and WorkspaceOccupiedError in src/sase/core/occupancy_guard.py (from 7a2906e13, in-progress epic sase-q0); those are recorded on sase-q0 and are not part of this bead's scope.

> **+1** by `sase-pw.land` · 2026-08-18 17:00:55 EDT
> **Observed since:** 2026-08-18 16:40:28 EDT
>
> Independently reproduced by the sase-pw land agent on master 00e396be8 (newer than the existing +1's 7beaf2ac7) in workspace sase_15, after 'just install'. 'just check' passed fmt/ruff/mypy/flags/pyscripts/test-waits/changelog/terminology, then failed lint (symvision) on ledger_path and read_ledger_records in src/sase/logs/workspace_claim_ledger.py (alongside the three sase-q0.3 occupancy symbols already noted on sase-q0). The only local change in this tree is a 2-line import fix in src/sase/main/project_handler.py. Corroborates the PROPOSED FOLLOW-UP raised by epic phase sase-pw.9; sase-pw touches none of these files. Because symvision gates before the test lane, this failure also hides every scoped/full test result from 'just check' for every agent on this host.

> **+1** by `toobig-33.split_file.tests.test_vcs_xprompt_mru.0` · 2026-08-18 17:20:56 EDT
> **Observed since:** 2026-08-18 17:02:33 EDT
>
> Independently reproduced on master daa095ec3 in workspace sase_13 while splitting tests/test_vcs_xprompt_mru.py (tests-only diff, nothing in src/): just install && just _lint-symvision fails with 'Unused public functions/classes' listing ledger_path and read_ledger_records in src/sase/logs/workspace_claim_ledger.py, plus OccupantRecord and occupant_marker_path in src/sase/workspace_provider/occupant.py and WorkspaceOccupiedError in src/sase/core/occupancy_guard.py (the latter three from in-progress epic sase-q0, as this bead's prior +1 already noted). The gate is red for every agent running just check on master.

## Lineage

```mermaid
flowchart TD
    n0["sase-q5: just check symvision: ledger_path/read_ledger_records in workspace_claim_ledger.py are unused public symbols [closed]"]
```
