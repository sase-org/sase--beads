# Bead: sase-1yx.2.1.1.1.2 — Re-arm fact collection, durable submission, and launch guard

[Bead Pages](../README.md) / [sase-1yx.2.1.1.1](sase-1yx.2.1.1.1.md) / sase-1yx.2.1.1.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.2.1.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.1.1.md) · **Assignee:** `sase-1yx.2.1.1.1.2` · **Size:** medium
**Created:** 2026-12-15 17:47:07 EST · **Closed:** 2026-12-15 21:57:43 EST
**Plan:** [202612/rearm\_dead\_epic\_waiters.md](https://github.com/sase-org/sase--plans/blob/main/202612/rearm_dead_epic_waiters.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1z9][1] | Proposing phase recorded the one loaded-lane failure and the later passes |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1z9/README.md

<!-- sase:links:end -->

## Description

rearm-submit: sase collects one epic's slot facts, submits one durable `sase bead work <epic> --yes-to-all` proc per (epic, boot) through the shared recovery claim, and bead work re-checks the re-arm verdict before any cleanup or launch.

## Notes

[2026-12-16T02:00:29Z · sase-1yx.2.1.1.1.2] REPRO (before): tests/test_bead/test_epic_rearm_submission.py fails at collection on the clean tree with ImportError: cannot import name REARM_PROC_TAGS (and submit_rearm_launch, SASE_RECOVERY_REARM_BOOT_ID_ENV, the rearm guard kind) from sase.bead.recovery_submit - the re-arm submission and its guard do not exist yet.

[2026-12-16T02:54:03Z · sase-1yx.2.1.1.1.2] REPRO (after): tests/test_bead/test_epic_rearm_submission.py now passes (12 tests). New coverage: test_epic_rearm_submission.py (identity, request, submitted/replayed/consumed/no-permit/guard-refusal/conflict, second call for the same boot never submits, env round trip, both carriers refuse); test_epic_rearm_facts.py (slot identity, every contract field, pending-wait rules, foreign-epic records excluded, live owner, cutoff/observed/already_rearmed, fail-closed on unreadable store/plan/agent index/zombie report, zombie read once); test_epic_rearm_guard.py (guard pass, boot change, guard ignores cutoff and zombie report, refusal in launch_epic_bead_work aborts before cleanup, unknown kind refuses, zombie guard refuses after the re-arm launch and re-arm guard refuses after the zombie recovery launch against the real zombie and re-arm reducers, test_full_flow_rearm_relaunches_the_original_agent_names: one submitted proc, argv sase bead work <epic> --yes-to-all, second call does not submit, dry-run prompt %id(!...) names == original phase + land names); test_process_identity.py (current_boot_id, identity_boot_id). Existing zombie tests (test_recovery_submission*.py) pass unchanged. sase tool run check e753b852: every lint stage green incl. mypy and symvision; scoped tests 66453 passed, 1 failed (load flake, see follow-up).

[2026-12-16T02:54:15Z · sase-1yx.2.1.1.1.2] PROPOSED FOLLOW-UP: [flake] tests/test_cmdsub_source_provenance.py::test_disabled_region_in_source_stays_literal failed once in the scoped lane of sase tool run check e753b852 (assert (tmp_path / "disabled-go-marker").exists() is False, host load1 ~44), then passed alone and in 3 consecutive whole-file runs (32/32 each) on the unchanged tree; no flake bead tracks it. Unrelated to the re-arm change (cmdsub provenance).

[2026-12-16T02:54:22Z · sase-1yx.2.1.1.1.2] HAND-OFF to rearm-job (sase-1yx.2.1.1.1.3): public API is sase.bead.epic_rearm.{epic_slot_identity, collect_epic_rearm_facts, evaluate_rearm, check_rearm_guard} and sase.bead.recovery_submit.submit_rearm_launch(project, epic, *, boot_id, ...). collect/evaluate take project (projects-dir name == project key), epic_ids, current_boot_id, cutoff, observed_dirs (artifact dir strings, path-normalized), already_rearmed (epic IDs), include_zombie, guard, and an optional owner_view to reuse one load_agent_owner_view() per pass. Justfile --epic-symbol rows for collect_epic_rearm_facts, epic_slot_identity, evaluate_rearm, submit_rearm_launch are keyed to sase-1yx.2.1.1.1.3; that phase removes them. submit_rearm_launch returns aborted reason no_boot_id for an empty boot and guard_refused:<msg> on a guard refusal.

[2026-12-16T02:57:43Z · sase-1yx.2.1.1.1.2] Closed by explicit `sase stitch create -B close` after create_commit landed 62abb2c00a ("feat(bead): re-arm reboot-killed epic waiters through a durable guarded proc"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-1yx.2.1.1.1.2` if more work remains.

## Dependencies

- **Depends on:** [sase-1yx.2.1.1.1.1](sase-1yx.2.1.1.1.1.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [sase-1yx.2.1.1.1.3](sase-1yx.2.1.1.1.3.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.2.1.1.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.2/README.md) | [sase-1yx.2.1.1.1.2](sase-1yx.2.1.1.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`62abb2c`](https://github.com/sase-org/sase/commit/62abb2c00a1a9175584232a2310f59cda8e9ee0d) | feat(bead): re-arm reboot-killed epic waiters through a durable guarded proc | [sase-1yx.2.1.1.1.2](sase-1yx.2.1.1.1.2.md) | 2026-12-15 21:56:11 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.2.1.1.1.2][1] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-1yx.2.1.1.1.3][2] | Check sibling phase notes for landed work and epic symbols keyed to this phase | 1 |
| read-by | [agent:sase-1yx.2.1.1.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.land/README.md

<!-- sase:referenced-by:end -->
