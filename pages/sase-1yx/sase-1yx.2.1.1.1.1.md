# Bead: sase-1yx.2.1.1.1.1 — sase-core epic re-arm reducer and its Python facade

[Bead Pages](../README.md) / [sase-1yx.2.1.1.1](sase-1yx.2.1.1.1.md) / sase-1yx.2.1.1.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.2.1.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.1.1.md) · **Assignee:** `sase-1yx.2.1.1.1.1` · **Size:** medium
**Created:** 2026-12-15 17:47:07 EST · **Closed:** 2026-12-15 20:33:15 EST
**Plan:** [202612/rearm\_dead\_epic\_waiters.md](https://github.com/sase-org/sase--plans/blob/main/202612/rearm_dead_epic_waiters.md)

## Description

core-reducer: a pure sase-core reducer classifies each open epic's waiter facts into rearm, notify-live-owner, or skip with a stable reason, exposed as the epic_rearm_evaluate binding and the sase epic_rearm_facade; the pin moves.

## Notes

[2026-12-16T01:32:43Z · sase-1yx.2.1.1.1.1] REPRODUCE: tests/test_core_epic_rearm_facade.py failed before the binding existed (5 binding tests: test_previous_boot_waiters_rearm_through_real_binding, test_live_owner_and_skip_verdicts_through_real_binding, test_unarmed_cutoff_reports_every_reason_at_zero_or_more, test_guard_mode_ignores_cutoff_and_rearm_record, test_binding_rejections_surface_as_value_error raised "sase_core_rs does not expose epic_rearm_evaluate") and all 12 pass after `just install-venv` against the linked sase-core. Rust: 41 bead::epic_rearm::tests (every epic and slot reason, epic_reasons_follow_their_precedence_order, guard_mode_*, a_nested_child_epic_is_evaluated_on_its_own, shuffled_input_reduces_identically, unarmed_cutoff_makes_every_candidate_pre_cutoff, a_pre_cutoff_runner_observed_alive_after_the_cutoff_rearms) plus stranded_work::tests::epic_rearm_binding_round_trips_the_reducer and epic_rearm_binding_rejects_bad_requests. sase-core `sase tool run check` succeeded (a85525a6); sase `sase tool run check` verdict no_new_failures (d6a2a2d5, 1 KNOWN).

[2026-12-16T01:32:50Z · sase-1yx.2.1.1.1.1] CONTRACT for rearm-submit/rearm-job/crash-notices: sase_core::bead::epic_rearm::evaluate_epic_rearm returns Err (ValueError in Python) on schema_version != 1. Wire enums: role phase|land|other (default other: never re-armed), liveness alive|dead|unknown (default unknown), action rearm|notify_live_owner|skip. Slot classification (done slots ignored): remote > live > unknown_liveness; then only pending phase/land dead slots are candidates (non-pending dead and other-role dead slots are unclassified) > stopped (stopped or user_kill_intent) > unknown_boot > pre_cutoff (start <= cutoff, unless observed_alive_after_cutoff; unarmed = all pre-cutoff; guard = none) > same_boot | previous_boot. Duplicate (project, epic) facts collapse to one epic_unknown verdict; an unrecognized or empty epic_status is epic_unknown. report.counts keys are epic_<reason> (one per verdict) and slot_<reason> (every classified slot, re-armed ones included), all 19 present at zero; verdict.slot_skips counts only slots not in rearm_slots. crashed_slots/live_slots/slot_skips are filled only past zombie_deferred. land_agent prefers a pending, then a not-done land slot. Facade: sase.core.epic_rearm_facade.evaluate_epic_rearm(payload) -> EpicRearmReport, EPIC_REARM_ACTION_* constants.

[2026-12-16T01:32:56Z · sase-1yx.2.1.1.1.1] EPIC SYMBOLS: Justfile rows sase-1yx.2.1.1.1.2(evaluate_epic_rearm), sase-1yx.2.1.1.1.2(EpicRearmReport), sase-1yx.2.1.1.1.2(EpicRearmVerdict), and sase-1yx.2.1.1.1.4(EpicRearmCrashedSlot). The plan keyed all rows to rearm-submit, but crash notices are the real consumer of the crashed slot, so that row is keyed to crash-notices (sase-1yx.2.1.1.1.4).

[2026-12-16T01:33:03Z · sase-1yx.2.1.1.1.1] PROPOSED FOLLOW-UP: none new. `sase tool run check` in sase showed one KNOWN failure, tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads, already tracked by task bead sase-1v2. It is unrelated to this phase.

[2026-12-16T01:33:15Z · sase-1yx.2.1.1.1.1] Verified: sase-core epic_rearm reducer (41 Rust tests), epic_rearm_evaluate binding (2 round-trip tests), and sase.core.epic_rearm_facade (12 tests through the real binding; 5 failed before the binding existed). sase-core sase tool run check succeeded; sase check verdict no_new_failures (1 KNOWN, tracked by sase-1v2). Epic-symbol rows keyed to sase-1yx.2.1.1.1.2 and .4.

## Dependencies

- **Blocks:** [sase-1yx.2.1.1.1.2](sase-1yx.2.1.1.1.2.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.2.1.1.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.1/README.md) | [sase-1yx.2.1.1.1.1](sase-1yx.2.1.1.1.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@b2b07fc`](https://github.com/sase-org/sase-core/commit/b2b07fc402b765cb66fa85690080f8b89ca467a0) | feat(bead): add the epic re-arm reducer and epic\_rearm\_evaluate binding | [sase-1yx.2.1.1.1.1](sase-1yx.2.1.1.1.1.md) | 2026-12-15 20:34:26 EST |
| sase | [`93b59ce`](https://github.com/sase-org/sase/commit/93b59ce8771d14149e33395492e680f30d15f931) | feat(core): add the epic re-arm facade over the sase-core reducer | [sase-1yx.2.1.1.1.1](sase-1yx.2.1.1.1.1.md) | 2026-12-15 20:36:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.2.1.1.1.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1yx.2.1.1.1.3][2] | Check sibling phase notes for landed work and epic symbols keyed to this phase | 1 |
| read-by | [agent:sase-1yx.2.1.1.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.land/README.md

<!-- sase:referenced-by:end -->
