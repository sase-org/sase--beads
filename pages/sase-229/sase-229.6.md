# Bead: sase-229.6 — Store the Obsidian task in its own field from sase-bob

[Bead Pages](../README.md) / [sase-229](README.md) / sase-229.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.a0.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.a0.plan.md) · **Assignee:** `sase-229.6` · **Size:** medium
**Created:** 2026-12-21 15:41:21 EST · **Closed:** 2026-12-22 00:37:48 EST
**Plan:** [202612/bob\_task\_section.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_task_section.md)

## Description

bob-writer: in sase-bob, write bob_task and requested_changes behind a host capability probe, trim the description to worker rules, extend the privacy scan, and prove the round trip end to end.

## Notes

[2026-12-22T05:36:53Z · sase-229.6] PROPOSED FOLLOW-UP: sase-bob master is red — 14 unit tests fail identically on the clean base (4061216) with source sase, core 0.46.14 and the research plugin installed: 6 in tests/test_macro_workflow.py, 7 in tests/test_reactions.py (test_redo_rechecks_route_before_retrying_failed_draft is tracked by sase-22k; the others expect hold reason "changed" where the code writes "task changed"), and test_v11_adds_mirror_digest_defaulting_to_null (expects ledger schema 11, now 12). They also leave coverage at 89%, under the 90% floor. The end-to-end test_two_writers_refuse_then_busy fails on the base too.

[2026-12-22T05:37:02Z · sase-229.6] PROPOSED FOLLOW-UP: sase-bob CI and install-venv omit sase-research-artifacts — 15 more unit tests (2 in test_draft.py, 2 in test_reactions.py, 11 in test_harvest.py) need its #research_swarm macro and fail without it on the clean base; only tests/e2e/README.md mentions installing it. Add it to the dev setup and CI, or give those tests their own swarm macro.

[2026-12-22T05:37:11Z · sase-229.6] PROPOSED FOLLOW-UP: Delete the pre-section draft branch in sase-bob once its minimum sase version includes the section API — task_type_sections_available(), bead_description(), bead_redo_description() and the no_section_fields tests exist only for older hosts (the epic plan lists this as out of scope).

[2026-12-22T05:37:48Z · sase-229.6] bob-writer done in sase-bob. Dispatch, claim and redo store the complete mirror text in bob_task and redo feedback in requested_changes; the description holds worker rules only. A per-process probe (section adapter plus validator) picks the layout for both the spec and the draft. Harvest scans both prose fields but not sase_block, redo repair ignores prose, and the end-to-end privacy oracle allows task text only in those two fields. Verified against source sase and sase-core 0cc838bc: the new tests/test_section_round_trip.py follows ONLY_IN_TASK plus a triple-backtick block into the resting BEAD lane, the show rendering (unfenced), sase bead read and a compiled swarm brief (5-backtick fence), sase bead search and the Beads filter, and never into the description. With the probe forced off, 144 draft shapes and 4 specs are byte-identical to the base; the real probe also answered no against sase-core-rs 0.44.2. End-to-end with a debug bob: privacy, redo, mirror, plans, claim, close, completion, blocks, research, capture, routes, sandbox, fixture, authority and privacy-timing pass; the crash suite has 1 failure that is also on the base; the gateway module was not run. sase tool run check (2863851e) exits 1: lint passed, 1790 tests passed, 14 failed, all 14 also failing on the clean base (recorded as a follow-up). Every line added under src is covered.

## Dependencies

- **Depends on:** [sase-229.2](sase-229.2.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [sase-229.3](sase-229.3.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [sase-229.4](sase-229.4.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [sase-229.5](sase-229.5.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-229.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.6/README.md) | [sase-229.6](sase-229.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@8241452`](https://github.com/bobs-org/sase-bob/commit/82414522a83cd3dde803c149efb0446ee3281477) | feat(dispatch): store the Bob task and redo feedback in their own bead fields | [sase-229.6](sase-229.6.md) | 2026-12-22 00:38:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-229.6][1] | Need the phase scope and design file | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.6/README.md

<!-- sase:referenced-by:end -->
