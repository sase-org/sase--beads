# Bead: sase-19e — Changing a deck while zoomed is lost when Z restores the zoom snapshot: widget shows the new deck, state keeps the old one

[Bead Pages](../README.md) / sase-19e

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.1p.f0` · **Size:** small
**Created:** 2026-09-25 12:13:47 EDT

## Description

In the Agents deck area, change a panel's deck (or its preferred Main card) while a panel is zoomed (`Z`), then press `Z` again to restore. The restored state's panels come from the stale `zoom_snapshot`, so the persisted/logical state names the old deck while the widget still shows the new one.

Repro (mounted `AgentDetail` in a pilot app, paged render mode, any DONE agent with an artifact dir):

1. `detail.toggle_deck_split(DeckLayout.TOP_BOTTOM)`; `detail.show_deck(0, DeckId.MAIN)`; `detail.show_deck(1, DeckId.FILES)` (focus lands on panel 1).
2. `detail.toggle_deck_zoom()` (`Z`).
3. `detail.cycle_focused_deck(1)` (`Ctrl+N`): panel 1 now shows TOOLS.
4. `detail.toggle_deck_zoom()` (`Z` again).

Observed after step 4: `area.panel(1).deck` is `DeckId.TOOLS` (the widget) but `area.state.panels[1].deck` is `DeckId.FILES` (the restored snapshot). Verified on master at ea25ee2bf plus the unmerged deck-picker other-panel change, which does not touch this path.

Root cause: `with_panel_deck` and `with_preferred_card` in `src/sase/ace/tui/widgets/decks/model.py` use `dataclasses.replace(state, panels=...)`, which updates the zoomed state's `panels` but leaves `zoom_snapshot` untouched. `_exit_zoom` in `src/sase/ace/tui/widgets/decks/layout.py` then returns `state.zoom_snapshot` verbatim, discarding those edits. The same loss applies to a preferred card changed with `Ctrl+J` / `Ctrl+K` while zoomed.

Suggested fix: on `Z` restore, keep the snapshot's layout, ratio, and `nodes_collapsed` but take the current `panels` and `focused`. `exit_zoom_keeping_panels` in `layout.py` (added by the deck-picker other-panel change) already implements exactly that; `_exit_zoom` / `toggle_zoom` could delegate to it. Existing `test_zoom_round_trip_restores_snapshot_exactly` still holds because unchanged panels round-trip identically. Add a pilot regression test for the repro above.

---

\## Bug

- **Location:** `src/sase/ace/tui/widgets/decks/model.py:with_panel_deck / with_preferred_card (zoom_snapshot not updated); src/sase/ace/tui/widgets/decks/layout.py:_exit_zoom`

In the Agents deck area, change a panel's deck (or its preferred Main card) while a panel is zoomed (`Z`), then press `Z` again to restore. The restored state's panels come from the stale `zoom_snapshot`, so the persisted/logical state names the old deck while the widget still shows the new one.

Repro (mounted `AgentDetail` in a pilot app, paged render mode, any DONE agent with an artifact dir):

1. `detail.toggle_deck_split(DeckLayout.TOP_BOTTOM)`; `detail.show_deck(0, DeckId.MAIN)`; `detail.show_deck(1, DeckId.FILES)` (focus lands on panel 1).
2. `detail.toggle_deck_zoom()` (`Z`).
3. `detail.cycle_focused_deck(1)` (`Ctrl+N`): panel 1 now shows TOOLS.
4. `detail.toggle_deck_zoom()` (`Z` again).

Observed after step 4: `area.panel(1).deck` is `DeckId.TOOLS` (the widget) but `area.state.panels[1].deck` is `DeckId.FILES` (the restored snapshot). Verified on master at ea25ee2bf plus the unmerged deck-picker other-panel change, which does not touch this path.

Root cause: `with_panel_deck` and `with_preferred_card` in `src/sase/ace/tui/widgets/decks/model.py` use `dataclasses.replace(state, panels=...)`, which updates the zoomed state's `panels` but leaves `zoom_snapshot` untouched. `_exit_zoom` in `src/sase/ace/tui/widgets/decks/layout.py` then returns `state.zoom_snapshot` verbatim, discarding those edits. The same loss applies to a preferred card changed with `Ctrl+J` / `Ctrl+K` while zoomed.

Suggested fix: on `Z` restore, keep the snapshot's layout, ratio, and `nodes_collapsed` but take the current `panels` and `focused`. `exit_zoom_keeping_panels` in `layout.py` (added by the deck-picker other-panel change) already implements exactly that; `_exit_zoom` / `toggle_zoom` could delegate to it. Existing `test_zoom_round_trip_restores_snapshot_exactly` still holds because unchanged panels round-trip identically. Add a pilot regression test for the repro above.


Ctrl+N / Ctrl+P (and the picker, and Ctrl+J / Ctrl+K card choices) made while zoomed are silently reverted in the layout state when the zoom ends: the panel keeps showing the new deck but the state (and the deck-state file `~/.sase/ace_agents_deck_state.json` saved from it) says the old one. Later state-driven repaints then show the old deck, and the next restart restores it. Low severity; found while implementing the deck-picker other-panel plan.

## Lineage

```mermaid
flowchart TD
    n0["sase-19e: Changing a deck while zoomed is lost when Z restores the zoom snapshot: widget shows the new deck, state keeps the old one [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-17d.12.land][1] | Need whether the zoomed-deck bug is unfinished epic work | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17d.12.land/README.md

<!-- sase:referenced-by:end -->
