# Bead: sase-204.4 — Authoring guidance, reference docs, and optional skill/memory updates

[Bead Pages](../README.md) / [sase-204](README.md) / sase-204.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.77.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.77.plan.md) · **Assignee:** `sase-204.4` · **Size:** small
**Created:** 2026-12-18 08:47:01 EST · **Closed:** 2026-12-18 16:53:32 EST
**Plan:** [202612/tale\_explicit\_model\_routing.md](https://github.com/sase-org/sase--plans/blob/main/202612/tale_explicit_model_routing.md)

## Description

docs: update `sase plan validate --explain` tale guidance and five reference docs, plus the decision-gated `/sase_plan` skill template and `sase_sizes.md` memory template updates.

## Notes

[2026-12-18T21:48:28Z · sase-204.4--2] PROPOSED FOLLOW-UP: test_failure_json_envelope_has_core_parity still expects expected_schema.fields[0].type == 'tale | epic', but the ahead sase-core 0.46.9 checkout emits 'tale | epic | legend'. Reproduced on this tree after the docs-phase just check (KNOWN, first seen before sase-204). Update the Python assertion to match the live core schema; out of scope for the docs phase.

[2026-12-18T21:53:32Z · sase-204.4--2] Closed by explicit `sase stitch create -B close` after create_commit landed 6bc596313d ("docs(plan): document tale model routing in explain, reference, skill, and sizes"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-204.4` if more work remains.

## Dependencies

- **Depends on:** [sase-204.2](sase-204.2.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-204.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-204.4.md) | [sase-204.4](sase-204.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`6bc5963`](https://github.com/sase-org/sase/commit/6bc596313dc5eb99a38fee1b0d778a4c013dbd1b) | docs(plan): document tale model routing in explain, reference, skill, and sizes | [sase-204.4](sase-204.4.md) | 2026-12-18 16:52:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-204.3--1][1] | Need phase 4 scope to decide epic-symbol re-key target | 1 |
| read-by | [agent:sase-204.4--2][2] | Need remaining notes and design path to confirm phase completeness | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-204.3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-204.4.md

<!-- sase:referenced-by:end -->
