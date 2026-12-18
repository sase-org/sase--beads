# Bead: sase-208.1 — Add PlanTier::Legend validation and plan discovery in sase-core

[Bead Pages](../README.md) / [sase-208](README.md) / sase-208.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.78.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.78.plan.md) · **Assignee:** `sase-208.1` · **Size:** medium
**Created:** 2026-12-18 10:25:15 EST · **Closed:** 2026-12-18 11:13:17 EST
**Plan:** [202612/legend\_plan\_tier.md](https://github.com/sase-org/sase--plans/blob/main/202612/legend_plan_tier.md)

## Description

core-plan-schema: add PlanTier::Legend, research: field validation, >=2 xlarge phases rule, required phase descriptions, plan_frontmatter_schema('legend'), and plan_kind_from_tier recognition in sase-core.

## Notes

[2026-12-18T16:13:05Z · sase-208.1] PROPOSED FOLLOW-UP: Filter dotted nested fields (decisions.<id>.*) in _minimal_plan_example — src/sase/main/plan_validate_render.py:116-120 only filters "[]" not in field.name, so required decisions.<id>.ask and decisions.<id>.default subfields get emitted as top-level keys rejected with unknown-key.

[2026-12-18T16:13:17Z · sase-208.1] Implemented PlanTier::Legend schema, research locator validation (refs_and_paths), >=2 xlarge phases rule, required phase descriptions, plan_frontmatter_schema('legend'), plan_kind_from_tier recognition, and integration/PyO3 tests in linked sase-core. Verified with targeted tests (sase_core plan:: 293 passed, integration plan_validate_parity 3 passed, sase_core_py plans:: 14 passed) and full gate 'sase tool run check' (ToolRun 47d2b737072aa291ae8073bc402cc89b exited 0).

## Dependencies

- **Blocks:** [sase-208.3](sase-208.3.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-208.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-208.1/README.md) | [sase-208.1](sase-208.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@d9d2a2f`](https://github.com/sase-org/sase-core/commit/d9d2a2f10f2182a470327bc91dba71a2db55f201) | feat(plan): add PlanTier::Legend validation and plan discovery | [sase-208.1](sase-208.1.md) | 2026-12-18 11:14:36 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-204.2--2][1] | Check why sase-core updated plan schema tier to tale \| epic \| legend | 1 |
| read-by | [agent:sase-208.1][2] | Verify current phase notes and exact specification details | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-204.2.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-208.1/README.md

<!-- sase:referenced-by:end -->
