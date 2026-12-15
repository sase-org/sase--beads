# Bead: sase-1ii — Agents deck PNG goldens time out: spread\_deck\_sticky and left\_right\_search\_committed never reach their deck state

[Bead Pages](../README.md) / sase-1ii

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1hi.10.7.land` · **Size:** large
**Created:** 2026-10-08 19:11:19 EDT · **Closed:** 2026-10-26 13:57:01 EDT

## Description

\## CI failure

- **Node:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_deck_blocks.py::test_agents_deck_blocks_spread_deck_sticky_png_snapshot`

Both Agents-deck PNG nodes fail every run on master, independent of Plan Decisions work. Proposed by phase bead sase-1hi.10.7.4 (PROPOSED FOLLOW-UP note 1): they failed identically before and after that phase's change (full monitored fix-tui-screenshots run tnqrv4ngx3k2, pre-change, plus targeted rerun b738053c322d4573a44c529237089be9, post-change), and the full run skipped them, so their goldens are unproven.

Re-reproduced by the sase-1hi.10.7 land agent on master 67df4cfba5 with a focused serial run (`.venv/bin/python -m pytest -q -p no:cacheprovider -m visual -k "spread_deck_sticky or left_right_search_committed" tests/ace/tui/visual/test_ace_png_snapshots_agents_deck_blocks.py tests/ace/tui/visual/test_ace_png_snapshots_agents_decks.py`): 2 failed.

- `tests/ace/tui/visual/test_ace_png_snapshots_agents_deck_blocks.py::test_agents_deck_blocks_spread_deck_sticky_png_snapshot`: `AssertionError: Timed out after 15.00s waiting for Small session renders a spread deck` (tests/ace/tui/visual/_ace_png_snapshot_waits.py:42).
- `tests/ace/tui/visual/test_ace_png_snapshots_agents_decks.py::test_agents_decks_left_right_search_committed_png_snapshot`: `wait_for() timed out after 5.0s — predicate never returned True` (src/sase/ace/testing/wait.py:54).

Both time out waiting for an Agents deck layout state, which points to one deck-render or layout-selection change, not load. A fix must also refresh and inspect both goldens.

## Notes

[2026-10-20T23:31:59Z · 9n--3] SUPPLEMENTARY EVIDENCE from completed monitor nfpjaqd6ax35: the six-module visual check reproduces both spread_deck_sticky and left_right_search_committed failures. Loading BOTH original production modules and all six ORIGINAL visual test modules from git HEAD b15cc3fb5b reproduces both failures again (42 passed, 2 failed). Inventories contain the same 46 images: 43 match exactly, a scrollbar-only difference matched on an original-source repeat, and the two remaining differences are prompt-text variants also seen across unchanged-tree captures. No goldens changed. This supplements this session’s prior +1. Detailed original-source method, results, and evidence fingerprints: file:explicit:64a8834f1fb3cda84d4c2398.

[2026-10-20T23:46:59Z · 9n--3] SUPPLEMENTARY EVIDENCE during the deck-focus conflict repair onto fe45b86f28: the split_spread_paged visual node captured two scrollbar positions on unchanged test/source content. Targeted update captured 2 passing tests and applied a 350-pixel scrollbar-only change (bounds x1107..1131, y497..527); targeted check then failed with the node marked unstable after a matching recapture. The generated image was inspected and restored to the committed golden rather than accepting an unstable baseline. This corroborates the original-source scrollbar variation already recorded in note 1. The two focus production modules are executable-AST-identical on both rebase sides.

