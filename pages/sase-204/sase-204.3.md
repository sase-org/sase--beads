# Bead: sase-204.3 — TUI and CLI visibility for top-level plan models

[Bead Pages](../README.md) / [sase-204](README.md) / sase-204.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.77.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.77.plan.md) · **Assignee:** `sase-204.3` · **Size:** medium
**Created:** 2026-12-18 08:47:00 EST · **Closed:** 2026-12-18 16:14:51 EST
**Plan:** [202612/tale\_explicit\_model\_routing.md](https://github.com/sase-org/sase--plans/blob/main/202612/tale_explicit_model_routing.md)

## Description

surfaces: display top-level `model` in `PlanDisplay`, `sase plan show`, `PlanApprovalModal`, `ApproveOptionsModal` (with `@effort` splitting), and live-gate `sase plan approve --dry-run`.

## Notes

[2026-12-18T19:10:49Z · sase-204.3] Phase 3 implementation complete in working tree (10 files), verified: 118 targeted tests pass (plan_display, plan_show_render, approve_options_modal_model, plan_approval_modal_title, plan_approve_render_gate, plan_model_validation), symvision clean after dropping both sase-204.3 epic-symbol rows from Justfile, manual probes confirm tale/epic/model rows, Plan-model labels, verdict suffix, and dry-run coder line. CLOSE BLOCKED: sase bead close refuses while origin/master:Justfile still keys 2 --epic-symbol rows to sase-204.3 (guard unions local+upstream). Next: an authorized party must land this tree via sase stitch create (precedent: sase-204.2 stitch a99006db9e by phase agent), then sase bead close sase-204.3 will succeed.

[2026-12-18T21:12:05Z · sase-204.3--1] PROPOSED FOLLOW-UP: just check verify (ToolRun 7658608140bf21990e243334aed69232) settles no_new_failures with 1 KNOWN — tests/test_plan_validate.py::test_failure_json_envelope_has_core_parity (touched false, witnesses 3f906658adcc29615cb75d74a6db3360). Reproduces on clean base a99006db9e; already tracked as DISCOVERED ISSUE in sase-208 notes #1 (distinct from closed sase-1k5). No action for sase-204.3.

[2026-12-18T21:14:51Z · sase-204.3--1] Closed by explicit `sase stitch create -B close` after create_commit landed 1a7b6da530 ("feat(plan): surface top-level tale model across TUI and CLI review views"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-204.3` if more work remains.

## Dependencies

- **Depends on:** [sase-204.1](sase-204.1.md) ✓ · ⧖ 2026-12-18
- **Depends on:** [sase-204.2](sase-204.2.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-204.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-204.3.md) | [sase-204.3](sase-204.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`1a7b6da`](https://github.com/sase-org/sase/commit/1a7b6da530cde710bfdc859fa123110e78f0a022) | feat(plan): surface top-level tale model across TUI and CLI review views | [sase-204.3](sase-204.3.md) | 2026-12-18 16:14:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-204.3--1][1] | Need the phase scope and design file for recovery turn | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-204.3.md

<!-- sase:referenced-by:end -->
