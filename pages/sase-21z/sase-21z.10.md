# Bead: sase-21z.10 — Measure the epic against R1 and R3 and record follow-ups

[Bead Pages](../README.md) / [sase-21z](README.md) / sase-21z.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7g.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7g.plan.md) · **Assignee:** `sase-21z.10` · **Size:** small
**Created:** 2026-12-21 08:52:09 EST · **Closed:** 2026-12-21 14:47:10 EST
**Plan:** [202612/agents\_tab\_auto\_refresh.md](https://github.com/sase-org/sase--plans/blob/main/202612/agents_tab_auto_refresh.md)

## Description

live-verify: verification only, so no commit is expected. Run the trace, j/k, and delta-prep benches against R1/R3, report any absolute misses, write the user's post-restart checklist (R7), and record the epic's follow-ups as PROPOSED FOLLOW-UP notes.

## Notes

[2026-12-21T19:46:12Z · sase-21z.10] Verification: `uv run pytest -s -m slow tests/perf/bench_agents_delta_prep_dismissed.py` passed: dismissed-80k p50 103.7 ms, p95 113.0 ms, max 118.0 ms (150 ms budget). `uv run pytest -q tests/ace/tui/test_agents_delta_latency.py` passed: 11 tests, including mounted index-only drift and real timer. Trace bench (`uv run pytest -s -m slow tests/perf/bench_tui_trace.py`) completed 3 passed / 4 failed; failures are blocked by stale installed sase_core_rs missing agent_artifact_list_wire_schema_version during TUI startup. The plain pytest invocation also lacked rich. Results cannot be compared reliably with R1/R3 until the local extension is rebuilt.

[2026-12-21T19:46:23Z · sase-21z.10] R7 post-restart checklist for the user: Restart the TUI (reinstall through /sase_gate first if the core extension needs rebuilding). With SASE_TUI_TRACE=1, confirm quiet ticks show surfaces_reloaded=0 and a marker rewrite becomes artifact_delta_load within the SLO. Check refresh.manual_fixed trends toward 0/day, agents_refresh falls toward 3 or fewer per 1,000 actions, j/k p95 stays below 16 ms with SASE_TUI_PERF=1, and idle CPU matches the perf-runbook recipe.

[2026-12-21T19:46:32Z · sase-21z.10] PROPOSED FOLLOW-UP: Rebuild the workspace sase_core_rs extension, then rerun trace and j/k benches against the recorded R1/R3 baselines — current trace run fails during TUI startup because the installed extension lacks agent_artifact_list_wire_schema_version.

[2026-12-21T19:46:56Z · sase-21z.10] j/k bench: `uv run pytest -s -m slow tests/ace/tui/bench_tui_jk.py` recorded next p95 14.30 ms, prev p95 11.70 ms at 11k roots; next max was a 334.75 ms outlier. Warm archive open median 85.4 ms against 100 ms budget. TUI-backed scenarios also encounter the stale extension binding failure noted above.

[2026-12-21T19:47:10Z · sase-21z.10] Recorded delta-prep and mounted freshness results, j/k and trace bench outcomes, R7 post-restart checklist, and stale-extension rerun follow-up; epic-symbol check is clear.

## Dependencies

- **Depends on:** [sase-21z.9](sase-21z.9.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21z.10](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.10/README.md) | [sase-21z.10](sase-21z.10.md) | 0 |
