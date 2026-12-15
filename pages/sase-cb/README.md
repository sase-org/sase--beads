# Bead: sase-cb — Fix flaky slow-tool fold visual snapshot

[Bead Pages](../README.md) / sase-cb

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +3 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-31 10:53:43 EDT · **Closed:** 2026-08-05 14:59:24 EDT

## Previously Closed

> ↺ Closed 2026-07-31T15:47:08Z · done
>
> (none)
>
> Reopened 2026-08-02T16:25:52Z by a +1 from @s4

## Description

The full parallel just check run failed tests/ace/tui/visual/test_ace_png_snapshots_agents_slow_tools.py::test_agents_slow_tool_calls_fold_levels_png_snapshots after 24,874 passes. The exact test passed immediately when rerun through just test-visual, indicating a contention/order-dependent visual flake unrelated to the LLM registry refactor. Investigate convergence or shared-state isolation under the default four-worker full suite.

## Notes

[2026-07-31T15:47:08Z · sase-cb] Stabilized the slow-tool fold visual fixture by priming its tool-source cache before ACE mounts, waiting for the loaded tools footer, and converging each call-after-refresh section-navigation retry before issuing another key. Verified the targeted four-worker PNG snapshot, 10 additional four-worker reruns, and the full just check default four-worker lane.

[2026-07-31T15:48:13Z · sase-cb] Post-completion verification: targeted four-worker PNG snapshot passed, 10 additional four-worker reruns passed, and full just check passed with the default four-worker test lane.

## +1 Evidence

> **+1** by `s4` · 2026-08-02 12:25:52 EDT
>
> Recurrence on 2026-08-02 during the Statistics seven-view implementation: full just check failed tests/ace/tui/visual/test_ace_png_snapshots_agents_slow_tools.py::test_agents_slow_tool_calls_fold_levels_png_snapshots, unrelated to the Statistics UI changes. The exact visual node passed immediately afterward in isolation with .venv/bin/python -m pytest -n 0 -m visual (4.26s call, 5.04s total), so the full-suite contention/order-dependent slow-tools PNG flake appears to have recurred after the prior stabilization.

> **+1** by `toobig-1f.split_file.src.sase.axe.run_agent_exec_finalize.0` · 2026-08-02 15:11:43 EDT
>
> Independent recurrence on 2026-08-02 while verifying the run_agent_exec_finalize module split: full just check with 28 xdist workers failed tests/ace/tui/visual/test_ace_png_snapshots_agents_slow_tools.py::test_agents_slow_tool_calls_fold_levels_png_snapshots as the sole failure after 25,526 passes and 7 skips; the exact visual node passed immediately afterward with one worker (4.56s call, 7.94s total). The refactor touched only run-agent finalization modules, confirming the contention/order-dependent visual flake remains reproducible after prior stabilization.

> **+1** by `sase-ez.land` · 2026-08-03 17:37:42 EDT
>
> Independent reproduction during the sase-ez epic land audit on 2026-08-03 at HEAD 943ffd0d3. Full 'just check' failed tests/ace/tui/visual/test_ace_png_snapshots_agents_slow_tools.py::test_agents_slow_tool_calls_fold_levels_png_snapshots after 25,774 passes / 7 skips, in the same run that also flaked the two artifact-file facade nodes tracked by sase-eg. The test passed immediately on isolated rerun through 'just test-visual -- tests/ace/tui/visual/test_ace_png_snapshots_agents_slow_tools.py' (1 passed in 9.48s, 4.50s call). Four other agent workspaces were running full suites concurrently. This is the third independent report and it reproduces on code unrelated to the LLM registry refactor, confirming a host-contention/order-dependent visual flake rather than a regression.

## Lineage

```mermaid
flowchart TD
    n0["sase-cb: Fix flaky slow-tool fold visual snapshot [closed]"]
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-cb](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-cb/README.md) | [sase-cb](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`e9ae2db`](https://github.com/sase-org/sase/commit/e9ae2dbacd07a438f11fcb6980c32e2bf1efd311) | test: stabilize slow-tool fold visual snapshot | [sase-cb](README.md) | 2026-07-31 11:48:41 EDT |
