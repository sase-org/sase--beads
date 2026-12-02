# Bead: sase-1wd.2 — Model identity in the capacity report and shared view

[Bead Pages](../README.md) / [sase-1wd](README.md) / sase-1wd.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1iy](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1iy.md) · **Assignee:** `sase-1wd.2` · **Size:** medium
**Created:** 2026-12-02 07:08:44 EST · **Closed:** 2026-12-02 09:28:42 EST
**Plan:** [202612/capacity\_row\_models.md](https://github.com/sase-org/sase--plans/blob/main/202612/capacity_row_models.md)

## Description

identity: carry recorded model facts through MachineCapacityRecordInputs and the JSON report onto every capacity_view row with the truth rules applied, fix _holding_kind (sase-1wb), and add the shared Textual-free model formatters.

## Notes

[2026-12-02T14:28:42Z · sase-1wd.2] Identity phase done: record inputs carry model/llm_provider/reasoning_effort/model_alias/model_advisory_severity with A2/A4/A5 truth rules and running-marker fallback; JSON keys additive; capacity_view rows carry CapacityModelIdentity+role with planned/collision handling; _holding_kind fixed via shared _record_role helper (sase-1wb closed); model_label gains recorded_model_value_text, compact_model_token, shared middle_truncate (TUI renderer re-exports it); 3 epic-symbol rows keyed to sase-1wd.3/.4 for the inspector/load consumers. Verified: new tests/test_capacity_view_models.py (26 tests) plus sase tool run check STATE succeeded (full suite after scoped escalation).

## Dependencies

- **Depends on:** [sase-1wd.1](sase-1wd.1.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [sase-1wd.3](sase-1wd.3.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [sase-1wd.4](sase-1wd.4.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1wd.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wd.2/README.md) | [sase-1wd.2](sase-1wd.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`41e7c79`](https://github.com/sase-org/sase/commit/41e7c79091a3b79022232e94c0ea2bd443136480) | feat(capacity): flow model identity from records to capacity view rows | [sase-1wd.2](sase-1wd.2.md) | 2026-12-02 09:30:36 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1wd.2][1] | Need full phase description including decisions and design references | 2 |
| read-by | [agent:sase-1wd.land--1][2] | Audit every closed phase and note before landing the capacity model epic | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wd.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wd.land.md

<!-- sase:referenced-by:end -->
