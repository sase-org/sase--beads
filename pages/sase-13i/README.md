# Bead: sase-13i — Stop the Agents-tab @epic tribe panel from flickering

[Bead Pages](../README.md) / sase-13i

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0ns](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0ns.md) · **Assignee:** `sase-13i.land`
**Created:** 2026-09-19 10:43:11 EDT
**Plan:** [202609/epic\_tribe\_panel\_flicker.md](https://github.com/sase-org/sase--plans/blob/main/202609/epic_tribe_panel_flicker.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/epic_tribe_panel_flicker.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/epic_tribe_panel_flicker.md

<!-- sase:links:end -->

## Description

The Agents-tab @epic tribe panel stays mounted as a tribe-keyed widget across disk applies, proc-shell sync, bounded loads, and sibling-tribe occupancy churn: one logical apply publishes one roster, incomplete bounded loads never delete by omission, and a standing filter query no longer forces a full rebuild of untouched panels.

## Notes

[2026-09-20T12:07:11Z · 0nv--code] DISCOVERED ISSUE: tests/ace/tui/test_lazy_tier2_reconcile_apply.py::test_changed_query_incomplete_load_after_reconcile_rearms fails deterministically at master 244442ee8 with 'assert True is False' on app._agents_seen_complete_history (test line 210). Attributed by running the node in a detached worktree per commit: it PASSES at 65c8169f9 and FAILS at 9231c9352, the commit for phase sase-13i.3 ('stop incomplete bounded loads from replacing a larger cache'), which changed _loading_apply.py so that 'the complete-history latch clears only on a committed-query change' but did not touch this test. The test builds FakeAgentApp(query='status:FAILED'), latches complete history under that key, then applies a tier1 incomplete load carrying history_query_key='model:gpt-5' and still expects the latch to clear. Either the test encodes the old latch semantics and needs updating, or the new apply path wrongly ignores a differing history_query_key; that decision belongs to this epic. Found while verifying an unrelated change; not a flake (fails alone, 1.2s, 3 runs).

[2026-09-20T14:28:07Z · 0o0] DISCOVERED ISSUE: two Agents-tab PNG snapshot tests were broken by phase sase-13i.2 (45a7895b6, "key AgentList widgets by tribe and skip sibling rebuilds"). Found and bisected 2026-09-20 in workspace sase_32 while verifying the sase-11y.7 gate repair; not caused by the Services tab.

1. tests/ace/tui/visual/test_ace_png_snapshots_agents_panels.py::test_agents_collapsed_panel_png_snapshot: PASSES at 45a7895b6^, FAILS at 45a7895b6 (golden agents_collapsed_panel_jump_hints_120x40.png, 105959/1520532 px = 6.97% changed). At master 6087c0a8e it fails earlier, at line 364, with `assert all(f"[{hint}]" in chop_render for hint in fold_hints.values())` False: the collapsed-panel jump-mode render no longer contains the expected `[<hint>]` fragments.
2. tests/ace/tui/visual/test_ace_png_snapshots_agents_clans.py::test_queued_clan_counts_png_snapshot: at 45a7895b6 and at 6087c0a8e it raises `textual.css.query.NoMatches: No nodes match '#agent-list-panel' on Screen(id='_default')` from `page.app.query_one("#agent-list-panel", AgentList)` (test line 53). At 45a7895b6^ it does not raise (only a 476 px / 0.031% golden mismatch). src/sase/ace/tui/actions/agents/_display_helpers.py now says named tribes use `agent-list-panel-{public_tribe_name}` instead of the main-panel id, so the test's selector no longer matches. Whether the test or the layout is wrong is for the epic to decide; do not just regenerate the golden. Expect the residual 476 px drift seen at 45a7895b6^ to remain after the selector is fixed.

Reproduce (governed lane, both fail): just fix-tui-screenshots --check -- -k "test_agents_collapsed_panel_png_snapshot or test_queued_clan_counts_png_snapshot". Bisect replay: detached worktrees at 45a7895b6^ and 45a7895b6 with `PYTHONPATH=<wt>:<wt>/src <sase_32>/.venv/bin/python -m pytest -o addopts=--import-mode=importlib -m visual -p no:randomly -n0 -k <nodes> <the three visual test files>`. Caveat: that replay is not the pinned governed lane, so its small pixel counts are indicative only; the pass-to-fail flip of node 1 and the new NoMatches in node 2 at 45a7895b6 are the attribution evidence. Separate from this, sase-13n (test_lazy_tier2_reconcile_apply) is the already-noted 13i.3 regression; the two retry e2e nodes test_real_fakey_* fail at every commit probed and are filed as sase-13v.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-13i.1](sase-13i.1.md) | Publish one aggregate roster per disk apply | ✓ closed | medium | 2026-09-19 | 1 | 1 |
| [sase-13i.2](sase-13i.2.md) | Key AgentList widgets by tribe and stop blanking untouched panels | ✓ closed | medium | 2026-09-19 | 1 | 1 |
| [sase-13i.3](sase-13i.3.md) | Stop incomplete bounded loads from replacing a larger cache | ✓ closed | medium | 2026-09-19 | 1 | 1 |
| [sase-13i.4](sase-13i.4.md) | Prove panel stability on the live host with traces | ◐ in_progress | medium | 2026-09-19 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-13i: Stop the Agents-tab @epic tribe panel from flickering [in_progress]"]
    n1["sase-13i.1: Publish one aggregate roster per disk apply [closed]"]
    n2["sase-13i.2: Key AgentList widgets by tribe and stop blanking untouched panels [closed]"]
    n3["sase-13i.3: Stop incomplete bounded loads from replacing a larger cache [closed]"]
    n4["sase-13i.4: Prove panel stability on the live host with traces [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n3
    n1 -.-> n4
    n2 -.-> n4
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-13i.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-13i.1/README.md) | [sase-13i.1](sase-13i.1.md) | 1 |
| [bbugyi200.athena.sase-13i.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-13i.2/README.md) | [sase-13i.2](sase-13i.2.md) | 1 |
| [bbugyi200.athena.sase-13i.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-13i.3/README.md) | [sase-13i.3](sase-13i.3.md) | 1 |
| [bbugyi200.athena.sase-13i.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-13i.4/README.md) | [sase-13i.4](sase-13i.4.md) | 1 |
| [bbugyi200.athena.sase-13i.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-13i.land/README.md) | [sase-13i](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`9831ab6`](https://github.com/sase-org/sase/commit/9831ab623c039e3b90730aa30129f256328bf26f) | feat(tui): publish one aggregate Agents roster per disk apply | [sase-13i.1](sase-13i.1.md) | 2026-09-19 12:23:33 EDT |
| sase | [`45a7895`](https://github.com/sase-org/sase/commit/45a7895b6b98360ac447352a570c75ca1ea7a180) | feat(tui): key AgentList widgets by tribe and skip sibling rebuilds | [sase-13i.2](sase-13i.2.md) | 2026-09-19 12:54:53 EDT |
| sase | [`9231c93`](https://github.com/sase-org/sase/commit/9231c9352aef2002b152da037905c3d0f662d46c) | fix(tui): stop incomplete bounded loads from replacing a larger cache | [sase-13i.3](sase-13i.3.md) | 2026-09-20 06:49:50 EDT |
| sase | [`d949f06`](https://github.com/sase-org/sase/commit/d949f060ef74ebe8aa5cb3867640287737b159f4) | test(tui): guard session-sticky epic widget on empty apply | [sase-13i.4](sase-13i.4.md) | 2026-09-20 07:34:40 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1fj--code][1] | Check whether an active Agents-tab epic owns the reproduced focus-test fixture failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1fj.md

<!-- sase:referenced-by:end -->
