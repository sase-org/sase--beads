# Bead: sase-1ye — 20 Agents-tab and question-panel PNG goldens no longer match on master

[Bead Pages](../README.md) / sase-1ye

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xx.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xx.land.md) · **Size:** large
**Created:** 2026-12-14 09:59:40 EST

## Description

Proposed by sase-1xx.6 note #3 (epic sase-1xx). The land agent confirmed it is not from that epic: on the pre-epic commit c341e1a305 the same question, jump, deck and waiting-child images drift, and Full CI run 49181237300 reports jump-panel and deck drift too.

Drifting at 370040eb26 (targeted check, 58 unchanged): agents_deck_blocks_{paged_newest,spread_landing}, agents_deck_view_{auto_page_blocks,fixed_page_cards,fixed_spread,split_narrow,split_spread_paged}, agents_jump_panel_{collapsed_in_flight_mix,collapsed_two_digit_overflow,expanded,layered_wave_dividers at 120x40, 80x40 and 60x40}, agents_runner_slot_waits, agents_runner_slot_waits_by_status, agents_tribe_panel_prompts_{glance,inspect}, agents_waiting_session_child, question_copy_panel_dark, question_copy_panel_no_snippets_dark.

Find which commit changed each group and whether the new look is intended before updating any golden.

---

\## CI failure

- **Node:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_jump_panel.py::test_jump_panel_expanded_png_snapshot`

The same 20 images differ on the first pass and on the serial recapture, on two commits on athena, and jump-panel and deck images also differ in hosted CI.

## +1 Evidence

> **+1** by `research.9b.plan--code` · 2026-12-14 20:57:17 EST
> **Observed since:** 2026-12-14 19:27:26 EST
>
> Independent repro on master 936e015faa (unchanged tree, git-stashed): targeted 'TZ=UTC just test-visual -- tests/ace/tui/visual/test_ace_png_snapshots_agents.py::test_runner_slot_wait_rows_and_queue_detail_png_snapshot' reports check drift, updated=2 (agents_runner_slot_waits_120x40, agents_runner_slot_waits_by_status_120x40). The actual frame has a wider agent-list pane and narrower detail pane than the golden. Found while landing plan 202612/tool_runs_expanded_header_parity.md, whose changes do not touch these renders.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ye: 20 Agents-tab and question-panel PNG goldens no longer match on master [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.9b.plan--code][1] | Check whether runner_slot_waits golden drift is already covered | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.9b.plan.md

<!-- sase:referenced-by:end -->
