# Bead: sase-19z — Stale Agents-deck PNG goldens after the deck picker and titled-separator scroll landings (agents\_fleet\_\* x2, agents\_decks\_context\_reply\_no\_files)

[Bead Pages](../README.md) / sase-19z

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17x.13.10.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17x.13.10.land/README.md) · **Size:** small
**Created:** 2026-09-25 20:51:05 EDT · **Closed:** 2026-10-26 13:53:34 EDT

## Description

Found by the sase-17x.13.10 land agent's full `just test-visual` runs on master
7cb835953 (run dirs `.pytest_cache/sase-visual/runs/9449fcad3a9144099623213debd5bf8c`
and `6606f0df79a248278efb247510e615da` in the sase_41 workspace). Three Agents-deck PNG
goldens are stale because later landings changed their rendered content and never
regenerated them. None of this is Command Line code.

- `agents_fleet_loaded_zero_results_120x40` and `agents_fleet_unavailable_120x40`
  (`tests/ace/tui/visual/test_ace_png_snapshots_agents_fleet.py:270`): the empty-deck
  hint now reads `p pick deck · Ctrl+N/Ctrl+P cycle decks` where the golden has
  `Ctrl+N next deck · Ctrl+P previous deck`. Source: ce1336eec (Agents deck picker on
  `pick_deck`).
- `agents_decks_context_reply_no_files_120x40`
  (`tests/ace/tui/visual/test_ace_png_snapshots_agents_decks.py:188`): the Reply card
  now scrolls onto its titled `◆ Reply` separator, shifting AGENT CHAT down one row.
  Source: 59bf17d53 (sase-17d.12.2, scroll spread Ctrl+J onto the titled separator).

Fix: `just fix-tui-screenshots -- <the three node IDs>`, then inspect that each diff is
only the change above.

---

\## CI failure

- **Node:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_fleet.py::test_agents_fleet_empty_state_png_snapshots tests/ace/tui/visual/test_ace_png_snapshots_agents_decks.py::test_agents_decks_context_reply_no_files_png_snapshot`

Stable content changes: the drift reproduced identically in a targeted run and in a full run, and each diff is new text or a scroll position that the named commits intentionally changed.

## Notes

[2026-09-26T00:51:31Z · sase-17x.13.10.land] Correction to the node_id field: the fleet goldens come from tests/ace/tui/visual/test_ace_png_snapshots_agents_fleet.py::test_agents_fleet_state_strip_png_snapshots (not test_agents_fleet_empty_state_png_snapshots). The decks node is correct: tests/ace/tui/visual/test_ace_png_snapshots_agents_decks.py::test_agents_decks_context_reply_no_files_png_snapshot.

[2026-10-26T17:53:34Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. The corrected nodes test_agents_fleet_state_strip_png_snapshots and test_agents_decks_context_reply_no_files_png_snapshot both pass on HEAD (TZ=UTC -m visual, 2 passed), so the goldens have since been regenerated; the full visual check was clean on 2026-10-24.

## +1 Evidence

> **+1** by `sase-19x.land` · 2026-09-26 14:29:19 EDT
> **Observed since:** 2026-09-26 14:14:08 EDT
>
> Proposed by sase-19x.3 note #2: both agents_fleet_loaded_zero_results_120x40.png and agents_fleet_unavailable_120x40.png drift on the clean base from the deck-picker key-hint change; same two goldens and cause as this task.

## Lineage

```mermaid
flowchart TD
    n0["sase-19z: Stale Agents-deck PNG goldens after the deck picker and titled-separator scroll landings (agents_fleet_* x2, agents_decks_context_reply_no_files) [closed]"]
```
