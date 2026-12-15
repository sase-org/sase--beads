# Bead: sase-q0.5 — Extend the workspace-exclusivity guarantee to the sase-github plugin

[Bead Pages](../README.md) / [sase-q0](README.md) / sase-q0.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-q0.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-q0.land.md) · **Assignee:** `sase-q0.5.land`
**Created:** 2026-08-18 17:40:17 EDT · **Closed:** 2026-08-18 18:39:45 EDT
**Plan:** [202608/gh\_plugin\_workspace\_exclusivity.md](https://github.com/sase-org/sase--plans/blob/main/202608/gh_plugin_workspace_exclusivity.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/gh_plugin_workspace_exclusivity.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/gh_plugin_workspace_exclusivity.md

<!-- sase:links:end -->

## Description

The sase-github plugin acquires workspaces the same way the rest of SASE does: every gh__setup and GitHub-submit allocation is a single atomic claim whose result is checked and whose ledger record names its caller, a pinned n=<num> target that a live agent holds fails with that agent named instead of being taken, and no gh workflow step stashes, pulls, or checks out inside a checkout another live agent occupies.

## Notes

[2026-08-18T22:39:45Z · sase-q0.5.land] LANDING (sase-q0.5.land): epic complete and closed. Verified both phases against the source and their commits in the sase-github linked repo (both pushed, origin/master in sync).

VERIFIED (read the code and the commits, not just the phase notes):
- sase-q0.5.1 / 61dd36f "feat: claim GitHub workspaces atomically" — gh_setup.py's unpinned branch now calls claim_next_axe_workspace(caller_tag="gh-setup") first and materializes second via _materialize_or_release, which release_workspace()es the slot when ensure_workspace_checkout or materialize_sdd_store raises. The pinned n=<num> branch is a single-shot claim_workspace whose result IS checked; on failure it prints the occupant (name, pid, liveness, workflow, artifacts timestamp, via _describe_workspace_occupant/_format_workspace_occupant copied from run_agent_phases.py) to stderr and sys.exit(1) without materializing. No claim result is discarded on any branch. The pre_allocated branch is untouched, as the plan required. workspace_plugin.ws_submit_changespec was converted to claim_next_axe_workspace_dir(..., caller_tag="gh-submit") inside try/except WorkspaceClaimError, dropping the get_first_available_axe_workspace + get_workspace_directory_for_num + claim_workspace trio, and its finally: release_workspace now carries caller_tag="gh-submit". gh.yml's release step carries caller_tag="gh-release".
- sase-q0.5.2 / 51347d4 "feat(workspace): guard gh workflow steps against occupied checkouts" — gh_setup.py writes .sase/occupant.json via new_occupant_record/write_occupant_record for real numbered workspaces only (workspace_num > 1, matching claim_deferred_workspace's guard), and calls ensure_workspace_not_occupied before printing _chdir, on the claimed and pre_allocated branches alike, so one guard covers gh__prepare's `git stash push --include-untracked` and gh__checkout's provider.checkout, which both run in that directory immediately afterwards. ws_submit_changespec guards ws_dir before provider.checkout(); its refusal returns (False, "Refusing checkout: ...") from inside the try, so the finally still releases. gh.yml's release step calls clear_occupant_record(setup.workspace_dir).
- Confirmed the pre_allocated pid identity the guard depends on: claim_deferred_workspace writes the RUNNING row and the occupant record with os.getpid() of the axe runner; run_execution_loop calls execute_workflow in that same process, and _execute_python_step runs each step as a direct child, so gh_setup's os.getppid() is that same pid and decide_workspace_occupant_conflict's pid comparison recognises the caller's own lineage instead of refusing every pre-allocated #gh run.
- Confirmed the occupant record gh_setup writes is reachable by the rest of the system: the plugin's ws_get_workspace_directory hook resolves through the same ensure_workspace_checkout(primary_workspace_dir, num), so stale_running_cleanup._clear_stale_occupant_record and the workspace.occupancy_conflicts doctor check resolve to the same directory. `sase doctor --check workspace.occupancy_conflicts` is OK.
- Swept the plugin for leftovers: no get_first_available_* callers remain, no unchecked claim results, no unguarded destructive prep.

FIXED DURING LANDING (99a6277, this epic's own defect): gh_setup claims before it guards, so a WorkspaceOccupiedError left the RUNNING row held — a failed `setup` step means gh.yml's `release` step never runs, because its `if: {{ setup.should_release }}` condition cannot evaluate once setup's outputs are missing, so the slot stayed claimed for the lifetime of the executor process until stale-claim cleanup reaped it. The guard call is now wrapped so a refusal releases the slot it just claimed, mirroring _materialize_or_release; the pre_allocated branch releases nothing, since the launcher owns that claim. Two regression tests added (test_setup_releases_its_claim_when_the_guard_refuses, which fails without the fix, and test_pre_allocated_guard_refusal_releases_nothing).

INTEGRATION (commits since this epic's first commit 61dd36f, excluding its own): sase-github had none. sase-core had none since 35c09db. The sase repo landed five, of which two touch this epic's surface and neither needed an edit here: 893fb2352 split running_field/_operations.py into per-operation modules — verbatim moves behind the same sase.running_field facade, so every name gh_setup.py and workspace_plugin.py import (claim_workspace, claim_next_axe_workspace, claim_next_axe_workspace_dir, release_workspace, get_claimed_workspaces, WorkspaceClaim, WorkspaceClaimError, ClaimResult) still resolves; 7563372f1 added the same ensure_workspace_not_occupied guard to prepare_opened_checkout for `workspace open --clean` (task sase-qc), which complements rather than duplicates this epic. No sase-repo docs name the gh call sites or the caller tags, so nothing there went stale.

VERIFICATION: sase-github suite 221 passed (was 219 before the landing fix), ruff check clean, ruff format clean, mypy clean — all run with the sase workspace venv after `just install`, which builds sase_core_rs from the linked sase-core checkout (decide_workspace_occupant_conflict present) and installs sase-github editable as a required plugin. sase repo: tests/test_core_occupancy_guard.py + tests/test_running_field_operations.py + tests/main/test_workspace_open_clean_occupancy.py + tests/test_axe_chop_plugins_required.py + tests/test_plugin_catalog.py, 68 passed. `just symvision` green; `sase bead epic-symbols` reports no entries for sase-q0.5 or sase-q0.

FOLLOW-UP TRIAGE (every PROPOSED FOLLOW-UP on this epic's phase beads — there was one):
- sase-q0.5.1: "just check fails on pre-existing toobig — tests/_suite_gate.py is 1197 lines (limit 1000)". Duplicate of ready task sase-q7, which reports the identical gate failure on the identical file. Corroborated with `sase bead +1 sase-q7` (now +5 reporters) after independently reproducing it on a newer master than sase-q7's: clean master 893fb2352 still has 1197 lines against the Justfile's `toobig tests 1000 850 700`. No new task filed; not caused by this epic, which touches only the sase-github repo.
