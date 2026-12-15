# Bead: sase-19n — Context lane rows wrap the bead id to column 0 in narrow split Context cards

[Bead Pages](../README.md) / sase-19n

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-18z.3.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18z.3.land/README.md) · **Size:** medium
**Created:** 2026-09-25 13:28:47 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-18z.3][1] | Epic that made note previews and read reasons card-width aware; this row is the remaining non-width-aware piece |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-18z/sase-18z.3.md

<!-- sase:links:end -->

## Description

Found by the sase-18z.3 land agent while re-checking the narrow Context-card note preview golden (`tests/ace/tui/visual/snapshots/png/agents_bead_note_preview_120x40.png`).

In a narrow split Context card (~30 cells), the ARTIFACTS `Beads:` row built by `append_lane_row` (`src/sase/ace/tui/widgets/prompt_panel/_agent_context_common.py`) is not width-aware: it always emits `_ROW_LEADING` + HH:MM:SS + the fixed-width role column + glyph + hint + bead id. Rich then soft-wraps it at a space, so `10:05:00  ✎` sits on one line and the bead id (`sase-visual.7 · noted ×2`) falls to column 0 on the next line, below the lane's left edge. The same row shape is shared by the MEMORY, ARTIFACTS reads, SKILLS, and WORKSPACES lanes, so they probably break the same way in narrow cards.

Not caused by sase-18z.3. Before that epic the whole bead section was built as 80-cell logical text and Rich rewrapped it the same way. sase-18z.3 made note previews and the `↳` reason line width-aware (the reason line now yields indent to keep 24 content cells), but not the row itself.

Suggested direction: pass the card `line_cell_limit` into `append_lane_row` (the bead section already threads it through `ResponsiveBeadTouchesSection`). When the full row would not fit, collapse the role column and/or drop the seconds and gap, so the bead id stays on the timestamp line or wraps with a hanging indent. Refresh the PNG golden after the change.

---

\## Bug

- **Location:** `src/sase/ace/tui/widgets/prompt_panel/_agent_context_common.py:append_lane_row`

Run 'just fix-tui-screenshots -- tests/ace/tui/visual/test_ace_png_snapshots_agents_sase_context.py' and inspect agents_bead_note_preview_120x40.png: the 'Beads:' row prints '10:05:00  ✎' and then 'sase-visual.7 · noted ×2' starting at column 0 on the next line.

Cosmetic readability: in narrow and split Main deck Context cards the event rows lose their column alignment, and the bead id detaches from its timestamp.

## Lineage

```mermaid
flowchart TD
    n0["sase-19n: Context lane rows wrap the bead id to column 0 in narrow split Context cards [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ap.4.land][1] | Need the narrow Context-card wrap scope to compare with the phase follow-up | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ap.4.land/README.md

<!-- sase:referenced-by:end -->
