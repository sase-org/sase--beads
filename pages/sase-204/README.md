# Bead: sase-204 — Explicit tale coder model routing, validation, and visibility

[Bead Pages](../README.md) / sase-204

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.77.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.77.plan.md) · **Assignee:** `sase-204.land`
**Created:** 2026-12-18 08:46:59 EST · **Closed:** 2026-12-19 09:53:45 EST
**Plan:** [202612/tale\_explicit\_model\_routing.md](https://github.com/sase-org/sase--plans/blob/main/202612/tale_explicit_model_routing.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/tale_explicit_model_routing.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/tale_explicit_model_routing.md

<!-- sase:links:end -->

## Description

Honor optional top-level `model` on approved tale plans across `%auto`, live approval gates, and direct `sase plan approve` while keeping tale `size` restricted to `xsmall | small | medium`, guarding cross-tier epic-to-tale conversions, validating authored `model` fields against the live catalog, and surfacing tale coder models across TUI and CLI review views.

## Notes

[2026-12-18T22:50:10Z · sase-204.land] FOLLOW-UP TRIAGE (sase-204.land): Declined both PROPOSED FOLLOW-UP notes (sase-204.3 note #2 and sase-204.4 note #1) regarding tests/test_plan_validate.py::test_failure_json_envelope_has_core_parity expecting 'tale | epic' instead of 'tale | epic | legend': already tracked as DISCOVERED ISSUE on active epic sase-208 (note #1) and already fixed on master in commit 938e144088 (sase-208.3, tests/test_plan_validate.py:836). No new task bead created.

[2026-12-19T13:30:49Z · sase-204.land] FOLLOW-UP TRIAGE rechecked on de0713e3a0 with /sase_new_task. Declined sase-204.3 note #2 and sase-204.4 note #1 as two reports of the same resolved legend schema mismatch. sase-208 note #1 tracked it, sase-208.3 commit 938e144088 corrected the tier union, and tests/test_plan_validate.py::test_failure_json_envelope_has_core_parity passed in this landing's 293-test run. sase-208 is now closed. sase-1k5 covered a different schema field. No outstanding issue, new task or +1. All four phases have commits and there are no NO COMMIT notes. The two temporary sase-204.3 exemptions were removed in 1a7b6da530 and epic-symbols is clean.

[2026-12-19T13:36:25Z · sase-204.land] LANDING REVIEW through de0713e3a0. Verified all phase notes, cb4234bd8e, a99006db9e, 1a7b6da530, 6bc596313d, both approved guidance updates, and 35 other commits including legend support. Two focused pytest runs passed (293 and 201, one overlapping test). Remaining epic work for the landing tale: phase 3 has no added tests and the mounted verdict stays at coder + commit with model after Space deselects Launch coder. The frontmatter PNG check reproduced the missing model @small suffix in the golden. On neutral epic and legend gates -k approve previews a coder despite actual multi-phase approval, and -k tale previews a coder despite unsupported_action. A legacy plan_request.json with an invalid winning @missing model reached terminal preparation in an intercepted test. Resolve these gaps, refresh the affected screenshots, verify and complete closeout in the tale. No parent link.

[2026-12-19T14:53:45Z · sase-204.land--code] LANDING COMPLETE. Remaining sase-204 gaps from plan:202612/finish_tale_model_review.md are implemented on this tree:

1. PlanApprovalModal refreshes verdict/footer on Launch-coder toggle via GateBranchControls.SelectionChanged without re-reading the plan file or re-running validate_plan.
2. Pending CLI dry-run resolves the live gate bundle first: neutral EpicApproval `-k tale` raises unsupported_action; coder preview lines appear only when the selection would launch a tale coder; commit-only and multi-phase omit the coder line.
3. Legacy `_execute_legacy_plan_approval_response` preflights invalid tale plan.model before writes (same invalid_model rescue text as the adapter). Stub `# Plan` goldens skip catalog preflight because a structurally invalid tale has no plan.model.
4. Phase-3 display/picker tests plus coverage of the three gaps. Plan-gate PNG goldens updated (14) and `just fix-tui-screenshots --check` clean. `sase tool run check` passed (d9031677fcc678dcfd99879fe82cc2c1).

FOLLOW-UP TRIAGE (already recorded in notes #1–#2, restated at close): declined sase-204.3 note #2 and sase-204.4 note #1 as the same resolved legend schema mismatch. sase-208 note #1 tracked it; sase-208.3 commit 938e144088 corrected the tier union. No new task bead.

Memory/skills unchanged. Host completion owns the commit.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-204.1](sase-204.1.md) | Tale model routing, cross-tier guard, and directive formatting | ✓ closed | medium | 2026-12-18 | 1 | 1 |
| [sase-204.2](sase-204.2.md) | Host-side authoring and approval-preflight model validation | ✓ closed | small | 2026-12-18 | 1 | 1 |
| [sase-204.3](sase-204.3.md) | TUI and CLI visibility for top-level plan models | ✓ closed | medium | 2026-12-18 | 1 | 1 |
| [sase-204.4](sase-204.4.md) | Authoring guidance, reference docs, and optional skill/memory updates | ✓ closed | small | 2026-12-18 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-204: Explicit tale coder model routing, validation, and visibility [closed]"]
    n1["sase-204.1: Tale model routing, cross-tier guard, and directive formatting [closed]"]
    n2["sase-204.2: Host-side authoring and approval-preflight model validation [closed]"]
    n3["sase-204.3: TUI and CLI visibility for top-level plan models [closed]"]
    n4["sase-204.4: Authoring guidance, reference docs, and optional skill/memory updates [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n3
    n2 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-204.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-204.1.md) | [sase-204.1](sase-204.1.md) | 1 |
| [bbugyi200.athena.sase-204.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-204.2.md) | [sase-204.2](sase-204.2.md) | 1 |
| [bbugyi200.athena.sase-204.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-204.3.md) | [sase-204.3](sase-204.3.md) | 1 |
| [bbugyi200.athena.sase-204.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-204.4.md) | [sase-204.4](sase-204.4.md) | 1 |
| [bbugyi200.athena.sase-204.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-204.land.md) | [sase-204](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`cb4234b`](https://github.com/sase-org/sase/commit/cb4234bd8e90dcfd94a5c15db3f68ba8142863e5) | feat(plan): honor tale plan.model in follow-up routing | [sase-204.1](sase-204.1.md) | 2026-12-18 10:17:03 EST |
| sase | [`a99006d`](https://github.com/sase-org/sase/commit/a99006db9e9e09a3f61eff91c70518765e24adfe) | feat(plan): validate plan frontmatter models at authoring and approval preflight | [sase-204.2](sase-204.2.md) | 2026-12-18 13:13:26 EST |
| sase | [`1a7b6da`](https://github.com/sase-org/sase/commit/1a7b6da530cde710bfdc859fa123110e78f0a022) | feat(plan): surface top-level tale model across TUI and CLI review views | [sase-204.3](sase-204.3.md) | 2026-12-18 16:14:12 EST |
| sase | [`6bc5963`](https://github.com/sase-org/sase/commit/6bc596313dc5eb99a38fee1b0d778a4c013dbd1b) | docs(plan): document tale model routing in explain, reference, skill, and sizes | [sase-204.4](sase-204.4.md) | 2026-12-18 16:52:05 EST |
| sase | [`3cf35ac`](https://github.com/sase-org/sase/commit/3cf35ac9b51e2e783de3286c261d9d495335784f) | fix(plan): refresh tale coder model on toggle and align approval previews | [sase-204](README.md) | 2026-12-19 09:56:08 EST |
| sase--plans | [`sase--plans@0753bbd`](https://github.com/sase-org/sase--plans/commit/0753bbdc5e1ed333c88b3f81612078cf59dc9c7e) | chore: mark tale\_explicit\_model\_routing epic plan done | [sase-204](README.md) | 2026-12-19 09:57:17 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-204.3--1][1] | Need parent epic status and open phases for re-key decision | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-204.3.md

<!-- sase:referenced-by:end -->
