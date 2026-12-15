# Bead: sase-kv.5 — Render icons in the Artifacts strip, then document and re-golden

[Bead Pages](../README.md) / [sase-kv](README.md) / sase-kv.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.z6.f2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.z6.f2.md) · **Assignee:** `sase-kv.5` · **Size:** medium
**Created:** 2026-08-13 09:17:04 EDT · **Closed:** 2026-08-13 10:36:42 EDT
**Plan:** [202608/artifacts\_tab\_icons.md](https://github.com/sase-org/sase--plans/blob/main/202608/artifacts_tab_icons.md)

## Description

render: pass descriptor icons and the reflow opt-in into the Artifacts tab strip, update the ACE and configuration docs, extend the mechanical glyph audit to the new marks, and regenerate every affected PNG golden.

## Notes

[2026-08-13T14:26:25Z · sase-kv.5] PROPOSED FOLLOW-UP: Stabilize agents_retry_e2e visual fakey retry tests — full just test-visual after Artifacts icon golden refresh passed 661 tests but still failed test_real_fakey_running_fallback_png_snapshot, test_real_fakey_completed_retry_chain_png_snapshot, and test_real_fakey_retry_countdown_png_snapshot in the retry harness.

[2026-08-13T14:34:24Z · sase-kv.5] PROPOSED FOLLOW-UP: Fix project_handler/project_aliases fresh-interpreter import cycle and monitor full-suite flake — just check escalated to the full non-visual suite and failed tests/main/test_project_handler_list_show.py::TestListAndShow::test_project_handler_imports_in_fresh_interpreter with a project_aliases/read_log circular import; tests/monitor/test_monitor_start.py::test_start_monitor_promotes_a_bare_lane_and_runs_to_completion failed in the full run but passed when rerun alone.

[2026-08-13T14:36:42Z · sase-kv.5] Implemented Artifacts strip descriptor icons, reflow-to-fit opt-in, docs, glyph audit, and refreshed PNG goldens. Verified focused behavior tests: 17 passed; glyph plus Artifacts visual subset: 112 passed; no .notdef markers found. Full visual and just check still have unrelated failures recorded as PROPOSED FOLLOW-UP notes on this phase.

[2026-08-13T14:39:12Z · sase-kv.5] Verified focused behavior tests (17 passed), glyph and Artifacts visual subset (112 passed), and no missing-glyph markers; unrelated full-gate failures were recorded as proposed follow-ups.

## Dependencies

- **Depends on:** [sase-kv.2](sase-kv.2.md) ✓ · ⧖ 2026-08-13
- **Depends on:** [sase-kv.3](sase-kv.3.md) ✓ · ⧖ 2026-08-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-kv.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-kv.5/README.md) | [sase-kv.5](sase-kv.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`7e4ac6d`](https://github.com/sase-org/sase/commit/7e4ac6d7cdfa80680dadea47ee459a663a28e4b0) | feat(ace): show icons in Artifacts tabs | [sase-kv.5](sase-kv.5.md) | 2026-08-13 10:42:44 EDT |
