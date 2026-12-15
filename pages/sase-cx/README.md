# Bead: sase-cx — Flaky: test\_agents\_slow\_tool\_calls\_fold\_levels\_png\_snapshots fails only under full parallel suite

[Bead Pages](../README.md) / sase-cx

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +6 · **↺ Reopened:** ↺4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-cu](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-cu/README.md) · **Size:** small
**Created:** 2026-07-31 19:28:06 EDT · **Closed:** 2026-10-26 13:59:55 EDT

## Previously Closed

> ↺ Closed 2026-08-24T17:30:10Z · done
>
> Fixed by 72f93fb1f 'fix: stabilize visual closeout and verification gates' (2026-08-21), which added semantic readiness waits for the agents frames. tests/ace/tui/visual/test_ace_png_snapshots_agents_slow_tools.py replaced wait_for_visual_idle with wait_for_state on _slow_tool_section_and_footer_ready (active slow-tool section plus populated footer) before each capture, so the snapshot no longer races an unconverged render. Verified 2026-08-24 at 45806495f.
>
> Reopened 2026-08-29T14:08:48Z by a +1 from @0g1--1

> ↺ Closed 2026-08-14T14:45:20Z · canceled
>
> Not among the flakes currently blocking the check-full gate; closing stale flake reports in favor of live ones.
>
> Reopened 2026-08-18T18:52:38Z by a +1 from @06l--1

> ↺ Closed 2026-08-05T20:45:07Z · done
>
> (none)
>
> Reopened 2026-08-13T18:11:00Z by a +1 from @zr

> ↺ Closed 2026-08-01T11:57:33Z · canceled
>
> I think we already fixed this.
>
> Reopened 2026-08-05T20:06:40Z by a +1 from @sase-f0

## Description

Discovered while verifying the sase-cu fix (unrelated flaky clipboard-modal test). Ran 'just test' three times in a row on an otherwise clean workspace to confirm the sase-cu fix held under xdist contention. On one of the three runs, this PNG visual-snapshot test failed:

  tests/ace/tui/visual/test_ace_png_snapshots_agents_slow_tools.py::test_agents_slow_tool_calls_fold_levels_png_snapshots

It did not fail on the other two full-suite runs, and was not re-verified in isolation before filing (out of scope for sase-cu, which is specifically about the artifact-file clipboard-copy modal test). Given the visual snapshot suite's known sensitivity to renderer/font timing and CPU contention (see just/CLAUDE.md notes on `.pytest_cache/sase-visual/` artifacts and the CI ratio-only drift tolerance), this may be resource-contention-driven rendering nondeterminism under xdist rather than a real regression — worth someone re-running the dedicated visual suite (`just test-visual`) under load and inspecting `.pytest_cache/sase-visual/` actual/expected/diff artifacts to confirm before concluding it's a timing flake vs. a real snapshot drift.

## Notes

[2026-08-05T20:45:07Z · sase-cx] Verified at master 7ba83b1e1: the named test (test_agents_slow_tool_calls_fold_levels_png_snapshots) is NOT a real regression — it is resource-contention-driven rendering/wait-timeout nondeterminism, matching the bead's hypothesis.

Evidence:
- `just test-visual -- tests/.../test_ace_png_snapshots_agents_slow_tools.py`: 1 passed in 8.48s (clean isolation baseline).
- Two independent full runs of `SASE_VISUAL_CONTENTION_WORKERS=18 just test-visual-contention` (taskset -c 0,1, 2-CPU-pinned oversubscription, 407 items each): the named test passed cleanly both times. Each run produced exactly 1 failure out of 407, but a DIFFERENT visual test each time — test_agents_lane_neighbors_above_sase_context_png_snapshot (538.87s run), then test_agents_collapsed_panel_png_snapshot (496.18s run). Both failures were `AssertionError: Timed out after 15.00s waiting for ...` (an SVG-sentinel wait, then a footer-state wait) with no `.pytest_cache/sase-visual/` diff artifact produced for either — i.e. genuine async-wait timeouts under CPU contention, not pixel/content drift.
- This "whack-a-mole, different node each contention run, passes cleanly in isolation" signature is the same shape already tracked by umbrella task sase-ct, which the owner closed today (2026-08-05T19:19:38Z) as canceled: "This is an old bead. Let's not re-open this." Per that explicit direction, I did not file a new follow-up task or +1 sase-ct for this recurrence — recording the evidence here instead since sase-cx itself wasn't part of that consolidation (it was in_progress/reserved to me at triage time).