[2026-10-26T17:57:01Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. Both named nodes (spread_deck_sticky, left_right_search_committed) now pass on HEAD 3/3 runs (TZ=UTC -m visual, 2 passed each time), and the full visual check was clean on 2026-10-24. Phase sase-1jz.3 (IN_PROGRESS since 2026-10-11, no activity since its 10-11 note) still names this bead, so leave a note there when closing.

## Attachments

- 🔒 baseline-search.log · text/plain · 1.25586 KiB (private attachment)
- 🔒 sase-1kx-previous-ci.log · text/plain · 290.72 KiB (private attachment)

## +1 Evidence

> **+1** by `sase-1kx.5.3.land` · 2026-10-14 22:33:39 EDT
> **Observed since:** 2026-10-14 22:15:54 EDT
>
> Independent recurrence discovered while triaging sase-1kx.5.3.2 note #2: Full CI 38650800228 on 2465bc7a1814aff6dcc5232e5218b9a424f843d3 timed out in tests/ace/tui/visual/test_ace_png_snapshots_agents_deck_blocks.py::test_agents_deck_blocks_spread_deck_sticky_png_snapshot at the unchanged 15s wait for Small session renders a spread deck (line 391). The next full run 38653006628 on the same SHA passed all 1366 visual tests, so this occurrence is intermittent rather than proof of a permanently fixed node. Existing causal phase sase-1jz.3 remains open. Failure log 🔒 sase-1kx-previous-ci.log
>
> **Attachments:**
> - 🔒 sase-1kx-previous-ci.log · text/plain · 290.72 KiB (private attachment)

> **+1** by `sase-1m3.land` · 2026-10-19 16:21:12 EDT
> **Observed since:** 2026-10-19 15:53:08 EDT
>
> Independent recurrence reported by phase sase-1m3.12 (note #6, epic sase-1m3 acceptance), triaged by the sase-1m3 land agent: the full just fix-tui-screenshots run on 2026-10-19 (pre-4e5b7d2eb6 master) could not capture tests/ace/tui/visual/test_ace_png_snapshots_agents_decks.py::test_agents_decks_left_right_search_committed_png_snapshot after three attempts, so the run ended 'partial', stale-golden pruning was skipped, and that golden remains unproven. Unrelated to the Statistics work.

> **+1** by `sase-1n7.land` · 2026-10-20 07:55:23 EDT
> **Observed since:** 2026-10-20 07:44:41 EDT
>
> Landing triage of independent phase evidence from sase-1n7.2 note #1 (2026-10-19 20:46 EDT): test_agents_deck_blocks_spread_deck_sticky_png_snapshot timed out waiting for spread_active_card() == reply on both the lock-toggle tree and clean HEAD; targeted update skipped the unchanged golden. Exact existing node; the timeout predates this epic. Relaying phase evidence rather than claiming a fresh lander rerun. Also routed to active owning epic sase-1jz phase .3; no new task.

> **+1** by `9n--2` · 2026-10-20 17:28:23 EDT
> **Observed since:** 2026-10-20 17:21:30 EDT
>
> Independent reproduction during approved deck_split_keeps_focus verification at HEAD b15cc3fb5b: test_agents_decks_left_right_search_committed_png_snapshot times out at the typing/match_spans wait both with the working change and with both changed production modules PLUS the original visual test module loaded from git HEAD through an audited-by-digest diagnostic import hook. Baseline run: 1 failed in 23.37s; exact same 5s predicate timeout. No tracked source or golden was changed for this experiment. Baseline log 🔒 baseline-search.log
>
> **Attachments:**
> - 🔒 baseline-search.log · text/plain · 1.25586 KiB (private attachment)

## Lineage

```mermaid
flowchart TD
    n0["sase-1ii: Agents deck PNG goldens time out: spread_deck_sticky and left_right_search_committed never reach their deck state [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:9n--3][1] | Determine whether the existing split-view scrollbar visual failure is already tracked | 2 |
| read-by | [agent:sase-1kx.2--1][2] | See if agents deck visual timeouts already track these goldens | 1 |
| read-by | [agent:sase-1ou.6.land--3][3] | Check whether the repeated visual-CI failures have an existing canonical owner or retired umbrella | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.9n.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1kx.2.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md

<!-- sase:referenced-by:end -->
