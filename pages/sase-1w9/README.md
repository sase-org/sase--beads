# Bead: sase-1w9 — Capacity inspector rows with fractional weights (▰0.25) lose all styling and truncate the age

[Bead Pages](../README.md) / sase-1w9

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.79.cld` · **Size:** small
**Created:** 2026-12-01 18:15:16 EST · **Closed:** 2026-12-02 10:35:12 EST

## Description

\## What is wrong

`render_capacity_row` (`src/sase/ace/tui/modals/_capacity_inspector_render.py`) reserves a
fixed 4-cell mark column (`mark_width = 4`), but `_pad_cells` only pads and never truncates.
A fractional weight mark such as `▰0.25` (5 cells, built by `capacity_inspector_options.py`
as `f"▰{format_capacity_number(row.charged_weight)}"`) therefore pushes the row one cell past
`width`. The final guard `if cell_len(text.plain) > width: text = Text(_take_cells(text.plain, width), style=mark_style)`
then flattens the whole row to a single style and cuts the last cell.

\## Repro (current master 650adbf3db)

\```
.venv/bin/python -c "
from sase.ace.tui.modals._capacity_inspector_render import render_capacity_row
for mark in ('▰1','▰0.25'):
    t = render_capacity_row(mark=mark, name='research.79.cld', kind='worker', note='explicit weight', age='11m', width=104)
    print(repr(mark), t.cell_len, len(t.spans), repr(t.plain[-4:]))
"
\```

Output: `'▰1' 104 4 ' 11m'` vs `'▰0.25' 104 0 '  11'` — zero spans (bold name, cyan kind,
dim note all lost) and the age reads `11` instead of `11m`.

\## Impact

Every Using-capacity row for an agent launched with a fractional weight (for example the
research swarm's `w=0.25` agents, live on apollo today) renders unstyled with a wrong age.
Same risk for `▰1.5`, `#10`+ queue positions, and any other mark wider than 4 cells.

\## Likely fix

Size the mark column to the widest mark in the current view (or at least 5–6 cells), and
make the overflow guard truncate per-cell instead of flattening styles. Found while
prototyping a model column for the capacity inspector (research report
`research:202612/capacity_inspector_model_column__cld.md`), whose column-plan proposal
would subsume this fix.

---

\## Bug

- **Location:** `src/sase/ace/tui/modals/_capacity_inspector_render.py:render_capacity_row (mark_width=4)`

render_capacity_row(mark='▰0.25', name='research.79.cld', kind='worker', note='explicit weight', age='11m', width=104) returns 0 spans and plain text ending in '11' instead of '11m'; '▰1' returns 4 spans and '11m'.

Every Using-capacity row for a fractional-weight agent renders unstyled with a truncated age in the TUI capacity inspector.

## Notes

[2026-12-02T15:35:12Z · sase-1wd.land] Verified 2ce260f14d and 9c3ca52d9b: a shared content-fit mark column accounts for fractional marks, each segment truncates without flattening Rich spans, and age retains its fixed width. test_capacity_inspector_columns fractional-weight and renderer tests passed in the landing batch (106 passed in 6.64s); the phase inspected all five updated goldens and recorded exact targeted snapshot passes in local and UTC timezones.

## Lineage

```mermaid
flowchart TD
    n0["sase-1w9: Capacity inspector rows with fractional weights (▰0.25) lose all styling and truncate the age [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.79.final][1] | Verify the bugs cld filed during capacity-model research exist before citing them in the consolidated report | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.79.final/README.md

<!-- sase:referenced-by:end -->
