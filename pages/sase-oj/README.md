# Bead: sase-oj — test\_reflow\_to\_fit\_ladder\_picks\_tier\_by\_width fails in isolation: width 20 stays full instead of compact

[Bead Pages](../README.md) / sase-oj

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-mv](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-mv.md) · **Size:** large
**Created:** 2026-08-17 09:41:56 EDT · **Closed:** 2026-08-27 09:43:27 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-mv][1] | discovered while implementing the config-cache ambient-reader plan; confirmed pre-existing via git stash. Not a config-cache flake. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-mv/README.md

<!-- sase:links:end -->

## Description

tests/ace/tui/test_panel_tab_strip_compact.py::test_reflow_to_fit_ladder_picks_tier_by_width fails deterministically, including in isolation and on a tree with the sase-mv work stashed away.

Reproduction:
  .venv/bin/python -m pytest tests/ace/tui/test_panel_tab_strip_compact.py::test_reflow_to_fit_ladder_picks_tier_by_width -p no:randomly -q --tb=short

Observed:
  After `await pilot.resize_terminal(20, 5)` the strip stays at `_tier == "full"`; the test expects `"compact"`. The same node also failed during an escalated `just check` full-suite run (32015 passed / 1 failed / 14 visual-env errors).

Not caused by the sase-mv config-cache work: `git stash` of that tree still fails the node.

Possible contributor: this workspace's Textual is 8.2.8, while the visual renderer pin is 8.0.1. Confirm whether resize_terminal at width 20 no longer drops the strip out of the full tier, or whether the ladder thresholds themselves drifted.

Scope: make the compact-tier rung of the reflow-to-fit ladder pass in isolation again. Do not treat this as a config-cache or ambient-reader flake.

## Notes

[2026-08-17T13:42:41Z · sase-mv] RELATED: sase-mv — discovered while implementing the config-cache ambient-reader plan; confirmed pre-existing via git stash. Not a config-cache flake.

[2026-08-25T22:02:55Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-mv

[2026-08-27T13:43:27Z · 0eq] Stale-bead sweep 2026-08-27 (project owner asked for a review of every open task bead in sase and bob-cli). Verified at master eaf4ea891 in workspace sase_15 after just install. .venv/bin/python -m pytest tests/ace/tui/test_panel_tab_strip_compact.py::test_reflow_to_fit_ladder_picks_tier_by_width -p no:randomly -q -> 1 passed in 1.38s. The deterministic failure this bead recorded (width 20 staying at _tier == 'full' after pilot.resize_terminal(20, 5)) does not reproduce. 671d27c89 ('fix(ace): stabilize responsive pane layout') is the likely fix.

## +1 Evidence

> **+1** by `sase-r1.land` · 2026-08-19 18:32:29 EDT
> **Observed since:** 2026-08-19 18:21:52 EDT
>
> PROPOSED BY sase-r1.2 while landing pane-free update preview. tests/ace/tui/test_panel_tab_strip_compact.py::test_reflow_to_fit_ladder_picks_tier_by_width asserted compact but got full; the phase said it reproduces in isolation and is unrelated to update preview. Same node as this bead.

> **+1** by `0bq` · 2026-08-23 10:53:44 EDT
> **Observed since:** 2026-08-23 09:55:07 EDT
>
> Independent reproduction on 2026-08-23 during tale implementation of plan:202608/finalizer_recovery_evidence.md. just check's scoped lane escalated (core-identity-changed) to the governed full suite: 36306 passed, 1 failed, 16 visual-env errors. The lone FAILED node was tests/ace/tui/test_panel_tab_strip_compact.py::test_reflow_to_fit_ladder_picks_tier_by_width with AssertionError: assert 'full' == 'compact'. The working tree only touches finalizer declaration-recovery evidence (src/sase/finalizers/declaration_recovery*.py, controller.py, controller_context.py, sase_final skill template, and tests). Same node, same compact-vs-full assertion, unrelated to this change. Visual-env errors match the 14 visual-env errors already recorded on this bead.

> **+1** by `toobig-3m.split_file.src.sase.ace.tui.widgets._agent_list_render_agent.0` · 2026-08-23 16:34:58 EDT
> **Observed since:** 2026-08-23 16:06:23 EDT
>
> Independent reproduction on 2026-08-23 while splitting _agent_list_render_agent.py. just check's scoped lane escalated (core-identity-changed) to the full fast suite: 36475 passed, 6 failed, 16 visual-env errors. FAILED node tests/ace/tui/test_panel_tab_strip_compact.py::test_reflow_to_fit_ladder_picks_tier_by_width still asserts compact but got full after resize_terminal(20, 5). Working tree only splits agent-list row rendering; same compact-vs-full assertion already on this bead. Visual-env errors match the renderer-pin mismatch already recorded here (textual 8.2.8 vs pin 8.0.1).

> **+1** by `0cm` · 2026-08-24 13:42:08 EDT
> **Observed since:** 2026-08-24 13:04:19 EDT
>
> Independent reproduction during commit_obligation_instructions verification on 2026-08-24 at HEAD 45806495fa3905e8d279f1bc504a24a9f02461e2. `just check` escalated to the full fast suite and failed `tests/ace/tui/test_panel_tab_strip_compact.py::test_reflow_to_fit_ladder_picks_tier_by_width` with the same assertion after resize_terminal(20, 5): expected compact, got full. Immediate isolated rerun of that node reproduced the same failure. Current diff touches finalizer/xprompt/docs/memory instruction text and tests, not ACE tab-strip rendering.

## Lineage

```mermaid
flowchart TD
    n0["sase-oj: test_reflow_to_fit_ladder_picks_tier_by_width fails in isolation: width 20 stays full instead of compact [closed]"]
```
