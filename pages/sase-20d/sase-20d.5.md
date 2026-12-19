# Bead: sase-20d.5 — Fallback plugin skill and upgraded

[Bead Pages](../README.md) / [sase-20d](README.md) / sase-20d.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9p.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.9p.plan.md) · **Assignee:** `sase-20d.5` · **Size:** medium
**Created:** 2026-12-18 13:51:17 EST · **Closed:** 2026-12-19 10:02:33 EST
**Plan:** [202612/bob\_task\_bead\_claim.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_task_bead_claim.md)

## Description

bob-macro-and-skill-surfaces: author the sase-bob plugin skill and wire #bob(<locator>) through sase bob claim with off-writer bind fallback.

## Notes

[2026-12-19T15:02:05Z · sase-20d.5] PROPOSED FOLLOW-UP: sase-bob just check has 16 failures that reproduce identically on the clean base tree (verified via git stash): stale sase_core_rs wheel in the ephemeral venv (missing bead_record_return binding, bead_close arity mismatch) plus sase 0.19.0 drift (task-type digest, research_swarm macro absence, exposure refusal mismatch) in test_draft/test_grant_harvest/test_handoff/test_harvest/test_preview_area_check/test_reactions/test_sase_api/test_scan/test_task_types; needs a fresh venv with rebuilt core and cross-repo reconciliation at landing

[2026-12-19T15:02:33Z · sase-20d.5] Phase 5 done in sase-bob: shipped src/bob_sase/skills/bob_claim.md (skill_name=bob_claim, no chezmoi template per skip decision) and upgraded #bob(<locator>) to route through claim_for_running_agent on the writer host (origin: dispatch) with fail-open Epic 1 origin: bind fallback off-writer; added fanout LINKER_SUFFIX/linker_of/role_of, dispatch prompt delivery instructions outside the vault-text fence, origin-gated record/failure post-steps, and tests across test_macro_steps/workflow/launch_and_fanout/prompt_and_journal/entry_points. Verified: 200 tests pass across all touched areas, ruff/format/mypy-strict clean; route_and_privacy and date_and_priority branches were already landed in claim.py. The 16 remaining just-check failures reproduce identically on the clean base tree (stale core wheel + sase 0.19.0 drift) and are recorded as a PROPOSED FOLLOW-UP.

## Dependencies

- **Depends on:** [sase-20d.4](sase-20d.4.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [sase-20d.6](sase-20d.6.md) ◐ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-20d.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-20d.5/README.md) | [sase-20d.5](sase-20d.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@df8de6d`](https://github.com/bobs-org/sase-bob/commit/df8de6d40be6ebbeb2a4bc3a7906ee208f3380fe) | feat(bob): fallback bob\_claim skill and upgraded #bob macro with claim-engine attach | [sase-20d.5](sase-20d.5.md) | 2026-12-19 10:03:56 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-20d.5][1] | Need the phase scope and design file | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-20d.5/README.md

<!-- sase:referenced-by:end -->