Conclusion: no code change needed for this bead's named test; closing as confirmed timing flake under genuine host contention, consistent with prior EVIDENCE entries from sase-e9 and sase-f0 on this same bead.

[2026-08-14T14:45:20Z · 013] Triage sweep 2026-08-14 (master 443566f7d, workspace sase_13). Ran 'tools/selection_health --fail-on-new-flake' against the durable store (901 scoped + 922 full-lane records, 30-day retention). It names exactly 12 reproducible flakes exceeding tests/reproducible_flake_baseline.txt, and none of these beads' nodes are among them: not test_agents_slow_tool_calls_fold_levels_png_snapshots (sase-cx), not the four test_ace_png_snapshots_agents_retry_e2e.py nodes (sase-dc), and not the three tests/monitor/test_monitor_supervise.py rows (sase-lk, whose nodes still exist and still collect). sase-cx and sase-dc were single unreproduced full-suite observations from 2026-07-31/08-01. The live gate debt is tracked by sase-jq (5 of the 12 nodes) and sase-lc (the dirty-workspace mechanism). Refile with a +1 carrying a fresh failing record if any of these resurfaces.

[2026-08-29T14:12:11Z · 0g1--1] FOLLOW-UP (0g1 monitor turn, 2026-08-29): Restoring _slow_tool_section_and_footer_ready does not recover the golden. Isolated rerun then timed out after 15.00s waiting for 'slow-tool section with loaded tools footer'; last frame still showed ○ files / ○ tools. The filled-footer wait therefore cannot pass: _has_tools_content never becomes true on this node, on HEAD or on the gate-runtime tree. Reverted the wait restore. This is a stale golden vs current INFO-mode footer (not a gate-shell runtime delta; family-panel gate goldens already updated separately).

[2026-09-10T10:41:25Z · sase-x7.5.1.3] residual-format-proofs (sase-x7.5.1.3): assigned size=small. Root cause is precisely diagnosed in note #3/the 0g1--1 EVIDENCE entry: 442d1d4e7 (2026-08-25) removed the _slow_tool_section_and_footer_ready wait while rebaselining goldens, so the golden's filled '\xe2\x97\x8f tools' state can no longer be reliably awaited; the fix is to restore a footer-ready wait whose regex also matches the merged '\xe2\x97\x8f tools' text node. Verified via git log that no commit since 442d1d4e7 has touched tests/ace/tui/visual/test_ace_png_snapshots_agents_slow_tools.py, so this diagnosed, narrowly-scoped fix is still outstanding and directly implementable, per sase/memory/sase_sizes.md.

