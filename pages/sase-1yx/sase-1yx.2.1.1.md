# Bead: sase-1yx.2.1.1 — Re-arm dead epic waiters after a reboot

[Bead Pages](../README.md) / [sase-1yx.2.1](sase-1yx.2.1.md) / sase-1yx.2.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.md) · **Assignee:** `sase-1yx.2.1.1` · **Size:** large
**Created:** 2026-12-15 16:01:35 EST · **Closed:** 2026-12-16 07:43:14 EST
**Plan:** [202612/rails\_reboot\_and\_gate\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202612/rails_reboot_and_gate_fixes.md)

## Description

rearm: a host-owned scheduler job relaunches, once per boot and per epic, the dead waiters of open epics whose runners died in a reboot, through the durable recovery submission, posting one notice per re-arm; names and phase rows survive.

## Notes

[2026-12-16T12:43:05Z · sase-1yx.2.1.1.1.land] HAND-OFF from child epic sase-1yx.2.1.1.1 (land agent). The rearm phase's child epic is complete.

Landed:
- sase@3d92f8a70f15ac6ec603a5c570af81eea26158fa
- sase-core@b2b07fc402b765cb66fa85690080f8b89ca467a0 (sase-core-revision.txt; checkout 6f5a6e26 is release v0.46.7, changelog only)

Exit tests, rerun by this land agent: 159 passed (tests/test_axe_chop_epic_rearm.py, tests/test_axe_chop_epic_rearm_crashes.py, tests/test_axe_chop_epic_rearm_outcomes.py, tests/test_axe_chop_incremental_scans.py::test_reboot_killed_epic_waiters_are_counted_then_rearmed_once, tests/test_bead/test_epic_rearm_facts.py, tests/test_bead/test_epic_rearm_guard.py, tests/test_bead/test_epic_rearm_submission.py, tests/test_core_epic_rearm_facade.py, tests/ace/tui/test_notification_jump_to_agent_reveal.py, tests/test_axe_default_chop_triggers.py, tests/test_process_identity.py).

Off switch: axe.routines.waits.jobs.epic_rearm.enabled: false.
Report command: sase axe job run epic_rearm -n. Pass criterion on a quiet host: it prints the counts and would_submit=0.

cutoff_basis = observed is the only branch (past_cutoff is observed_alive_after_cutoff OR started_at > cutoff; guard mode ignores the cutoff).

FOLLOW-UP DISPOSITIONS (verbatim proposals, then the outcome):

From sase-1yx.2.1.1.1.1 note #4: PROPOSED FOLLOW-UP: none new. The one KNOWN failure tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads is already sase-1v2. Declined a new bead and a +1: the phase triage already named that owner, and this land agent did not reproduce it.

From sase-1yx.2.1.1.1.2 note #3: PROPOSED FOLLOW-UP: [flake] tests/test_cmdsub_source_provenance.py::test_disabled_region_in_source_stays_literal failed once in the scoped lane of sase tool run check e753b852 (assert (tmp_path / "disabled-go-marker").exists() is False, host load1 ~44), then passed alone and in 3 consecutive whole-file runs (32/32 each) on the unchanged tree; no flake bead tracks it. Unrelated to the re-arm change (cmdsub provenance). Filed as ready flake sase-1z9 (large). Not attached to sase-1tc: that epic's phases are closed and this is a load flake, not its unfinished cmdsub contract. Linked related to the proposing phase and to sase-1tc.

From sase-1yx.2.1.1.1.3 note #5: PROPOSED FOLLOW-UP: [flake] sase tool run check scoped-lane failures unrelated to epic_rearm, each passing in isolation on this tree: tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads (runs 6d9a159a and 4bbbe28e; tracked by sase-1v2), tests/service/test_service_host_registry.py::test_run_host_registers_for_its_lifetime_and_removes_on_exit (xdist worker gw crash under load, both runs; tracked by sase-1vm), tests/tool/test_admission_processes.py::test_limit_two_with_four_runs_never_overlaps_more_than_two (run 6d9a159a only; tracked by sase-1vw). Declined new beads and +1s. Read each bead: same node and same loaded-lane shape. This land agent did not reproduce them, and triage or the phase note already named the owner.

From sase-1yx.2.1.1.1.3 note #6: PROPOSED FOLLOW-UP: [feature] epic re-arm fact collection reads the full agent owner view (sase.bead.cli_work_cleanup_targets.load_agent_owner_view: ~28.7K records, ~24s of a 33s report pass at host load ~40). The job now loads it lazily (only for open epics), persists after every project, and rotates a next_project cursor so a budget-cut pass resumes fairly, but the first pass after a reboot on a busy host can still approach the 30s budget / 40s job timeout. Give sase.bead.epic_rearm a name-scoped or artifact-index-backed owner lookup so a pass costs O(candidate epics), not O(all agent artifacts). Filed as ready feature sase-1za (large). Not remaining epic work: the budget, cursor, and lazy load are the landed contract.

From sase-1yx.2.1.1.1.4 note #3: PROPOSED FOLLOW-UP: [flake] tests/dev_update/test_swap_repro_native.py::test_dev_install_over_a_regular_wheel_never_hides_the_module failed once in sase tool run check 29598855 (AttributeError: module sase_core_rs has no attribute PAYLOAD during the swap) and passed 3/3 in isolation on the same tree; already tracked by sase-1xu, no new bead needed. Confirmed sase-1xu is that exact node and the same PAYLOAD window. Declined a new bead and a +1: this land agent did not reproduce it.

No NO COMMIT notes on any child. No integration edit: the four non-epic commits since 93b59ce877 (38fca4606f, 157dfd2a52, d98be1fec1, 0263557d84) do not duplicate or consume the re-arm API. Gate-kill only extended target_identity_is_verified; fact collection still uses has_user_kill_intent.

## Dependencies

- **Blocks:** [sase-1yx.2.1.2](sase-1yx.2.1.2.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [sase-1yx.2.1.8](sase-1yx.2.1.8.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.2.1.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.1.1.md) | [sase-1yx.2.1.1](sase-1yx.2.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6y.cdx][1] | Recheck recurring master-gate failures, recently completed launch and data-protection scopes, and active recovery phase coverage | 1 |
| read-by | [agent:sase-1yx.2.1.1.1.land][2] | Need the parent phase scope, children, and whether this epic completes it | 2 |
| read-by | [agent:sase-1yx.2.1.5][3] | See sibling phase statuses | 1 |
| read-by | [agent:sase-1yx.2.1.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6y.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.5/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.land/README.md

<!-- sase:referenced-by:end -->
