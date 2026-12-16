# Bead: sase-1yu.8 — Plan opt-out reaches the launch stamp, plus planner guidance

[Bead Pages](../README.md) / [sase-1yu](README.md) / sase-1yu.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6w.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6w.plan.md) · **Assignee:** `sase-1yu.8` · **Size:** small
**Created:** 2026-12-15 13:01:33 EST · **Closed:** 2026-12-15 17:57:34 EST
**Plan:** [202612/expected\_commit\_policy.md](https://github.com/sase-org/sase--plans/blob/main/202612/expected_commit_policy.md)

## Description

optout-launch: carry expect_commit from approved plans to the launch stamp as mode optional, and instruct planners through plan-format docs and the sase_plan skill.

## Notes

[2026-12-15T22:57:16Z · sase-1yu.8] PROPOSED FOLLOW-UP: carry the epic-plan phase id on phase beads and the work-plan wire — optout-launch labels an opted-out phase stamp plan:<ref>#<phase> by reading the phase slug from the bead description prefix (or the generated "Phase `<id>` in approved epic plan" pointer), falling back to the bead id; a sase-core phase_id field on IssueWire/PhaseAssignmentWire would make the label exact without a bead read at launch.

[2026-12-15T22:57:34Z · sase-1yu.8] optout-launch done. epic_from_plan persists a phase's expect_commit:false onto its phase bead; sase bead work stamps such phases mode optional, source plan:<ref>#<phase> (phase slug from the bead description or generated pointer, bead id fallback; read only for opted-out phases with the flag on). Approved tales: new sase.axe.commit_expectation_plan reads the validated tale's expect_commit; the in-process accepted-plan coder gets it via a commit_expectation_request successor relationship (never copied into meta; a stamped predecessor still wins), the plan gate-turn coder via the same request recorded on the gate turn and passed as launch env, and the direct-approval ladder via launch_coder_once(plan_ref=...). Unreadable plans fall back to role:code. Docs: plan-format.md (next to size: xsmall), output-variables.md cross-link; /sase_plan skill paragraph. Tests: tests/test_commit_expectation_plan_optout.py (two opted-out phases settle met / optional_none with no advisory; segment env; tale request/env; direct approval; in-process follow-up; handle_accepted_plan relationships; gate turn; both flag states), tests/test_bead/test_epic_from_plan_expect_commit.py (real wave path, both flag states), skill-content test. Verified: refreshed .venv binding (just install-venv; it predated the optout-core pin), then sase tool run check 1c50a63d: every lint stage passed (ruff, mypy, symvision, docs build); escalated full lane 66317 passed, 1 failed = tests/service/test_service_host_registry.py::test_run_host_registers_for_its_lifetime_and_removes_on_exit, the tracked flake sase-1vm (triage named it; passes alone). No epic-symbol entries.

## Dependencies

- **Depends on:** [sase-1yu.2](sase-1yu.2.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [sase-1yu.7](sase-1yu.7.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [sase-1yu.9](sase-1yu.9.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yu.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.8/README.md) | [sase-1yu.8](sase-1yu.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`d918356`](https://github.com/sase-org/sase/commit/d918356a4c4605ea5318a3113c47faeac64d97bd) | feat(plan): carry the expect\_commit opt-out from approved plans to the launch stamp | [sase-1yu.8](sase-1yu.8.md) | 2026-12-15 17:59:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yu.8][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1yu.9][2] | Check sibling phase notes for acceptance-phase handoffs | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.8/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.9/README.md

<!-- sase:referenced-by:end -->