[2026-10-26T17:59:55Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. Test rewritten in 742c1df38b/a674dc91f1 (2026-09-24 deck cutover) to prime the shared mtime cache so header and tools indicator share source state; at HEAD 60832648be `tools/run_pytest visual tests/ace/tui/visual/test_ace_png_snapshots_agents_slow_tools.py` -> 1 passed (14s). Last +1 (2026-09-20, deterministic isolation failure) predates the rewrite; visual lane is not in the durable store so no contention evidence either way.

## +1 Evidence

> **+1** by `sase-f0` · 2026-08-05 16:06:40 EDT
>
> Independent recurrence on 2026-08-05 at master 5daa94ff7 + local sase-f0 bead-conflict changes. Full 'just check' (pytest -n 4) failed exactly two nodes: tests/ace/tui/visual/test_ace_png_snapshots_agents_slow_tools.py::test_agents_slow_tool_calls_fold_levels_png_snapshots and tests/test_bead/test_cli_work_contention_regressions.py::test_concurrent_bead_mutations_wait_past_the_old_lock_timeout - the same pair sase-e9 recorded. Both passed immediately in isolation (slow-tools visual 8.77s, bead contention 3.66s call vs 52.74s under load), and a clean full 'just test-visual' passed 407/407 on rerun after one earlier full-visual run failed only this node. Caveat on load: a second full 'just check' for an unrelated workspace (sase_14) was running concurrently on the same host, so this is oversubscription rather than idle-host nondeterminism. Changed code is confined to bead event-stream conflict resolution and touches no TUI rendering.

> **+1** by `zr` · 2026-08-13 14:11:00 EDT
> **Observed since:** 2026-08-13 14:11:00 EDT
>
> Independent post-close recurrence on 2026-08-13 while verifying unrelated Artifacts split-mode UI work. The exact node tests/ace/tui/visual/test_ace_png_snapshots_agents_slow_tools.py::test_agents_slow_tool_calls_fold_levels_png_snapshots timed out waiting for the loaded tools footer in the full just test-visual run, in a two-node focused rerun, and again with SASE_PYTEST_WORKERS=1. The serial run reached active_section_identity == slow-tool-calls but the footer stayed '○ tools' for the entire 15s semantic wait. This is now deterministic in isolation on a tree containing sase-cx's prior close, not merely host-contention drift. The current diff only adds Artifacts split sizing, badge, keymap actions, docs, and snapshots; it does not touch Agents prompt panels, slow-tool sources, or footer selection.

> **+1** by `06l--1` · 2026-08-18 14:52:38 EDT
> **Observed since:** 2026-08-18 14:52:38 EDT
>
> Independent post-close recurrence on 2026-08-18 while verifying the unrelated beads_detail_drop_readiness_row tale (tree already contains this bead's 2026-08-14 close).
>
> just test-visual with 4 workers failed tests/ace/tui/visual/test_ace_png_snapshots_agents_slow_tools.py::test_agents_slow_tool_calls_fold_levels_png_snapshots: timed out after 15.00s waiting for 'loaded tools footer'. Last frame still showed empty footer circles (○ files ○ tools), matching the prior '○ tools' signature.
>
> Serial rerun on the same tree (SASE_PYTEST_WORKERS=1 just test-visual -- that node plus five siblings) passed this node in 4.60s. This is again the contention-only tools-footer wait, not a Beads-detail regression. Did not change any goldens or wait helpers.

> **+1** by `06j.f0` · 2026-08-18 16:29:30 EDT
> **Observed since:** 2026-08-18 15:47:23 EDT
>
> Independent reproduction 2026-08-18 while implementing the tribe-panel running-monitor gear badge (docs/ace.md, docs/monitors.md, src/sase/ace/tui/actions/agents/_display_panel_titles.py, src/sase/ace/tui/widgets/_agent_list_styling.py, plus their tests -- unrelated to this test file). 'just test-visual --sase-update-visual-snapshots' failed on test_agents_slow_tool_calls_fold_levels_png_snapshots; re-running the same test alone via 'tools/run_pytest visual <node_id>' on both a clean master checkout and the current tree passed both times. Confirms full-parallel-only flakiness; did not investigate further.

> **+1** by `0g1--1` · 2026-08-29 10:08:48 EDT
> **Observed since:** 2026-08-29 10:08:48 EDT
>
> Observed since: 2026-08-29T13:58:07Z
> Independent post-close recurrence on 2026-08-29 while landing plan:202608/gate_shell_runtime.md (tree already contains this bead's 2026-08-24 close at 72f93fb1f).
>
> just test-visual (14 workers) failed only
> tests/ace/tui/visual/test_ace_png_snapshots_agents_slow_tools.py::test_agents_slow_tool_calls_fold_levels_png_snapshots
> on agents_slow_tool_calls_level_1_120x40.png: 124/1520532 changed pixels
> (111 material). Crop of expected vs actual is confined to the prompt-panel
> tools-availability indicator: golden ● tools (cyan filled, _has_tools_content)
> vs actual ○ tools (dim empty). Agent-list runtime suffix is unchanged (10m).
> This is not a gate-shell family-runtime delta.
>
> The same node then failed in isolation (just test-visual -- that node, 4.80s
> call, same 124-pixel footer delta) on both this dirty tree AND a clean HEAD
> stash. So it is no longer contention-only.
>
> Root cause of the wait gap: 442d1d4e7 (2026-08-25, after this bead's close)
> removed _slow_tool_section_and_footer_ready / _active_tools_footer_visible
> while rebaselining goldens. The golden still encodes ● tools. This turn
> restores the footer-ready wait with a regex that also matches a merged
> '● tools' text node.
>
> Gate-runtime product code is unrelated (agent_time.py aggregation only).

> **+1** by `0s.f0--code` · 2026-09-20 12:02:43 EDT
> **Observed since:** 2026-09-20 07:35:11 EDT
>
> Independently reproduced 2026-09-20 in workspace sase_16 at master d949f060e: test_agents_slow_tool_calls_fold_levels_png_snapshots fails on a pristine tree in isolation (a targeted run of only 7 visual test files, 74s, no full-suite xdist contention), so here it is not limited to the full parallel suite. Nine sibling agents-panel nodes failed in the same run (see sase-13v).

## Lineage

```mermaid
flowchart TD
    n0["sase-cx: Flaky: test_agents_slow_tool_calls_fold_levels_png_snapshots fails only under full parallel suite [closed]"]
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-cx](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-cx/README.md) | [sase-cx](README.md) | 0 |
