# Bead: sase-1yx.2.1.1.1.3 — The epic\_rearm scheduler job, notices, report mode, and docs

[Bead Pages](../README.md) / [sase-1yx.2.1.1.1](sase-1yx.2.1.1.1.md) / sase-1yx.2.1.1.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.2.1.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.1.1.md) · **Assignee:** `sase-1yx.2.1.1.1.3` · **Size:** medium
**Created:** 2026-12-15 17:47:08 EST · **Closed:** 2026-12-15 23:34:27 EST
**Plan:** [202612/rearm\_dead\_epic\_waiters.md](https://github.com/sase-org/sase--plans/blob/main/202612/rearm_dead_epic_waiters.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1za][1] | Proposing phase measured the full owner-view load inside epic_rearm and specified the scoped lookup |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1za/README.md

<!-- sase:links:end -->

## Description

rearm-job: a host-owned epic_rearm job arms a cutoff on its first pass, then re-arms each eligible epic once per boot, posts one notice per re-arm, live-owner skip, or failure, reports counts under `sase axe job run epic_rearm -n`, and is documented.

## Notes

[2026-12-16T04:30:32Z · sase-1yx.2.1.1.1.3] REPRO (before/after): tests/test_axe_chop_incremental_scans.py::test_reboot_killed_epic_waiters_are_counted_then_rearmed_once seeds an open epic + open phase with a phase waiter and a land waiter whose process_identity is from the foreign boot boot-old (current boot pinned to boot-now). A wait_checks tick reports dead_waiting=2, writes no ready.json and no notification. Before: with src/sase/scripts/sase_chop_epic_rearm.py absent the test fails at collection (ImportError: cannot import name sase_chop_epic_rearm from sase.scripts). After: the first epic_rearm pass only arms the cutoff (reason=cutoff_armed, no submission), the second submits exactly one re-arm (submitted=1, real scan + real fact collection + real sase-core reducer; only claim publication/proc store/activation faked) and posts one re-arm notice; a third pass submits nothing.

[2026-12-16T04:30:40Z · sase-1yx.2.1.1.1.3] EXIT EVIDENCE: new tests/test_axe_chop_epic_rearm.py (10: foreign-boot epic re-arms once and the second pass submits nothing, with JumpToAgent cl_name + agent_name=<epic>.land; stopped slot and user-kill-intent slot never re-arm; same-boot death never re-arms; pre-cutoff history never re-arms and the first pass only arms; observed basis: a pre-cutoff runner seen alive after the cutoff re-arms after a reboot, unobserved stays pre_cutoff; closed epic never re-arms and never loads the owner view; zombie epic deferred to epic_liveness and not settled; live current-boot owner skipped with exactly one live-owner notice) and tests/test_axe_chop_epic_rearm_outcomes.py (11: crash between submitting and noticing posts the notice once next pass; lost state replays consumed without a second notice; failed submission posts one failure notice and status=check_error; 10 consecutive guard refusals post one failure notice; claimed proc that ended error while still eligible posts one failure notice; newly armed activation waits one pass; at most 3 submissions per pass; budget-cut projects go first next pass; malformed state re-arms the cutoff and launches nothing; report mode via run_builtin_chop writes nothing and prints armed=false/would_submit=0 unarmed, then would_submit=1 submitted=0 armed; contended lock returns already_running). tests/test_axe_default_chop_triggers.py waits lane includes epic_rearm (sase_job_epic_rearm, always trigger, run_every 60, timeout 40, enabled). epic_liveness tests (15) pass after moving activation into the shared sase.scripts._epic_recovery_activation helper. CLI: .venv/bin/sase axe job run epic_rearm -n in a sandbox SASE_HOME printed every count with would_submit=0 and wrote no state. Read-only report pass over this host real data (temp state dir): projects=64 waiters=157 dead_previous_boot=81 epics=29 -> epic_closed=15 no_previous_boot_waiters=8 pre_cutoff=6, would_submit=0, ~23.5s at load ~20. sase tool run check 4bbbe28e: every lint stage green (ruff, mypy, symvision, docs contract, SASE validation, docs build); scoped lane 66537 passed, 2 failed (load flakes, see follow-up).

[2026-12-16T04:30:58Z · sase-1yx.2.1.1.1.3] HAND-OFF to crash-notices (sase-1yx.2.1.1.1.4): job is src/sase/scripts/sase_chop_epic_rearm.py; scan in _epic_rearm_scan.py (WaiterScan.dead_same_boot is only counted today; groups hold previous-boot dead dirs + agent names + land cl_name), state in _epic_rearm_state.py (settled per (project, epic, boot) with covered dirs; notified dedup keys -> boot; next_project cursor), notices in _epic_rearm_notices.py (sender epic_rearm; RearmNoticeTarget; re-arm/live-owner/failure notices all set action JumpToAgent with cl_name and agent_name=<land agent>, so until handle_jump_to_agent matches agent_name they jump to the first row with that cl_name). Docs section to extend: docs/reference/automation/scheduler-default-routines.md#epic-rearm. Settled skip reasons: epic_closed, pre_cutoff, already_rearmed, no_previous_boot_waiters (no_previous_boot_waiters added because stopped/killed previous-boot dirs cannot change within a boot). Symvision: collect_epic_rearm_facts became _collect_epic_rearm_facts (only in-file consumer; evaluate_rearm is the job-facing API). All four Justfile --epic-symbol rows keyed to sase-1yx.2.1.1.1.3 are removed; the EpicRearmCrashedSlot row keyed to .4 remains.

[2026-12-16T04:31:04Z · sase-1yx.2.1.1.1.3] OUT-OF-SCOPE CHECK (no follow-up needed, by code reading): an epic with no pending waiter when the reboot hit, e.g. a land agent killed mid-turn after its wait released, is covered by epic_liveness: sase.bead._stranded_facts_members._process_live treats a member without done/waiting/question as live only via record_is_live (pid liveness), so the reboot-dead land runner leaves a complete epic ownerless and it reads as zombie; a phase agent killed mid-turn while the land waiter is still pending is relaunched by the re-arm (bead work relaunches every interrupted owner of open phases).

[2026-12-16T04:31:10Z · sase-1yx.2.1.1.1.3] PROPOSED FOLLOW-UP: [flake] sase tool run check scoped-lane failures unrelated to epic_rearm, each passing in isolation on this tree: tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads (runs 6d9a159a and 4bbbe28e; tracked by sase-1v2), tests/service/test_service_host_registry.py::test_run_host_registers_for_its_lifetime_and_removes_on_exit (xdist worker gw crash under load, both runs; tracked by sase-1vm), tests/tool/test_admission_processes.py::test_limit_two_with_four_runs_never_overlaps_more_than_two (run 6d9a159a only; tracked by sase-1vw).

[2026-12-16T04:31:16Z · sase-1yx.2.1.1.1.3] PROPOSED FOLLOW-UP: [feature] epic re-arm fact collection reads the full agent owner view (sase.bead.cli_work_cleanup_targets.load_agent_owner_view: ~28.7K records, ~24s of a 33s report pass at host load ~40). The job now loads it lazily (only for open epics), persists after every project, and rotates a next_project cursor so a budget-cut pass resumes fairly, but the first pass after a reboot on a busy host can still approach the 30s budget / 40s job timeout. Give sase.bead.epic_rearm a name-scoped or artifact-index-backed owner lookup so a pass costs O(candidate epics), not O(all agent artifacts).

[2026-12-16T04:34:27Z · sase-1yx.2.1.1.1.3] Closed by explicit `sase stitch create -B close` after create_commit landed fa5ebf84b5 ("feat(axe): re-arm epic waiters a reboot killed with the epic_rearm job"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-1yx.2.1.1.1.3` if more work remains.

## Dependencies

- **Depends on:** [sase-1yx.2.1.1.1.2](sase-1yx.2.1.1.1.2.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [sase-1yx.2.1.1.1.4](sase-1yx.2.1.1.1.4.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.2.1.1.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.3/README.md) | [sase-1yx.2.1.1.1.3](sase-1yx.2.1.1.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`fa5ebf8`](https://github.com/sase-org/sase/commit/fa5ebf84b5cb5ada8dd894ddaa77003bf2496378) | feat(axe): re-arm epic waiters a reboot killed with the epic\_rearm job | [sase-1yx.2.1.1.1.3](sase-1yx.2.1.1.1.3.md) | 2026-12-15 23:33:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.2.1.1.1.2][1] | sibling phase status/notes | 1 |
| read-by | [agent:sase-1yx.2.1.1.1.3][2] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1yx.2.1.1.1.4][3] | Check sibling rearm-job phase notes for landed work and symbols keyed to crash-notices | 1 |
| read-by | [agent:sase-1yx.2.1.1.1.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.4/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.land/README.md

<!-- sase:referenced-by:end -->
