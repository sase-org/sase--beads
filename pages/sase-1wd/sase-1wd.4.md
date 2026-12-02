# Bead: sase-1wd.4 — Model column in sase agent load and the cap-chip tooltip

[Bead Pages](../README.md) / [sase-1wd](README.md) / sase-1wd.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1iy](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1iy.md) · **Assignee:** `sase-1wd.4` · **Size:** small
**Created:** 2026-12-02 07:08:45 EST · **Closed:** 2026-12-02 10:10:48 EST
**Plan:** [202612/capacity\_row\_models.md](https://github.com/sase-org/sase--plans/blob/main/202612/capacity_row_models.md)

## Description

load: add a colored MODEL column and model tokens to the sase agent load output, add holder models to the AgentLoadIndicator tooltip, and document the new output and JSON keys.

## Notes

[2026-12-02T14:43:55Z · sase-1wd.4] PROPOSED FOLLOW-UP: Write the fallback model identity into agent_meta at the retry switch in run_agent_exec_retry.py so named multi-step workflows stop showing the launch model until finalize.

[2026-12-02T15:10:28Z · sase-1wd.4] PROPOSED FOLLOW-UP: Scoped check flake tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads (ToolRun 8fb9702e9391b9623b5031a2c2522ff0); isolated rerun passed; already tracked by sase-1v2.

[2026-12-02T15:10:48Z · sase-1wd.4] Added MODEL column to sase agent load (charged/queued tables plus zero-weight, rider, and attention tokens) and holder model slugs to the cap-chip tooltip. compact_model_token is the production consumer. CLI/tooltip tests passed; just fix and lint (symvision/mypy/ruff) passed. Scoped check hit known flake sase-1v2 (isolated rerun passed). Documented truth rules, additive JSON keys, and retry-fallback identity boundary.

## Dependencies

- **Depends on:** [sase-1wd.2](sase-1wd.2.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1wd.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wd.4/README.md) | [sase-1wd.4](sase-1wd.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`7e1664d`](https://github.com/sase-org/sase/commit/7e1664dd682432726e5d5369978d1a29efb902c1) | feat(agents): show recorded model in sase agent load and cap-chip tooltip | [sase-1wd.4](sase-1wd.4.md) | 2026-12-02 10:17:24 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1wd.4][1] | Need full notes, DECISIONS, and remaining work | 2 |
| read-by | [agent:sase-1wd.land--1][2] | Audit every closed phase and note before landing the capacity model epic | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wd.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wd.land.md

<!-- sase:referenced-by:end -->
