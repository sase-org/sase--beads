# Bead: sase-1bm — Deck-view P transitions on a 14k-line Reply miss the D10 max\<1000ms budget under load; re-measure on a quiet host and fix or guard

[Bead Pages](../README.md) / sase-1bm

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1b1.8.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1b1.8.land.md) · **Size:** large
**Created:** 2026-09-27 17:29:29 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-14x][1] | Host saturation at load 16-22 is why no quiet-host D10 sample exists |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-14x/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1b1.8.2 (D10 P-transition budgets). After the badge-first mitigation (80fbe7020), the standard 5k-line Reply passes all D10 budgets even under load (p50 31-45ms, p95 46-70ms). The pathological 14k-line Reply still fails its `max < 1000ms, no stall-watchdog row` budget under load (loadavg ~19): page_blocks_to_page_cards 2332ms, page_blocks_to_spread 2983ms, page_cards_to_page_blocks 1820ms, with watchdog rows during warmup. Badge p50s were good (39-69ms). Stall stacks put the remaining on-loop cost in Textual's own `Visual.to_strips -> Strip._apply_link_style` walk over ~14k strips during the real body paint (the Rich render is already off-thread).

athena has been at load 16-22 continuously (see sase-14x), so no quiet-host sample exists. Work: re-measure `tests/ace/tui/bench_tui_deck_view.py` (slow marker, run by path) on a quiet host (load < ~4). If max still misses, either cut the on-loop link-style walk (e.g. pre-apply link style off-thread in panel_view_deferred / avoid per-strip link walk) or add the D10 step-3 measured guard explained in the UI and in docs/ace.md "Deck Views", with its threshold taken from the quiet numbers.

---

\## Bug

- **Location:** `src/sase/ace/tui/widgets/decks/panel_view_deferred.py / Textual Strip._apply_link_style on body paint; tests/ace/tui/bench_tui_deck_view.py`

.venv/bin/python -m pytest -m slow tests/ace/tui/bench_tui_deck_view.py (pathological 14k Reply) under load: max 1.8-3.0s on three transitions plus watchdog rows

Pressing P on a very long Reply can freeze the TUI for 2-3s on a loaded host.

## +1 Evidence

> **+1** by `sase-1b1.8.4.land` · 2026-09-27 19:47:00 EDT
> **Observed since:** 2026-09-27 19:22:32 EDT
>
> Phase sase-1b1.8.4.1 measured the standard 5k deck-view bench (tests/ace/tui/bench_tui_deck_view.py), not only the 14k case, under load avg 24. One transition per run missed the 300ms p95 budget: page_blocks_to_spread p95 928ms max 1023ms on the fidelity tree, and spread_to_page_blocks p95 945ms max 1231ms on the clean base tree. p50s held at 28-45ms against the 150ms budget. Same host-saturation class as this bead; the fidelity fix did not cause it. Land agent sase-1b1.8.4 did not re-run the slow bench.

## Lineage

```mermaid
flowchart TD
    n0["sase-1bm: Deck-view P transitions on a 14k-line Reply miss the D10 max&lt;1000ms budget under load; re-measure on a quiet host and fix or guard [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1b1.8.4.land][1] | Need the candidate report | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b1.8.4.land/README.md

<!-- sase:referenced-by:end -->
