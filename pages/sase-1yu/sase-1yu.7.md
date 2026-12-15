# Bead: sase-1yu.7 — sase-core expect\_commit field on phases and tales

[Bead Pages](../README.md) / [sase-1yu](README.md) / sase-1yu.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6w.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6w.plan.md) · **Assignee:** `sase-1yu.7` · **Size:** medium
**Created:** 2026-12-15 13:01:32 EST · **Closed:** 2026-12-15 16:12:38 EST
**Plan:** [202612/expected\_commit\_policy.md](https://github.com/sase-org/sase--plans/blob/main/202612/expected_commit_policy.md)

## Description

optout-core: add the optional expect_commit boolean to sase-core plan validation, bead wire, events, and work-plan wire, with a binding and a pin bump.

## Notes

[2026-12-15T21:12:21Z · sase-1yu.7] PROPOSED FOLLOW-UP: render a phase commit opt-out in human bead output — `sase bead read/show` text shows nothing for a phase whose expect_commit is false (only `--format json` carries `"expect_commit": false`); a one-line marker near SIZE would let land agents auditing NO COMMIT notes see which phases were intentionally commit-optional.

[2026-12-15T21:12:38Z · sase-1yu.7] optout-core landed. sase-core: optional `expect_commit` boolean (default true) added to PHASE_FIELDS and TALE_FIELDS in plan/validate.rs, with strict YAML-boolean validation (new error code expect-commit-invalid; quoted/YAML1.1 strings rejected), epic top-level rejected as tale-only unknown-key, and schema/--explain field specs (`phases[].expect_commit`, tale `expect_commit`, type "boolean (default true)") whose text limits it to command/verify-only work, puts the why in the description/plan body, and forbids excusing maybe-unneeded work because the agent reports NO_COMMIT_REASON itself. PlanPhaseWire/ValidatedPlanWire carry it, serialized only when false (PLAN_WIRE_SCHEMA_VERSION stays 3). IssueWire carries `expect_commit` (absent/null = true, serialized only when false, so every existing record/event is byte-identical); IssueWire.validate rejects false off phases; BeadCreateRequestWire takes Option<bool> (no update path, so workers cannot opt themselves out); IssueCreated events carry it via the embedded issue; PhaseAssignmentWire (work-plan wire) always serializes it with serde default true. Rust tests: wire defaults/null/legacy/validation, create projection+replay+reopen parity in dual mode, non-phase rejection without writes, old issue_created events, work-plan copy + legacy payload, plan validation for both tiers/all modes/invalid types/line numbers, schema order; binding round-trips for bead_create/show, work plan, plan_validate, plan_frontmatter_schema. sase: Issue model + validate mirror, issue_from_dict, work_plan _PhaseAssignment + issue wire dict, cli_detail_json, bead_mutation_facade.create/BeadProject.create expect_commit pass-through (key sent only when set), ValidatedPlanPhase/_ValidatedPlan, plan_decisions_wire, plus --explain guidance for both tiers; tests in tests/test_bead/test_expect_commit_round_trip.py and tests/test_plan_validate.py. Not wired from epic_from_plan to the launch stamp: that is optout-launch (sase-1yu.8). Verified: sase-core `sase tool run check` succeeded (run e41fd34b), then clippy + fmt-check clean after a comment/visibility tidy; sase `sase tool run check` passed every lint stage and 66176 tests (escalated full lane) with 1 failure, tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads leaking a FinalizerInventoryWorkerResult — the known flake tracked by sase-1v2 (triage named it); it passes 3/3 rerun alone. sase-core-revision.txt moves via the host revision_pin when both repos commit.

## Dependencies

- **Depends on:** [sase-1yu.1](sase-1yu.1.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [sase-1yu.8](sase-1yu.8.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yu.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.7/README.md) | [sase-1yu.7](sase-1yu.7.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@9743069`](https://github.com/sase-org/sase-core/commit/97430698cdd4f7f95ba34483a3297ccd1b865c93) | feat(plan): add expect\_commit opt-out to phases, tales, bead wire, and work plans | [sase-1yu.7](sase-1yu.7.md) | 2026-12-15 16:14:04 EST |
| sase | [`7786fb1`](https://github.com/sase-org/sase/commit/7786fb17880ab305d792caac5a48a972601d1407) | feat(plan): round-trip the expect\_commit opt-out on plans, phase beads, and work plans | [sase-1yu.7](sase-1yu.7.md) | 2026-12-15 16:16:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yu.7][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1yu.8][2] | Check what optout-core landed | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.7/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.8/README.md

<!-- sase:referenced-by:end -->
